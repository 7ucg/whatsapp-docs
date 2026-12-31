<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp APK Signing and Release Channel — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** esquemas de assinatura de APK (v1, v2, v3, v3.1, v4), número de signatários e linhagem de certificados v3 com fingerprints públicos, Google Play source stamp, paridade consumer vs Business, split APKs, histórico por build, as demais assinaturas no pacote (JWTs de code-transparency, permissões de nível `signature`, autoverificação do cliente), constantes de canal de release do build beta, mecânica de expiração de build compilada e controlada pelo servidor, caminhos de opt-in beta/testes

---

## 1. Visão geral

Duas coisas diferentes são cobertas, ambas sobre "de onde vem este build e quanto tempo ele vive":

| Tópico | O que é | Seção |
|---|---|---|
| Assinatura do APK | Assinatura de pacote Android (v1 JAR + v2 + v3 + v3.1 + Google Play source stamp). Prova que os arquivos são os artefatos não modificados distribuídos pelo Play da identidade de assinatura do WhatsApp | 2-6 |
| Outras assinaturas no APK | JWTs de code-transparency (outra chave), permissões de nível `signature`, a autoverificação de certificado do próprio cliente | 7 |
| Canal de release | Constantes do flavour "Beta" em tempo de compilação do build 2.27.2.2, rótulos de telemetria | 8 |
| Expiração do build | Data de expiração compilada mais override forçado pelo servidor (Roadblocks) | 9 |
| Caminhos de entrega beta | Opt-in Meta Oxygen, link de opt-out dos testes do Google Play | 10 |

Alvos: consumer `com.whatsapp` e Business `com.whatsapp.w4b`, ambos `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, `apktool.yml` + manifest das duas árvores).

Fatos principais (`found`, reexecutado com `apksigner` build-tools 36.0.0 no `base.apk` extraído e em todos os split APKs dos dois apps para este relatório):

| Fato | Valor |
|---|---|
| Esquemas verificados | v1, v2, v3, v3.1 = true; v4 = false (sem `.idsig` separado, esperado) |
| Source stamp | verificado, assinado por `CN=Android, OU=Android, O=Google Inc.` |
| Número de signatários do `apksigner` | 1 (uma linhagem de proof-of-rotation v3 com dois certificados) |
| Signatário atual (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Signatário legado (SDK 24-32 e v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer vs Business | Linhagem de signatários idêntica e certificado de source stamp idêntico |
| Expiração compilada | 2027-02-01 06:05:08 UTC (consumer), 47 dias após o horário de build compilado |
| Rótulo do canal | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

Relatórios relacionados: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 autoverificação de assinatura do lado do cliente, origem da instalação), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 ids re-resolvidos), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 programa beta e expiração, mesmos fatos de expiração em forma de catálogo de features), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (`MigrationContentProvider` protegido por assinatura).

---

## 2. Verificação dos esquemas de assinatura

### 2.1 Resultado por esquema (2.27.2.2, consumer e Business, base e todos os splits)

| Esquema | Verificado | Notas | Tier |
|---|---|---|---|
| v1 (assinatura JAR) | true | Arquivos de bloco `META-INF/BNDLTOOL.SF` e `BNDLTOOL.DSA` (os nomes de arquivo sugerem bundletool como ferramenta de assinatura; `inferred`). O `.SF` traz `Created-By: 1.0 (Android)` e `X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | Carrega a linhagem de rotação (§3) | found |
| v3.1 | true | Verificado pelo `apksigner`; a rotação mira SDK 33+ (§3.2) | found |
| v4 | false | Sem `.idsig` ao lado dos arquivos extraídos. Não avaliado | found |
| SourceStamp | true | §4 | found |
| Número de signatários | 1 | A linhagem conta como um signatário | found |

`X-Android-APK-Signed: 2, 3` no `.SF` do v1 é o atributo de proteção contra stripping do lado JAR: um verificador que vê apenas o v1 consegue detectar que os blocos v2 e v3 foram removidos (comportamento geral do Android, `inferred` quanto ao propósito; o texto do header em si é `found`).

### 2.2 Qual esquema vale em cada versão do Android

