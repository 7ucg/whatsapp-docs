<!-- src-sha1: 8b86669c507155d1c5afaf95f8e15c3285975180 -->
# WhatsApp Client Integrity — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-17
**Escopo:** integridade e atestação do cliente Android — atestação de chave do Keystore ("blacknoise"), Play Integrity (API Java padrão e API nativa clássica), biblioteca nativa de token WASafe, stanzas `integrity_payload` / `keystore_attestation`, parâmetro de registro `gpia`, auto-verificação de assinatura do app, flag de origem de instalação, telemetria de root / emulador / cliente modificado (`wam_daily`), o que é bloqueado vs apenas reportado, o que permanece desconhecido

---

## 1. O que é "client integrity" neste build

Não existe um único portão (gate). O cliente produz várias provas e sinais independentes; cada um deles é criado no dispositivo e enviado ao servidor. Nenhum código do lado cliente foi encontrado que se recuse a executar em um cliente modificado, com root ou re-assinado. Todas as afirmações são de análise estática do APK decompilado (`versionCode 264100600`). Camadas (tiers): **found** = lido no código, **inferred** = deduzido, **unknown** = não resolvível estaticamente.

Nomes obfuscados são por build e foram re-resolvidos a partir de strings estáveis na 2.26.41.6. Ids de classe e letras de método nas tabelas abaixo são da 2.26.41.6, salvo quando marcados; os ids re-resolvidos da 2.27.2.2 (versionCode `270200200`, consumer `com.whatsapp`) estão em 1.1. A versão do cabeçalho permanece 2.26.41.6 porque nem toda afirmação foi re-verificada; toda afirmação tocada para a 2.27.2.2 leva uma tag inline. Apenas análise estática, nada testado ao vivo.

