<!-- src-sha1: 20250c1263de832f47645a977c376c68b42a0615 -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Documentación de ingeniería inversa de los componentes internos de **WhatsApp Android**. Análisis estático del APK, sin interceptación de tráfico.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Sistema de baneos](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    Ciclo de vida de WFAC, BizIntegrityQuery, marcado como sospechoso, señales de spam, prevención.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken y CSToken](WA_TCTOKEN_CSTOKEN.md)**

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

-   :material-fingerprint: **[Integridad del cliente](WA_CLIENT_INTEGRITY.md)**

    ---

    Atestación de Keystore, Play Integrity, WASafe, flags de telemetría, qué se envía.

    `APK 2.26.41.6`

-   :material-link-variant: **[Emparejamiento de dispositivos vinculados](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    Flujos de QR y código de emparejamiento, identidad firmada ADV, lista de dispositivos, desvinculación.

    `APK 2.26.41.6`

-   :material-at: **[Nombre de usuario](WA_USERNAME.md)**

    ---

    Operaciones de nombre de usuario, clave de usuario, relación con LID, doc_ids de w:mex.

    `APK 2.26.41.6`

-   :material-lock-check: **[Seguridad de la cuenta](WA_ACCOUNT_SECURITY.md)**

    ---

    Inicio de sesión con contraseña (envelope #PWD_WA), PIN, correo de recuperación, passkeys, dispositivos de confianza, OPAQUE nativo.

    `APK 2.26.41.6`

-   :material-sync: **[Sincronización de estado](WA_APPSTATE_SYNC.md)**

    ---

    Colecciones syncd, parches y snapshots, MAC y LTHash, compartición de claves, 96 sync actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd sobre TCP, handshake Noise XX, ClientPayload, codificación binary node, backoff de reconexión, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Señalización de llamadas](WA_CALL_SIGNALING.md)**

    ---

    Stanzas de llamada, offer y call key, rekey, relay y ruta de medios, llamadas grupales, enlaces, registro de llamadas.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Subida de medios](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URLs de subida y descarga, claves de medios HKDF, AES-CBC + HMAC, reanudación y reintentos, códigos de resultado, hardening nativo.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

    ---

    Stanza USync, 4 modos, 10 contextos, 30 tipos de sync, sincronización de contactos y dispositivos, mapeo LID.

    `APK 2.26.41.6`

-   :material-account-group: **[Historial de grupos](WA_GROUP_HISTORY.md)**

    ---

    Paquete de historial para nuevos miembros, history sync de dispositivos companion, modos de direccionamiento, límites.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Listas de difusión](WA_BROADCAST_LISTS.md)**

    ---

    IQs w:b de listas, fan-out, cuota mensual, bloqueos por aviso de spam, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[Analítica WAM](WA_WAM_ANALYTICS.md)**

    ---

    Modelo de eventos WAM, 4 canales, subida w:stats, estadísticas privadas, eventos diarios, formato de búfer.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Tablas de flags (21.424 ids), MobileConfig, sincronización de props, almacenamiento, overrides, catálogo de flags.

    `APK 2.26.41.6`

