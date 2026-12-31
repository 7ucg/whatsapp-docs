<!-- src-sha1: 7be10564e9c7215ad9434cc0334684f6dea71da2 -->
# WhatsApp Metodologia de RE e Ferramentas — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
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
| 9 | Orquestração + registro por versão | `wa-reconstruct`, `build-ai-index` (§11) | uma execução retomável por build, depois o índice legível por máquina reconstruído |

O §12 é o catálogo completo do diretório `Tools/` do research archive (nome, finalidade, one-liner de uso); o §11 é o runbook por build. Os níveis seguem o `IMPORTANT.md` do research archive: `found` (saída direta da ferramenta), `tested` (executado contra ground truth), `inferred`, `unknown`.

---

## 2. Unpack do APK

Decompilação padrão com `apktool d <apk>` — smali, `res/`, `AndroidManifest.xml`, `assets/`, e `lib/<abi>/` (libs nativas, ainda compactadas pelo Superpack, ver §3). Este é o ponto de partida para todas as ferramentas abaixo; nada aqui é novidade, só precisa rodar antes de tudo o mais.

**Regra de segurança de memória (guia do research archive, 2.26.45.10 / `found` como incidente operacional, não resultado de ferramenta):** nunca execute uma decompilação Java completa do APK inteiro com o `jadx`. Uma execução completa de ~85k classes em uma build deste tamanho já travou/reiniciou a máquina de análise. A regra não tem exceção:

| Necessidade | Faça | Por quê |
|---|---|---|
| Recursos, manifest, todo o smali | `apktool d` (decode completo, não `--no-res`) | não pesa na JVM; mais de 120k arquivos smali de um APK de 170 MB foram decodificados sem problema de memória |
| Semântica em nível Java além do smali | extraia **um** `classesN.dex` (`unzip -j <apk> classesN.dex`) e rode o wrapper `bin/jadx` só nesse arquivo | o `Main-Class` do manifest do `jadx-*-all.jar` é `jadx.gui.JadxGUI`, então `java -jar` abre a GUI; use o wrapper |
| Uma única classe | puxe o `.smali` dela para um diretório scratch, remonte em um dex standalone de uma classe com o `smali.jar`, rode o jadx nele | sub-segundo e trivial em memória; usado para a classe holder `WamDaily` |
| Qualquer etapa de decompilação | confira `free -h` antes e depois | |
| `apktool: command not found` em um shell não interativo | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | o wrapper nem sempre está no `PATH` |

**Valide a árvore decodificada antes de confiar na saída de qualquer ferramenta:** o alvo precisa conter um `AndroidManifest.xml` de nível superior (confira `package=`) mais `smali`, `smali_classes2`, ... um diretório por DEX. Apontar uma ferramenta para uma pasta de projeto no estilo Gradle/Android-Studio (`app/src/main/...`) em vez de uma saída real do `apktool` produz silenciosamente resultados vazios/nulos em vez de um erro. Desde o refresh da 2.27.2.2 o research archive mantém suas árvores somente leitura em `WA-APK-BETA/<version>/apktool-base` (consumer) e `WA-APK-BETA/<version>-business/apktool-base`.

---

## 3. Extraindo as bibliotecas nativas (Superpack)

### 3.1 O problema

O `lib/arm64-v8a/` do WhatsApp traz `libsuperpack.so` + um payload `libs.so`, não as bibliotecas nativas reais diretamente. `libsuperpack.so` é um **loader** de descompressão: o esquema "Superpack" da Meta compacta as bibliotecas nativas reais em um container customizado (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) embutido na seção `.data` do `libs.so`, descompactado em runtime no armazenamento privado do app. Um unpack simples com `apktool` nunca vê os originais descompactados — apenas o stub do loader e o archive ainda compactado.

### 3.2 Extração baseada em dispositivo (a abordagem histórica)

