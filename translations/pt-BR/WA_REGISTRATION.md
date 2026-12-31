<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp Registration — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** registro por número de telefone do cliente primário Android via API HTTPS `/v2/*` (tabela de endpoints, campos de requisição e resposta por endpoint, métodos de entrega de OTP e seleção de método, motivos de erro, campos de espera e retry, valores de dispositivo e integridade enviados, bundle de chaves Signal), padrões do handshake Noise de registro, entrega de código via push, segundo fator de mudança de conta (`wa_old`), consentimento e verificação de idade, bootstrap pós-registro e as operações w:mex da área de registro com doc_ids da 2.27.2.2

---

## 1. Visão geral

O registro de um telefone primário é um protocolo HTTPS de requisição/resposta para `v.whatsapp.net`, não uma troca XMPP/chatd. O cliente envia um conjunto de parâmetros por etapa e o servidor responde JSON com `status` e `reason`. Somente depois que `/v2/register` retorna `status=ok` o cliente abre a conexão Noise do chatd com `g.whatsapp.net` (seção 12). Tudo abaixo é análise estática (smali / checagens de string, evidência do research archive); nada foi observado no tráfego.

| Parte | O quê | Onde está documentado |
|------|------|------------------|
| API REST `/v2/*` | 16 endpoints na tabela da 2.27.2.2 (seção 2) | este relatório |
| Métodos de OTP | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, código entregue por push (seção 4) | este relatório |
| Segundo fator, PIN 2FA, senha, wipe de PIN esquecido | mesmos endpoints, reason `security_code` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) seções 3-5 |
| Valores de atestação (`gpia`, `regtime_ka`, key attestation) | parâmetros extras da requisição | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Payloads de banimento / apelação nas respostas | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Provedores de relay e estratégias de retry para `v.whatsapp.net` | relay por cloud-function, backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) seção 7 |
| Telas de pré-registro, deep links, ids enviados antes do login | superfície sem conta | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Variantes do handshake Noise (XX / IK / ML-KEM-512) | transporte chatd | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Registro de companion (dispositivo vinculado) | outro caminho, sem OTP `/v2/*` | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| Operações w:mex da área de registro (senhas, passkeys, upsells, idade, token ACS) | seção 14 | este relatório, ids também em [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

Os ids ofuscados mudam a cada build e carregam uma tag de versão. Detentores da 2.27.2.2 re-resolvidos por string: tabela de endpoints `X/Now` (`smali_classes12`), gerenciador HTTP de registro `X/O52`, helper do key bundle `X/NrP`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (nome não ofuscado, consumidor de 14482 linhas de smali, 14475 no Business). O relatório [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nomeia os detentores da 2.26.41.6 (`K49`, `AbstractC45307Jps`).

| Nível | Significado aqui |
|------|--------------|
| `found` | string ou ligação lida no smali da 2.27.2.2, ou em evidência do research archive na versão indicada |
| `inferred` | derivado de nomes ou do formato do código, não lido como valor |
| `unknown` | não resolvível estaticamente, ou não relido |

Base de evidência: research archive `Protocols/mobile-registration/` (pesquisa na 2.26.36.1, re-verificada em 2026-12-10 contra a 2.26.49.6 e em 2026-12-30 contra a 2.27.2.2) mais checagens próprias na 2.27.2.2 da tabela de endpoints, strings do key bundle, strings de reason, leituras de chaves de resposta por parser, strings de push e presença no Business. Nada é `tested` em um servidor real.

---

## 2. Transporte, hosts e tabela de endpoints

### 2.1 Hosts

| Host | Uso | Nível |
|------|-----|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (literal em `smali_classes15/X/WCo`, `X/WuY` e em `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | gateway Noise (chatd após o registro) | found (`smali/X/1UD` com o mapa DNS `e1`..`e16.whatsapp.net`, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | registro de push do Google usado para códigos entregues por push | inferred (cliente de terceiros; código do Play Services, não está no APK) |

Ambos os hosts do WhatsApp estão nas listas de hosts com pinning da 2.26.36.1 (`found` lá; não relidos na 2.27.2.2).

### 2.2 Envelope da requisição

| Item | Valor | Nível |
|------|-------|------|
| Método | POST, parâmetros como pares `name=value` | inferred (serialização exata não capturada) |
| Proteção do corpo | a string de parâmetros codificada é selada para uma chave pública do servidor embutida no cliente (X25519 efêmero + AES-256-GCM, corpo `ENC=<base64url>`); o literal `ENC` está presente na classe de endpoints `X/Now` da 2.27.2.2, a construção vem de um cliente de terceiros funcional | literal found; construção `inferred` (cliente de terceiros), não relida |
| Parâmetros de bytes | `authkey`, `e_*`: Base64 URL-safe, sem padding; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: percent-encoding; `expid`: UUID como 16 bytes big-endian e depois Base64url | found (builder `C40638HrQ` da 2.26.36.1), não relido |
| Seleção de stack | bridge Kotlin vs cliente nativo `wamsys`, escolhido pela config 24762 / flag 24763 | found (2.26.41.6, ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Retry | `RetryingHttpClient`: no máximo 4 tentativas, estratégias `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, ver [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Tabela de endpoints (decodificada com XOR 0x12, 2.27.2.2)

Os paths são armazenados como strings com XOR `0x12` e decodificados em runtime (`found`; mesmo esquema do `AbstractC40286Hkc` da 2.26.36.1 e do `X/LSC` da 2.26.49.6). A classe `X/Now` da 2.27.2.2 decodifica exatamente 16 paths mais o literal `ENC`:

| Path | Método da bridge (nome ofuscado na 2.27.2.2) | Função | Nível |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | estado da conta do número, métodos elegíveis, tempos de espera, métodos de segundo fator | found |
| `/v2/code` | `generateAuthCode` (`A08`) | solicitar um OTP para um `method` | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | enviar o código (e `security_code`) mais o key bundle | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | caminho legado do PIN 2FA (flag 26215 desligada) | found (gate da 2.26.41.6) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | rodada extra de challenge | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), parser `A0V` | consentimento e verificação de idade | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | autoconfiguração (verificação silenciosa) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | etapa de verifier do autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | login por assertion de passkey | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | autenticação Meta SSO ("WFS") | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | AB props pré-chatd (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | confirmação no dispositivo antigo em uma mudança de conta (seção 13) | found para paths e tags de método; qual path cada método chama: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | telemetria de funil, a variante pré-número envia apenas o phone id | found |
| `/v2/invite_preview` | não mapeado a um método da bridge | adicionado na 2.26.49.6 | found (path); função unknown |
| `/v2/acverify_request`, `/v2/acverify` | nenhum | listados na tabela da 2.26.36.1; ausentes como string simples ou XOR na 2.26.49.6 e na 2.27.2.2 | removidos ou re-endereçados, unknown |

As letras dos métodos da bridge mudaram entre builds (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). As tags de log `KotlinRegistrationBridge/<name>` são a âncora estável.

---

## 3. Fluxo e máquina de estados

| # | Etapa | Endpoint | Evidência |
|---|------|----------|----------|
| 1 | EULA aceito, telefone informado (`RegisterPhone`: `cc`, `in`) | nenhum | found (pref `master_tos_accepted` na 2.26.36.1) |
| 2 | AB props pré-chatd obtidas (`ab_key`, `ab_hash`; a resposta também traz `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Estado da conta e elegibilidade de métodos para o número | `/v2/exist` | found |
| 4 | Atalhos opcionais: login por passkey se `passkey_auth_challenge` estiver presente; verificação silenciosa via `/v2/autoconf` | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | Usuário ou servidor escolhe um `method`; código solicitado | `/v2/code` | found |
| 6 | Ramificações: `/v2/challenge`, `/v2/consent`, confirmação de dispositivo (seção 13) | ver 2.3 | found |
| 7 | Código enviado; para uma conta com segundo fator `reason=security_code` e um segundo `/v2/register` com `security_code` | `/v2/register` | found (2.26.41.6 para a segunda rodada) |
| 8 | `status=ok`: `login`, `lid`, `edge_routing_info`, ... parseados; a conexão Noise do chatd abre | `/v2/register` e depois `g.whatsapp.net` | found / inferred (seção 12) |

Uma conta existente não é uma API separada: as mesmas chamadas `exist` / `code` / `register` a atendem, com campos extras na resposta (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). A ordem das etapas 4-6 é `inferred` do conjunto de parsers e telas; o servidor decide qual ramificação se aplica.

Ordem das telas (inferred a partir de nomes de classe, `found` para as classes): introdução de tablet (`RegTabletIntroActivity`) > EULA > entrada do telefone (`RegisterPhone`) > verificação (telas `VerifyPhoneNumber` / flash-call / email) > sheet de método 2FA (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > nome e foto (`RegisterName`) > primers de permissão > upsells. A troca de um número existente usa `ChangeNumber` / `ChangeNumberNotifyContacts` na mesma família de pacotes (2.26.36.1, `found`).

---

## 4. Métodos de OTP e seleção de método

### 4.1 Valores de `method`

| `method` | Entrega | Classes do cliente (2.27.2.2 salvo indicação) | Nível |
|----------|----------|------------------------------------------|------|
| `sms` | mensagem de texto com o código; leitura automática via Play SMS Retriever | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exportado, permissão GMS `SEND`), alarme `RegRetryVerificationReceiver` | found |
| `voice` | chamada de voz que lê o código; handler de reCAPTCHA neste caminho | `recaptcha/VoipRecaptchaClientHandler` (presente na 2.27.2.2) | found; função do reCAPTCHA `inferred` pelo nome da classe (mapa da 2.26.36.1) |
| `flash` | flash call: uma chamada recebida cujo número de origem carrega o código (campos `cli_*`) | `app/flashcall/*`; permissões `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` no manifest | found; mecanismo de caller-id `inferred` |
| `wa_old` | código entregue dentro do WhatsApp já existente do número, no telefone antigo | campos `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (campos) |
| `email_otp` | código para o email de recuperação, também via link `v.whatsapp.com/<code>` ou `whatsapp://r?c=<code>` | `verification/email`, campos `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; tratamento do link em [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | o usuário envia um SMS para um número informado pelo servidor (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; campos `send_sms_eligible`, `send_sms_wait` | found; direção (usuário para o WhatsApp) `inferred` pelo nome de classe `SendSmsToWa` |
| `silent_auth` | verificação silenciosa pela operadora, sem entrada do usuário | `verification/silentauth/VerifySilentAuthUseCase` (string `ipification` presente); campos `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (strings); credencial digital TS.43 e mecânica de cellular-binding do mapa da 2.26.36.1, não relidas na 2.27.2.2 |
| `passkey` | assertion FIDO2 em `/v2/passkey_auth` | `verification/passkey`; `passkey_auth_challenge`, `passkey_credential` nas respostas de `exist` / `code`; `credential_create`, `cred_token` na resposta de passkey | found |
| `password` | envelope de senha da conta na posição do código | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | found lá |
| entregue por push | o OTP chega como push silencioso, não em nenhuma resposta HTTP (seção 11) | `GcmListenerService`, `push_token`, `push_code` | found (lado Android) |

O conjunto de valores `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` é a lista da 2.26.41.6 do sheet guiado pelo servidor (`RequestServerDrivenOtpCodeBottomSheetFragment`); não relida na 2.27.2.2 (`unknown` se algum método foi adicionado). `second_factor_methods` carrega adicionalmente `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Quem seleciona o método

| Mecanismo | Detalhe | Nível |
|-----------|--------|------|
| Elegibilidade do servidor | `/v2/exist` retorna campos `*_eligible`, `*_wait`, `*_length` por método (seção 8); o cliente oferece apenas métodos elegíveis | found (nomes de campo); lógica de gating `inferred` |
| Ordenação do servidor | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (resposta de `exist` / `code`) | found (chaves); uso na UI `inferred` |
| Sheet guiado pelo servidor | `RequestServerDrivenOtpCodeBottomSheetFragment` renderiza a lista do servidor | found (2.26.36.1 / 2.26.41.6) |
| Próxima etapa forçada pelo servidor | `next_method`, `next_method_required` (respostas de code e register); reason `next_method` | found (chaves) |
| Fallbacks do cliente | após uma falha o cliente oferece outro método; `flash_disabled`, `sms_required` o conduzem | `inferred` pelos reasons |
| Caminhos silenciosos antes de qualquer escolha do usuário | `autoconf`, `passkey_auth` | found |

Campos de requisição do cliente que moldam a escolha do método: `method`, `context`, `token` (de uma resposta anterior), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (literal em `X/O52`), `education_screen_displayed` (literal em `RequestCodeRepository`), ambos na 2.27.2.2.

---

## 5. Campos da requisição

Literais presentes em `KotlinRegistrationBridge` e `X/O52` na 2.27.2.2 (`found`). Qual requisição carrega qual campo não foi re-rastreado por endpoint para todos eles; a coluna de endpoint indica apenas o que o research archive rastreou (2.26.36.1 / 2.26.41.6).

| Grupo | Campos | Notas |
|-------|--------|-------|
| Número e locale | `cc`, `in`, `lg`, `lc` | código de país, número nacional, idioma, país; `lg`/`lc` de `Locale` (2.26.36.1) |
| Identidade do dispositivo | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` e `backup_token` são bytes aleatórios persistidos; `expid` é um UUID; `fdid` um UUID de fingerprint do dispositivo (2.26.36.1, local de geração do `fdid` unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` também é uma prova de build (seção 6) |
| Segundo fator | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash call | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | enviados em `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` também está em `X/O52` |
| Consentimento e idade | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | seção 9 |
| Telemetria | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | logs de funil e atribuição |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | fluxos de SMB e coexistência; semântica `inferred` pelos nomes |
| Web / convite | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | literais em `X/O52`; fluxos não rastreados |

Um inventário da 2.26.36.1 conta 43 params passados ao request builder mais o conjunto de telefonia passado como mapa. O conjunto mínimo por endpoint é `unknown` (requer captura).

---

## 6. Valores de dispositivo e integridade enviados

| Valor | Param | Origem | Nível |
|-------|-------|--------|------|
| Phone id | `fdid` (e pref `phoneid_id`) | UUID, primeiro launch | found (2.26.36.1) |
| Identidade de registro do dispositivo | `id` | valor do Block Store `perf_device_id`, fallback no arquivo local `backup_token` | found (2.26.36.1) |
| Link de recuperação | `backup_token`, `foa_backup_token` | token aleatório armazenado criptografado em repouso (arquivos `backup_token` / `backup_token_v2`); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` reportam falhas | literais found; geração na 2.26.36.1 |
| Advertising id | `advertising_id` | Google Advertising ID | found |
| Telefonia | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (MCC/MNC por regex na string da operadora, 2.26.36.1) | literais found em `X/O52`; uso por endpoint unknown |
| Estado do dispositivo | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | propriedades do sistema e origem da instalação | literais found; significado `inferred` pelos nomes |
| Estado de permissões | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | checagens de permissão em runtime | literais found |
| Prova de origem do cliente | `token` | MAC sobre o certificado de assinatura do app, o digest de `classes.dex` e o número de telefone, com chave derivada de um recurso embutido no APK; específico do build | found (`C40419Hmz` da 2.26.36.1), não relido na 2.27.2.2: `unknown` se inalterado |
| Play Integrity | `gpia` | token Standard Integrity, controlado pela ab-prop **3753** (padrão `false`), projeto cloud `293955441834` | found, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; enforcement no servidor unknown |
| Key attestation | `regtime_ka` (tag de job em `X/O52`) | atestação de keystore com alias estático entregue ao código nativo | found (tag); consumidor unknown, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | resultado do reCAPTCHA Enterprise quando presente | found (literal também em `BanAppealExistRequester`) |
| SIM binding | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | tag de log `SIMBIND` em `performSameDeviceCheck`; `sim_check` lido da resposta de AB-prop; `CheckIfReinstalledTask` | literais found; mecanismo `inferred` |
| Estado de AB | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Chave estática Noise | `authkey` | chave pública estática Noise do chatd do cliente, vincula o registro à identidade Noise usada depois | found (2.26.36.1); metade pública `inferred` |
| Bundle Signal | `e_*` | seção 7 | found |
| Fraude / reinstalação | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | literais em `X/O52` | found; significado `unknown` |

Quais destes o servidor pondera, rejeita ou apenas registra em log é `unknown`. Este relatório não descreve como produzir ou alterar nenhum deles.

---

## 7. Key bundle Signal de registro

Anexado a `/v2/register` pelo helper `X/NrP` (2.27.2.2; `X/LVl` na 2.26.49.6, `C40430HnC` na 2.26.36.1). Todos os valores são material público mais uma assinatura; nenhuma chave privada é enviada.

| Param | Conteúdo | Nível |
|-------|---------|------|
| `authkey` | chave pública estática Noise do chatd (AuthKeyStore, `client_static_keypair` em `keystore.xml`) | found; metade pública `inferred` |
| `e_ident` | chave pública de identidade do libsignal, Curve25519, 32 bytes | found |
| `e_keytype` | tipo de curva, valor `{5}` (Curve25519) | found na 2.26.36.1; não relido na 2.27.2.2 |
| `e_regid` | registration id, 4 bytes | found |
| `e_skey_id` | id do signed-prekey, 3 bytes | found (largura na 2.26.36.1) |
| `e_skey_val` | chave pública do signed-prekey, 32 bytes | found |
| `e_skey_sig` | assinatura do signed prekey (XEdDSA, 64 bytes); mensagem de checagem de null `signedPreKey signature is null` | found (mensagem em `X/NrP`); algoritmo `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | id, chave pública e assinatura do prekey last-resort pós-quântico | found (novo na 2.26.49.6, presente em `X/NrP` 2.27.2.2); semântica `inferred` |

Armazenamento local do mesmo material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), ver [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Respostas por endpoint (2.27.2.2)

Chaves lidas do resultado JSON dentro de cada parser da bridge (`JSONObject.opt*` com chave literal, `found`). Tipos e unidades não foram tabulados; o significado é `inferred` pelo nome da chave, salvo indicação. Todos os parsers compartilham `status` e `reason`.

| Endpoint (parser, letra da 2.27.2.2) | Chaves lidas |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; esperas `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; tamanhos `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; elegibilidade `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; banimento e upgrade: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; esperas `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (mídia do challenge); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; chaves de banimento e upgrade como acima |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; chaves de banimento e upgrade |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, chaves de banimento e upgrade |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| confirmação de dispositivo (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

Valores de status vistos no código e no research archive: `ok`, `fail`, `sent`, `verified`. `new_jid` (citado em texto antigo do research archive) não tem ocorrência nas classes de registro na 2.26.49.6 nem na 2.27.2.2; não o trate como chave de resposta de registro.

---

## 9. Consentimento, verificação de idade e payloads de banimento

| Item | Detalhe | Nível |
|------|--------|------|
| Gate de consentimento | `/v2/consent`; o parser `A0V` lê `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; a requisição carrega `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` | found (chaves); semântica `inferred` |
| Reasons de idade no enum de `/v2/register` | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (todos presentes no smali da 2.27.2.2) |
| Campos de conta vinculada a responsável | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; tela `RegisterAsDependentActivity` (2.26.36.1) | found (chaves); expansão de "PAA" unknown |
| Operações mex de idade | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (seção 14) | found |
| Banimento / bloqueio nas respostas de registro | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; tela de bloqueio `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; máquina de estados em [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

Consentimento do lado adolescente e do lado responsável após o registro: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Motivos de erro, campos de espera e rate limits

### 10.1 Enum de reasons de `/v2/register` (46 valores)

Enum na 2.26.36.1 (`HJR`, 46 valores, `found`). Na 2.27.2.2 cada uma das 46 strings ocorre no smali de registro (`found`; `old_platform`, `code_checkpoint`, as variantes `consent_*` e `challenge_email_start` cada uma em uma classe). Os significados são `inferred` pelos nomes; as reações do cliente (tela, retry) foram mapeadas apenas para as linhas marcadas na seção 3.5 de [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md).

| Grupo | Reasons |
|-------|---------|
| Entrada do código | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Limites de tentativas e envios | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Roteamento e provedor | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Condução de método | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| Segundo fator e mudança de conta | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Política e elegibilidade | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Consentimento e idade | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Sinais de rate limit e espera encontrados

Os limiares do servidor, janelas e a contabilização por número ou por dispositivo são `unknown`. O que o cliente recebe e armazena:

| Sinal | Onde | Significado (inferred pelos nomes) | Nível |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, confirmação de dispositivo | tempo antes de outra tentativa | found (chave); unidade unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | cooldown por canal antes da próxima requisição | found (chaves); unidade unknown |
| `guess_wait` | `register`, `security` | cooldown após tentativas erradas (reasons `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | intervalo de polling e atraso de notificação para etapas pendentes (confirmação de dispositivo, caminhos silenciosos) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | cooldown de PIN esquecido; o cliente o mapeia para quatro estados, ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | tamanho esperado do código | found |
| Retry do cliente | `RetryingHttpClient`, backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` ms, códigos de resultado 2, 5, 7, 12 não retentáveis | retry de transporte, não um limite do servidor | found 2.26.41.6, ver [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Lembretes de pré-registro | alarmes `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | reengajamento local, não limites | found |

---

## 11. Entrega de código via push

O código pode chegar pelo canal de push da plataforma em vez de SMS ou voz (`found` para a ligação Android na 2.26.36.1, strings-chave re-encontradas na 2.27.2.2).

| Etapa | Detalhe | Nível |
|------|--------|------|
| 1 | o cliente envia `push_token` (token de registro FCM da pref `c2dm_reg_id`) em `/v2/exist`; literal `push_token` em `X/O52` | found (2.27.2.2) |
| 2 | o servidor envia uma data message FCM silenciosa; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) lê a chave de mapa `registration_code`; o mesmo serviço lê as chaves de payload criptografado `enc_p`, `enc_iv`, `enc_c`, `enc_t` | found; se os campos criptografados envolvem o código: unknown |
| 3 | valor armazenado na pref `registration_push_notif_code` (strings em `X/O52`, `RequestCodeRepository`, `X/OYW`) | found |
| 4 | o cliente o devolve como `push_code` na requisição de código (`RequestCodeRepository`); a pref é limpa após a checagem de exist | found (limpeza: 2.26.36.1) |

Identidade Firebase: sender id e app id em `res/values/strings.xml` (`gcm_defaultSenderId` = número de projeto `293955441834`, `google_app_id`) são idênticos no consumer e no Business 2.27.2.2 (`found`); o mesmo número de projeto é o projeto cloud do Play Integrity ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). O handshake de check-in / installations / MCS do Google e a variante iOS (APNS `regcode`) vêm de um cliente de referência de terceiros; não estão neste APK e são apenas `inferred`. Não são reproduzidos aqui.

---

## 12. Depois de `/v2/register`

| Etapa | Detalhe | Nível |
|------|--------|------|
| 1 | `login` vira o JID próprio, mais `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; armazenados nas prefs de registro (`registration_jid`, `self_lid`, `registration_state`) | found (chaves 2.27.2.2; nomes de pref 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exportado, permissão de assinatura `REGISTRATION`) transmite a conclusão; sinal do app irmão `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | conexão Noise do chatd com `g.whatsapp.net:443`, roteada por `edge_routing_info`; o primeiro login de uma conta nova carrega dados de registro em vez de um login simples | `inferred` (transporte nativo, não o Java de registro) |
| 4 | upload único de prekeys (IQ `xmlns="encrypt"`), checagens de contagem e digest de prekeys, troca passivo/ativo, IQs md e usync, props, presence | ordem `inferred`, de um cliente de terceiros funcional |
| 5 | bootstrap do app-state (`syncd_prefs`, `sync.db`), nome e foto (`RegisterName`), registro de dispositivo confiável (`AddTrustedDeviceMutation`, seção 14), upsells de passkey e email | found / inferred |

Padrões Noise do handshake do chatd (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` e variantes de fallback, híbrido ML-KEM-512): tabela de 12 entradas em `X/1l2` (2.27.2.2, `found`); detalhes em [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). Prólogo mobile `WA` + bytes de versão (`[5,2]` / `[5,3]` em conflito entre as fontes do research archive): escrito na camada de socket/nativa, `unknown` para a 2.27.2.2.

---

## 13. Mudança de conta (`wa_old`) e account-defence

Registrar um número ativo em outro telefone dispara a exigência de um segundo fator (`found` 2.26.36.1, strings re-encontradas na 2.27.2.2).

| Item | Detalhe | Nível |
|------|--------|------|
| Gatilho | `/v2/register` com o primeiro código `wa_old` responde `reason=device_confirm_or_second_code`, depois `second_code` | found |
| Caminho A: confirmação no dispositivo antigo | bridge `sendAccountDefenceDeviceConfirmation` (tag de log `device_confirm_send`, classe `X/OhH` na 2.27.2.2); um aviso de "confirmar mudança de telefone" aparece no telefone antigo; o novo cliente faz polling; tela `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (strings, classes); corpo na rede `inferred` |
| Caminho B: segundo código | um segundo código por outro canal (`/v2/code` `method=sms|voice|flash`), enviado pelo mesmo campo `code` / `security_code`; sem param dedicado | found (2.26.36.1); rede `inferred` |
| Lado do dispositivo antigo | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| Informação pré-conta em `/v2/exist` | `email` (email de recuperação mascarado), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, exibidos somente quando o servidor os inclui | found (chaves em `A0A`: `email`, `wa_old_device_name`, `wa_old_eligible`); regra de elegibilidade no servidor, unknown; `possible_migration` não encontrado como string exata na 2.27.2.2 |
| Caminhos de transferência relacionados | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` controlado por flag), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, exige keyguard seguro), provedores de migração direta entre instalações consumer e Business | found; `RegAccountTransferRequestCodeMutation` não encontrado na 2.27.2.2 |
| Endereçamento removido | `/v2/acverify_request`, `/v2/acverify` | não está na tabela da 2.26.49.6 nem da 2.27.2.2; novo endereçamento da confirmação account-defence unknown |

---

## 14. Operações w:mex da área de registro

Operações no transporte IQ `w:mex` que pertencem à configuração da conta. Os doc_ids são os valores do catálogo Android para a 2.27.2.2 (`Querys/mex/research/2.27.2.2`, `found`), conferidos contra o catálogo da 49.6. Variáveis e raízes de resposta vêm do código-fonte de um cliente de terceiros (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), `found in` apenas essa fonte; os campos aninhados da resposta são `unknown`. Nada aqui é `tested`. As mutations mantiveram o mesmo doc_id do valor da fonte antiga até a 2.27.2.2; as queries rotacionaram (padrão, não regra). Catálogo completo e histórico de rotação: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Senha, passkey, dispositivo confiável

| Operação | doc_id (2.27.2.2) | Variáveis (fonte de terceiros) | Raiz da resposta | Nota |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | nenhuma | `xwa2_has_password` | o valor da fonte `25379221318423478` está desatualizado |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | nenhuma | `xwa2_passkey_exist_response` | o valor da fonte `25188064727509430` desatualizado |
| `PasskeyListExistResponseQuery` | `29302342196118997` | nenhuma | `xwa2_passkey_list_exist_response` | o valor da fonte `26930537423220681` desatualizado |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | nenhuma | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | campos de assertion |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | nenhuma | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | campos de attestation |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | nenhuma | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | ponto de chamada `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

O caminho antigo `/v2/passkey_auth` é o que a tela de registro usa para login por passkey na 2.26.41.6 ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) seção 7).

### 14.2 Upsells, idade, linking data, WAMO, token ACS

| Operação | doc_id (2.27.2.2) | Variáveis | Raiz da resposta |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | nenhuma | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | nenhuma | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | nenhuma | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | nenhuma | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | nenhuma | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | nenhuma | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | nenhuma | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | nenhuma / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | nenhuma | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / nenhuma | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | nenhuma | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (a grafia é do WhatsApp) | `24896267680055094` | `phone_number` (fonte); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) seção 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / nenhuma | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Notas: `GetAccountEmailStateQuery` é novo na 2.27.2.2 (ausente do catálogo da 49.6; string smali em `X/5OF`); sua relação com o registro é `inferred` pelo nome. `GetImagineMeOnboarded` (`25082125671408942`) e `DeleteImagineMeOnboarding` (`7106989772737677`) aparecem apenas na fonte de terceiros e em nenhum catálogo first-party (também ausentes na 2.27.2.2). A mesma fonte fixa ids diferentes para `SelfContactsQuery`, `SuggestedContactsV2` e `UsyncQuery` em relação aos catálogos Android; os valores Android da 2.27.2.2 são `29166244983007672`, `29369474772663779`, `29124469490552615` (um terceiro valor distinto por build, portanto a explicação "WA Web vs Android" não se sustenta). Operações relacionadas a contatos (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`) estão listadas em [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) e [WA_USYNC.md](WA_USYNC.md). Uso de MEX no pré-registro sem sessão de usuário: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) seção 8.

---

## 15. Deltas de versão

| Mudança | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Nível |
|--------|-----------|-----------|----------|------|
| Classe da tabela de endpoints | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | presentes | ausentes | ausentes | found |
| `/v2/invite_preview` | ausente | presente | presente | found |
| `/v2/wfs` | método `wfsAuth` | não confirmado no texto do research archive da 49.6 | presente em `X/Now` | found |
| Key bundle | 7 params | + `e_pq_last_resort_{id,val,sig}` | mesmos 10 params (`X/NrP`) | found |
| Classe helper do key bundle | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Classe dos padrões Noise | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Pacote do repository | `p152ui/task` | não relido | `com.whatsapp.registration.ui.task` (nomes simples) | found |
| doc_ids mex (esta área) | baseline | 28 iguais / cerca de 24 queries rotacionadas vs valores antigos | apenas `SuggestedContactsV2` rotacionou de novo | found |
| Nova op mex | n/a | n/a | `GetAccountEmailStateQuery` | found |
| App Business | não lido | não lido | mesmas strings de bridge, key bundle e push presentes (`smali_classes9` / `X/GDH`) | found (apenas presença) |

---

## 16. Distinções importantes

| Não confundir | Com | Diferença |
|----------------|------|------------|
| Este relatório (HTTPS `/v2/*`) | Pareamento de companion | dispositivos companion conectam ao chatd com um JID nulo e dados de pareamento; sem OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| Registro `/v2/*` | Operações de conta `w:mex` | transporte e ids diferentes; o conjunto mex é gerenciamento de conta em torno do registro |
| `login` / `lid` nas respostas | Campos `ent_*` | `login` é o JID do número de telefone, `ent_access_token` / `ent_canonical_fbid` pertencem ao usuário canônico da Meta |
| `security_code` (PIN de registration lock) | `code` (OTP) | ambos são enviados a `/v2/register`; o PIN é a segunda rodada |
| Param de requisição `token` | `gpia` | `token` é uma prova de build; `gpia` é um token Play Integrity controlado pela prop 3753 |
| Confirmação de dispositivo account-defence | recuperação de conta (`WWWTriggerAcountRecovery`) | a primeira move um número para um novo telefone, a segunda recria as credenciais canônicas da Meta |
| `authkey` | `e_ident` | `authkey` é a chave estática Noise do chatd, `e_ident` a chave de identidade Signal |

---

## 17. Fluxo ponta a ponta

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. Notas / limites

Somente análise estática. Nenhum tráfego foi capturado ou interceptado; a serialização das requisições, os limiares do servidor e o comportamento em caso de sucesso não foram observados. Este relatório descreve a forma do protocolo de registro para documentação e defesa; não contém nenhum procedimento para contornar verificação, rate limits ou banimentos, e omite por design as constantes da receita de prova de build, material de chave, chaves públicas do servidor e credenciais.

| Item | Estado |
|------|-------|
| Escopo das checagens próprias na 2.27.2.2 | tabela de endpoints, strings do key bundle, 46 strings de reason, chaves de resposta por parser da bridge, strings de push, presença no Business, doc_ids mex; todo o resto carrega a tag da versão mais antiga |
| Serialização da requisição (construção de `ENC=`, headers, `WaMsysRequest`) | somente cliente de terceiros; literal `ENC` found; construção unknown para a 2.27.2.2 |
| Receita da prova de build `token` | lida na 2.26.36.1; não relida na 2.27.2.2; unknown |
| Bytes do prólogo Noise mobile (`[5,2]` vs `[5,3]`) | fontes do research archive divergem; camada nativa; unknown |
| Valor `{5}` de `e_keytype`, largura de `e_skey_id` | apenas 2.26.36.1; não relidos |
| Campos de requisição obrigatórios por endpoint | unknown (requer captura); apenas a presença do literal é conhecida |
| Unidades e limiares do servidor de `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` | unknown |
| Ponderação no servidor de `gpia`, `regtime_ka`, `token`, SIM binding, `rc`, `rc2`, `jest_e2e`, `suma` | unknown |
| Significado de `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` | unknown (apenas literais) |
| Endereçamento sucessor de `/v2/acverify*` | unknown |
| Função de `/v2/invite_preview` | unknown |
| Campos `possible_migration`, `new_jid` de `/v2/exist` | `possible_migration` não encontrado como string exata na 2.27.2.2; `new_jid` não é uma chave de registro |
| `RegAccountTransferRequestCodeMutation` | citado nas notas da 2.26.36.1, não encontrado no smali nem no catálogo da 2.27.2.2; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | nomes são inferência do research archive, sem tag de log na 2.26.49.6 nem na 2.27.2.2; unknown |
| Mecânica de silent-auth (credencial TS.43, cellular binding, timeouts) | mapa da 2.26.36.1; strings re-encontradas, mecanismo não relido |
| Completude da lista de métodos | valores do sheet guiado pelo servidor da 2.26.41.6; adições na 2.27.2.2 não verificadas |
| Se os campos push `enc_*` envolvem o OTP | unknown |
| Handshake de push do Google e lado iOS APNS | cliente de terceiros, não está no APK, `inferred`, não exercitado |
| Variáveis e campos aninhados de resposta das operações mex | unknown (tipado em Argo; raízes da fonte de terceiros) |
| Variáveis, resposta e relação com o registro de `GetAccountEmailStateQuery` | unknown / inferred |
| Expansões de "PAA" e "UNKU" | unknown |
| Ordem das stanzas do chatd pós-registro | inferred de um cliente de terceiros funcional, transporte nativo não lido |
| Código nativo de registro em `libwhatsapp.so` (caminho wamsys) | não lido para a 2.27.2.2 |
| Business 2.27.2.2 | apenas presença das strings de bridge, key bundle e push; sem diff por endpoint contra o consumer |
| Literais de chave de requisição de `X/O52` por endpoint (agrupamento na seção 5) | agrupamento a partir do research archive e dos nomes; não rastreado por ponto de chamada |
