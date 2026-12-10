<!-- src-sha1: 5b13c3f7b36a9c8020c6b30e797517ca2cfae4d1 -->
# WhatsApp Client Integrity — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-17
**Escopo:** integridade e atestação do cliente Android — atestação de chave do Keystore ("blacknoise"), Play Integrity (API Java padrão e API nativa clássica), biblioteca nativa de token WASafe, stanzas `integrity_payload` / `keystore_attestation`, parâmetro de registro `gpia`, auto-verificação de assinatura do app, flag de origem de instalação, telemetria de root / emulador / cliente modificado (`wam_daily`), o que é bloqueado vs apenas reportado, o que permanece desconhecido

---

## 1. O que é "client integrity" neste build

Não existe um único portão (gate). O cliente produz várias provas e sinais independentes; cada um deles é criado no dispositivo e enviado ao servidor. Nenhum código do lado cliente foi encontrado que se recuse a executar em um cliente modificado, com root ou re-assinado. Todas as afirmações são de análise estática do APK decompilado (`versionCode 264100600`). Camadas (tiers): **found** = lido no código, **inferred** = deduzido, **unknown** = não resolvível estaticamente.

Nomes obfuscados são por build e foram re-resolvidos a partir de strings estáveis na 2.26.41.6.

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
| Helpers de root / emulador | `C00L` | `A0F` root, `A0C` emulador, `A0B` ROM customizada, `A0D` automação de teste |

---

## 2. Atestação de chave do Keystore ("blacknoise")

### 2.1 Geração de chave (`C25730yT.A02`)

Tudo controlado pelo ab-prop **1934** (`A06()`, padrão `true`).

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

`Signature.getInstance(prop 2075)` sobre um payload fornecido pelo chamador com a chave estática. Entrada de chave ausente -> `attestation-nosign` "cannot sign payload, att pair missing". Chamadores de `A07` não foram encontrados no código decompilado (possíveis lacunas de decompilação); para onde uma assinatura seria enviada é unknown.

### 2.5 Quatro consumidores da cadeia

| # | Gatilho | Modo | Nonce | Sink | Camada |
|---|---------|------|-------|------|------|
| 1 | Servidor conectado (`handleConnected` no handler de conexão, nome do job `sendKeystoreAttestation`) | dinâmico (`C02U.A00`) | chave pública estática do cliente (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` via `C10140Tq.A0X(node, 6)` | found |
| 2 | Registro (`K49.A0s`, job `regtime_ka`, runnable `KZ2` case 39) | estático (`C02U.A01`) | chave pública estática do cliente | `JniBridge.jvidispatchIOO(1, ctx, chain)` para o nativo, com retry/backoff (ab-props **2863** 1000 ms, **2864** 5 tentativas); `K49.A0s` espera até ab-prop **4696** (1880 ms) quando solicitado | found (uso nativo unknown) |
| 3 | Início de registro de companion (`C0YS` `startcompanionreg` -> `H1K.A00`) | dinâmico | chave pública estática do cliente | cacheado em `H1K` (campo `A02`), renovado por um helper estilo `KeyAttestationLifetimeManager`; controlado pelos ab-props **6430** (padrão `true`), **7217** (bucket), intervalo **6431** (600000 ms), tentativas **6433**/**6434** | found (cache); consumidor dos bytes cacheados não resolvido: unknown |
| 4 | API de servidor de passkey (`I16` case 18, `PasskeyServerApiImpl`) | dinâmico | bytes fornecidos pelo servidor | retornado ao chamador do passkey | found (o que o chamador faz é unknown) |

Portão da stanza para #1: `A06()` e ab-prop **1935** (padrão `true`), e no máximo uma vez por ab-prop **2067** segundos (padrão 86400), armazenado na pref `ka_stanza_sent_ts`. Uma cadeia nula loga `blacknoise: got null attestation chain in custom stanza` e nada é enviado (found).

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

A string de tipo de métrica `safety-net-attestation` é um rótulo legado; nenhuma API SafetyNet é usada (ver 10). A afirmação "o `WAJIntegrityGpiaStatusRequest` nativo produz a string `integrity_payload`" é **inferred** a partir dos nomes; a cadeia de chamadas dentro do código nativo stripped não foi rastreada. O que dispara uma requisição de status nativa (agenda do cliente vs requisição do servidor) é unknown.

Nativo lê ab-props através de `jnidispatchIII(feature, kind)`; IDs mapeados (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` retorna a string do ab-prop **10266** (padrão vazia). O propósito dessas props é unknown.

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
| `jnidispatchI(5)` | retorna a pref `runtime_override` de SharedPreferences `wsafeplatform_context`, senão a constante `1090327562` | found |
| Atributo WAM **15611** | a mesma constante, escrita como string `1090327562` nos atributos comuns | found |

O significado de `1090327562` é unknown (candidato: valor de runtime/tipo de detecção do WASafe, não verificado).

### 4.2 `libwasafe.so` (14480 bytes, arm64, stripped)

Exports: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Imports: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) e `WASafeDepsCrypto*` de `libwasafedeps.so`.