A abordagem pragmática usada por ferramentas de terceiros antes de existir um método estático: instalar o APK em um emulador ou dispositivo rooteado, abri-lo uma vez para que se autodescompacte, depois `adb pull` dos arquivos `.so` já simples no diretório de dados privado do app. Várias ferramentas públicas implementam isso (não mantidas neste repositório, apenas referenciadas): `duperpack` (workflow do GitHub Actions, ~15 min/execução, feita sob medida para WhatsApp/Instagram/Messenger) e a abordagem `desuperpacking-meta-superpacked-apks` (emulador reDroid). O `SUPERPACK-EXTRACTOR` tenta um parse puramente estático do formato de container `.spo`, mas estava incompleto para arm64 na última verificação.

### 3.3 Extração sem dispositivo via emulação do descompressor do fornecedor (o método efetivamente usado)

Em vez de fazer reverse engineering do codec de compressão da Meta, este repositório executa o próprio `libsuperpack.so` (arm64) da Meta sob o emulador de CPU **Unicorn** e deixa que ele mesmo descompacte o archive — sem dispositivo, sem Frida, sem Android. Resultado (2.26.49.6): **84 de 84 bibliotecas byte-exatas** (verificadas por sha256 contra o ground truth extraído de dispositivo), reproduzido de forma independente duas vezes. Na 2.27.2.2 o mesmo `spemu.py` sem modificações produz **89 bibliotecas** (2.27.2.2, ver 3.4).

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
~2.5 minutos em um núcleo de CPU, pico de RSS do host ~0.3 GB, saída: 84 arquivos / 66 MB (números da 2.26.49.6; o tempo e o tamanho da execução na 2.27.2.2 não foram registrados).

**Como funciona, em resumo:** um loader ELF no lado do host mapeia os segmentos `LOAD` do `libsuperpack.so` e aplica as relocations; um pequeno subconjunto de libc em Python dá suporte aos seus imports (família malloc, funções mem/str, `mmap` anônimo, TLS para o canary do stack-protector); `pthread_create`/mutex/cond são implementados de forma cooperativa (sem threads reais, round-robin determinístico); o comparador guest do `qsort` roda como um pequeno merge sort estável compilado à mão no lado guest (o Unicorn não permite aninhar `emu_start`, então um callback guest não pode chamar de volta código guest da forma normal). O código do fornecedor é então simplesmente chamado direto: uma chamada de registro de driver (normalmente feita pelo `JNI_OnLoad`), depois `open(archive, "spo", …)` para decodificar o stream inteiro em 4 worker threads emuladas, depois uma chamada `next()` por registro para produzir cada biblioteca, com seu próprio xxhash verificado contra o índice do container ao sair.

**Limites:** atrelado ao `libsuperpack.so` de uma build específica (os offsets de função são fixos por versão; os offsets fixos ainda funcionaram sem alterações na 2.27.2.2, ver 3.4); só o caminho `spo`/`so` está implementado (caminhos baseados em arquivo não estão); isso é emulação do binário do fornecedor, não um codec documentado — reproduz a saída sem explicar o formato. O guia do research archive da 2.26.45.10 listava "extração estática byte-exata do container superpack" como problema em aberto (só um `.spo` capturado de dispositivo dava tamanhos de nível `found`; um índice estático sozinho não recuperava os limites por arquivo); a rota por emulação acima fecha isso para a extração em si (2.26.49.6 `tested` contra o ground truth de dispositivo), enquanto o codec/layout de header do próprio container continua sem explicação (`unknown`). O diff estático em nível de índice (`Tools/superpack-extraction/extract_libs_so_archive.py`, sem dispositivo) continua sendo a forma barata de comparar tamanho e índice do container de duas builds antes de uma execução completa de emulação.

### 3.4 Nova execução na 2.27.2.2 (2.27.2.2)

| Item | 2.26.49.6 | 2.27.2.2 (consumer) | Nível |
|---|---|---|---|
| Offset / tamanho do `.data` do `libs.so` (= archive) | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B); o `libs.so` tem 15,474,904 B | found (`readelf -S`) |
| Tamanho do `libsuperpack.so` | 220,920 B | 220,920 B (sha256 `fe24d809…`; a build Business tem o mesmo hash) | found |
| Registros / bibliotecas descompactadas | 84 | **89** (`spemu.py` inalterado, exit 0, verificação de xxhash por registro do fornecedor ativa) | found |
| Verificação | sha256 vs libs extraídas de dispositivo | sem ground truth de dispositivo para esta build: apenas a checagem de xxhash do próprio fornecedor, sem comparação de sha256 | found (método), not `tested` |