-   :material-database: **[Almacenamiento local](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db y wa.db, tablas clave, prefs, cachés, copias de seguridad, rutas de borrado al cerrar sesión.

    `APK 2.26.41.6`

-   :material-key-chain-variant: **[Secretos de mensaje](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, claves HKDF por caso de uso, reacciones, encuestas y eventos cifrados, extensiones de stanza.

    `APK 2.26.41.6`

-   :material-swap-horizontal: **[Interoperabilidad](WA_INTEROP.md)**

    ---

    Interoperabilidad de chats con terceros (desactivada): IQs w:interop, InteropMessage, dominios JID, consentimiento.

    `APK 2.26.41.6`

-   :material-shield-off: **[Elusión de la censura](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    Proxy de WhatsApp, túnel SOCKS de Psiphon, push de desbloqueo, relay de registro, lo que no existe.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[UI dirigida por servidor](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows y WhatsApp Flows, formatos de payload, acciones, seguridad.

    `APK 2.26.41.6`

-   :material-account-off: **[Superficie sin cuenta](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Pantallas previas al registro, deep links, hosts, identificadores, 97 componentes exportados.

    `APK 2.26.41.6`

-   :material-credit-card-outline: **[Pagos](WA_PAYMENTS.md)**

    ---

    Tipos de mensajes de pago, capa de credenciales UPI/NPCI CL (India), doc_ids de GraphQL, rechazos/errores.

    `APK 2.26.41.6`

-   :material-account-child-outline: **[Cuenta gestionada](WA_MANAGED_ACCOUNT.md)**

    ---

    Supervisión parental (sponsor/dependiente), distinta de la delegación de negocio BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Ver una vez](WA_VIEW_ONCE.md)**

    ---

    Marcado en el proto, aplicación de FLAG_SECURE, job de borrado local, el caso de error unavailable.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Detección de mods de cliente](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Superficie de detección de mods/manipulación, sonda ACRA genérica, superficie de ataque de WaEnhancer.

    `APK 2.26.41.6`

-   :material-bullhorn-variant-outline: **[Canales y boletines](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    JID de canal/flujo de seguimiento, invitaciones de admin, tipos de mensaje newsletter, protocolo IQ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[Encuestas](WA_POLLS.md)**

    ---

    Historial de versiones de mensajes de encuesta (v2-v6), modelo de privacidad del voto, snapshots de resultados, hashing de opciones.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Stickers](WA_STICKERS.md)**

    ---

    Tipos de mensaje sticker/lottie/pack, contrato de intent y content provider para paquetes de terceros.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Eventos](WA_EVENTS.md)**

    ---

    Eventos tipo calendario, respuestas RSVP cifradas, ciclo de vida, modelo de visibilidad.

    `APK 2.26.41.6`

-   :material-link-variant: **[Enlaces de llamada](WA_CALL_LINKS.md)**

    ---

    Enlaces de llamada para invitados, handshake link_query/link_join, sala de espera, asignación de JID de invitado, entrega de relay/clave.

    `APK 2.26.41.6`

-   :material-account-group: **[Grupos y comunidades](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Estructura de grupo vs. comunidad, `w:g2`/`w:gp2`, catálogo completo de operaciones MEX de grupo+comunidad, invitaciones, ajustes de administrador, aprobación de unión a comunidad.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Cuentas de organización](WA_ORG_ACCOUNTS.md)**

    ---

    Modelo de entidad de cuenta de organización, flujo de unión por enlace de invitación + OTP por correo, operaciones `GraphQlOrgApi`/`OrgEmailCodeClient`, distinción respecto a Cuenta gestionada y delegación de Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Agente de IA Hatch/Muse](WA_HATCH_MUSE.md)**

    ---

    Transporte de VM de gateway Noise con atestación, atestación nativa de carrier + SEV-SNP, stream noVNC del navegador del agente, workspace, identidad OPAQUE de Vesta/recuperación de PIN, nivel de pago, veredicto de alcanzabilidad.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[App de empresa](WA_BUSINESS_APP.md)**

    ---

    Diff estructural del APK de Business frente a WhatsApp de consumidor — raíces de paquete exclusivas, el stack de React Native, diff de libs nativas, asimetría de doc_id de GraphQL/MEX.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Cuentas de adolescentes](WA_TEEN_ACCOUNTS.md)**

    ---

    Flujo de revisión por parte del padre/tutor para la cuenta de un menor, modelo de navegación, puerta de verificación de edad, resultados aprobar/rechazar/no se puede revisar.

    `APK 2.26.45.10`

-   :material-binary: **[Codificación de Nodo Binario](WA_BINARY_NODE_ENCODING.md)**

    ---

    Códec de stanza binario-XMPP por debajo del transporte: flags de frame, tabla de tag-bytes, layout de nodo, compresión de strings, codificación de JID, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas XML](WA_XML_STANZAS.md)**

    ---

    Corpus de IQ RPC Smax de Web, dispatch de stanzas server-push, catálogo de namespaces `xmlns` de Android, protocolo VoIP `<call>`, SyncD, emparejamiento de companion.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Catálogo de atributos y child-nodes del stanza de mensaje, nodos `biz`/`meta`/`bot`/`hsm`/`reporting`, inventario de 34 handlers de dispatch, tabla de uso incorrecto por Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

</div>

!!! info "Próximamente"
    Pronto habrá más informes: nuevos temas y actualizaciones con cada nueva versión del APK.

## Contribuir

¿Detectaste un error, quieres una función o un tema que ningún reporte cubre todavía? Abre un issue: es la vía más rápida.

[:material-bug: Reportar un error](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Sugerir una función](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Solicitar un tema](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Enlaces

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repositorio](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Registro de cambios](CHANGELOG.md){ .md-button }

## Cómo leer los reportes

!!! success "found"
    Leído directamente en el código descompilado del APK.

!!! warning "inferred"
    Derivado del contexto del código o de los nombres. No confirmado en tiempo de ejecución.

!!! failure "(2.26.26.4, not re-verified)"
    Heredado de un APK anterior. Tratar como posiblemente desactualizado.

Cada reporte termina con una tabla **Changes vs 2.26.26.4**. Los nombres de clase ofuscados (p. ej. `C51530MtC`) cambian en cada build.

## Alcance

- Sistema de baneos: ciclo de vida de WFAC, GraphQL BizIntegrityQuery, niveles de confianza
- Marcado como sospechoso: cuándo, por qué, señales, prevención
- Sistema de reportes: stanzas SMAX, spam_list, tipos de reporte
- Detalles de XMPP: estructuras de stanza, diccionario de tokens binarios
- Señales del lado del cliente: dhash, velocidad de mensajes, límites de difusión, WaFA
- Reportes, integridad del cliente, emparejamiento de dispositivos vinculados, nombres de usuario
