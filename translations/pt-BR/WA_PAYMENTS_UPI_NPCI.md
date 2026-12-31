<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp Payments: UPI, regras de OTP da NPCI e Common Library — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** conjunto de assets da NPCI Common Library (CL) (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), os templates de campos em fragmentos base64 e sua decodificação, o construtor de `salt` hard-coded, enumerações de `credType` e códigos de erro da CL, formatos dos blocos de credencial/challenge, o conjunto de regras de leitura automática de OTP (`npci_otp_rules.json`, as duas gerações) e seus consumidores, evolução por versão (2.26.34.4 → 2.26.49.6 → 2.27.2.2), conteúdo do build Business

---

## 1. Visão geral

A entrada do PIN UPI da Índia e o tratamento das credenciais bancárias são delegados a uma biblioteca embutida de propriedade da NPCI em `org.npci.upi.security.*` (a "CL"). Este relatório cobre os **assets de dados** da CL e os **formatos de bloco de credencial/OTP** que a CL consome e produz. A funcionalidade mais ampla de pagamentos (mensagens proto, rails, operações GraphQL, arquitetura AIDL, criptografia de device-binding, flags) está em `WA_PAYMENTS.md` (seções 3, 6, 10); este relatório acrescenta apenas o que aquele não tem e não o repete. Os doc_ids GraphQL das operações `Upi*` estão em `WA_GRAPHQL_MEX_IDS.md`.

| Peça | Onde (2.27.2.2) | Função | Nível |
|---|---|---|---|
| Templates de campos | `assets/version.properties` (14 chaves), `assets/version_cl_1.5.properties` (10 chaves) | fragmentos base64 de templates de mensagem `{[field]\|[field]\|...}` | `found` (decodificação), lógica de seleção `unknown` |
| Validação de entrada | `assets/validation.properties` | 3 regexes ativas + taxonomia mais rica comentada | `found` |
| Bundle de strings | `assets/cl-messages_en_us.properties` (2083 B) | 7 rótulos payinfo, 3 mensagens de validação, texto de erro `l05`–`l32` | `found` |
| Stubs vazios | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 chaves vazias) | placeholders | `found` |
| Regras de OTP | `assets/npci/npci_otp_rules.json` (636 B, 7 regras) | conjunto de regex de remetente/gatilho/OTP de SMS | `found` |
| Geração legada | `assets/cl18/*` (cópias mais antigas de tudo acima + arquivo de OTP com 5 regras) | geração mais antiga da CL, espelho do consumidor `com.whatsapp.npci.cl18.*` | `found` |
| Loader | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | lê `cl-app`, `validation`, `version` `.properties`, `cl-messages_` + locale | `found` |
| Construtor de salt | `...pinactivitycomponent.o0000O00` | une os campos de pagamento com `\|` a partir do JSON do bundle `salt` | `found` (estrutura) |
| Construtor de challenge | `...pinactivitycomponent.o000000O` | blobs com prefixo `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` | `found` (prefixos) |
| UI de PIN/OTP | `...pinactivitycomponent.GetCredential` | monta o JSON de credencial, faz cache do tipo de OTP | `found` |
| Consumidor de OTP | `...pinactivitycomponent.o000O0O0` | aplica as regras de OTP | `found` |

Os ids de classes obfuscadas são da 2.27.2.2, salvo indicação. A evidência do research archive de builds mais antigos está marcada (assets brutos da 2.26.34.4, re-verificação da 2.26.49.6). Toda a análise é estática (leitura de assets, strings smali); nada foi capturado na rede nem executado. Se o fluxo de pagamento usa em runtime a geração de nível superior ou a `cl18` é `unknown`.

---

## 2. Inventário de assets por build

### 2.1 Consumer 2.27.2.2 (`found`)