Em relação à 2.26.49.6, o research archive registra 63 alteradas, 20 byte-idênticas, 6 novas (`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`) e 1 removida (`libwa_sandboxed_gifimage`). Os fatos ELF por biblioteca (tamanho, sha256, exports, NEEDED, build-id, status vs a antiga) vêm de `Tools/native-decompile/lib_facts.py` para `native-libs/research/2.27.2.2/facts.json`. Não foi feito diff para saber se o layout de header/índice do `libs.so` mudou além do tamanho da seção.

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

Independente de versão (reexecutado a cada build); a última execução registrada no research archive é na 2.26.38.10 (não existe mapa de nomes da 2.27.2.2 em `Tools/smali-deobfuscator/research/`), que mapeou 17,328 de 103,064 classes e 1,608 métodos. Só são recuperáveis classes/métodos que logam o próprio nome — classes de infraestrutura fortemente logadas saem quase totalmente nomeadas, classes puras de dado/modelo não saem nada. Os ids obfuscados mudam a cada build, então um dado `LX/…;` precisa ser consultado de novo em cada versão, nunca reaproveitado de um relatório mais antigo.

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
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

Recuperados com exatidão: número do campo, nome, wire type, label (optional/repeated), agrupamento de oneof, tipos de chave/valor de map, valores de enum. Não recuperável a partir do APK sozinho: os **nomes de tipo** de mensagem/enum (o APK está obfuscado até, por exemplo, `C39321ha`) — ainda assim o grafo de campos em si é totalmente ligado e navegável. O `deobfuscate.py` mapeia parte deles de volta para nomes reais comparando fingerprints de nome/número de campo com o `.proto` do WhatsApp-Web vendorizado do Cobalt (apenas tipos que casam; o resto mantém o id obfuscado; `inferred` por correspondência estrutural, a menos que a assinatura de nomes de campo seja exata). Esta é a fonte de toda tabela de campos proto nos relatórios deste repositório.

**2.27.2.2 (found, estático):** a execução do `extract_from_smali.sh` no `base.apk` consumer dá **1102 mensagens / 256 enums**, `protoc` OK (2.26.49.6: 1087 / 248); Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). O `deobfuscate.py` mapeou 459 mensagens + 150 enums para nomes reais na build consumer. O `diff_versions.py` casa classes por uma assinatura independente de nome (número do campo, tipo, label), porque os nomes de classe rotacionam a cada build: 1046 idênticas, 37 alteradas (similaridade >= 0.6), 16 sem correspondência (novas ou muito alteradas) vs 2.26.49.6; Business 924 / 30 / 15. Um campo do tipo map aparece como "alterado" quando o tipo de chave/valor do map mudou na normalização do extractor, então confira a linha antes de chamar isso de mudança de wire. As execuções com jadx completo por trás dos diretórios de pesquisa até 2.26.48.10 perdem cerca de 390 de ~1075 classes protobuf e são incompletas; a rota via smali é a referência desde a 2.26.49.6.

---

## 7. Decompilação nativa em massa

O `native-decompile` é o pipeline do Ghidra por trás do código-fonte reconstruído e dos números de cobertura do `WA_NATIVE_LIBS.md`. As entradas são as bibliotecas byte-exatas do §3 (84 para a 2.26.49.6; 89 para a 2.27.2.2 (2.27.2.2), todas as 89 com dump no Ghidra).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

