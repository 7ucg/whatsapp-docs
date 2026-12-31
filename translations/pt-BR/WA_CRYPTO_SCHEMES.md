<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# Catálogo de Construções Criptográficas do WhatsApp — Relatório Completo de RE
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Catálogo das construções criptográficas documentadas no research archive (envelope `#PWD_WA:11`, casos de uso HKDF do message-secret, chaves de mídia, transporte Noise, wrap do link-code e `adv_secret`, assinaturas ADV, Shortcake, OPAQUE / VOPRF, tokens ACS, WAFFLE / WASafe, chaves syncd, chaves de chamada, backup crypt15), com entradas, parâmetros de KDF / cifra / MAC, o que o `Tools/wa-decrypt` consegue decifrar e o tier de evidência de cada uma

---

## 1. Visão geral

Este relatório é um índice de construções, não uma descrição de protocolo: cada linha aponta para o relatório que contém a análise completa e repete apenas as primitivas, rótulos e tamanhos. Tudo é análise estática (smali, extração de proto, strings nativas, Ghidra / `nm` em `.so` distribuídos); nada aqui foi observado em tráfego real. Os testes de round-trip do `Tools/wa-decrypt` são vetores locais determinísticos (tier `tested` apenas para o vetor local, nunca contra um servidor real).

### 1.1 Construções em resumo

| # | Construção | Família | Primitivas | Relatório de detalhe | Esquema `wa-decrypt` | Tier |
|---|--------------|--------|------------|---------------|---------------------|------|
| 3 | Envelope de senha `#PWD_WA:11` | wire, conta | wrap RSA-PKCS1 de chave AES-256-GCM | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (implementado) | `found` |
| 4 | Casos de uso do message-secret | wire, extras do E2EE | HKDF-SHA256 (salt zero) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (implementado, info simplificado, ver 17.2) | `found` |
| 5 | Chaves de mídia | wire, mídia | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 a 5 | `media_enc` (implementado) | `found` |
| 6 | Transporte Noise | wire, chatd | Noise XX / IK (+ variantes ML-KEM-512), AES-GCM, SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | nenhum | `found` |
| 7 | Wrap do link-code e `adv_secret` | wire, pareamento | PBKDF2-HMAC-SHA256, AES-256-CTR, X25519, HKDF, AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | nenhum | `found` |
| 8 | Assinaturas ADV | wire, pareamento | assinaturas Curve25519 (XEdDSA), HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | nenhum | `found` / `inferred` (ligação) |
| 9 | Shortcake (vinculação tethered, CRSC v3) | wire, pareamento | híbrido ML-KEM-768 + X25519, rótulos HKDF, Rust nativo | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | nenhum | `found` (API, rótulos), `unknown` (transcrição) |
| 10 | OPAQUE (WES) | wire, backup criptografado | VOPRF-06, KSF PBKDF2-HMAC-SHA512, variante AKE desconhecida | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (stub) | `found` (strings), `unknown` (layout) |
| 11 | VOPRF de credencial anônima ACS | wire, privacidade | VOPRF de cegamento aditivo sobre Ed25519 / ristretto255, SHA-512, DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (apenas parse de arquivo do dispositivo) | `found` |
| 12 | Token de integridade WAFFLE / WASafe | wire, integridade | X25519-ECIES, AES-GCM (mbedtls), base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (stub, apenas framing) | `found` (envelope), `unknown` (KDF) |
| 13 | Chaves de mutação syncd | wire, app state | HKDF-SHA256 (160 B), AES-256-CBC, HMAC-SHA512 / SHA256, LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | nenhum | `found` |
| 14 | Chaves de chamada | wire, chamadas | chave de 32 B sob sessão Signal; derivações HKDF-SHA256 | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (parcial, HKDF genérico) | `found` (transporte), `inferred` (cadeias) |
| 15 | Backup crypt15 | dispositivo | HKDF + AES-256-GCM (ferramenta), hierarquia de chaves no APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (parcial) | `inferred` (layout da cifra), `found` (prefixo, arquivos de chave) |

Os números da primeira coluna são os números de seção deste relatório. A seção 2 traz os blocos de construção compartilhados, a 16 o inventário de rótulos, a 17 o ferramental em detalhe, a 18 os limites.

### 1.2 O que não é uma construção neste catálogo