| Função | Comportamento decompilado | Camada |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | armazena `x` (tipo de detecção) em uma global, limpa uma segunda global | found |
| `WASafeSignalsPrepare()` | escreve a constante de status `0x1092` em uma global; nenhum outro trabalho | found |
| `WASafeSignalsGetBase64EncodedData()` | passa os dados/tamanho do contexto por criptografia+base64 (`sub_6a00`) e retorna `{ptr, len}` | found |

Este build de `libwasafe.so` não contém nenhuma coleta de sinais: nenhuma string de root, debugger, hook, emulador ou caminho de arquivo, e o único import de filesystem é `stat`. `libwhatsapp.so` também contém uma string `WASafeSignalsStub` e `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` com tags de log `safesignals/prepare` e `safesignals/generate` (found). De onde vêm os dados que são criptografados é unknown.

### 4.3 `libwasafedeps.so`

Exports `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; imports mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Estrutura (found a partir de imports e nomes): chave efêmera aleatória, segredo compartilhado com uma chave pública do servidor, AES-GCM, base64. A curva e o KDF exatos não foram re-decompilados para este build; uma construção Curve25519 ECDH + AES-GCM é **inferred**. Valor e rotação da chave pública do servidor: unknown.

#### 4.3a Construção decompilada de `WASafeDepsCryptoEncryptBase64` (evidência: decompilação com Ghidra em 2.26.36.1 de `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` foi decompilada (não apenas inferida por import/nome) em um extrato da 2.26.36.1 dessas duas bibliotecas. A frase "inferred" de 4.3 acima é superada para essa construção, que é **found**, estaticamente completa, sem uso de Frida/etapa em runtime:

| Etapa | Operação | Camada |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 bytes aleatórios, depois clampeados Curve25519 (AND-mask dos bits baixos com `0xf8`, OR do bit 6, limpeza do bit mais alto) → escalar privado efêmero X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → chave pública efêmera X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH X25519 com a chave pública do servidor fornecida pelo chamador (`WASafeDepsCryptoInputSetServerPublicKey`) → segredo compartilhado; o escalar efêmero é então zerado via `mbedtls_platform_zeroize` | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM criptografa os dados de sinal (`WASafeDepsCryptoInputSetData`) sob uma chave derivada do segredo compartilhado; tamanho de entrada limitado a `< 0x2801` (10241 bytes) | found |
| 5 | Saída = `ephemeral_pub ‖ texto cifrado AES-GCM+tag`, codificada em base64 — o valor que `WASafeSignalsGetBase64EncodedData` (4.2) retorna como token | found |

Nomes de função são como decompilados (`FUN_0010597c` etc. são nomes automáticos do Ghidra naquele extrato, não resolvidos para um símbolo de biblioteca). Ainda abertos neste build, não resolvidos pelo acima e não reafirmados como found: o KDF do segredo compartilhado X25519 para a chave AES-GCM, a derivação do nonce do GCM, e o valor/rotação da chave pública do servidor (todos unknown, igual a 4.3). Os sinais concretos do dispositivo criptografados por essa construção e os valores do enum `WASafeDetectionType` também são unknown — o `WASafeSignalsPrepare` deste build é um stub (4.2, "escreve a constante de status `0x1092` em uma global; nenhum outro trabalho"), então nenhuma coleta de sinais foi observada para decompilar; um build mais completo ou dados fornecidos pelo chamador via `...SetData` poderiam carregar os bytes de sinal reais, não este.

---

## 5. Auto-verificação de assinatura do app e origem de instalação

### 5.1 Portão (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

A janela de versão começa no `versionCode` deste build (264100600). O resultado é cacheado em uma estática.

### 5.2 Verificador (`C27965CCj.A00(pkg, certBytes)`)

| Etapa | Comportamento | Camada |
|------|-----------|------|
| 1 | Nome do pacote mascarado com XOR usando uma chave de 5 bytes e comparado com dois arrays de bytes embutidos que decodificam para `com.whatsapp` e `com.whatsapp.w4b` | found |
| 2 | Se o pacote não for nenhum dos dois: retorna `true` imediatamente | found |
| 3 | Senão, SHA-256 dos bytes do certificado, mascarado com XOR e comparado com dois valores embutidos de 32 bytes; correspondência -> `false`, não correspondência -> `true` | found |

A decompilação deste método falhou; as etapas foram lidas a partir do dump de instruções.

### 5.3 Consumidor

Dentro de `initializeCommonAttributes` do WAM (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

Então **6251 = 1** significa "certificado de assinatura corresponde aos valores embutidos do WhatsApp" (found); 0 significa não correspondência ou build fora da janela (found). O valor é apenas reportado em telemetria. Nada no cliente reage a ele (nenhum caminho de código encontrado que leia o resultado para bloquear ou degradar). Uso no servidor: unknown.

### 5.4 Origem de instalação

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, senão `getInstallerPackageName`) comparado com `com.android.vending` (`C18970md`, `RunnableC29340CoR`): armazenado no future `CHH.A01`. Reportado como atributo WAM **10255** e como `install_source_official` em conjuntos de atributos de logging (`HO4`, `C08650Nr`, `AbstractC35718FdU`). Também o campo `install_source` de `C0Fp` (`wam_daily`). Usos separados da mesma comparação selecionam o instalador do módulo Voltron (`AbstractC12860bs`) (found). O resultado é telemetria mais roteamento de download de módulo; nenhuma aplicação (enforcement) encontrada.

---

## 6. Sinais de root, emulador e cliente modificado

### 6.1 Flags de dispositivo do `wam_daily`

`C0Fp` é o evento `wam_daily` (`getEventNameForFalco()`); seus campos abaixo são preenchidos em `Cdt` (smali). Reportado, não aplicado (found).

| Campo | Fonte | Camada |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` | found |
| `is_using_custom_rom` | `C00L.A0B()` (strings de kernel/fabricante/display: cyanogen, debug, Darky, XDAndroid, MIUI…) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` tem sucesso (classe ausente deste APK; tipicamente empacotada por clientes de terceiros) | found (verificação); "tipicamente empacotada" inferred |
| `is_genymotion` | sondagem de pacote pela região `com.genymotion.superuser` em `Cdt`; condição exata parcialmente rastreada | found (sondagem), lógica inferred |
| `is_monkeyrunner_running` | fonte não resolvida | unknown |
| `google_play_services_available`, `google_play_services_version`, `install_source` | presentes no mesmo evento | found |

### 6.2 Heurística de root `C00L.A0F`

Estática cacheada. Verdadeiro quando qualquer um de: `Build.TAGS` contém `test-keys`; `/system/app/Superuser.apk` existe; executável `su` em `/system/bin/su` ou `/system/xbin/su` (`canExecute`), com logging extra `app/dly`; produto/modelo/fabricante parecido com emulador (`sdk`) ou sem SIM/telephony (a flag `z` é usada apenas para o sufixo do log, found). Helpers relacionados: `A0C` emulador (`generic` marca/dispositivo, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` automação de teste (propriedade de sistema `fb.running_sapienz`).