O `ExportAll.java` decompila **toda** função de uma biblioteca e grava o C bruto mais um índice de funções (endereço, nome, tamanho, flags, contagem de chamadores, callees, strings referenciadas). O `make_plan.py` então agrupa bibliotecas pequenas inteiras e fragmenta as grandes (qualquer biblioteca com mais de 2.5 MB de C bruto é reduzida aos seus exports mais um closure de callees de profundidade 3, excluindo nomes que parecem de biblioteca) em jobs do tamanho certo para uma passada de restauração. A saída bruta da decompilação é `found` (saída direta da ferramenta); nomes/comentários restaurados são `inferred`, a menos que a confiança de uma função esteja marcada como HIGH (justificada por strings, um algoritmo reconhecido ou um nome JNI) — nada desta etapa é `tested` em runtime. Ver `WA_NATIVE_LIBS.md` §1 para a cobertura atual por biblioteca.

### 7.1 Adições da 2.27.2.2 (2.27.2.2)

| Item | Fato | Nível |
|---|---|---|
| Ghidra / JDK | o dump da 2.27.2.2 rodou no Ghidra 12.2 com Temurin JDK 25 (do `ghidra.log` por biblioteca); o `run_one.sh` ainda usa por padrão Ghidra 12.1.3 / JDK 21, a menos que `GHIDRA_INSTALL_DIR` / `JAVA_HOME` estejam definidos; `maxmem` é passado como `GHIDRA_HEADLESS_MAXMEM` (e `MAXMEM`) | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | fatos ELF por biblioteca + status vs os fatos da build antiga | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | delta de funções entre builds; os nomes `FUN_<addr>` se movem, então as funções são casadas por um fingerprint independente de nome (tamanho, nomes de callees ordenados, strings referenciadas), e nomes exportados/JNI pelo nome | found (ferramenta); a correspondência é heurística, linhas minúsculas de adicionadas/removidas são em boa parte ruído de PLT-thunk |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | por biblioteca alterada: JSON de delta + C bruto das funções adicionadas (maiores/com strings primeiro, com limite) para que o revisor leia o delta, não a biblioteca inteira | found |
| Resultado vs 2.26.49.6 | a maioria das bibliotecas alteradas é apenas rebuild (mesmas funções, bytes diferentes: `inferred` por correspondência de fingerprint); o `libwasafe.so` é a mudança substancial (12,960 -> 21,608 B; `WASafeSignalsPrepare` deixou de ser um stub) | found (tamanhos), inferred (apenas rebuild) |
| Código restaurado | `native-libs/<lib>/src/` ainda está no estado da 2.26.49.6; não foi portado para a 2.27.2.2 | found |
| `Tools/native-decompile/workflows/` | scripts de orquestração usados na atualização (`native_libs_2_27_2_2.js`, `proto_delta_2_27_2_2.js`, `refresh_docs_2_27_2_2.js`, `restore_full.js`, `dev_beta_features.js`) | found |


---

## 8. Decodificando tabelas de config binárias

O WhatsApp distribui `assets/params_map_v4_u{1,2,4,6}.txt` (alterado na 2.27.2.2: um quinto shard, `params_map_v4_u12.txt`, também é distribuído, ver abaixo) — apesar da extensão `.txt`, esses arquivos **não são texto e não são criptografados**: um mapa binário little-endian de parameter-id → storage slot, fragmentado por largura de valor. O `params-map-decoder` faz o parse e valida a estrutura.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Exibe o header (checagem do magic, versão, contagem de params, hash do conteúdo, metadata shorts) e as entradas decodificadas (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). Na 2.27.2.2 (found) o decoder reporta `VALID` para os cinco arquivos (u1 684 entradas, u2 23,988, u4 79, u6 33, u12 11); os assets consumer e Business são byte-idênticos segundo o research archive. O sufixo `u{N}` pode ser um id de MobileConfigUnitType em vez de uma largura de valor (`inferred`, `Etc/params-map-format.md` do research archive); se o u12 existia na 2.26.49.6 é `unknown`. Isso recupera apenas o *layout* da tabela — os valores padrão reais vivem em outro lugar no blob do mobileconfig, e o significado exato dos metadata shorts do header e do lookup do par de offsets é `unknown`.

---

## 9. Toolkit de esquemas de crypto/encoding

