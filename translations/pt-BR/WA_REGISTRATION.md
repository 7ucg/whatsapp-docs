<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp Registration — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** registro e verificação por número de telefone do cliente primário Android (consumer `com.whatsapp` e Business `com.whatsapp.w4b`, ambos 2.27.2.2): fluxo ponta a ponta e máquina de estados do cliente, hosts/transporte/headers/codificação do corpo, catálogo de 16 endpoints `/v2/*`, parâmetros de requisição e respostas por endpoint, métodos de OTP e verificação com seus gates, criptografia de registro, identidade do dispositivo e entradas de atestação, tratamento de erros e rate limits, pós-registro, diferenças do Business, camada nativa (JNI/WAMSYS), superfície de pré-registro e doc_ids `w:mex` da área de registro, mudanças em relação à 2.26.x, unknowns

---

## 1. Visão geral

O registro de um telefone primário é um protocolo HTTPS de requisição/resposta para `v.whatsapp.net`, não uma troca XMPP/chatd e não Noise. O cliente envia um conjunto de parâmetros por etapa; o servidor responde JSON com `status` e `reason`. Somente depois que `/v2/register` retorna `status=ok` o cliente abre a conexão Noise chatd com `g.whatsapp.net` (seção 11). Tudo abaixo é análise estática do APK distribuído (smali, resources, manifest, dumps de bibliotecas nativas) e evidência do research archive; nada foi observado na rede.

### 1.1 Entidades
| Parte | O quê | Onde |
|------|------|-------|
| API REST `/v2/*` | 16 paths na tabela de endpoints mais 2 superfícies GET | seções 3-6 |
| Métodos de verificação | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, código entregue por push, PIN 2FA | seção 7 |
| Máquina de estados do cliente | um int persistido `registration_state` (0..57) roteado por `com.whatsapp.Main` | seção 2 |
| Criptografia de registro | selagem do corpo `ENC=`, atestação Keystore (`H`, `Authorization`), `token`, key bundle Signal, wrapping em repouso | seção 8 |
| Valores de atestação (`gpia`, key attestation) | parâmetros extras da requisição | seção 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Payloads de ban / apelação | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Telas de pré-registro, deep links | superfície sem conta | seção 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Variantes do handshake Noise chatd (XX / IK / híbrido ML-KEM) | transporte após o registro | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Segundo fator / PIN 2FA / senha; pareamento de companion | reason `security_code`; companions não usam OTP `/v2/*` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) seções 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Níveis de evidência

`found` = lido diretamente no smali, manifest, resources ou strings/dumps nativos da 2.27.2.2, ou em evidência do research archive na versão indicada. `tested` = verificado em servidor real: **nenhum neste relatório**. `inferred` = derivado de nomes, formato do código ou logs. `unknown` = não determinado; evidência ausente é `unknown`, nunca "falso". `found / inferred` = o fato foi encontrado, sua interpretação é inferida.

### 1.3 Limites (vinculantes)

- Somente análise estática. Nenhum servidor foi contatado, nenhuma requisição enviada, o app não foi executado. O comportamento do servidor (parâmetros obrigatórios, valores de rate limit, escadas de espera, semântica de status além das strings que o cliente interpreta, efeito de parâmetros omitidos ou malformados) é `unknown`.
- Os ids de classes ofuscadas rotacionam a cada build. Todo id aqui é da 2.27.2.2, salvo indicação, e vem pareado com uma string, nome de campo, tag de log ou handle de resource; correlacione entre builds por handle, nunca por id. Nomes não ofuscados (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) são estáveis.
- Ids de AB-prop / config são ids numéricos lidos do código (decimal / hex); seus nomes são `inferred` ou `unknown`, defaults e valores servidos são do lado do servidor e `unknown`.
- Nenhum número real, token, byte de chave, salt, digest, endereço IP ou identificador de dispositivo é registrado. Segredos embutidos são nomeados apenas por classe e campo (ou biblioteca e endereço).
- Apenas descritivo: nenhuma parte deste relatório é orientação para contornar verificação, rate limits, bans ou atestação.

### 1.4 Principais achados
| # | Achado | Tier |
|---|---------|------|
| 1 | O registro é HTTPS POST para `https://v.whatsapp.net/v2/<name>`, form-urlencoded, respostas JSON. A query string é sempre selada (`ENC=`, X25519 efêmero + AES-256-GCM para uma chave estática do servidor) e, em todos os endpoints exceto dois, assinada com uma chave do Android-Keystore (`&H=`) mais um header `Authorization` com a cadeia de certificados do Keystore | found |
| 2 | 16 paths `/v2/*` na tabela de endpoints (`X/Now`, XOR `0x12`); `/v2/acverify*` não existem neste build; a confirmação de account-defence usa `/v2/device_logout_send` / `/v2/device_logout_fetch` | found |
| 3 | O engine HTTP é o Meta Tigon; um caminho nativo legado WAMSYS (`JniBridge`, engine WCR da `libwhatsapp.so`, mesma construção `ENC`) é selecionado pela AB prop `0x60ba` OU pela config `0x60bb`; o default de produção é `unknown` | found / unknown |
| 4 | O estado do cliente é um int persistido `registration_state` (0..57) roteado por `com/whatsapp/Main.A4k`; nomes inferidos, ints e destinos found | found / inferred |
| 5 | 15+ tokens de verificação mais código push FCM e PIN 2FA; a escolha do método é conduzida pelo servidor | found |
| 6 | O parâmetro `token` é um HMAC sobre dados específicos do build: um valor de autenticidade do cliente por build | found |
| 7 | O Business usa o mesmo protocolo de rede e a mesma tabela de endpoints (só rotação de ids de classe); diferenças: token de UA `SMBA`, nome do pacote dentro de `token`, fluxo de certificado `vname`, migração direta a partir do consumer, criação de perfil SMB | found |

Detentores ofuscados da 2.27.2.2: tabela de endpoints `X/Now` (`smali_classes12`), builder de requisição `X/Nw7`, builder de corpo `X/NrS`, helper do key bundle `X/NrP`, facade `X/O52`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (não ofuscada). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nomeia os detentores da 2.26.41.6 (`K49`, `AbstractC45307Jps`).

Base de evidência: pesquisa de registro do research archive na 2.26.36.1, re-verificada na 2.26.49.6 e na 2.27.2.2 (2026-12-31, 13 arquivos de ângulo, cada um terminando com uma passada de verificação; o valor corrigido é o usado aqui), mais checagens na 2.27.2.2 da tabela de endpoints, key bundle, strings de reason, leituras de chaves de resposta por parser, strings de push, dumps nativos e presença do Business.

---

## 2. Fluxo ponta a ponta e máquina de estados

### 2.1 Sequência

Ações do lado do servidor são `inferred` a partir dos nomes de parâmetros e respostas; as chamadas e parsers do cliente são `found`.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 Máquina de estados do registro

Armazenamento: int em `SharedPreferences` `registration_state` (default `0`); getter `X/0Fa.A02()`, setter `A03` (`apply()` assíncrono), escritor com efeito colateral `X/NZS.A00(int,boolean)`, facade `RegistrationManager.A0J(int)` (cerca de 60 call sites). O roteador de cold start `com/whatsapp/Main.A4k()` contém um `packed-switch` de 58 entradas (0..57), idêntico byte a byte no consumer e no Business. Ints de estado e alvos de roteamento `found`; nomes `inferred`.

| Estado | Nome (inferred) | `Main` roteia para | Setters / gatilhos em `Main` | Tier |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / início | `EULA` | `EULA.A0Y`, caminhos de reset | found / inferred |
| 1 | entrada do número de telefone | reset para 0 e então `EULA`; `RegisterPhone` quando `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`, caminhos de voltar | found / inferred |
| 2 | REGISTER_NAME (perfil pendente) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (completo) | home (fall-through) | fall-through de `Main`, caminhos de voltar do change-number | found / inferred |
| 4 | entrada do código SMS | `NXl` ▶ `VerifyPhoneNumber` (modo 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | entrada do código VOICE | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT pendente | `DeleteAccountConfirmation` | setter unknown | found (alvo) / unknown (setter) |
| 7 | 2FA exigido após o código | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | chamada FLASH em andamento | reset para 4 e então `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (apelação) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | MIGRATION EXPORT concluído | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | verificação AUTOCONF | change-number: 4 + `VerifyPhoneNumber`; senão 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | segundo código ACCOUNT-DEFENCE (modo 1) | `VerifyPhoneNumber` modo 1 | `RegisterPhone.A5I` (exist status 19) | found / inferred |
| 14 | DEVICE CONFIRMATION | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (exist status 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | DEVICE SWITCHING (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | entrada do código EMAIL OTP | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | 2FA exigido no exist / PIN verificado | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | login com PASSKEY | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | ban WFAC / menor de idade | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (variantes) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` define 0x2a, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | como 12 | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / segunda verificação de chat-transfer (modos 4 / 5) | `RegistrationManager.A0Q()` e então `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | família consentimento / idade / primary-linking | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (alvo) / inferred (nomes); setters de 27, 28, 30, 35, 48 unknown |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | remediação de AUTHENTICITY | `AuthenticityActivity` ou reset para 0 | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | registro / verificação de EMAIL challenge | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | onboarding PAA / PMA | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK AUTO-VERIFY | como 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / verificação de login-back | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | nenhum setter encontrado | found (alvo) |
| 56 | gerenciamento de USERNAME pendente | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD primeiro fator | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | não usados / transitórios | log `main/invalid/registration state=N; default to EULA` | | found |

Fatos auxiliares (`found`): predicados em `X/0Fa` (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` em {0,1}); `0Fa.A00(method)` mapeia `voice`→5, `flash`→8, `email_otp`→17, qualquer outro→4. `NXl.A00` (Business `X/FvV`) transforma o estado em `code_verification_mode`: 13→1, 24→4, 38→5, caso contrário 0 (modo 6 = OTP de fallback do 2FA dinâmico vindo de `ML3.A08`); os modos 4 e 5 pulam a escrita do estado de registro. Existe um `companion_registration_state` separado para dispositivos companion.

Escada "o objeto de conta existe" em `Main.A4k`: estados 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ fluxo de username, 2 ▶ `RegisterName`, 24/38 ▶ OTP de backup, 45 ▶ onboarding PAA, 41 ▶ ban por idade do consent, 21 ▶ ban WFAC, senão `A0J(3)` e home (`found`).

### 2.3 Transições de tela

Transições principais (`found`): `Main.A4k` ▶ `EULA` (estado 0) ▶ `RegisterPhone` (tablet: `RegTabletIntroActivity`) ▶ `/v2/exist` via `CheckIfReinstalledTask`; handler do exist `Mxp.A4r` e `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP aceito (`Nwq.A00/A01`) ▶ próxima etapa a partir de `0tB.A00` (56 ou 2); "2FA exigido" ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN aceito: S19 ▶ `RegisterName` ou upsell de passkey); "verificar de outra forma" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 ou o próximo token de `fallback_methods`; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; reabertura a frio durante flash / autoconf reseta para SMS (estado 4); `RegisterName` concluído ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, primers de permissão, Home.

Pontos de entrada além de uma instalação nova (`found`): re-registro (`RegLinkChoiceActivity`), troca de número (`ChangeNumberOverview` ▶ `ChangeNumber`), adicionar conta (extras `add_account_source`, `abandon_add_account_*`), login-back após logout (estados 50/51/55), restauração de backup, chat transfer (`ChatTransferActivity`), migração direta consumer para Business, OTP por deep link (`DeepLinkAutoVerifyUseCase`), prefill NTA / accounts-center (`NtaPhoneNumberPicker`), conta dependente (`RegisterAsDependentActivity`).

### 2.4 Navegador de métodos no cliente

Ordem de decisão de `RegisterPhone.A0h` (`found`): (1) `pref_server_start_message` não vazio ▶ autoconf (S12); (2) `NlX.A01` retorna email ▶ `A0q(3)`; (3) senha ▶ `A0q(13)`; (4) flag de account-defence ▶ `A5I()` (S13 ou S14); (5) `silent_auth` ==1 priorizado (dados celulares, AB `0x636d`) ▶ `A5K()` (S23); (6) account transfer elegível ▶ `A5F()` (S31); (7) device switching ▶ `A0q(2)`; (8) flag `silent_auth` != 0 não priorizada (flag 2 vai direto para silent auth); (9) `send_sms` ▶ `A0a()`; (10) primeiro método elegível da lista de ordem do servidor (`pref_reg_methods_order`).

Ints de método do cliente (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, default), voice 7, silent_auth 9, send_sms 11, password 13. Despacho de `RegisterPhone.A0q`: 2 ▶ estado 15 + `VerifyPhoneNumber`; 3 ▶ email OTP; 4 ▶ flash (telas grandes `X/16s.A00()` pulam o flash e usam SMS); 5/7 ▶ ramo default `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ estado 57. O navegador de fallback `NlX.A00(waOld, silentAuth, flashType)` (tag de log `SIMBIND_DBG`) também pode retornar 9.

---

## 3. Hosts, transporte, headers e codificação

