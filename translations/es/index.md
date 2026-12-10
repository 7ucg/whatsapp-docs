<!-- src-sha1: fc8a72cc6a0b2175778aea2e6a4ee1fbf38be47c -->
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

-   :material-sync: **[Sincronización de Estado de la App](WA_APPSTATE_SYNC.md)**

    ---

    Colecciones de syncd, patches y snapshots, MACs y LTHash, compartición de claves, 96 acciones de sincronización.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd sobre TCP, handshake Noise XX, ClientPayload, codificación binaria de nodos, backoff de reconexión, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Señalización de Llamadas](WA_CALL_SIGNALING.md)**

    ---

    Stanzas de llamada, oferta y clave de llamada, rekey, ruta de relay y medios, llamadas grupales, enlaces, registro de llamadas.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Subida de Medios](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URLs de subida y descarga, claves de medios HKDF, AES-CBC + HMAC, reanudación y reintento, códigos de resultado, hardening nativo.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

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

-   :material-key-chain-variant: **[Secretos de Mensaje](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, claves HKDF por caso de uso, reacciones cifradas, encuestas y eventos, extensiones de stanza.

    `APK 2.26.41.6`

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

-   :material-credit-card-outline: **[Pagos](WA_PAYMENTS.md)**

    ---

    Tipos de mensaje de pago, capa de credenciales India UPI/NPCI CL, doc_ids de GraphQL, manejo de rechazo/error.

    `APK 2.26.41.6`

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

-   :material-binary: **[Codificación Binaria de Nodos](WA_BINARY_NODE_ENCODING.md)**

    ---

    Codec de stanzas Binary-XMPP por debajo del transporte: flags de frame, tabla de tag-byte, layout de nodo, compresión de strings, codificación de JID, diccionario de tokens v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas XML](WA_XML_STANZAS.md)**

    ---

    Corpus de IQ RPC Smax de Web, dispatch de stanzas server-push, catálogo de namespaces `xmlns` de Android, protocolo VoIP `<call>`, SyncD, emparejamiento companion.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Extensiones de Stanza de Mensaje](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Catálogo de atributos y child-nodes de stanza de mensaje, nodos `biz`/`meta`/`bot`/`hsm`/`reporting`, inventario de dispatch de 34 handlers, tabla de uso incorrecto por parte de callers en Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-graphql: **[Referencia de IDs de Query GraphQL/Mex](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Todos los `doc_id` conocidos en los 6 sistemas de ID de query propios (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), más la divergencia de IDs entre Android y Web.

    `APK 2.26.49.6`

-   :material-cube-outline: **[Referencia de Librerías Nativas](WA_NATIVE_LIBS.md)**

    ---

    Las 79 librerías nativas `.so`: tamaño, exports, procedencia, cobertura de decompilación, propósito inferred/found — cada una con un `.zip` de código fuente reconstruido descargable.

    `APK 2.26.49.6`

-   :material-wrench-cog-outline: **[Metodología y Herramientas de RE](WA_RE_METHODOLOGY.md)**

    ---

    El pipeline de análisis estático detrás de cada reporte: extracción de librerías nativas Superpack sin dispositivo, recuperación de nombres obfuscados, reconstrucción de esquema protobuf, decompilación nativa masiva.

    `APK 2.26.49.6`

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