O `wa-decrypt` é um registro sensível a versão de todo esquema de criptografia ou encoding de wire/dispositivo do WhatsApp que este repositório já recuperou, cada um fundamentado em um caminho de evidência específico, com um core em Python (CLI + library) e um port em JS para uso em cliente/Baileys. Um esquema só é distribuído como `implemented` depois de ser executável e testado; esquemas com parâmetros não resolvidos são distribuídos como `partial` ou `stub` em vez de fabricar um resultado.

| Esquema | Categoria | Status | Precisa de | O que faz |
|---|---|---|---|---|
| `pwd_wa11` | wire | implemented | a chave pública RSA do servidor | senha de 2FA `#PWD_WA:11`: AES-256-GCM envolto em RSA-PKCS1/OAEP; monta/decripta o blob |
| `message_secret` | wire | implemented | message secret de 32 B + id da mensagem original + IV, de uma stanza/ciphertext capturado | bind do message-secret de edição/reação/voto de poll: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | wire | implemented | a media key de 32 B enviada com a mensagem | Media `.enc`: mediaKey -> HKDF -> AES-256-CBC + HMAC truncado |
| `acs_token` | dispositivo | implemented | o arquivo `acs_token_WA_*.xml` no dispositivo | **Decodifica** (um token, não ciphertext) o token do account-switcher/companion |
| `crypt15` | dispositivo | partial | a chave de backup de 64 caracteres do usuário | backup `.crypt15`: HKDF(rootKey) -> AES-256-GCM sobre zlib(sqlite); o offset do header varia por arquivo, inspecione antes de supor um fixo |
| `call_keys` | wire | partial | nenhum | cadeia HKDF-SHA256 de chamada/SRTP; documentada, não reverificada de forma independente contra os nativos Android de uma build específica |
| `waffle_token` | wire | stub | observação no lado nativo (runtime, fora do escopo aqui) | envelope de token de integridade WASafe; layout de KDF/payload não recuperado |
| `opaque` | wire | stub | observação no lado nativo (runtime, fora do escopo aqui) | login com senha OPAQUE; layouts de KE1/KE2/KE3 ainda abertos |

**Resolução de versão:** cada esquema declara a build para a qual é conhecido e resolve os parâmetros pelo mais novo `<=` o solicitado, então uma build mais nova continua funcionando com os últimos parâmetros conhecidos do esquema até alguém adicionar uma entrada de versão. Se um refresh encontrar uma mudança relevante para o esquema (um novo label de KDF, um magic de envelope alterado), adicione uma nova entrada de versão em `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` em vez de sobrescrever a antiga; o registro mantém a correção das versões antigas. A passada da 2.26.45.10 não encontrou nenhuma mudança relevante para os esquemas (codec de binary-node e container superpack voltaram byte-idênticos), e a maioria dos esquemas está fixada em 2.26.35.x / 2.26.36.1 no research archive (`found`, pins do registro; não rederivados por build). `list --detect <apktool_dir>` informa quais esquemas se aplicam a uma árvore decodificada.

**Regra rígida:** nunca fabrique um resultado decriptado para um esquema `stub`/`partial` sem a entrada necessária. O CLI/library recusa por design; qualquer coisa construída por cima deve manter isso. `waffle_token` e `opaque` não podem ser decriptados apenas com análise estática do APK.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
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
| `dav1d-fuzzing` | Harness de coverage-fuzzing para o decoder AV1 no caminho de mídia entrante | `WA_MEDIA_UPLOAD.md` §15 |

**Scripts fixados por versão (guia do research archive, 2.26.45.10, `found`):** o `message-context-info-audit/audit.mjs` tem hardcoded nomes de classe âncora da era 2.26.35.8 (`MessageContextInfo`, `BotMetadata`) e precisa de um checkout local do Baileys (`WAProto/WAProto.proto` + `protobufjs`) mais uma árvore `sources/X` completa do jadx expondo constantes `_FIELD_NUMBER`. O `message-stanza-extension-extraction` tem hardcoded o nome da interface de handler e um conjunto fixo de nomes de métodos acessores ProGuard por build que ele busca por grep em Java decompilado (não smali); o R8 re-sorteia esses identificadores a cada release, e a ferramenta precisa do novo nome da interface antes de achar os implementadores. Nenhum dos dois tem correção rápida (renomear constantes não basta; as entradas faltantes são estruturais), e ambos precisam de uma decompilação mais ampla que uma única classe, o que a regra do §2 proíbe fazer em massa. Suas últimas entradas verificadas são da 2.26.35.8; não suponha que rodem em uma build posterior.