### 3.1 Hosts e endereçamento
| Item | Valor / comportamento | Handle | Tier |
|------|-------------------|--------|------|
| Base da API de registro | `https://v.whatsapp.net` (constante XOR `0x12`) + path de `X/Now`; campo de base do Business `X/0pz.A0b` | `X/0qC.A0Z` | found |
| GET de status do servidor | `https://www.whatsapp.com/status.php?v=2`, lê `available` | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Probe de cobertura da operadora | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (elegibilidade de silent-auth; id não registrado) | `X/0qC.A0T` | found |
| Padrão de redirect do silent-auth | `Location` comparado com `https://v.whatsapp.net/v2/register.*` | `X/0qC.A0D` | found |
| Hosts chatd (não usados pelo HTTP de registro) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Tabela fixa de IPs de fallback | 18 hostnames (`e1`..`e16`, `g`, `v`, cada um também com ponto final), arrays de 116 IPv4 + 52 IPv6 (não registrados); usada por `DnsCache`/`WuZ`, sem prova de uso pelo POST de registro via Tigon | `X/WCo` | found / unknown (uso neste caminho) |
| Provedores de domain-fronting | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): provedores `amazon` e `google`; o template de URL carrega `{PATH}` e `{QS}`; headers `Host: <provider host>`, `X-Forwarded-Host: <original host>`; arquivo idêntico no Business | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| Estratégias HOST / PROXY | os membros do enum existem; suas listas são sempre vazias neste caminho | `X/NV2`, `X/N4V` | found |

Contexto de relay e retry: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) seção 7. Host de fallback nativo: o handler de retry do WAMSYS reescreve `v.whatsapp.net` para `vx.whatsapp.net` após uma falha retentável (`found`, seção 13.4).

