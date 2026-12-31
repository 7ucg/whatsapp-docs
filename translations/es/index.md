<!-- src-sha1: d4fa0213e5fe9e344fa5319eb75f8e8d1db3b6df -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Documentación de ingeniería inversa de los componentes internos de **WhatsApp Android**. Análisis estático del APK, sin interceptación de tráfico.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Sistema de Bans](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    Ciclo de vida de WFAC, BizIntegrityQuery, marcado como sospechoso, señales de spam, prevención.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Tokens de atestación anti-spam, sincronización de NctSalt, stanzas, campos proto, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    JIDs de bots, campos proto, protocolo de solicitud/respuesta, por qué falla Baileys.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reportes](WA_REPORTING.md)**

    ---

    Tipos de reporte, stanza spam_list de SMAX, 97 valores de spam_flow, tokens de reporte, flujo de bloqueo.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Integridad del Cliente](WA_CLIENT_INTEGRITY.md)**

    ---

    Atestación de Keystore, Play Integrity, WASafe, flags de telemetría, qué se envía.

    `APK 2.26.41.6`

-   :material-link-variant: **[Emparejamiento de Dispositivos Vinculados](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    Flujos de QR y código de emparejamiento, identidad firmada ADV, lista de dispositivos, desvinculación.

    `APK 2.26.41.6`

-   :material-at: **[Nombre de Usuario](WA_USERNAME.md)**

    ---

    Operaciones de nombre de usuario, clave de nombre de usuario, relación con LID, doc_ids de w:mex.

    `APK 2.26.41.6`

-   :material-lock-check: **[Seguridad de la Cuenta](WA_ACCOUNT_SECURITY.md)**

    ---

    Inicio de sesión con contraseña (envoltorio #PWD_WA), PIN, correo de recuperación, passkeys, dispositivos de confianza, OPAQUE nativo.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Registro](WA_REGISTRATION.md)**

    ---

    Registro de número de teléfono en Android sobre la API HTTPS /v2/*: tabla de endpoints de 2.27.2.2, métodos y selección de OTP, campos de request/response por endpoint, 46 motivos de error, campos de espera, comprobaciones de dispositivo, key bundle, entrega por push y doc_ids de mex.

    `APK 2.27.2.2`

-   :material-sync: **[Sincronización de Estado de la App](WA_APPSTATE_SYNC.md)**

    ---

    Colecciones de syncd, patches y snapshots, MACs y LTHash, compartición de claves, 96 acciones de sincronización.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd sobre TCP, handshake Noise XX, ClientPayload, codificación binaria de nodos, backoff de reconexión, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Tigon](WA_TIGON_TRANSPORT.md)**

    ---

    Stack HTTP/MNS Tigon de Meta y gateway DistribGW en WhatsApp: familias de clases, TigonHttpClientConfig, el nuevo DGWTigonService y libdgw-tigon-service.so, canal Tigon Noise, relays OHTTP, libtigon-ue-reporter, enrutamiento vs chatd.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Notificaciones Push y Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    Registro push de FCM y Meta FBNS, manejo de tokens y claves de payload, los IQ de configuración urn:xmpp:whatsapp:push, tipos de push entrantes, OTP de registro entregado por push y la eliminación de Amazon ADM en 2.27.2.2.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Señalización de Llamadas](WA_CALL_SIGNALING.md)**

    ---

    Stanzas de llamada, oferta y clave de llamada, rekey, ruta de relay y medios, llamadas grupales, enlaces, registro de llamadas.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Subida de Medios](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URLs de subida y descarga, claves de medios HKDF, AES-CBC + HMAC, reanudación y reintento, códigos de resultado, hardening nativo.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    Stanza USync, 4 modos, 10 contextos, 30 tipos de sincronización, sincronización de contactos y dispositivos, mapeo de LID.

    `APK 2.26.41.6`

-   :material-account-group: **[Historial de Grupo](WA_GROUP_HISTORY.md)**

    ---

    Paquete de historial para nuevos miembros, sincronización de historial de dispositivos companion, modos de direccionamiento, límites.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Listas de Difusión](WA_BROADCAST_LISTS.md)**

    ---

    IQs de lista w:b, fan-out, cuota mensual, bans por advertencia de spam, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[Analíticas WAM](WA_WAM_ANALYTICS.md)**

    ---

    Modelo de eventos WAM, 4 canales, subida de w:stats, estadísticas privadas, eventos diarios, formato de buffer.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Tablas de flags (21,424 ids), MobileConfig, sincronización de props, almacenamiento, overrides, catálogo de flags.

    `APK 2.26.41.6`

-   :material-database: **[Almacenamiento Local](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db y wa.db, tablas clave, prefs, cachés, backups, rutas de borrado al cerrar sesión.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[Raíz de Datos de la App de WhatsApp](WA_APP_DATA_ROOT.md)**

    ---

    Mapa archivo por archivo del directorio de datos privado de la app: estructura multicuenta, familias de shared_prefs, las 19 bases de datos, files/, cache/ y directorios pequeños con escritor, ciclo de vida y sensibilidad, solo estructura.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Almacenamiento Local: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Catálogo completo de shared_prefs: mecanismo de factory, archivos por área con propietario/origen, familias de claves y tipos, prefs de credenciales (solo nombres), flags de ToS de IA y deriva de 2.26.34.4 a 2.27.2.2.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Almacenamiento Local: Cachés y Telemetría](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    Cachés en el dispositivo (trazas QPL, métricas VoIP, Tigon/watls/Bloks/Flows, medios, WebView) y almacenes de telemetría Falco/Lacrima: ubicaciones, formatos, retención y clases de datos locales, solo estático.

    `APK 2.27.2.2`

-   :material-import: **[Importación de Sesión de Android](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    Almacenamiento de la clave Noise en keystore.xml y descifrado PBKDF2+AES-OFB, mapeo de campos de axolotl.db a un estado de autenticación de dispositivo primario y reverificación de class-ids en 2.27.2.2.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Secretos de Mensaje](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, claves HKDF por caso de uso, reacciones cifradas, encuestas y eventos, extensiones de stanza.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Catálogo de Construcciones Criptográficas](WA_CRYPTO_SCHEMES.md)**

    ---

    Catálogo de las construcciones criptográficas documentadas de WhatsApp (#PWD_WA:11, HKDF de message-secret, claves de medios, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, claves de llamada, crypt15) con parámetros de KDF/cifrado, cobertura de wa-decrypt y niveles de evidencia.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Interoperabilidad de chat con terceros (desactivada): IQs de w:interop, InteropMessage, dominios JID, consentimiento.

    `APK 2.26.41.6`

-   :material-shield-off: **[Evasión de Censura](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, túnel SOCKS de Psiphon, push de desbloqueo, relay de registro, qué está ausente.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[UI Dirigida por el Servidor](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows y WhatsApp Flows, formatos de payload, acciones, seguridad.

    `APK 2.26.41.6`

-   :material-account-off: **[Superficie sin Cuenta](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Pantallas previas al registro, deep links, hosts, identificadores, 97 componentes exportados.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Deep Links e Intents](WA_DEEP_LINKS.md)**

    ---

    Alias DeepLinkActivity, parser y dispatcher, esquemas y hosts de consumidor y Business, compuertas de motivos de rechazo, enlaces bugbash y override-abprops, y las acciones de intent de los componentes exportados.

    `APK 2.27.2.2`

-   :material-web: **[Scripts del Navegador Integrado](WA_IN_APP_BROWSER.md)**

    ---

    Los 16 scripts iabjs_* inyectados en el WebView integrado de WhatsApp: el puente JS unificado protegido por nonce, hooks de autocompletado de login/pago/OTP, telemetría, clases inyectoras nativas, propiedades de seguridad y preguntas abiertas.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Pagos](WA_PAYMENTS.md)**

    ---

    Tipos de mensaje de pago, capa de credenciales India UPI/NPCI CL, doc_ids de GraphQL, manejo de rechazo/error.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Pagos: UPI, Reglas de OTP de NPCI y Common Library](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    Conjunto de assets de NPCI Common Library (plantillas de versión, validación, códigos de error de CL, valores de credType), formatos de bloques de credencial/challenge y el ruleset de 7 reglas de lectura automática de OTP con ambas generaciones de CL, 2.26.34.4 a 2.27.2.2.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Cuenta Administrada](WA_MANAGED_ACCOUNT.md)**

    ---

    Supervisión parental (sponsor/dependent), distinta de la delegación de negocio BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Ver una Vez](WA_VIEW_ONCE.md)**

    ---

    Marcado en proto, aplicación de FLAG_SECURE, job de borrado local, el caso de error unavailable.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Detección de Mods del Cliente](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Superficie de detección de mods/tamper, la sonda genérica de mods ACRA, superficie de ataque de WaEnhancer.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Transparencia de Código](WA_CODE_TRANSPARENCY.md)**

    ---

    JWT de transparencia de código del APK (RS256, certificado de Meta, manifiestos de digest por versión) más el verificador de artefactos Ed25519 independiente libtransparency.so: esquemas, perfiles, claves por id, códigos de resultado.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[Firma del APK y Canal de Lanzamiento](WA_APK_SIGNING.md)**

    ---

    Esquemas de firma de APK v1-v3.1, linaje de un solo firmante WhatsApp LLC/Brian Acton con huellas públicas, source stamp de Google Play, paridad consumidor/Business, constantes del canal de lanzamiento beta y la mecánica de expiración de build compilada de 47 días.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Clientes de Terceros y Mods](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    Compara zapo-js (cliente de protocolo), WAEnhancer (módulo de hooks Xposed) y FaWhatsApp (repack de la familia GB): qué cambia cada uno, qué observa la detección de 2.27.2.2 stock y qué sigue siendo desconocido.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Canales y Newsletters](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Flujo de JID de canal/seguimiento, invitaciones de admin, tipos de mensaje de newsletter, el protocolo IQ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[Encuestas](WA_POLLS.md)**

    ---

    Historial de versiones del mensaje de encuesta (v2-v6), modelo de privacidad de voto, snapshots de resultados, hashing de opciones.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Stickers](WA_STICKERS.md)**

    ---

    Tipos de mensaje de sticker/lottie/pack, intent de pack de terceros y contrato de content-provider.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Eventos](WA_EVENTS.md)**

    ---

    Eventos tipo calendario, respuestas RSVP cifradas, ciclo de vida, modelo de visibilidad.

    `APK 2.26.41.6`

-   :material-link-variant: **[Enlaces de Llamada](WA_CALL_LINKS.md)**

    ---

    Enlaces de llamada para invitados, handshake de link_query/link_join, sala de espera, asignación de JID de invitado, traspaso de relay/clave.

    `APK 2.26.41.6`

-   :material-account-group: **[Grupos y Comunidades](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Estructura de grupo vs. comunidad, `w:g2`/`w:gp2`, catálogo completo de operaciones MEX de grupo+comunidad, invitaciones, configuración de admin, aprobación de ingreso a comunidad.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Cuentas de Organización](WA_ORG_ACCOUNTS.md)**

    ---

    Modelo de entidad de cuenta de organización, flujo de ingreso por enlace de invitación + OTP por correo, operaciones `GraphQlOrgApi`/`OrgEmailCodeClient`, distinción respecto a Managed Account y la delegación de Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Agente de IA Hatch/Muse](WA_HATCH_MUSE.md)**

    ---

    Transporte de VM con gateway Noise atestado, atestación nativa carrier + SEV-SNP, stream noVNC de agent-browser, workspace, identidad/recuperación de PIN Vesta OPAQUE, nivel de pago, veredicto de alcanzabilidad.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[App Business](WA_BUSINESS_APP.md)**

    ---

    Diff estructural del APK Business vs. WhatsApp de consumo — raíces de paquete exclusivas, el stack de React Native, diff de native-libs, asimetría de doc_id de GraphQL/MEX.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Cuentas de Adolescentes](WA_TEEN_ACCOUNTS.md)**

    ---

    Flujo de revisión por parte de padre/tutor sponsor para la cuenta de un menor, modelo de navegación, gate de verificación de edad, resultados de aprobar/rechazar/no se puede revisar.

    `APK 2.26.45.10`

-   :material-numeric: **[Codificación Binaria de Nodos](WA_BINARY_NODE_ENCODING.md)**

    ---

    Codec de stanzas Binary-XMPP por debajo del transporte: flags de frame, tabla de tag-byte, layout de nodo, compresión de strings, codificación de JID, diccionario de tokens v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas XML](WA_XML_STANZAS.md)**

    ---

    Corpus de IQ RPC Smax de Web, dispatch de stanzas server-push, catálogo de namespaces `xmlns` de Android, protocolo VoIP `<call>`, SyncD, emparejamiento companion.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[Namespaces XMPP (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Catálogo completo de namespaces xmlns/IQ de Android agrupados por función, con dirección, verbos, atributos, tokens de notificación, deltas de versión hasta 2.27.2.2 (29 de consumidor, 30 con prefijo de Business) y niveles de evidencia.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Extensiones de Stanza de Mensaje](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Catálogo de atributos y child-nodes de stanza de mensaje, nodos `biz`/`meta`/`bot`/`hsm`/`reporting`, inventario de dispatch de 34 handlers, tabla de uso incorrecto por parte de callers en Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-bug-outline: **[Funciones Beta, de Depuración y Desarrollo](WA_DEV_BETA_FEATURES.md)**

    ---

    Todas las funciones beta, de depuración, de desarrollador, internas y aún no habilitadas en las builds de consumidor y Business: qué hacen, qué las controla (AB props, prefs, intents, build flags), su valor predeterminado enviado y la mecánica del canal beta/expiración.

    `APK 2.27.2.2`

-   :material-code-braces: **[Recuperación del Esquema Protobuf](WA_PROTO_SCHEMA.md)**

    ---

    Cómo se reconstruye el esquema protobuf a partir de RawMessageInfo de protobuf-lite (2.27.2.2: 1102 mensajes de consumidor / 971 de Business), diff independiente de nombres vs 2.26.49.6, deltas por tema, uso de name_map, archivos .proto descargables.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Catálogo de Mensajes de Wire](WA_MESSAGE_CATALOG.md)**

    ---

    Índice generado de los 114 mensajes de wire catalogados: números de campo y tipos proto de Message releídos del proto de 2.27.2.2, campos clave, grupo, nivel de evidencia, conteos de uso, enlaces de documentación, 8 campos sin catalogar.

    `APK 2.27.2.2`

-   :material-source-branch: **[Cambios entre Versiones](WA_VERSION_CHANGES.md)**

    ---

    Registro de cambios por build de la app de 2.26.41.6 vía 2.26.45.10 a 2.27.2.2: paquetes, funciones, deltas de proto, cambios de doc_id, librerías nativas, firma y hechos del canal beta, afirmaciones corregidas.

    `APK 2.27.2.2`

-   :material-graphql: **[Referencia de IDs de Query GraphQL/Mex](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Todos los `doc_id` conocidos en los 6 sistemas de ID de query propios (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), más la divergencia de IDs entre Android y Web.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Referencia de Librerías Nativas](WA_NATIVE_LIBS.md)**

    ---

    Las 89 librerías nativas `.so`: tamaño, exports, procedencia, cobertura de decompilación, propósito inferred/found — cada una con un `.zip` de código fuente reconstruido descargable.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[Metodología y Herramientas de RE](WA_RE_METHODOLOGY.md)**

    ---

    El pipeline de análisis estático detrás de cada reporte: extracción de librerías nativas Superpack sin dispositivo, recuperación de nombres obfuscados, reconstrucción de esquema protobuf, decompilación nativa masiva.

    `APK 2.27.2.2`

</div>

!!! info "Próximamente"
    Pronto llegarán más reportes: nuevos temas y actualizaciones para cada nueva versión del APK.

## Contribuir

¿Encontraste un error, quieres una función, o un tema que ningún reporte cubre todavía? Abre un issue — es la forma más rápida.

[:material-bug: Reportar un error](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Sugerir una función](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Solicitar un tema](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Enlaces

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repositorio](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Registro de cambios](CHANGELOG.md){ .md-button }

## Cómo leer los reportes

!!! success "found"
    Leído directamente en código decompilado del APK.

!!! warning "inferred"
    Derivado del contexto del código o de nombres. No confirmado en runtime.

!!! failure "(2.26.26.4, not re-verified)"
    Trasladado de un APK más antiguo. Trátese como posiblemente desactualizado.

Cada reporte termina con una tabla **Cambios vs. 2.26.26.4**. Los nombres de clase obfuscados (p. ej. `C51530MtC`) cambian con cada build.

## Alcance

- Sistema de bans: ciclo de vida de WFAC, BizIntegrityQuery de GraphQL, niveles de confianza
- Marcado como sospechoso: cuándo, por qué, señales, prevención
- Sistema de reportes: stanzas SMAX, spam_list, tipos de reporte
- Detalles de XMPP: estructuras de stanza, diccionario binario de tokens
- Señales del lado del cliente: dhash, velocidad de mensajes, límites de difusión, WaFA
- Reportes, integridad del cliente, emparejamiento de dispositivos vinculados, nombres de usuario
</content>
</invoke>