### 6.3 Onde `A0F` é consumido

| Consumidor | Uso | Camada |
|----------|-----|------|
| construtor de relatório de depuração `C10V` | adiciona `DC-RTED` (root) e `DC-BACRM` (ROM customizada) ao texto de diagnóstico | found |
| mapa de diagnóstico de fale-conosco `C1Z` | chave `diagnostic` = `rted ` (e `nw-wap ` se `org.acra.ACRA` estiver presente) | found |
| `C28049CFz` (estado do fluxo de verificação) | contexto de fale-conosco `register-phone-rtd` na tela de número de telefone | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector` escreve a flag de root (`test-keys`, `Superuser.apk`, `su` no `PATH`) em relatórios de crash | found |

Nenhum destes bloqueia registro ou mensagens (found: nenhum branch encerra o fluxo por esses booleans). Se o servidor pondera as flags de `wam_daily`: unknown.

### 6.4 Não encontrado

| Verificação | Resultado |
|-------|--------|
| Strings de Magisk, Xposed (`de.robv`), Substrate, Frida no código do WhatsApp (`libwhatsapp.so`, Java) | não encontrado |
| Auto-verificação de `ro.kernel.qemu`, `FLAG_DEBUGGABLE` | não encontrado |
| Lista de pacotes banidos para clientes modificados nomeados (GB, FM, Plus) | não encontrado |
| Auto-verificação de CRC de dex / asset | não encontrado nesta passagem (não pesquisado exaustivamente) |
| Verificação de chave com suporte de hardware (`KeyInfo.isInsideSecureHardware`) no próprio código de atestação do WhatsApp | não encontrado (apenas em classes de biblioteca `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | não encontrado em nenhum lugar do APK (Java, smali, assets, nativo) |
| API `SafetyNet` | não encontrado |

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
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | apenas logado |
| Atributo de assinatura 6251 = 0 | APK re-assinado, certificado diferente, ou build fora de `264100600..264100608` | apenas telemetria |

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
| WASafe vs "signals" | o `libwasafe.so` deste build não coleta nada; o nome sugere sinais, o código não |
| 6251 vs 10255 | correspondência de assinatura vs instalador do Play |
| `is_whatsapp_plus_user` vs uma allowlist de cliente modificado | uma única sondagem reflexiva de classe; nenhuma allowlist existe |
| `integrityai`, `bizintegritysignals` | recursos de conteúdo / segurança de negócios (detecção de scam, UI de sinais de negócios), não atestação do cliente |
| WFAC / `waffle` | UI de ban e vinculação de conta, não um componente de atestação |
| Reporte vs aplicação | todos os resultados de root, emulador, assinatura e instalador encontrados são telemetria ou texto de suporte |