| Mecanismo | Produz | Enviado como | Uso no servidor |
|-----------|----------|---------|-----------|
| Atestação de chave do Keystore, tag de log interna `blacknoise` (`C25730yT`) | Cadeia de certificados DER de uma chave EC `AndroidKeyStore` com desafio de atestação | stanza `<ib><keystore_attestation>`; handoff para nativo no registro; caminhos de passkey e pareamento de companion | unknown (não observável) |
| Play Integrity, API Java padrão (`C45007Jkc`) | Token Standard Integrity (`gpia`) | parâmetro HTTP de registro `gpia`; token de pareamento de companion ("md-pairing") | unknown |
| Play Integrity, API nativa clássica (`libwhatsapp.so`, `WAJIntegrityGpiaStatusRequest`) | Token Classic Integrity via JNI | `<ib><integrity_payload>` (sink Java found; ligação com o produtor nativo inferred) | unknown |
| WASafe (`libwasafe.so`, `libwasafedeps.so`) | Blob criptografado estilo ECIES de dados fornecidos pelo chamador, em base64 | sink desconhecido | unknown |
| Auto-verificação de assinatura do app (`AbstractC38241gg`, `C27965CCj`) | valor 0/1 | atributo comum WAM **6251** | unknown |
| Flag de origem de instalação (`CHH`) | boolean `com.android.vending` como instalador | atributos WAM `install_source_official`, **10255** | unknown |
| Flags de estado do dispositivo (`Cdt` → `C0Fp`) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user` | evento WAM `wam_daily` | unknown |
| Diagnósticos de suporte (`C00L.A0F`) | tag "rted" | strings de fale-conosco / relatório de depuração | apenas suporte |

Não é atestação de integridade, não confundir (ver 11): `com.whatsapp.integrityai` (detecção de scam no dispositivo), `bizintegritysignals`, UI de ban do WFAC (`com.whatsapp.waffle.wfac`), vinculação de conta (`com.whatsapp.waffle`).

| Entidade | Nome na 2.26.41.6 | Função |
|--------|----------------|------|
| Atestação do Keystore | `C25730yT` | par de chaves, cadeia de certificados, assinatura (alias `A00`/`A01`, geração `A02`, cadeia `A03`, assinatura `A07`) |
| Enum de modo de atestação | `C02U` | `C02U.A00` = dinâmico, `C02U.A01` = estático |
| Runnable de envio da stanza | `RunnableC48591z1` case 3 via `C41141ly` | envia `keystore_attestation` |
| Handler de conexão | `A01` no handler de conexão (`smali/X/0Yq`) | agenda `sendKeystoreAttestation` |
| Trabalho em tempo de registro | `C25810yb`, `KZ2` case 39, `K49.A0s` | atestação estática para o nativo, tag `regtime_ka` |
| Pré-aquecimento de companion | `H1K` (atestação), `H1J` (Play Integrity) | cacheia cadeia / token para pareamento |
| Wrapper do Play Integrity | `C45007Jkc` | preparo + requisição da API padrão |
| HTTP de registro | `K49` | adiciona `gpia` aos parâmetros da requisição |
| Ponte JNI | `com.whatsapp.wamsys.JniBridge` | `sendAttestationResult`, callbacks `jnidispatch*`, `wsafeplatform_context` |
| Portão de assinatura | `AbstractC38241gg` | janela de versão + SHA-1 do certificado de assinatura |
| Verificador de assinatura | `C27965CCj` | nome do pacote + SHA-256 do certificado de assinatura vs valores embutidos |
| Futuro de origem de instalação | `CHH` | `install_source_official` |
| Evento WAM diário | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | flags do dispositivo |
| Preenchedor de flags WAM | `Cdt` (smali) | preenche os booleans de `C0Fp` |
| Helpers de root / emulador | `C00L` | `A0F` root, `A0C` emulador, `A0B` ROM customizada, `A0D` automação de teste (letras de método mudaram na 2.27.2.2, ver 1.1) |

### 1.1 Ids re-resolvidos da 2.27.2.2 (found, por strings e uso de campos na árvore do apktool)

Ids rotacionam por build. Cada id abaixo foi casado pelas mesmas strings estáveis, ids de prop ou tags de log da tabela da 2.26.41.6; onde uma classe mescla muitos casos não relacionados (`Oje`, `OjV`, `Oh2`) apenas a presença das constantes é afirmada, não a propriedade.

| Nome na 2.26.41.6 | Nome na 2.27.2.2 | Resolvido por |
|----------------|---------------|------------------|
| `C25730yT` (blacknoise) | `X/18X` | `my_personal_mini_pony`, prefs `ka_*`, `attestation-creation` / `-nocertchain` / `-nosign`, props 1934, 2074-2079, 2427, 4878. Letras de método: `A00` gerar (privado), `A04` cadeia (estático), `A05` limpar, `A07` gate (prop 1934), `A08` assinar. O enum de modo é `X/02A` (mapeamento dinâmico/estático não re-resolvido) |
| `C41141ly` / `RunnableC48591z1` (stanza) | `X/2HN` | constrói o nó `keystore_attestation`, pref `ka_stanza_sent_ts`, props 1935 e 2067, gate `18X.A07()` |
| job do handler de conexão | `X/0b7` | nome do job `sendKeystoreAttestation` |
| `K49` (HTTP de registro) | `X/O52` | `gpia`, `gpia-param-prepare`, `regtime_ka`, props 3753, 4696, 26215 |
| `C45007Jkc` (wrapper do Play Integrity) | `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` e `GpiaSuspendingClient` (não obfuscados) | `setCloudProjectNumber(0x44711c14aa)` = `293955441834` (inalterado), prefs `pref_gpia_prepare_call_count_in_last_interval` / `pref_last_gpia_prepare_call_timestamp`, janela de 60000 ms, limite 5, strings `GPIA_PREPARE_CALL_`, `GPIA_TRIGGER_CALL_` |
| `JCX` / eventos do error reporter | `X/MrU` | `gpia_at_md_prepare`, `gpia_at_md_generate_attestation`, `ka_at_md_generate_attestation` |
| `H1K` / `H1J` (companion) | `X/Oje` / `X/OjV` (classes mescladas) | props 6430, 6431, 7217 (+6432) em `Oje`; 7006, 7007, 7009, 7010 (+7008) e 6433, 6434 em `OjV`; `md-pairing` em `X/Oqi`, `X/Ovo` e `GpiaLowLatencyClient` |
| `AbstractC38241gg` (gate de assinatura) | `X/1dT` | string SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k`, janela de versão (ver 5.1) |
| `C27965CCj` (verificador) | `X/MKi` (`A00(pkg, certBytes)`), busca do cert `X/JQL.A00` | `JQL` também contém a mesma string SHA-1; fluxo do verificador como em 5.2 |
| `RunnableC29340CoR` (atributos comuns) | `X/OhJ` | attrs 6251, 10255, 15611 definidos em um único método |
| `CHH` (future de origem de instalação) | `X/0xE` (`A01` future) | attr 10255; comparação com `com.android.vending` em `X/OhJ` |
| `C0Fp` / `Cdt` (`wam_daily`) | `X/MpA` (evento, `getEventNameForFalco()` = `wam_daily`) / `X/OXo` (preenchedor de campos) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user`, `install_source`; `OXo` define `MpA.A0U/A0V/A0W` |
| `C00L` | `X/00P` | `A0H(telephony helper)` root, `A0E` emulador, `A0D` ROM customizada, `A0F` automação de teste (`fb.running_sapienz`) |
| `C10V` / `C1Z` / `C28049CFz` / `KH2` | `X/18P` / `X/Nc7` / `X/NvK` / `X/WaB` | `DC-RTED ` + `DC-BACRM `, `rted ` + `nw-wap `, `register-phone-rtd`, `ExtraDeviceInfoCollector` |
| `JniBridge` | `com.whatsapp.wamsys.JniBridge` (inalterado) | `sendAttestationResult`, `safety-net-attestation`, `integrity_payload`, `wsafeplatform_context`, `jvidispatchIOO` |

---

## 2. Atestação de chave do Keystore ("blacknoise")

### 2.1 Geração de chave (`C25730yT.A02`)

Tudo controlado pelo ab-prop **1934** (`A06()`, padrão `true`). (2.27.2.2: mesmos ids de prop 1934, 2074, 2075, 2076, 2078, 2079, 2427, 4878 e os mesmos nomes de pref `ka_*`, fallback de alias `my_personal_mini_pony`, `EC`/`RSA`+`PKCS1`, digests `SHA-256`/`SHA-512` e layout do challenge vistos em `X/18X`; o gate agora é `A07()`. Valores padrão não foram re-lidos.)

| Item | Valor | Camada |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| Finalidade da chave | `4` (`PURPOSE_SIGN`), digests `SHA-256`, `SHA-512`, autenticação de usuário não exigida | found |
| Algoritmo | ab-prop **2076**, padrão `"EC"`; `"RSA"` adiciona padding `PKCS1` | found |
| Algoritmo de assinatura | ab-prop **2075**, padrão `"SHA256withECDSA"` | found |
| Base do alias | ab-prop **2074**, padrão `the_well_of_wishes_awaits_in_the_crypt_of_decay`; fallback fixo `my_personal_mini_pony` quando a prop é nula | found |
| Alias | dinâmico: `<base>[_<sufixo>]`; estático: `<base>_static[_<sufixo>]`; sufixo = UUID aleatório armazenado nas prefs `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`, rotacionado quando uma regeneração encontra um sufixo existente | found |
| Validade do certificado | agora + ab-prop **2079** segundos (padrão 86400) | found |
| Desafio de atestação | definido apenas em SDK >= 24 | found |
| Atestação de propriedades do dispositivo | `setDevicePropertiesAttestationIncluded(true)` em SDK >= 31; em `ProviderException`, repetido sem isso (log `blacknoise/disbabling device ids att`) | found |

Layout do desafio de atestação (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 Renovação e limitação (throttle)

| Pref / prop | Significado | Padrão | Camada |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | chave dinâmica recriada quando mais antiga que isso | 86400 s | found |
| `ka_static_refresh_ts` + ab-prop **4878** | renovação da chave estática | 600 s | found |
| `ka_retried_ts` + ab-prop **2427** | dinâmica: tentativa de regeneração muito cedo -> log `regeneration attempted too soon, waiting` | 600 s | found |
| `A04()` | deleta ambos os aliases e zera todas as prefs `ka_*` | – | found |

### 2.3 Cadeia de certificados (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`, cada certificado com `getEncoded()` (DER), concatenados em ordem reversa (raiz primeiro, folha por último) em um único array de bytes. Cadeia vazia loga `empty list of certificates found`. Falhas são reportadas ao error reporter como `attestation-creation`, `attestation-nocertchain`, `attestation-nosign` (found). Tempo de execução é logado como `att-gen` / `att-sign` (found).

### 2.4 Assinatura (`C25730yT.A07`)

`Signature.getInstance(prop 2075)` sobre um payload fornecido pelo chamador com a chave estática. Entrada de chave ausente -> `attestation-nosign` "cannot sign payload, att pair missing". Chamadores de `A07` não foram encontrados no código decompilado (possíveis lacunas de decompilação); para onde uma assinatura seria enviada é unknown. (Mudou na 2.27.2.2: o assinante é `X/18X.A08(payload, nonce)` e ele tem chamadores. `JniBridge.jnidispatchOO` case 4 assina um array de bytes entregue pelo código nativo, nonce = bytes de `X/18W.A0H()`; `X/NrS` (Kotlin) o chama e converte o resultado em string via `X/MJZ.A17`. `A08` chama o método de geração de chave com o nonce antes de assinar (condições não rastreadas). O que o nativo assina, e para onde a assinatura vai: unknown. found para os pontos de chamada.)

### 2.5 Quatro consumidores da cadeia

