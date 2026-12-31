<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp App de Empresa — Full RE Report
**Versión:** 2.27.2.2 (consumer y Business, mismo build; puntos anteriores etiquetados en línea 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **Fecha:** 2026-12-31
**Alcance:** diff estructural de la APK de WhatsApp Business (`com.whatsapp.w4b`) contra WhatsApp consumer (`com.whatsapp`) a lo largo de cinco pares de builds (2.26.37.6 a 2.27.2.2) — raíces de paquete exclusivas de Business, el stack de React Native, diff de bibliotecas nativas, asimetría del catálogo de doc_id GraphQL/MEX/`www`/`facebook-schema`, diff de permisos/manifest/assets, paridad a nivel de cable (namespaces, contenedor `Message`), superficies de desarrollador/debug/mock exclusivas de Business y de consumer, funciones de Business con compuerta de servidor y desactivadas por defecto; distinción respecto a la WhatsApp Business API/Cloud API y a Managed Account

---

## 1. Visión general

WhatsApp Business es una app separada (`com.whatsapp.w4b`), no un cambio de modo dentro de WhatsApp consumer. Comparte el núcleo del protocolo Signal, el transporte Noise, y la mayor parte de la UI de chat con WhatsApp consumer, pero envía su propio conjunto de paquetes para funciones exclusivas de negocio y empaqueta una dependencia — un runtime completo de React Native — que consumer no lleva en absoluto.

Este informe cubre solo la **app en sí**, diferenciada como APK contra WhatsApp consumer. Es un eje distinto de otros dos conceptos adyacentes a "negocio" ya documentados en este repositorio:

| Concepto | Qué es | Informe |
|---|---|---|
| **App WhatsApp Business** (este informe) | Una APK de cliente distinta (`com.whatsapp.w4b`) que un negocio instala en un teléfono, con su propia UI para catálogo, etiquetas, mensajes de ausencia, anuncios | aquí |
| **WhatsApp Business API / Cloud API** | Infraestructura del lado servidor que hospeda/relaciona los mensajes de un número de negocio, usada en lugar de o junto con la app Business; señalizada en cualquier cliente solo vía campos del certificado de nombre verificado (`host_storage`, `actual_actors`, prefijo de emisor `smb:`/`ent:`) y banners de coexistencia `business_state_id` | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | La propia cuenta consumer de un menor, supervisada por un padre/tutor (`ManagedAccount*`/PAA/PMA/PMTA); no relacionado con ninguno de los dos conceptos de negocio, no existe etiqueta "managed" para el caso de negocio | `WA_MANAGED_ACCOUNT.md` §1-8 |

Un solo negocio puede combinar los tres: correr la app Business en un dispositivo, delegar partes de su tráfico a un proveedor de Cloud API (coexistencia), mientras la cuenta del interlocutor de chat es una cuenta consumer ordinaria. Ver §9 para cómo interactúan estos.

Fuente de evidencia: un diff estático de paquete/asset/manifest entre `WA-Business_2.26.45.7.apk` y `WhatsApp_2.26.45.10.apk` (par de beta actual al momento del diff, no una comparación versión-contra-versión). No se corrió un decompile jadx de la APK completa en ninguno de los dos lados (regla de seguridad dura); todos los hallazgos abajo son a nivel de árbol smali de apktool, JSON de assets, y manifest reconstruido. Los niveles siguen `found`/`inferred`/`unknown` según el contrato de evidencia del research archive.

**Actualización 2.27.2.2 (2026-12-31):** ambas apps re-diferenciadas en `2.27.2.2` (versionCode `270200200` en ambas, `com.whatsapp` vs `com.whatsapp.w4b`), solo estático (árboles apktool de smali/assets/manifest, extracción de proto del research archive); nada `tested`. Las cifras de abajo conservan su valor de 2.26.45.x donde no se volvieron a medir y llevan una etiqueta en línea `(2.27.2.2: ...)` donde sí. Solo el diff de bibliotecas nativas (§4) no se pudo repetir para el build de Business y se queda en su valor de 2.26.45.x. Las secciones 1.1, 2.4, 4.1, 5.4, 6.1-6.4 y 10-12 añaden la serie Business-vs-consumer a lo largo de versiones del research archive (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) y el barrido de desarrollador/beta/debug de 2.27.2.2; verificado puntualmente contra los árboles apktool de 2.27.2.2 (`debuggable="false"` en ambos manifests, `DevSettingsActivity` declarada en el manifest de Business, `MOCK Insights data requires a Debug build` y `sandbox_subdomain` en el smali de Business, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` solo en el catálogo `facebook-schema` de Business).

### 1.1 Comparación a lo largo de versiones — found

El research archive comparó estáticamente cinco pares de builds (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Solo 2.26.37.6 y 2.27.2.2 son pares del mismo build (`versionCode` idéntico); en los demás las dos variantes son builds distintos, así que algunos deltas son desfase de build, no divergencia de variante.

| Elemento (consumer / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Tipo de par | mismo build, `263700603` | mixto, `263801000` / `263900300` | mixto | mixto, `264900606` / `264900503` | mismo build, `270200200` |
| targetSdk | 36 | 36 | no registrado | 37 | 37 |
| Clases smali | 101,386 / 110,305 (+8.8 %) | 103,081 / 112,850 (+9.5 %) | no contadas (directorios de ruta de paquete 3,710 / 4,281) | 140,476 / 133,520 (Business menor: desfase de build) | 139,079 / 146,984 (+5.7 %) |
| Ops `mex` | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| Ops `wamo` | 23 / 23 | 22 / 22 (1 desfase de `doc_id` compartido) | 22 / 22 | 22 / 22 | 22 / 22 |
| Entradas `_client-persist` | 52 / 52 | no listado | no listado | 57 / 57 | 57 / 57 |
| Ops `www` | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` solo Business / solo consumer | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| Ops `facebook-schema` | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` solo Business / solo consumer | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (derivado) | 230 / 6 |
| `com/whatsapp/*` solo Business / solo consumer (el conteo difiere por pasada) | 44 / 10 | 43 / 9 | 45 raíces / no listado | 48 / 13 | 53 / 14 |
| Campos del contenedor `Message` | 110 en ambos | no verificado | `unknown` (falló la etapa proto) | 119 en ambos | 119 en ambos |
| Literales `xmlns` | 30 / 31 | 30 / 31 | no verificado | 29 / 30 | 29 / 30 |
| `<service>` solo de Business | ninguno | ninguno | no verificado | `SmbLinkingService` | `SmbLinkingService` |

Lectura: `mex`/`wamo`/`_client-persist` permanecen idénticos en todos los pares; la superficie específica de Business está en `facebook-schema` (ops solo de Business de 188 a 230 a lo largo de la serie) y en los paquetes de código; la capa a nivel de cable (§10) no diverge. Las diferencias de `doc_id` en ops compartidas aparecen solo en pares mixtos: 3 ops en 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, desfase de build) y 0 en 2.27.2.2.

---

## 2. Diff a nivel de paquete — found

Comparando cada directorio bajo `smali*/` en cada árbol de apktool: Business tiene 4,281 directorios de ruta de paquete únicos (15 árboles `smali_classesN`), consumer tiene 3,710 (14 árboles). 853 rutas existen solo en Business, 282 solo en consumer. 45 raíces de paquete `com/whatsapp/*` de nivel superior son exclusivas de Business (el directorio raíz en sí está ausente de consumer, no solo una sub-ruta). (2.27.2.2: Business 4,869 directorios / 16 árboles `smali_classesN`, consumer 4,178 / 15; 1,022 rutas solo en Business, 331 solo en consumer; 53 raíces `com/whatsapp/*` de nivel superior exclusivas de Business y 14 exclusivas de consumer; contadas como directorios distintos bajo cada árbol `smali*`. `maiba` salió del conjunto exclusivo, ver §2.2.)

### 2.1 Raíces de paquete exclusivas de Business, por clúster de función

| Clúster | Raíces de paquete | Notas |
|---|---|---|
| Mensajería de ausencia / saludo / respuesta rápida | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | funciones core de auto-respuesta SMB |
| Etiquetas / agentes / asignación de chat | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, más `lists/smb/labels` (sub-ruta; la raíz `lists` es compartida) | asientos de agente y edición de etiquetas |
| Configuración de perfil / verificación | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Catálogo/pedidos (lado de gestión) | `ordermanagement` | la navegación/edición de catálogo en sí (`catalog`, `businessproduct`, `businesscollection`) es **compartida** — ver §2.2 |
| Anuncios / integración de Meta Ads | `ads4ads`, `adscreation`, `adcreationinterfaces` | ver §3 para el vínculo con React Native |
| Facturación / suscripciones (tiers de API) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| Coexistencia app-a-API | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | puentea al lado de Cloud API, §9 |
| Agente de negocio Meta AI | `bizai`, `genai`, `maiba` | `maiba` ya no es una raíz exclusiva en 2.27.2.2: consumer la lleva con una sola clase (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) frente a 384 clases en Business (§2.2) |
| Herramientas de negocio / cumplimiento | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| Raíces exclusivas de Business en 2.27.2.2, ausentes de la tabla anterior (2.27.2.2) | `appointments` (46 clases; coincide con las ops `*SmbBooking*`/`*AppointmentService*` de §5.3), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (1 clase cada una) | `found`; si cada una es nueva en 2.27.2.2 o se pasó por alto en la tabla de 2.26.45.7 es `unknown` (ese árbol no se conserva) |

### 2.2 Raíces compartidas con subpaquetes exclusivos de Business

Algunas raíces existen en ambas apps porque consumer puede ver/consumir datos del lado negocio, pero los subpaquetes de edición/gestión son solo de Business:

- `com/whatsapp/businessprofile/` — raíz compartida; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` son solo de Business. Consumer solo conserva los subpaquetes de vista de perfil del lado lectura.
- `com/whatsapp/lists/` — raíz compartida (modelo de datos/UI de etiquetas, `labelitem` en ambos); el subpaquete de **edición** de etiquetas `lists/smb/labels` es solo de Business.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — raíces compartidas, confirmadas presentes en el árbol smali de consumer como la UI de **navegación** de catálogo/producto mostrada al ver un chat de negocio.
- `com/whatsapp/maiba/` (2.27.2.2) — raíz compartida, pero consumer tiene una sola clase (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); las otras 383 clases de Business (conversación/composer, modo demo, `common/ui`, ...) son solo de Business. `found`; el motivo del stub de consumer es `unknown`.
- Re-verificado en 2.27.2.2: `businessprofile` y `lists` siguen divididas igual (`businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb` solo de Business, `lists/smb/...`; subdirectorios adicionales solo de Business `businessprofile/ui` y `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Forma neta: la visualización de catálogo/producto, la visualización de perfil de negocio, y la visualización de etiquetas son compartidas; la edición de catálogo/perfil, la mensajería de ausencia/saludo/respuesta rápida, la edición de etiquetas, la autenticación de agente/multi-dispositivo, la creación de anuncios, y la coexistencia con Cloud API son exclusivas de Business.

### 2.3 Paquetes exclusivos de consumer — found, sin agrupar

282 rutas existen solo en consumer. Una revisión puntual no reveló un clúster temático comparable en tamaño al conjunto exclusivo de Business; la mayoría son hijos anidados de un número menor de raíces exclusivas de consumer. No se profundizó — listado como vacío abierto en §8.

(2.27.2.2: 331 rutas solo en consumer, 14 raíces de nivel superior exclusivas de consumer: `bloksconsumer`, `caravan` (eSIM/planes, 46 clases, coincide con las 11 ops `Caravan*` de §5.2), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, coincide con las ops `WaLabyrinth*`), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). `found` a nivel de nombre de paquete; la función de cada raíz es `inferred` a partir de nombres de paquete y de op.)

### 2.4 Movimiento del conjunto de paquetes entre versiones — found

Los conteos vienen de listados de directorios por pasada con normalización distinta (esta tabla: nombres de subpaquete `com/whatsapp/*`; §2.1 arriba: raíces de nivel superior), así que se comparan movimientos, no conteos absolutos.

| Par | Solo Business | Solo consumer | Movimiento |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | línea base; el conjunto solo-Business incluye `bizalerts`, `invitelink`, `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` presente en ambos (consumer lo ganó); `orbitsso` ausente de ambos árboles (causa `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | nuevos solo-Business respecto a 2.26.37.6: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` ya no es solo de Business; `orbitsso` de vuelta en consumer; `car` compartido; `invitelink` y `teetransparency` desaparecidos; totales 298 consumer / 333 directorios `com/whatsapp/*` de Business |
| 2.27.2.2 | 53 | 14 | más solo-Business respecto a la lista de 2.26.37.6: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (más las adiciones de 49.5); `maiba`, `car`, `bizalerts` en ambos árboles; `invitelink`, `teetransparency`, `aichathistory` no tienen directorio en ninguno; `smbmultideviceagents` solo de Business; totales 306 consumer / 345 nombres de directorio distintos de Business |

De las raíces vistas por primera vez después de 2.26.37.6, `bizmedia` e `integrityenforcementsinfra` ya están en la lista de raíces de 2.26.45.7 (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` están ausentes de esa lista pero presentes en 2.26.49.5 (la lista de 45.7 puede estar incompleta: `unknown`). Si cada adición de 2.27.2.2 es nueva respecto a 2.26.49.5 no se verificó: `unknown`.

---

## 3. El stack de React Native — found, exclusivo de Business

Hallazgo inesperado: Business empaqueta un stack completo de React Native ausente de consumer a nivel de paquete, no solo un módulo de función adicional.

| Paquete | Business | Consumer |
|---|---|---|
| `com/facebook/react/*` (bridge, fabric, animated, devsupport, turbomodule, …) | 88 dirs (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (módulos de bridge RN, i18n, safe-area) | presente (2.27.2.2: 9 + 9 dirs) | ausente |
| `com/facebook/hermes/*` | 3 dirs (2.27.2.2: 4, incl. `reactexecutor`, `instrumentation`) | 1 dir (2.27.2.2: 2, `hermes` + `hermes/unicode`, una clase `AndroidUnicodeUtils`) — solo una referencia suelta, sin `com/facebook/react` para emparejar con ella, es decir, no es un runtime RN funcional |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | presente | ausente |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | solo `graphql/cxp_and_master_account`, `tigonhttp/noise`; no hay `com/crossapp/graphql/facebook` en ninguno de los dos árboles 2.27.2.2, así que la fila anterior ya no se sostiene tal cual; `androidsvg` sigue siendo solo de Business |

Corroborado a nivel de biblioteca nativa (§4): `libreactnative.so` (runtime RN), `libappmodules.so` (el cargador nativo del bundle JS de RN), y `libimagepipeline.so` (Fresco, el pipeline de imágenes de RN) son archivos `.so` exclusivos de Business.

**Inferred**, no confirmado: alguna superficie exclusiva de Business — más plausiblemente la creación de anuncios (`adscreation/lwi/react/*` tiene un subpaquete `react` directamente dentro de `lwi`), Meta-billing, o el onboarding de coexistencia — se implementa como pantallas de React Native embebidas en lugar de UI nativa de Android. Qué función(es) específica(s) usan el stack RN no está confirmado solo a partir de nombres de paquete; necesitaría un decompile acotado de las clases `adscreation/lwi/react/activity`. Esta es la "dependencia sorprendente" más clara que queda: una app de mensajería de negocio embebe un runtime de UI JS multiplataforma, aparentemente solo para una o pocas pantallas (la creación de anuncios es la coincidencia de nombres más fuerte).

### 3.1 Tabla de rutas RN y bundle — found (2.27.2.2)

- Business incluye el bundle de bytecode Hermes `assets/WhatsAppSMBAndroidBundle.js.hbc` (2,178,485 bytes), cargado desde `assets://` por `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`, más `assets/rctnavigation.json` con **19** rutas RN.
- Las 19 rutas son rutas de facturación: 17 bajo `/business_payments/*` (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) más `/billing_hub_buat` y `/billing_wizard_buat`.
- Activities anfitrionas en el manifest: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (todas bajo `adscreation/lwi/react/activity`), con `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` en `.../react/fragment`.
- Consecuencia: la superficie RN enrutada es el **flujo de pago de anuncios/Meta-billing** (alojado dentro del paquete de creación de anuncios), no las pantallas de creación de anuncios como tales. Esto acota la conjetura "creación de anuncios / Meta-billing / coexistencia" de arriba a facturación; si el bundle de 2.1 MB contiene más pantallas no enrutadas sigue siendo `unknown` (bytecode Hermes no desensamblado).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 y `deep/g29.md`.

---

## 4. Diff de biblioteca nativa — found

Se comparó `superpack_index.csv` (el manifest propio de biblioteca del contenedor SUPERPACK_OB) entre los resultados de reconstrucción de ambas apps:

| | Conteo |
|---|---|
| Bibliotecas indexadas de consumer | 84 |
| Bibliotecas indexadas de Business | 89 |

**Exclusivas de Business (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (el nombre sugiere una biblioteca de componentes puente RN de autoría de WhatsApp, no RN de fábrica), `libzstddecoder.so` (probablemente descompresión de bundle/asset de RN).

**Exclusivas de consumer:** ninguna — todos los nombres de biblioteca de consumer también aparecen en el índice de Business.

(2.27.2.2: no repetido. El build consumer ahora tiene 89 bibliotecas extraídas (research archive, todas volcadas con Ghidra); el superpack `libs.so` de Business no se extrajo, así que la lista de bibliotecas de Business, los cinco nombres exclusivos de Business y la identidad de las seis bibliotecas compartidas son `unknown` para 2.27.2.2. Un escaneo con `strings` de ambos contenedores `libs.so` muestra `libimagepipeline.so` y `libwacomponents.so` solo en el de Business, coherente con la lista de arriba; los otros tres nombres no se ven así. `libs.so` pesa 15,409,264 bytes en Business vs 15,474,904 en consumer, así que los contenedores difieren.)

Las 6 bibliotecas decompiladas por oráculo de dispositivo compartidas por ambas apps (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`) son idénticas entre ambas apps (mismos tamaños, mismos conteos de símbolo/export) — el núcleo de protocolo Signal/atestación/integridad de cliente no se toca en el build de Business. El stack de React Native + Fresco es exclusivo de Business tanto a nivel de paquete Java/Kotlin como a nivel de biblioteca nativa — un hallazgo consistente de dos capas.

### 4.1 Conjunto nativo a lo largo de la serie — found

| Par | Hallazgo |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` contiene los mismos tres archivos en ambos (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), llamado "conjunto idéntico"; esto comparó nombres de archivo, no el payload de superpack, así que no contradice las 5 bibliotecas exclusivas de Business de §4 |
| 2.26.49.6 / 2.26.49.5 | manifests firmados de code-transparency (`META-INF`): consumer lista 55 bibliotecas nativas incl. el conjunto QNN HTP (`npu_sr_qnn*`) y `libSecureComponent.so`; Business lista 16 (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` y `libunwindstack_binary.so` idénticos byte a byte; `libs.so` difiere (15,474,904 B consumer vs 15,409,264 B Business); consumer además envía `libSecureComponent.so`; JWT de code-transparency: consumer 71 archivos de código / 55 entradas `.so`, Business 33 / 16 (las 4 bibliotecas de arriba x 4 ABIs); contenido del payload de superpack no diferenciado: `unknown` |

---

## 5. Diff del catálogo de doc_id GraphQL / MEX / `www` / `facebook-schema` — found

Cada app envía su propio catálogo de doc_id `assets/whatsapp-android-<schema>_client_persist_ids.json`, leído directamente del árbol de assets decodificado por apktool (sin necesidad de decompile).

| Schema | Ops de Business | Ops de consumer | Solo Business | Solo consumer |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — conjunto idéntico |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — conjunto idéntico |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: re-contado desde `assets/whatsapp-android-<schema>_client_persist_ids.json` en ambos árboles 2.27.2.2; `found`. Para cada nombre de op presente en ambas apps, el `doc_id` es idéntico, en los cuatro schemas.)

### 5.1 `mex` y `wamo` — idénticos entre apps

Ambos catálogos tienen exactamente los mismos nombres de operación en ambas APKs (la diferencia de conjunto está vacía, no solo igual en cantidad). Business no lleva ninguna superficie MEX/GraphQL específica de Business a este nivel de schema — comparte el catálogo de consumer en su totalidad.

### 5.2 `www` — asimetría pequeña

- Solo Business (4; sin cambios en 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Solo consumer (11; 2.27.2.2: 22, las mismas 11 más 11 ops `Caravan*`: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

Consumer lleva sus propias ops de pagos personales/autofill (`WaAutofill*`) y de backup de chat E2E (`WaCreateLabyrinthBackupMutation` etc. — el sistema de backup de chat de WhatsApp, "Labyrinth" internamente) que Business no tiene; Business lleva un par de ops de apelación de cumplimiento de cuenta y de sesión/typeahead que consumer no necesita.

### 5.3 `facebook-schema` — el hallazgo principal: 215 ops exclusivas de Business (2.27.2.2: 230)

Aquí es donde vive la verdadera superficie GraphQL específica de Business — no `mex`/`wamo`, que son byte-idénticos entre ambas apps. Business lleva 224 ops en este schema contra las 17 de consumer; las 17 de consumer son ops de pago personal/nonce de comercio no relacionadas (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey`, etc.) que Business no lleva. (2.27.2.2: Business 241, 230 solo de Business; consumer sigue en 17, de las cuales 6 son solo de consumer: `AcDcCreateDigitalCommerceNonse` (reemplaza a `AcDcCreateCanonicalDigitalCommerceNonce`, ausente de ambos catálogos 2.27.2.2), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; las otras 11 ops de consumer también existen en Business.)

Las 215 ops exclusivas de Business (2.27.2.2: 230; cada nombre de op de ejemplo de la tabla se volvió a verificar como presente y solo de Business en 2.27.2.2), agrupadas por nombre (agrupación descriptiva, derivada de análisis estático, no una taxonomía funcional confirmada):

| Clúster | Ops de ejemplo |
|---|---|
| Base de conocimiento / respuesta-IA / simulación ("coach") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Agente de negocio Meta AI / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-gen / citas | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) ops de reservas `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (coinciden con la raíz `appointments`, §2.1) |
| Agente de autenticación / multi-agente SMB / login | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| Coexistencia app-a-Cloud-API | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Anuncios Click-to-WhatsApp (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Cuenta de anuncios / elegibilidad | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Gestión de catálogo (lado de escritura) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Difusión de mensajes de marketing ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Gestor de contactos / perfiles de cliente | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Facturación / suscripción (tiers facturados por Meta) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Exportación de historial de chat / integración 3P (GDrive) | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Cuenta IG/FB vinculada | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| Plomería de QE/feature-flag (lado negocio) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

La lista completa de 215 nombres es reproducible a partir de los archivos de assets de las dos apps citados arriba; no se reproduce textualmente aquí (2.27.2.2: 230). Los **valores** de doc_id de `www`/`facebook-schema` (no solo los nombres de op) no se diferenciaron para 2.26.45.x; en 2.27.2.2 sí: ninguna op compartida difiere en `doc_id` entre las apps (`found`). Cuáles de las 15 ops adicionales solo de Business son nuevas en 2.27.2.2 es `unknown` (la lista de assets de 2.26.45.7 no se conservó).

### 5.4 Crecimiento de ops exclusivas de Business y conteos por tema entre versiones — found

Ops `facebook-schema` solo de Business por pasada: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, derivado), 230 (2.27.2.2). Los conteos por tema de abajo son por palabra clave de nombre y se solapan entre grupos; los grupos de 2.26.37.6 son exclusivos y suman 188, los valores de 2.26.39.3 son aproximados, y los grupos **no** se recalcularon en 2.27.2.2 (`unknown`).

| Tema | 2.26.37.6 | 2.26.39.3 (aprox.) |
|---|---|---|
| IA / agente (Maiba, coach, respuestas IA, repositorio de conocimiento, simulación, imagen GenAI) | 29 | ~60 (contado más amplio: incluye imagen GenAI de monetización, `MetaAIBizAgentWA*`) |
| Catálogo / comercio (incl. lead-gen, flujos de citas, perfiles de cliente) | 29 | ~39 |
| Onboarding / autenticación (incl. coexistencia en 39.3) | 17 | ~42 (coexistencia / onboarding / autenticación) |
| Anuncios / CTWA | 16 | ~11 |
| Business Broadcast / marketing | 11 | ~24 |
| Coexistencia (`Coex*`) | 11 | fusionado en el grupo onboarding/autenticación |
| Reglas / flujos / citas | 10 | ~16 |
| Facturación / suscripción / elegibilidad / QE | 2 | ~16 |
| Otros | 63 | no dividido |

Los grupos se trazaron de forma distinta entre pasadas, así que solo la dirección es utilizable: el crecimiento se concentra en ops de IA/agente, Broadcast Pro y CTWA.

**Rotación de ops de 2.26.37.6 a 2.26.39.3 (`found`):** +10 ops nuevas solo de Business: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 desaparecida: `BusinessBroadcastProPostCoexOnboardMutation`. `www` solo de consumer ganó `WaAutofillDeleteContactData` (nueva en 2.26.38.10). Las 2 ops `www` solo de Business (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) son constantes desde 2.26.37.6; las 2 ops de apelación de cumplimiento se unieron en 2.26.45.7.

**Ops `facebook-schema` solo de consumer (historial de nombres):** `AcDcCreateDigitalCommerceNonse` en 2.26.37.6 y 2.26.38.10, `AcDcCreateCanonicalDigitalCommerceNonce` en 2.26.45.10 (§5.3), `AcDcCreateDigitalCommerceNonse` de nuevo en 2.27.2.2; si es un renombrado o dos ops distintas es `unknown`.

**Totales de ops persistidas en 2.27.2.2 (todos los schemas en `assets/*persist*ids.json`):** consumer 587, Business 793; solo Business 234 (230 `facebook-schema` + 4 `www`), solo consumer 28 (22 `www` + 6 `facebook-schema`). `found`.

**Adiciones de clústeres en 2.27.2.2 (`found`, ops presentes solo en el catálogo `facebook-schema` de Business):**

| Clúster | Ops |
|---|---|
| Simulación Maiba ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (la nota del research archive las archiva bajo `www`; la verificación del catálogo 2.27.2.2 las pone en `facebook-schema`) |
| Verificaciones de Quick-Experiment y registro de exposición | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (string `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Brazo A/B del lado servidor para el almacenamiento en la nube "Vault" de Business | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`) guarda `in_test`, `fetched_at_ms`, `is_override` en el archivo SharedPreferences `smb_vault_experiment` (`X/GvE`); data class `SmbVaultExperimentCheck` (`X/G4n`); `is_override` sugiere un override de servidor/usuario de prueba (`inferred`); sin brazo hasta que se obtiene (`unknown`) |
| Maiba / BizAi / conocimiento / simulación / lead-gen / citas | unas 46 ops por coincidencia de nombre (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); coinciden con 53 componentes de manifest `maiba.smb.*` (§12) |
| Autenticación nativa de Instagram | `SetIGWALinkNativeAuthMutation` (§11.1) |

Los ids de clase de esta subsección (`X/H1e`, `X/GvE`, `X/G4n`) son solo localizadores de 2.27.2.2.

---

## 6. Diff de permisos, componentes de manifest, assets y flags de build — found

### 6.1 Permisos

Del inventario de manifest de cada app:

| | Exclusivo de Business | Exclusivo de consumer |
|---|---|---|
| Permiso | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: más `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Ambas apps además solicitan permisos propios de self-broadcast/maps bajo sus respectivos nombres de paquete (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) — estos son equivalentes con nombre de paquete alterado entre sí, no funcionalmente nuevos, y no se cuentan arriba.

(2.27.2.2: 94 entradas `uses-permission` en consumer, 91 en Business; `MIGRATION_CONTENT_PROVIDER` lo solicita Business, mientras consumer lo declara (`protectionLevel=signature`) y lo usa como `readPermission` de sus providers de migración. Los permisos de calendario/alarma exclusivos de consumer son nuevos respecto a esta tabla; su uso es `unknown`.)

Business no solicita recepción de SMS. **Inferred**, no confirmado por código: consistente con que las cuentas de Business se registran más a menudo vía una ruta de Cloud/Business API en lugar de depender de la lectura automática de SMS en el dispositivo para el OTP — pero este razonamiento no está verificado contra ningún código de flujo de registro en esta pasada.

Movimiento de permisos a lo largo de la serie (`found`):

| Par | Solo consumer | Solo Business |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (migración de consumer a Business) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (push de Amazon Device Messaging) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` ahora en ambos; ADM desaparecido | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | igual que 2.26.49.6 | igual que 2.26.49.6 |

### 6.2 Componentes de manifest

| Par | Solo Business | Solo consumer |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 activities, 3 receivers): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, más `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 activities, 9 services, 6 providers, 2 receivers); ~78 de las activities son `payments.*` (India UPI etc.), probablemente desfase de build más empaquetado de variante, causa `unknown` |
| 2.27.2.2 (1,123 consumer vs 1,305 Business en total) | 306: ads `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, consumer `payments.indiaupi.*`, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- `<service>` solo de Business: ninguno en 2.26.37.6 y 2.26.39.3; `PKG.accountlinking.ipc.service.SmbLinkingService` (exportado, acción `com.whatsapp.w4b.wfl.OPERATION`) desde 2.26.49.5. Análogo en consumer: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) más el `QuickSendsContactsProvider` exportado (`com.whatsapp.qs.contacts`). Solo consumer en 2.27.2.2: 6 services (incl. `WaAccountsCenterService`, services de Garmin/WearOS, `ACDCRegistrationService`, `CLRemoteServiceImpl`) y 9 providers (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); providers solo de Business: 0.
- `<receiver>` solo de Business (6 en 2.27.2.2): receivers de alarma de marketing/premium programados, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. En 2.26.37.6/39.3 solo se vieron los receivers de alarma y un receiver de recordatorio de configuración de coexistencia.
- Otros componentes exportados solo de Business (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Puntos de entrada del gestor de anuncios (solo nombres, presentes en el manifest de Business en 2.26.37.6 y de nuevo en 2.27.2.2, 0 coincidencias en consumer): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; activities de `bizdatasharing` `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity`. Cuerpos de clase no verificados.
- Deep links: Business `whatsapp-smb://` tiene 61 hosts, consumer `whatsapp-consumer://` 58; los 58 hosts compartidos son los mismos; solo Business: `customer-manager`, `r`, `sso`; consumer no tiene extras. Ambos manifests llevan entradas `override-abprops` y `whatsapp://bugbash` (§11.3). Exactamente una entrada de datos `whatsapp-smb://biz-ai-hub`.
- Permisos de Orbit `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): en 2.27.2.2 el manifest de consumer declara `OrbitMessagesProvider`, `OrbitSsoProvider` y un token `permission.SSO`; el token `MESSAGES` no se encontró (`unknown`). Los permisos de wearables de Meta `com.facebook.wearable.companion.fbpermission.APP_LINKS` y `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` están en el manifest de consumer.

Amazon Device Messaging (ADM): solo consumer en 2.26.38.10 (`assets/api_key.txt`, componentes de manifest `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, los dos permisos ADM de 6.1; las 5 clases wrapper bajo `com/whatsapp/infra/push/adm` extienden `ADMMessageHandlerBase` y se compilaron en ambas variantes, así que la compuerta fue asset + manifest + permiso, no la presencia de clases). En 2.26.49.6 y 2.27.2.2 ausente de ambos manifests, `api_key.txt` ausente en ambos (la única coincidencia "amazon" es una entrada `<queries>` de `in.amazon.mShop.android.shopping`, en ambos).

### 6.3 Assets

| Lado | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Solo Business | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | sin cambios; `mediatemplate/` contiene 14 archivos (`template_list.json` más SVGs) |
| Solo consumer | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (solo 38.10) | `app_modules/contents` existe en ambos; solo consumer es su conjunto `i18n_*.json` (incl. `i18n_de.json`) más configs `npu_sr_qnn*` (v68 a v81); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), `cl-*.properties` de nivel superior, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

APKs divididos en 2.27.2.2 (`base.apk` solo: consumer 175,199,550 B, Business 194,612,605 B; split arm64 17 MB / 16 MB, xxhdpi 2.6 / 2.9 MB, `i18n_de` de consumer 0.4 MB). Los tamaños de 2.26.37.6 (~148 MB / ~167 MB) presumiblemente eran tamaños de instalación completa y no son comparables (`unknown`).

### 6.4 Flags a nivel de build (2.27.2.2, ambos builds) — found

- `android:debuggable="false"`, `allowBackup="true"`, sin `testOnly`, sin clase `BuildConfig` en ninguno de los dos árboles; las compuertas por tipo de build están compiladas fuera o se verifican en runtime (p. ej. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` con bytes idénticos en ambos: `base-config cleartextTrafficPermitted="true"` con anclas de confianza del sistema más `certificates src="user" overridePins="true"` (`overridePins="true"` re-verificado en ambos árboles); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` con clear-text desactivado; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` con clear-text desactivado y un pin-set SHA-256. Si `overridePins` en anclas de usuario debilita los dominios con pin: `inferred` a partir del XML, no probado.
- `<queries>` lista `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` en ambos (companion de pruebas de Play Billing); no se encontró ninguna ruta de código que habilite el override de facturación en release (`unknown`).

---

## 7. Nota Baileys / velowa

Casi nada de la superficie de este informe es alcanzable desde un cliente vanilla de WhatsApp Web (velowa o cualquier implementación del protocolo Noise/multi-dispositivo):

- Los catálogos `mex`/`wamo` son **idénticos** a los de consumer (2.27.2.2: siguen idénticos) — nada específico de Business que añadir ahí; cualquier cliente de WA Web ya tiene los mismos doc_ids.
- Las 215 (2.27.2.2: 230) ops de `facebook-schema` (§5.3) son la verdadera superficie GraphQL específica de Business, pero son flujos conducidos por la UI de la app **Business** (edición de catálogo, creación de anuncios, coaching/MAIBA, onboarding de coexistencia, autenticación de agente) con compuerta detrás del propio estado de cuenta de la app Business y, en varios clústeres, enteramente detrás del lado servidor de la WhatsApp Business API/Cloud API (coexistencia, facturación, cuentas de anuncios). Un cliente de WA Web que hable el protocolo multi-dispositivo ordinario no tiene ninguna ruta hacia la mayoría de estas — no son funciones de protocolo de cable en absoluto, son llamadas REST/GraphQL que hace la propia UI de la app Business contra el backend de la plataforma de negocio de Meta.
- La superficie React Native de creación de anuncios / facturación (§3, §3.1) es solo UI de la app Android (pantallas JS embebidas renderizadas por `libreactnative.so`); nada de ella viaja sobre el protocolo de cable del chat.
- La única área con alguna relevancia de protocolo multi-dispositivo es la coexistencia (`coexistence`/`connectedaccounts`/`linkedaccounts`), cuya representación de dispositivo/sesión está cubierta por la documentación existente en `WA_MANAGED_ACCOUNT.md` §9.3 y `WA_LINKED_DEVICE_PAIRING.md` (tipo de cuenta `HOSTED`, id de dispositivo 99, `platformType` 23/25-27) — esa parte ya es tan lejos como puede llegar una vista solo del lado cliente.

En resumen: este informe es útil para entender qué *contiene* la APK de Business, no como fuente de nueva superficie de protocolo de cable para velowa.

---

## 8. Lo que este informe NO ha verificado

| Vacío | Por qué | Seguimiento necesario |
|---|---|---|
| Diff de proto/wire-schema entre las dos apps | **2.27.2.2: parcialmente cerrado, ver §8.1.** 2.26.45.x: `unknown`, no inferred-same. La etapa proto del pipeline de reconstrucción no corrió para ninguno de los dos builds (`protoc_ok=False` en ambos lados); la extracción proto más profunda usada en otra parte de esta pasada de actualización de versión (1089 mensajes, salida 0 de `protoc`) corrió solo contra el decompile jadx preexistente de consumer — no existe un decompile equivalente para `com.whatsapp.w4b` en este workspace. Producir uno necesita una corrida jadx de APK completa, prohibida por la regla de seguridad dura de esta sesión (bloqueó previamente la máquina de análisis). Evidencia ausente no es evidencia de ausencia. | Una extracción jadx de una sola clase o un solo DEX acotada solo a las clases de mensaje/proto (no un decompile de APK completa) |
| Qué función(es) se renderizan a través del stack de React Native exclusivo de Business | Solo correlación de nombre de paquete/biblioteca (`adscreation/lwi/react/*` es la coincidencia de nombres más fuerte, pero no confirmada). 2.27.2.2: la tabla de 19 rutas es toda de facturación (§3.1); el contenido no enrutado del bundle sigue desconocido | Decompile acotado de las clases `com/whatsapp/adscreation/lwi/react/*` |
| Clúster de paquetes exclusivo de consumer (282 rutas) | 2.27.2.2: 14 raíces listadas en §2.3. 2.26.45.x: no agrupado temáticamente en esta pasada — prioridad menor dado el encuadre de la tarea en la superficie exclusiva de Business | Una pasada dedicada sobre el diff de las 282 rutas |
| **Valores** de doc_id de `www`/`facebook-schema` | 2.26.45.x: solo se diferenciaron los **nombres** de op. 2.27.2.2: hecho, ninguna op compartida difiere (§5) | ninguno para 2.27.2.2 |
| Lista de bibliotecas nativas de Business para 2.27.2.2 | superpack `libs.so` no extraído para el build de Business (§4) | Extracción por oráculo de dispositivo/Frida del `libs.so` de Business |
| Lista completa de 215 ops / variables / formas de respuesta de `facebook-schema` | La agrupación es solo por palabra clave de nombre; no se intentó recuperación de call site ni de campo de respuesta | Rastreo de call site dirigido por clúster, como se hizo para las ops MEX de otros informes |
| Conteos por tema de `facebook-schema` y qué ops solo de Business son nuevas desde 2.26.49.5 | 2.27.2.2: conteos no recalculados (§5.4); listas de assets de 2.26.45.7 / 2.26.49.5 no conservadas | Re-agrupar el asset de 2.27.2.2; conservar el catálogo de cada build en el research archive |
| Strings nativas de Business y payloads de superpack | Las bibliotecas nativas de Business están dentro de `libs.so` (superpack) y no se extrajeron; solo `Libs/` de consumer (§4.1) | Extracción por oráculo de dispositivo/Frida |
| Contenido del bundle Hermes (`WhatsAppSMBAndroidBundle.js.hbc`) | solo hojeado con `strings` (nombres de módulo de UI RN/Relay/Billing/Comet); bytecode no desensamblado; no se evaluó ningún toggle `__DEV__` más allá del propio del framework | Desensamblado de Hermes |
| Handler de la ruta `override-abprops` (`0x9a`), binding DI de `menuitem_debug_new` y `Email Debug logs` | no rastreados (§11.3, §11.1) | Rastrear el handler de la ruta y el grafo DI |
| Nombres de AB-props para 115 códigos solo de Business y 90 solo de consumer; props entero/string/JSON | no están en el catálogo legacy 2.26.35.8; solo se enumeró el lector booleano; los wrappers alrededor del lector no se escanearon (los conteos de uso son una cota inferior) (§12) | Re-derivar nombres desde el catálogo 2.27.2.2 |
| Paridad de codificación de nodo/stanza y esquema de ID en 2.27.2.2 | solo se re-verificó la paridad de `doc_id` (§10) | Comparar el diccionario de tokens de binary-node y los handlers de `w:biz_utils` |
| Cualquier valor por defecto o del lado servidor de una función con compuerta | solo estático; sin ejecución en dispositivo ni servidor | Prueba en runtime (ninguna hecha) |

### 8.1 Diff de proto, consumer vs Business 2.27.2.2 — estructura found, significado inferred (2.27.2.2)

- Extracción del research archive (`Tools/proto-extractor/research/2.27.2.2*`): consumer 1,102 mensajes / 256 enums, Business 971 mensajes / 256 enums, ambos `protoc` OK. `found`.
- Coincidencia de firma independiente del nombre (`diff_versions.py`: número de campo, tipo, label), corrida consumer → Business sobre 969 clases de Business con campos (1,099 de consumer): **944 idénticas**, 14 cambiadas (similitud >= 0.6), 11 sin pareja; 70 clases de consumer no tienen pareja en Business. Dirección inversa: 1,016 idénticas, 28 cambiadas, 55 clases de consumer sin pareja, 13 clases de Business sin pareja en consumer.
- Las 14 filas cambiadas son sobre todo campos `configOverrides`/de tipo map re-normalizados por el extractor (la NOTE del research archive indica revisar esas filas antes de llamarlas cambios de cable) más `F12` (`loggingContext`, `providerContext`). Las 11 clases de Business sin pareja no llevan campos con nombre propio de Business (envolventes de solicitud/respuesta de agente IA con `configOverrides`, lista de revocación `UiM`, id de usuario de música `F0K`, tarjetas de tarea `P1w`/`P20` y algunos maps de 1-2 campos). Los ids de clase son solo localizadores de 2.27.2.2.
- Conteo de campos del wrapper `Message` (el mensaje contenedor de nivel superior): 110 en ambas variantes en 2.26.37.6 (proto de Business extraído de su propio decompile), 119 en ambas en 2.26.49.6 / 2.26.49.5 y en 2.27.2.2 (número de campo máximo 142; listas de números de campo y de nombres idénticas entre variantes; ids de clase del wrapper `NEH`/`FHH` en 2.26.49, `C0260DAz` consumer / `C0175CTq` Business en 2.27.2.2). Totales en 2.27.2.2: consumer 1,102 mensajes + 256 enums, Business 971 + 256. Ningún tipo de mensaje de cable exclusivo de Business a nivel de `Message` en ningún par (`found`).
- Lectura: el schema de cable de Business es un casi-subconjunto del de consumer; no se identificó ningún mensaje proto exclusivo de Business. Esto es **inferred** por coincidencia estructural (una firma genérica de pocos campos puede coincidir por casualidad); no es un diff semántico campo a campo y nada se ejecutó en vivo.

---

## 9. Distinciones clave

| A | B |
|---|---|
| **App** WhatsApp Business (`com.whatsapp.w4b`) — una APK distinta con su propio conjunto de paquetes, este informe | **API / Cloud API** de WhatsApp Business — hospedaje/relevo del lado servidor de los mensajes de un número de negocio; sin APK de cliente dedicada, señalizada en cualquier cliente vía campos de certificado de nombre verificado (`WA_MANAGED_ACCOUNT.md` §9) |
| Paquetes `coexistence`/`connectedaccounts`/`linkedaccounts` de la app Business — la propia UI de la app para puentear hacia un proveedor de Cloud API | Banners de coexistencia `business_state_id` vistos por el cliente de un **interlocutor** (consumer o Business) cuando un número de negocio corre tanto la app como la API a la vez (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — la propia cuenta **consumer** de un menor bajo supervisión parental | App Business — la cuenta de un negocio, concepto enteramente no relacionado, sin superposición de código/schema |
| Catálogos de doc_id `mex`/`wamo` — conjuntos de nombres de op byte-idénticos en ambas apps | Catálogo de doc_id `facebook-schema` — 215 ops existen solo en Business; aquí es donde realmente vive la superficie GraphQL específica de Business |
| **Visualización** de catálogo/perfil/etiquetas — raíces de paquete compartidas, presentes también en consumer (así un usuario consumer puede navegar el catálogo de un negocio) | **Edición** de catálogo/perfil/etiquetas — raíces de paquete exclusivas de Business (el lado de escritura al que solo el negocio mismo puede llegar) |

---

## 10. Paridad a nivel de cable entre versiones — found

En la capa XMPP binaria las variantes son casi idénticas en todos los pares; la divergencia está en la capa GraphQL/`doc_id` y en el código de la app (§5), no en la superficie de stanzas.

| Aspecto | Hallazgo | Versión |
|---|---|---|
| Namespace solo de Business | exactamente uno: `w:biz_utils`; ningún namespace solo de consumer | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Conteo de literales de namespace (escaneo `const-string` del smali, cota inferior) | consumer 30 / Business 31 (2.26.37.6, 2.26.39.3); consumer 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` ya no es un literal en ninguna de las dos apps) | por par |
| Clase portadora de `w:biz_utils` | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); los ids de clase rotan | por par |
| Atributos de `w:biz_utils` | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (id fiscal de Brasil), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` y acciones `w:pay` `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` no se re-grepearon allí (`unknown`) | por par |
| Propósito de `w:biz_utils` | IQ de utilidad de pago/onboarding de Business; `inferred` a partir de nombres de atributo, no verificado en runtime | todas |
| Namespaces IQ de negocio compartidos | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (y `w:biz:p2b_report` hasta 2.26.39.3): consumer los envía para interactuar con cuentas de negocio; Business no gana ningún protocolo de stanza privado de catálogo/pedidos, los flujos de catálogo/pedidos corren sobre estos más GraphQL | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` re-confirmados en 2.27.2.2 |
| Contenedor `Message` | 110 campos en ambos (2.26.37.6), 119 en ambos (2.26.49.x, 2.27.2.2); los tipos de comercio (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) ya existen en el proto de consumer | ver §8.1 |
| Framing de binary-node, diccionario de tokens | código compartido y nativos compartidos empaquetados en superpack, así que no se observó divergencia en la capa de nodo; no re-verificado en 2.27.2.2 (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| IDs | `mex`/`wamo`/`_client-persist` idénticos byte a byte (§1.1); las ops compartidas de `www`/`facebook-schema` tienen 0 diferencias de `doc_id` en 2.27.2.2; esquema de id de stanza/JID: ninguna diferencia vista en 2.26.37.6 | por par |

Conjunto `xmlns` de consumer en 2.26.37.6 (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report` no estaban listados en el topic de namespaces `2.26.20.8` más antiguo del research archive; si son nuevos o simplemente no estaban listados antes es `unknown`.

---

## 11. Superficies de desarrollador, debug, mock y beta — found (2.27.2.2)

Diff estático de smali/res/manifest/assets de ambos builds 2.27.2.2 (consumer 310,408 vs Business 321,946 valores `const-string` únicos, diferenciados y filtrados por `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`; diff de ids de `res/values/strings.xml` y `public.xml`). Todo es `found` salvo indicación; nada se ejecutó en un dispositivo ni servidor, así que cada "default" es el default del código, no un valor observado. Los ids de clase (`X/...`) son localizadores de 2.27.2.2; los ids `X/` de Business y de consumer no están relacionados.

### 11.1 Superficies solo de Business

| Superficie | Evidencia (2.27.2.2) | Default / alcanzabilidad |
|---|---|---|
| `DevSettingsActivity` de React Native ("Debug Settings") | manifest `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, sin intent filter, sin referencia salvo el manifest; `PreferenceActivity` con `js_dev_mode_debug` (default true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host`; gestor de dev-support de RN con stub (`ReactHostImpl` `X/YpI` solo registra `DevSupportManager.onNewReactContextCreated()`); el efecto de las prefs es `inferred` | no alcanzable; código muerto |
| Módulo sandbox de RN `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; `getSandbox(Callback)` / `setSandbox(String)` invocables desde JS, guarda `sandbox_subdomain` (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, máx. 253 caracteres), el constructor usa por defecto `facebook.com` / `graph`; el propósito (apuntar la Graph API a un host sandbox de desarrollo de Meta) es `inferred`; si la capa de red lo lee: `unknown` | desactivado (vacío); activación por llamada JS o edición de prefs |
| Hooks de debug del framework RN | prop `webviewDebuggingEnabled` de `ReactWebViewManager`, `FORCE_RTL_FOR_TESTING` de `I18nUtil`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, string `okhttp3.mockwebserver.MockWebServer` | inertes, no conectados a la UI |
| Datos mock de Insights | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); enum `X/N2J` `LIVE`/`MOCK`; extras de intent `initial_data_mode` (null = LIVE), `metric_ids`; MOCK termina en `IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); strings del selector de fuente de datos `Choose data source` / `Live data` / `Mock data` en `X/OSk`, mostrado cuando `InsightsOverviewActivity.A09` es false (`A09` de `X/NRi.A00()`); condición que muestra el selector en release: `unknown`; ids `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` solo de Business | LIVE; MOCK inutilizable en release |
| Escenarios mock de "Organize your day" en Business Home | tarjetas hardcodeadas de `X/Nzq` `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` con deep links (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); superficie `X/NB6` `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` añade una variable `mock_scenario` a la solicitud GraphQL (log `section filters recognized, mock scenario requested: `); setter `unknown` (sin llamador de UI) | desactivado; se usa la ruta QP real |
| Maiba "Test your AI" / modo demo | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ fragments `CustomPrompt`, `Feedback`, `SimulationStatePollingManager`); enum de entrada `TEST_YOUR_AI` (`X/4Vy`); ids `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; ops de respaldo `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); fixtures locales `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` con chat de muestra hardcodeado | con compuerta de servidor; compuerta AB/QE no resuelta; props de nombre legacy relacionadas `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), default false |
| Rutas mock de deep link de Maiba | enum de rutas `X/4UO` para `whatsapp-smb://biz-ai-hub...` (handlers `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` junto a rutas de producción (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` lee los query de URI `mock_scenario`, `section_ids` | una entrada navegable `biz-ai-hub`; si release respeta las rutas mock: `unknown` (handler no rastreado) |
| Flujo demo de Google Business Profile | strings `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; pantalla Compose `X/OIq` (`google_place_id_field`, `mock_locations_button`); activities `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; leerlo como un flujo sustituto sin terminar es `inferred`; la prop con nombre más cercana `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (default false) | compuerta `unknown` |
| Menú oculto "Debug IG Native Auth" | `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`) en el menú de `ConnectedAccountsActivity`; ningún smali referencia el id; autenticación nativa de Instagram `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, default false) leída en `IgNativeAuthViewModel$loadAccounts$1` e `IgNativeAuthLauncherImpl` (verificado); `SetIGWALinkNativeAuthMutation`, extra `force_linked_account_refresh` | ítem de menú muerto |
| Menú "Email Debug logs" | `X/8D7` añade el ítem de menú id 3 cuando un campo `Optional` de Guava (`A0B`) está presente; string ausente en consumer; presencia en DI desconocida (se asume ausente) | `unknown` |
| SharedPreferences de debug (solo lecturas, sin escritor encontrado) | `debug_skip_first_send_delay` (carrusel "For you" de Broadcast, `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (default true; la encuesta de calidad CTWA `CtwaQualitySurveyViewModel$loadQualitySurvey$1` construye una encuesta placeholder `[Debug]`; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` default false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, fuerza el precheck de resultados detectados como no elegible); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, dirigido por servidor: `inferred`) | configurables solo por un build debug, edición root/de archivo o prefs empujadas por el servidor |
| Rutas BUAT de facturación | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` parecen rutas de prueba; leer "BUAT" como "business user acceptance test" es `inferred` (§3.1) | en el conjunto RN enrutado |
| Puntos de entrada exportados solo de Business | `SmbLinkingService` (acción `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exportados |

### 11.2 Superficies solo de consumer

| Superficie | Evidencia (2.27.2.2) | Default |
|---|---|---|
| Almacén de debug de backup/sync de Labyrinth | paquete `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); ops `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; archivo SharedPreferences `labyrinth_debug` (`X/R0l`), solo se registraron nombres de clave: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; enum `enabled_feature` `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` registra `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`; `debug_toasts_enabled` hace que `LabyrinthSyncJob` muestre toasts | todo desactivado; ningún escritor de UI encontrado |
| Caravan (eSIM / planes) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), receiver `caravan.esim.EsimDownloadReceiver` (acciones `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), host de deep link `caravan` bajo `whatsapp://`, 11 ops `Caravan*` | compuerta `unknown` (parece con compuerta de servidor/AB) |
| Wearable Hera / ARCI (gafas inteligentes) | props de nombre legacy: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, código en `X/F6u`, vínculo `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); strings `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` se enlaza a `com.facebook.stella`, recurre a `com.facebook.stella_debug` solo cuando la app está firmada en debug (`Release app; not trying debug servers`) | la firma de release nunca prueba el servidor debug |
| Herramientas de prueba de India UPI / pagos | `psp_test_tool_enabled` (`X/JMY`), menú `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, default false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, default **true**, `IndiaUpiSimVerificationActivity`); string `IndiaUpiMpinDebugActivity` (ambos builds); `FBPAY_DEBUG_PIN` solo un valor de enum de servidor; Business tiene sus propios `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*`, no se encontró prop UAT | UAT desactivado |
| Hooks de prueba en código de producto | extra `extra_debug_skip_server_call` de `PmaGraduationNuxActivity` (default false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` construye una solicitud con el literal `nbac_mock_appeal_token` (efecto no verificado); `USE_TEST_AGE_SIGNAL` compartido | desactivado |
| Componentes de estado por defecto desconocido | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, acciones `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, exportación de migración iOS (`migration.export.*`, acción `com.whatsapp.intent.action.migrate.ios.START`), regalos de India (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, binding de Garmin ConnectIQ | `unknown` |

### 11.3 Mecanismos presentes en ambos builds

| Mecanismo | Evidencia | Nota |
|---|---|---|
| Activities de herramientas de debug referenciadas por nombre pero **no enviadas** | strings `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; sin clase smali, sin entrada de manifest | existen solo en builds internos; `HomeActivity` y fragments de IA (`X/4yO`, `X/55o`) manejan el id de menú `menuitem_debug_new` (`0x7f0b2add` consumer / `0x7f0b3400` Business) con `Intent.setClassName(..., DebugToolsActivity)`; el ítem de menú se añade en código, qué tipo de build lo añade es `unknown` |
| Registro de strings de herramientas de debug | `X/Wu5` (consumer) / `X/WG8` (Business) mapean claves `DEBUG_TOOLS_*`: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config save/copy/reset/overridden; advertencia "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (servidor on-demand) | UI de herramientas ausente |
| `OsmosisImporterActivity` | extra int `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (default 3) | pantalla inicial del importador de migración de chats |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, label "Backup debug", `exported="false"`, vistas `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; referenciada solo por referencias de función Kotlin `X/K1u` / `X/Gxf` | |
| Diagnósticos de dogfooder | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (prefs `dogfooder_diagnostics_preferences`, eventos `dogfooder_diagnostics_events`, tag `[DogfooderDiagnostics]`); lanzadas desde código; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, default false), no se encontró uso directo del lector así que la compuerta es `inferred` | |
| Managed-account y otras pantallas de debug | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (sin intent filter); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, default false) | |
| Debug de Meta AI incognito / TEE | prefs `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; fila Compose "Incognito use case" (`Default (gtm1/ABProp)` o personalizado; `X/5O0` consumer, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| Grabación de debug de VoIP | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` con `return false` hardcodeado tras tocar `waDebugBuildSharedPreferences` | stub de release, compuerta en compilación |
| Prefs / args de debug | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| UI del programa beta | strings "Join the beta program", "Early access to features", "Leave the beta program?"; ids `beta_optout_button`, `beta_optout_text`, `beta_text` (consumer `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); extras solo de Business: texto de lista de espera "the beta is full right now ... allow more businesses" y tema de soporte "Question about WhatsApp Business (Beta) for Android" | |
| Nudge de dogfood y props de tester interno | `SettingsTabActivity` infla `settings_dogfooding_nudge` (`0x7f0b4025` consumer / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder") cuando `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, default false; verificado en ambos); `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `InAppBugReportingActivity` con `feature_in_development_switch`), todas default false | |
| Bug bash | host de deep link `whatsapp://bugbash` en ambos manifests; strings `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; texto "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; parser `X/Hsh` (consumer) / `X/Eic` (Business) | |
| Deep link `override-abprops` | `whatsapp-consumer://override-abprops` y `whatsapp-smb://override-abprops`; ambos parsers mapean el host al código de ruta `0x9a` con un entero de punto de entrada; no se encontró el handler que consume `0x9a` | disponibilidad y carácter solo-interno `unknown` |

AB props de estilo dev compartidas (leídas en ambos builds, catálogo legacy default false salvo indicación; el valor vivo por cuenta está en el servidor, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (default true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (default true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Funciones exclusivas de Business con compuerta de servidor, desactivadas por defecto — found (2.27.2.2)

El código está presente (`found`); "desactivado por defecto" es el default del código leído del `target_default` del catálogo AB legacy 2.26.35.8 (nivel `inferred` en 2.27.2.2); el estado real por cuenta es `unknown`.

Método: los booleanos se leen mediante `->A1J(I)Z` en el lector MobileConfig (`LX/07T` consumer, `LX/07G` Business); se extrajo cada constante entera que se le pasa: consumer 4,548 códigos, Business 4,796, solo Business 546, solo consumer 298, compartidos 4,250; nombres de `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`, 115 códigos solo de Business y 90 solo de consumer no tienen nombre allí. Las props enteras, string y JSON no se enumeraron; los wrappers (`A0I`/`A0F`) no se escanearon, así que los conteos son una cota inferior.

| Función | Evidencia | AB props (nombres legacy, default) |
|---|---|---|
| Agente de IA (Maiba / Meta Business Agent) | 53 componentes de manifest `maiba.smb.*` (conexión gdrive, repositorio de conocimiento, hub de partners, inicio de pagos, calendario 1p, reglas, coaching, exportación de historial de chat, revisión de chats, conexión muse); ~46 ops coincidentes (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: todas false |
| Business Broadcast / Premium Messages | activities `marketingmessage*`, `marketingmessagemanagement` (presupuesto `BbPro*`, límites de mensajería, verificación, audiencias personalizadas) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; default true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, interactividad `SMBA_PREMIUM_MESSAGES_*`, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Anuncios (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Coexistencia (app Business + Cloud API/BSP) | `coexistence.*`, ops `Coex*`, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; del lado consumer `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (código solo de consumer, false) |
| Agentes multi-dispositivo | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), props de asignación de chat: false |
| Catálogo / pedidos / checkout / citas / páginas | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| Directorio de negocios "Project Waldo" | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Handoff Windows/XDR | código solo de Business | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| UI de reach-out timelock, cuentas de negocio protegidas, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Props solo de Business de sabor dev | lectores verificados en 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, repositorio bizalerts `X/5kd`), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); también `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), muchos kill-switches | default false salvo indicación |

Verificación código-a-comportamiento: siete códigos verificados puntualmente en 2.27.2.2, `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) y `0x5926`, `0x1128` (ambos builds; `0x278f` y `0x82a` también se leen en `SettingsTabActivity`), todos coincidieron con sus nombres legacy; un mismo código aún pudo haberse reutilizado (`inferred`).

---

## 13. Resumen

Confirma la forma esperada de entrada — catálogo, perfil de negocio/verificación, etiquetas, respuestas rápidas/saludo/mensajería de ausencia, el clúster de autenticación de agente/multi-dispositivo en código exclusivo de Business, con la mitad de visualización/display de cada uno compartida con consumer — y añade dos hallazgos no anticipados:

1. **`facebook-schema` es donde realmente vive la superficie GraphQL específica de Business** (215 ops exclusivas de Business: coach IA/base de conocimiento, MAIBA, lead-gen, agente de autenticación, coexistencia, anuncios CTWA, ops de escritura de catálogo, difusión de marketing, facturación), no los catálogos principales `mex`/`wamo`, que son conjuntos de nombres de op byte-idénticos entre las dos apps.
2. **Business empaqueta un stack completo de React Native + Fresco** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`) enteramente ausente de consumer, tanto a nivel de paquete como de biblioteca nativa — más plausiblemente respaldando las pantallas de creación de anuncios, pero el límite exacto de la función no está confirmado sin un decompile acotado.

El diff de proto/wire-schema no se pudo hacer en esta pasada (§8) y se registra como unknown, no inferred-same.

**Actualización 2.27.2.2:** la forma se mantiene. La superficie exclusiva de Business creció (53 raíces de paquete exclusivas, 230 ops de `facebook-schema`; `maiba` es ahora una raíz compartida con una clase de consumer), `mex`/`wamo` siguen idénticos (260/22 ops) y ninguna op compartida difiere en `doc_id`. La tabla de rutas RN es toda de facturación (19 rutas, §3.1). Una comparación de proto independiente del nombre encuentra 944 de 969 clases de Business estructuralmente idénticas a las de consumer (§8.1, casi-subconjunto inferred). Las bibliotecas nativas de Business no se re-diferenciaron (§4). Re-verificado en 2.27.2.2 excepto §4.

**Actualización a lo largo de versiones (2.26.37.6 a 2.27.2.2):** a lo largo de cinco pares de builds `mex`/`wamo`/`_client-persist` nunca divergen, la superficie `facebook-schema` solo de Business crece monótonamente (188, 197, 215, 223, 230 ops) con el crecimiento en ops de IA/agente, Broadcast Pro y CTWA (§5.4), las raíces de paquete solo de Business crecen 44, 43, 48, 53 mientras las raíces solo de consumer rondan 9-14 con `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` entrando y saliendo de los conjuntos exclusivos (§2.4), el contenedor `Message` es idéntico en ambas variantes con 110 campos (2.26.37.6) y 119 (2.26.49.x, 2.27.2.2) y `w:biz_utils` sigue siendo el único namespace solo de Business (§10), y el manifest incorporó un service exportado solo de Business (`SmbLinkingService`) desde 2.26.49.5 (§6.2). Las superficies de desarrollador/debug están en su mayoría muertas o con stub de release en ambos builds (`debuggable="false"` en ambos; `DevSettingsActivity` de RN de Business sin referencias, MOCK de Insights lanza excepción en release, `DebugToolsActivity` referenciada pero no enviada, §11); las funciones de Business con compuerta de servidor (Maiba, Broadcast Pro, Meta Verified, CTWA, coexistencia) se envían con defaults de código desactivados y estado vivo desconocido (§12). Todo es estático (`found`/`inferred`); nada fue `tested`.
