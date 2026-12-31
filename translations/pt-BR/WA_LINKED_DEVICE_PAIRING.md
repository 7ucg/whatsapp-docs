<!-- src-sha1: 9ac0aeae0f85e804ff5ab7d0438508b5e39e4fbd -->
# WhatsApp Pareamento de Dispositivo Vinculado — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-17
**Escopo:** lado do dispositivo primário no pareamento de companion, fluxo de QR, fluxo de número de telefone / código de pareamento, stanzas `pair-device` e `pair-success`, material de chaves, identidade de dispositivo assinada ADV e lista de índice de chaves, lista de dispositivos e limites, desvinculação, erros, comparação com Baileys

---

## 1. O que é (tecnicamente)

Um dispositivo vinculado (companion) é um segundo endpoint da mesma conta. O telefone primário o autoriza produzindo uma identidade assinada ADV (account device verification) sobre a chave de identidade do companion. Todas as afirmações são análise estática do APK descompilado; nada foi capturado no tráfego. Camada: **found** = lido no código, **inferred** = deduzido do código, **unknown** = não resolvido.

Nomes ofuscados são por build e foram reresolvidos a partir de strings estáveis na 2.26.41.6. O corpo do relatório é da 2.26.41.6; uma reverificação parcial na 2.27.2.2 (consumer, estática, 2026-12-31) é marcada inline e resumida em 1.1; o cabeçalho não foi atualizado porque 5.2, 6.2, 8.x e 9.5-9.6 não foram relidos.

| Entidade | Nome na 2.26.41.6 | Papel |
|--------|----------------|------|
| Orquestrador de QR/pareamento | `C45850K0w` (prefixo de log `CompanionDeviceQrHandler`) | faz parsing do QR, monta os protos ADV, envia `pair-device` |
| Construtor do IQ `pair-device` | `RunnableC46606KYf` | monta o IQ |
| Helper de requisição/resposta de `pair-device` | `KRI` (`devicePairRequest/*`) | envia, tenta de novo, faz parsing de `device` / `companion-props` / dicas de retry |
| Roteador de erro | `C44661Jem` | mapeia código de erro do servidor para callback de UI |
| Parser da string do QR | `C45741Jxy` → `C45423Jrn` | payload do QR para dados de pareamento |
| Dados de pareamento parseados | `C44423JaU` | ref, chaves do companion, adv secret, plataforma |
| Util de ADV | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId, índice de chave, timestamp, construção e assinatura da lista de índice de chaves |
| Atualizador da lista de índice de chaves | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | envia a lista assinada ao servidor |
| Verificador de ADV | `C24230w2` (`DeviceADVInfoHandler`) | verifica identidades e listas vistas no tráfego |
| Handler de notificação de lista de dispositivos | classe anônima em `C1S0` (`DeviceUpdateNotificationHandler`), `RunnableC29334CoL` | notificação `devices` |
| Handler de notificação de código de vínculo | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | notificação id 252 |
| Gerenciador de código de vínculo (primário) | `KZ3` (código de entrada, `primary_hello`), `KYB` (`companion_finish`), `C10L`, `C77` | fluxo de código de pareamento |
| Util de criptografia do código de vínculo | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF, PBKDF2, base32 |
| Gerenciador de dispositivo | `C0XQ` (`companion-device-manager`) | lista, logout |
| Helper de remoção | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| Wrapper de curva Signal | `C38851hm` | `org.whispersystems.curve25519` provider "best" |
| Classes de proto ADV | `C25815BBy`, `C25792BBb`, `C25785BAt`, `C25786BAu`, `BCB` | ver seção 5 |
| DeviceProps | `C43105IrG` (enum `EnumC25120ArW`) | `companion-props` no resultado do `pair-device` |
| Client props | `C43107IrI` | filho `client-props` |
| Tipo de conta/criptografia | `EnumC32116E1o` | `E2EE` 0, `HOSTED` 1, `NON_E2EE` 2 |

Existem três modos de entrada na UI primária (`EnumC26221BZl`): `QR_CODE`, `PHONE_NUMBER_AND_CODE`, `EXTERNAL_DEEPLINK_QR_CODE` (found; 2.27.2.2: os três nomes ainda estão presentes em `X/Pv4`).

O mesmo APK também contém o código de registro no papel de companion (máquina de estados `C0YS`, logs `companion/registration/*`). Está fora do escopo; apenas as partes necessárias para explicar o que o primário recebe são descritas (seção 9.6).

### 1.1 Mapa de nomes para a 2.27.2.2 (consumer, reresolvido por strings; found)

Todo id ofuscado neste relatório é um id da 2.26.41.6, salvo quando marcado de outra forma; os ids rotacionam por build e vários ids da 2.26.41.6 agora nomeiam classes sem relação na 2.27.2.2 (por exemplo `LX/R9f`, `LX/RAN`, `LX/RA1`, `LX/RUe` existem, mas não são as mensagens de silent linking). Ids reresolvidos, casados pela string citada, não pela posição:

| Papel (id 2.26.41.6) | id 2.27.2.2 | Casado por |
|---------------------|-------------|------------|
| Orquestrador de QR/pareamento (`C45850K0w`) | `X/R1N` | `CompanionDeviceQrHandler/handleQrCode/invalid qr code, missing companion identity key or adv secret`, `Hosted pairing is not supported`, `startPairDevice invalid local ts`, timeout de 32000 ms (`0x7d00`) |
| Construtor do IQ `pair-device` (`RunnableC46606KYf`) | `X/RRi` | `defense mode friction triggered`, `pairing for hosted device is not supported on the consumer build`; flags **29500** (`0x733c`), **18193** (`0x4711`), **28161** (`0x6e01`) lidas aqui |
| Helper de requisição/resultado de `pair-device` (`KRI`) | `X/RIx` | `retry-after-challenges`, `retry-with-method`, `shortcake-with-passkeys`, `companion_qr_origin_source`, `retry-ts`, `encryption-metadata`, `client-props`; código de resultado 219 (`0xdb`), `ttl` 432000 s (`0x69780`), atraso de retry 3000 ms x 3.0 |
| Parser da string de QR (`C45741Jxy`) | `X/QxU` | `linked_devices#`, `invalid ref` |
| Util ADV / atualizador da key-index-list / verificador (`C24270w6` / `C24250w4` / `C24230w2`) | `X/14v` / `X/14u` / `X/14s` | `CompanionDeviceAdvUtil`, `getTimestampSec invalid ts` / flag **477** (`0x1dd`), `key index list update fails for more than 5 times` / `fail to verify account signature`, `advTimestampMismatch`, `incoming key-index not matching local state` |
| Handler de notificação da lista de dispositivos (classe anônima em `C1S0`) | `X/14r` (`unknown type of device notification`), `SyncDeviceNotificationRunnable` = `X/F6x` | strings |
| Handler de notificação de link-code (`C10J`) / lado hello e `primary_hello` (`KZ3`) / processamento de `companion_finish` (`KYB`) / util de link-code (`K1T`) | `X/17f` / `X/RRw` / `X/RQr` / `X/QzP` | `LinkCodeCompanionRegNotificationHandler`, `companion_finish`; `companion hello is null or expired`; `primary identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted`; `CompanionRegWithLinkCodeUtil`, PBKDF2 em `QzP.A02` |
| Helper de remoção (`C28905Ch6`) | `X/JgR` | `DeviceRemoveRequestProtocolHelper`, `remove-companion-device`, 32000 ms |
| Roteador de erros (`C44661Jem`) | `X/RMO` / `X/RMN` (callbacks `onCompanionPlatformRestricted`, `onCompanionTooOld`) | `receive 465 error`; o método de roteamento em si não foi retraçado |
| DDL da tabela de dispositivos (`C1h8`) | `X/29D` | `history_sync_config_protobuf` |
| DeviceProps / PlatformType (`C43105IrG` / `EnumC25120ArW`) | `X/28X` / `X/Q47` | constantes `*_FIELD_NUMBER`; ordinais `0x0`..`0x1e` |
| Client props (`C43107IrI`) | `X/PXB` | campos do proto (3.6) |
| Tipo de conta/criptografia (`EnumC32116E1o`) / modos de entrada (`EnumC26221BZl`) / caracteres de plataforma do QR (`EnumC26332BbY`) | `X/DcO` (`A02` = HOSTED) / `X/Pv4` / `X/Pzi` | verificação de hosted `(accountType == HOSTED) == (platform == 0x14)` em `R1N`; tabelas de string dos enums |