| SDK do dispositivo | Assinatura efetiva | Tier |
|---|---|---|
| 23 | somente v1 (o v2 começa no SDK 24; o `minSdkVersion` do manifest é 23, então uma instalação em SDK 23 depende da assinatura JAR, que é o certificado DSA legado) | inferred |
| 24-32 | signatário v3 `minSdkVersion=24..32`, certificado legado (§3.3) | found |
| 33+ | signatário v3 `minSdkVersion=33..2147483647`, certificado atual (§3.2) | found |

### 2.3 Split APKs

Cada bundle traz `base.apk` mais splits de configuração/idioma. Todos foram verificados na 2.27.2.2 (isso fecha a lacuna anterior de "splits não verificados").

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, stamp true | igual |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, stamp true | igual |
| `split_config.xxhdpi.apk` | v1-v3.1 true, stamp true | igual |
| `split_i18n_de.apk` | v1-v3.1 true, stamp true | não presente no bundle Business local |

Todo split carrega a mesma linhagem de dois certificados e o mesmo certificado de source stamp que o seu base. Os timestamps de source stamp de um bundle estão a até 1 s uns dos outros (consumer base `1797629435`, splits `1797629434`; Business base `1797630364`, splits `1797630362`/`1797630363`), logo o stamping acontece por build de bundle (`found`).

---

## 3. Linhagem do certificado de assinatura

### 3.1 Forma da linhagem

