<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp Code Transparency — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** JWTs de code-transparency do APK (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): formato, certificado de assinatura, conteúdo do manifesto por versão, verificação local, uso no app; e o verificador nativo de transparência de artefatos `libtransparency.so`, sem relação com os JWTs (perfis Ed25519, layout protobuf, códigos de resultado)

---

## 1. Visão geral

"Transparency" nomeia dois mecanismos **sem relação entre si** no APK Android do WhatsApp. Não os misture.

| | Bundle code transparency | Native artifact transparency |
|---|---|---|
| O que é | Dois arquivos JWT assinados que listam digests SHA-256 dos arquivos de código distribuídos | `libtransparency.so`, um verificador JNI Ed25519 para registros de artefatos assinados pelo servidor |
| Arquivos | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 export), classe Java `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Cobre | O código do próprio APK: `classes*.dex`, `lib/**/*.so`, alguns descritores em `assets/`, `AndroidManifest.xml` | Artefatos baixados/produzidos: ledger de modelos de ML no dispositivo (detecção de golpes), jobs de federated-analytics |
| Assinante | Certificado RSA autoassinado da Meta embutido em cada JWT (`x5c`) | Chaves Ed25519 da Meta embutidas no `.so` (4 chaves públicas) |
| Verificado por | Não pelo app (nenhuma referência encontrada, seção 6); por um terceiro externo que possua o JWT + o APK | O próprio app, em runtime, por artefato |
| Tier do vínculo entre eles | nenhum encontrado no código (`inferred` a partir da ausência) | |

O doc do research archive `Etc/code-transparency.md` descreve apenas o lado dos JWTs e chama `libtransparency.so` de complemento; o código não mostra fluxo de dados entre os dois (`inferred`, seção 8).

Evidência: estrutura dos JWTs `found` (header/payload/certificado decodificados, mais recálculo de hash na 2.27.2.2); propósito do esquema na plataforma `inferred` (conhecimento geral de Android App Bundle, não declarado nos arquivos); fatos ELF e decompilação de `libtransparency.so` `found`; nada `tested` em servidor ou dispositivo reais. Relatórios relacionados: `WA_NATIVE_LIBS.md` (catálogo de bibliotecas), `WA_CENSORSHIP_CIRCUMVENTION.md` (ponte de proxy `libgojni.so`), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (nomes de policies de debug).

---

## 2. Bundle code transparency: arquivos e formato

### 2.1 Arquivos

| Arquivo | Caminho no APK | Tamanho 2.26.34.4 | Tamanho 2.27.2.2 consumer | Tamanho 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

Ambos existem no consumer e no Business nos mesmos dois caminhos (`found`, 2.26.33.74 Business, 2.26.49.5 e 2.27.2.2 Business). Os tamanhos da coluna 2.26.34.4 são do build consumer.

### 2.2 Envelope

| Item | Valor | Tier |
|---|---|---|
| Formato | Serialização compacta JWS, `header.payload.signature`, base64url | `found` |
| Header | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| Tamanho da assinatura | 512 bytes (tamanho do módulo RSA-4096, `inferred` a partir do tamanho; ambos os arquivos, 2.27.2.2 consumer) | `found` (tamanho), `inferred` (tamanho da chave) |
| `x5c` | exatamente um certificado DER, base64 (padrão, não base64url) | `found` |
| Verificação da assinatura | não realizada no research archive nem aqui | `unknown` |

### 2.3 Certificado de assinatura (`x5c[0]`)

Os bytes DER são idênticos byte a byte em ambos os arquivos e entre consumer e Business, verificado com `openssl x509` nas quatro extrações na 2.26.34.4 e novamente na 2.26.49.6 / 2.27.2.2 (`found`). A chave não rotacionou desde a 2.26.34.4.

| Campo | Valor |
|---|---|
| Subject = Issuer (autoassinado) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| Fingerprint SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

Uma janela de 2 anos começando em 2026-08-18 sugere uma chave emitida recentemente (`inferred`); se ela substituiu um certificado mais antigo é `unknown` (snapshots mais antigos do APK não foram comparados). O certificado é autoassinado, portanto não é uma âncora de confiança por si só: um verificador precisa do fingerprint por um canal independente.

### 2.4 Esquema pretendido (`inferred`)

O bundletool do Google pode emitir um JWT de code-transparency assinado no momento da build do bundle. A chave própria do desenvolvedor (separada da chave de upload/distribuição do Play) assina um manifesto de cada arquivo DEX e de biblioteca nativa com seu SHA-256. Um terceiro que possua o JWT mais um APK/split entregue pode recalcular os hashes e detectar re-assinatura ou modificação de código introduzida pelo distribuidor. O tooling padrão limita o escopo a `classes*.dex` e `lib/**/*.so`. Esse propósito não é declarado nos próprios arquivos.

---

## 3. Esquemas do manifesto

Os dois arquivos são estruturalmente diferentes, não cópias (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Raiz do payload | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Wrapper de versão | sim, `version: 4` | nenhum |
| Chave do digest | `digest` | `sha256` |
| Chave do caminho | `apkPath` (relativo ao APK, plano) | `path` (relativo ao bundle, com prefixo do módulo) + `apkPath` apenas para libs nativas |
| Chave `type` | apenas na entrada do manifesto (`ANDROID_MANIFEST_V2`); todas as outras entradas sem tipo | em toda entrada: `NATIVE_LIBRARY` ou `DEX` |
| Entrada `AndroidManifest.xml` | sim | não |
| Escopo | `lib/`, `assets/` (descritores de módulos), `classes*.dex` (desde a 2.26.49.6), manifesto | `classes*.dex`, libs nativas de todos os módulos |
| Mais próximo do bundletool padrão | não; o prefixo `fb_` sugere um superconjunto da Meta (`inferred`) | sim |

Formatos das entradas:

| Esquema | Entrada | Chaves |
|---|---|---|
| `fb_` | manifesto | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (sem `apkPath`) |

Os digests têm 64 caracteres hex (SHA-256) em ambos. Para bibliotecas presentes nos dois arquivos os digests são iguais (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, outras).

### 3.1 Atribuição de módulo no campo `path` do META-INF

| Prefixo do módulo | Significado | Tier |
|---|---|---|
| `base/` | módulo base (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | módulo dynamic-feature/asset que contém `libgojni.so` (4 ABIs) | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | módulos de assets Qualcomm QNN HTP, apenas consumer | `found` |

O JWT `fb_` lista os descritores de módulo `assets/app_modules/contents/proxyservice.json` e `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` com digests (`found`, idênticos no consumer e no Business na 2.27.2.2).

---

## 4. Conteúdo por versão

### 4.1 Contagem de entradas

| Versão | App | Entradas `fb_` | Entradas META-INF | Tier |
|---|---|---|---|---|
| 2.26.34.4 | consumer | 94 (1 manifesto + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

As contagens na 2.27.2.2 são iguais às da 2.26.49.6; o crescimento da 2.26.34.4 para a 2.26.49.6 veio de nova cobertura, não de mudança de esquema.

### 4.2 Detalhamento da 2.27.2.2

| JWT | App | Composição | Tier |
|---|---|---|---|
| `fb_` | consumer | 1 `ANDROID_MANIFEST_V2` + 104 em `assets/` + 16 em `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifesto + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | consumer | `base` 32, `proxyservice` 4, 7 módulos QNN x 5 = 35 (total 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (total 33; 16 nativas = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABIs) | `found` |

Módulos QNN (7 x 5 arquivos, apenas no META-INF do consumer, nenhum caminho `npu_sr_qnn` nos JWTs do Business): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Digests de bibliotecas por versão (SHA-256, truncados)

| Biblioteca | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | não registrado | não registrado | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | não registrado | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | não registrado | não registrado | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | não registrado | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | não registrado | não registrado | `4ee16d0c...` |
| `libs.so` (contêiner superpack) | arm64-v8a | não listado | listado (consumer) | `3fc61f23...` (consumer) |
| `libs.so` | x86_64 | não listado | listado | `ddae7a6b...` (consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | não listado | não listado no Business | `a09991fb...` |
| descritor `proxyservice.json` | n/a | não registrado | não registrado | `81cf1770...` |

Todos os valores `found`. O digest arm64 de `libgojni.so` da 2.26.34.4 difere do da 2.26.49.6, portanto o binário do proxy mudou nesse intervalo; não mudou da 2.26.49.6 para a 2.27.2.2. `libsuperpack.so` x86_64 está inalterada desde a 2.26.34.4; `libunwindstack_binary.so` foi recompilada em algum ponto após a 2.26.34.4 (ponto da mudança `unknown`, a 2.26.49.6 não foi comparada para esta lib).

A nota anterior do research archive "o Business não distribui `libs.so`" era verdadeira para o texto da comparação da 2.26.49.6, mas está **errada na 2.27.2.2**: o Business lista `base/lib/<abi>/libs.so` para as 4 ABIs no seu JWT META-INF, com hashes diferentes dos do consumer. O Business não lista `libSecureComponent.so`. `libs.so` está ausente do JWT `fb_` do Business (`found`). Se o Business 2.26.49.5 listava `libs.so` não foi re-verificado (`unknown`).

### 4.4 Sem `libproxyservice.so`

Nenhum dos JWTs contém uma entrada `libproxyservice*` em qualquer versão verificada (`found`). O único objeto nativo atribuído ao módulo `proxyservice` é `libgojni.so`; o módulo aparece no JWT `fb_` apenas como JSONs descritores. Veja `WA_CENSORSHIP_CIRCUMVENTION.md` para o papel da ponte de proxy; se o `libproxyservice.so` nomeado ali é um artefato mais antigo ou renomeado é `unknown`.

---

## 5. Verificação local

### 5.1 Recálculo de hash (2.27.2.2, `found`)

Método: decodificar o payload do JWT, recalcular o hash dos arquivos listados a partir de `base.apk` e `split_config.arm64_v8a.apk`, comparar.

| Verificação | Consumer | Business | Resultado |
|---|---|---|---|
| entradas `fb_` vs `base.apk` | 120 de 121 conferem (104 assets + 16 dex) | 25 de 26 conferem (8 assets + 17 dex, conforme contagem do research archive) | todas conferem exceto a entrada do manifesto |
| Contagem de DEX | `classes.dex` + `classes2..16.dex` = 16 | 17 | igual às entradas DEX em ambos os JWTs |
| libs do split arm64-v8a | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` conferem com o JWT META-INF | não re-executado | `libgojni.so` não está no split local, hash não re-verificado |

`AndroidManifest.xml` não confere: o digest é da forma de bundle `ANDROID_MANIFEST_V2`, que não pode ser recalculada a partir do manifesto binário instalado. Se ele confere com o manifesto do bundle é `unknown`.

### 5.2 Passos de verificação (observação própria, não vinda dos arquivos)

| Passo | Ação |
|---|---|
| 1 | Dividir o JWT em `.`; decodificar em base64url o header e o payload (re-padding) |
| 2 | Decodificar em base64 `x5c[0]`, executar `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256`, comparar com a seção 2.3 |
| 3 | Verificar a assinatura RS256 com a chave pública do certificado (não realizado neste projeto) |
| 4 | Para cada caminho listado, calcular o SHA-256 do arquivo no APK/split, comparar com `digest` / `sha256` |
| 5 | Considerar uma decisão de confiança válida somente se o fingerprint veio de uma fonte independente |

Uso: baseline de integridade de que uma árvore de decompilação local é igual ao que a build da Meta assinou; diff barato entre versões (comparar digests, sem decompilar).

### 5.3 Relação com a assinatura APK v1

O `META-INF/MANIFEST.MF` do APK consumer 2.27.2.2 lista os dois arquivos JWT com entradas SHA-256 próprias (`found`: `META-INF/code_transparency_signed.jwt` e `assets/fb_code_transparency_signed.jwt`). Assim, os próprios arquivos JWT são cobertos pela assinatura normal do APK, separadamente dos digests que contêm.

---

## 6. O que o app faz com os JWTs

| Pergunta | Resposta | Tier |
|---|---|---|
| O smali referencia algum dos nomes de arquivo (`code_transparency`, `fb_code_transparency`)? | Nenhuma ocorrência em qualquer árvore `smali*` do consumer 2.27.2.2 (apenas `original/META-INF/MANIFEST.MF` e `BNDLTOOL.SF` contêm o nome) | `found` |
| O app os analisa ou verifica em runtime? | nenhum consumidor in-app encontrado; acesso nativo ou reflexivo não excluído | `inferred` (negativo por ausência) |
| Quem os consome? | Um verificador externo que possua o JWT e um APK/split (seção 2.4) | `inferred` |
| Presença de `BNDLTOOL.SF` | `original/META-INF/BNDLTOOL.SF` é o arquivo de assinatura produzido pelo bundletool, consistente com o pipeline de build do bundle | `found` (arquivo), `inferred` (significado) |

---

## 7. Native artifact transparency: `libtransparency.so`

### 7.1 Fatos ELF

| Item | 2.26.49.6 | 2.27.2.2 | Tier |
|---|---|---|---|
| Tamanho | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Export | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | igual, offset 0x4b88 (era 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | idêntico | `found` |
| Import de crypto | apenas `crypto_sign_open` (libsodium) | idêntico | `found` |
| Imports | 76 (36.1: 75; +`__register_atfork`, `stderr` substitui `__sF`) | idêntico ao 49.6 | `found` |
| Tamanho 2.26.36.1 | 59,960 B | n/a | `found` |

Veredito da 2.27.2.2 (`found`): apenas recompilação. Mesma lógica, dados, chaves, perfis, namespaces e idade máxima. As diferenças são de toolchain: nova seção `.note.gnu.property`, novo build-id, offsets deslocados em cerca de 0x8c, alguns helpers C++ outlined (4 funções minúsculas adicionadas, propósito `inferred`). Os 13 slots de vtable de `SignatureResponse` listados como "removidos" no diff de funções são um artefato do bulk-dump do Ghidra, não código removido (o código confere palavra por palavra em endereços deslocados).

### 7.2 Lado Java

| Item | Valor | Tier |
|---|---|---|
| Classe | `com.whatsapp.infra.transparency.TransparencyVerifier`, carrega `System.loadLibrary("transparency")` | `found` |
| Assinatura nativa | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Wrapper | `A00(policyName, proof, expectedDigest)`; guarda "Proof bytes are empty", "Expected digest is empty", "Policy name is empty"; `0` = OK, qualquer outro `n` vira "Transparency verification failed with native error code n" | `found` (smali 2.26.49.6) |
| Chamadores 2.26.49.6 | `X/1hO` (verificação do ledger de modelos ODML, policy `odml_prod`, SHA-256 do conteúdo assinado passado como digest), `X/WrO`, `X/Xsh` (referência reflexiva `verify([B[BLjava/lang/String;)`), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Chamadores 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` em `smali_classes13` | `found` |
| Strings vistas perto da verificação de modelo | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Os ids obfuscados dos chamadores rotacionam a cada build; os conjuntos da 49.6 e da 2.27.2.2 diferem e nenhum é atual para builds posteriores.

### 7.3 Layout protobuf (pacote `facebook.bt`, protobuf-lite 3.20.3)

| Mensagem | Campo | Número | Tipo | Uso |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | contador de epoch |
| `SignatureMessage` | `version` | **1** | uint32 | versão do registro |
| | `namespace` | **2** | string | namespace do artefato, checado contra a allow-list do perfil |
| | `timestamp` | **3** | uint64 | milissegundos |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 do conteúdo do artefato (hash calculado pelo chamador Java) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | assinatura Ed25519 detached, 64 B |
| | `key_id` | **3** | uint32 | opcional; seleciona a chave de verificação |
| | `serialized_message` | **4** | bytes | opcional; os bytes exatos assinados |

`found`: números de campo lidos das tags do serializador (`0x08/0x12/0x18/0x22/0x2a` para `SignatureMessage`, `0x0a/0x12/0x18/0x22` para `SignatureResponse`), inalterados na 2.27.2.2. O mesmo layout também aparece como descritores protobuf-c em `libohai.so` (veja `WA_NATIVE_LIBS.md`).

### 7.4 Perfis de verificação (argumento de nome da policy)

Os cinco carregam `max_age` 0x76a700 s = 7,776,000 s = 90 dias (`found`, cinco stores no export, inalterado na 2.27.2.2).

| Policy | Namespaces permitidos | Conjunto de chaves | Uso |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 chaves) | artefatos de jobs de federated-analytics, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` e `prod.whatsapp_federated_analytics_jobs` | união debug (4 chaves) | hook de debug |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 chaves) | ledger de modelos de ML no dispositivo |
| `odml_staging` | os mesmos 4 (`test.` + `prod.` x 2 nomes) | união debug | staging |
| `odml_debug` | os mesmos 4 | união debug | hook de debug |

Os namespaces `whatsapp_federated_analytics_jobs` e `whatsapp_odml_scam_detection_groups` aparecem pela primeira vez na 2.26.49.6; a 2.26.36.1 tinha apenas `whatsapp_odml_scam_detection` (`found`). O propósito dos artefatos é `inferred` a partir dos nomes. Os nomes das policies de debug também estão listados como hooks de teste em `WA_DEV_BETA_FEATURES.md`; as policies prod são as que os chamadores distribuídos usam.

### 7.5 Chaves embutidas

| Conjunto | Key ids | Onde | Tier |
|---|---|---|---|
| somente debug | 177, 206 | `.rodata`, 2.26.49.6 offset 0x29cc, 2 entradas | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 offset 0x2a14, 2 entradas | `found` |

Formato da entrada: key id u32 little-endian seguido de uma chave pública Ed25519 de 32 bytes. Na 2.27.2.2 as quatro são idênticas byte a byte nos offsets de arquivo 10848, 10884, 10920, 10956. Os valores das chaves estão na seção 3 do `functions.md` do research archive (chaves públicas, não reproduzidas aqui). Cada key id é igual ao último byte da sua chave pública (`found` como padrão); que isso seja intencional é `inferred`. Quais chaves estão ativas e quem detém as metades privadas é `unknown`.

### 7.6 Algoritmo (`found`, decompilação da 2.26.49.6, inalterado na 2.27.2.2)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| Código | Significado | Tier |
|---|---|---|
| 0 | todas as verificações passaram | `found` |
| 1 | proof vazio ou falha no parse de `SignatureResponse` | `found` |
| 2 | falha de assinatura ou de igualdade de campos | `found` |
| 3 | digest vazio ou diferente do digest esperado | `found` |
| 4 | namespace não permitido pelo perfil | `found` |
| 5 | mais antigo que 90 dias | `found` |
| 6 | policy nula, desconhecida, ou falha ao obter a string via JNI | `found` |

Detalhes: a assinatura detached é concatenada na frente da mensagem para alimentar o `crypto_sign_open` attached da libsodium (helper `FUN_00105e14`, um nome atribuído no research archive, não um símbolo original). Um timestamp no futuro nunca é reportado como expirado (a checagem de idade é protegida por `ts < now`). A biblioteca não contém lógica de Merkle, inclusion-proof, checkpoint, witness ou cosignature: apenas Ed25519 + igualdade de campos + namespace + idade (`found` como decompilação; o negativo é `inferred` por ausência). Essas verificações, se existirem, ficam em outro lugar (o research archive as situa em `libohai.so`).

---

## 8. Distinções importantes

| Não confundir | Motivo |
|---|---|
| JWT de bundle code-transparency vs `libtransparency.so` | assinante diferente (cert RSA autoassinado vs 4 chaves Ed25519 embutidas), objeto diferente (arquivos de código do APK vs artefatos de runtime), verificador diferente (externo vs in-app). Nenhum código ou dado compartilhado encontrado. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | esquema, nome da chave do digest e escopo diferentes; sobreposição apenas nos digests de libs nativas |
| Match do `digest` do JWT vs validade da assinatura | um match de digest diz que o arquivo é igual aos bytes listados; não prova nada a menos que a assinatura e o fingerprint do certificado sejam verificados (não feito aqui) |
| Nomes de policies de debug vs produção | `fa_job_debug`, `odml_debug`, `odml_staging` aceitam namespaces `test.*` e a união de 4 chaves; os chamadores distribuídos usam `fa_job_prod` / `odml_prod` |
| Key transparency (chaves de conta) vs code/binary transparency | `WA_NATIVE_LIBS.md` lista um verificador de key-transparency em `libwhatsappmerged.so`; é um subsistema separado de ambos os mecanismos aqui |

---

## 9. Notas / limites

- Apenas análise estática. Nenhum tráfego capturado, nenhuma execução em dispositivo, nenhuma interação com servidor real; nada aqui é `tested`.
- Os fatos dos JWTs vêm da decodificação dos arquivos embutidos no APK; as cópias brutas mantidas no research archive são apenas o par da 2.26.34.4. Os números da 2.26.49.6 e da 2.27.2.2 vêm das passadas de re-verificação do research archive; a checagem de ausência no smali, as entradas do manifesto JAR e o tamanho da assinatura foram re-verificados diretamente na árvore apktool do consumer 2.27.2.2.
- A decompilação de `libtransparency.so` (algoritmo, esquema, chaves) foi feita na 2.26.49.6; a 2.27.2.2 foi comparada por diff e spot checks, veredito apenas recompilação.
- Os chamadores Java obfuscados (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) são específicos da versão e vão mudar.

Desconhecido / não verificado:

| # | Item | Motivo |
|---|---|---|
| 1 | Validade da assinatura RS256 de qualquer um dos JWTs | verificação nunca realizada |
| 2 | Se o formato `fb_` é uma extensão da Meta ou uma variante do Google usada por outros publishers | APK de nenhum outro publisher comparado |
| 3 | Se o digest de `ANDROID_MANIFEST_V2` confere com o manifesto do bundle | não pode ser recalculado a partir do manifesto binário instalado |
| 4 | Se o Google Play ou qualquer outro terceiro consome os JWTs | nenhum consumidor in-app encontrado; uso externo não observável |
| 5 | Se o certificado de assinatura substituiu um mais antigo | nenhum snapshot mais antigo comparado |
| 6 | Versão em que `libunwindstack_binary.so` mudou após a 2.26.34.4 | versões intermediárias não comparadas |
| 7 | Se o Business 2.26.49.5 listava `libs.so` | não re-verificado |
| 8 | Match de hash de `libgojni.so` contra um split local | não está no split arm64 local |
| 9 | Qualquer vínculo de fluxo de dados entre o esquema JWT e `libtransparency.so` | apenas ausência de evidência |
| 10 | Como o servidor constrói `SignatureResponse` e escolhe `key_id` | não derivável do cliente |
| 11 | Se key id = último byte da chave pública é intencional | apenas padrão `inferred` |
| 12 | Quais das quatro chaves Ed25519 embutidas estão ativas, e quem as detém | não derivável do binário |
| 13 | Se existe alguma verificação Merkle/witness fora de `libtransparency.so` | não coberto neste relatório |
| 14 | Tipos reais de artefatos por trás dos namespaces `odml_*` / `fa_job_*` | apenas nomes (`inferred`) |
| 15 | Comportamento em runtime de qualquer item acima em um dispositivo | nunca executado |