---

## 11. Runbook por versão

A ordem que o research archive segue para uma build nova (consumer `com.whatsapp` e Business `com.whatsapp.w4b`). Todos os comandos são relativos ao repositório no research archive; os caminhos abaixo são exemplos.

| Passo | Ação | Ferramenta / comando | Saída |
|---|---|---|---|
| 1 | Decodificar os dois APKs por completo | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + manifest |
| 2 | Reconstrução estrutural, 9 estágios: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (no gitignore) |
| 3 | Extração por dimensão contra a árvore decodificada | ver a lista abaixo | diretórios `research/<version>/` ao lado de cada tópico |
| 4 | Checagem de capacidade de decrypt | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | quais esquemas se aplicam |
| 5 | Registrar os achados | `python3 Tools/build-ai-index/build_index.py`, também com `--check` (deve sair com 0) | `INDEX.md`, `AI_INDEX.json` |

O **`wa-reconstruct`** é o pipeline canônico retomável por versão. Ele exige o diretório decodificado pelo `apktool`, não o `.apk` bruto nem uma pasta Gradle. Cada estágio grava um marcador `.STAGE.done` em `out/<version>/`; apague o diretório de saída inteiro (não marcadores individuais) para forçar uma reexecução limpa. Flags: `--dry-run`, `--force`, `--java-depth {names,decompile,full}` (padrão `names`, só smali e seguro), `--native-depth {exports,functions,full}` (padrão `exports`). Escopo honesto (`inferred`/`unknown` continuam marcados): "deobfuscate" significa código renomeado legível apenas onde há evidência (tags de autolog do smali, o dicionário proto do Cobalt, metadata de protobuf, descriptors nunca obfuscados) e o código-fonte Kotlin original não faz round-trip; "decrypt everything" significa decodificar os artefatos que na verdade não são criptografados (`libs.so` do superpack, `params_map_v4`, ids persistidos, manifest/recursos), enquanto dados protegidos por chave (message-secret, backup, OPAQUE, WAFFLE) recebem um plano de captura e nunca um plaintext fabricado; o "source" nativo é pseudo-C do Ghidra/Hopper mais limites recuperados, strings, xrefs e um mapa de bindings JNI, com nativos em Rust quase ilegíveis (`unknown`). Pré-requisitos: Python >= 3.10, `protoc`, binutils; as engines Ghidra/JADX são opcional (a ferramenta degrada para binutils mais as ferramentas do repositório).

**Dimensões do passo 3** (cada uma comparada com a última baseline analisada; uma correspondência `inferred`, por exemplo uma classe casada apenas pela contagem de campos, não é promovida a `found` sem uma string identificadora única):

| Dimensão | Ferramenta | Diretório de saída |
|---|---|---|
| Schema proto | `proto-extractor` + `deobfuscate.py` contra o `.proto` do Cobalt vendorizado (§6) | `Tools/proto-extractor/research/<ver>/` |
| Ops GraphQL/MEX/www | diff de cada catálogo `assets/*_client_persist_ids.json` indexado por `operation_name`, `doc_id` antigo vs novo | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` sobre o DEX extraído | `Messages/richResponseMessage/research/<ver>/` |
| Codec de binary-node (stanza XMPP) | leituras direcionadas de smali das classes de decoder/encoder/dicionário de tokens, com grep por constantes de tag-byte, não pelos nomes obfuscados antigos | `Protocols/binary-node-encoding/research/<ver>/` |
| Libs nativas / superpack | diff estático de índice do `superpack-extraction`, ou a emulação Unicorn (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| Telemetria WAM | localizar a holder `WamDaily` (`grep -rl "wam_daily" smali*`), decompilação de classe única (§2), depois `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