Não reresolvidos na 2.27.2.2 (mantidos com seus ids da 2.26.41.6): `C0XQ` gerenciador de dispositivos, `C38851hm` wrapper de curva (a classe stock `org.whispersystems.curve25519.NativeCurve25519Provider` ainda existe), as classes de proto ADV `C25815BBy` / `C25792BBb` / `C25785BAt` / `C25786BAu` / `BCB` (os layouts de campo foram reverificados em 5.1), constantes de prefixo `AbstractC051108f`.

Reverificado na 2.27.2.2 (estático, `found`): strings de parsing do QR, `Canonical Ent Companion Nonce Encrypt` (`QzP`), `shortcake-passkey-handoff-v1` (`X/Qn0`), as strings de verificação local de 3.2, o limite de 5 falhas e os timeouts de 5.3/7.1 (32000 ms), as constantes de atraso de retry do `pair-device` (3000 ms, fator 3.0; a contagem de 3 retries não foi relida), `ttl` 432000, flags 477 / 3816 (`0xee8`, `X/17f`) / 15550 (`0x3cbe`) / 18193 / 28161 / 29500, `md_linked_devices_max_devices_limit`, `at_device_limit`, as strings de log de verificação ADV de 5.5, `device_id should be 99 for hosted device`, alfabeto do link-code, `invalid-primary-adv-key-length`, `pairing_handoff_proof`. As mudanças encontradas são marcadas inline (2.27.2.2) em 3.1, 3.6, 3.7, 5.2a, 6.3, 7.2, 9.3, 9.3a, 9.3b e 9.3c.

---

## 2. Caminhos de pareamento em visão geral

| Caminho | Gatilho no primário | Primário envia | Segredo que liga primário e companion |
|------|--------------------|---------------|----------------------------------------|
| QR | leitura de `https://wa.me/settings/linked_devices#<payload>` (ou `whatsapp://settings/linked_devices#<payload>`) | `iq xmlns=md` `pair-device` | `adv secret` do campo 4 do QR |
| Número de telefone + código | `notification` `link_code_companion_reg` estágio `companion_hello`, usuário digita código de 8 caracteres | `primary_hello`, depois (após `companion_finish`) o mesmo `pair-device` | `adv secret` derivado de dois resultados X25519 mais um aleatório (seção 4.4) |

Os dois caminhos convergem para um único objeto `C44423JaU` e um único IQ `pair-device` (found: `KYB` constrói `C44423JaU` a partir do pacote `companion_finish` com o mesmo construtor que `C45850K0w.A01` usa para o QR).

---

## 3. Fluxo de QR (lado primário)

### 3.1 Payload do QR

`C45741Jxy.A01` remove o prefixo `https://wa.me/settings/linked_devices#` ou `whatsapp://settings/linked_devices#` e faz URL-decode do restante. `A02` divide por `,` (found):

| Idx | Conteúdo | Codificação | Uso |
|-----|---------|----------|-----|
| 0 | `ref` | string | referência de pareamento; uma ref começando com `CAPI_` é rejeitada (`invalid ref`) |
| 1 | chave pública do companion | base64 | enviada como `pub-key`, salt para a chave de nonce (3.4). Nome inferido: chave estática Noise (`companion_server_auth_key_pub` no caminho do código) |
| 2 | chave de identidade do companion | base64, 32 bytes, o parser prefixa `0x05` (tipo Curve25519) | assinada pela assinatura de conta |
| 3 | `adv secret` | base64 | chave HMAC para o wrapper ADV |
| 4 | código de plataforma (opcional) | um caractere | mapeia para um tipo de plataforma; `j` = dispositivo hosted |

- Menos de 3 partes: `qrData/processQR/error/invalid_code parts`. Chave de identidade ou adv secret faltando (QR antigo de 3 campos): `invalid qr code, missing companion identity key or adv secret` → código local **-9**.
- Tabela de caracteres de plataforma (independente de `EnumC26221BZl`, `EnumC26332BbY`): `0` UNKNOWN, `1` CHROME, `2` EDGE, `3` FIREFOX, `4` IE, `5` OPERA, `6` SAFARI, `7` DESKTOP, `8` UWP, `9` OTHER_WEB, `a` IOS_TABLET, `b` IOS_PHONE, `c` IOS_CATALYST, `d` ANDROID_TABLET, `e` ANDROID_PHONE, `f` ANDROID_AMBIGUOUS, `g` WEAR_OS, `i` AR_DEVICE, `j` HOSTED_DEVICE, `k` VR, `l` SMARTGLASSES, `n` WAIL_WAI, `o` WAIL_ALEXA (found). (2.27.2.2: a tabela em `X/Pzi` também tem `h` AR_WRIST (entre `g` e `i`; ausente da lista acima) e `p` AUTOMOTIVE depois de `o`; `m` não é usado; a lista da 2.26.41.6 acima permanece inalterada no mais, found.) É usado apenas para a verificação de hosted e para logging (3.2).

### 3.2 Verificações locais antes de qualquer envio

| Verificação | Código | Código local |
|-------|------|------------|
| QR tem chave de identidade e adv secret | `C45850K0w.A01` | -9 |
| flag hosted consistente: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| outro pareamento já em execução (`kri.A0N`, ou gerenciador de dispositivo companion ocupado) | `A04` | -17 |
| timestamp ADV local válido (`C24270w6.A00() != -1`) | `A04` | -8 |
| companion hosted | `A04`: `Hosted pairing is not supported` | -10 |
| fricção de modo de defesa necessária | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (retentar com desafios) |

O pareamento hosted é bloqueado no lado do cliente nesta build (`pairing for hosted device is not supported on the consumer build`).

### 3.3 Antes do IQ: limpeza de syncd e índice de chave