### 3.2 Engine HTTP, timeouts, retries
| Aspecto | Valor | Handle | Tier |
|--------|-------|--------|------|
| Cadeia do cliente | repository ▶ facade `X/O52` ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Seletor Kotlin vs nativo | `X/O52.A0h`: bridge Kotlin quando AB prop `0x60ba` (`Nta.A02`) OU config bool `0x60bb`; senão WAMSYS (`X/O0D`, `JniBridge`); tags de log `<op>/kotlin` vs `<op>/wamsys` | `O52.A0h` | found; default unknown |
| Timeouts do Tigon | conexão 15000 ms (`0x3a98`), idle 30000 ms (`0x7530`); timeout de requisição somente se o config id `0x9625` > 0 (valor unknown) | `X/15s.A01` | found / unknown |
| Limite de tentativas | 4 quando `NfT.isRetryable`, senão 1 a menos que AB `0xa6ad` | `RetryingHttpClient.A00` | found |
| Ordem das estratégias | ORIGINAL (direta) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; com 2 provedores uma chamada retentável faz no máximo 3 tentativas reais | `X/NV2` | found / inferred |
| Backoff antes da tentativa n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms; tetos n=2 12 s, n=3 32 s, n=4 60 s | `RetryingHttpClient.A00` | found / inferred |
| Não retentável | `failureReason` 2 (HTTP 403 `blocked`) e 12 (HTTP 400 `bad_param`) retornam imediatamente | | found |
| Flags por endpoint (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); demais 12 linhas e default (true, true); 15 linhas, `/v2/invite_preview` não tem | `NJz` | found |
| Código HTTP ▶ código de falha (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx pela mesma tabela | `Nok.A00(I)` | found |
| Parse da resposta | HTTP 2xx ▶ JSON via `0RV.A03(InputStream, 0xa00000)` (limite de 10 MiB); sem checagem de `Content-Type`; falha de parse loga `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | found |

### 3.3 TLS e pinning
| Item | Achado | Tier |
|------|---------|------|
| Network security config | manifest `android:networkSecurityConfig`; a config base permite cleartext; trust anchors `system` e `user` (CAs de usuário com `overridePins="true"`) | found |
| Domínios com pin | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, cleartext false) com 22 pins SPKI SHA-256 (sem expiração); um segundo domain-config sem pin para `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai`; Business idêntico | found |
| O Tigon impõe esses pins no POST de registro? | stack nativa, sem código de pin no wrapper Java | unknown |
| Selagem na camada de aplicação | independente do TLS (seção 8.1) | found |

### 3.4 Envelope da requisição e codificação
| Etapa | Comportamento | Handle | Tier |
|------|-----------|--------|------|
| 1 Mapa de params | `LinkedHashMap<String,String>` com ordem de inserção (`Nw7.A00`) + conjunto de chaves raw (já percent-encoded) (`Nw7.A01`) | `X/Nw7` | found |
| 2 Join | `k=v&k=v`; chave `URLEncoder.encode(.., "UTF-8")`; valor URL-encoded a menos que sua chave esteja no conjunto raw | `X/OkJ` case 47 | found |
| 3 Selagem | `isEncrypted` é fixado em true por `RetryingHttpClient.A01` | `X/NrS.A00` | found |
| 4 Wrap | corpo `ENC=<base64url>` (`Now.A05`); com atestação `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Fallback de falha na selagem | em exceção loga `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` e envia a query em claro (com `&H=` anexado se a atestação estiver ligada); aceitação pelo servidor unknown | `NrS.A00` | found / unknown |
| 6 Headers | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` também adiciona antes um content-type JSON (comportamento de nome duplicado unknown); headers gzip desligados; sem `Accept` | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Base64 (NO_WRAP) do DER concatenado da cadeia de certificados do Keystore em ordem de índice reversa; omitido quando a atestação está desligada (AB `0x78e`) ou a cadeia é nula; cadeia em cache por chave estática do cliente | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; cada token passa pela regex `[^,\.\w\-\(\)]` ▶ `_`, fallback `unknown`; o registro usa `0nP.A02()` (sem sufixo `.beta`); o Business `0nC` usa o literal `SMBA` no lugar de `Android` | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Ausentes | os headers `WaMsysRequest` / `request_token` não ocorrem no caminho Kotlin | | found (ausência) / unknown (caminho WAMSYS) |

Encoders de valor em `Nw7`: `A00` int 0/1 ▶ `false`/`true` (outros ignorados); `A01` string; `A02` string anulável; `A03` UUID ▶ 16 bytes big-endian ▶ Base64url NO_PADDING|NO_WRAP (UUID inválido descartado, logado); `A04` bytes ▶ Base64url; `A05`/`A06` bytes ▶ percent-encoding de tudo exceto `[A-Za-z0-9-._~]` (`X/NGW.A00`), chave adicionada ao conjunto raw. Parâmetros de bytes: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` são Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` são percent-encoded; `expid` é um UUID como 16 bytes ▶ Base64url (`found`).

Tráfego que não é `v.whatsapp.net` no fluxo: GET de operadora do silent-auth sobre um `Network` celular vinculado (`HttpURLConnection`, redirects não seguidos, connect 15000 ms / read 30000 ms, header `X-FB-Request-Analytics-Tags`); o IQ `verify_pn` sobre a conexão de chat (seção 7.3); operações `w:mex` após o login. `Libs/*.so` não contém nenhum path `/v2/*` em texto claro porque a `libwhatsapp.so` mantém as strings de endpoint em uma tabela cifrada com AES (seção 13.5).

---

## 4. Catálogo de endpoints

Base `https://v.whatsapp.net`; toda chamada de registro é `POST` com o envelope de 3.4, salvo indicação. "Bridge" é o método estático ofuscado de `KotlinRegistrationBridge` (nome tirado da sua tag de log). Flags são o par `NJz` `(attestation, retryable)`. Os paths decodificam de `X/Now` (XOR `0x12`), aliases `X/NKx`; a tabela do Business `X/GB7` é idêntica. Todas as linhas `found`; a coluna de propósito é `inferred` a partir dos nomes.

| Endpoint | Bridge (nome no log) | Facade / nome QPL | Flags | Propósito | Quando é chamado | Resumo da requisição | Resumo da resposta |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | checagem do número, checagem de "mesmo dispositivo" / reinstalação, elegibilidade de todos os métodos | após a entrada do número; também `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, key bundle, ~40 extras | status ok/fail + ~90 chaves (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | solicitar um OTP / iniciar um método | após escolher o método, reenvio | cc, in, lg, ids, token, method, context, booleanos de flash, client_start_message, extras | status sent/attached/ok/fail, campos wait/length/cli (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | enviar OTP / token / assertion; cria a sessão da conta; caminhos de security-code | após a entrada do código | cc, in, lg, ids, code, auth_response, context, method, key bundle, extras | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | verificação / reset do PIN 2FA | após reason `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | challenge por email (`email_enter`, `email_verify`, `oauth_token`) | após reason `challenge` | ids + até 4 pares de UI | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | idade (dob) / decisão de consentimento / PAA | após reason `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | assertion silenciosa iniciada pelo servidor (FeO2) | exist retornou `server_start_message` | consent, client_capabilities (obrigatório) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | etapa do verifier do autoconf | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | login com discoverable-credential | login com passkey | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | auth WFAC / waffle (Meta SSO); machine id | fluxo WFAC | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | AB props pré-chatd / config de experimentos | antes / na entrada do número | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | pedir ao dispositivo antigo que confirme | em `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | consultar o estado da confirmação (poll) | após o send, em `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | logger de funnel | **F**/T | telemetria de funnel | transições de tela | current_screen, previous_screen, action_taken | apenas success/failure |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | telemetria de funnel pré-número de telefone | antes de o número ser conhecido | lg, lc, expid, access_session_id, event_name, screens | apenas success/failure |
| `/v2/invite_preview` | nenhum (`X/NpY`, `X/OfY`) | via `Nz2.A03` | sem linha | preview de convite de grupo / org, **GET** | deep link de convite | query `type` (`public_group` / `org` / `group_creation`), `code`, `expid` opcional | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | nenhum | `X/MKX` | n/a | disponibilidade do servidor, **GET** | no início | nenhum | chaves JSON iteradas |
| URL da operadora vinda de `/v2/code` (`uri` / `silent_auth_uri`) | nenhum | `X/OvV`, `VerifySilentAuthRepository` | n/a | checagem de silent-auth na operadora, GET sobre celular | silent_auth | nenhum | redirect `Location` comparado com o padrão de `/v2/register` |

Notas (`found`):

- `/v2/exist` tem dois chamadores: o caminho de registro (`RetryingHttpClient`, com retry e fronting) e `BanAppealExistRequester` (`X/15s.A03` diretamente, sem retry nem fronting, envia `ban_appeal_token`).
- O PIN de segurança é verificado por `/v2/security` ou por `/v2/register` com `security_code` / `reset` / `wipe_token` (`O52.A0r`/`A0s`); a flag seletora envolve a AB `0x6667` mais uma flag do chamador (segunda flag unknown).
- As letras dos métodos da bridge mudam a cada build (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); as tags de log `KotlinRegistrationBridge/<name>` são a âncora estável.
- Os nomes QPL por endpoint estão espalhados por `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52`, todos condicionados por `O52.A0h`.
- `/v2/acverify_request` e `/v2/acverify` (tabela da 2.26.36.1) estão ausentes na 2.26.49.6 e na 2.27.2.2; o endereçamento sucessor é `unknown`.

---

## 5. Parâmetros da requisição por endpoint

Os valores são strings na rede. Obrigatório significa exigido pelo builder do cliente (`found`); se o servidor rejeita um campo omitido é `unknown`. `*` = condicional.

### 5.1 Blocos de montagem (helpers da bridge, `found`)

H-phone `A01(type,cc,in)` adiciona `cc`, `in` (ignorado para o tipo de identidade `WA_TWO_FA_CONTACT_POINT`); H-phone3 `A02(cc,in,lg)` adiciona `cc`, `in`, `lg`; H-ids `A0R` adiciona `lc`, `fdid`, `expid`, `access_session_id` (`lg` vem antes); H-tokens `A0S` adiciona `id`, `backup_token` (bytes percent-encoded); H-login `A0Q` adiciona `login`, `type` (somente quando o enum de identidade é não nulo); H-keys `NrP.A00` adiciona o key bundle (5.4; falha loga `e2e keys not available`, a requisição ainda é enviada); H-extras `Nw7.A06` adiciona toda entrada de extras percent-encoded, aplicado por último, sobrescrevendo duplicatas.

### 5.2 Ordem e extras por endpoint
| Endpoint | Ordem no nível da bridge | Chaves de extras (facade) | Tier |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, bloco de dispositivo (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (direto), H-ids, H-tokens, `token` (obrigatório), `method` (obrigatório), `context`*, para o tipo PHONE: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, bloco de dispositivo | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (obrigatório), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, bloco mcc/mnc, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (via `O52.A0s`), `reset` / `wipe_token` (via `O52.A0r`; `reset` somente se AB `0x6667`) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (sem H-login) | mapa do chamador | found |
| `/v2/consent` (requisição) | H-phone, `lg`, H-ids, H-tokens, `dob`* (não vazio), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (resultado) | como acima com `context`, `consent_id`, `consent_decision`, `consent_version` (decimal), `security_code`*, `advertising_id`* | como acima | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (obrigatório), H-keys, H-extras | nenhum | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | nenhum | found |
| `/v2/challenge` | H-phone3, H-ids (sem H-tokens), H-keys, H-extras | até 4 pares nome/valor (nomes não rastreados), `rc`, `entrypoint`* | found / unknown (nomes dos pares) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (sem cc/in/id/backup_token) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | nenhum | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (sem H-tokens), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (sem cc/in, fdid, id, key bundle) | `event_name` | found |
| `/v2/invite_preview` (GET) | query `type`, `code` (pref `invite_code_from_referrer`), `expid`* (UUID Base64url, somente de `X/NpY`) | | found |

### 5.3 Parâmetros centrais
| Nome | Tipo / codificação | Obrigatório | Origem / derivação | Tier |
|------|-----------------|-----------|---------------------|------|
| `cc` | string | sim (não para identidade de contact-point) | `Nf2.A00` a partir da entrada do telefone | found |
| `in` | string, número nacional | sim (mesma regra) | `Nf2.A01`; também entrada de `token` | found |
| `lg` | string | sim | `O52.A0I` ▶ `0Es.A0C()` idioma do app, validado por regex | found |
| `lc` | string | sim | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, inválido ▶ `ZZ` | found |
| `fdid` | texto UUID | sim (não no log pre_pn) | pref `phoneid_id` via `X/1d3` (UUID aleatório na primeira leitura) | found |
| `fid` (extra) | `phoneyid_id` + `\|` + timestamp | se o objeto existir | `X/Jar.B46()`, prefs `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | sim | pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)` senão aleatório (`X/0x8.A03`); persistido, não por requisição | found |
| `access_session_id` | UUID ▶ Base64url | somente se não nulo | `X/0v5.A02()` UUID aleatório, resetado por `resetSessionId` | found |
| `id` | bytes, percent-encoded | onde H-tokens | token de recuperação de 20 bytes por número no arquivo `rc2` (`getFilesDir()`), wrapped com AES; gerado por `00P.A0I()` (`KeyGenerator` 160 bit), `O52.A0x` | found |
| `backup_token` | bytes, percent-encoded | onde H-tokens | prefs `0DE.A0u()`; gera 20 B se ausente, armazenado em `0DE.A0p` | found |
| `foa_backup_token` | bytes percent | exist, se não nulo | camada de repository; classe de origem unknown | found / unknown |
| `client_capabilities` | bytes Base64url | exist*, autoconf (obrigatório) | provider FeO2 `X/Nv5.A01`; blob opaco | found / unknown (estrutura) |
| `client_start_message` | bytes Base64url | code, método `autoconf` | `Nv5.A03(serverStartMessage)`; opaco | found |
| `auth_response` | bytes Base64url | register, verificação do autoconf | `Nv5.A02(authChallenge)`; opaco | found |
| `encrypted_verifier_data` | bytes Base64url | autoconf_verifier | blob `$verifier`; origem unknown | found / unknown |
| `advertising_id` | string | opcional | `O52.A0t`: provider alternativo se `NKR.A00`, senão GAID a menos que a região de `cc` seja `eu` (então omitido) | found |
| `login`, `type` | string, int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | opcional | `$twoFaLoginKey`, `$userType` | found |
| `token` | Base64 NO_WRAP de um HMAC-SHA1 | code (obrigatório), exist (extras), device_logout_* | seção 8.4 | found |
| `method` | string | obrigatório em code, opcional em register | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | string | condicional | `invite_registration` (pref `server_invite_otp`, AB `0x5100` no register), `unban_registration` (pref `unban_otp`, flag `NKR.A02`), `web_registration` (pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` somente de `BanAppealExistRequester`; consent / passkey passam o seu próprio | found |
| `code` | string | obrigatório em register | dígitos do OTP; para `password` a senha cifrada (`O52.A0L`; cifra unknown); flash: dígitos do número chamador; silent_auth: Base64 do `Location` final | found / unknown (cifra) |
| `reset`, `wipe_token`, `security_code` | strings / bytes percent | caminhos 2FA | `wipe_token` emitido pelo servidor; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | string / decimal | consent | UI; formato de `dob` unknown | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, somente PHONE | UI do flash e estado de permissões (int 2 omitido) | found |
| `credential` | string de assertion passkey | passkey_auth | `O52.A0q`; formato unknown | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | string | endpoints de log | logger de funnel | found |

### 5.4 Key bundle Signal (`NrP.A00`, anexado onde quer que H-keys se aplique)

Todos os valores são material público mais uma assinatura; nenhuma chave privada e nenhum one-time prekey é enviado.

| Param | Codificação | Origem | Condição | Tier |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` componente do par de chaves estático do cliente no AuthKeyStore (mesmos bytes de `18W.A0H()`): a chave pública estática do Noise chatd | sempre (lança `AuthKeyStore/failed to get client static key pair` se ausente) | found / inferred (papel) |
| `e_ident` | Base64url | `0c1.A0q()` chave pública de identidade libsignal, Curve25519, 32 bytes | sempre | found |
| `e_keytype` | Base64url de `{0x05}` (na rede `BQ`) | constante `EJD` | sempre | found |
| `e_regid` | Base64url | `0c1.A0r()` registration id, 4 bytes | sempre | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` signed prekey (`Dut.A01/A00/A02`): id de 3 bytes, pública de 32 bytes, assinatura XEdDSA (64 bytes); assinatura nula aborta o bundle (`signedPreKey signature is null`) | sempre | found; algoritmo `inferred` a partir dos nomes nativos |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` prekey pós-quântico last-resort (`NhT` de `0fL`) | AB `0x859e` ligada e os três presentes | found / inferred (semântica) |

Armazenamento local do mesmo material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, conforme 2.26.36.1, não re-verificado), ver [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Extras de dispositivo, SIM e ambiente (`X/O52`)
| Param | Valor / derivação | Gate | Endpoints | Tier |
|-------|--------------------|------|-----------|------|
| `mistyped` | pref `RegisterPhone.mistyped_state` | não nulo | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `was_activated_from_stub` no JSON `offline_ab` | sempre | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | strings de operadora do `TelephonyManager`, mnc `%03d`, default `000` | telefonia | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | strings / bool | sempre | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` concedida | exist | found |
| `sim_status` | pref `pref_cached_sim_status`, senão `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | `"1"`/`"0"` se o número do dispositivo é legível (o número não é enviado); se o arquivo `rc2` existe; `Process.myPid()`; enum de release-channel; int do tipo de rede | sempre | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | strings int | AB `0x1153` (strength: API >= 28) | exist, code, register | found |
| param `Settings.Global` ofuscado em runtime | decimal de uma configuração global cujo nome é decodificado em runtime | AB `0x1f3f` | exist, code, register | found / unknown (nome) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; first API level | sempre | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; `"5"` se os ToS foram aceitos; release channel | condicional | vários | found |
| `push_token`, `push_code` | pref `c2dm_reg_id` (FCM); pref `registration_push_notif_code` | não vazio | exist; code | found |
| `gpia` | token de integridade (`X/NpW`, enum de use-case `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | credential store `O1n` com chave `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | token de `VoipRecaptchaClientHandler` | não vazio | exist, code, register | found |
| `old_phone_number` | `cc\|\|in` anterior (change number) | flag | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | prefs / JSON | condicional | exist | found |
| `vname` | Base64url do protobuf do certificado de nome verificado | presente (Business na prática; strings em ambas as árvores) | register, security | found |
| extras nativos | `Map<String,byte[]>` de `JniBridge.jvidispatchOOO(0x10)` após `jvidispatchIOO(7)` (`O52.A0W`); chaves unknown | sempre | exist, code, register, consent, security | found / unknown (chaves) |

Outros literais presentes em `KotlinRegistrationBridge` / `X/O52` sem call site rastreado: Business e co-existência (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), web e convite (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), telemetria (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`) e literais de fraude / reinstalação (`rc2`, `jest_e2e`, `suma`, `eu`) cujo significado é `unknown`. Um inventário da 2.26.36.1 contou 43 params do builder mais o mapa de telefonia; o conjunto mínimo por endpoint é `unknown` (requer uma captura).

### 5.6 Exemplos de formato de requisição (somente placeholders)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. Respostas por endpoint

### 6.0 Tratamento comum
| Aspecto | Comportamento | Tier |
|--------|-----------|------|
| Contêiner | objeto JSON; `status` e `reason` são strings em toda chamada (`autoconf*` lêem `reason` como int via `optInt`; `reg_onboard_abprop` não tem reason) | found |
| Valores de `status` | `/v2/exist` ok, fail (outro ▶ log `unknown-exist-status`, falha int 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ switch de reason, outro ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ switch de reason, senão int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` e `/v2/reg_onboard_abprop` somente ok; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + `group_subject` não vazio | found |
| Strings ausentes | o status `verified` e a chave `new_jid` não ocorrem na bridge Kotlin (`verified` ocorre no parser nativo); o id da conta chega como `login` (+ `lid`) | found (ausência) |
| Unidade de espera | `*_wait` e `retry_after` são strings interpretadas com `X/O4x.A02(String,default)`; `VerifyPhoneNumber.A0X` multiplica por 1000 (segundos na rede, `inferred`); falha de parse loga `time-not-int` e usa 60000 ms | found / inferred |
| Objetos aninhados | `version_upgrade` (válido somente com `btn_primary_text` e `btn_primary_url`; chaves `title`, `body`, `hide_date`) ▶ diálogo de atualização forçada (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| Info de violação `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, token de apelação / idv, int de origem, `is_eu_smb`; `appeal_token` é montado em `KotlinRegistrationBridge.A0M` a partir de `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb` (formato de saída unknown) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), parser `A0A`
| Chave (tipo) | Significado (inferred, salvo se um handle de UI o der) | Reação do cliente / pref | Tier |
|------------|-----------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + reason (6.6) | fail: `Mz4` loga `exist: Failure reason:`, mostra diálogos de bloqueio / versão | found |
| `login` | id da conta para a identidade de contact-point | | found |
| `cert` (objeto) | certificado de mesmo dispositivo | `same-device-check/has-cert/`, armazenado | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | flags de migração de conta | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | dispositivo confiável | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | esperas de reenvio por método | prefs de espera `Nvz` (`pref_<m>_wait_time`), timers | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | tamanho esperado do código | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | temporização de reset / wipe do 2FA | prefs `registration_wipe_*` | found |
| `passkey_auth_challenge`, `passkey_credential` | opções de challenge / credential WebAuthn | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | sheet "verificar de outra forma"; escolha de link no re-registro | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (int anulável), `need_chat_restore_pn_verify` (int) | método de senha; verificação de restauração | `pref_password_eligible` | found |
| `flash_type` (int) | versão do flash V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | início do autoconf | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | email de recuperação mascarado | tela de email-OTP | found |
| `in_app_ban_appeal` (int) | ==1 abre a apelação de ban no app | fluxo `userban` | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (ints) | elegibilidade por método | prefs `O3d` (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | silent auth da operadora | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | dados de correspondência de caller-id da flash call | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | gate de consentimento / idade | handler `NlO` | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, conta gerenciada por responsável, coexistência | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (arrays), `verify_pn_device` (int) | fallback do 2FA, ordem dos métodos, número vinculado ao SIM | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | telas de ban / atualização | | found |

Int de status do exist (enum de UI, não `Nok`) tratado em `Mxp.A4r(Nf2, Nr5, int status, long)`, gêmeo do Business `X/FOv`; ints `found`, nomes `inferred` a partir das tags de log dos ramos: 1 reinstalado (verificado, pula para nome / home); 2 `phoneNumberRefusedMessage` (ramo não relido); 3, 4 erro de conectividade / não especificado; 5 `blocked` (S10 + apelação de ban, ou diálogo de ban por menor de idade); 6, 7, 8 número longo demais / curto demais / formato inválido; 9 `temporarily-unavailable` (diálogo + alarme `REGISTRATION_RETRY`); 11 `too-recent` (diálogo com espera + alarme); 12 `old-version` (diálogo de atualização); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` ou 2FA dinâmico); 19, 20 `onStatusNeedsAccountDefenceVerification` tipo de fluxo 2 / 1 (S13 segundo código / S14 confirmação de dispositivo); 22 `wamsys initialization fails`; 23, 25 strings de contato armazenadas e roteamento de consentimento / idade / primary-linking (qual reason mapeia para qual: unknown); somente Business: diálogo `limited-release`.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), parser `A08`
| Chave (tipo) | Significado | Reação do cliente | Tier |
|------------|---------|-----------------|------|
| `status`, `reason` | enum `X/N3M` (31 valores) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | id da conta; espera; tamanho do código; `code` no status `attached` (auto-fill, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | esperas por método; uma espera nula ou `"-1"` remove o token do método da lista local (`RequestCodeRepository.A00`) | timers | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | dados de correspondência e timeouts do flash; nome do parâmetro inválido | `X/NnQ.A01`, flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | wipe do 2FA, material de challenge, blobs de mídia (uso unknown) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | autoconf, email OTP, número de SMS originado no celular (MO), URI do silent-auth, lista de OTP de account-transfer, entradas TS.43 | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | como em 6.1 | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), parser `A07`
| Chave | Significado | Reação do cliente | Tier |
|-----|---------|-----------------|------|
| `status`, `reason`; flag `next_method_required` (= fail e reason `next_method_required`) | int de resultado 0..22 (6.7b) | | found |
| `login`, `lid` | identidade da conta (usuário do JID do telefone e LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | certificado de nome verificado / mesmo dispositivo | armazenado | found / inferred |
| `sim_binding_warning` (int) | aviso de SIM-binding | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | temporização de lockout e reset do 2FA | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | estado de proteção da conta | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | esperas, tamanhos, edge routing, tokens enterprise (uso dos dois últimos unknown) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, chaves de violação, `version_upgrade`, `custom_block_screen` | como acima | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, parser `A0B`

Chaves: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, flags fpm, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, chaves de violação, `version_upgrade`, `custom_block_screen` (`found`). Enum de resultado `X/N56`: OK (nome estável `verified`) ▶ PIN aceito, prosseguir como register-verified; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (contagem regressiva a partir de `guess_wait`), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, outro ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Endpoints pequenos
| Endpoint | Chaves | Reação do cliente | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, flags fpm, `pending` (literal `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (prefixo de consentimento parental `https://whatsapp.com/parent_consent/`) | status 0 continua o fluxo pendente | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, flags fpm, `retry_after`, `lid` | ok ▶ dispositivo confirmado, prosseguir | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (sem flags fpm) | sent / ok ▶ o cliente faz poll de fetch conforme o agendamento de `retry_after` | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | o challenge de recaptcha / email continua | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | persiste os dados de AB; `sim_check==1` ▶ checagem de SIM (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | login sem código | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, senão -1), `credential_create`, `login`, `cred_token` | login / criação de passkey | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | chaves do corpo não lidas; enum de resultado success / failure | nenhuma | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; org: `name`, `icon_url` | preview de convite | found |

### 6.6 Vocabulário de `reason` (`X/Nok`, Business `X/GAu`)

46 entradas (código 35 não usado) mais um segundo mapa `new`=1 / `existing`=2 para a chave de resposta `type`. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Strings de reason fora do mapa: `sms_required`, `next_method_required` (somente `/v2/register`), `disabled` (somente `/v2/passkey_auth`). Os códigos no nível HTTP estão em 3.2. Os ints de status de UI de `Mxp.A4r` (6.1) são um enum separado, não códigos `Nok`. Os significados são `inferred` a partir dos nomes.

### 6.7 Mapeamentos de resultado e reações do cliente

**a. Reasons de fail de `/v2/code` ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; outro ERROR_UNSPECIFIED. Handler `VerifyPhoneNumber.A4t(OBg, method)`:

As reações do cliente a esses resultados (diálogos, contagens regressivas a partir de `retry_after`, fallbacks de método, telas de 2FA / account-defence / ban; handler `VerifyPhoneNumber.A4t(OBg, method)`) estão tabeladas por sintoma em 10.1.

**b. Reasons de fail de `/v2/register` ▶ int de resultado (`X/NnM`, handler `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

Handler `VerifyPhoneNumber.A4s`: 0 entrega `login`, `lid`, `type`, flags fpm e info de violação a `A10` (etapa de nome da rota / username); 21 repete a chamada após um token de recaptcha; 16, 18 e 10 com token de apelação vão para o handler de consentimento / apelação `NlO.A01`; 22 solicita um OTP por SMS; a flag `next_method_required` escolhe o próximo token de `fallback_methods`; 11 inicia o 2FA (armazena `second_factor_methods`, `is_device_trusted`); 13 e 14 abrem `DeviceConfirmationRegistrationActivity`; outros resultados usam handlers de erro por método (espera default de mismatch 60000 ms). `found`.

**c. Reasons de fail de `/v2/exist` ▶ int (`KotlinRegistrationBridge.A05`, domínio `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (default), 18 consent_parent_linking_already_registered.

**d. Reason de `/v2/consent` ▶ status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (REQUIRES_PAA quando `supports_paa` está definido, senão 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, outro 2; 13 (YOUTH_REQUIRED) nunca é produzido.

**e. Outros**: `/v2/exist` ok ▶ `processExistResult` status 1 preenche as prefs de elegibilidade; uma string `pending` ▶ "pendingFor"; register / consent com token de apelação não vazio ▶ `NlO`.

### 6.8 Consentimento, gate de idade e payloads de ban

`found` (semântica inferida): o parser `A0V` de `/v2/consent` lê `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; a requisição carrega `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa`. Reasons de idade no enum de `/v2/register`: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Campos de conta vinculada a responsável `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` (expansão de "PAA" unknown; tela `RegisterAsDependentActivity`, 2.26.36.1). Operações `w:mex` de idade em 14.2. Payloads de ban / bloqueio: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (tela de bloqueio `CustomRegistrationBlockActivity`; máquina de estados em [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). Consentimento do lado do adolescente e do responsável após o registro: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. Métodos de verificação

`method` é o token na rede em `/v2/code` e `/v2/register` e a chave dos mapas de espera locais. Helpers de token `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00` filtra o `method` de `/v2/register` por um switch de 13 literais (`wa_old` não está nele; se `method` é omitido para `wa_old` é `inferred`). O comportamento de entrega do lado do servidor é `inferred` a partir dos nomes de parâmetros.

### 7.1 Inventário de métodos
| Token | Canal de entrega | Requisição | Verificação | Extração no cliente | Tier |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SMS para o número do SIM | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | receiver do Play SMS Retriever (`X/OEK`, `X/NnN`) ou receiver legado `SMS_RECEIVED` (`X/MLi`); a mensagem é casada por um padrão de nome do app mais dois grupos de 3 dígitos, code = grupo1+grupo2; `SMSRetrieverAppInactiveReceiver` quando o app está morto | found |
| `voice` | chamada automatizada lendo o código | `/v2/code method=voice` | `/v2/register method=voice code=` | nenhuma; o usuário digita os dígitos (pref de tamanho `registration_voice_code_length`); etapa prévia opcional de reCAPTCHA (`VoipRecaptchaClientHandler`) | found |
| `flash` | chamada recebida silenciosa; o número chamador carrega o código | `/v2/code method=flash` + booleanos de flash; resposta `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: receiver `PHONE_STATE` `X/OEL` + observer do call log `X/MLr`, matcher `X/NnQ.A01(num, filter)`; V2: retriever de chamada perdida do Play (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, consentimento do usuário) | found; "code = dígitos finais do número chamador" inferred |
| `wa_old` | código exibido no telefone antigo já registrado | `/v2/code method=wa_old`; o dispositivo antigo busca via MEX `GetWaOldResponse` (`X/K3x`, doc_id `25784374561179853`, em `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (`method` omitido na rede: inferred) | o usuário lê o código no telefone antigo | found / inferred |
| `email_otp` | OTP enviado por email ao email de recuperação (endereço mascarado vindo de `email` do exist) | `/v2/code method=email_otp` (resposta `email_otp_wait`) | `/v2/register method=email_otp code=` ou deep link para `VerifyEmail` | auto-verificação opcional com um Google ID token (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | Google ID token do email mascarado, sem código | token no lado do cliente | `/v2/register method=oauth_email` e/ou campo `oauth_token` de `/v2/challenge` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | SMS originado no celular (MO) enviado pelo usuário a um número do WhatsApp | `/v2/code method=send_sms` (resposta `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (o cliente faz poll) | nenhuma; `SendSmsToWa` compõe o SMS (`sms_body` = texto localizado + digest hex SHA-1, entradas unknown); permissão `SEND_SMS` ▶ envio no app, senão `ACTION_SENDTO smsto:` | found |
| `silent_auth` | checagem de redirect da operadora sobre celular, sem código do usuário | `/v2/code method=silent_auth` (resposta `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` sobre um `Network` celular vinculado; strings referenciam a API de operadora `ipification` | found |
| `silent_auth_ts_43` | credencial digital TS.43 da operadora do SIM | `/v2/code` resposta `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` com `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (nome do param inferred) |
| `acc_tr` | transferência de conta de telefone para telefone | `/v2/code method=acc_tr` (resposta `code_list`) | `/v2/register method=acc_tr`, poll a cada 5000 ms; o dispositivo antigo aprova via MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | found (limite de tentativas unknown) |
| `passkey` | assertion WebAuthn contra `passkey_auth_challenge` | a resposta de exist / code carrega o challenge | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | passkey residente, login sem digitar o número | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | senha da conta (gate de re-registro) | nenhuma | `/v2/register method=password code=<encrypted password>` (busca da chave do servidor `O52.A0L`; cifra unknown) | `VerifyCodeUseCase` | found / unknown (cifra) |
| `recaptcha` | sinal de challenge, não um OTP | | param `recaptcha` (token); resultado int 21 repete a chamada | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | assertion silenciosa iniciada pelo servidor (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | contrato tipado `X/Nv5` (Query / Authenticate / Start) | found |
| entregue por push | mensagem de dados FCM do tipo `RegistrationVerification`, chave `registration_code` | exist envia `push_token` (pref `c2dm_reg_id`) | devolvido como `push_code` em `/v2/code`; sem token de método próprio | `X/OYW.BMd`, pref `registration_push_notif_code`, `GcmListenerService` | found |
| PIN 2FA | PIN de seis dígitos definido pelo usuário | modo contact-point `type=1` + `login` para o email de reset | `/v2/security code=` ou `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

O sheet conduzido pelo servidor da 2.26.41.6 (`RequestServerDrivenOtpCodeBottomSheetFragment`) lista `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`; `second_factor_methods` carrega adicionalmente `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). Se a 2.27.2.2 adicionou algum método além da seção 7.1 não foi verificado exaustivamente (`unknown`).

### 7.2 Gating, elegibilidade e ordenação

- A elegibilidade vem de `/v2/exist` (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); prefs em `X/O3d` e `X/Nvz`. A ordem do servidor é armazenada em `pref_reg_methods_order` e consumida pelo primeiro elegível por `NlX.A01`; a lista é limpa em caso de sucesso (`Nwq.A02`). `found`; a lógica de gating no servidor é `inferred`.
- Uma espera por método nula ou `"-1"` remove esse token da lista ordenada armazenada (exceto `silent_auth`); não é uma flag de desabilitado (`RequestCodeRepository.A00`).
- Próximo passo forçado pelo servidor: `next_method`, `next_method_required` (respostas de code e register); os fallbacks do cliente após falha são conduzidos por `flash_disabled`, `sms_required` (`inferred` a partir dos reasons).
- "Verificar de outra forma": `RequestServerDrivenOtpCodeBottomSheetFragment` (extras `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) e `Dynamic2faMethodSelectionBottomSheet` (métodos `sms`, `voice`, `flash`, `email_otp`).
- Campos da requisição que moldam a escolha do método: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- Ids de AB de seleção de método (decimal / hex; nomes `inferred`, defaults e valores servidos unknown): 21677 `0x54ad` sempre usar o SMS Retriever; 11185 `0x2bb1` / 11186 `0x2bb2` reinício do retriever / manter após kill; 21865 `0x5569` notificação de retriever inativo; 18099 `0x46b3` flash V2; 8940 `0x22ec` barra de progresso do flash; 20356 `0x4f84` ocultar verificar-de-outra-forma na tela de flash; 16081 `0x3ed1` flash no IQ de chat-restore; 41786 `0xa33a` limiares de fallback flash ▶ voice; 17445 `0x4425` registro por MO-SMS; 20250 `0x4f1a` MO-SMS no sheet; 26036 `0x65b4` correção da espera de send_sms; 6320 `0x18b0` silent auth força celular; 16295 `0x3fa7` silent auth ignorado com celular desligado; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` silent auth no sheet; 25453 `0x636d` silent auth de alta prioridade na entrada do número; 9810 `0x2652` remover a tela de verificação do silent-auth; 11092 `0x2b54` auto-verificação de email; 17577 `0x44a9` novo fluxo de ID-token; 19488 `0x4c20` auto-verificação de web OTP; 20736 `0x5100` auto-verificação de OTP de convite; 16591 `0x40cf` checagem antecipada de cliente passkey; 25565 `0x63dd` desabilitar discoverable-credential (também o gate de `cred_token`; uma flag ou duas é `unknown`); 5732 `0x1664` redesenho do 2FA pré-registro; 26215 `0x6667` usar `/v2/register` para o endpoint de segurança; 24763 `0x60bb` contornar o WAMSYS no registro pré-chatd; 11505 `0x2cf1` / 23390 `0x5b5e` account transfer; 13141 `0x3355` segunda verificação de PN antes da restauração; 18968 `0x4a18` verificar em segundo plano; 12965 `0x32a5` fingerprint de hardware ofuscado para o registro. Os valores são servidos via `/v2/reg_onboard_abprop` (`ab_key`, `ab_hash`, `exp_cfg`). Ver [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Canal de verificação não HTTP (IQ `verify_pn`)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` sobre a conexão de chat (`MessageClient`; transporte Noise chatd pré-auth não rastreado), código de timeout `0x1bc`; usado para `code_verification_mode` 4 / 5 (segunda verificação de backup-restore, chat-transfer) e quando `useEmailPNOtpIq`. Filhos da resposta `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; erros `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Verificação: `type="get"` `<verify_pn><code>..</code>`, resposta `code_match`, `guess_wait_time`; erros `IQErrorPNOTPStale`. IQs relacionados: `confirm_email` (`context` onboarding / settings), `<2fa>` get da conta (`TwoFactorXmppMethods`).

### 7.4 2FA, passkey, account defence, mudança de conta
| Tópico | Comportamento | Tier |
|-------|-----------|------|
| 2FA (registration lock) | reason `security_code` em code / register / exist ▶ `VerifyTwoFactorAuth`; `code` de `/v2/security`; o reset de PIN esquecido usa `reset` + `wipe_token` após `wipe_wait` (`wipe_type` offline / full, `reset_method`); prefs `registration_wipe_*`; prefs do checkbox de dispositivo confiável; 2FA dinâmico via `second_factor_methods` (valores `N6H` `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Account defence (mudança de conta) | registrar um número ativo em outro telefone: reasons `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: caminho A `/v2/device_logout_send` (`token`; tag de log `device_confirm_send`, classe `X/OhH`) e depois poll de `/v2/device_logout_fetch`, um aviso aparece no telefone antigo; caminho B um segundo código por outro canal via `/v2/code`, enviado pelo mesmo campo `code` / `security_code` (sem param dedicado, `inferred`); prefs locais `AccountDefenceLocalDataRepository_prefs`; telas do telefone antigo `OldDeviceMoveAccountNoticeActivity` (extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; corpos na rede inferred |
| Informação pré-conta em `/v2/exist` | `email` (email de recuperação mascarado), `wa_old_device_name`, `wa_old_eligible`; a regra de elegibilidade é do servidor; `possible_migration` (citado em pesquisa anterior) não tem hit de string exata na 2.27.2.2 | found / unknown |
| Caminhos de transferência relacionados | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` com gate de flag), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, exige keyguard seguro), providers de migração direta entre instalações consumer e Business; `RegAccountTransferRequestCodeMutation` (citada nas notas da 2.26.36.1) não encontrada na 2.27.2.2 | found |
| Passkey | login: exist `passkey_auth_challenge` / `passkey_credential`; a pref de estágio `passkey_login_stage` é mapeada por `N5U` para `passkey_login_status` (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); upsell de criação após o registro (11.5) | found |
| Email challenge | `/v2/challenge` `challenge_type` `email_enter` / `email_verify`; telas `RegisterEmail`, `VerifyEmail` (estados 39 / 40) | found |

### 7.5 Timers, limites, permissões
| Item | Valor | Tier |
|------|-------|------|
| Prefs de fim de espera do reenvio | arquivo `registration.verifyphone.VerifyPhoneNumber` via `X/O1p` (`saveRequestCodeRetryTime`); prefs de espera `pref_<method>_wait_time` (`X/Nvz`); extras de intent `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Engine de timers | `VerifyPhoneNumber/updateRequestCodeTimers`; re-tick de 5000 ms ou 1500 ms; broadcast de refresh `com.whatsapp.verifynumber.timer_refresh`; alarme `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| Histórico de tentativas | JSON `X/NxZ` `{m,t}` em `pref_code_request_attempts`; constantes 172800000 (48 h), 7200000, 900000 ms dentro de `VerifyPhoneNumber.A0W` (propósito inferred) | found / inferred |
| Lockout do 2FA | `guess_wait` em `/v2/security`; prefs `code_retry_time`, `cooldown_message_is_too_many`; prefs de wipe | found |
| Limites do servidor (caps diários, escadas) | não estão no cliente | unknown |
| Permissões (manifest consumer) | `RECEIVE_SMS` (solicitada em runtime somente para o receiver legado), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; receivers `SMSRetrieverAppInactiveReceiver` (exportado, protegido pela permissão GMS `SEND`), `RegRetryVerificationReceiver`; alias `VerifyOtpDeepLink` para App Links `https://v.whatsapp.com` e `https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Entrega de código via push

`found`: o cliente envia `push_token` (token FCM, pref `c2dm_reg_id`) em `/v2/exist`; o servidor envia uma mensagem de dados FCM silenciosa; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) lê a chave do mapa `registration_code` (e as chaves de payload cifrado `enc_p`, `enc_iv`, `enc_c`, `enc_t`, se elas envolvem o código é unknown) e a armazena na pref `registration_push_notif_code` (`X/O52`, `RequestCodeRepository`, `X/OYW`); o cliente a devolve como `push_code` na requisição de código e limpa a pref após a checagem de exist (2.26.36.1). O sender id do Firebase (número do projeto `293955441834`) e o `google_app_id` em `res/values/strings.xml` são idênticos no consumer e no Business e iguais ao projeto de nuvem do Play Integrity (9.2). O handshake de check-in / installations / MCS do Google e a variante iOS (APNS `regcode`) pertencem a um cliente de referência de terceiros, não estão neste APK e são apenas `inferred`.

---

## 8. Criptografia

Bytes de chave, salts, digests e a chave pública do servidor não são reproduzidos; cada um é nomeado por classe e campo (ou biblioteca e endereço). Todas as construções são leituras estáticas; nada foi executado nem comparado com uma captura.

### 8.0 Camadas

`found`: L1 selagem do corpo `ENC=` (`X/NrS.A00`: X25519 efêmero, ECDH raw com uma chave estática do servidor, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: chave de assinatura AndroidKeyStore, cadeia de atestação X.509); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 key bundle (`X/NrP.A00`: identidade Curve25519 + signed prekey XEdDSA + prekey last-resort ML-KEM-1024 opcional); L5 Noise chatd (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + híbridos ML-KEM, HKDF-SHA256; não usado pelas chamadas REST); L6 em repouso (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: wrap AES-GCM do AndroidKeyStore, PBKDF2 + AES-OFB); L7 params que carregam segredos (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: envelopes AES-GCM com wrap RSA, XEdDSA, blobs opacos); L8 gêmeo nativo (módulo WCR da `libwhatsapp.so`: mesma chave de servidor e nomes de parâmetros, AES-GCM do mbedTLS; papel inferred).

### 8.1 Selagem do corpo `ENC=` (L1)
| Item | Valor | Handle | Tier |
|------|-------|--------|------|
| Par de chaves efêmero | `EUJ.A01()`, provider `"best"` (`OpportunisticCurve25519Provider`: `libcurve25519.so` nativa ou fallback Java), byte de tipo da chave pública 5; escalar de 32 bytes do `SHA1PRNG` | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Chave do servidor | array estático de 32 bytes envolvido em `E8S(const, type 5)`; valor não registrado; os mesmos 32 bytes ocorrem em `libwhatsapp.so` e `libwasafe.so` e em nenhum outro lugar de `Libs/` | `X/NJB.A00` | found |
| Acordo / KDF | saída X25519 raw (32 B) usada diretamente como chave AES-256; sem KDF | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Cifra | `AES/GCM/NoPadding`, tag de 128 bits, IV fixo de 12 bytes zerados (seguro somente porque a chave é nova por requisição), sem AAD definido | `NrS.A00`, `MJY.A11` | found; AAD no gêmeo nativo unknown |
| Plaintext / saída | query string unida em UTF-8; saída `eph_pub[1:]` (32 B, byte de tipo descartado) `\|\|` ciphertext `\|\|` tag, Base64url flags 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Gêmeo nativo | `FUN_00468c18` (VA `0x368c18`, 1636 B) carrega a mesma chave, byte de tipo 5, IV zero, tamanho de tag 16, `eph_pub[1:]` primeiro, via mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | found |
| Fallback em claro | em exceção a query em claro é enviada (3.4 etapa 5) | `NrS` | found |
| Rotação / id da chave | sem id de chave na requisição; cronograma de rotação unknown (um único build analisado) | | unknown |

### 8.2 Key attestation: `H` e `Authorization` (L2)
| Item | Valor | Handle | Tier |
|------|-------|--------|------|
| Chave por path | `NfT.sendAttestationPayload`: false somente para `/v2/client_log`, `/v2/pre_pn_client_log` | `NJz.A01` | found |
| Chave geral | AB `0x78e` (`18X.A07`): desligada ▶ `H` enviado vazio, sem `Authorization` | `18X` | found |
| Dados assinados | o blob ENC em Base64url (sem `ENC=`) quando cifrado, senão a query em claro | `NrS.A00` ▶ `18X.A08` | found |
| Assinatura | `Signature.getInstance(<AB string 0x81b>)`, `initSign(AndroidKeyStore private key)`; default `SHA256withECDSA` no mapa de defaults da config; Base64url flags 11 | `18X.A08`, `X/07U` | found (default) / unknown (valor em produção) |
| Algoritmo da chave | AB string `0x81c`, default `EC` (existe um ramo `RSA` + `PKCS1`); `KeyGenParameterSpec` propósito sign, digests SHA-256 / SHA-512; nenhuma chamada a StrongBox vista | `18X.A00` | found |
| Alias | AB string `0x81a` seleciona o alias do Keystore (alias estático para o registro, builder de alias dinâmico com fallback de prefixo em outros lugares); nomes não registrados | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = os bytes da chave pública estática do cliente (os mesmos de `authkey`); bytes aleatórios (tamanho AB `0x81e`) somente quando nenhum payload é passado | `18X.A00`, `Nqv.A00` | found |
| Cadeia | `KeyStore.getCertificateChain(alias)`; DER concatenado em ordem de índice reversa; `Authorization` = Base64 flags 2; em cache, reutilizado em caso de falha de leitura | `18X.A04`, `Nqv.A00` | found |
| Refresh / telemetria | prefs `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; log `blacknoise/disbabling device ids att`; tags de erro `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Validação no servidor | não determinável a partir do cliente | | unknown |

### 8.3 Geração e armazenamento do key bundle (L4)
| Item | Algoritmo / origem | Handle | Tier |
|------|--------------------|--------|------|
| Par de chaves de identidade | Curve25519 na primeira execução (`EUJ.A01()`), tabela SQLite `identities`; a chave privada nunca sai do dispositivo | `X/0jC.A02`, `X/0ii` | found |
| Registration id | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, enviado como 4 bytes | `0jC.A02` | found |
| Signed prekey | `EUJ.A01()`, armazenado em `signed_prekeys` (protobuf `D90`); id de 3 bytes via `E59.A00()` (`SecureRandom.getInstanceStrong()` na API >= 26, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| Assinatura do signed prekey | XEdDSA sobre a chave pública de 33 bytes com prefixo de tipo (`EUJ.A0C` ▶ `1ko.A04`, 64 bytes aleatórios); `libcurve25519.so` exporta X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) e sign / verify XEdDSA | `X/EUJ`, `libcurve25519.so` | found |
| Prekey PQ last-resort | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), assinado pela chave de identidade sobre os bytes raw de `KEMPublicKey`; nativos na `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`); string info do PQXDH `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| One-time prekeys | nenhum em qualquer requisição de registro | varredura de `NrP` | found (ausência) |
| Par `authkey` | `18W.A04` ▶ `1ix.A00()` Curve25519; serialização de 64 bytes armazenada com wrap no arquivo de prefs `keystore` (`client_static_keypair_enc`, fallback `_pwd_enc`); somente a metade pública é enviada | `X/18W`, `X/1ix` | found |
| Gêmeo nativo | `FUN_0046ae60` (VA `0x36ae60`) monta `e_keytype={5}`, `e_regid` de 4 bytes com bytes invertidos, `e_skey_id` de 3 bytes, gate PQ em três ponteiros | `libwhatsapp.so` | found |
| O gêmeo nativo roda no Android? | gate `O52.A0h` (false ▶ `/wamsys`); default unknown | | found (direção) / unknown |

### 8.4 `token` (L3)
| Etapa | Comportamento | Tier |
|------|-----------|------|
| Entradas | nome do pacote (`Context.getPackageName()`), um resource embutido no APK, o certificado de assinatura, o digest de `classes.dex` e o número nacional | found |
| Construção | chave derivada com `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` a partir do nome do pacote e do resource embutido com um salt fixo (`X/NJ9.A00`, Business `X/Fh6.A00`; valor não registrado); `HMACSHA1` sobre os bytes do certificado, o digest do dex (fallback nulo) e o número | found |
| Saída | `Base64.encodeToString(mac, 2)` (alfabeto padrão, com padding, sem wrap); parâmetro string simples | found |
| Chamadores | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Dependência de build | depende do nome do pacote, certificado de assinatura, digest do dex e resource embutido: um valor por build; os tokens do Business diferem porque o nome do pacote difere | inferred |
| O que o servidor verifica | | unknown |

As demais constantes da receita (contagem de iterações, tamanho de chave, ids de resource, salt) intencionalmente não são publicadas aqui.

### 8.5 Aleatoriedade

`found`: escalares Curve25519 (ENC efêmero, identidade, signed prekey, Noise estático / efêmero) vêm de `SHA1PRNG` 32 bytes ▶ `generatePrivateKey` nativo; nonce XEdDSA `getRandom(64)`; registration id e ids iniciais de prekey `SHA1PRNG.nextInt`; id do signed prekey `SecureRandom.getInstanceStrong()` (API >= 26); segredos de 20 bytes (`backup_token`, `id`) `KeyGenerator "AES"` 160 bit (`00P.A0I`); salts / IVs em repouso `00P.A0J(n)`; IV GCM de `#PWD_WA:11` 12 bytes aleatórios (`18Y`); `fdid`, `access_session_id` UUIDs aleatórios (`X/1d3`, `X/0v5`). Entropia da geração de chaves ML-KEM dentro do JNI: `unknown`.

### 8.6 Parâmetros que carregam segredos e formatos de token locais
| Item | Comportamento | Tier |
|------|-----------|------|
| Envelope de senha `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; blob = AES-GCM com wrap RSA (`RSA/ECB/PKCS1Padding`, IV de 12 bytes, tag antes do ciphertext), Base64url flags 11; produzido por `H33.A01` / `A4l`; a chave RSA do servidor é buscada pelo GraphQL `WaPasswordEncryptionKeyQuery` (`wa_password_encryption_key`, `CanonicalPasswordService`) e usada por `O52.A0L` (`encryptRegistrationPassword`) | found |
| Variante `#PWD_WAFFLE:12` | sem campo de IV; IV zero de 16 bytes, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| Blob de `/v2/wfs` | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, checagem de módulo RSA >= 4096 bits; o JSON rotula o algoritmo como `rsa2048`, discrepância sem explicação); chaves JSON `foa_authproof`, `wa_ac_ent_enc_pw`; params `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (XEdDSA pela chave de identidade; ordem de concatenação inferred), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| Autoconf FeO2 | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); conteúdo do verifier opaco | found / unknown |
| Arquivo `backup_token` | LRU v1 / v2 de entradas por telefone `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; armazena `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store | found |

### 8.7 Noise chatd após o registro (L5, contexto)

O registro REST não é Noise. O socket Noise em Java (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) é o transporte chatd posterior e consome o par `authkey` como sua chave estática (`inferred`). Detalhe: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Item | Valor | Tier |
|------|-------|------|
| Padrões | tabela de 12 entradas incl. `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback e híbridos ML-KEM (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`); nomes > 32 B com hash SHA-256, XX/IK preenchidos com zeros até 32 B | found |
| Prologue / intro | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) misturado como prologue e escrito primeiro (`X/1jx.A04`); header opcional de edge-routing `45 44 00 01` + comprimento de 3 bytes + routing info (pref `routing_info`, Base64 flags 3) | found |
| Estado simétrico | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AES-GCM com AAD = hash atual, nonce = 4 bytes zero + contador BE de 8 bytes | found |
| Mensagens | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; campos de `ClientHello` ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; enum `pqMode` 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Autenticação do servidor | `ServerHello.payload` decifrado é interpretado como `CertChain` (leaf, intermediate); checagens de issuer / serial; raiz com pin `WhatsAppLongTerm1` (`X/2BZ`); chaves estáticas aprendidas do servidor (e PQ) nas prefs `server_static_public`, `server_static_pq_public` | found |
| Cronograma byte a byte vs uma captura | não feito | unknown |

---

## 9. Identidade do dispositivo, atestação e entradas de integridade

### 9.1 Identificadores e estado persistente ("mesmo dispositivo" para o servidor)
| Estado | Armazenamento | Tempo de vida | Tier |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | prefs via `X/08H` | até os dados serem limpos | found |
| `fid` (`phoneyid_id` + `\|` + timestamp) | prefs (`X/Jar.B46`) | igual | found |
| `expid` (`perf_device_id`) | prefs (`X/0x8`); UUID tipo 3 do `ANDROID_ID`, portanto re-derivável no mesmo dispositivo | igual | found |
| `access_session_id` | prefs (`0DE.A09`), UUID aleatório lazy | sessão; `resetSessionId` | found |
| Token de recuperação `id` | arquivo `rc2`, chave por número | sobrevive à restauração somente se o arquivo for mantido | found |
| `backup_token`, `foa_backup_token` | prefs + Block Store + arquivos `*_v2` | o Block Store pode sobreviver à reinstalação na mesma conta Google | found |
| Par estático Noise `authkey` | prefs com wrap do AndroidKeyStore | dispositivo | found |
| Release channel `rc` | enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; este build envia BETA (1); Business `1ci/1cj` BETA 1 | build | found |

### 9.2 Play Integrity (`gpia`) e relacionados
| Item | Detalhe | Tier |
|------|--------|------|
| API | Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request) em `GpiaLowLatencyClient`; constante do número do projeto de nuvem `0x44711c14aa` (decimal 293955441834); prefs de controle de prepare / trigger `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| Hash / nonce da requisição | Base64 (flags 3) dos bytes da chave pública `authkey`, via `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` | found |
| Param | `gpia` = bytes UTF-8 de uma string da classe com strings cifradas `registration/core/integritysignals/F43FA254595FE297CBAE8` via coroutine `Cbd`; gate AB `0xea9`; sem token ▶ param omitido; transformação de token para param unknown | found / unknown |
| Enum de use-case `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; enum de chamador `N5n` {REGISTRATION, APPEAL} | found |
| Somente exist de ban-appeal | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); o literal `_gp` citado em notas anteriores não tem hit em Java mas existe na tabela de strings nativa | found |
| Nativo | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), Play Integrity clássico via JNI, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), integridade periódica (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (nomes) / unknown (layout) |

Detalhes da stack de integridade: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). A imposição no servidor é `unknown`.

### 9.3 Sinais de telefonia, SIM e ambiente

Os parâmetros de telefonia e estado do dispositivo (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) estão tabelados em 5.5. SIM binding: tag de log `SIMBIND` em `performSameDeviceCheck`, `sim_check` da resposta de AB-prop, `sim_binding_warning` do register, prefs `pref_cached_sim_status`, `CheckIfReinstalledTask`, funnel `reg_sim_binding_passed` (literais `found`; mecanismo `inferred`).

### 9.4 Sinais WASafe / WAFFLE e outras checagens
| Item | Detalhe | Tier |
|------|--------|------|
| `libwasafe.so` | exporta `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (1092 B em `0x103bf4`, decodifica 14 nomes ofuscados, define códigos de status `0x564d01..0a`), `WASafeStatus`, `WASafeSignalsCreate` (1848 B em `0x104058`, 17 paths decodificados, 13 probes `stat()`) | found (estrutura) / unknown (nomes, semântica) |
| `libwasafedeps.so` | 8 exports `WASafeDepsCrypto*` (definir chave pública do servidor, cifrar em Base64); mesma receita de L1 (`inferred`) | found / inferred |
| Chegada ao registro | seletor `0x10` de `jvidispatchOOO` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release via dlsym; chaves do mapa resultante unknown | found / unknown |
| Filtro de entrada local | `X/Mxs.A2y()` (AB `0x1f0a`) lê `Settings.Global adb_enabled`; o param na rede é o int de `Settings.Global` ofuscado em runtime (AB `0x1f3f`) | found / inferred |
| Probes de root / emulador | `00P.A0H` (`test-keys`, paths `su`) existe; nenhuma chave de root / emulador no conjunto de parâmetros de exist / code / register; WAM `WamAndroidRootedDeviceCheck` existe | found (ausência nos params) |
| Outros | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), atestação de passkey do Credential Manager (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), JWT de code transparency do App Bundle ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Erros, rate limits e anti-abuso (visão do cliente)

Apenas a visão do cliente é documentada. Limiares, janelas, scoring e o significado no servidor de qualquer reason são `unknown`. As linhas descrevem o que o cliente mostra e persiste.

### 10.1 Sintoma / causa / reação do cliente
| Sintoma (rede) | Causa (até onde o cliente mostra) | Reação do cliente | Tier |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, código 12) / 403 (`blocked`, código 2) | mapeamento no nível de transporte `Nok.A00(I)` | sem retry, exibido como erro / bloqueio | found |
| HTTP 429 (`too_many`, 9), 5xx, timeouts, erros de IO | transporte | retry em até 4 tentativas em endpoints retentáveis, backoff `rand*(n^2-1)*4 s` limitado a 60 s, depois provedores de fronting | found |
| `too_recent` (`/v2/code`, exist) | código solicitado recentemente demais para o método | diálogo, contagem regressiva a partir de `retry_after`; exist status 11 também agenda o alarme `REGISTRATION_RETRY` | found |
| `too_many` | requisições demais para um método | método bloqueado, oferece outro método (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | todos os métodos esgotados | todos os métodos bloqueados, funnel `verify-tma`, pref `pref_fail_too_many_attempts`, oferta de contatar o suporte | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | entradas de código erradas ou rápidas demais | bloqueio até `guess_wait` / `retry_after`; funnel `verify-tmg` | found |
| `mismatch` / `incorrect` | código errado | mensagem de código errado; cool-down a partir de `retry_after`, default 60000 ms se não interpretável | found |
| `stale` / `missing` | código expirado / inexistente | "código enviado há muito tempo", solicitar de novo | found |
| `temporarily_unavailable`, `provider_timeout` | transitório de servidor / provedor | diálogo com contagem regressiva, timer de retry | found |
| `provider_unroutable`, `no_routes` | sem rota para o método / número | diálogo `noRouteSms` / `noRouteVoice`, fallback para voice ou outro método | found |
| `flash_disabled` | flash call indisponível | fallback para voice | found |
| `next_method` / `next_method_required` | o servidor direciona outro método | muda para o próximo token de `fallback_methods` | found |
| `sms_required` (register) | o SMS deve ser usado | solicita um OTP por SMS (estado 4) | found |
| `send_sms` / `waiting_for_sms` | SMS originado no celular (MO) exigido / pendente | `SendSmsToWa` (estados 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | cliente antigo demais; `token` / key bundle rejeitado (inferido dos nomes) | diálogo `version_upgrade`; log `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | número ou dispositivo bloqueado | S10 + `BanAppealActivity` quando um token de apelação e um tipo de violação numérico estão presentes (`VerifyPhoneNumber.A1f`), senão diálogo de ban (`O4x.A09/A0A/A0B`) ou `custom_block_screen`; temporário vs permanente não é distinguido nesta camada | found / unknown |
| `security_code` | registration lock definido | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | account defence | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | challenge exigido | repetição do recaptcha (resultado 21) ou challenge por email (S39 / S40) | found |
| `consent*`, `app_store_age` | gate de idade / consentimento | família `ConsentFlowActivity`, `/v2/consent` | found |

### 10.2 Persistência local de limites
| Item | Detalhe | Tier |
|------|--------|------|
| Flags de falha | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Log de tentativas | `pref_code_request_attempts` (`{m,t}`, janela de 48 h) | found / inferred |
| Alarme de retry | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; pref `reg_retry_verification_timer_scheduled`; re-engajamento `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| Lock do 2FA | `VerifyTwoFactorAuth.A09` classifica o estado do reset (rótulos `NOT_ALLOWED`, 0-7 dias, 7-30 dias, mais de 30 dias; limiares inferidos dos rótulos) a partir de `registration_wipe_type`, `_wait`, `_expiry`, `_server_time` | found / inferred |
| Sinais de espera na rede | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; unidades inferidas como segundos, limiares do servidor unknown | found / unknown |

### 10.3 Primeiras falhas de login chatd após `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` vira `LoginFailureException(type, serverCode)`; os campos em `X/1pO` incluem `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType`.

Mapeamento (`found`): 402 ▶ intermediário 13 (sub-código 106), 14 (107), 15 (109), senão 2, reescrito para 17 / 18 para a jurisdição `ID` (`0fh.A0M`), atributos `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

Ramos do handler (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (strings `found`; significado no servidor inferred).

### 10.4 Apelação de ban e reuso do exist

`BanAppealExistRequester` envia `/v2/exist` com `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, key bundle; pré-condições logadas (`no key bundle`, `attestation preparation failed`); sinais de `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`; UI `BanAppealActivity` (extras `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), statuses de `BanAppealRepository` `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (não re-verificado na 2.27.2.2). `found`; ver [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Outros ids de AB e telemetria

Ids de AB vistos no código de registro com nomes ou efeitos unknown: 42669 `0xa6ad` orçamento de retry em endpoints não retentáveis; 26242 `0x6682` QPL para endpoints de reg; 24686 `0x606e` ícone de suporte; 17577 `0x44a9`; 16644 `0x4104` config int (retries de discoverable-credential, inferred); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, leitor não localizado). O id `0xddc` (3548) no parser de `/v2/code` é `"ok".hashCode()`, não uma AB prop (`found`).

Eventos WAM (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Funnels: `/v2/client_log`, `/v2/pre_pn_client_log`, logger de funnel no app `X/ORn`, marcadores QPL `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. Ver [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. Pós-registro

### 11.1 Linha do tempo do cliente (ordem a partir de call edges e strings de log; adjacência `inferred`)
| Etapa | Gatilho | Ação do cliente | Handle | Tier |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; os modos 4 / 5 pulam a escrita do estado | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | atualiza o backup token para a nova conta (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), cria o verifier do autoconf se o método é conhecido | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | exige tanto o JID `login` quanto o `lid` (senão `IllegalStateException`); armazena `registration_jid`, `registration_lid` (eventos de anomalia `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | inicia o modo passivo (`RegistrationManager.A0H`, pref `passive_connection_started`), cancela o alarme `REGISTRATION_RETRY`, limpa o arquivo `login_failed`; `Nwq.A02` limpa os timers por método e `pref_reg_methods_order` | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | próxima etapa a partir da lista `pending` do servidor via `0tB.A00(list)`: contém `username` ▶ estado 56 senão 2; `passkey` é adiado | `X/0tB` | found |
| 6 | o diálogo termina (`VerifyPhoneNumber.A17`) | busca upsells de quick-promotion (pref `pref_has_fetched_qp_upsell`), checagem antecipada de upsell de passkey, espera as AB props online com timeout (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | etapa 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) ou `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | marca `reg_sim_binding_passed`; procura backups do Google / locais; valida o push name (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); foto opcional (fontes emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | upsells (11.4), primers de permissão, Home | `RegisterNameManager.A03/A04` | found |
| 10 | initializer | `RegistrationInitializer.runInternal` (11.2), define `registration_state` 3 | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exportado, permissão de assinatura `REGISTRATION`) não é o gatilho do onboarding; suas strings se relacionam ao caso SMB / co-install (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (consumer `X/OhN`)

Sync de contatos (`contact_sync_start`, `last_contact_full_sync`); checagem de DB pronto e restauração de mensagens; ficar ativo (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/>`); refresh de listas de broadcast e pagamentos; prefetch de fotos; sync de email (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-props `fetch_app_version`; relatório pendente de conclusão do registro (prefs `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verificado; `registration_initialized_time`; opt-in multi-dispositivo (`MDOptInInitializer/forceOptIn`); dados WFS / NTA das prefs `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id`; gates PAA / PMTA. `found`; significados em parte inferidos.

### 11.3 Estado de auth e conta persistido (apenas nomes)
| Item | Armazenamento | Tier |
|------|-------|------|
| JID / LID / cc / número nacional | prefs `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, timestamps | prefs de startup; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge routing | pref `routing_info` (Base64) de `edge_routing_info`, reenviado antes do intro Noise, limite de 256 bytes (`X/1jz`) | found |
| Par estático Noise ("authkey") | arquivo de prefs `keystore` (com wrap do AndroidKeyStore), rotação `X/OYR` (`AuthkeyRotationManager`, formato do SetAuthkeyIq unknown) | found |
| PIN 2FA | prefs `two_factor_auth_code`, `two_factor_auth_using_encryption` (cifra unknown), prefs de nag | found |
| Dispositivo confiável, info de wipe | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Caches de passkey | prefs `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; arquivo de chave raiz PRF `prf_derived_root_key.key` com wrap de uma chave do Android KeyStore | found |

Layout das preferências da raiz de dados do app: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 Primeiro login chatd e upsells

Montagem do `ClientPayload` (providers de `X/1ae`; parâmetros de conexão `1ac` de `X/1Tr.A07` / `X/0fh`); os números de campo são campos de `ClientPayload`, valores apenas por origem:

| Provider | Define | Origem | Tier |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (uint64 da parte de usuário do JID; pode ser o LID: log "using lid for login", `product`=20 `WHATSAPP_LID`=4) | JID de login em `1ac.A04` | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | estado da conexão | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 somente se `registration_device_id` > 0; `devicePairingData`=19 somente no caminho de companion | pareamento de companion | found / inferred (primário) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (fallback mcc / mnc `000`) | info do dispositivo | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | estado de conexão / app | found |
| sem setter Java | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | população nativa unknown | found (ausência) / unknown |

Transporte: header de edge `45 44 00 01` + comprimento de 3 bytes + blob de routing, depois `57 41 06 03`; Noise XX com híbrido ML-KEM-512 opcional (comprimento TLV da chave pública 800); `CertChain` do servidor verificada contra `WhatsAppLongTerm1` (8.7). Gerenciador de modo passivo `X/1TM`, `X/F6n` (estatísticas de give-up / stuck). `found`.

Upsells da primeira execução (ordem conforme ligada, `found`): upsell antecipado de passkey logo após a verificação (`passkey_reg_early_upsell_shown`; motivos de inelegibilidade `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); upsell de email (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, pulado se o upsell de passkey foi exibido); upsell de backup-token (`BackupTokenEducationScreen`; templates QP `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); upsell tardio de passkey (`passkey_reg_late_upsell_shown_with_education`); upsell de senha (`PasswordUpsellEligibility`); primers de permissão e notificação (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 Superfície de IQ e MEX após o registro

Todos os IQs passam pelo chatd. Nome de transporte MEX `whatsapp-android-mex`; doc_ids do catálogo de ids persistidos da 2.27.2.2; formatos de resposta além dos nomes de campos logados `unknown`; nenhum doc_id `tested`. Vocabulário de stanzas: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Op / IQ | Propósito | Notas / doc_id | Tier |
|---------|---------|----------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | sair / entrar no modo passivo | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | upload de prekeys: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, lote PQ (`pq_list`, `pq_last_resort_key`; log `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | ler / definir o PIN 2FA e o email de recuperação | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | confirmar o email da conta | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | upload do backup token | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | somente Business | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | estado de 2FA / métodos | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | logout / login-back do primário (estados 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | username (estado 56; fluxo inferred); ver [WA_USERNAME.md](WA_USERNAME.md) | | found |

Outras operações da área de registro (senha, passkey, dispositivo confiável, upsell, idade, WAMO, token ACS) estão em 14.2.

### 11.6 Verificação em duas etapas, senha, multi-dispositivo, backup

O PIN 2FA (`two_factor_auth_code`) é definido após o registro nas configurações (`SettingsTwoFactorAuthActivity`); durante o registro o PIN é verificado por `/v2/security` ou `/v2/register`. Senha: (a) envelope `#PWD_WA:11` com uma chave RSA do servidor (8.6), (b) senha canônica da Meta via `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`, (c) máquinas de estado OPAQUE aPAKE em `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`; ligação com as mutations de senha não comprovada). Upgrade de PIN para senha via `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. Dispositivo confiável: prefs de checkbox; untrust com `REREG` no re-registro.

`RestoreFromBackupActivity` (estado 24 de segunda verificação ▶ `code_verification_mode` 4 via o IQ `verify_pn`), prompts de chave de backup cifrado, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (migração de app irmão), chat transfer (`ChatTransferActivity` ▶ estados 38 / 25 / 49 / 7), restauração de backup de contatos (`ContactsBackupRestoreManager`). Um registro primário não envia `devicePairingData`; o pareamento de dispositivo vinculado é um fluxo separado ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` conforme marcado.

---

## 12. Diferenças do Business (w4b)

O Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) usa o mesmo protocolo, a mesma tabela de endpoints e o mesmo switch de estados de `Main` com ids de classe diferentes (`found`; correlacione por handle).

| Papel | Consumer | Business |
|------|----------|----------|
| Tabela de endpoints / builder de requisição / builder de corpo / key bundle | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (mesmos 16 paths, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Facade / cliente HTTP / config de endpoint | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (tabela de alias `X/Fiz`) |
| Atestação / key store / mapa de reasons / classe do token | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| Tabela de URLs / wrapper do Tigon / silent auth / launcher do estado do router | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, cliente Gpia | `smali_classes12` | `smali_classes9` (44389 linhas), `smali_classes17` |

| Tópico | Comportamento do Business | Tier |
|-------|--------------------|------|
| Hosts, pins, arquivo de fronting | nenhuma diferença; `Fhx` tem as mesmas 15 linhas; `domain_fronting_providers.tsv` e network security config idênticos | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | o nome do pacote `com.whatsapp.w4b` e seu próprio resource embutido entram na entrada do HMAC, portanto os tokens diferem do consumer | found |
| `vname` | protobuf do certificado de nome verificado como param Base64url em `/v2/register`; logs `verifyCode/vname-attached` / `vname-absent` | found |
| Reasons | `limited_release` (26) tem handlers dedicados no Business (`onVerifyGenericCodeErrorLimitedRelease`, exist status "limited-release"); `biz_not_allowed` (25) em ambos os mapas; um literal extra `send_sms` no lado do parse | found |
| Diferenças da facade | sem as strings `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e`, sem `verifySecurityCodeViaRegister` independente (localização em outro lugar unknown) | found / inferred |
| Activities extras | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, criação de perfil SMB em `registration/smb/profilecreation/*` | found |
| `RegisterName` / EULA | etapas de perfil SMB (nome do negócio, categoria, endereço, descrição), `ProfilePhotoReminderManager`; links de ToS e privacidade do Business | found |
| Migração direta a partir do consumer | o Business solicita via IPC com o app irmão (`MigrationRequesterBroadcastReceiver`, content providers; o manifest do consumer tem `MigrationContentProvider`, o Business não); extra `is_from_direct_migration_flow` | found |
| Pós-registro | `RegistrationInitializer` `X/Gtx` define o perfil de negócio `w:biz` (v=3) e faz broadcast de `com.whatsapp.SMBRegistrationCompleted` (extra `jid`); co-existência (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Comportamento do servidor para o Business | não observável estaticamente | unknown |

Ver também [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Camada nativa (JNI, bibliotecas, funções-chave)

Os endereços são endereços virtuais do Ghidra na `libwhatsapp.so` 2.27.2.2 (8.601.656 bytes).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Mesmo no caminho Kotlin a biblioteca nativa é acionada: `O52.A0v` faz o bootstrap de `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`) e `O52.A0W` incorpora o mapa de sinais nativo. O default das flags seletoras é `unknown`.

| Biblioteca | Papel no registro | Tier |
|---------|----------------------|------|
| `libwhatsapp.so` (24.944 funções dumpadas) | tabela JNI (49 nativos), engine WCR (WhatsAppCoreRegistration), GPIA, probes de integridade, tabela de strings, AES-GCM do mbedTLS, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | contêineres MCF / MCI, APIs de base64 e string; strings de ML-KEM / Noise; sem lógica de registro | found / inferred |
| `libcurve25519.so` | nativos `NativeCurve25519Provider` X25519 / XEdDSA / VOPRF | found |
| `libwasafe.so`, `libwasafedeps.so` | sinais WASafe, ECIES WAFFLE (`WASafeDepsCrypto*`), chamados via dlsym a partir de `libwhatsapp.so` | found |
| `librust.so` | strings de cliente OPAQUE / vesta, `jni_registration` (crate JNI não relacionada); sem código de endpoint de registro | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | nenhum uso em registro encontrado | found (ausência) |
| `libSecureComponent.so` (split do consumer), `libdgw-tigon-service.so` | não examinadas / papel baseado no nome | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) tem 97 métodos: 49 `static native jvidispatch<sig>` (Java ▶ C, o primeiro arg int/long é um seletor; registrados via `RegisterNatives`, VAs dos stubs `0x444080..0x44ed20`) e 48 statics Java, 30 deles upcalls `jnidispatch<sig>` buscados por nome. `X/0fP` (callbacks AndroidRegistration) é vazio; os resultados chegam por `X/NAr` / `X/Mz4`. A classe de task Java bloqueia em `CountDownLatch.await(60000 ms)` (`found`).

| Família JNI / seletor (VA do stub) | Task Java / chamador | Requisição nativa | Tier |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, classe de integrity-signals | init do gerenciador WCR (`0x4710d8`, `0x451a74`); armazenar a tripla do prekey PQ last-resort; mapa nativo de sinais de dispositivo / integridade (`FUN_004579f4`); geração do parâmetro GPIA (`0x4642d0`) | found |

Upcalls de resultado: `NAr.A00` log pre_pn, `A01` log de cliente, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (o maior), `A0A` code, `A0B` register (incl. `coexProducts`), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; papéis de seletor 1 e 8-0xb inferred).

| VA | Nome (restaurado) | Função | Tier |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | carrega registration id, identity / signed prekey, auth key | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | host + path da tabela de strings; enfileira na fila MCI; POST com corpo `ENC=<enc>` e `&H=` quando o bit 0 da flag está definido (flag 0 para abprop, client_log, log pre_pn); joins com percent-encoding | found |
| `0x468c18` | `WCREncryptQuery` | X25519 efêmero, ECDH com a chave embutida de 32 bytes, AES-GCM (`0x489f44`), Base64 URL-safe | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; key bundle; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | parsers de status / login-type / resposta / reason / campos de ban / nome de método / `second_factor_methods` | conjunto de status {`ok`, `sent`, `fail`, `attached`, `verified`}; login type {`new`, `existing`}; 14 nomes de método (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); o parser de reason tem 49 valores | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | reescrita de fronting de `{PATH}` / `{QS}`; retry em HTTP >= 500 / erro, host de fallback `vx.whatsapp.net`; máximo de tentativas e backoff não decodificados | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | decifração da tabela de strings; primitiva X25519 | found (nome inferred) |

Vocabulário de status e reason somente nativo além da bridge Kotlin: status `verified`, método `captcha`, reasons `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint`, e chaves `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (um formato de lista de dispositivos ICDC, aparentemente para um caminho sem referência; `found` como pertinência a conjunto, interpretação inferred).

Tabela de strings nativa cifrada: `FUN_00488578(idx)` decifra a entrada `idx` de uma tabela de 104 entradas (AES-128-ECB via mbedTLS, chave armazenada ao lado de cada entrada; ofuscação, não sigilo, `inferred`). Classes decodificadas (`found`): os paths de endpoint (todos os 16 paths Java exceto `/v2/invite_preview`; `/v2/acverify*` em nenhum dos dois), `https://v.whatsapp.net`, `ENC`, `H`; entradas sem loader encontrado no dump (alcançabilidade `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, três hosts `reg-e2ee` da família Meta; transporte de telemetria WAM (não é registro); paths de probe de root / emulador / monkey; probe de hash do APK; chaves de sinais de integridade (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

O mapa de sinais nativo (`OOO` sel 0x10, `FUN_004579f4`) coleta cópias de sinais do Google (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), id de automação / boot, probes de `su` / emulador, hashes de bibliotecas e do app, hashes de bibliotecas carregadas e `em` do WASafe (condicionado por booleanos de config WAJ). Os valores não são interpretados; quais chaves chegam às requisições `/v2/*` é `unknown`. Atributos da requisição GPIA: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Criptografia nativa: mesma chave de servidor com pin e mesmo layout de 8.1; Curve25519 / XEdDSA via `libcurve25519.so` e mbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`); prekey ML-KEM-1024 por `KEMKeyPair.generateNative` (`0x2e6e0c`); máquinas de estado OPAQUE (`WESOpaqueClient*`) em `libwhatsapp.so` / `librust.so`. Não existe handshake Noise de registro nativo para as chamadas REST. Achados das bibliotecas: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Superfície de pré-registro

### 14.1 Superfícies e deep links
| Superfície | Executa quando / rede | Handle | Tier |
|---------|----------------------|--------|------|
| Parse do install-referrer | primeira execução após a instalação pelo Play; nenhuma | `X/JyD` (Business `X/GtI`) | found |
| Deep links para o registro | link de navegador / SMS / Instagram; nenhuma até `/v2/exist` | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / privacidade | estado 0; nenhuma ao aceitar (`tos_version` adicionado às requisições posteriores) | `EULA`, `X/Nlw` | found |
| Entrada e validação do telefone | estado 1; `/v2/exist` após a validação | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| AB props pré-chatd | em torno do exist, diariamente; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Preview de convite de grupo | link de convite em instalação nova; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Consentimento / idade | exist ou code retorna estado de consentimento; `/v2/consent` + ops MEX de idade | bridge `A06/A09/A0V`, `dobverification/*` | found |
| Fallback de rede | falha de HTTP / conexão; hosts de fronting, `g-fallback`, proxy do usuário | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep links (`found`): alias de App Links `com.whatsapp.VerifyOtpDeepLink` para `https://v.whatsapp.com` e `https://b.whatsapp.com` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (código de 6 dígitos ▶ pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (query `sc`, 10 alfanuméricos ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (query `ubc`, 6 dígitos ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); links de configuração de proxy, código de chat-transfer, code-linking e atribuição de download. Chaves do install-referrer incluem `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (backup token), chaves de claim de username. Outros filtros: `WhatsAppVpcEntryActivity` (consentimento parental), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; receivers de re-engajamento `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Detalhe: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Detecção e validação de país: `res/raw/countries.tsv` (243 linhas x 24 colunas; código ISO, código de chamada, lista de MCC, comprimentos permitidos, prefixos de tronco, grupos de formato, coluna de região de ToS `row` / `eu` usada pela decisão do advertising-id); validadores `X/JRK.A00(cc, number)` (Business `X/GOM`) com uma cópia da libphonenumber dentro do DEX; país default a partir do SIM; diálogo de confirmação do número antes de `/v2/exist` (`found`). EULA: links de privacidade / termos, texto por região, checagem de relógio (`EULA/clock-wrong`). Change number: `ChangeNumberOverview` ▶ `ChangeNumber`, `old_phone_number` nas chamadas posteriores, telas de notificar contatos, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, stanza de notificação unknown). Excluir conta: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; formato da resposta unknown), estado de cold start 6. Esqueci o PIN: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, espera de `wipe_wait`, reset em `/v2/security` com `wipe_token`. Expiração do build: `Roadblocks/regularExpirationDate` estático (`X/0A7`) 2027-02-01 consumer, `software_forced_expiration` enviado pelo servidor sobrescreve; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 Operações `w:mex` em torno do registro (doc_ids como no research archive)

Queries persistidas Pando via `WaMexCallBuilder`; schema `whatsapp-android-mex` (operações www: `whatsapp-android-www`); os doc_ids são os valores do catálogo Android para a 2.27.2.2 (`found`, conferidos com o catálogo da 2.26.49.6). Variáveis marcadas "(source)" vêm somente do código-fonte de um cliente de terceiros; campos aninhados da resposta são `unknown`; nada é `tested`. As mutations mantiveram o doc_id dos valores antigos da fonte até a 2.27.2.2; as queries rotacionaram. Catálogo completo e histórico de rotação: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Operação | doc_id (2.27.2.2) | Variáveis / raiz da resposta | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | nenhuma; `xwa2_has_password` (valor da fonte `25379221318423478` obsoleto) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | nenhuma; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 de uma string local), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | nenhuma; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (valores antigos da fonte obsoletos) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (mais `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); call site `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (nomes legados ausentes do smali: inferred) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; nenhuma (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | unknown (somente o último tem call site) | found (1 de 3) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | nenhuma (campos de elegibilidade NTA) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | nenhuma / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (família de token ACS) | found |
| `WWWTriggerAcountRecovery` (a grafia é do WhatsApp) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) seção 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; call site `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown; novo na 2.27.2.2 (ausente do catálogo da 49.6), string smali em `X/5OF`; relação com o registro inferida pelo nome | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | unknown | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | código de convite do referrer | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + telemetria do slot de sim (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lids); `platform`, `release_channel`, `url`; nenhuma (sem referência de classes de registro) | found |

Ids somente da fonte de terceiros (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`) não aparecem em nenhum catálogo first-party nem na 2.27.2.2; a mesma fonte fixa outros ids para `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` que não os valores Android `29166244983007672`, `29369474772663779`, `29124469490552615` (um terceiro valor distinto por build, portanto a explicação "WA Web vs Android" não tem suporte). `CreateEnforcementAppeal` e operações de contatos (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Mudanças em relação à 2.26.36.1 / 2.26.49.6
| # | Delta | Direção | Tier |
|---|-------|-----------|------|
| 1 | 16 paths `/v2/*` + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` ausentes (também na 49.6); confirmação de account-defence via `/v2/device_logout_send` / `_fetch`; `reg_onboard_abprop` é o pré-fetch de AB (estava mapeado errado); `/v2/wfs` e `/v2/invite_preview` presentes (`invite_preview` adicionado na 49.6) | corrigido | found |
| 2 | Corpo `ENC=` (+ `&H=` + `Authorization`); mapa de política por endpoint `NJz` / `NfT`; cliente de retry em Kotlin com estratégias de fronting e backoff quadrático (a 36.1 dizia "exponencial") | nova documentação | found |
| 3 | Key bundle em toda requisição da bridge exceto `pre_pn_client_log` (36.1: somente register); `e_pq_last_resort_{id,val,sig}` somente quando os três estão presentes (adicionado na 49.6); `e_keytype` `{5}` relido | corrigido | found |
| 4 | Entrada de senha do `token` = nome do pacote + resource embutido (36.1: somente o resource) | corrigido | found |
| 5 | `expid` = `perf_device_id` persistido (36.1: aleatório por requisição); `fdid` = UUID aleatório `phoneid_id`; `fid` = `phoneyid_id\|ts` | corrigido | found |
| 6 | `type` da resposta: `new` / `existing`; `login` no lugar de `new_jid`; status `verified` somente no parser nativo | corrigido | found |
| 8 | Novos params desde a baseline: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, bloco de telemetria de SIM / dispositivo, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | novo | found |
| 9 | Pacote de UI reestruturado em `app/`, `verification/`, `core/`, `ui/task/` (`com.whatsapp.registration.ui.task`, nomes simples; 36.1: `p152ui/task`); novos `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, classes de upsell de passkey / senha / QP | estrutural | found |
| 10 | A escolha do método é conduzida pelo servidor (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); 15+ tokens vs sms / voice / flash / wa_old | expandido | found |
| 11 | Letras da bridge reordenadas vs 36.1; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` ausentes | tabela obsoleta da 36.1 | found |
| 12 | Ciclo de vida do LID (`RegistrationManager/lid-lifecycle/*`): `login` e `lid` ambos exigidos após o register; o username do chatd pode ser o LID | novo | found |
| 13 | Tabela de 12 padrões Noise inalterada; prologue `57 41 06 03` lido em `X/1jx.A04` (fontes anteriores do research archive divergiam entre `[5,2]` e `[5,3]`); header de edge `45 44 00 01` | esclarecido | found |
| 15 | Nova op `w:mex` `GetAccountEmailStateQuery`; dos doc_ids da área de registro, apenas `SuggestedContactsV2` rotacionou de novo | novo | found |
| 16 | Business 2.27.2.2 lido quanto a bridge, key bundle, strings de push e comportamento (seção 12); expiração estática do build 2027-02-01 | novo | found |

Hosts inalterados (`v.whatsapp.net`); árvores anteriores 2.20 / 2.23 continham URLs XOR completas de 4 endpoints, 2.24+ base + paths relativos, 2.25 adicionou `rupload.facebook.com` (histórico). Contagem de classes do pacote de registro: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Mapa de ids de classe entre builds (por handle): tabela de endpoints `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); helper do key bundle `X/NrP` / `X/LVl` / `C40430HnC`; tabela Noise `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); tabela de URLs `X/0qC` (`X/0pz`); mapa de DNS `X/WCo`; token `X/NVz` (`X/Ftd`); expiração `X/0A7` (`X/09v`). Histórico de versões entre builds: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Unknowns e questões em aberto
| # | Item | Por que é unknown |
|---|------|-------------|
| U1 | Comportamento do servidor de cada endpoint: params obrigatórios vs opcionais, efeito da omissão, semântica de status / reason além das strings do cliente, valores de rate limit, escadas de espera, caps; uso no servidor de `H`, `Authorization`, `token`, `gpia`, `cert`, key bundle, campos de telemetria; aceitação do fallback de query em claro após uma exceção de ENC | nada enviado, sem captura |
| U2 | Valores em produção e defaults dos ids de AB / config `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` (portanto se Kotlin ou WAMSYS é o default de produção, e a assinatura `H` / algoritmo de chave em runtime); nomes dos ids de AB 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644; se `0x63dd` é uma flag ou duas | servido em runtime / sem entrada de catálogo |
| U3 | Se o Tigon impõe o conjunto de pins no POST de registro; se o POST resolve `v.whatsapp.net` por `X/1TI` + IPs de fallback de `X/WCo`; timeout de requisição do Tigon; se `WAUserAgentInterceptor` reescreve o UA; comportamento de header duplicado; política de retry nativa do WAMSYS | stack nativa, não decodificada |
| U4 | Segunda flag que seleciona `/v2/security` vs verificação via register (além da AB `0x6667`); nomes dos pares adicionados por `O52.A0n` (challenge) e `O52.A0s` (segundo fator) | argumentos não rastreados |
| U5 | Chaves do mapa de extras nativo (`jvidispatchOOO` sel 0x10) e quais chegam a `/v2/*`; seletores 7 / 0xa; alcançabilidade dos somente nativos `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, hosts `reg-e2ee*` | despacho por `RegisterNatives`, sem loader no dump |
| U6 | Layout da saída de `WAJIntegrityCreateEncryptedStringUsingKey`; nomes sondados por `libwasafe.so`; códigos de status `0x564d01..0a`; transformação de token `gpia` em param; AAD da chamada AES-GCM nativa; entropia da geração de chaves ML-KEM no JNI; serialização do `e_pq_last_resort_val` assinado | ofuscado / não lido |
| U7 | Cifra do envelope de senha `O52.A0L`, do armazenamento do PIN 2FA (`18c.A02`); classe de origem de `foa_backup_token`; formato de `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid`; estrutura de blob de `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | leituras parciais, opaco ou definido pela UI |
| U8 | Nomes de estado de 6 (setter), 16, 27, 28, 30, 35, 48; setters de 55; ramo status-2 de `Mxp.A4r`; mapeamento de reason para exist status 23 vs 25; semântica de `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type`; ordenação de `second_factor_methods`; como `reset_method` é escolhido | sem evidência inequívoca, ints / arrays sem rótulo |
| U9 | Se o IQ `verify_pn` está ativo em produção (gate `useEmailPNOtpIq`); formato do `SetAuthkeyIq`; stanza de notificação do change-number; resposta do `remove` do delete-account; formato exato da URL de links `wsu` / download | gate não resolvido, não extraído |
| U10 | Se `/v2/acverify*` eram as mesmas chamadas sob outros nomes; `possible_migration` (não é string exata na 2.27.2.2); `RegAccountTransferRequestCodeMutation` (não encontrada); papel de `/v2/invite_preview` além do preview; se o proxy do usuário se aplica ao HTTP de `/v2/*`; se existe algum caminho de relay de registro | sem Java mais antigo, apenas ausência |
| U11 | Significado de `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`; expansões de "PAA" e "UNKU"; mecânica do silent-auth (TS.43, cellular binding, timeouts); limite de reinício do SMS Retriever; limite de poll do account-transfer; se a 2.27.2.2 adicionou um método além de 7.1; se os campos push `enc_*` envolvem o OTP | apenas literais / não relido |
| U12 | Código do flash = dígitos finais do número chamador e seu comprimento; o que `type=1` (`WA_TWO_FA_CONTACT_POINT`, remove `cc` / `in` de code e register) endereça; variáveis, resposta e relação com o registro de `GetAccountEmailStateQuery`; variáveis e campos aninhados da resposta de todas as operações mex (tipadas por Argo) | apenas estrutura / não extraído |
| U13 | Comportamento do servidor para o Business e diferenças de `ClientPayload`; comportamento WCR nativo da `libwhatsapp.so` em um build Android atual; layout do Signal DB primário na 2.27.2.2 | apenas diff estático |


Conflitos residuais entre arquivos de ângulo do research archive, resolvidos: default do alias de atestação (o mapa de defaults da config e o builder de alias dinâmico guardam valores diferentes, ver 8.2); origem de `fdid` (UUID aleatório, `X/1d3`); prologue do Noise (encontrado em `X/1jx.A04`); `_gp` (ausente em Java, presente na tabela de strings nativa); `0x60bb` (config bool que alimenta `O52.A0h` junto com `0x60ba`); os timeouts do silent-auth reutilizam as constantes do Tigon `0x3a98` / `0x7530` (papel de `0x1388` unknown). Uma comparação com captura ao vivo do layout de ENC, do cronograma Noise e do `token` seria necessária para qualquer upgrade para `tested`.

---

## 17. Notas e limites

Somente análise estática. Nenhum tráfego foi capturado ou interceptado; detalhes de serialização das requisições, limiares do servidor e comportamento de sucesso não são observados. Este relatório descreve o formato do protocolo de registro para documentação e defesa. Não contém nenhum procedimento para evitar verificação, rate limits, bans ou atestação e omite por design as constantes da receita de `token`, material de chave, chaves públicas do servidor, aliases do keystore e credenciais. As checagens próprias da 2.27.2.2 cobrem a tabela de endpoints, key bundle, 46 strings de reason, chaves de resposta por parser da bridge, strings de push, dumps nativos, presença do Business e doc_ids mex; todo o resto carrega a tag de versão mais antiga.

Distinções importantes:

| Não confundir | Com | Diferença |
|----------------|------|------------|
| Este relatório (HTTPS `/v2/*`) | pareamento de companion | dispositivos companion conectam ao chatd com JID nulo e dados de pareamento; sem OTP |
| Registro `/v2/*` | operações de conta `w:mex` | transporte e ids diferentes; o conjunto mex é gerenciamento de conta em torno do registro |
| `login` / `lid` nas respostas | campos `ent_*` | `login` é o JID do número de telefone; `ent_access_token` / `ent_canonical_fbid` pertencem ao usuário canônico da Meta |
| `security_code` (PIN do registration lock) | `code` (OTP) | ambos são enviados a `/v2/register`; o PIN é a segunda rodada |
| Param de requisição `token` | `gpia` | `token` é uma prova de build; `gpia` é um token do Play Integrity com gate na AB `0xea9` |
| `H` + `Authorization` | `token` | assinatura de requisição e cadeia com respaldo de hardware vs HMAC por build |
| Confirmação de dispositivo de account-defence | recuperação de conta (`WWWTriggerAcountRecovery`) | a primeira move um número para um novo telefone, a segunda recria as credenciais canônicas da Meta |
| `authkey` | `e_ident` | `authkey` é a chave estática Noise do chatd, `e_ident` a chave de identidade Signal |
| Strings somente nativas `/v2/captcha_verify`, `/3p/interop_*` | a tabela Java de 16 paths | presentes somente na tabela de strings nativa cifrada; alcançabilidade unknown |
