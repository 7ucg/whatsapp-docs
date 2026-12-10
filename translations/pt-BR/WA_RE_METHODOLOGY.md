<!-- src-sha1: ae34c169efbb118439caa717ddad061bb04ba698 -->
# WhatsApp Metodologia de RE e Ferramentas — Full RE Report
**Versão:** 2.26.49.6 | **Data:** 2026-12-10
**Escopo:** O pipeline de análise estática e as ferramentas por trás de cada relatório deste repositório — unpack de APK, extração de biblioteca nativa (Superpack), recuperação de nomes obfuscados, reconstrução de esquema protobuf, decompilação nativa em massa e decodificação de config/crypto binária

---

## 1. Visão geral

Todo relatório deste repositório é produzido pelo mesmo pipeline subjacente, executado novamente em cada nova versão do APK. Esta página documenta esse pipeline e as ferramentas por trás dele, na ordem em que um APK novo passa por elas. Tudo isso é **estático**: nada aqui se conecta a um servidor real do WhatsApp, envia uma mensagem ou intercepta tráfego — consistente com a nota "toda análise é estática" de todos os outros relatórios. Ferramentas que exigem um dispositivo/conta real (instrumentação Frida, captura on-device) deliberadamente **não** são cobertas nesta página; elas são uma categoria separada e mais restrita, usada para um punhado de descobertas específicas, e estão fora do escopo deste texto.

| # | Etapa | Ferramenta | Produz |
|---|---|---|---|
| 1 | Unpack do APK | `apktool` | smali, recursos, manifest, libs nativas (compactadas) |
| 2 | Extração de biblioteca nativa | Emulação do Superpack (§3) | os arquivos `.so` reais, byte-exatos |
| 3 | Recuperação de nomes obfuscados | `smali-deobfuscator` (§4) | mapa de nomes de classe/método |
| 4 | Rebuild do APK desobfuscado | `wa-deobfuscate-apk` (§5) | um APK que abre legível no jadx/Ghidra |
| 5 | Reconstrução do esquema protobuf | `proto-extractor` (§6) | um único `.proto` para todo o formato de wire |
| 6 | Decompilação nativa em massa | `native-decompile` (§7) | C por função + código-fonte restaurado para libs nativas |
| 7 | Decodificação de config binária | `params-map-decoder` (§8) | estrutura da tabela de AB-props/feature flags |
| 8 | Esquemas de crypto/encoding | `wa-decrypt` (§9) | um registro executável de todos os esquemas de crypto de wire/dispositivo recuperados |

---

## 2. Unpack do APK

Decompilação padrão com `apktool d <apk>` — smali, `res/`, `AndroidManifest.xml`, `assets/`, e `lib/<abi>/` (libs nativas, ainda compactadas pelo Superpack, ver §3). Este é o ponto de partida para todas as ferramentas abaixo; nada aqui é novidade, só precisa rodar antes de tudo o mais.

---

## 3. Extraindo as bibliotecas nativas (Superpack)

### 3.1 O problema

O `lib/arm64-v8a/` do WhatsApp traz `libsuperpack.so` + um payload `libs.so`, não as bibliotecas nativas reais diretamente. `libsuperpack.so` é um **loader** de descompressão: o esquema "Superpack" da Meta compacta as bibliotecas nativas reais em um container customizado (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) embutido na seção `.data` do `libs.so`, descompactado em runtime no armazenamento privado do app. Um unpack simples com `apktool` nunca vê os originais descompactados — apenas o stub do loader e o archive ainda compactado.

### 3.2 Extração baseada em dispositivo (a abordagem histórica)

A abordagem pragmática usada por ferramentas de terceiros antes de existir um método estático: instalar o APK em um emulador ou dispositivo rooteado, abri-lo uma vez para que se autodescompacte, depois `adb pull` dos arquivos `.so` já simples no diretório de dados privado do app. Várias ferramentas públicas implementam isso (não mantidas neste repositório, apenas referenciadas): `duperpack` (workflow do GitHub Actions, ~15 min/execução, feita sob medida para WhatsApp/Instagram/Messenger) e a abordagem `desuperpacking-meta-superpacked-apks` (emulador reDroid). O `SUPERPACK-EXTRACTOR` tenta um parse puramente estático do formato de container `.spo`, mas estava incompleto para arm64 na última verificação.

### 3.3 Extração sem dispositivo via emulação do descompressor do fornecedor (o método efetivamente usado)

Em vez de fazer reverse engineering do codec de compressão da Meta, este repositório executa o próprio `libsuperpack.so` (arm64) da Meta sob o emulador de CPU **Unicorn** e deixa que ele mesmo descompacte o archive — sem dispositivo, sem Frida, sem Android. Resultado: **84 de 84 bibliotecas byte-exatas** (verificadas por sha256 contra o ground truth extraído de dispositivo), reproduzido de forma independente duas vezes.

**Entradas** (nunca commitadas — binários de APK são proprietários e estão no gitignore):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**Uso:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 minutos em um núcleo de CPU, pico de RSS do host ~0.3 GB, saída: 84 arquivos / 66 MB.