O guia do research archive foi escrito para o consumer 2.26.45.10 / Business 2.26.45.7 e é uma página de metodologia (como), distinta das páginas por versão de "o que foi encontrado". O refresh da 2.27.2.2 foi conduzido pelos scripts de orquestração em `Tools/native-decompile/workflows/` (§7.1); o `wa-reconstruct` não foi reexecutado na 2.27.2.2 como parte desta redação (não verificado).

---

## 12. Catálogo de ferramentas (`Tools/`)

O research archive conta 28 ferramentas determinísticas; existem 26 diretórios em `Tools/` em disco na árvore verificada (a diferença de contagem não foi reconciliada). O uso detalhado das ferramentas do pipeline está nos §3-§9; esta tabela é o catálogo inteiro. A evidência por ferramenta é o nível da própria saída, nunca `tested` contra um servidor real.

| Ferramenta | Finalidade | One-liner de uso | Detalhe |
|---|---|---|---|
| `wa-reconstruct` | pipeline retomável por versão: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | extração sem dispositivo das libs nativas do Superpack: emulação Unicorn do `libsuperpack.so` do fornecedor (`emu/spemu.py`, `verify_emu.py`) mais um extrator estático de índice | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | mapa de nomes a partir de tags `"<Class>/<method>"` autologadas; lookup; anotação de smali in place | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | rebuild de um APK com os nomes de classe recuperados (`Lcom/whatsapp/deob/...`) | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | rebuild de um projeto apktool 1:1 em um APK assinado instalável (`apktool b`, keystore de dev, `zipalign`, `apksigner`); não é um port Gradle, já que o AAPT2 rejeita `res/` bruto decompilado | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | abaixo |
| `proto-extractor` | `.proto` + `schema.json` do schema inteiro a partir de classes protobuf-lite; casamento de nomes do Cobalt; diff de versão | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | export em massa do Ghidra, planejador de jobs, fatos ELF, ferramentas de delta de funções, relatórios de cobertura/status | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | decodifica as tabelas binárias `params_map_v4_u*.txt` | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | registro de esquemas de crypto/encoding sensível a versão (CLI Python + port JS) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | padrões de AB-prop: tabela smali mais antiga nomeada `*_CODE` unida aos mapas de default tipados do alvo, registro de Stable-ID e sites de chamada do MobileConfig; sem dependência de caminho local | `python3 extract_ab_props.py ...` (ver o README da ferramenta) | §10 |
| `wam-daily-extraction` | catálogo de campos `WamDaily` numeric-id <-> Falco-name a partir de uma árvore de fontes do jadx | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | auditoria de schema de `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse (Node `.mjs`) | `node audit.mjs` (precisa de um checkout do Baileys + árvore do jadx) | §10, fixado em 2.26.35.8 |
| `protocol-message-audit` | extração de campo/comportamento do `ProtocolMessage` e validação offline; também auditorias de chamada de AI-bot e de chat-theme | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10, fixado em 2.26.35.8 |
| `message-stanza-extension-extraction` | inventário de handlers da message-stanza a partir de uma árvore do jadx: lookups diretos de child-node e atributo, métodos não resolvidos, allowlist de modo companion | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10, fixado por build |
| `apk-link-audit` | rastreia literais `wa.me` / `api.whatsapp.com` (e intent filters do manifest compilado) até classes/métodos DEX em entradas APKS/XAPK/APKM/APK/DEX | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | skill + scripts para renderers de `richResponseMessage`/Unified Response: scan de DEX, deep trace, refs reversas, extração de schema, comparação de scans | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | setup determinístico de coverage-fuzz para a versão do decoder AV1 no caminho de mídia entrante | ver o README da ferramenta | §10 |
| `baileys-group-history` | patch para um checkout do Baileys fixado por versão (`7.0.0-rc14`) que adiciona criação/upload de bundle de histórico de grupo no estilo Android, reutilizando o `media_conn`, a criptografia em streaming e o código de relay do Baileys; a evidência é o WhatsApp 2.26.35.2, um apply limpo não prova compatibilidade de wire | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (após conferir o commit base) | n/a |
| `build-ai-index` | catálogo determinístico de mensagens/docs; valida cada `Messages/<shortName>/` contra seus arquivos de uso | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (adição da 2.27.2.2) | regenera páginas do repositório de docs de forma determinística a partir do research archive: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`), `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`), `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` mais zips de download por lib) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | abaixo |
| `whatsbaron` | ferramentas de interop do projeto de cliente WhatsBaron (WhatsApp 2.26.36.1 em um dispositivo de teste rooteado) | n/a | runtime, §13 |
| `frida`, `frida-feature-flags`, `frida-name-recovery`, `frida-richresponse-capture` | ferramentas Frida de runtime: loggers de stanza, toggler de feature-gate, recuperação de nomes de classe em runtime, captura de JSON bruto de rich-response | n/a | runtime, §13 |