| Item | Onde é tratado |
|------|---------------------|
| Sessões pairwise Signal, sender keys, upgrade de sessão PQ (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` em `axolotl.db`) | esquema em [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); não decomposto aqui (sem entrada `crypto_schemes` no research archive) |
| Transporte Tigon / DGW | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Key attestation do Keystore ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (assinatura, não um esquema de criptografia) |
| Chave de revelação de mensagem agendada (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: chave de revelação aleatória, não o HKDF do message-secret |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Base de versão

| Construção | Versão mais nova contra a qual as afirmações foram verificadas | Como |
|--------------|-----------------------------------------------|-----|
| `#PWD_WA:11` | 2.27.2.2: apenas literal e strings de cifra; layout de 2.26.36.1 / 2.26.41.6 | `rg` no smali 2.27.2.2 (`X/HE6`, `X/H33`, `X/A4l`, `X/ZcH`) |
| Message secret | 2.27.2.2 (reverificação do research archive, smali + proto) | research archive `Protocols/message-secret-encryption/info.md` |
| Chaves de mídia | 2.27.2.2 (strings info, guarda de 80 bytes, `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 para os 12 nomes de padrão e tamanhos TLV; ordem de mix de 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| Link code, `adv_secret` | strings de rótulo de 2.27.2.2 revistas (`X/RQr`, `X/17f`); passos de 2.26.41.6 | `rg` |
| ADV | strings de 2.27.2.2; algoritmo do nativo 2.26.36.1 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (constantes, rótulos `X/ZBi`, nomes de crate) | `rg` + research archive |
| OPAQUE / VOPRF | strings de 2.27.2.2; endereços de função de 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` 21.608 B, `libwasafedeps.so` inalterado) | delta de native-libs do research archive |
| syncd | rótulos de 2.27.2.2 (`X/QRv`, `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: apenas o literal do rótulo | `rg` (`X/1PF`) |

Os ids de classes ofuscadas mudam a cada build; todo id abaixo traz sua versão.

---

## 2. Blocos de construção compartilhados

| Bloco | Parâmetros | Onde é usado | Tier |
|-------|------------|------------|------|
| HKDF-SHA256, helper do app | extract = `HMAC-SHA256(salt, ikm)`; expand = laço da RFC 5869 com contador de um byte; o salt são **32 bytes zero** salvo indicação em contrário; `info` em bytes brutos | message secret, mídia, syncd, Noise (`mixKey`), pareamento, chaves de chamada | `found` |
| Classe helper do HKDF | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` a chama com comprimento 32) | | `found` |
| AES-GCM | JNI nativo (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, argumento de tamanho de tag `0x10`) para message secrets; estilo BouncyCastle (`C39061iT`) no Noise; `AES/GCM/NoPadding` em `X/H33` para `#PWD_WA` | IV de 12 bytes, tag de 16 bytes anexada ao ciphertext | `found` |
| Curve25519 | provider `org.whispersystems.curve25519` escolhido em runtime (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; segunda pilha nativa `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | DH do Noise, assinaturas ADV, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) no OPAQUE; libsodium `crypto_hash_sha512` nas libs ACS | OPAQUE, ACS | `found` (forma da chamada), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` e `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (ambos em `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. Envelope de senha `#PWD_WA:11`

### 3.1 Parâmetros (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; literal `#PWD_WA:11:` em `X/HE6`, 2.27.2.2)

| Item | Valor |
|------|-------|
| Busca da chave no servidor | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, schema `whatsapp-android-www`), retorna `wa_password_encryption_key { public_key, key_id }`; chave RSA X.509 SPKI em PEM |
| `epoch` | segundos, do helper de relógio do app (`AbstractC81703e8.A09` = ms / 1000 em 2.26.36.1); ajuste pelo horário do servidor inferido |
| Chave AES | 32 bytes aleatórios (`KeyGenerator` 256) |
| IV | 12 bytes aleatórios |
| AEAD | `AES/GCM/NoPadding`, **sem AAD** neste caminho; saída dividida em `ct` e `tag` de 16 bytes |
| Wrap da chave | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; comprimento do wrap = comprimento do módulo (256 B para 2048 bits) |
| `key_id` | 1 byte, deve estar entre 1 e 255 |
| Codificação | flags Base64 `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (flag 11) |

### 3.2 Layout do blob

| Offset | Tamanho | Campo |
|--------|------|-------|
| 0 | 1 | byte de versão `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | chave AES com wrap RSA |
| 16 + `len` | 16 | tag GCM |
| 32 + `len` | n | ciphertext |

Forma em string: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` é a versão do formato; o byte de versão interno é `0x01`.

### 3.3 Variantes e usuários

| Variante | Parâmetros | Tier |
|---------|------------|------|
| PKCS1 (`A02`, via `A08`) | layout acima, usado para a senha | `found` |
| OAEP (`A03` / `A06` em `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, IV GCM fixo todo zero, AAD obrigatório, a nota de 2.26.36.1 diz que RSA >= 4096 bits é verificado apenas aqui | `found` |
| `A07` | inverso de `A03`: unwrap RSA-OAEP + decifração AES-GCM | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | strings em `X/A4l`, `X/ZcH` (2.27.2.2); "blob de senha vinculado ao WAFFLE" é inferido, semântica não decompilada | `found` (string), `inferred` (papel) |

| Consumidor | Notas | Tier |
|----------|-------|------|
| Segundo fator do registro | enviado como `security_code` (`/v2/security`); o servidor se baseia no prefixo `#PWD_WA:`; controlado pela AB-prop 26215 (2.26.36.1) | `found` |
| Criar / alterar canônico (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | variável `encrypted_password`; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| `exchangeNonce` de recuperação | o payload é JSON `{version:1,timestamp,password}` antes do wrap | `found` |

Ferramental: `pwd_wa11` monta (`--encrypt`) e faz parse da string; a decifração exige a chave **privada** RSA do servidor, então só abre blobs que a própria ferramenta montou. O round-trip PKCS1 e OAEP é coberto por `test_pwd_wa11_roundtrip_pkcs1_and_oaep` (vetor local). Entradas que o chamador deve fornecer: `rsa_public_key` + `key_id` (cifrar), `rsa_private_key` (decifrar).

Discrepância (não resolvida): a nota do research archive de 2.26.36.1 diz que a chave tem 4096 bits e também mostra chaves com wrap de 256 bytes "para a chave real de 2048 bits"; 256 B corresponde a um módulo de 2048 bits. O tamanho real da chave é `unknown`. O caminho PKCS1 não verifica o tamanho do módulo (`HOZ.A06` de 2.26.41.6 é a única verificação de tamanho).

---

## 4. Casos de uso HKDF do message-secret

### 4.1 Derivação (`found`, 2.26.35.8; estrutura reconfirmada em 2.27.2.2 em `EQf.A02`)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

Sem separadores entre os quatro componentes. Os JIDs estão na forma de usuário (sem dispositivo); se o helper remove dispositivos é decidido pelos chamadores (não reverificado em 2.27.2.2). Sender e modifier podem ser JIDs de número de telefone ou LIDs; receptores sem mapeamento podem tentar ambos os candidatos e deixar a autenticação GCM decidir.

### 4.2 Parâmetros

| Item | Valor | Tier |
|------|-------|------|
| Secret | 32 bytes (`invalid message_secret secretSize` caso contrário, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 bytes (`invalid encIv ivSize`) | `found` |
| Tag | 16 bytes anexados (argumento de tamanho de tag `0x10` para `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Cifra | AES-256-GCM, nativo; rotina nativa em nível de byte não lida | `found` (chamada), `unknown` (corpo nativo) |
| Saída | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Casos de uso

| String do caso de uso | Portador (campo em `Message`) | AAD | Gate | Tier |
|-----------------|------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | vazio | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | vazio | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**, tipo **1** | vazio | | `found` |
| `Message Edit` | `secretEncryptedMessage`, tipo **2** | flag A/B **17811** (`0x4593`, `EoZ`) | | `found` |
| `Poll Edit` | `secretEncryptedMessage`, tipo **4** | vazio | flag kill-switch de recebimento **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`, tipo **5** | vazio | flag kill-switch de recebimento **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | caminho de bot | `keyId ‖ 0x00 ‖ modifier.raw` (vínculo com stanza-id) | | `found` |
| `Report Token` | token de denúncia, `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | nativo | | literal `found` apenas no `libwhatsapp.so` nativo; papel `inferred` |

Campos de `secretEncryptedMessage`: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; o valor de tipo 3 não existe (o enum `Ddk` de 2.27.2.2 mapeia 0, 1, 2, 4, 5). `secretEncryptedMessage` aninhado é rejeitado e a message key resultante deve ser igual à externa (`EoZ` de 2.27.2.2).

### 4.4 Derivação em dois estágios do WASA (bot) (`found`, ramo WASA de `EQf.A02` em 2.27.2.2)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` deve ser um JID de usuário (`WASA info jid must be a UserJid (hatch_jid)`). Contrapartida nativa `WcmBotMessageSecretAPICreateWithMessageSecret` (papel inferido).

### 4.5 Classes (2.27.2.2, mudam a cada build)

| Papel | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Derivação incl. WASA | `AbstractC33322EfC.A02` | `EQf` |
| Helper de decifração / seleção de AAD | `C33285Eeb.A04` | `EPi` |
| Caminho de cifração | `C33285Eeb.A03` | `FB2` |
| Edições (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| Enum `SecretEncType` | `E2Q` | `Ddk` |

Ferramental: `message_secret` (ver 17.2 para o limite da info string). O chamador fornece o `message_secret` de 32 bytes (do `MessageContextInfo` da mensagem original), o IV e os componentes do info; a ferramenta nunca extrai secrets.

---

## 5. Chaves de mídia

### 5.1 Derivação (`found`, 2.26.41.6; `X/H2g.A01` de 2.27.2.2 ainda guarda o comprimento `0x50` e fatia em 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Janela de reuso da chave: `172800000 ms + nextInt(86400000)` (2 a 3 dias). Decifração por faixa (ranged): quando o início da faixa não é 0, os primeiros 16 bytes lidos são o IV; chunks internos `AES/CBC/NoPadding`, último chunk PKCS#5 (inferido da seleção de cifra).

### 5.2 Strings info do HKDF (`found`, `MmsType`; 2.27.2.2 tabela em `X/0m9`, 15 contextos `WhatsApp ... Keys` mais `Group History`)

| Info | Usado para |
|------|----------|
| `WhatsApp Image Keys` | imagem, sticker, imagem de newsletter, capa de business, kyc-id |
| `WhatsApp Video Keys` | vídeo, ptv, gif |
| `WhatsApp Audio Keys` | áudio, ptt |
| `WhatsApp Document Keys` | documento, `db`, `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | miniaturas por tipo |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (blobs externos do syncd) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (única entrada que não tem a forma `WhatsApp <X> Keys`) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | pacotes de stickers |
| `WhatsApp Payment Background Keys`, `WhatsApp Music Artwork Keys` | fundo de pagamento, arte de música |
| `waffle_hkdf_info`, `PAYMENT_DOC_UPLOAD`, `ads-image` / `ads-video` | mídia WAFFLE, documento de pagamento, anúncios (strings info literais como armazenadas) |

### 5.3 Chave de mídia non-E2EE (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` campo **74**: `mediaKeyDomain` **1** (0 desconhecido, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Verificação controlada pela flag **24661** (call site não encontrado em 2.27.2.2: unknown). Quais produtos usam o domínio NON_E2EE: unknown.

Ferramental: `media_enc` decifra um `.enc` baixado dados `media_key` e `media_type` (ver 17.3 para duas diferenças em relação ao app).

---

## 6. Transporte Noise

### 6.1 Parâmetros (`found`, 2.26.41.6; as 12 strings de padrão revistas em `X/1l2`, 2.27.2.2)

| Item | Valor |
|------|-------|
| Prólogo | `WA 06 03` entra no hash do estado após o nome do padrão |
| Nomes, clássicos | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, `Noise_XXfallback_25519_AESGCM_SHA256` (preenchidos com NUL até 32 bytes; nomes mais longos passam por hash SHA-256) |
| Nomes, PQ | `Noise_XXkem_`, `Noise_XXkem-FS_`, `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`; `Noise_IKkem+`, `Noise_IKkem-FS+`, `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`; formas `...fallback_` correspondentes |
| Hash | SHA-256, `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`; `ck = okm[0:32]`, `k = okm[32:64]`, `n = 0` |
| AEAD | AES-256-GCM, IV de 12 bytes = `00000000 ‖ n (big-endian 8 B)`, AAD = `h`, tag de 128 bits |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`; `sendKey = okm[0:32]`, `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`); TLV da chave pública PQ do servidor tipo `0x02`, comprimento 800; tipo do cabeçalho TLV `0x01`; TLV do ciphertext FS tipo `0x04`, comprimento 768 (strings ainda presentes em `X/1jx`, `X/1kk`, 2.27.2.2) |
| Política PQ | flag **20161** (modo NONE / ENABLE / ENFORCE), flag **34536** (variante `IKKEM`, `IKKEM_FS`, `XXKEM_EPH_IKKEM2`, `XXKEM_EPH_ONLY`) |
| Cadeia de certificados | `NoiseCertificate` leaf e intermediário, emissor `WhatsAppLongTerm1`, chave raiz pinada; janela de validade não lida (2.27.2.2: apenas `serial`, `issuerSerial`, `key` são lidos) |

### 6.2 Sequência XX

| # | Direção | Operações de estado |
|---|-----------|------------------|
| 1 | C para S: ClientHello (efêmera) | `mixHash(e_c)` |
| 2 | S para C: ServerHello (efêmera, estática, payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, decifrar a estática, `mixKey(DH(e_c, s_s))`, decifrar a cadeia de certificados |
| 3 | local | a chave leaf deve ser igual a `s_s` |
| 4 | C para S: ClientFinish (estática, payload) | cifrar `s_c`, `mixKey(DH(s_c, e_s))`, cifrar ClientPayload |
| 5 | local | `split()`, ambos os contadores 0 |

Passos PQ: o ciphertext de encapsulamento passa por `mixHash`, o segredo compartilhado por `mixKey` (estrutura found, posicionamento dos TLVs no wire não decodificado). `static_pq_key` (base64) em `<success>` é lida apenas para a variante `IKKEM_FS`. As transcrições de resume (IK) e fallback são inferidas do modificador de fallback padrão do Noise.

Ferramental: nenhum. Uma captura passiva não pode ser decifrada com o registry; as chaves de sessão existem apenas dentro do handshake.

---

## 7. Wrap do link-code e `adv_secret`

### 7.1 Link code e wrap (`found`, 2.26.41.6 `K1T`; strings de rótulo em `X/RQr`, `X/17f`, 2.27.2.2)

| Passo | Parâmetros |
|------|------------|
| Código | 5 bytes aleatórios codificados como 8 caracteres de 5 bits, alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 símbolos) |
| Código para chave | PBKDF2-HMAC-SHA256, **131072** iterações, saída de 256 bits, senha = caracteres do código, salt = primeiros 32 bytes do blob com wrap |
| Chave efêmera com wrap | `[salt 32 ‖ IV 16 ‖ ciphertext AES-256-CTR]`, plaintext = chave pública X25519 de 32 bytes, comprimento mínimo 48 |
| Resposta do primário | própria chave X25519 efêmera com wrap da mesma forma (salt e IV novos, mesmo código) |

### 7.2 Key bundle e `adv_secret` (`found`, `KYB` case 0 / `K1T.A03`, 2.26.41.6)

| Passo | Parâmetros |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Bundle | `[salt 32 ‖ nonce 12 ‖ ciphertext+tag AES-256-GCM]`, mínimo 44 bytes |
| Chave do bundle | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Plaintext do bundle | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Chave de handoff | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, mantida em `PairingHandoffKeyHolder`; usada como chave HMAC de `pairing_handoff_proof` (`X/Qn0`, 2.27.2.2) |

O caminho QR carrega o `adv_secret` como campo QR base64 **4** (gerado pelo companion; ver [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). Ele é a chave HMAC do wrapper ADV (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); contas hosted prefixam `06 05` aos dados do MAC.

Um rótulo separado `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) está presente para o registro de companion de usuário canônico; sua construção não foi rastreada (unknown).

Ferramental: nenhum.

---

## 8. Assinaturas ADV

### 8.1 Prefixos (`found`, 2.26.41.6 `AbstractC051108f`)

| Prefixo | Assina | Signatário |
|--------|-------|--------|
| `06 00` | assinatura de conta: `prefix ‖ details ‖ companion identity pub` | chave de identidade do primário |
| `06 05` | assinatura de conta hosted; também prefixado aos dados do HMAC hosted | chave de identidade do primário / adv secret |
| `06 01` | assinatura de dispositivo: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | chave de identidade do companion |
| `06 06` | assinatura de dispositivo hosted | chave de identidade do companion |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | chave de identidade do primário |
| `06 07` | atestação non-E2EE ("híbrida") (`AeaUtils`) | chave de identidade do primário |

Chaves: 32 bytes com byte de tipo `5`; assinaturas de 64 bytes; HMAC `HmacSHA256`. Mensagens proto: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Tipos de conta: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Algoritmo

| Afirmação | Evidência | Tier |
|-------|----------|------|
| O signatário do lado Java é o provider curve25519 do Signal (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| O `oxidized-curve25519` nativo implementa XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) sobre `curve25519-dalek 4.1.3` | strings de caminho de fonte Rust, `libwhatsapp.so` 2.26.36.1; movido para `librust.so` / `libwhatsappmerged.so` em 2.26.49.6; o `librust.so` de 2.27.2.2 tem `liboxidized_curve25519_jni.so` e `VEdDSA_25519_SHA512_Elligator2` | `found` |
| A cadeia ADV especificamente chama `oxidized-curve25519` | call site não rastreado | `inferred` |
| Regra de timestamp: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, monotônico por conta | `C24270w6.A00` | `found` |

Ordem de verificação no wire: chave do primário conhecida, chave do companion faz parse, assinatura de conta, assinatura de dispositivo, assinatura da lista de key index e consistência do timestamp ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Ferramental: nenhum.

---

## 9. Shortcake (vinculação tethered, CRSC v3)

| Item | Valor | Tier |
|------|-------|------|
| KEM | ML-KEM-768: chave pública 1184 B (`0x4a0`), ciphertext 1088 B (`0x440`), segredo compartilhado 32 B; constantes de `ShortcakeJni` `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Híbrido | `hnEpoch1EphPub` (efêmera clássica) ao lado de `hnMlkemPub` (ML-KEM-768) no envelope de bootstrap: ECDH clássico mais KEM PQ | `found` (campos), `inferred` (combinação) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4** enum `XWING = 1`; o primário escreve `XWING` em `selectedSuite` **3**; "KEM híbrido X-Wing" como significado é inferido (2.27.2.2) | `found` (campo), `inferred` (significado) |
| Mensagens PQ do CRSC v3 | `shortcakeMessage1` com tamanho verificado `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); nativos `ShortcakePqJni` `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; status `OK 0`, -1 decode, -2 length, -3 AAD vazio, -4 start, -5 commitment divergente, -6 handle, -7 finish | `found` |
| Crate nativa | 2.26.36.1: `libwhatsapp.so` com ML-KEM do liboqs via libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (Rust puro, sem `OQS_`); 2.27.2.2: crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (strings) |
| Rótulos de contexto HKDF (`X/ZBi`, 2.27.2.2; todos os sete reencontrados) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Transcrição do handshake, AEAD, como o segredo do KEM é misturado | código Rust, não transcrito | `unknown` |
| Rotação / migração de epoch (registros "shadow") | strings `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; o papel é inferido | `found` (strings), `inferred` (papel) |

O caminho KEM PQXDH do libsignal ainda usa liboqs (2.26.49.6 e posteriores); apenas o Shortcake o abandonou. Ferramental: nenhum (exige um hook ao vivo de `nativeResponderStart/Finish` para capturar a transcrição em bytes).

---

## 10. OPAQUE (WES) e as tags VOPRF-06

### 10.1 O que está presente

| Item | Valor | Tier |
|------|-------|------|
| Máquina de estados | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` em `libwhatsapp.so` (reconfirmado em 2.27.2.2) | `found` |
| Tags OPRF | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; id do ciphersuite anexado em runtime não capturado | `found` (tags), `unknown` (id da suite) |
| Hash | SHA-512 (init / update / finish do mbedTLS nas funções de hash-to-group e finalize) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: senha = saída OPRF de 64 bytes, salt = ASCII `OPAQUE_PBKDF2_SALT` (18 bytes), comprimento derivado 64, md type `0xb` (SHA-512 na numeração do mbedTLS 3.6, inferido), número de iterações é argumento do chamador | `found` (forma), `inferred` (hash) |
| Pós-KSF | `mbedtls_hkdf_extract` + três `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Segunda pilha | `com/facebook/vesta/VestaClient` para `libvesta_client_jni.so`, `opaque-ke` vendorizado em `librust.so` | `found`; qual pilha atende um login real é `unknown` |

### 10.2 Quem chama

| Pergunta | Achado | Tier |
|----------|---------|------|
| A senha da conta usa OPAQUE? | Não: o caminho da senha monta `#PWD_WA:11` (seção 3); `SetPasswordMutation` / `CheckPasswordMutation` não têm call site | `found` (ausência nos caminhos lidos) |
| Chamador Java da máquina de estados nativa | protocolo de backup criptografado (prefixo de log `encb/`): `EncBackupViewModel`, IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; as chamadas nativas de finish recebem `100000` | `found` (Java), `inferred` (ligação com `WESOpaque*`, `100000` = iterações PBKDF2) |
| Resposta do begin-login | verificação Ed25519 de `l2` com `l2_sig` e `ed_pub`; campos `count`, `backoff`, `max_attempts` | `found` |
| Qual lib VOPRF o OPAQUE chama | `NativeVOPRFExtension` do libsignal (tags VOPRF06) vs `libvoprf-*.so` do Meta ACS: não rastreado | `inferred` (VOPRF06) |
| Layouts de KE1 / KE2 / KE3 e do registration-record, variante AKE, conteúdo do envelope, export-key / MAC | não decompilado | `unknown` |

Ferramental: `opaque` é um stub; não existe operação fora do dispositivo. Correção trazida do research archive: o resumo do registry "additive-blinding VOPRF-06 over 25519" mistura duas bibliotecas; o cegamento aditivo está nas libs ACS (seção 11), as tags OPAQUE estão em `libwhatsapp.so`.

---

## 11. VOPRF de credencial anônima ACS

| Item | Valor | Tier |
|------|-------|------|
| Bibliotecas | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, exports da bridge JNI `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; idênticas byte a byte em 2.27.2.2 e 2.26.49.6 exceto a nota de build-id | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (aditivo, não multiplicativo como na RFC 9497) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; contexto `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / segredo compartilhado | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` em um buffer de 64 bytes fornecido pelo chamador (2.26.49.6) | `found` |
| DLEQ | desafio de prova única `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; contexto em lote `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Consumidores Java | código `ACSToken/` em `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) via `com.whatsapp.infra.acs.VoprfEd25519`; `NativeVOPRFExtension` do libsignal (`libcurve25519.so`) faz blind / unblind; nenhum chamador do WhatsApp dos wrappers `com.facebook.privacy.acs.Voprf*` | `found` |
| Operações | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (apenas assets; transporte não rastreado) | `found` (ids), `unknown` (uso) |
| Estado no dispositivo | `shared_prefs/acs_token_WA_*.xml`: valores base64 `original_token_string`, `shared_secret_string` | `found` |

Ferramental: `acs_token` faz parse do XML do dispositivo em comprimentos e hex (sem decifração: os valores estão em base64 em repouso, não criptografados adicionalmente); coberto por `test_acs_token_parse_real_device`. O esquema não toca o VOPRF.

---

## 12. Token de integridade WAFFLE / WASafe

### 12.1 Envelope (`found`, decompilação de `libwasafedeps.so` de 2.26.36.1; biblioteca inalterada em 2.27.2.2)

| Passo | Operação |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 bytes aleatórios, com clamp Curve25519, escalar privado efêmero X25519 |
| 2 | pública efêmera = escalar * ponto base |
| 3 | ECDH X25519 com a chave pública do servidor (`WASafeDepsCryptoInputSetServerPublicKey`); escalar zerado |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` sobre os dados de sinal (entrada limitada a `< 0x2801` = 10241 B) sob uma chave derivada do segredo compartilhado |
| 5 | saída `ephemeral_pub ‖ ciphertext+tag AES-GCM`, base64: o valor que `WASafeSignalsGetBase64EncodedData` retorna |

Ciclo de vida: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so` resolve `libwasafe.so` via `dlsym` e a encapsula como `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 Por versão

| Item | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Tier |
|------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | stub, armazena `0x1092` | função de 0x444 bytes, argumento bitmask, 14 strings decodificadas, 10 verificações (comparações de system-property `0x564d01` a `0x564d07`, três sondagens `stat()` `0x564d08` a `0x564d0a`); a metade alta `0x564d` = ASCII "VM" lida como marcadores de emulador | `found` (estrutura), `inferred` (significado) |
| Tamanho de `libwasafe.so` | 12.960 B (2.26.49.6) | 21.608 B | `found` |
| `libwasafedeps.so` | | 15.384 B, mesmo sha256 que 2.26.49.6 | `found` |
| Chave pública do servidor | constante de 32 bytes | idêntica byte a byte (prefixo sha256 `eb99a0d5`), offset de arquivo `0xe4b` | `found` |
| KDF do segredo compartilhado para a chave AES, derivação do nonce GCM | | | `unknown` |
| Conteúdo dos sinais, valores de `WASafeDetectionType`, nomes e caminhos de propriedades (criptografados em repouso) | | | `unknown` |

A constante de build id visível em Java (`jnidispatchI(5)`, atributo WAM 15611) é o build id do app (`0x441bd5d0` em 2.27.2.2), não um valor do WASafe (found).

Ferramental: `waffle_token` apenas faz o framing do blob base64 (comprimento total, primeiros 32 bytes presumidos como chave pública efêmera, comprimento do resto); não consegue decifrar sem a chave privada do servidor (mantida no servidor, não no cliente) e o KDF.

---

## 13. Chaves syncd (app state)

| Item | Valor | Tier |
|------|-------|------|
| Chaves de mutação | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (rótulo em `X/QRv`, 2.27.2.2) | `found` |
| Divisão | 0-31 chave de índice (HMAC-SHA256); 32-63 chave de valor (AES-256-CBC); 64-95 chave MAC de valor (HMAC-SHA512); 96-127 chave MAC de snapshot; 128-159 chave MAC de patch | `found` |
| Registro | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 bytes = 64 lanes u16 little-endian; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; somar ou subtrair lanes mod 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| Blobs externos | chave estilo mídia com info `WhatsApp App State Keys` (seção 5.2) | `found` |
| Sync key | aleatória, não derivada de chaves Signal; compartilhada por mensagens de compartilhamento de chave de app-state | `found` |

Ferramental: nenhum no `wa-decrypt`. Detalhe: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Chaves de chamada

| Item | Valor | Tier |
|------|-------|------|
| Call key | 32 bytes aleatórios, entregues por dispositivo dentro de uma `Message` criptografada com Signal (campo `call.callKey` **1**) em `<enc v type="msg" or "pkmsg">`; `session_type="pq"` marca uma sessão Signal PQ | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 para 4 bytes | `found` |
| Rótulos do engine | `e2e sframe key`, `hbh srtp key`, `uplink hbh srtcp key`, `downlink hbh srtcp key`, `warp auth key`; 2.27.2.2 acrescenta `e2e sframe key hbh dc`, `warp auth salt` (`derive_and_update_warp_mi_keys` não é mais encontrada) | `found` (strings), `inferred` (papéis) |
| Rekey | `enc_rekey` v2 unicast / fanout recifra a chave bruta por dispositivo; payload v3 `RekeyKeyEntry` repetido, keygen **3** | `found` (forma), `inferred` (seleção da v3) |
| Chave base SFrame (Web / Desktop, reimplementação Cobalt, nota do research archive) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualified JID, L = 32)`; keygen deve ser 2 | `inferred` (nativo Android não lido) |
| SRTP master (mesma fonte) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = chave de 16 B + salt de 14 B | `inferred` |
| Chaves hop-by-hop (mesma fonte) | da `<hbh_key>` do relay (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`, `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| Layout de 46 bytes, strings `info` exatas do Android, cadeias SFrame / hop-by-hop | nativo, não decompilado | `unknown` |

Ferramental: `call_keys` é um expansor HKDF-SHA256 genérico (`derive(shared_secret, info, length, salt)`); não traz rótulos nem decifração. Nunca afirme que ele decifra uma chamada.

---

## 15. Backup crypt15

| Item | Valor | Tier |
|------|-------|------|
| Prefixo do arquivo | protobuf delimitado `BackupPrefix`: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; tipos de chave `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Arquivos de chave | `encrypted_backup.key` (chave raiz de 32 B), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (nomes, tamanhos), `unknown` (conteúdo dos dois últimos) |
| Rótulo | ASCII `backup encryption` como bytes estáticos (`X/1PF`, 2.27.2.2) | `found` |
| Esquema da ferramenta | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM sobre zlib(sqlite); IV de 16 bytes tirado do fim do cabeçalho com prefixo de comprimento | `inferred` (esquema público como codificado na ferramenta) |
| Layout de cifra / KDF / MAC do ciphertext neste APK | não lido | `unknown` |
| Backups protegidos por senha | o tipo de chave `E2EE_PASSWORD` existe; o fluxo OPAQUE `encb/` (seção 10) retorna uma chave de backup pelos campos proto `backupKeyData_` / `opaqueChallenge_`; como essa chave se relaciona com a chave raiz do crypt15 não foi rastreado | `found` (tipo de chave, campos), `unknown` (relação) |

Possível defeito da ferramenta (`inferred`, da leitura de `crypto.hkdf_expand`): a ferramenta passa o rótulo com um `\x01` final como `info` do HKDF, e o expand genérico anexa novamente o byte contador `0x01`. O literal de 2.27.2.2 não tem `\x01`, o que combina com a leitura de que `\x01` é o contador de expand de um HKDF de bloco único feito à mão. Não testado contra um backup real; `crypt15` é `partial` por esse motivo.

Ferramental: `crypt15` precisa da chave raiz de 32 bytes do chamador e, por arquivo, de `iv` / `header_len`.

---

## 16. Inventário de rótulos

| Rótulo / info / salt | Construção | Comprimento | Seção |
|---------------------|--------------|--------|---------|
| `WhatsApp <Type> Keys`, `Group History` | HKDF de mídia | 80 | 5.2 |
| `non-e2ee-media-key` | chave de mídia non-E2EE | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | chave do message-secret | 32 | 4.1 |
| `Bot Message` | estágio 1 do WASA | 32 | 4.4 |
| `WhatsApp Mutation Keys` | chaves syncd | 160 | 13 |
| `WhatsApp Patch Integrity` | expansão de lanes do LT-Hash | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | chave do bundle de pareamento | 32 | 7.2 |
| `adv_secret` | segredo de pareamento | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | chave HMAC de handoff | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 rótulos) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`, `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| contextos `OPRFV1-<ver>-<suite>` | DLEQ do ACS | n/a | 11 |
| `backup encryption` (+ `\x01` na ferramenta) | crypt15 | 32 | 15 |
| `e2e sframe key`, `hbh srtp key`, `warp auth key` | engine de chamada | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | nonce de companion canônico | unknown | 7.2 |
| Nomes de padrão Noise | init do estado Noise | 32 | 6.1 |

---

## 17. Ferramental: `Tools/wa-decrypt`

### 17.1 Registry (research archive, 8 esquemas)

| Esquema | Status | Direção | Entradas que o chamador deve ter | Decifra dados reais capturados? |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | implementado | cifrar, decifrar | chave pública RSA do servidor + `key_id` / chave privada | decifra apenas blobs feitos por conta própria (chave privada do servidor) |
| `message_secret` | implementado | cifrar, decifrar | `message_secret`, `original_message_id`, `iv`, `aad` opcional | somente com o workaround de 17.2 |
| `media_enc` | implementado | decifrar | `media_key`, `media_type` | sim, com as ressalvas de 17.3 |
| `acs_token` | implementado | parse | `acs_token_*.xml` | apenas parse |
| `crypt15` | parcial | decifrar | chave raiz de 32 bytes, `iv`, `header_len` opcionais | não testado em arquivo real |
| `call_keys` | parcial | helper HKDF | secret, `info`, `length` | não |
| `waffle_token` | stub | framing | base64 do token | não |
| `opaque` | stub | nenhuma | nenhuma | não |

Interfaces: CLI Python (`wa_decrypt.cli list | info | run`), biblioteca (`load_schemes()`), port JS `js/wa-decrypt.mjs` para `messageSecret`, `media`, `pwdWa11`, `hkdf`. `--version` / `--detect` selecionam `params_by_version`; versões futuras desconhecidas recorrem aos parâmetros conhecidos mais novos. Testes: 6 passam (vetor HKDF da RFC 5869, message-secret, `pwd_wa11` PKCS1 + OAEP, round trips de mídia, parse real de `acs_token`, resolução de versão), executados em 2026-12-31. Todos são testes de autoconsistência; nenhum usa um blob capturado do WhatsApp.

### 17.2 `message_secret`: a info string é simplificada

O app deriva com um info de quatro componentes (seção 4.1). O `derive_key` da ferramenta recebe `info = original_message_id` (+ um `info_extra` opcional que `decrypt` e `encrypt` não passam). Um blob de um cliente real portanto só decifra se o chamador passar a **info string concatenada inteira** como `original_message_id` (inferido da leitura de `message_secret.py`: o valor é codificado em UTF-8 e usado como info sem alteração; não testado). Poll Vote e Event Response ainda precisam de `aad` = `targetId ‖ 0x00 ‖ modifier`. A linha do README "info=originalMessageId" é a simplificação, não o comportamento do app. O tier do próprio research archive para a estrutura completa é `found` (2.26.35.8, 2.27.2.2); o round trip da ferramenta é tier `tested` apenas para o vetor local.

### 17.3 `media_enc`: diferenças em relação ao app

| Item | App (`found`) | Ferramenta |
|------|---------------|------|
| Comprimento HKDF | 80 bytes (`iv` 16, cipher 32, mac 32) | 112 bytes; o `ref_key` extra (80 a 112) não é usado pelo app; os primeiros 80 bytes são idênticos |
| Info de miniatura | `thumbnail-image` usa `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (divergência; chave errada para miniaturas) |
| Tipos | 19 grupos de info (seção 5.2) | apenas 6 tipos de mídia |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | igual |

---

## 18. Notas / limites

### 18.1 Escopo

| Item | Nota |
|------|------|
| Método | apenas estático (smali, proto extraído, `strings` / `nm`, decompilações Ghidra do research archive); sem interceptação de tráfego, nada executado contra um servidor real |
| Secrets | nenhum reproduzido; a raiz Noise pinada e a chave do servidor WASafe são referenciadas apenas por propriedade, valores embutidos por identidade (prefixo sha256) |
| Build | consumer `com.whatsapp` 2.27.2.2; o Business `com.whatsapp.w4b` não foi verificado para nenhuma construção aqui |
| Ofuscação | todos os ids de classe são específicos de build; resolva por string ou comportamento |
| Tiers do research archive | onde o research archive diz `inferred`, este relatório diz `inferred`; os resumos do registry do research archive foram corrigidos contra os relatórios de detalhe (seções 10, 17) |
| Não reverificado nesta passagem | corpos de algoritmo trazidos de 2.26.36.1 / 2.26.41.6 (layout PKCS1, ordem de mix do Noise, passos do link-code, layout de registro do syncd, envelope WASafe); apenas os literais listados em 1.3 foram rechecados em 2.27.2.2 |
| Não coberto | comparação com Baileys / whatsmeow e o status do PR 2690 do Baileys (externo, não verificado) |

### 18.2 Desconhecido / não verificado

| # | Item | Por que está em aberto |
|---|------|----------|
| U1 | id do ciphersuite OPAQUE, layouts de KE1 / KE2 / KE3 e do registration-record, variante AKE, conteúdo do envelope | máquina de estados nativa não decompilada |
| U2 | Qual biblioteca VOPRF o OPAQUE chama (VOPRF06 do libsignal vs libs ACS) | nenhum call site rastreado; a ligação com VOPRF06 é inferida |
| U3 | Qual pilha OPAQUE atende um login real (`libwhatsapp.so` vs Vesta / `opaque-ke`) | ambas presentes |
| U4 | Número de iterações do PBKDF2 (`100000` é inferido de um argumento Java) | argumento do chamador, não uma constante na função nativa |
| U5 | KDF do WAFFLE do segredo compartilhado X25519 para a chave AES, derivação do nonce GCM | não recuperado da decompilação |
| U6 | Rotação da chave pública do servidor WASafe, conteúdo dos sinais, valores de `WASafeDetectionType`, nomes de propriedades e arquivos (criptografados em repouso) | strings protegidas, sem runtime |
| U7 | Transcrição do Shortcake, AEAD, mistura do segredo do KEM | Rust monomorfizado, exige hook ao vivo |
| U8 | Consumidor de `selectedSuite` do Shortcake e o significado de `XWING` | nenhum leitor encontrado; leitura inferida |
| U9 | Layouts de chave de chamada (46 B), strings `info` do Android, cadeias SFrame e hop-by-hop | nativo, não decompilado; as cadeias do Cobalt não foram verificadas no Android |
| U10 | Layout do ciphertext crypt15 no APK, offsets do cabeçalho, o tratamento de `\x01` na ferramenta | layout da cifra não lido; ferramenta nunca executada em arquivo real |
| U11 | Derivação do `Report Token` (nativo) e a rotina GCM em nível de byte | corpo nativo não lido |
| U12 | Call site do HKDF de mídia e argumento de comprimento em 2.27.2.2; consumidores de `non-e2ee-media-key` e call site da flag **24661** | não relocalizados |
| U13 | Se a cadeia ADV chama `oxidized-curve25519` ou o provider Java | call site não rastreado |
| U14 | Tamanho real da chave RSA `#PWD_WA` (2048 vs 4096) | a nota do research archive é internamente inconsistente; sem busca real |
| U15 | Noise: derivação da chave PQ, transcrição de resume IK, posicionamento dos TLVs dentro de `ServerHello.payload` em 2.27.2.2 | não reverificado |
| U16 | Construção de `Canonical Ent Companion Nonce Encrypt` | apenas o rótulo |
| U17 | Layout e papel do blob `#PWD_WAFFLE:12` | apenas strings |
| U18 | Workaround do `message_secret` em 17.2 e a divergência de `thumbnail-image` em 17.3 | derivado da leitura da ferramenta, sem teste com dados capturados |