---

## 11. Componentes relacionados que não são client attestation

| Componente | Fatos | Camada |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, download de modelo (`IntegrityAiModelDownloadCoordinator`, tier do dispositivo), UI de opt-in `ScamDetectionSettingsActivity`; tag de armazenamento de resultado `IntegrityAi/ScamDetectionResultStore`; um classificador nativo chamado `kaleidoscope` não foi re-verificado neste build | found (estrutura); parte nativa unknown |
| `com.whatsapp.bizintegritysignals` | buscador e gerenciador GraphQL para sinais de integridade de negócios exibidos na UI | found |
| `com.whatsapp.waffle.wfac` | UI de decisão de ban (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` e correlatos | vinculação de conta, SSO, crossposting, verificação de idade | found |

---

## 12. Fluxo de ponta a ponta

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
| De onde vêm os dados de entrada do WASafe e o que `1090327562` significa | nenhum produtor encontrado nos nativos stripped |
| Derivação da chave AES-GCM a partir do segredo compartilhado X25519 do WASafe (KDF) e derivação do nonce do GCM (4.3a) | não re-decompilado; corpos de função após a etapa ECDH não rastreados |
| Valor/rotação da chave pública do servidor do WASafe (4.3a) | fornecida pelo chamador via `WASafeDepsCryptoInputSetServerPublicKey`, nenhum produtor encontrado |
| Sinais concretos do dispositivo do WASafe e valores do enum `WASafeDetectionType` (4.3a) | o `WASafeSignalsPrepare` deste build é um stub (4.2); nenhum código de coleta de sinais para decompilar |
| Uso nativo dos bytes de atestação em tempo de registro | apenas a entrada JNI (`jvidispatchIOO(1)`) é visível |
| Consumidores da cadeia cacheada do `H1K` e do token do `H1J` | pontos de chamada não resolvidos no código decompilado |
| Significado do ab-prop 10266 e dos IDs de feature do `jnidispatchIII` | apenas valores |
| Fonte de `is_monkeyrunner_running`, condição exata de `is_genymotion` | não rastreado |
| Chamadores de `C25730yT.A07` (assinatura) | nenhum encontrado; possíveis lacunas de decompilação |
| Se existe alguma aplicação para as flags de telemetria | nenhum branch do cliente encontrado; servidor unknown |