**Como funciona, em resumo:** um loader ELF no lado do host mapeia os segmentos `LOAD` do `libsuperpack.so` e aplica as relocations; um pequeno subconjunto de libc em Python dá suporte aos seus imports (família malloc, funções mem/str, `mmap` anônimo, TLS para o canary do stack-protector); `pthread_create`/mutex/cond são implementados de forma cooperativa (sem threads reais, round-robin determinístico); o comparador guest do `qsort` roda como um pequeno merge sort estável compilado à mão no lado guest (o Unicorn não permite aninhar `emu_start`, então um callback guest não pode chamar de volta código guest da forma normal). O código do fornecedor é então simplesmente chamado direto: uma chamada de registro de driver (normalmente feita pelo `JNI_OnLoad`), depois `open(archive, "spo", …)` para decodificar o stream inteiro em 4 worker threads emuladas, depois uma chamada `next()` por registro para produzir cada biblioteca, com seu próprio xxhash verificado contra o índice do container ao sair.

**Limites:** atrelado ao `libsuperpack.so` de uma build específica (os offsets de função são fixos por versão); só o caminho `spo`/`so` está implementado (caminhos baseados em arquivo não estão); isso é emulação do binário do fornecedor, não um codec documentado — reproduz a saída sem explicar o formato.

---

## 4. Recuperando nomes obfuscados

O WhatsApp distribui código obfuscado pelo Redex: classes aparecem como `LX/C66432yA;`, métodos como `A00`, campos como `A0O`, com `.source` e o `@Metadata` do Kotlin removidos. O que sobrevive é o próprio logging do app: muitos métodos logam uma tag `"<RealClassName>/<realMethod> …"`, e essa string fica dentro do próprio método que ela nomeia. O `smali-deobfuscator` minera essas tags.

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

Independente de versão (reexecutado a cada build); uma execução recente (2.26.38.10) mapeou 17,328 de 103,064 classes e 1,608 métodos. Só são recuperáveis classes/métodos que logam o próprio nome — classes de infraestrutura fortemente logadas saem quase totalmente nomeadas, classes puras de dado/modelo não saem nada. Os ids obfuscados mudam a cada build, então um dado `LX/…;` precisa ser consultado de novo em cada versão, nunca reaproveitado de um relatório mais antigo.

---

## 5. Reconstruindo um APK desobfuscado

O `wa-deobfuscate-apk` consome o mapa de nomes do §4 e reconstrói um APK em que toda classe recuperada com confiança é renomeada para `Lcom/whatsapp/deob/<ReadableName>__<origLeaf>;` (o id obfuscado original da folha é mantido no nome, então sempre é rastreável de volta) e toda referência a ela é reescrita de forma consistente. Métodos são anotados (comentários `# >> method: <name>`) em vez de renomeados, já que renomear exigiria resolver todo site de dispatch virtual/herdado, o que não é seguro de fazer automaticamente.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

O resultado abre no jadx/JEB/Ghidra com nomes de classe reais em vez de ids `LX/…;`. O `--rebuild` usa `apktool b` + uma keystore de dev descartável + `zipalign`/`apksigner`; a camada nativa `lib/` é reempacotada sem alterações, então permanece byte-idêntica.

---

## 6. Reconstruindo o esquema protobuf