| Arquivo | Nível superior | `cl18/` | Notas |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | vazio |
| `cl-util.properties` | 11 B (chaves `1`–`4`, valores vazios) | 14 B | sem conteúdo |
| `validation.properties` | 570 B | 585 B (CRLF) | ambos idênticos em conteúdo à cópia de pesquisa da 2.26.34.4 (diff sem CR vazio) |
| `version.properties` | 1014 B, **14 chaves** | 624 B, 10 chaves | chaves 1–10 idênticas entre as gerações (`cl18` não tem newline final); chaves 11–14 só no nível superior |
| `version_cl_1.5.properties` | 577 B, 10 chaves | ausente | difere de `version.properties` apenas na chave `4` |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | só a linha `l30` difere (6 vs 15 valores de `credType`) |
| `npci/npci_otp_rules.json` | 636 B, 7 regras | 490 B, 5 regras | seção 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Verificação | Resultado |
|---|---|
| Assets da CL em `assets/` | somente `version_cl_1.5.properties` (idêntico byte a byte ao arquivo do consumer) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | ausentes |
| Referência smali a `org/npci` | nenhuma |
| Estado do Business 2.26.49.6 | não verificado (`unknown`) |

O Business, portanto, não carrega runtime da CL neste build; seu código UPI da Índia é o pacote separado `payments.indiaupi.smb.*` (ver `WA_PAYMENTS.md` seção 3).

---

## 3. `version.properties`: templates de fragmentos

### 3.1 Cabeçalho (`found`, 2.26.34.4 e 2.27.2.2 idênticos)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

As duas linhas `1.0=` comentadas descrevem uma ordem de campos mais antiga (`commonLibraryVersion`, `componentMessage`, `randomNumber`) que não corresponde mais ao payload codificado; a nota "Changed Number 4" é consistente com o payload ter sido editado depois que os comentários foram escritos (`inferred`). A expansão "Common Library" é `inferred` a partir do literal `[commonLibraryVersion]` e da nomenclatura `CLRemoteService`/`cl-`; nenhuma string a escreve por extenso.

### 3.2 Chaves 1–10: fatias por offset de uma única string base64 (`found`, reproduzido na 2.27.2.2)

As chaves 1–10 não são pedaços sequenciais. Cada uma é uma substring exata do base64 do template abaixo, nos offsets indicados (10 de 10 conferem, verificado com um script contra o arquivo da 2.27.2.2; os mesmos offsets da decodificação de pesquisa da 2.26.34.4):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Chave | Offset no base64 | Decodificação isolada (pesquisa 2.26.34.4) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | UTF-8 inválido |
| 3 | 33 | UTF-8 inválido |
| 4 | 85 | UTF-8 inválido (cauda `...[deviceId]\|[credType]}`) |
| 5 | 39 | erro de comprimento |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | erro de comprimento |
| 9 | 49 | erro de comprimento |
| 10 | 5 | erro de comprimento |

Concatenar as chaves 1→10 não reconstrói a string (texto limpo intercalado com binário, resultado negativo `found`). Quais fatias são escolhidas em runtime, e em que ordem, é `unknown`: o loader `OooOOOO` foi lido apenas até a chamada `Properties.getProperty`, o consumidor dos fragmentos não foi rastreado.

### 3.3 Chaves 11–14 (`found`)

| Chave | Conteúdo | Estado da decodificação |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | fatia do template da variante eRupee, offset 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | fatia do mesmo template, offset 118 (começa onde a chave 11 termina) |
| 13 | base64 completo, com padding | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | base64 completo, sem padding | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