| Propriedade | Valor | Tier |
|---|---|---|
| Contêiner | bloco de assinatura v3, cadeia de proof-of-rotation com 2 certificados | found |
| Antigo → novo | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Gate | O novo certificado vale a partir do SDK 33; SDK 24-32 mantêm o antigo | found |
| Bloco v1 | Assinado somente pelo certificado legado (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Data da rotação | Não está no pacote; a linhagem v3 não carrega uma que o `apksigner` imprima | unknown |

### 3.2 Certificado atual (SDK 33+)

| Campo | Valor |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Chave | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| SHA-256 da chave pública | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| SHA-1 da chave pública | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Certificado legado (SDK 24-32 e o bloco v1)

| Campo | Valor |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Chave | DSA 1024 (o `keytool` marca o algoritmo como desabilitado; o Android ainda o aceita para v1/v3 aqui) |
| Validade (keytool, visão local) | 2010-06-26 a 2044-02-16; serial `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| SHA-256 da chave pública | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| SHA-1 da chave pública | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

O par SHA-1/SHA-256 legado é o fingerprint de assinatura do WhatsApp publicado há muito tempo. Estes são digests públicos de certificado, não segredos. Leitura: uma chave de longa duração rotacionada para uma identidade `WhatsApp LLC` para o Android moderno (`inferred`; o pacote declara apenas a cadeia, não o motivo).

### 3.4 Referência cruzada de fingerprints para verificações

| Uso | Comparar com |
|---|---|
| Fingerprint via `adb`/`apksigner` de um build instalado ou extraído no SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| Idem no SDK 24-32 ou leitura somente v1 (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Listas históricas de fingerprints publicadas | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Teste de build genuíno | Ambos os certificados da linhagem mais um source stamp verificado (§4) |

---

## 4. Google Play source stamp

| Campo | Valor | Tier |
|---|---|---|
| Verificado | `SourceStamp: true` (consumer, Business, todos os splits) | found |
| DN do signatário | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Chave | RSA 4096 | found |
| SHA-256 do certificado | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| SHA-1 do certificado | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| MD5 do certificado | `577b8a9fbc7e308321aec6411169d2fb` | found |
| SHA-256 da chave pública | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| SHA-1 da chave pública | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Nota da ferramenta | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (informativo; o stamp ainda é verificado) | found |

### 4.1 O que o stamp prova

| Afirmação | Base | Tier |
|---|---|---|
| Um source stamp é injetado pelo Google Play na distribuição e assinado com a chave do Google | comportamento geral do Android/Play | inferred |
| Estes arquivos passaram pelo Play em vez de terem sido reassinados por terceiros | stamp verificado + a linhagem do WhatsApp em conjunto | inferred (forte), cada parte found |
| Os APKs analisados são originais, não repacks | idem | inferred; contraste com os dados de app modificados pelo WAEnhancer anotados no research archive (não são prefs do próprio WhatsApp) |

### 4.2 Timestamps do stamp (segundos Unix, "Source Stamp Timestamp" do apksigner)

| Build | Timestamp | UTC | Tier |
|---|---|---|---|
| Consumer `base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (valor), inferred (significado = hora em que o Play aplicou o stamp ao artefato) |
| Business `base.apk` | `1797630364` | 2026-12-18 21:46:04 | idem |

Os stamps ficam cerca de 2d 15h após o horário de build compilado usado pela verificação de relógio da expiração (2026-12-16 06:05:08 UTC, §9.1): apenas aritmética, a relação não está provada.

---

## 5. Consumer vs Business

| Item | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| Linhagem de signatários | `fb920d38…a6c2` / `3987d043…5d44` | idêntica | found |
| Certificado de source stamp | `3257d599…bd6d` | idêntico | found |
| Timestamp do source stamp | `1797629435` | `1797630364` (+929 s) | found |
| Bloco v1 | `BNDLTOOL.SF/.DSA` | igual | found |
| Contagem de permissões `protectionLevel="signature"` no manifest | 7 | 6 | found |
| Certificado de signatário do JWT de code-transparency (§7.1) | `00:47:44:…:79:76` | idêntico segundo o research archive (não re-extraído aqui) | found (consumer), found no research archive (Business, build mais antigo) |
| Expiração compilada | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

Ambos os apps são assinados pela mesma identidade, então as permissões de nível signature de um app podem ser concedidas ao outro (regra geral do Android; o único consumidor dentro do pacote encontrado é o hand-over do `MigrationContentProvider` descrito em [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md), propósito `inferred`).

---

## 6. Histórico por build

| Build | App | Esquemas | Signatários | Mudança de linhagem / stamp | Fonte | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | consumer | v1, v2, v3, v3.1 true; v4 false | 1 | baseline: mesmos três fingerprints abaixo | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | consumer | igual | 1 | nenhuma vs 2.26.48.10 | research archive | found (research archive) |
| 2.26.49.5 | Business | igual | 1 | nenhuma; primeira verificação Business, idêntica ao consumer | research archive | found (research archive) |
| 2.27.2.2 | consumer + Business | igual | 1 | nenhuma | research archive e reexecução neste relatório | found |

Conclusão nos quatro builds verificados: nenhuma mudança de certificado ou linhagem; os três digests SHA-256 (atual, legado, source stamp) são idênticos byte a byte em todos os builds e nos dois apps. Builds anteriores à 2.26.48.10 e builds Business anteriores à 2.26.49.5 não foram verificados (`unknown`).

Reproduzir:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Outras assinaturas no pacote (não confundir)

### 7.1 JWTs de code-transparency

| Item | Valor | Tier |
|---|---|---|
| Arquivos | `META-INF/code_transparency_signed.jwt` (21.658 B na 2.27.2.2), `assets/fb_code_transparency_signed.jwt` (28.286 B) | found |
| JWT | `alg RS256`, `x5c` com 1 certificado | found |
| DN do certificado | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, autoassinado | found |
| Validade | 2026-08-18 19:47:11 GMT a 2028-08-17 19:47:11 GMT | found |
| Fingerprint SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| Relação com a assinatura do APK | Outra chave. Identidade de code-signing da Meta Platforms sobre uma lista de hashes de arquivos de código, não a identidade de distribuição do Play | found (chave), inferred (papel pela convenção de code-transparency do bundletool) |
| Validade da assinatura do JWT | não verificada (sem trust anchor) | unknown |
| Aviso do `apksigner` | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` e `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` não são cobertos pela assinatura JAR (aviso da ferramenta sobre entradas META-INF não assinadas, não uma falha de verificação) | found (research archive, 2.27.2.2) |

O research archive mantém o decode completo em `Etc/code-transparency.md` (schemas, listas de arquivos). Nenhum relatório do repo de docs o cobre além de uma menção de uma linha em [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) (`libtransparency`, um componente diferente).

### 7.2 Uso do certificado de assinatura no cliente

| Mecanismo | Detalhe | Relatório |
|---|---|---|
| Autoverificação de assinatura | O gate (`X/1dT.A00` na 2.27.2.2) aceita apenas version codes `270200200..270200208`, faz hash SHA-1 da assinatura instalada; o verificador (`X/MKi.A00` + `X/JQL.A00`, papel pela forma da chamada) compara o nome do pacote e um SHA-256 mascarado por XOR com valores embutidos. O resultado vai para o atributo comum WAM 6251 (somente telemetria, nenhuma imposição encontrada) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Origem da instalação | `getInstallSourceInfo` / `getInstallerPackageName` comparado com `com.android.vending`, atributo WAM 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Valores de certificado esperados embutidos | não re-comparados com os fingerprints do §3 neste relatório | unknown |
| AB props de dev-signature | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): nenhum call site encontrado na 2.27.2.2 (nomes do catálogo da 2.26.35.8, `inferred` para este build; a ausência de um leitor com código literal não é prova de ausência) | WA_DEV_BETA_FEATURES.md |

### 7.3 Permissões de manifest de nível signature (2.27.2.2)

| Item | Detalhe | Tier |
|---|---|---|
| Permissões do consumer com `protectionLevel="signature"` | 7, incluindo `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | nenhum declarado no manifest do consumer | found |
| Significado | Um app assinado com a mesma linhagem pode manter essas permissões; um repack reassinado não pode (regra da plataforma Android) | inferred |

---

## 8. Constantes do canal de release

Os APKs 2.27.2.2 distribuídos são compilados como **flavour beta** sem chave em runtime (`found`). O `BuildConfig` do próprio WhatsApp é dobrado pelo R8; os marcadores abaixo são literais e constantes espalhados por várias classes.

| Marcador | Valor | Onde | Tier |
|---|---|---|---|
| Tela Sobre | literal `"2.27.2.2"` em `Version %s (Beta)` (o Business tem o mesmo texto) | `com.whatsapp.settings.ui.help.About` | found |
| Atributo de telemetria `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) e cerca de 20 outros emissores | found |
| Atributo de telemetria `app_distribution` | `"store"` | mesmos emissores | found |
| Atributo de telemetria `app_is_beta_release` | `true` (string ocorre 21x no consumer, 23x no Business) | idem | found |
| Mapa user-info de experimentação | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | ver [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Match de `min_versions` do bug-bash | plataforma `android`, build type `beta`, literal de versão `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Caminho de rejeição | envia `release_channel "BETA"` | rejeição de deep-link | found |
| Build types vizinhos | strings de diálogo nomeiam `beta`, `alpha`, `debug` como build types internos distintos; este APK é o `beta` | strings de `DeepLinkActivity` | found |
| Lista de capacidades do companion | `is_primary_beta_build`, `external_web_beta_opt_in` incondicionais | `X/Pef.A0f` | found |
| Marcadores de schema do DB | as linhas `wa_db_schema_version` / `schema_version` guardam `ConsumerBeta-<md5>` (três valores em `X/0kr`, `X/29E`, `X/1uS`); significado (guarda de upgrade/downgrade por canal) | | found (strings), inferred (significado) |
| Extras só do beta | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, visto apenas em `toString`) | | found (strings), unknown (efeito) |
| E-mail de suporte | assunto `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) para `android@support.whatsapp.com` | `X/IF0` | found |
| Universos do servidor | nomes de universo MobileConfig `*_android_beta_universe` na tabela de ~390 entradas `X/ZBp` (grupos A/B do lado do servidor voltados à população beta, `inferred` pelos nomes) | | found (nomes), inferred (significado) |

### 8.1 Constantes de build type que são todas `false`

| Item | Valor | Tier |
|---|---|---|
| `android:debuggable` (ambos os manifests) | `false` | found |
| Flags `EndToEnd` `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | todas dobradas para `false` (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Telemetria `is_debug_build` | constante `false` | found |
| `BuildConfig` de bibliotecas de terceiros | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 Mudança vs a baseline 2.25.20.83

| Item | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (conforme [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| Base da expiração | base + (90 + k) dias, jitter a partir de um valor derivado do número de telefone | constante única 47 dias após o horário de build compilado | found |

---

## 9. Mecânica de expiração do build (Roadblocks)

### 9.1 Constantes compiladas (2.27.2.2)

| Valor | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Expiração (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (reverificado no smali) |
| Horário de build compilado (verificação de relógio) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Vida útil | 47 dias (2026-12-16 a 2027-02-01) | 47 dias | found (aritmética) |
| Restante em 2026-12-31 | 32 dias | 32 dias | found (aritmética) |
| Janela de "muito além da expiração" | `0x757b12c00` ms = 365 dias | igual | found |

O método de expiração do consumer também lê um valor derivado do número de telefone e registra `Roadblocks/regularExpirationDate: phone number format not valid` quando não consegue interpretá-lo, mas a data que retorna é a constante compilada nos dois ramos (`found`, leitura de smali; o valor derivado não é usado na data retornada). O jitter por conta da 2.25.20.83 portanto não está presente na lógica de data da 2.27.2.2 (`found`).

### 9.2 Resolução da expiração efetiva (`X/0A7.A00()`)

| Prioridade | Fonte | Tier |
|---|---|---|
| 1 | pref `software_forced_expiration` (long ms) se > 0 | found |
| 2 | pref `client_expiration_time` (long ms) se > 0 | found |
| 3 | constante compilada (§9.1) | found |

| Método | Comportamento | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, em cache num campo | found |
| `A02()` relógio errado | true se existir um `clockWrongDate` armazenado, ou `now` for anterior ao horário de build compilado (log `roadblocks/isclockwrong build time in future`), ou `now` estiver mais de 365 dias após a expiração (log `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 Expiração controlada pelo servidor

| Caminho | Efeito | Tier |
|---|---|---|
| Falha de login com `expiration_time` (`X/0dw`, registra `MessageHandler/onSoftwareHasExpired/send` e `.../recv/software-expired`) | grava a pref `software_forced_expiration` (fallback now), depois `X/1Q3.A02` deixa a tela de roadblock assumir | found |
| Código de motivo de falha `405` com atributo `t` (segundos) | conforme [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4; não re-isolado na passada do research archive que escreveu este relatório (essa passada: código `unknown`) | found (relatório de docs), unknown (ângulo do research archive) |
| Filho `ib` `client_expiration` com `t` | grava `client_expiration_time` via `X/0cX.A02(long)` (registra `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (relatório de docs) |
| Atualização do app (`X/5BC`, `Roadblocks/onAppUpdated`) | limpa as duas prefs | found |
| String de motivo | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| Telemetria | campos WAM `client_expiry_*`; evento montado no diálogo de expirado | found |

### 9.4 UI e cadência

| Elemento | Detalhe | Tier |
|---|---|---|
| Cadência de aviso | `X/0cX.A01()` retorna os dias restantes; suprimido por 24 h via pref `software_expiration_last_warned` (registra `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Diálogo de expirado | `X/IWu`, layout `0x7f0e1686` (ids `software_too_old*`): título "Update WhatsApp", "This version of %1$s became out of date on <date>…", "Download" abre o Google Play | found |
| Variante de relógio errado | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (link `date-settings`) | found |
| Botão de opt-out do beta | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program"), `visibility=gone` no XML mas definido como VISIBLE incondicionalmente em `X/IWu`; o clique (`X/JYH` case `0x20`) abre `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

A ordem dos diálogos na tela inicial (relógio errado, depois expirado, depois aviso dos últimos 3 dias) está documentada em [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 e não é repetida aqui.

---

## 10. Entrega beta e caminhos de opt-in

| Caminho | Mecanismo | Evidência | Tier |
|---|---|---|---|
| Meta Oxygen "Early access to features" | Linha de configurações controlada pelo AB `0x5617` (22039, nome `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` do catálogo da 2.26.35.8) e não-companion. Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` na superfície `whatsapp-android-www`, variáveis `device_id`, `group_identifier`, `package_name`; a string de log do consumer traz `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta`. A elegibilidade exige um device id do Meta AppManager (content provider `content://com.facebook.appmanager.attribution`, pref `preloads_app_manager_id`); sem ele a tela mostra "unavailable" | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Quem pode se inscrever | Apenas dispositivos que carregam o preload AppManager/Oxygen da Meta (`inferred`: um telefone Play comum não tem id) | | inferred |
| Valores Oxygen do Business | `group_identifier` / `package_name` não encontrados em claro no smali do Business | | unknown |
| Testes do Google Play | Link `https://play.google.com/apps/testing/<package>` aberto a partir do diálogo de expirado; sem UI de "participar" no app | `X/07p.A05` | found (link), inferred (existe uma trilha beta no Play; o mesmo link também existe no código compartilhado da 2.25.20.83) |
| Verificação de instalador do Play | `getInstallerPackageName(self) == "com.android.vending"` seleciona o comportamento do instalador de módulos on-demand (`X/1eV`, `X/0sH`) | | found; comportamento em sideload inferred |
| Sync do web beta | ação de app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) vinda de um cliente web vinculado; o telefone apenas a espelha | | found |

Detalhes de cada programa (ids de mutation Oxygen, linha de dogfooder, bug bash) estão em [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 e na nota do research archive `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

Cadeia que liga assinatura e canal (`inferred` como um todo, cada nó `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Pegadinhas e distinções-chave

| Confusão | Realidade |
|---|---|
| "O APK tem 2 signatários" | Um signatário para o `apksigner`; os dois certificados são uma linhagem de rotação |
| "O certificado Brian Acton é o certificado atual" | Apenas para SDK 24-32 e o bloco v1; SDK 33+ usa `WhatsApp LLC` |
| "Source stamp = assinatura do WhatsApp" | É o stamp do Google sobre o artefato distribuído pelo Play |
| "Certificado de code-transparency = certificado de assinatura do APK" | Outra chave (`00:47:44…`, Meta Platforms Inc.), outro propósito |
| "6251 = 1 impõe alguma coisa" | Apenas atributo de telemetria; nenhuma imposição encontrada |
| "A expiração é por conta (jitter do número de telefone)" | Não na 2.27.2.2; uma data compilada, mais prefs de override do servidor |
| "`build-channel-gates` diz que não há data embutida no build" | Essa passada anterior do research archive só encontrou as prefs; a constante compilada em `X/0A7` foi encontrada pela passada posterior de beta-programs e reverificada aqui |
| Ids `X/*` neste relatório | Marcados com a versão 2.27.2.2; rotacionam a cada build |

---

## 12. Notas / limites

Somente análise estática. Nada foi testado em dispositivo ou servidor; nenhum tráfego foi interceptado. Os fatos de assinatura vêm de leituras de `apksigner`, `keytool` e `openssl` dos arquivos distribuídos; os fatos de código vêm do smali das árvores apktool da 2.27.2.2.

| Item | Estado |
|---|---|
| Validação da cadeia até a raiz do certificado do source stamp | não feita (sem trust anchor fixado); `SourceStamp: true` do `apksigner` tomado pelo valor de face (`unknown` além disso) |
| Esquema v4 | não avaliado (sem `.idsig`) (`unknown`) |
| Data e motivo da rotação da linhagem | não estão no pacote (`unknown`) |
| Builds anteriores à 2.26.48.10, Business anteriores à 2.26.49.5 | não verificados (`unknown`) |
| Valores de certificado esperados embutidos na autoverificação do cliente vs fingerprints do §3 | não re-comparados (`unknown`) |
| Certificado de code-transparency do Business | idêntico segundo o research archive (build mais antigo); não re-extraído para a 2.27.2.2 (`unknown` para este build) |
| Validade da assinatura dos JWTs de code-transparency | não verificada (`unknown`) |
| Qual código de falha carrega `expiration_time` / `client_expiration` | registrado no relatório beta de docs (405 + `t`); a passada beta-programs do research archive deixou `unknown`; não re-rastreado aqui |
| Efeito dos demais chamadores de `X/0A7` (registro, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) quando expirado | não rastreado (`unknown`) |
| Defaults AB compilados para 0x5617 e as props de dev-signature na 2.27.2.2 | apenas os defaults do catálogo da 2.26.35.8 (false) são conhecidos; o valor ao vivo é atribuído pelo servidor por conta (`unknown`) |
| Se existe uma trilha beta no Play | apenas um link de opt-out foi encontrado (`inferred`) |
| `group_identifier` / `package_name` Oxygen do Business | `unknown` |
| Significado do timestamp do source stamp | `inferred` (hora em que o Play aplicou o stamp ao artefato) |
| Não reverificado neste relatório | internos de Oxygen/App Manager, bug-bash, contagens de atributos de telemetria, nomes de universo de `X/ZBp`, comparação com a baseline 2.25.20.83 (tomados do research archive e do relatório beta de docs) |
| Reverificado neste relatório | `apksigner` no `base.apk` do consumer e do Business e em todos os splits locais; certificado v1 via `keytool`; certificado de code-transparency via `openssl`; constantes de expiração e ordem de prioridade em `X/0A7` / `X/09v` smali; contagens de permissões do manifest; níveis de SDK do `apktool.yml` |
| Bundle Business local | contém apenas `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` (sem `split_i18n_de`) |