As mensagens de wire do WhatsApp são protobuf-lite. Toda classe de mensagem codifica seu próprio schema em uma única chamada: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. A info string é um stream `RawMessageInfo` do protobuf-lite (números de campo, wire types, layout de oneof/hasbits); o `Object[]` paralelo carrega os nomes de campo e as referências de classe para campos enum/repeated-message/oneof/map. O `proto-extractor` decodifica os dois e reconstrói o schema completo como um único `.proto` válido pelo protoc (`proto2`) mais um `schema.json` legível por máquina.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
```

Recuperados com exatidão: número do campo, nome, wire type, label (optional/repeated), agrupamento de oneof, tipos de chave/valor de map, valores de enum. Não recuperável: os **nomes de tipo** de mensagem/enum (o APK está obfuscado até, por exemplo, `C39321ha`) — ainda assim o grafo de campos em si é totalmente ligado e navegável. Esta é a fonte de toda tabela de campos proto nos relatórios deste repositório.

---

## 7. Decompilação nativa em massa

O `native-decompile` é o pipeline do Ghidra por trás do código-fonte reconstruído e dos números de cobertura do `WA_NATIVE_LIBS.md`. As entradas são as 84 bibliotecas byte-exatas do §3.

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

O `ExportAll.java` decompila **toda** função de uma biblioteca e grava o C bruto mais um índice de funções (endereço, nome, tamanho, flags, contagem de chamadores, callees, strings referenciadas). O `make_plan.py` então agrupa bibliotecas pequenas inteiras e fragmenta as grandes (qualquer biblioteca com mais de 2.5 MB de C bruto é reduzida aos seus exports mais um closure de callees de profundidade 3, excluindo nomes que parecem de biblioteca) em jobs do tamanho certo para uma passada de restauração. A saída bruta da decompilação é `found` (saída direta da ferramenta); nomes/comentários restaurados são `inferred`, a menos que a confiança de uma função esteja marcada como HIGH (justificada por strings, um algoritmo reconhecido ou um nome JNI) — nada desta etapa é `tested` em runtime. Ver `WA_NATIVE_LIBS.md` §1 para a cobertura atual por biblioteca.

---

## 8. Decodificando tabelas de config binárias

O WhatsApp distribui `assets/params_map_v4_u{1,2,4,6}.txt` — apesar da extensão `.txt`, esses arquivos **não são texto e não são criptografados**: um mapa binário little-endian de parameter-id → storage slot, fragmentado por largura de valor. O `params-map-decoder` faz o parse e valida a estrutura.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Exibe o header (checagem do magic, versão, contagem de params, hash do conteúdo, metadata shorts) e as entradas decodificadas (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). Isso recupera apenas o *layout* da tabela — os valores padrão reais vivem em outro lugar no blob do mobileconfig, e o significado exato dos metadata shorts do header e do lookup do par de offsets é `unknown`.

---

## 9. Toolkit de esquemas de crypto/encoding

O `wa-decrypt` é um registro sensível a versão de todo esquema de criptografia ou encoding de wire/dispositivo do WhatsApp que este repositório já recuperou, cada um fundamentado em um caminho de evidência específico, com um core em Python (CLI + library) e um port em JS para uso em cliente/Baileys. Um esquema só é distribuído como `implemented` depois de ser executável e testado; esquemas com parâmetros não resolvidos são distribuídos como `partial` ou `stub` em vez de fabricar um resultado.

| Esquema | Categoria | Status | O que faz |
|---|---|---|---|
| `pwd_wa11` | wire | implemented | senha de 2FA `#PWD_WA:11`: AES-256-GCM envolto em RSA-PKCS1/OAEP |
| `message_secret` | wire | implemented | bind do message-secret de edição/reação/poll: HKDF-SHA256 → AES-256-GCM |
| `media_enc` | wire | implemented | Media `.enc`: mediaKey → HKDF → AES-256-CBC + HMAC truncado |
| `acs_token` | dispositivo | implemented | Decodifica `acs_token_WA_*.xml` no dispositivo |
| `crypt15` | dispositivo | partial | backup `.crypt15`: HKDF(rootKey) → AES-256-GCM sobre zlib(sqlite); precisa da chave do backup |
| `call_keys` | wire | partial | cadeia HKDF-SHA256 de chamada/SRTP |
| `waffle_token` | wire | stub | envelope de token de integridade WASafe; KDF/payload ainda unknown |
| `opaque` | wire | stub | login com senha OPAQUE; layouts de KE1/KE2/KE3 ainda abertos |

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

Nenhuma chave, token ou senha real do WhatsApp é armazenada no toolkit — apenas a lógica dos esquemas. Veja a seção Baileys de cada relatório para as mesmas construções aplicadas a um tipo de mensagem específico.

---

## 10. Scripts de extração mais restritos, específicos por tópico

Scripts pontuais que alimentaram um único relatório ou auditoria, em vez do pipeline geral acima:

| Script | Extrai | Alimenta |
|---|---|---|
| `ab-props-android-extraction` | Padrões de feature-flag/AB-prop a partir de tabelas smali + registro de Stable-ID + sites de chamada do MobileConfig | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | Catálogo de campos `WamDaily` numeric-id ↔ Falco-name | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | Schema de `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse | `WA_META_AI.md` |
| `protocol-message-audit` | Validação de campo/comportamento do `ProtocolMessage` | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | Inventário de handlers de child-node/atributo da message-stanza | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | Rastreamento de literal-para-call-site de `wa.me`/`api.whatsapp.com` | Checagens de cobertura de deep-link entre relatórios |
| `build-ai-index` | O próprio índice de máquina deste repositório (não são dados do WhatsApp) | `AI_INDEX.json`/`INDEX.md` do próprio brain |
| `dav1d-fuzzing` | Harness de coverage-fuzzing para o decoder AV1 no caminho de mídia entrante | `WA_MEDIA_UPLOAD.md` §15 |

---

## 11. Fora do escopo desta página

O brain deste repositório também guarda um conjunto menor de ferramentas de **runtime** — loggers de stanza baseados em Frida, togglers de feature-flag e uma passada de recuperação de nomes que faz hook em um app real em um dispositivo de teste rooteado — usadas para um punhado de descobertas específicas em outras partes destes relatórios (sempre informado inline como tal, nunca apresentado como estático). Elas intencionalmente não são documentadas aqui: esta página cobre o pipeline offline e repetível que produziu a maior parte das evidências deste repositório, consistente com a nota "toda análise é estática" de todos os outros relatórios.

---

## Manutenção

Esta página resume as ferramentas documentadas no diretório `Tools/` do brain. Atualize-a quando o uso ou os resultados de uma ferramenta mudarem materialmente, ou quando uma nova etapa de pipeline for adicionada.