As chaves 11 + 12 unidas (com um caractere inicial fictício para alcançar um limite de 4 caracteres) decodificam para `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). São fatias do template de 8 campos com `[eRupeeWalletAddress]` inserido antes de `[credType]`, com offsets que correspondem a `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` como template completo; só a cauda é decodificada diretamente).

### 3.4 `version_cl_1.5.properties` (`found`)

Mesmo cabeçalho e chaves de `version.properties`, exceto que a chave `4` é mais curta (`mVyXXxbZGV2aWNlSWRdfQ==`). Os dez fragmentos correspondem a substrings do template **sem** `[credType]` nos mesmos offsets:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

O nome do arquivo embute a versão `1.5` da CL; o nome do diretório `cl18` sugere CL 1.8 (`inferred`; o prefixo de challenge `2.3-v1.8` na seção 7.2 corrobora). Se `version_cl_1.5` é fallback, alvo de rollback ou peso morto é `unknown`. É o único asset da CL que o Business inclui.

### 3.5 Vocabulário de campos

| Campo | No template de 8 campos | Na chave 13 | Na chave 14 | No construtor de salt `o0000O00` (seção 4) |
|---|---|---|---|---|
| `txnAmount` | sim | sim | sim | sim |
| `txnId` | sim | sim | sim | não (passado como argumento, `inferred`) |
| `payerAddr` / `payeeAddr` | sim | sim | sim | sim |
| `appId`, `mobileNumber`, `deviceId` | sim | sim | sim | sim |
| `credType` | sim | sim | sim | não (argumento, `inferred`) |
| `txnTimestamp` | não | sim | sim | sim |
| `purposeCode`, `initiationMode` | não | sim | não | não |
| `eRupeeWalletAddress` | só chaves 11/12 | não | não | sim |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | não | não | não | sim |

---

## 4. Construtor de `salt` hard-coded (`o0000O00`, 2.27.2.2, estrutura found)

`o0000O00.OooO00o(Context, String, String, String)` lê o JSON do bundle `salt` (chaves listadas abaixo) e monta uma string unida por `|`. Lido do smali (sem decompilação), portanto o mapeamento registrador-campo é `inferred` pela ordem das instruções.

| Etapa | Detalhe |
|---|---|
| Campos lidos do JSON `salt` | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (strings, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (string) |
| Junção | `StringBuilder` com dois argumentos string primeiro (identidade não rastreada), depois cada campo não nulo seguido de `\|` |
| Ordem de append (inferida dos registradores) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (se não vazio), `bioAuthRef` |
| Cauda | `\|` final removido quando é o último caractere |
| `random` | lido mas não acrescentado neste caminho (`inferred`) |
| Handoff | resultado passado junto com os valores de app/trust para `o000oOoO.OooO00o(String,String,String,String)` |

Esta ordem hard-coded difere dos templates de `version.properties` (que começam com `txnAmount`). Como os templates e este construtor se relacionam (template selecionado pela versão da CL vs template não usado neste caminho) é `unknown`. Não equipare os templates dos assets com a ordem do salt na rede.

Um segundo caminho de JSON por credencial em `GetCredential` (`OooO00o` em torno do literal `{ "version": "1.0", "credType": "`) lê `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` com padrão `""` e separador `|` (strings `found`; ordem montada não rastreada).

---

## 5. `validation.properties` (`found`)

| Chave | Valor |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Taxonomia comentada (inativa) com `[min]`/`[max]` substituídos em runtime: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. O comentário do cabeçalho diz que o arquivo "is read by the component and the validation is imposed based on that" (`found`). O uso das variantes com limites em outro lugar em runtime é `unknown`. `cl18/validation.properties` (585 B, quebras de linha CRLF) é idêntico em conteúdo ao arquivo de 570 B do nível superior após remover CR (`found`, diff vazio).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Rótulos e mensagens de validação (`found`)

| Chave | Texto |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 Tabela de erros da CL `l05`–`l32` (`found`)

Códigos `L` referenciados em `o0000O00` (2.27.2.2, contagem de const-string): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, mais `L40`. `L05`, `L18`–`L23`, `L26` não são referenciados nessa classe (outras classes não foram pesquisadas, então o uso é `unknown`).

| Código | Mensagem | Referenciado em `o0000O00` |
|---|---|---|
| l05 | Technical Issue, please try after some time | não |
| l06 | Key Code has not been provided in input | sim |
| l07 | Error while parsing Key Code from input | sim |
| l08 | XML Payload has not been provided in input | sim |
| l09 | Error while parsing XML Payload from input | sim |
| l10 | Error while parsing Controls from input | sim |
| l11 | Error while parsing Configuration from input | sim |
| l12 | Salt has not been provided in input | sim |
| l13 | Error while parsing Salt from input | sim |
| l14 | Error while parsing Pay Info from input | sim |
| l15 | Error while parsing Locale from input | sim |
| l16 | Unknown error occurred | só o código (`L16`, sem chave de mensagem) |
| l17 | Trust has not been provided | sim |
| l18 | Mandatory salt values have not been provided | não |
| l19 | Error while parsing mandatory salt values | não |
| l20 | Trust is not valid | não |
| l21 | Need to initialize first | não |
| l22 | Valid SecurePinUrl missing from Cred Allowed | não |
| l23 | Invalid response received from issuer bank for ATM Pin | não |
| l24 | CredType is missing | sim |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | sim |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | não |
| l27 | CredType and TransactionId should be an array | sim |
| l28 | TransactionId count is not same as CredType | sim |
| l29 | TransactionId can not be same | sim |
| l30 | Invalid cred type. Supported-[...] (seção 6.3) | sim |
| l31 | Transaction Id is missing | sim |
| l32 | Invalid Controls combo received. | sim |
| `L40` | `Lite or Biometric key not found` (literal no código, **sem** chave no bundle) | sim (novo vs bundle da 2.26.34.4) |

Condições de disparo vistas no mesmo método (`inferred` a partir de verificações `String.contains`, fluxo de controle não decompilado): `L32` dispara quando a string de controls contém `AADHAAR` e `ATMPIN`; `L40` dispara quando contém `BIOAUTH`, `ARQC` ou `IDENTITY` e nenhuma chave `NPCI-LITE` está presente. Os demais gatilhos (o que dispara `L25`, `L28` etc.) não foram rastreados.

### 6.3 Valores de `credType` por geração (`found`)

| `credType` | Bundle `cl18` (6 valores) | Bundle de nível superior (15 valores) |
|---|---|---|
| `setMpin` | sim | sim |
| `changeMpin` | não | sim |
| `pay` | sim | sim |
| `collect` | sim | sim |
| `reqBalChk` | sim | sim |
| `reqBalEnq` | sim | sim |
| `mandate` | não | sim |
| `binding` | sim | sim |
| `kyc` | não | sim |
| `setTpin` | não | sim |
| `changeTpin` | não | sim |
| `logs` | não | sim |
| `clsync` | não | sim |
| `walletsync` | não | sim |
| `mandateUpiLite` | não | sim |

Regras de combinação de `l25`/`l26` (texto de mensagem `found`): `pay` ou `collect` deve vir acompanhado de `reqBalChk`; `credType` e `TransactionId` são arrays de mesmo comprimento com ids de transação distintos (`l27`–`l29`). O código de enforcement não foi rastreado. Os novos valores mapeiam para funcionalidades documentadas em outro lugar: `mandate` (mandatos UPI), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, ver `WA_PAYMENTS.md` seção 4), `walletsync` e o campo de template eRupee (rail CBDC, service type `ERUPEE`, seção 7.2). O mapeamento de `credType` para operações GraphQL específicas não está estabelecido (`unknown`).