1. Se o estado do syncd está "sujo" (`sync-manager/shouldCleanUpSyncdOnPairing`), o app primeiro limpa o syncd e então continua (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (em `RunnableC46617KYr`):
   - sem rawId ou índice armazenado: novo rawId aleatório, índice 1;
   - sem companions vinculados: `rawId + 1`, índice permanece 1;
   - companions existentes: `currentIndex + 1`; em caso de overflow, `rawId + 1` e todos os dispositivos são deslogados (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (seção 5.4).

### 3.4 O que é construído

Em `C45850K0w.A00`, com `E` = chave de identidade do companion (32 B, bruta), `P` = par de chaves de identidade do primário (Curve25519), `S` = adv secret:

| Etapa | Operação | Camada |
|------|-----------|------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | assinatura de conta = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`; prefixo `06 00` (hosted `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` fica vazio: o companion o adiciona) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = serialização da etapa 3, hmac = HMAC-SHA256(key = S, data = bytes da etapa 3), accountType}`; para hosted os dados são `06 05 ‖ bytes` | found |
| 5 | `BCB` (ADVKeyIndexList) a partir de `C24270w6.A01`, assinado por `A02` → `ADVSignedKeyIndexList` (5.3) | found |
| 6 | chave de nonce `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 B)`, embrulhada como filho `pem` | found (derivação); propósito inferido |
| 7 | `encryption-metadata` opcional (`C38898Gvq`): `encrypted_key`, `nonce`, `encrypted_data`, `auth_tag`, de `AuthProofHelper` (criptografia da senha da conta, rótulo `rsa2048`) | found (estrutura); o que prova é desconhecido |
| 8 | `client-props` opcional (`C43107IrI`, seção 3.6) | found |

Detalhe sobre a etapa 6: o nó `pem` é rotulado `version=1`, `algorithm=rsa2048`, `ttl ts_s = 5 dias`, `key_id=1`, mas seu filho carrega `key.getEncoded()` da saída HKDF de 32 bytes (`SecretKeySpec` algoritmo `AES-GCM`). Rótulo e conteúdo não combinam; o motivo é desconhecido. O uso pelo servidor é inferido (o servidor criptografa um nonce por dispositivo para o companion; cf. coluna `companion_meta_nonce`).

### 3.5 O IQ `pair-device` (primário → servidor)

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <pair-device>
    <ref>…</ref>                                    <!-- QR field 0 -->
    <pub-key>…</pub-key>                            <!-- QR field 1 -->
    <device-identity>ADVSignedDeviceIdentityHMAC</device-identity>
    <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
    <client-props>…</client-props>                  <!-- optional -->
    <pem version="1" algorithm="rsa2048"><pem>…</pem><ttl ts_s="432000"/><key_id>1</key_id></pem>
    <encryption-metadata version="1" algorithm="rsa2048">…</encryption-metadata>   <!-- optional -->
    <companion_qr_origin_source>1|2</companion_qr_origin_source>
    <challenges><supported><friction variant="1"/><passkey-create/></supported>
                <completed>…</completed></challenges>                              <!-- optional -->
  </pair-device>
</iq>
```

Found: todos os nomes de filhos, valor do atributo `ts` (o timestamp da key-index-list), timeout **32000 ms** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source` é `1` para o valor de entrada 3 e `2` para o valor de entrada 5 (o significado dos inteiros de entrada é desconhecido). A ordem exata dos filhos e o branch de `companion_qr_origin_source` estão parcialmente corrompidos pelo descompilador; trate a ordem como não verificada.

### 3.6 `client-props` (`C43107IrI`)

| Campo | Número | Tipo | Definido quando |
|-------|--------|------|----------|
| `isChatDbLidMigrated` | **1** | bool | migração de LID do DB de chat concluída |
| `isSyncdPureLidSession` | **2** | bool | flag de sessão LID pura do syncd presente |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | flag de recuperação |
| `isHsThumbnailSyncEnabled` | **4** | bool | flag de miniatura do history-sync |
| `subscriptionSyncPayload` | **5** | bytes | construído quando a sincronização md está habilitada (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | JID do bot migrado no DB |
| `companionAddPeerPayload` | **7** | bytes | (2.27.2.2, found: campo em `X/PXB`; presente no proto da 2.26.45.10, ausente na 2.26.41.6; o que o preenche não foi rastreado) |
| `isCompanionRegistrationFgsEnabled` | **8** | bool | (2.27.2.2, found: o campo existe, desde a 2.26.45.10; o nome sugere uma flag de foreground-service para o registro do companion, inferred) |
| `isCompanionPairingProgressUiEnabled` | **10** | bool | (2.27.2.2, found: o campo existe, desde a 2.26.47.6; o nome sugere uma flag de UI de progresso do pareamento, inferred; o campo 9 não é definido) |

### 3.7 Tratamento do resultado (`KRI.CFS`)

Filhos do resultado de sucesso (found):

| Filho | Uso |
|-------|-----|
| `device` attr `jid` | o novo `DeviceJid` do companion; id de dispositivo **99** é mapeado para a entrada de plataforma hosted |
| `companion-props` | proto `DeviceProps` (`C43105IrG`): `os` **1** (string), `version` **2** (message), `platformType` **3** (enum), `requireFullSync` **4** (bool), `historySyncConfig` **5** (message); (2.27.2.2: também `deviceName` **6**, string; campos 1-6 reverificados em `X/28X`, found) |
| `retry-ts` attr `ts` | servidor pede um timestamp mais novo; o app tenta de novo (`RunnableC46585KXj`) |
| `retry-after-challenges` | filhos `friction` (attr `variant`, deve ser `1`, `location` opcional "lat,lon") ou `passkey-create` (attr `created`) |
| `retry-with-method` | filhos `qr-code` ou `shortcake-with-passkeys`; se o segundo estiver presente, a chave de handoff de 32 bytes (HKDF do adv secret, info `shortcake-passkey-handoff-v1`) é guardada (`PairingHandoffKeyHolder`), controlada por um abprop (2.27.2.2: string e holder da chave reverificados; a chave depois controla a flag `handoffSkip`, 9.3c) |

Em caso de sucesso, o app armazena o registro de dispositivo `CJY` (string aleatória de 24 bytes em base64, `adv_key_index` = índice atual, `requireFullSync`), salva o timestamp da key-index-list como `adv_timestamp_sec` (`C24270w6.A05`), e inicia o estado de history sync (`C8N`).

Falha de entrega (`Bog`): até **3** retentativas, delay de `3000 * 3^(n-1)` ms (3 s, 9 s, 27 s) se a flag de retry estiver ativa (found); depois callback de erro.

---

## 4. Fluxo de número de telefone / código de pareamento (lado primário)

### 4.1 Etapas

| # | Direção | Stanza / ação | Classe |
|---|-----------|-----------------|-------|
| 1 | companion → servidor → primário | `notification` `link_code_companion_reg`, `stage=companion_hello` | `C10J` (id 252) |
| 2 | primário | guarda o hello, mostra notificação push → `CompanionHelloConfirmationActivity` / tela de digitar código | `C10J`, `C77`, `JYJ` |
| 3 | usuário | digita o código de 8 caracteres | `LinkedDevicesEnterCodeActivity` |
| 4 | primário → servidor | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (timeout 120000 ms) |
| 5 | servidor → primário | `notification` `stage=companion_finish` | `C10J` → `KYB` case 0 |
| 6 | primário → servidor | IQ `pair-device` (seção 3.5) | `C45850K0w` |
| 7 | outros estágios | `refresh_code` (primário pede atualização de código, attr `force_manual_refresh`) | `C10J` |

### 4.2 Notificação `companion_hello` (found)

| Filho | Uso |
|-------|-----|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | chave efêmera X25519 do companion, embrulhada com o código (4.3) |
| `companion_server_auth_key_pub` | depois se torna o `pub-key` no `pair-device` |
| `link_code_pairing_ref` | referência da sessão (string) |
| `companion_platform_id` | string do id da plataforma |
| `companion_platform_display` | nome de exibição |
| attr `should_show_push_notification` | `true` → notificação push |

Estado guardado (`C77`/`CE4`, SharedPrefs JSON `companion_reg_with_link_code_companion_hello_info_json`): ref, id de plataforma, chave embrulhada, chave de auth do servidor, expiração `now + min(360000, flag 3816 * 1000)` ms. Hello expirado ou ausente → "companion hello is null or expired" (estado de UI 2). Um hello mais novo com ref diferente cancela a ref anterior (`KRJ.A00(oldRef, "true")`).

### 4.3 Código e criptografia do embrulho (found)

| Item | Valor |
|------|-------|
| Código | 5 bytes aleatórios → 8 caracteres, 5 bits cada, alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 símbolos, sem `0 I O U`) (`K1T.A00`, gerado pelo companion) |
| Código → chave | PBKDF2-HMAC-SHA256, **131072** iterações, 256 bits, senha = caracteres do código, salt = primeiros 32 bytes do blob embrulhado (`K1T.A02`) |
| Chave efêmera embrulhada | `[salt 32 ‖ IV 16 ‖ ciphertext AES-256-CTR]`, texto claro = chave pública X25519 de 32 bytes; tamanho deve ser ≥ 48 |
| Resposta do primário | o primário cria seu próprio par de chaves efêmero, embrulha sua chave pública da mesma forma (novo salt de 32 B, IV de 16 B, mesmo código) |

### 4.4 `primary_hello` e `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

Filhos da notificação `companion_finish`: `link_code_pairing_wrapped_key_bundle`, `companion_identity_public`, `link_code_pairing_ref`. Processamento do primário em `KYB` case 0:

1. `eph = X25519(primary eph priv, companion eph pub)` (armazenado no momento do `primary_hello`).
2. Layout do bundle `[salt 32 ‖ nonce 12 ‖ ciphertext+tag AES-256-GCM]`, mínimo de 44 bytes.
3. Chave = HKDF-SHA256(salt = salt do bundle, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 B).
4. Texto claro = `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)`.
5. Verificações: a identidade primária deve ser igual à própria chave de identidade; a identidade do companion deve ser igual a `companion_identity_public` da notificação; caso contrário a ref é descartada e a UI recebe um estado de erro.
6. `adv secret = HKDF-SHA256(salt = 32 bytes zero, IKM = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", 32 B)` (`K1T.A03`).
7. Chave de handoff = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (também armazenada em `C44423JaU`).
8. `C44423JaU` é construído com `pub-key` = `companion_server_auth_key_pub`, identidade do companion, adv secret → o mesmo IQ `pair-device` do QR.

O ECDH efêmero externo existe (é o IKM do HKDF da etapa 3). Uma nota de uma build anterior dizia "no ECDH in this stage"; isso está errado para esta build.

Marcadores de erro no lado primário: `getCompanionPairingDataOnCompanionFinish ref not exists`, `decryption fail`, `primary identity doesn't match`, `companion identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. Identidade de dispositivo assinada ADV

### 5.1 Campos de proto (found, das strings de layout do lite-proto)

| Mensagem | Classe | Campo | Número | Tipo |
|---------|-------|-------|--------|------|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (definido pelo companion) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | uint32 empacotado |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (só hosted) |

Números de campo e wire types são lidos das informações de mensagem geradas; os nomes coincidem com as mensagens ADV canônicas. Nomes de enum: `EnumC32116E1o` valores E2EE 0, HOSTED 1, NON_E2EE 2.

### 5.2 Prefixos de assinatura e algoritmos

| Prefixo | Constante | Dado assinado / com MAC | Assinante | Camada |
|--------|----------|---------------------|--------|------|
| `06 00` | `AbstractC051108f.A0F` | assinatura de conta: `‖ details ‖ companion identity pub` | chave de identidade primária | found |
| `06 05` | `A0G` | variante hosted da assinatura de conta; também prefixado aos dados do HMAC para hosted | chave de identidade primária / adv secret | found |
| `06 01` | `A0H` | assinatura de dispositivo: `‖ details ‖ companion identity pub ‖ accountSignatureKey` | chave de identidade do companion | found (lado de verificação) |
| `06 06` | `A0I` | variante hosted da assinatura de dispositivo | chave de identidade do companion | found (lado de verificação) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | chave de identidade primária | found |
| `06 07` | `A0K` | atestação não-E2EE ("hybrid") (`AeaUtils`), não é um prefixo de key-index-list | chave de identidade primária | found |

- Primitiva de assinatura: `C38851hm.A00("best")` carrega `org.whispersystems.curve25519.OpportunisticCurve25519Provider`; `A03` = `calculateSignature(random 64 B, priv, msg)`, `A01` = `verifySignature` (assinatura de 64 bytes), `A02` = `calculateAgreement`. Chaves são de 32 bytes com byte de tipo `5`. Portanto assinaturas Curve25519 da biblioteca curve25519 do Signal (estilo XEdDSA, inferido da biblioteca, não do nome do algoritmo). A escolha do provider nativo vs. Java é decidida em tempo de execução (desconhece-se qual é usado em determinado dispositivo).
- HMAC: `HmacSHA256` via `javax.crypto.Mac` (`AbstractC38971i1.A00`).

#### 5.2a Algoritmo de assinatura confirmado nativamente — `oxidized-curve25519` / XEdDSA (descompilação nativa, build 2.26.36.1, found)

A §5.2 nomeia a primitiva apenas pelo carregamento do provider no lado Java e marca "estilo XEdDSA" como inferido da escolha de biblioteca, não do nome do algoritmo. A descompilação nativa de `libwhatsapp.so` (2.26.36.1) resolve isso de forma independente e eleva o algoritmo de assinatura de `accountSignature`/`deviceSignature` do ADV e de `ADVSignedKeyIndexList` à camada **found**: é **XEdDSA sobre Curve25519**.

O WhatsApp distribui uma segunda implementação nativa de Curve25519, não documentada até agora — `oxidized-curve25519`, uma biblioteca Rust distinta da pilha `org.whispersystems.curve25519` da §5.2 (`C38851hm`/`OpportunisticCurve25519Provider`) e da `libcurve25519.so` nativa clássica. Está registrada via JNI como `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`). Strings de caminho de código-fonte Rust embutidas no binário nomeiam o algoritmo diretamente:

| Caminho de origem (string found) | Conteúdo |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — a construção de assinatura X25519→Ed25519 (esquema do Signal) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | Uma função aleatória verificável (VRF), também exposta pela mesma lib |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | Mapa de codificação de ponto Elligator2 |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | Aritmética subjacente de campo/ponto: **curve25519-dalek 4.1.3** |

(Alterado desde a 2.26.36.1, delta de lib nativa, found por `nm -D`/strings, sem descompilação: na 2.26.49.6 o export `OxidizedCurve25519_nativeRegister` sumiu de `libwhatsapp.so` e o crate `oxidized-curve25519` (`xeddsa_sign`/`xeddsa_verify`, `curve25519-dalek 4.1.3`) é carregado por `librust.so` e `libwhatsappmerged.so`; a `librust.so` da 2.27.2.2 ainda tem `liboxidized_curve25519_jni.so` e `VEdDSA_25519_SHA512_Elligator2`, com `ed25519-dalek 2.2.0` removido. O endereço `@0x001124fd` acima é só da 2.26.36.1. A ligação de sign/verify não foi rechecada na 2.27.2.2.)

Mais evidência em string do caminho de verificação (`VerifySignature: …`, `verifySignature`). Logo: as assinaturas de conta/dispositivo do ADV (`06 00`/`06 01`/`06 05`/`06 06`) e a assinatura da key-index-list (`06 02`) rodam sobre **XEdDSA sobre Curve25519**, construído sobre `oxidized-curve25519` / `curve25519-dalek 4.1.3` — found, não inferido por convenção.

**Ainda desconhecido** (não resolvido por esta passagem nativa): os pontos exatos de chamada que ligam esta lib nativa ao código de assinatura/verificação do ADV (`C24270w6`/`C24230w2`) não foram rastreados. Continua sendo `inferred`, não `found`, que a cadeia ADV especificamente invoca `oxidized-curve25519` em vez de algum outro caminho de código Curve25519/XEdDSA no mesmo binário — `oxidized-curve25519` é simplesmente a única lib em `libwhatsapp.so` cujas strings nomeiam XEdDSA. Se a escolha de provider "best" em tempo de execução da §5.2 (`C38851hm`, nativo vs. Java) alguma vez resolve para essa lib, ou é um caminho de código não relacionado, também não foi rastreado. A derivação link-code → IKM (qual segredo alimenta o HKDF na §4.3) continua desconhecida e não tem relação com este achado.

### 5.3 Lista de índice de chaves

`C24270w6.A01` constrói `ADVKeyIndexList`; `validIndexes` é um conjunto composto por (found): uma entrada para o slot primário (valor 0 quando não está em modo companion; condição do branch inferida), o `adv_key_index` de cada companion armazenado (`CJY.A07`), e `currentIndex`. `A02` assina `06 02 ‖ details`.

`C24250w4.A00` envia isso como:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

Timeout de 32000 ms. Portão `A02`: flag **477** diferente de zero, companions presentes (ou modo companion), não em modo companion. Em caso de falha, `adv_key_index_list_update_retry_count` é incrementado; acima de **5** o app registra `adv-key-index-list-update … fails for more than 5 times` e desloga todos os companions (`C24270w6.A03`). Sucesso limpa os contadores (`A05`).

### 5.4 Regra de timestamp (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`; `now` = relógio corrigido por NTP, `srv` = horário do servidor. `ts = max(srv se |srv - now| <= 86400 senão now, last + 1)`. Se `last + 1 > now + 86400` o valor é inválido (-1, registrado em log `getTimestampSec invalid ts`), o que bloqueia o pareamento com código local -8. Monotônico por conta (found).

### 5.5 Verificação no tráfego (`C24230w2`)

Para qualquer identidade de dispositivo que o primário vê (próprios companions e os de contatos) ele verifica, em ordem (found):

1. chave de identidade primária conhecida (armazenada, ou `accountSignatureKey` da lista), senão `no primary key`;
2. chave de identidade do companion faz parsing (`0x05`+32 B), senão `invalid companion public key`;
3. assinatura de conta sobre `prefix ‖ details ‖ companion identity`, senão `fail to verify account signature`;
4. assinatura de dispositivo sobre `06 01 ‖ details ‖ companion identity ‖ accountSignatureKey` (hosted `06 06`), senão o dispositivo é rejeitado;
5. key-index-list: assinatura sobre `06 02 ‖ details` com a chave primária; o `adv timestamp` da lista deve ser consistente (`advTimestampMismatch`, `advListTimestampInvalid`); um índice de chave entrante que não corresponde reseta o estado local (`incoming key-index not matching local state, resetting`); um índice maior para o mesmo dispositivo já presente descarta a entrada mais antiga (`filterDeviceWithKeyIndexList`).

---

## 6. Lista de dispositivos, registro e limites

### 6.1 Notificação `devices` (recebida pelo primário)

`notification` com filho `add` ou `remove` (qualquer outra coisa: `unknown type of device notification`). Atributos e filhos (found): `device_hash`, opcional `device_lid_hash` mais `lid`, entradas `device` (jid, índice de chave), `key-index-list` opcional (bytes, attr `ts`, `expected_ts`). Se a notificação carrega o attr `offline`, o usuário é colocado em fila para sincronização posterior; caso contrário um job de sincronização roda (`SyncDeviceNotificationRunnable`). A lista só é aceita se seu timestamp não for mais antigo que o `adv_timestamp_sec` armazenado (`local ts is larger than notification one` caso contrário).

### 6.2 Registro de dispositivo armazenado (tabela `devices`, `C1h8`)

| Grupo | Colunas (found) |
|-------|-----------------|
| Identidade | `device_id`, `platform_type`, `device_os`, `adv_key_index`, `companion_meta_nonce`, `instrumentation_device_id`, `nickname`, `place_name` |
| Tempo | `last_active`, `login_time`, `logout_time` |
| Sincronização | `full_sync_required`, `full_sync_days_limit`, `full_sync_size_mb_limit`, `recent_sync_days_limit`, `storage_quota_mb`, `inline_initial_hist_sync_payload_enabled`, `history_sync_config_protobuf`, `history_sync_access_type`, `on_demand_ready` |
| Capacidade | `support_hosted_group_msg`, `support_biz_hosted_msg`, `support_group_history`, `support_call_log_history`, `support_message_association`, `support_add_on_history_sync_migration`, `support_guest_chat`, `support_bot_user_agent_chat_history`, `support_fbid_bot_chat_history`, `support_manus_history`, `support_hatch_history`, `support_cag_reactions_and_polls_history`, `support_recent_sync_chunk_message_tuning`, `supported_bot_channel_fbids` |

`platform_type` vem de `companion-props.platformType` (`EnumC25120ArW`): 0 UNKNOWN, 1 CHROME, 2 FIREFOX, 3 IE, 4 OPERA, 5 SAFARI, 6 EDGE, 7 DESKTOP, 8 IPAD, 9 ANDROID_TABLET, 10 OHANA, 11 ALOHA, 12 CATALINA, 13 TCL_TV, 14 IOS_PHONE, 15 IOS_CATALYST, 16 ANDROID_PHONE, 17 ANDROID_AMBIGUOUS, 18 WEAR_OS, 19 AR_WRIST, 20 AR_DEVICE, 21 UWP, 22 VR, 23 CLOUD_API, 24 SMARTGLASSES, 25 WAIL, 26 WASS, 27 BUSINESS_BACK_OFFICE, 28 WAIL_WAI, 29 WAIL_ALEXA, 30 AUTOMOTIVE (found).

### 6.3 Limites e flags

| Flag / item | Significado | Camada |
|-------------|---------|------|
| **15550** | inteiro: número máximo de dispositivos vinculados (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max` bloqueia "vincular um dispositivo"; o scanner de QR recebe `at_device_limit` extra; `OrbitCompanionLinkActivity` recusa quando atingido) | found (uso); valor padrão desconhecido (abprop entregue pelo servidor); existe o campo de métrica `md_linked_devices_max_devices_limit` |
| **3816** | segundos que o `companion_hello` permanece válido, limitado a 360 s | found |
| **477** | portão (diferente de zero) para atualizações da key-index-list | found |
| **18193** | adiciona `friction` (variant 1) a `challenges/supported` anunciado | found (uso); efeito no servidor desconhecido |
| **28161** | adiciona o segundo desafio anunciado (`passkey-create`) | mapeamento inferido (descompilador perdeu o branch) |
| **29500** | portão de pareamento hosted usado na verificação de modo de defesa | found (leitura), significado inferido |
| **31019** | adiciona attr `exclude_hosted_companion=true` ao remove-all para alguns motivos | found (2.26.41.6); alterado na 2.27.2.2: a string `exclude_hosted_companion` está ausente de toda a árvore 2.27.2.2 e o construtor de remove-all (`X/JgR`) emite apenas `all` e `reason` (found). A prop `0x792b` (31019) ainda é lida em outros lugares (`X/0E0`, `X/07U`); seu uso atual é desconhecido |

Se o servidor aplica o limite independentemente da verificação do cliente é desconhecido. O primário não tem timeout de inatividade do lado do cliente para companions no código lido aqui; a expiração do lado do servidor de companions inativos é desconhecida.

---

## 7. Desvinculação (lado primário)

### 7.1 Dispositivo único

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`, timeout 32000 ms. O resultado pode carregar o filho `coex_token` (passado ao handler de coexistência). Falha de entrega ou erro chama o callback de falha com código -1 (found).

### 7.2 Todos os dispositivos

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

(Alterado na 2.27.2.2: o atributo `exclude_hosted_companion` sumiu, o IQ é `<remove-companion-device all="true" reason="…"/>`, found em `X/JgR`.)

Lista local vazia encurta direto para o callback de sucesso. Strings de motivo vistas no código: `user_initiated`, `unknown_companion`, `invalid_adv_status`, `lid_migration_peer_sync_limit_exceeded`, `lid_migration_peer_sync_message_failed`, `lid_migration_missing_mappings_in_peer_sync_message` (found; a lista pode ser maior, a expressão de origem está truncada). (2.27.2.2: `user_initiated`, `unknown_companion`, `invalid_adv_status` reencontradas; as três strings `lid_migration_*` não estão presentes na árvore 2.27.2.2, found por rg sobre smali, assets e res.)

### 7.3 Gatilhos automáticos de desvinculação (found)

| Gatilho | Motivo |
|---------|--------|
| atualização da key-index-list falhou mais de 5 vezes | `adv-key-index-list-update`, logout de todos |
| overflow de índice de chave | reset `A03` |
| status ADV inválido / companion desconhecido (`KZD` case 43) | `invalid_adv_status` |
| transição de tipo de conta hosted ↔ E2EE | expulsa todos os dispositivos (log `handleADVMetadata`) |
| servidor envia notificação `devices` do tipo `remove` | registro local removido (inferido) |
| ação do usuário na tela de dispositivos vinculados / `EavesdropMonitor/disconnectDevice` | `user_initiated` (found para o monitor; caminho de UI inferido) |

Remoção total de conta (`urn:xmpp:whatsapp:account` `remove`) é um IQ diferente e não relacionado à desvinculação de companion.

---

## 8. Casos de erro

### 8.1 Códigos de servidor tratados por `C44661Jem.A01`

| Código | Callback | UI | Camada |
|------|----------|----|------|
| **465** | `Blp` → `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` → `onCompanionTooOld` | estado "companion too old" | found |
| 404 / 405 / 443 / 445 | `C2w` genérico | mapeamento de string `C44648JeY`: 405 e 443 têm textos dedicados; 404/405/443/445 compartilham um título | found (strings por id); o significado exato de 404/443/445 é desconhecido |
| outro | `C2w` genérico | pareamento falhou | found |

`InstrumentationAuthActivity` nomeia os códigos de resultado 1 `CONSUMER_SMB_CROSS_PAIRING`, 2 `UNSUPPORTED_PRIMARY_VERSION`, 3 `INVALID_QR_CODE`, 4 `COMPANION_PLATFORM_RESTRICTED`, 5 `COMPANION_TOO_OLD`, 6 `MAX_DEVICE_LIMIT_REACHED`, senão `PAIRING_FAILED` (found). O mapeamento do servidor 405 para o caso consumer/SMB é inferido do id da string.

### 8.2 Códigos locais

| Código | Causa | Correção |
|------|------|-----|
| -8 | timestamp ADV local inválido (relógio vs. último ts armazenado + 1) | corrigir o horário do dispositivo; string de UI "invalid device time" |
| -9 | QR sem chave de identidade / adv secret | usar um QR atual |
| -10 | pareamento hosted em build consumer | n/a |
| -13 | incompatibilidade entre plataforma e flag hosted | n/a |
| -17 | outro pareamento em execução | esperar; a requisição vive até 32 s |
| -20 | servidor pediu desafios (`retry-after-challenges`) | completar desafio de fricção / passkey |
| -1 | requisição de remoção não enviada ou falhou | tentar de novo |

### 8.3 Falhas do código de vínculo

| Sintoma (log) | Causa |
|---------------|-------|
| `companion hello is null or expired` | código digitado após a expiração (flag 3816, máx. 360 s) |
| `decryption fail` (hello) | código errado (a chave PBKDF2 difere; AES-CTR não tem tag, então um código errado dá uma chave inválida, capturado em etapas posteriores; inferido) |
| `primary identity doesn't match` | o bundle foi construído para outra chave primária |
| `companion identity doesn't match` | notificação e bundle divergem |
| `invalid-primary-adv-key-length` / `adv public key is 0` | verificações no papel de companion sobre a chave efêmera primária |

---

## 9. Distinções importantes

### 9.1 O que não confundir

| A | B |
|---|---|
| `pair-device` enviado pelo **primário** (este relatório) | `pair-device` **recebido** por um app no papel de companion (handler `AbstractC40501kw`, id 242, carrega as refs para o QR) |
| `ADVSignedDeviceIdentity` (assinado, sem HMAC) | `ADVSignedDeviceIdentityHMAC` (o wrapper enviado em `device-identity`) |
| filho `device-identity` de `pair-device` (wrapper HMAC) | filho `device-identity` em stanzas de mensagem de saída (identidade de conta anexada por um companion; pref `adv_signed_identity`) |
| assinatura de conta (chave primária, prefixo `06 00`) | assinatura de dispositivo (chave do companion, prefixo `06 01`) |
| prefixo da key-index-list `06 02` | `06 07` (atestação não-E2EE) |
| `pub-key` do QR / `companion_server_auth_key_pub` | chave de identidade do companion (a que recebe a assinatura de conta) |
| `rawId` (id abrangendo toda a conta, muda com reset) | `keyIndex` (por companion) |
| caractere de plataforma do QR (`EnumC26332BbY`) | `DeviceProps.platformType` do tráfego (`EnumC25120ArW`), numeração diferente |

### 9.2 Dispositivo hosted

Id de dispositivo do JID **99** (`device_id should be 99 for hosted device`), marcador de registro/desvinculação `hosted_device_pairing`, prefixos de assinatura `06 05` / `06 06`, `exclude_hosted_companion`. O primário se recusa a parear um dispositivo hosted nesta build (local -10). Tudo além dessas strings é desconhecido.

### 9.3 Shortcake

`retry-with-method` pode listar `shortcake-with-passkeys`; o app então armazena uma chave de handoff e muda a UI. `ShortcakeJni` expõe `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` e `nativeResponderStart/Finish` (found). A transcrição do handshake é nativa e não foi descompilada aqui: desconhecido. (2.27.2.2: constantes de `ShortcakeJni` reverificadas, `MLKEM768_PUBLIC_KEY_SIZE=0x4a0`, `CIPHERTEXT=0x440`, `SHARED_SECRET=0x20`, `PRIVATE_KEY=0x40`, `SAS_SIZE=0x20`, `SESSION_KEY_SIZE=0x20`, `MESSAGE_TWO_SIZE=0x482`, `RESPONDER_STATE_SIZE=0x985`; uma segunda classe `ShortcakePqJni` carrega o fluxo PQ do CRSC v3, ver 9.3c; os nativos saíram de `libwhatsapp.so`, ver 9.3b.)

#### 9.3a Silent linking — pareamento de companion tethered/periférico + migração de época (novo na 2.26.45.10, found)

Um **quarto** mecanismo de pareamento, mais restrito que os três acima (ADV/QR clássico, código de pareamento/CRSC, dispositivo hosted): vinculação silenciosa de **companions tethered/periféricos** — wearables e smart glasses, `DeviceProps.platformType` `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES`. Pacote `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`, `SilentLinkingSessionManager$Session`).

**"Silent" significa sem leitura de QR, não sem interação do usuário.** Strings de telemetria (found) mostram um fluxo de confirmação por código curto: `"code displayed to user"` → `"user confirmed code on primary"` → `"companion registration start"`. O periférico exibe um código curto e o usuário o confirma no telefone — o mesmo modelo de presença do usuário do fluxo de código de pareamento (§4), só sem a imagem do QR. O ponto de entrada é a UI de upsell de wearable pós-chamada (`PostCallWearableUpsellBottomSheet`, `com.whatsapp.calling.wearableupsell`) alimentando `SilentLinkingVerificationActivity` (`android:exported="false"`, apenas interno, sem deep link). (Alterado na 2.27.2.2: nenhuma classe e nenhuma entrada de manifest chamada `SilentLinkingVerificationActivity` existe na árvore consumer, found por rg; o pacote `silentlinking` ainda contém `SilentLinkingNativeRegistration` e `SilentLinkingSessionManager$Session`, a sheet de upsell ainda referencia a sessão, e as strings de telemetria agora são `LinkingFlowTelemetryLogger/code displayed to user`, `…/user confirmed code on primary`, `…/companion registration start` em `X/R2G`. O que substituiu a activity é desconhecido. Separadamente, `InstrumentationAuthActivity` é `exported="true"` com verificação de chamador confiável e trata os modos `PERIPHERAL`, `VERIFICATION_CODE` e `REVERSE_QR_CODE`, sendo o modo `SILENT_QR_CODE`, mais antigo, rejeitado como aposentado; research archive `Etc/dev-beta-features-2.27.2.2` g13, found.) O gatilho é somente de UI do cliente: nenhum ponto de entrada via `AlarmManager`/`WorkManager`/push do servidor foi encontrado em nenhuma das duas classes, e nenhuma lógica de `unlink`/`unpair`/"dispositivo existente" aparece em nenhuma delas — isso estabelece um vínculo, não remove um silenciosamente.

`SilentLinkingNativeRegistration` arrenda um slot de registro do canal lateral CRSC v2/v3 já existente (`CompanionRegOverSideChannelV2Manager`/`V3Manager`, mesma infraestrutura da §4; 2.27.2.2: apenas `CompanionRegOverSideChannelV3Manager` e `CRSCManager` existem como classes, a classe `V2Manager` está ausente e apenas as strings marcadoras `CRSCV2_SET_ENCRYPTED_PAIRING_REQUEST`/`CRSCV2_GET_REF` permanecem em `X/1z5`; se foi removida neste build é desconhecido) para transportar o registro de identidade resultante. A troca de chaves real com o companion é uma família de protobuf separada e até agora não documentada:

**Família de envelope RPC do Shortcake** (found, nomes/números de campo vindos do smali, não descompilados independentemente para Java). Os ids de classe abaixo são ids da 2.26.45.10. 2.27.2.2: os ids rotacionaram e os ids antigos são classes sem relação; reresolvidos pelo layout de campos no proto extraído: `LX/RAN` agora é `X/Xvo` (campos 1-11 idênticos, found), `LX/RA1` agora é `X/PWk` (campos 1-6 idênticos, found), `LX/RUe` agora é `X/Q3h` (`PERIPHERAL_PROPS_PLATFORM_UNKNOWN`/`_IOS`; `_ANDROID` não relido), rótulos HKDF `LX/SdB` agora é `X/ZBi` (todos os sete rótulos reencontrados), erros de migração `LX/TIR` agora é `X/ZnE`/`X/ZnT` (`Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`). Os dois envelopes `oneof` `LX/R9f` e `LX/RAW` não puderam ser reresolvidos (a extração não nomeia seus campos; suas listas de campos abaixo valem só para a 2.26.45.10, não verificadas para a 2.27.2.2).

| Classe | Papel |
|-------|------|
| `LX/R9f` | Envelope `oneof` de nível superior: `protocolVersion`(1), `bootstrapAndHello`(2), `finishAndReady`(3), `peripheralAck`(4), `postCommitProofEnvelope`(5), `readinessRequestEnvelope`(6), `readinessResponseEnvelope`(7), `exactCleanupRequest`(8), `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1), `setupAttemptId`(2), `epochId`(3), `purpose`(4), `hnSignPub`(5), `hnEpoch1EphPub`(6, ECDH efêmero clássico), `hnMlkemPub`(7, chave pública ML-KEM-768), `protocolVersion`(8), `selectedCapabilities`(9), `migrationContextHash`(10), `hnDeviceSerial`(11) |
| `LX/RA1` | Envelope embrulhado em ciphertext Signal: `signalCiphertext`(1), `signalMessageType`(2), `peripheralHello`(3), `signalRequestId`(4), `companionAdvFingerprint`(5), `primarySignalPeerFingerprint`(6) — liga o handshake à própria fingerprint de identidade ADV do companion (§5) |
| `LX/RAW` | Segundo envelope `oneof`, lado da migração de época: `rpcRequest`(1), `rpcResponse`(2), `primaryReady`(3), `peripheralAck`(4), `rotationControl`(5), `requestStatus`(6), `migrationPostCommitProof`(7), `migrationStatusRequest`(8), `migrationStatusResponse`(9), `migrationProbeRequest`(10), `migrationProbeResponse`(11) |
| `LX/RUe` | Enum `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — o próprio SO do periférico |

`RAN.hnEpoch1EphPub` (clássico) junto com `RAN.hnMlkemPub` (ML-KEM-768) confirma uma **troca de chaves híbrida ECDH clássico + pós-quântica**, não apenas PQ. Este é o **primeiro mecanismo criptográfico pós-quântico documentado neste relatório**: ML-KEM-768 (FIPS 203 / Kyber-768), executado via `ShortcakeJni` nativa (liboqs `OQS_KEM_ml_kem_768`, envolvida pelo `KEMPublicKey`/`KEMSecretKey` do libsignal — found por descompilação nativa em uma passagem separada, ver research archive `research/2.26.36.1/shortcake-kem-native.md`). Este esquema do lado Java é o framing da transcrição que a análise nativa isolada tinha deixado desconhecido; o handshake Responder-Start/Finish em nível de bytes em si permanece somente nativo e desconhecido.

**Rótulos de contexto HKDF** (found, strings literais em `LX/SdB`, KDF = HMAC-SHA256 / HKDF-SHA256, mesma primitiva do KDF de embrulho do código de vínculo na §4.3): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = o lado primário/telefone; não expandido em nenhum ponto da árvore de código, provavelmente "Host/Home Network".)

**Rotação/migração de época (strings found, papel inferido).** `LX/TIR` carrega um vocabulário extenso de erros de migração (`"Invalid migration frame version"`, `"Migration epoch mismatch"`, `"Migration shadow serial mismatch"`, `migration_shadow`, etc.), combinado com `RAN.epochId` e os campos de rotação/probe de migração/status/post-commit-proof do `RAW`. Lidos em conjunto, isso é um **protocolo de rotação de chave-época em segundo plano para um vínculo tethered já estabelecido** — `SilentLinkingSessionManager$Session` reinvocando periodicamente `SilentLinkingNativeRegistration` para rotacionar as chaves do Shortcake sob um novo `epochId`, com um caminho de probe/status/promoção/replay e rollback de registro "shadow". Isso é narrativa inferida sobre strings/campos found; não é um mecanismo de recuperação para uma sessão companion clássica perdida, nem uma desvinculação empurrada pelo servidor. A condição de gatilho concreta para um ciclo de rotação, e o transporte exato no tráfego de `R9f`/`RAW` (payload do canal lateral CRSC vs. uma stanza/IQ dedicada), são desconhecidos.

**Zero relevância para Baileys/velowa.** Protegido por criptografia nativa `ShortcakeJni` e por uma activity interna (`exported="false"`) alcançável apenas pela UI do próprio app, restrito inteiramente à categoria de companion wearable/smart-glasses própria do WhatsApp. Não toca o pareamento de companion clássico ADV/CRSC (§2-§4, o que um cliente multi-device de terceiros implementa), e nenhum mecanismo foi encontrado pelo qual ele desvincularia ou revincularia silenciosamente um companion Web/Desktop.

#### 9.3b Implementação nativa do ShortcakeJni — tabela de registro, dispatch ML-KEM e reuso do KEM PQXDH do libsignal (descompilação nativa, build 2.26.36.1, found)

Estende a lista de métodos JNI da §9.3 com achados do lado nativo da descompilação de `libwhatsapp.so` (2.26.36.1, Ghidra; found, não testado em runtime).

**Alterado desde a 2.26.36.1 (delta de lib nativa, found por strings/`nm -D`, não descompilado):** tudo abaixo está preso à 2.26.36.1. Na 2.26.49.6 `libwhatsapp.so` não tem string `ShortcakeJni`/`nativeResponder`; os nativos do Shortcake vivem em `librust.so` (crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4` vendorizado, X-Wing, `ml-kem 0.3.4` em Rust puro, zero strings `OQS_`). Na 2.27.2.2 o crate é `shortcake-jni`, a biblioteca `libshortcake_jni.so` (era `libshortcake_tethered.so`), `shortcake 0.1.0-pre.5`. Portanto as afirmações da 36.1 de que o backend ML-KEM é liboqs e é alcançado via `KEMPublicKey.encapsulateNative` do libsignal não valem para a 2.26.49.6 e posteriores (o caminho KEM PQXDH do libsignal ainda usa liboqs, mas o Shortcake não; seu papel é inferred a partir de caminhos de vendor). Os endereços Ghidra (`FUN_0060c2d4`, `FUN_0060c698`, `FUN_0060a3c4`, `@0x0076c660`, `@0x0076c39c`) são só da 2.26.36.1. Os tamanhos ML-KEM-768 (ek 1184 / ct 1088 / ss 32) e as constantes de `ShortcakeJni` foram reverificados no smali da 2.27.2.2 (9.3).

**Tabela de registro e dispatch:**

| Método | Assinatura JNI | Stub registrado → implementação |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` → implementação real `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | registrados via um helper compartilhado (endereços individuais não resolvidos) |

Os quatro são registrados na chamada `RegisterNatives` estilo `JNI_OnLoad` em `FUN_0060c2d4`. `ResponderStart` recebe dois `byte[]` de entrada (mensagem do iniciador + material de chave local) e retorna um `byte[]` (a mensagem do responder); `ResponderFinish` recebe quatro `byte[]` de entrada e retorna void — consistente com o handshake de 3 mensagens "Missing Shortcake message 1/3" já nomeado na §9.3.

**Dispatch de variante ML-KEM (found, descompilado):** o wrapper de encapsulamento KEM escolhe seu conjunto de parâmetros ML-KEM pelo tamanho da chave pública:

| Tamanho da chave pública | Variante | Tamanho do ciphertext | Segredo compartilhado |
|---:|---|---:|---|
| 800 B (`0x320`) | ML-KEM-512 | 768 B (`0x300`) | 32 B |
| **1184 B (`0x4a0`)** | **ML-KEM-768** (do Shortcake) | **1088 B (`0x440`)** | 32 B |
| 1568 B (`0x620`) | ML-KEM-1024 | 1568 B (`0x620`) | 32 B |

Uma segunda entrada de 32 bytes, verificada `== 0x20`, é a aleatoriedade/coins do encapsulamento — um caminho de encapsulamento determinístico (com seed) correspondendo ao estilo derand de `OQS_KEM_ml_kem_768_keypair_derand`. Esses tamanhos (ek 1184 / ct 1088 / ss 32) são exatamente FIPS 203 ML-KEM-768, confirmando a variante que a §9.3 já nomeia.

**Nenhum código KEM específico do Shortcake.** O backend ML-KEM é **liboqs** (símbolos `OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` presentes — a implementação de referência FIPS 203 da Open Quantum Safe), e a função em que `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate` chama não é um wrapper específico do Shortcake: é a **própria pilha JNI de PQ-KEM do libsignal** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) e `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`), a mesma classe KEM que o libsignal usa para o próprio **PQXDH** (extensão pós-quântica do X3DH). O handshake KEM de vinculação tethered do Shortcake reaproveita integralmente a primitiva PQ-KEM já existente do libsignal, em vez de uma vinculação ML-KEM separada escrita pelo WhatsApp.

**Ainda desconhecido** (precisa de Frida; não resolvido por esta passagem nativa): a transcrição do handshake em nível de bytes — como `ResponderStart`/`ResponderFinish` montam as mensagens no tráfego e misturam o segredo compartilhado ML-KEM na sessão, e o AEAD/transporte usado — é código Rust em `FUN_0060a3c4` e abaixo, monomorfizado e impraticável de transcrever estaticamente; resolver isso precisa de um hook em tempo real de `ShortcakeJni.nativeResponderStart/Finish` para extrair os `byte[]` reais do tráfego. Se o handshake é híbrido clássico+PQ ficou indeterminado nessa camada somente-nativa; o achado posterior do esquema do lado Java na §9.3a (`RAN.hnEpoch1EphPub` junto com `RAN.hnMlkemPub`) responde isso no nível de framing do protocolo — a transcrição bruta em bytes dentro de `ResponderStart`/`Finish` em si permanece aberta.

#### 9.3c Negociação de suíte pós-quântica do CRSC v3 e handoff skip (2.27.2.2, found salvo indicação)

Verificação estática da árvore consumer (`WA-APK-BETA/2.27.2.2`) e do proto extraído da 2.27.2.2 contra a 2.26.49.6; nada testado ao vivo. Os ids de classe são ids da 2.27.2.2.

| Item | Detalhe | Tier |
|------|--------|------|
| `CompanionEphemeralIdentity` (`X/D7k`) | `publicKey` **1**, `deviceType` **2**, `ref` **3**, **`offeredSuite` 4** (enum `X/Q32`, valor único `XWING=1`); o campo 4 é novo em relação ao proto da 2.26.49.6 (alterado na 2.27.2.2) | found |
| Identidade efêmera do primário (`X/PWQ`) | `publicKey` **1**, `nonce` **2**, `selectedSuite` **3** (`Q32`), **`handoffSkip` 4** (bool, novo na 2.27.2.2). O primário sempre escreve `XWING` em `selectedSuite`; nenhum leitor de `selectedSuite` foi encontrado neste APK, então o uso no lado do companion é desconhecido | found (campos, escritor); finalidade inferred |
| Escolha de suíte no primário | `CompanionRegOverSideChannelV3Manager` toma o caminho pós-quântico quando `offeredSuite == XWING` e o handler `ShortcakePqJni` está presente; um valor ausente ou desconhecido cai para `XWING` após `forNumber`. "X-Wing hybrid KEM" como significado do rótulo é inferred | found (ramo); leitura inferred |
| Primeira mensagem (`X/D6Y`) | `companionEphemeralIdentity` **1**, `commitment` **2**, `shortcakeMessage1` **3** (tamanho verificado `0x4e2` = 1250 B, passada a `ShortcakePqJni.checkMessageOne`; o contexto PQ só é criado se retornar 0). A resposta do primário carrega `primaryEphemeralIdentity` **16** e `shortcakeMessage2` **17** em uma mensagem separada (`MESSAGE_TWO_SIZE=0x482` = 1154 B) | found |
| `ShortcakePqJni` | pacote `crsc/crscv3/crypto`; nativos `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; códigos de status `OK=0`, -1 falha de decode, -2 tamanho inválido, -3 AAD vazio, -4 falha no start, -5 commitment divergente, -6 handle inválido, -7 falha no finish; carrega `shortcake_jni`. Novidade em relação à 2.26.49.6 desconhecida; framing da transcrição desconhecido | found (API); novidade desconhecida |
| Escritor de `handoffSkip` | definido `true` somente quando uma prova de pairing-handoff foi aceita (`validateHandoffProof` em `CompanionRegOverSideChannelV3Manager.A02`): feature flag ligada, app não em background, chave HMAC de 32 bytes mantida em `PairingHandoffKeyHolder` (a chave de 3.7 / 4.4 passo 7), prova presente como `pairing_handoff_proof` na notificação de passkey-prologue (`X/17n`); `completeRegistration` aborta quando "companion keys differ from the handoff attempt"; as activities de scanner e de digitar código salvam `muse_handoff_pairing_ref`. O que o companion pula (comparação SAS vs confirmação do usuário) não é mostrado; o lado consumidor é desconhecido | found (escritor, gate); finalidade inferred |

Não é pareamento: a resposta da API de telefone/wearable `PXH.phoneOffline` **12** e a `PW4.sortOrder` **3** da lista de contatos também mudaram na 2.27.2.2; pertencem ao canal de API de telefone do wearable (`PXH.phoneMessageType` tem `PAIRING_DATA`, `UNPAIR`, ...), o app nunca os lê (found).

### 9.4 Fricção / modo de defesa

`pair-device` anuncia os desafios suportados e retorna os `completed` na retentativa. O primário decide localmente exigir fricção quando o modo de defesa está ativo (`C271211x.A0N()`) e o desafio de fricção ainda não foi completado; essa decisão é tomada antes do primeiro IQ (`defense mode friction triggered`). A política do lado do servidor que envia `retry-after-challenges` não é visível (desconhecida).

### 9.5 Nenhuma atestação do cliente sobre o companion

Nada no payload do pair-device prova qual software o companion executa: `ref`, `pub-key`, chave de identidade, adv secret e caractere de plataforma são autodeclarados pelo QR. O que as assinaturas provam é que esta conta primária autorizou aquela chave de identidade. Qualquer verificação de "cliente oficial" é do lado do servidor (o veredito 465 só é tratado no lado do cliente).

### 9.6 Código no papel de companion no mesmo APK (breve)

| Item | Achado |
|------|------|
| Filhos do IQ `companion_hello` | `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, `companion_platform_id`, `companion_platform_display`, `link_code_pairing_nonce`; attr `should_show_push_notification` (found, `C0YS`) |
| código | `K1T.A00` base32 de 5 bytes aleatórios (4.3) |
| rotacionar QR | IQ `pair-device-rotate-qr` com attrs `stage` 0/1/2 e `sentinel` opcional, filho `ref` |
| IQs md entrantes | `pair-device`, `pair-success`, `ref`, `companion_reg_refresh`, `integrity` (ids 242, 243, 266, 278, 279) |
| conteúdo de `pair-success` e resposta `pair-device-sign` do companion | não rastreado nesta build: desconhecido |

---

## 10. Baileys (`baron-baileys-v2`)

Comparado com o código-fonte local; apenas correspondências e uma diferença que foram verificadas em ambos os lados.

| Item | APK 2.26.41.6 | `baron-baileys-v2` | Resultado |
|------|---------------|--------------------|--------|
| Payload do QR | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | corresponde (4 campos) |
| Derivação do código de pareamento | PBKDF2-SHA256 131072 it., alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`, mesmo alfabeto (`crypto.js`, `generics.js`) | corresponde |
| Bundle de chave | `[salt32 ‖ nonce12 ‖ GCM]`, info `link_code_pairing_key_bundle_encryption_key`, texto claro identity ‖ identity ‖ random32 | mesmo layout (`messages-recv.js`) | corresponde |
| adv secret | HKDF(salt zero, `eph ‖ DH(identity) ‖ random`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | corresponde |
| Wrapper HMAC | HMAC-SHA256(adv secret, [06 05 para hosted ‖] bytes de ADVSignedDeviceIdentity) | igual (`validate-connection.js`) | corresponde |
| Mensagens de assinatura de conta / dispositivo | `06 00 ‖ details ‖ companionIdentity`; `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | igual | corresponde |
| Prefixo hosted da key-index-list | o verificador e o assinante usam `06 02` para toda lista; `06 07` é o prefixo de atestação não-E2EE | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]` usado quando `accountType == HOSTED` (`chats.js`) | **difere**; o fluxo hosted não é exercitado por esta build consumer, então o efeito da diferença é desconhecido |

Nenhuma afirmação de "por que falha" é feita: um companion Baileys que segue as linhas que correspondem é consistente com o que o primário faz parsing aqui; a aceitação pelo servidor não é verificável de forma estática.

---

## 11. Fluxos completos

### 11.1 Fluxo de QR

```
[Companion]  shows QR  https://wa.me/settings/linked_devices#ref,noisePub,identityPub,advSecret[,platform]
     │
     ▼
[Primary]    scan → C45741Jxy.A02 → C45423Jrn → C44423JaU
     │       checks: -9 / -13 / -17 / -8 / -10 ; defense mode → challenges (-20)
     │       incrementCurrentKeyIndex ; ts = C24270w6.A00()
     │       details  = ADVDeviceIdentity{rawId, ts, keyIndex, accountType, deviceType}
     │       accSig   = Curve25519.sign(P.priv, 06 00 ‖ details ‖ companionIdentity)
     │       signed   = ADVSignedDeviceIdentity{details, P.pub, accSig}
     │       wrapper  = ADVSignedDeviceIdentityHMAC{signed, HMAC-SHA256(advSecret, signed)}
     │       list     = ADVSignedKeyIndexList (sig 06 02)
     │       K        = HKDF(salt = noisePub, IKM = advSecret, "Canonical Ent Companion Nonce Encrypt")
     ▼
iq set xmlns=md  <pair-device> ref, pub-key, device-identity, key-index-list ts, client-props, pem, … </pair-device>
     │
     ▼
[WA Server]   (not observed) validates, creates device jid, sends pair-device / pair-success to the companion
     │
     ▼
Result to primary: <device jid/> <companion-props/>   (or retry-ts / retry-after-challenges / retry-with-method / error 465, 496, …)
     │
     ▼
[Primary]    store CJY record, adv_timestamp_sec = list ts, start history sync
     │
     ▼
[Server → Primary]  notification devices add{device_hash, device…, key-index-list ts}  → SyncDeviceNotificationRunnable → verify (5.5)
```

### 11.2 Fluxo de código de pareamento

```
[Companion]  iq link_code_companion_reg stage=companion_hello
     │         wrapped_ephemeral = salt32 ‖ iv16 ‖ AES-CTR(PBKDF2(code, salt), ephPub)
     ▼
[WA Server]  → notification stage=companion_hello  → [Primary] C10J (id 252)
     │                                               store hello (ttl ≤ 360 s), push notification
     │                                               user types 8-char code
     ▼
[Primary]    unwrap companion eph pub ; make own eph pair ; eph = X25519(...)
     │         iq link_code_companion_reg stage=primary_hello
     │             wrapped_primary_ephemeral_pub, primary_identity_pub, link_code_pairing_ref
     ▼
[Companion]  eph = X25519(...) ; bundle = salt32 ‖ nonce12 ‖ GCM(HKDF(eph, salt), companionId ‖ primaryId ‖ random32)
     │         iq stage=companion_finish
     ▼
[WA Server]  → notification stage=companion_finish → [Primary] KYB
     │            decrypt, check both identities, advSecret = HKDF0(eph ‖ DH(id) ‖ random, "adv_secret")
     ▼
[Primary]    pair-device IQ (same as 11.1, pub-key = companion_server_auth_key_pub)
     ▼
(11.1 continues)
```

### 11.3 Desvinculação

```
[Primary UI / auto trigger]
     │   remove-companion-device jid=… reason=…     (or all="true")
     ▼
iq set xmlns=md  →  [WA Server]  →  result (optional coex_token)
     │
     ▼
[Primary]   remove local record, new key-index-list on next update (iq key-index-list ts)
[Server → other devices]  notification devices remove{…}
```