O diretório `native-decompile` também contém, além do §7: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (parcela por lib de funções decompiladas que aparecem em algum índice `native-libs/<lib>/src/*.md`), `status.py <repo> <decompiled_root> <plan_full.json>` (regenera `native-libs/RESTORATION-STATUS.md`), `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (planeja a restauração de toda função ainda não coberta: thunks triviais de chamada única recebem um índice automático determinístico, o resto é cortado em chunks ordenados por endereço; engines open-source como `libexecutorch.so`, `libdav1d.so` ou `libDav1dExo.so` são mapeadas para o upstream), `make_source_index.py` (visão geral de restauração de código-fonte/índice de funções; hardcoded para os diretórios de pesquisa da 2.26.49.6), mais `RESUME.md`. **Ressalvas do `apk-rebuild`:** o APK reconstruído mantém o nome do pacote mas é assinado com um certificado novo, então não instala por cima da build da Play Store sem desinstalar; a camada nativa `lib/` é reempacotada sem alterações (byte-idêntica); a saída (bytes proprietários) está no gitignore; verificado pelo research archive na 2.26.41.6 (APK assinado de 175 MB, 13 dex mais `libs.so`), não na 2.27.2.2. Os geradores do **`docs-export`** são somente leitura contra o research archive e determinísticos (mesmas entradas, página byte-idêntica); a entrada Business do `gen_graphql_page.py` é opcional e mostra `unknown` quando os assets Business estão ausentes.

---

## 13. Fora do escopo desta página

O research archive deste repositório também guarda um conjunto menor de ferramentas de **runtime** — loggers de stanza baseados em Frida, togglers de feature-flag e uma passada de recuperação de nomes que faz hook em um app real em um dispositivo de teste rooteado — usadas para um punhado de descobertas específicas em outras partes destes relatórios (sempre informado inline como tal, nunca apresentado como estático). Elas intencionalmente não são documentadas aqui: esta página cobre o pipeline offline e repetível que produziu a maior parte das evidências deste repositório, consistente com a nota "toda análise é estática" de todos os outros relatórios.

---

## Manutenção

Esta página resume as ferramentas documentadas no diretório `Tools/` do research archive. Atualize-a quando o uso ou os resultados de uma ferramenta mudarem materialmente, ou quando uma nova etapa de pipeline for adicionada.

Estendida em 2026-12-31 com o guia de RE-e-decrypt do research archive (2.26.45.10), e o catálogo de `Tools/` (§11-§12); as afirmações específicas de build do guia mantêm a tag 2.26.45.10. Re-verificado na 2.27.2.2 (2026-12-31): descrições e uso das ferramentas conferidos novamente contra a árvore `Tools/` do research archive; os números específicos de versão levam tags inline. Não reexecutados na 2.27.2.2: as saídas do `smali-deobfuscator` / `wa-deobfuscate-apk` (§4, §5), os status do registro do `wa-decrypt` (§9, inalterados no README do research archive) e os scripts pontuais do §10.