---

## 7. Blocos de credencial e challenge como encontrados

### 7.1 Bundle de entrada para `GetCredential` (`found`, mesmas chaves nas duas gerações)

| Chave do bundle | Conteúdo |
|---|---|
| `keyCode` | key code da NPCI (erro `l06`/`l07` se ausente/não parseável) |
| `keyXmlPayload` | payload XML da chave pública da NPCI (`l08`/`l09`) |
| `controls` | JSON de controle de credencial (`l10`; combos verificados, `L32`/`L40`) |
| `configuration` | config de UI/comportamento (`l11`) |
| `salt` | JSON de campos de pagamento da seção 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | campos de exibição para as strings `payinfo.*.label` (`l14`) |
| `trust` | token de trust (`l17`/`l20`) |
| `languagePref` | locale (também pref `org.npci.upi.language.pref`; `l15`) |

Os papéis de `keyCode`/`keyXmlPayload`/`trust` seguem o vocabulário da NPCI e o texto dos erros; os payloads não foram inspecionados (`inferred`).

### 7.2 Prefixos de strings de challenge/credencial em `o000000O` (2.27.2.2, literais `found`)

| Prefixo literal | Literal de serviço/modo próximo | Significado (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | challenge/credencial padrão da CL UPI, tag de protocolo |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | variante UPI Lite |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | variante de token (nomenclatura CL 1.9) |
| (sem literal de prefixo) | `NPCI-ERUPEE` | service type eRupee, tipos `UPI`/`ERUPEE` de `CLServices` conforme `WA_PAYMENTS.md` seção 6.4 |

`o000000O` também contém os nomes de campo JSON `txnId` e `credential` e a regex `\{([^}]*)\}`. A geração legada carrega a tag simples `2.3-v1.8|` (`X.UbX.getChallenge`, `X.VMx`, ver `WA_PAYMENTS.md` seção 6.4). As etapas de cifra/assinatura por trás de cada prefixo não foram re-rastreadas aqui (criptografia de device-binding: `WA_PAYMENTS.md` seção 6.2).

### 7.3 JSON por credencial e de chave de dispositivo (`GetCredential`, literais `found`)

Template de string do bloco de chave de dispositivo (montado a partir de literais em `GetCredential.OooO00o(String,String,String)`, resultado convertido por um helper base64 `X.ClE.A1B`):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Campo | Valor | Nível |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (uma chave EC P-256, não a chave RSA-2048 de device-binding de `WA_PAYMENTS.md` 6.2) | literal `found`; o que `keyValue` carrega é `inferred` (chave pública, base64) |
| `ki`, `timestamp` | strings do chamador | slots `found`, semântica `inferred` |

Um segundo literal `{ "version": "1.0", "credType": "` ocorre ~1000 linhas depois na mesma classe (montagem de credencial com os campos de salt da seção 4); não foi lido até o fim (formato completo `unknown`).

Outros literais na mesma activity (`found`): campos de entrada de controle `type`, `subtype`, `dLength`; valores de `subtype` `MPIN` (com `setMpin`) e `NMPIN` (com `changeMpin`) aparecem junto às strings de cred-type (associação `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; chaves de config de reenvio de OTP `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (colocado no JSON de controls em `o0000O00`).

---

## 8. Regras de leitura automática de OTP da NPCI

### 8.1 Dois arquivos, um schema (`found`)

Schema por regra: `sender` (array de regex), `message` (regex/substring de gatilho), `otp` (regex). Toda regra nos dois arquivos tem `sender: ["[a-zA-Z]+"]` e `otp: "\\d{6}"`; só `message` difere. Nenhum número de telefone, nome de banco ou short-code aparece em nenhum dos arquivos.

| # | Gatilho `message` | `cl18/` (490 B, 5 regras) | Nível superior (636 B, 7 regras) | Ordem no nível superior |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | sim (posição 5) | sim | 1 |
| 2 | `is your OTP` | sim (1) | sim | 2 |
| 3 | `OTP is` | sim (2) | sim | 3 |
| 4 | `OTP for UPI` | não | sim (novo até a 2.26.49.6) | 4 |
| 5 | `UPI PIN` | não | sim (novo até a 2.26.49.6) | 5 |
| 6 | `one time password is` | sim (3) | sim | 6 |
| 7 | `is your one time password` | sim (4) | sim | 7 |

O arquivo da 2.26.34.4 (5 regras) é igual à cópia `cl18` (`found`, research archive). O asset ficou inalterado da 2.26.49.6 para a 2.27.2.2. As regras 1 e 4–5 são as únicas com forma de regex explícita (curingas `.*` na regra 1); as demais são substrings literais que também são regexes válidas.

### 8.2 Consumidores (`found`)

| Aspecto | Legado `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | Novo `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Caminho do asset | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` passado a `o0000Ooo.OooO00o(String, Context)`, que antepõe `"npci/"` e chama `AssetManager.open` |
| Chaves de regra lidas | `sender`, `message`, `otp`, `\d{` | apenas `sender`, `message` (sem literal `"otp"` na classe) |
| Extração de OTP | regex `otp` da regra (`\d{6}`); um comprimento `i` fornecido pelo chamador monta `\d{` + `i` + `}` no lugar (fechamento do builder inferido da leitura da 2.26.34.4) | `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b` hard-coded, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Match de remetente/mensagem | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | igual, via `X.UZI.A1T(regex, input)` |
| Classificação | corpo contém `Aadhaar`/`AADHAAR` → pref `otp_type_aadhaar`, senão `otp_type_bank` | mesmas chaves; também referenciadas em `GetCredential`, `o000OO00$OooO0OO` e no legado `s` |

Consequência comportamental (`found`): no novo consumidor o arquivo de regras só controla **se** um SMS casa; a flexibilidade de contagem de dígitos (4/6/8/10/12) vem do código, então o `\d{6}` dos arquivos é dado morto ali. A nota anterior da 2.26.49.6 escreveu o separador da alternância como `/`; o literal da 2.27.2.2 usa `|` (deslize de transcrição na nota antiga, não mudança de build).

As regras são puramente conveniência de leitura automática: o OTP é emitido pelo banco/NPCI, apenas extraído no cliente e armazenado em cache em SharedPreferences para a UI de PIN/registro. Nada aqui gera ou valida um OTP (`found` para o caminho de extração; validação no servidor pelo banco é `inferred`).

### 8.3 Manifest e gating

| Item | Estado | Nível |
|---|---|---|
| `android.permission.RECEIVE_SMS` | declarada (linha 156 do manifest) | `found` |
| `android.permission.READ_SMS` | ausente | `found` |
| Se `RECEIVE_SMS` alimenta o fluxo da NPCI, ou o OTP chega por outro mecanismo (p. ex. uma API de consentimento do usuário) | não rastreado | `unknown` |
| Qual bundle (nível superior ou `cl18`) é selecionado em runtime | não rastreado | `unknown` |

`GetCredential` também contém o caminho de resultado de OTP equivalente a `AQR`: literais `execute` do AIDL `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (binder cl18, mapeamento `inferred` em `WA_PAYMENTS.md` seção 6.4).

---

## 9. Evolução

| Item | 2.26.34.4 (pesquisa do research archive) | 2.26.49.6 (re-checagem do research archive) | 2.27.2.2 (esta checagem) |
|---|---|---|---|
| Chaves de `version.properties` | 10 | 14 (chaves 11–14 novas) | 14, inalterado |
| Valores de `credType` em `l30` | 6 | 15 | 15 (inalterado); `cl18` mantém 6 |
| Diretório `cl18/` | ausente (assets no nível superior) | presente, cópias legadas | presente, `cl18/version.properties` 624 B |
| Regras de OTP | 5 | 7 | 7 |
| Consumidor de OTP | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + legado `u` | `o000O0O0` em `smali_classes15`; legado `u`/`s` em `com.whatsapp.npci.cl18` dividido entre `smali_classes6/10/13/14/15` |
| Loader de properties | não localizado | `OooOOOO` (`smali_classes11`) | `OooOOOO` em `smali_classes15`; a lógica de locale e o prefixo `cl-messages_` estão em `OooOOOO`, a abertura de `cl-messages_en_us.properties` é uma constante fixa em `OooOo00`, tipada como exceção |
| Atestação de hardware (`setAttestationChallenge`) na nova geração | n/a | n/a | presente (`WA_PAYMENTS.md` seção 6.4) |
| Assets da CL no Business | não verificado | não verificado | somente `version_cl_1.5.properties` |

O split de dex em que uma classe fica muda a cada build; os ids de classe não são estáveis. Re-resolva por strings (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`) ao migrar para um novo build.

---

## 10. Armadilhas e distinções-chave

| Sintoma / confusão | Causa | Correção / nota |
|---|---|---|
| Ordem de template de `version.properties` assumida como a ordem do salt na rede | o construtor de salt `o0000O00` hard-coda uma ordem de campos diferente (seção 4) | tratar templates dos assets e o construtor separadamente; relação `unknown` |
| Suposição de OTP só de 6 dígitos | o consumidor legado usa `\d{6}` por padrão, o novo aceita 4/6/8/10/12 dígitos | usar a regex do novo consumidor para a 2.27.2.2 |
| "5 regras de OTP" citadas do tópico do research archive da 2.26.34.4 | o arquivo ativo tem 7 regras desde a 2.26.49.6; o arquivo de 5 regras é a cópia `cl18` | citar por geração |
| Supor que os templates `eRupeeWalletAddress`/`purposeCode` estão decodificados por completo | as chaves 11/12 só decodificam como cauda; 13/14 são completas | seção 3.3 |
| Tratar o JSON de chave de dispositivo `ECwithSPEC256r1` como a chave RSA de binding | caminhos de literais diferentes; o RSA-2048 `CN=NPCI_CERT` está nos chamadores de `X.UZJ.A0l` | `WA_PAYMENTS.md` seção 6.4 |
| Texto de erro da CL equiparado a códigos emitidos pela NPCI | os códigos `L` são strings internas da biblioteca; nenhum código cruza a fronteira AIDL além de booleanos (`WA_PAYMENTS.md` seção 12.4) | mensagem do lado WhatsApp a partir do booleano |
| Locale de `cl-messages` | o loader tenta `cl-messages_` + `Locale.getLanguage()`, fallback `en_US`; só `en_us` é distribuído (`found`) | outros locales `unknown` |

---

## 11. Notas / limites

- Somente estático: leitura de assets das árvores apktool do consumer 2.27.2.2 e do Business, leitura de const-string/fluxo de controle em smali. Sem decompilação das classes da CL além do citado, sem captura de tráfego, sem execução em runtime. Nada aqui é `tested`.
- Re-verificado contra a 2.27.2.2 nesta passada: tamanhos de assets e contagens de chaves, offsets dos fragmentos (script), decodificação das chaves 11–14, diff do bundle `l` entre gerações, arquivos de regras de OTP, presença de strings do loader/consumidor, construtor de salt `o0000O00`, prefixos de `o000000O`, literais JSON de `GetCredential`, conjunto de assets do Business.
- Não re-verificado (tomado do research archive): cópias brutas de assets da 2.26.34.4 e os ids e localizações de classes por versão da 2.26.34.4/2.26.49.6; lista de métodos de `CLRemoteService` e a criptografia de device-binding (ver `WA_PAYMENTS.md`); comportamento de `C0315u` na 2.26.34.4.
- As strings de autoria no cabeçalho do asset ("Created By - ...") são comentários literais do código-fonte e não trazem mais evidência.
- Nenhuma chave, token, número de telefone ou dado de conta é citado; os valores de `keyCode`/`keyXmlPayload`/`trust` não foram lidos.

| Desconhecido / não verificado | Por quê |
|---|---|
| Como os fragmentos de `version.properties` são selecionados/ordenados em runtime | consumidor não rastreado |
| Relação entre os templates dos assets e a ordem de salt hard-coded de `o0000O00` | não rastreado |
| Qual geração da CL (nível superior vs `cl18`) o fluxo de pagamento usa | não rastreado |
| Qual arquivo de regras de OTP é lido em runtime | não rastreado |
| Se `RECEIVE_SMS` (não `READ_SMS`) alimenta o fluxo de OTP | não rastreado |
| Uso de `L05`, `L18`–`L23`, `L26` e o que dispara `L25`/`L28`/`L29` | só `o0000O00` pesquisado |
| Formato completo do JSON de credencial além do bloco de chave de dispositivo | segundo literal `credType` não lido até o fim |
| Template base64 completo para as chaves 11/12 (cabeça não decodificada) | só uma fatia da cauda decodifica |
| Mapeamento `credType` para operação GraphQL | nenhum mapeamento evidenciado |
| Estado dos assets da CL no Business 2.26.49.6 | nenhuma árvore Business 2.26.49.6 verificada |
| Se o escopo UPI é explícito | nenhum literal "UPI" nas properties; o escopo se apoia no vocabulário (`inferred`) |