| # | Gatilho | Modo | Nonce | Sink | Camada |
|---|---------|------|-------|------|------|
| 1 | Servidor conectado (`handleConnected` no handler de conexão, nome do job `sendKeystoreAttestation`) | dinâmico (`C02U.A00`) | chave pública estática do cliente (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` via `C10140Tq.A0X(node, 6)` | found |
| 2 | Registro (`K49.A0s`, job `regtime_ka`, runnable `KZ2` case 39) | estático (`C02U.A01`) | chave pública estática do cliente | `JniBridge.jvidispatchIOO(1, ctx, chain)` para o nativo, com retry/backoff (ab-props **2863** 1000 ms, **2864** 5 tentativas); `K49.A0s` espera até ab-prop **4696** (1880 ms) quando solicitado | found (uso nativo unknown) |
| 3 | Início de registro de companion (`C0YS` `startcompanionreg` -> `H1K.A00`) | dinâmico | chave pública estática do cliente | cacheado em `H1K` (campo `A02`), renovado por um helper estilo `KeyAttestationLifetimeManager`; controlado pelos ab-props **6430** (padrão `true`), **7217** (bucket), intervalo **6431** (600000 ms), tentativas **6433**/**6434** | found (cache); consumidor dos bytes cacheados não resolvido: unknown |
| 4 | API de servidor de passkey (`I16` case 18, `PasskeyServerApiImpl`) | dinâmico | bytes fornecidos pelo servidor | retornado ao chamador do passkey | found (o que o chamador faz é unknown) |

Portão da stanza para #1: `A06()` e ab-prop **1935** (padrão `true`), e no máximo uma vez por ab-prop **2067** segundos (padrão 86400), armazenado na pref `ka_stanza_sent_ts`. Uma cadeia nula loga `blacknoise: got null attestation chain in custom stanza` e nada é enviado (found). (2.27.2.2: props de gate da stanza 1935 e 2067, pref `ka_stanza_sent_ts`, job `sendKeystoreAttestation` e nome de nó `keystore_attestation` revistos em `X/2HN` / `X/0b7`; o consumidor de passkey `PasskeyServerApiImpl` ainda existe, pontos de chamada dos consumidores #2-#4 não re-rastreados. As props 2863/2864 ocorrem na classe mesclada `X/Oh2`, 4696 em `X/O52`, props de companion 6430/6431/7217 em `X/Oje`; uma nova prop vizinha 6432 aparece em `X/Oje`, significado unknown.)

Formato da stanza (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` também é um token de dicionário (segundo dicionário, `AbstractC40911lb.A01[0]`), então é codificado como token no wire (found).

Vinculação: como o nonce em #1 a #3 é a própria chave pública estática Noise do cliente, a extensão de desafio da cadeia de certificados carrega a chave de identidade, ligando a chave de hardware à chave estática da conta (inferred a partir da escolha do nonce; verificação do servidor unknown).

---

## 3. Play Integrity

### 3.1 API Java padrão (`C45007Jkc`)

| Item | Valor | Camada |
|------|-------|------|
| API | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| Número do projeto na cloud | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| Preparo (`A00(callback, tag)`) | rotulado por tag; ignorado se já existe um token provider; falha sem rede; máx. 5 preparos por 60 s (pref `pref_gpia_prepare_call_count_in_last_interval`) | found |
| Requisição (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`; falha com 1003 se não houver provider | found |
| Códigos de erro internos (`JCX`) | 1001 sem rede, 1002 muitas chamadas de preparo, 1003 não preparado, 1004 timeout (`C47238Kk7`), 1005 sem chave estática (`Kmc`) | found |
| Eventos do error reporter (`GKY`) | `ka_at_md_generate_attestation`, `gpia_at_md_prepare`, `gpia_at_md_generate_attestation` | found |

Pontos de chamada do preparo (found): `RegisterPhone` (tag `register_phone`), `VerifyPhoneNumber` (tag `verify_phone`), pareamento de companion (tag `md-pairing`, `H1J`), além de um caminho de retry em `C41354Hz3`.

(2.27.2.2, found) O wrapper agora é o par não obfuscado `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` (prepare: `StandardIntegrityManager.prepareIntegrityToken`, número do projeto cloud inalterado em `293955441834`, no máximo 5 preparos por 60000 ms nas mesmas prefs, tags de string `GPIA_PREPARE_CALL_` / `GPIA_TRIGGER_CALL_`) e `GpiaSuspendingClient` (variante com coroutines; lê a prop 4263 e rastreia tempos `_queue` / `_call`). Seu hook de falha aceita as tags `md-pairing` e `debugtool`. Uma classe do lado do registro `com.whatsapp.registration.core.integritysignals.*` envolve a requisição em uma coroutine com `caller_budget_ms` = prop 4263 e o rótulo de falha `on_failure_exception/1004` (1004 = timeout na tabela de códigos do código 2.26.41.6; mapeamento inferred). Se `GpiaLowLatencyClient` / `GpiaSuspendingClient` são novos na 2.27.2.2 em relação à 2.26.49.6: unknown (não comparado). Os códigos de erro internos 1001-1005 e os pontos de chamada de `RegisterPhone` / `VerifyPhoneNumber` não foram re-lidos.

### 3.2 Parâmetro HTTP de registro `gpia`

`K49.A0V` adiciona um campo ao mapa da requisição HTTP de registro:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| Item | Valor | Camada |
|------|-------|------|
| Portão | ab-prop **3753**, padrão `false` | found |
| Nonce | base64 (flags 3) da chave pública estática do cliente (`C25710yR.A0H()`); chave nula -> erro 1005 | found |
| Adicionado em | `checkIfExists` (dois caminhos de código), `verifySecurityCode` | found |
| Outras requisições (pedido de código, registro final) | `A0V` não é chamado lá no código decompilado | found (ausência na decompilação) |
| Métrica de tempo | `gpia-param-prepare` | found |

Padrão `false` significa que o parâmetro só é enviado quando o servidor habilita a prop 3753. Se o servidor de registro exige isso: unknown.

(2.27.2.2, found) Ainda em `X/O52` atrás da prop **3753**, chave de mapa `gpia`, métrica de tempo `gpia-param-prepare`. Mudou: a requisição agora roda por coroutines Kotlin (o helper `X/OvP` e uma classe de requisição Kotlin a alimentam; orçamento prop 4263), e o valor do mapa é um `byte[]` feito a partir da string do token (`X/7RG.A1U(String)`), não a `String` mostrada acima; a codificação de bytes não foi lida (inferred UTF-8). A prop **26215** ainda é vista em `X/O52`; a prop **4696** também (espera de `regtime_ka`).

### 3.3 Token de pareamento de companion

`H1J` (controlado por `A07(...)`, prop **7006** padrão `false`, intervalo **7007** = 21600000 ms) prepara ("md-pairing") e `I16` case 3 solicita um token com nonce = base64(chave pública estática, flags 3), timeout prop **7010** (1000 ms). Falhas são logadas como `gpia_at_md_prepare` / `gpia_at_md_generate_attestation`. O consumidor do token não está resolvido (unknown).

### 3.4 API nativa clássica e `integrity_payload`

Strings em `libwhatsapp.so` (found): `WAJIntegrityGpiaStatusRequest`, `WAJIntegrityGpiaStatusRequestAttributes`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, e assinaturas JNI para `IntegrityManagerFactory.create(Context)`, `IntegrityTokenRequest.Builder` (`setNonce`, `setCloudProjectNumber`), `IntegrityManager.requestIntegrityToken`. O código nativo, portanto, conduz o Play Integrity (requisição clássica) via JNI por conta própria.

Sink Java (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

(2.27.2.2, found) `libwhatsapp.so` ainda tem todas as strings `WAJIntegrityGpiaStatusRequest*`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`, `safesignals/prepare` / `safesignals/generate` e `WASafeSignalsStub`; o sink Java em `JniBridge` (`integrity_payload`, `safety-net-attestation`, `sendAttestationResult`) está inalterado. A mesma biblioteca também carrega as strings `WAJIntegrityDataStore*`, `WAJIntegrityEncryptionUtils`, `WAJIntegrityHashUtils`, `_WAJIntegrityCreateEncryptedAES256CBC`, `_WAJIntegrityHashCreateFileSHABase64EncodedData` (presentes; se são novas em relação à 2.26.41.6 e o que protegem: unknown; propósito apenas pelos nomes, inferred).

A string de tipo de métrica `safety-net-attestation` é um rótulo legado; nenhuma API SafetyNet é usada (ver 10). A afirmação "o `WAJIntegrityGpiaStatusRequest` nativo produz a string `integrity_payload`" é **inferred** a partir dos nomes; a cadeia de chamadas dentro do código nativo stripped não foi rastreada. O que dispara uma requisição de status nativa (agenda do cliente vs requisição do servidor) é unknown.

Nativo lê ab-props através de `jnidispatchIII(feature, kind)`; IDs mapeados (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` retorna a string do ab-prop **10266** (padrão vazia). O propósito dessas props é unknown. (2.27.2.2: a prop 10266 ainda é lida em `JniBridge`; a tabela de mapeamento de `jnidispatchIII` não foi re-lida.)

### 3.5 Outros consumidores do Play Integrity

| Classe | Uso | Camada |
|-------|-----|------|
| família `JK4`, `KM0` | SDK reCAPTCHA Enterprise (`recaptcha.net`) com seu próprio `StandardIntegrityManager`; resultado vai para o parâmetro HTTP `recaptcha` (`K49.A0Z`) quando presente | found |
| `KLL`, `KLN`, `C42885In8`… | implementação de Play Core integrity empacotada (código de biblioteca) | found |

---

## 4. Biblioteca nativa WASafe

### 4.1 Lado Java

| Hook | Comportamento | Camada |
|------|-----------|------|
| `jnidispatchI(4)` | carrega `libwasafe.so` (`"wasafe"`), loga `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` em `UnsatisfiedLinkError` | found |
| `jnidispatchI(5)` | retorna a pref `runtime_override` de SharedPreferences `wsafeplatform_context`, senão a constante `1090327562` (mudou na 2.27.2.2: a constante é `1142674896` = `0x441bd5d0`) | found |
| Atributo WAM **15611** | a mesma constante, escrita como string `1090327562` nos atributos comuns (mudou na 2.27.2.2: string `1142674896`, definida em `X/OhJ`) | found |

O significado de `1090327562` é unknown (candidato: valor de runtime/tipo de detecção do WASafe, não verificado). (Resolvido na 2.27.2.2, found: `0x441bd5d0` é o build id do app. O mesmo literal está no construtor da string de versão `X/00X.A00()` ao lado de `"2.27.2.2"` e no campo `build_id` do construtor de relatório de erro `X/18P`. Portanto a "constante" muda a cada build, não é um tipo de detecção do WASafe, e 15611 reporta o build id. Que `1090327562` era o build id da 2.26.41.6 é inferred a partir disso, não verificado naquele build.)

### 4.2 `libwasafe.so` (14480 bytes, arm64, stripped; build 2.26.41.6, superado na 2.27.2.2, ver 4.2a)

Exports: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Imports: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) e `WASafeDepsCrypto*` de `libwasafedeps.so`.

| Função | Comportamento decompilado | Camada |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | armazena `x` (tipo de detecção) em uma global, limpa uma segunda global | found |
| `WASafeSignalsPrepare()` | escreve a constante de status `0x1092` em uma global; nenhum outro trabalho | found |
| `WASafeSignalsGetBase64EncodedData()` | passa os dados/tamanho do contexto por criptografia+base64 (`sub_6a00`) e retorna `{ptr, len}` | found |

Este build (2.26.41.6) de `libwasafe.so` não contém nenhuma coleta de sinais (não vale para a 2.27.2.2, ver 4.2a): nenhuma string de root, debugger, hook, emulador ou caminho de arquivo, e o único import de filesystem é `stat`. `libwhatsapp.so` também contém uma string `WASafeSignalsStub` e `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` com tags de log `safesignals/prepare` e `safesignals/generate` (found). De onde vêm os dados que são criptografados é unknown.

#### 4.2a `libwasafe.so` na 2.27.2.2: stub substituído por sondas reais (mudou na 2.27.2.2; evidência: delta de `native-libs/libwasafe.so` do research archive, `readelf`/`nm`, decompilação do Ghidra)

| Item | 2.26.49.6 (nota do research archive) | 2.27.2.2 | Camada |
|------|------------------------|----------|------|
| Tamanho | 12.960 B | 21.608 B, sha256 `3a1c8321...e7d9a6`, build-id `b9b9e586...22bb52f874e5` | found |
| Exports | 6 | os mesmos 6 nomes (`Configure`, `Create`, `GetBase64EncodedData`, `Prepare`, `Release`, `WASafeStatus`) | found |
| Novos imports de libc | | `getauxval`, `__system_property_get`, `strncmp`, `memcmp` (além de `stat`, `rand`, `srand`, `gettimeofday` vistos antes) | found |
| `WASafeSignalsPrepare` | stub, armazena `0x1092` | 0x444 bytes; recebe um argumento bitmask; com o bit 0 definido decodifica 14 strings e executa 10 verificações: comparações de propriedades de sistema (códigos `0x564d01`..`0x564d07`, quatro delas por um classificador de valor com blocklist de 7 tokens) e três sondagens de existência via `stat()` (`0x564d08`..`0x564d0a`); um acerto armazena seu código e incrementa um contador; sem acerto armazena `0x1092` como antes | found (estrutura) |
| Significado dos códigos | | a metade alta `0x564d` é ASCII "VM": lida como marcadores de detecção de máquina virtual / emulador | inferred |
| Nomes de propriedade, caminhos de arquivo, tokens | | criptografados em repouso, não decodificados | unknown |
| Proteção de strings | um decodificador (Feistel com chave FNV-1a) | duas variantes de decodificador com novas constantes (`WASafeSignalsCreate` 17 strings, `Prepare` 14, classificador 8) | found |
| `WASafeSignalsCreate` (0x738 B) | constrói um blob de texto de 240 bytes, 13 sondagens `stat`, 19 campos, palavra de estado por último | mesmo layout; o campo final agora carrega o resultado de Prepare, então o token criptografado reporta qual verificação disparou | found (ligação), inferred (significado) |
| Construtor `_INIT_0` | | lê `getauxval(AT_HWCAP)`; no Exynos 9810 (`ro.arch` começa com `exynos9810`) desabilita atômicos LSE; não é lógica de segurança | found / propósito inferred |
| Chave pública do servidor | constante de 32 bytes | idêntica byte a byte (prefixo sha256 `eb99a0d5`), movida para o offset de arquivo `0xe4b`; rotação em relação à 2.26.36.1 unknown | found |

Consequências: as afirmações de 4.2 "escreve a constante de status `0x1092` e não faz nenhum outro trabalho" e "nenhuma coleta de sinais" não valem mais para a 2.27.2.2, e a afirmação de ausência de 6.4 "sem strings de root/emulador no nativo" é enfraquecida (as strings são criptografadas em repouso, então a ausência de texto plano não prova nada). O que é o argumento passado a `Prepare` / `Configure` vindo de `libwhatsapp.so`, quais são as propriedades e caminhos, e se o servidor usa os códigos VM: unknown. Nada disso foi observado em um dispositivo.

### 4.3 `libwasafedeps.so`

Exports `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; imports mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Estrutura (found a partir de imports e nomes): chave efêmera aleatória, segredo compartilhado com uma chave pública do servidor, AES-GCM, base64. A curva e o KDF exatos não foram re-decompilados para este build; uma construção Curve25519 ECDH + AES-GCM é **inferred**. Valor e rotação da chave pública do servidor: unknown. (2.27.2.2, found: `libwasafedeps.so` tem 15.384 B e o mesmo sha256 do build 2.26.49.6; exporta as mesmas 8 funções `WASafeDepsCrypto*`, importa `mbedtls_gcm_*`, `ctr_drbg`, `entropy`, `platform_zeroize` e `MCIBase64EncodeURLSafeCreateASCIIString`, então a string de saída é base64 URL-safe. Se coincide com o binário 2.26.36.1 / 2.26.41.6: não comparado.)

#### 4.3a Construção decompilada de `WASafeDepsCryptoEncryptBase64` (evidência: decompilação com Ghidra em 2.26.36.1 de `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` foi decompilada (não apenas inferida por import/nome) em um extrato da 2.26.36.1 dessas duas bibliotecas. A frase "inferred" de 4.3 acima é superada para essa construção, que é **found**, estaticamente completa, sem uso de Frida/etapa em runtime:

| Etapa | Operação | Camada |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 bytes aleatórios, depois clampeados Curve25519 (AND-mask dos bits baixos com `0xf8`, OR do bit 6, limpeza do bit mais alto) → escalar privado efêmero X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → chave pública efêmera X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH X25519 com a chave pública do servidor fornecida pelo chamador (`WASafeDepsCryptoInputSetServerPublicKey`) → segredo compartilhado; o escalar efêmero é então zerado via `mbedtls_platform_zeroize` | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM criptografa os dados de sinal (`WASafeDepsCryptoInputSetData`) sob uma chave derivada do segredo compartilhado; tamanho de entrada limitado a `< 0x2801` (10241 bytes) | found |
| 5 | Saída = `ephemeral_pub ‖ texto cifrado AES-GCM+tag`, codificada em base64 — o valor que `WASafeSignalsGetBase64EncodedData` (4.2) retorna como token | found |

Nomes de função são como decompilados (`FUN_0010597c` etc. são nomes automáticos do Ghidra naquele extrato, não resolvidos para um símbolo de biblioteca). Ainda abertos neste build, não resolvidos pelo acima e não reafirmados como found: o KDF do segredo compartilhado X25519 para a chave AES-GCM, a derivação do nonce do GCM, e o valor/rotação da chave pública do servidor (todos unknown, igual a 4.3). Os sinais concretos do dispositivo criptografados por essa construção e os valores do enum `WASafeDetectionType` também são unknown — o `WASafeSignalsPrepare` deste build é um stub (4.2, "escreve a constante de status `0x1092` em uma global; nenhum outro trabalho"), então nenhuma coleta de sinais foi observada para decompilar; um build mais completo ou dados fornecidos pelo chamador via `...SetData` poderiam carregar os bytes de sinal reais, não este. (Mudou na 2.27.2.2: `Prepare` não é mais um stub, ver 4.2a; a decompilação da 36.1 de `libwasafedeps.so` ainda deve valer porque essa biblioteca é idêntica byte a byte ao build 2.26.49.6, mas a identidade 36.1-para-49.6 não foi verificada.)

---

## 5. Auto-verificação de assinatura do app e origem de instalação

### 5.1 Portão (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window (2.27.2.2: 270200200 .. 270200208, `X/1dT`)
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

A janela de versão começa no `versionCode` deste build (264100600). O resultado é cacheado em uma estática. (2.27.2.2, found: a janela é `0x101aed88`..`0x101aed90` = 270200200..270200208 = `versionCode` deste build e +8, então ela de novo rotaciona a cada build; a string SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k` está inalterada. O gate é `X/1dT.A00`, resultado 1 somente quando a janela e o SHA-1 coincidem.)

### 5.2 Verificador (`C27965CCj.A00(pkg, certBytes)`)

| Etapa | Comportamento | Camada |
|------|-----------|------|
| 1 | Nome do pacote mascarado com XOR usando uma chave de 5 bytes e comparado com dois arrays de bytes embutidos que decodificam para `com.whatsapp` e `com.whatsapp.w4b` | found |
| 2 | Se o pacote não for nenhum dos dois: retorna `true` imediatamente | found |
| 3 | Senão, SHA-256 dos bytes do certificado, mascarado com XOR e comparado com dois valores embutidos de 32 bytes; correspondência -> `false`, não correspondência -> `true` | found |

A decompilação deste método falhou; as etapas foram lidas a partir do dump de instruções. (2.27.2.2: o verificador é `X/MKi.A00(pkg, certBytes)`, cert via `X/JQL.A00`; as comparações de pacote com máscara XOR e SHA-256 ainda estão lá. Os valores embutidos não foram re-comparados.)

### 5.3 Consumidor

Dentro de `initializeCommonAttributes` do WAM (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```


(2.27.2.2, found: mesma lógica em `X/OhJ`: `1dT.A00` = 1, então `MKi.A00` verdadeiro dá 0, falso dá 1; o atributo comum 6251 é definido ali, ao lado de 10255 e 15611.)
Então **6251 = 1** significa "certificado de assinatura corresponde aos valores embutidos do WhatsApp" (found); 0 significa não correspondência ou build fora da janela (found). O valor é apenas reportado em telemetria. Nada no cliente reage a ele (nenhum caminho de código encontrado que leia o resultado para bloquear ou degradar). Uso no servidor: unknown.

### 5.4 Origem de instalação

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, senão `getInstallerPackageName`) comparado com `com.android.vending` (`C18970md`, `RunnableC29340CoR`): armazenado no future `CHH.A01`. Reportado como atributo WAM **10255** e como `install_source_official` em conjuntos de atributos de logging (`HO4`, `C08650Nr`, `AbstractC35718FdU`). Também o campo `install_source` de `C0Fp` (`wam_daily`). Usos separados da mesma comparação selecionam o instalador do módulo Voltron (`AbstractC12860bs`) (found). O resultado é telemetria mais roteamento de download de módulo; nenhuma aplicação (enforcement) encontrada. (2.27.2.2, found: o atributo 10255 é definido em `X/OhJ` a partir do future `X/0xE.A01` e `OhJ` contém o literal `com.android.vending`. `getInstallerPackageName` agora é chamado a partir de 15 arquivos smali, incluindo `WhatsAppLibLoader` (log `load-startup-libs: install source`), `com.facebook.common.dextricks.DexStoreUtils` e 13 classes `X/*` obfuscadas, 7 delas com o literal `com.android.vending`. O que uma divergência dispara ali: unknown; nenhuma aplicação (enforcement) encontrada.)

---

## 6. Sinais de root, emulador e cliente modificado

### 6.1 Flags de dispositivo do `wam_daily`

`C0Fp` é o evento `wam_daily` (`getEventNameForFalco()`); seus campos abaixo são preenchidos em `Cdt` (smali). Reportado, não aplicado (found).

| Campo | Fonte | Camada |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` (2.27.2.2: `X/00P.A0H(telephony helper)`) | found |
| `is_using_custom_rom` | `C00L.A0B()` (strings de kernel/fabricante/display: cyanogen, debug, Darky, XDAndroid, MIUI…) (2.27.2.2: `X/00P.A0D()`, mesma lista de strings) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` tem sucesso (2.27.2.2: o literal `org.acra.ACRA` ainda está em `X/OXo`, `X/18P`, `X/Nc7`) (classe ausente deste APK; tipicamente empacotada por clientes de terceiros) | found (verificação); "tipicamente empacotada" inferred |
| `is_genymotion` | sondagem de pacote pela região `com.genymotion.superuser` em `Cdt`; condição exata parcialmente rastreada (2.27.2.2, `X/OXo`: verdadeiro quando o arquivo `/dev/com.genymotion.superuser.daemon` existe ou o pacote `com.genymotion.superuser` está instalado) | found (sondagem), lógica inferred na 2.26.41.6; found na 2.27.2.2 |
| `is_monkeyrunner_running` | fonte não resolvida (2.27.2.2, `X/OXo`: executa `ps` via `Runtime.exec` e procura `com.android.commands.monkey` na saída) | unknown na 2.26.41.6; found na 2.27.2.2 |
| `google_play_services_available`, `google_play_services_version`, `install_source` | presentes no mesmo evento | found |

### 6.2 Heurística de root `C00L.A0F`

Estática cacheada. Verdadeiro quando qualquer um de: `Build.TAGS` contém `test-keys`; `/system/app/Superuser.apk` existe; executável `su` em `/system/bin/su` ou `/system/xbin/su` (`canExecute`), com logging extra `app/dly`; produto/modelo/fabricante parecido com emulador (`sdk`) ou sem SIM/telephony (a flag `z` é usada apenas para o sufixo do log, found). Helpers relacionados: `A0C` emulador (`generic` marca/dispositivo, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` automação de teste (propriedade de sistema `fb.running_sapienz`).

(Mudou na 2.27.2.2, found: os quatro helpers foram para `X/00P` com novas letras: root `A0H`, emulador `A0E`, ROM customizada `A0D`, automação de teste `A0F`. As verificações de root de `A0H` são as mesmas (`test-keys`, `/system/app/Superuser.apk`, `/system/bin/su`, `/system/xbin/su`, log `app/dly `). A lista de emulador cresceu: além das strings acima agora também casa `unknown`, `sdk_google`, `sdk`, `sdk_x86`, `sdk_gphone64_arm64`, `vbox86p`, `emulator`, `simulator`. A lista de ROM customizada ainda tem `cyanogen`, `debug`, `Darky`, `XDAndroid`, `MIUI` e mais. Contra quais campos de Build as strings de emulador são comparadas não foi re-lido.)

### 6.3 Onde `A0F` é consumido

| Consumidor | Uso | Camada |
|----------|-----|------|
| construtor de relatório de depuração `C10V` | adiciona `DC-RTED` (root) e `DC-BACRM` (ROM customizada) ao texto de diagnóstico | found |
| mapa de diagnóstico de fale-conosco `C1Z` | chave `diagnostic` = `rted ` (e `nw-wap ` se `org.acra.ACRA` estiver presente) | found |
| `C28049CFz` (estado do fluxo de verificação) | contexto de fale-conosco `register-phone-rtd` na tela de número de telefone | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector` escreve a flag de root (`test-keys`, `Superuser.apk`, `su` no `PATH`) em relatórios de crash | found |

(2.27.2.2: consumidores re-resolvidos como `X/18P` (`DC-RTED ` via `A0H`, `DC-BACRM ` via `A0D`), `X/Nc7` (`rted `, `nw-wap `), `X/NvK` (`register-phone-rtd`), `X/WaB` (crash reporter `ExtraDeviceInfoCollector`, `lacrima`), `X/OXo` -> `MpA` (`wam_daily`). Novos pontos de chamada de `A0F` (automação de teste) existem em `X/NbW`, `X/MKX`, `ChatTransferActivity` e `SettingsGoogleDrive`; o que fazem com ele não foi lido.)

Nenhum destes bloqueia registro ou mensagens (found: nenhum branch encerra o fluxo por esses booleans). Se o servidor pondera as flags de `wam_daily`: unknown.

### 6.4 Não encontrado

| Verificação | Resultado |
|-------|--------|
| Strings de Magisk, Xposed (`de.robv`), Substrate, Frida no código do WhatsApp (`libwhatsapp.so`, Java) | não encontrado (2.27.2.2: não re-varrido; enfraquecido porque a nova `libwasafe.so` decodifica suas strings em runtime, 4.2a) |
| Auto-verificação de `ro.kernel.qemu`, `FLAG_DEBUGGABLE` | não encontrado |
| Lista de pacotes banidos para clientes modificados nomeados (GB, FM, Plus) | não encontrado (2.27.2.2: não re-varrido) |
| Auto-verificação de CRC de dex / asset | não encontrado nesta passagem (não pesquisado exaustivamente) |
| Verificação de chave com suporte de hardware (`KeyInfo.isInsideSecureHardware`) no próprio código de atestação do WhatsApp | não encontrado (apenas em classes de biblioteca `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | não encontrado em nenhum lugar do APK (Java, smali, assets, nativo) (2.27.2.2: `FetchIntegritySignals` e `IntegrityChallengeResponse` continuam ausentes da árvore do apktool segundo a re-checagem do research archive; o terceiro nome não foi re-pesquisado; ausência na árvore não é evidência de que não existam no lado do servidor ou web) |
| API `SafetyNet` | não encontrado (2.27.2.2: `safety-net-attestation` continua sendo apenas um rótulo de métrica em `JniBridge`) |

`isDebuggerConnected` aparece apenas no detector de ANR (`SigquitBasedANRDetector`) e em helpers de crash.

---

## 7. Feature flags e ab-props

| ID | Valor / padrão | Controla |
|----|-----------------|----------|
| **1934** | `true` | portão principal do blacknoise (`C25730yT.A06`) |
| **1935** | `true` | envia a stanza `keystore_attestation` após conectar |
| **2067** | 86400 | segundos mínimos entre envios de stanza |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | base do alias de chave |
| **2075** | `SHA256withECDSA` | algoritmo de assinatura |
| **2076** | `EC` | algoritmo de chave |
| **2078** | 32 | tamanho do nonce aleatório |
| **2079** | 86400 | validade do certificado e segundos de renovação dinâmica |
| **2427** | 600 | segundos mínimos entre regenerações dinâmicas |
| **4878** | 600 | segundos de renovação estática |
| **2863** / **2864** | 1000 / 5 | base de backoff em tempo de registro (ms) / tentativas |
| **4696** | 1880 | espera de registro por atestação (ms) |
| **3753** | `false` | parâmetro `gpia` de registro |
| **4263** | 1800 | timeout da requisição `gpia` |
| **6430** | `true` | pré-aquecimento de atestação de companion (`H1K`) |
| **6431** | 600000 | idade do cache de atestação de companion (ms) |
| **6433** / **6434** | 5 / 1000 | tentativas / timeout do gerenciador de lifetime de atestação de companion |
| **7217** | 1 | módulo do bucket de atestação de companion |
| **7006** | `false` | pré-aquecimento de Play Integrity de companion (`H1J`) |
| **7007** | 21600000 | idade do cache de token de companion (ms) |
| **7009** / **7010** | 5 / 1000 | tentativas / timeout de Play Integrity de companion |
| **10266** | string vazia | string entregue ao nativo via `jnidispatchO(1)` |
| **26215** | `false` | caminho alternativo de verifySecurityCode em `K49` (não específico de integridade) |

Os padrões são os valores compilados; o servidor pode sobrescrever ab-props (found: tabela de props; valores do servidor unknown).

Verificação da 2.27.2.2 (found para os ids, padrões não re-lidos): os ids 1934, 1935, 2067, 2074, 2075, 2076, 2078, 2079, 2427, 2863, 2864, 3753, 4263, 4696, 4878, 6430, 6431, 6433, 6434, 7006, 7007, 7009, 7010, 7217, 10266 e 26215 ainda ocorrem nas classes de integridade listadas em 1.1 (`X/18X`, `X/2HN`, `X/O52`, `X/Oje`, `X/OjV`, `X/Oh2`, `JniBridge`, os clientes Gpia). Os ids de prop não foram renumerados; nenhum id da tabela foi encontrado movido. A propriedade das props de companion (classes mescladas `Oje`/`OjV`) não está resolvida para uma única feature. Novas vizinhas 6432 e 7008 ocorrem ao lado das props de companion (significado unknown).

---

## 8. Casos de erro

| Sintoma | Causa | Correção / observação |
|---------|-------|-----------|
| Nenhuma stanza `keystore_attestation` | prop 1934 ou 1935 falsa; enviada nos últimos 2067 s; cadeia nula | por design |
| Relatório de erro `attestation-creation` | geração de chave falhou (`ProviderException`, sem TEE) | tentado novamente depois, limitado por 2427 |
| `attestation-nocertchain` | `getCertificateChain` falhou ou veio vazio | – |
| `attestation-nosign` | `A07` chamado sem entrada de chave estática | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts` dentro de 600 s | esperar |
| `blacknoise: not boostrapped for reg` | `C25810yb.A00` falso no momento do registro | atestação ignorada para aquele registro |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | sem rede / > 5 preparos por 60 s / não preparado / timeout / sem chave estática | códigos internos (`JCX`) |
| `gpia` ausente na requisição de registro | prop 3753 falsa ou requisição falhou (resultado nulo colocado como vazio) | ver 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | apenas logado (2.27.2.2: a string `JniCallbacksAndroidIntegrity/WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` ainda está em `JniBridge`) |
| Atributo de assinatura 6251 = 0 | APK re-assinado, certificado diferente, ou build fora de `264100600..264100608` (2.27.2.2: `270200200..270200208`) | apenas telemetria |

---

## 9. Clientes Baileys / de protocolo

| Item | Afirmação | Camada |
|------|-----------|------|
| Verificações do lado do app | Um cliente puramente de protocolo nunca executa nenhum do código acima | found (por definição) |
| Stanzas `keystore_attestation` / `integrity_payload` | Um cliente que as omite simplesmente não as envia; se o servidor rejeita, limita ou marca tais contas: unknown | unknown |
| Parâmetro `gpia` de registro | Opcional por padrão (prop 3753 `false`); aplicação do lado do servidor por região/conta: unknown | unknown |
| Forjar atestação | A cadeia deve estar enraizada em raízes de hardware/Google e carregar o desafio; nenhum segredo do cliente para copiar, a validação vive no servidor | inferred |
| Risco conhecido | A política do lado do servidor depende de dados que este relatório não pode observar (comportamento, idade da conta) | unknown |

Correção: nenhuma derivável estaticamente. Enviar valores fabricados não é suportado por nenhuma evidência encontrada aqui.

---

## 10. Distinções importantes

| Não confundir | Fato |
|----------------|------|
| string de métrica `safety-net-attestation` vs SafetyNet | apenas um rótulo; o payload vem do Play Integrity; nenhuma API SafetyNet existe no código |
| `keystore_attestation` vs `integrity_payload` | stanzas diferentes: cadeia de certificados DER (bytes) vs string de token Play Integrity; produtores diferentes (Java/Keystore vs nativo/Play) |
| `gpia` Java (API padrão, hash da requisição) vs GPIA nativo clássico | APIs e sinks diferentes (parâmetro HTTP vs `<ib>`); construção do nonce da variante nativa não rastreada |
| Atestação estática vs dinâmica | alias estático `..._static` (registro), alias dinâmico (pós-conexão, companion, passkey) |
| Nonce | chave pública estática do cliente em três consumidores; bytes do servidor no consumidor de passkey |
| `blacknoise` vs WASafe | atestação do Keystore (Java) vs biblioteca nativa de blob criptografado |
| WASafe vs "signals" | o `libwasafe.so` da 2.26.41.6 não coleta nada; o nome sugere sinais, o código não. Mudou na 2.27.2.2: `Prepare` agora executa sondagens de propriedade de sistema e `stat` (4.2a), então o nome não é mais enganoso; o conjunto de sinais ainda é unknown |
| 6251 vs 10255 | correspondência de assinatura vs instalador do Play |
| `is_whatsapp_plus_user` vs uma allowlist de cliente modificado | uma única sondagem reflexiva de classe; nenhuma allowlist existe |
| `integrityai`, `bizintegritysignals` | recursos de conteúdo / segurança de negócios (detecção de scam, UI de sinais de negócios), não atestação do cliente |
| Build id vs valor do WASafe | 2.27.2.2: o atributo 15611 e o padrão de `jnidispatchI(5)` são o build id do app `1142674896`, não um tipo do WASafe |
| WFAC / `waffle` | UI de ban e vinculação de conta, não um componente de atestação |
| Reporte vs aplicação | todos os resultados de root, emulador, assinatura e instalador encontrados são telemetria ou texto de suporte |

---

## 11. Componentes relacionados que não são client attestation

| Componente | Fatos | Camada |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, download de modelo (`IntegrityAiModelDownloadCoordinator`, tier do dispositivo), UI de opt-in `ScamDetectionSettingsActivity`; tag de armazenamento de resultado `IntegrityAi/ScamDetectionResultStore`; um classificador nativo chamado `kaleidoscope` não foi re-verificado neste build (2.27.2.2: segundo o research archive, `kaleidoscope` em `librust.so` se lê como um validador de tipo de arquivo de anexo, validadores zip/gz/PDF/`was` e correspondência jpeg/png, sem strings de ban/scam/phishing; "não é um classificador de integridade" é inferred; `review/ScamVerdictReviewWorker` lê a tabela `integrity_analysis_result`, rótulos e ações condicionadas unknown) | found (estrutura); parte nativa unknown |
| `com.whatsapp.bizintegritysignals` | buscador e gerenciador GraphQL para sinais de integridade de negócios exibidos na UI | found |
| `com.whatsapp.waffle.wfac` | UI de decisão de ban (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` e correlatos | vinculação de conta, SSO, crossposting, verificação de idade (diretórios da 2.27.2.2: accountlinking, age, api, clientcacheprivate, companions, crossposting, deeplink, foagraph, foalinking, integration, reglinkingupsell, sso, wfac; `clientcacheprivate` e `foalinking` podem ser novos, propósito unknown) | found |

---

## 12. Fluxo de ponta a ponta

Os ids de classe no diagrama são da 2.26.41.6; os equivalentes da 2.27.2.2 estão em 1.1. O formato do fluxo não foi re-rastreado de ponta a ponta na 2.27.2.2; as mudanças são os clientes Gpia substituindo `C45007Jkc`, o valor `gpia` como `byte[]`, o assinante chamável via JNI (2.4) e o WASafe sem stub (4.2a).

```
[Registration screens: RegisterPhone / VerifyPhoneNumber]
    │  C45007Jkc.A00  prepareIntegrityToken (cloud project 293955441834, tag register_phone / verify_phone)
    │  K49.A0s  "regtime_ka": C25730yT.A03(static)  nonce = static pubkey
    │      └── JniBridge.jvidispatchIOO(1, ctx, chain)  ──►  [native wamsys]  (use unknown)
    ▼
[K49 HTTP: exist / verifySecurityCode]
    │  if ab-prop 3753:  gpia = standard-API token, requestHash = b64(static pubkey)
    ▼
[WA registration server]  (validation not observed)

[Connected session]
    │  handleConnected ─► job "sendKeystoreAttestation"
    │  ab-props 1934 && 1935, once per 86400 s
    │  C25730yT.A03(dynamic, nonce = static pubkey) ─ AndroidKeyStore EC key, challenge = ts ‖ 0x1F ‖ nonce
    ▼
<ib><keystore_attestation>DER chain, root first</keystore_attestation></ib>
    ▼
[WA server]  (use unknown)

[Native libwhatsapp]  WAJIntegrityGpiaStatusRequest ─► classic IntegrityManager via JNI   (inferred link)
    │  JniBridge callback sendAttestationResult
    ▼
<ib><integrity_payload>token</integrity_payload></ib>   (node code 194)
    ▼
[WA server]  (use unknown)

[Companion pairing]
    │  C0YS startcompanionreg ─► H1K (chain cache) + H1J (GPIA token, tag md-pairing)
    ▼  consumer of cached bytes/token: unknown

[Telemetry, daily and common attributes]
    │  6251 signature match, 10255 Play installer, 15611 wasafe constant
    │  wam_daily: is_rooted, is_genymotion, is_using_custom_rom, is_whatsapp_plus_user, install_source
    ▼
[WA server]  (use unknown)
```

---

## 13. Desconhecidos

| Pergunta | Por que é desconhecido |
|----------|-------------|
| Validação e aplicação no servidor de qualquer token | lado do servidor, nenhum tráfego observado |
| O que dispara `WAJIntegrityGpiaStatusRequest` nativo e como o nonce é construído | código nativo stripped não rastreado (decompilador para a biblioteca grande indisponível aqui) |
| De onde vêm os dados de entrada do WASafe e o que `1090327562` significa | nenhum produtor encontrado nos nativos stripped. 2.27.2.2: o número é o build id do app (4.1), resolvido; a origem dos dados permanece unknown (`Create` constrói seu próprio blob de 240 bytes, 4.2a) |
| Derivação da chave AES-GCM a partir do segredo compartilhado X25519 do WASafe (KDF) e derivação do nonce do GCM (4.3a) | não re-decompilado; corpos de função após a etapa ECDH não rastreados |
| Valor/rotação da chave pública do servidor do WASafe (4.3a) | fornecida pelo chamador via `WASafeDepsCryptoInputSetServerPublicKey`, nenhum produtor encontrado |
| Sinais concretos do dispositivo do WASafe e valores do enum `WASafeDetectionType` (4.3a) | 2.26.41.6: `WASafeSignalsPrepare` é um stub (4.2). 2.27.2.2: existem sondas reais (4.2a), mas seus nomes de propriedade, caminhos de arquivo e tokens são criptografados em repouso e não decodificados; os argumentos reais de `Configure` / `Prepare` vindos de `libwhatsapp.so` não foram lidos |
| Uso no servidor dos códigos VM do WASafe `0x564d01`..`0x564d0a` (4.2a) | sem evidência do servidor; a leitura "VM" é inferred a partir da metade alta ASCII |
| Uso nativo dos bytes de atestação em tempo de registro | apenas a entrada JNI (`jvidispatchIOO(1)`) é visível |
| Consumidores da cadeia cacheada do `H1K` e do token do `H1J` | pontos de chamada não resolvidos no código decompilado |
| Significado do ab-prop 10266 e dos IDs de feature do `jnidispatchIII` | apenas valores |
| Fonte de `is_monkeyrunner_running`, condição exata de `is_genymotion` | não rastreado na 2.26.41.6; rastreado na 2.27.2.2 (a saída de `ps` contém `com.android.commands.monkey`; arquivo ou pacote do daemon Genymotion, 6.1) |
| Chamadores de `C25730yT.A07` (assinatura) | nenhum encontrado na 2.26.41.6; possíveis lacunas de decompilação. 2.27.2.2: chamadores encontrados (`JniBridge.jnidispatchOO` case 4, `X/NrS`, 2.4); o payload nativo assinado e o destino da assinatura são unknown |
| Se existe alguma aplicação para as flags de telemetria | nenhum branch do cliente encontrado; servidor unknown |
