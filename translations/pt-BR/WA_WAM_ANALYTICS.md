<!-- src-sha1: a7ee1f8f6bfd4694f57a15a87eba4eb39ea11454 -->
# WhatsApp Análises WAM — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-23
**Escopo:** telemetria WAM ("WhatsApp Metrics") do Android — modelo de eventos (ids de evento, campos, canais REGULAR / REALTIME / PRIVATE / canal 3), pipeline de logging em Java, amostragem e pesos por evento, runtime nativo (`libwhatsapp.so`), atributos comuns, buffers em disco, formato wire do WAM, upload regular (IQ `w:stats`), upload privado (IQ de credencial + transporte separado), `wam_daily` e o cron diário, ids de private-stats e rotação, tratamento de privacidade, feature flags, famílias de eventos notáveis, comparação com Baileys, o que permanece desconhecido

---

## 1. O que é o WAM nesta build

WAM é um pipeline de métricas client-side: eventos tipados são criados em Java (ou convertidos a partir de estatísticas nativas de chamada), amostrados, entregues a um runtime nativo que os serializa em buffers binários armazenados em `files/wam/`, e enviados ao servidor. É telemetria apenas de saída. Nada no protocolo de chat depende disso. Todas as afirmações são análise estática do APK decompilado (`versionCode 264100600`) mais as strings nativas da `libwhatsapp.so` e o layout de arquivos de buffer encontrados em um diretório de dados de app desta build. Camadas: **found** = lido no código ou em um arquivo de buffer, **inferred** = deduzido, **unknown** = não resolvível estaticamente. Nomes obfuscados são por build e foram re-resolvidos a partir de strings estáveis na 2.26.41.6 (strings de log, nomes de evento `wam_*`, valores de atributo IQ).

| Entidade | Nome na 2.26.41.6 | Papel |
|--------|----------------|------|
| Classe base de evento | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`; `getFieldsMap()` abstrato (ids numéricos), `getFieldsMapForFalco()` (nomes), `getEventNameForFalco()`, `validate()` |
| Tupla de amostragem | `C036300x` | níveis de peso; `A00` é o peso usado pelo sampler |
| Resolvedor de amostragem | `C0Fg` + `C06580Fh` | sobrescrita de peso por evento a partir das prefs `field-stats-events-sampling` |
| Logger (fachada do runtime WAM) | `C06650Fo` (`InterfaceC06640Fn`); `C40098Hdb` distribui para ele e para o logger Falco em Java `C40099Hdc` | `CNW` post, `CNI` post com amostragem, `CXW` flush, `CUj` reset, `CXZ` flush e espera (2500 ms); init em `RunnableC29323CoA` case 33 |
| Ponte JNI | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` Java para nativo, `jnidispatch*` nativo para Java |
| Atributos comuns | `C06590Fi` (`CYl(value, attrId, channel)`), init em `RunnableC29340CoR` case 0 | atributos globais por canal |
| Handler de AB-props | `C28894Cgv` | parseia `<props>` incl. `event_code` / `sampling_weight` |
| Evento diário | `C0Fp` (`wam_daily`, id 1158) | estado do dispositivo e do app |
| Cron diário | `C28643Ccj` (`WamDailyEventDailyCron`), alarme em `BEL` (`DailyCronAction`) | constrói e posta `C0Fp` |
| Evento de chamada | `com.whatsapp.fieldstats.events.WamCall` (id 462) | criado a partir de estatísticas nativas de chamada, postado por `C24895Anr` |
| Runtime nativo | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | buffers, ids, uploads |

### 1.1 Atualização 2.27.2.2 (2026-12-31, reverificação parcial)

O cabeçalho permanece em 2.26.41.6: apenas as afirmações nomeadas aqui foram reverificadas contra a árvore apktool da 2.27.2.2 (consumer, versionCode 270200200) e a base de conhecimento (`Protocols/wam-analytics`, `Protocols/wam-daily`, "2.27.2.2 re-verification"); todo o resto continua sendo a leitura da 2.26.41.6 e não carrega nenhuma afirmação da 2.27.2.2. Apenas estático, nada testado ao vivo. Os ids ofuscados rotacionaram de novo; handles da 2.27.2.2, cada um re-resolvido por string ou comportamento (found):

| Papel | 2.26.41.6 | 2.27.2.2 | Resolvido por |
|------|-----------|----------|-------------|
| Classe base de evento | `C0Fc` | `X/0Ef` | `getEventNameForFalco` / `getFieldsMap` / `getFieldsMapForFalco` / `getFieldsMapForLogging` abstratos, `DEFAULT_SAMPLING_RATE` |
| Tupla de amostragem | `C036300x` | `X/00Y` | ctor `(a,b,c,flag)` delega para `(a,b,b,c,flag)`, campos `A02,A01,A00,A03`; `A00 = b` continua sendo o peso do sampler; `DEFAULT_SAMPLING_RATE` continua `(1,20,20)` |
| Resolvedor de amostragem | `C0Fg` + `C06580Fh` | `X/0Ek` (`A00(00Y,int,bool)`), string de prefs em `X/0El` | "(sampled with weight " / "(dropped)" em `X/0RI.A02` |
| Logger / caminho de post | `C06650Fo`; runnable `X.1Fc` | `X/0RI`; runnable `X/1P6` | "Unsupported channel type: ", `wam-event/`, teste da allowlist do canal 3, latch `0RI.A0I` |
| Allowlist do canal 3 | `AbstractC38512Gog` | `X/GL3` (`A00` 3 ids, `A01` 5 ids) | os mesmos 8 ids dos 8 eventos do canal 3 |
| Config de init do runtime | `RunnableC29323CoA` case 33 | `X/Of3` | chaves `platform_code` ... `enable_ps_upload_v2`, "WAJContextInitWAMRuntime" |
| Atributos comuns | `C06590Fi` / `RunnableC29340CoR` | `X/OhJ` (`A01(…, attrId)`) | attr 17 = `"2.27.2.2"`, 21 = `true`, gate 0x315d |
| Evento diário / cron / alarme | `C0Fp` / `C28643Ccj` / `BEL` | `X/MpA` / `X/OWS` / `X/Mkp` | id 1158, `WamDailyEventDailyCron`, `com.whatsapp.action.DAILY_CRON` |

Inalterado na 2.27.2.2 (found): `JniBridge` (30 despachantes `jnidispatch*` não nativos com corpo, 49 `native jvidispatch*`), `WamCall` e `WamJoinableCall` como as únicas classes restantes em `fieldstats.events`, stubs `serialize` lançando `NullPointerException("serialize")` contra uma interface de sink vazia (`X/3nl`), sem `libwamsys.so`. Strings nativas de `libwhatsapp.so` ainda presentes (apenas presença, diff de bytes impossível): `WAMBeacon`, `no-enough-storage`, `wamt-o`, "buffer/rotated stream id", `wam-metadata`, `WAMMetadataPSIDProfile`, `WAMMetadataPrivateCredential`, `WAMPSIDProfileRotatePSID`, "invalid rotationInDays", `RTPS`, as strings de chave de private-stats da 2.3 (`default_ps_id`, `id_pre_metrics`, `id_ttl_daily/weekly/monthly/90_days`, `group_exit_experience_id`, `group_safety_check_id`), "beginning upload v2", `WAGAggregation`, strings de credencial de privatestats ("renewing", "401, no more endpoints", "Invalid signature received from server").

Alterado na 2.27.2.2 (detalhes inline): contagem de classes de evento 1008 para 1000 (2.2), populadores de `wam_daily` 28 para 32 (11.2), chaves de init do runtime `enable_extra_logging` / `enable_aggregation` / `aggregation_config` não são mais definidas pelo Java (4), o esquema de `wam_daily` chega ao id wire 380 e a 96 chaves Falco `sg_*` distintas (11.4).

Não é WAM, não confundir (ver 17): o logger-sombra Falco do lado Java (`C40099Hdc`, `FFLogger`), o uploader de crash e log com a tag `wam-event/<name>`, tokens ACS de outros projetos, e a palavra `fieldstats` usada por estatísticas nativas de chamada (`prepare_wa_call_fieldstats`).

Sinais de integridade do cliente que viajam dentro do WAM (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, atributos 6251 e 10255) são descritos em [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) e aqui são apenas referenciados.

---

## 2. Modelo de evento

### 2.1 Classe de evento (`C0Fc`)

Cada evento é uma classe gerada; o construtor é `super(code, samplingTuple, bufferChannel, psId)`, por exemplo `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| Membro | Significado | Camada |
|--------|---------|------|
| `code` | id numérico do evento (1158 para `wam_daily`, 460 `wam_login`, 462 `wam_call`, 854 `wam_message_send`) | found |
| `samplingRate` | `C036300x(a, b, c, flag)` é armazenado como `A02=a, A01=b, A00=b, A03=c`; o sampler usa `A00 = b`. Padrão `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3, ver 2.2 | found |
| `psId` | `-1` = não privado; caso contrário, um hash de chave de private-stats, ver 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | id numérico de campo para valor (passado ao nativo) / nome snake_case para valor | found |
| `validate()` | lista de violações (regras `.nonnull` e similares), ver 3.2 | found |
| `serialize(C3T8)` | o corpo é `throw new NullPointerException("serialize")`; a serialização é nativa | found |
| `getFieldsMapForLogging()` / `writeFieldsForFalco(...)` / `getHasFalcoFieldWriter()` | membros adicionais nas classes de evento da 2.27.2.2 (`X/0Ef`, `X/MpA`); se existiam na 2.26.41.6 é desconhecido | found (2.27.2.2) |

Os campos usam tipos boxed de Java (`Boolean`, `Integer`, `Long`, `Double`, `String`). Enums e timers viajam como inteiros (inferido a partir do setter de atributo, que só aceita null / String / Integer / Long / Double / Boolean). `wam_daily` tem 218 slots numéricos e 205 slots nomeados (13 slots numéricos são apenas-null), idêntico à contagem anterior da 2.26.35.8.

### 2.2 Canais

| `bufferChannel` | Eventos (parseados) | Nome (rótulos inferidos; Java usa inteiros simples) | Camada |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (precisa de um id de private-stats, ver 2.3) | found |
| 3 | 8 | realtime anônimo de private-stats, "RTPS" nas strings de log nativas (rótulo inferido) | found / inferred |

Total parseado: 1.008 classes de evento com ids distintos (2.26.41.6). (Alterado na 2.27.2.2: `rg -l getEventNameForFalco smali*` retorna 1.000 arquivos, 995 dos quais definem o método; a divisão por canal não foi re-derivada, então as contagens 824 / 8 / 168 / 8 acima continuam sendo da 2.26.41.6 e o delta 1.008 para 1.000 é apenas uma mudança de contagem, found para o lado da 2.27.2.2.) O mapeamento é passado inalterado ao nativo (argumento de canal 0..3 de `jvidispatchIIIIIOO`). Qualquer outro valor lança `IllegalArgumentException("Unsupported channel type")`.

Eventos REALTIME (ids): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

Eventos do canal 3: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01` descarta um evento do canal 3 a menos que seu código esteja em dois arrays hard-coded (`AbstractC38512Gog.A00` 3 ids, `A01` 5 ids). Esses 8 ids são exatamente os 8 eventos do canal 3, então nesta build a verificação não descarta nada (inferido a partir dos conjuntos de ids). (2.27.2.2: continua valendo, `X/GL3.A00` = 5164, 7312, 7352 e `A01` = 5712, 7956, 6160, 7350, 6158, resolvidos a partir das classes de evento; esses oito eventos ainda carregam o canal 3; found.)

### 2.3 Ids de private-stats (`psId`)

| `psId` (int) | String de chave no arquivo de perfil nativo | Rotação (dias) | Eventos | Camada |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | nenhuma (não privado) | – | 832 (regular + realtime) | found |
| `0` | `none` (global de buffer 6005 contém a string `none`) | – | 94 (86 privados + 8 do canal 3) | found; mapeamento "none" inferido |
| `113760892` | `default_ps_id` | nunca (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | nunca (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

As strings de chave e os dias de rotação foram lidos dos oito arquivos `WAMMetadataPSIDProfile-*` (ver 6.3), as contagens de eventos a partir das classes de evento. (2.27.2.2: as oito strings de chave ainda presentes em `libwhatsapp.so`; psIds 56300709 `wam_ps_app_launch` e 37887164 `wam_clock_skew_difference_t` relidos nos construtores de evento; contagens por psId não re-derivadas. `wam_ps_app_launch` agora amostra `(1,200,1000)`, ou seja, peso 200; found.)

### 2.4 Pesos ao longo do catálogo

Peso efetivo de esquema `A00` por evento (o evento é mantido com probabilidade 1/peso e o peso é armazenado junto com o evento):

| Peso | Eventos | Membros típicos |
|--------|--------|-----------------|
| 1 (sempre) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, todos os eventos em `DEFAULT_SAMPLING_RATE` (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

O peso não é um feature switch: o servidor pode sobrescrevê-lo por evento (8.2). Um evento com peso constante de build não foi classificado em faixa. (As faixas são o catálogo da 2.26.41.6; verificações pontuais na 2.27.2.2 concordam: `wam_message_send` 5, `wam_ui_action_real_time` 10, `wam_call_stanza_receive` 1000, `wam_login` em `DEFAULT_SAMPLING_RATE`, `wam_sign_credential` peso 1; found. Tamanhos das faixas não recontados.)

---

## 3. Pipeline de logging em Java

### 3.1 Caminho de postagem

`CNW` = `CNI(event, null, false)`: resolve o peso (8.1), executa a allowlist do canal 3 (`A01`), então executa o runnable `X.1Fc` no executor do WAM (`C06600Fj.A01`):

| Etapa | Comportamento | Camada |
|------|-----------|------|
| Latch do runtime | `C06650Fo.A0K` (`CountDownLatch`) bloqueia o executor até que os atributos comuns estejam inicializados ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| Validação | `event.validate()` executa apenas para os canais 0 e 1 (não para a classe de evento de validação `C40251kT`). Cada violação se torna um `wam_wam_validation_error_event` (id 5560) com o código do evento infrator, um valor de sessão aleatório, e partes de regra unidas por `;` | found |
| Modos do logger (`A04`) | `3`: para códigos em um conjunto configurado, escreve `traceIdInt` (64 bits aleatórios) no evento via reflexão; `10`: para eventos que passam por `C06630Fm` (lote de migração Falco 1..16, não em uma deny list) escreve `dedupKey` (64 bits aleatórios); `1` / `3`: adicionalmente posta um evento Falco (`_test$<name>` / `<name>_shadow`) | found |
| Dispatch | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)` após garantir que a biblioteca está carregada | found |
| Gatilho de upload de log | A prop AB de string **31314** contém `"code:N;code:M"`; se `Random.nextInt(N)==0` para o código postado, o reporter de crash e log é solicitado a enviar logs do dispositivo com a tag `wam-event/<nome falco>`. Isso envia logs, não o buffer do WAM | found |

`dedup_key` e `trace_id_int` são campos do esquema de evento (presentes em `wam_login`, `wam_app_launch`, `wam_message_send`); são aleatórios por evento e não são identificadores de usuário (inferido a partir do gerador).

### 3.2 Regras de validação

Em `C0Fp` (`wam_daily`) o campo `ai_widget_installed` é sempre reportado como violação porque nenhum membro Java o respalda (regra `daily .nonnull`), e `default_after_read_enabled` quando seu membro é null. Consequência (inferido): todo evento diário no canal 0 também produz eventos de validação (id 5560). (2.27.2.2: `X/MpA.validate()` ainda constrói incondicionalmente a violação `.nonnull` de `ai_widget_installed` e `default_after_read_enabled` quando null; found.)

### 3.3 Gatilhos de flush e ciclo de vida

| Gatilho | Chamada | Operação nativa | Camada |
|---------|------|-----------|------|
| Handler de conexão conectado | `C0A4.BvO` -> `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| Conectando / desconectado | `BvP`, `BvQ` -> `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| Processamento de mensagens offline concluído (`XmppStateManager/offlineProcessComplete`, também limpa `C0A2.A07`) | `BvR` -> `CXW(false)` apenas se a prop AB **9654** estiver ativa | `jvidispatchIO(10, ctx)` (flush dos buffers ativos) | found |
| Flush explícito | `Bba()` -> `CXW(true)`; `CXZ()` faz flush e espera até 2500 ms | `jvidispatchIO(10, ctx)` | found |
| Fim de chamada | `C24895Anr.A02` posta `WamCall`, depois `Bba()` se a chamada estiver flagada ou a prop AB **16047** estiver ativa | flush | found |
| Nova inscrição / remoção de conta | `C25100xS` ("RegistrationManager/reregister/rm-me") -> `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

O argumento de estado 0/1 é o estado de conexão XMPP espelhado nos transportes nativos (string de log "wameta/transport/status - %d"). (2.27.2.2: o flush na conclusão do processamento offline ainda é controlado pela prop AB 9654, `X/0RI.C5L`; a espera de `CXZ` de 2500 ms continua `0x9c4` em `X/0RI`; found.) O significado de 0 = conectado é lido do mapeamento do callback, não do código nativo (inferido). Estados de `C0A2.A04`: 1 conectando, 2 conectado, 3 desconectado, 4 parado; `A07` é true desde a conexão até a conclusão do processamento offline, então `A0N()` significa "conectado e ainda esvaziando mensagens offline".

### 3.4 Superfície JNI

| Direção | Assinatura | Propósito | Camada |
|-----------|-----------|---------|------|
| Java para nativo | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | inicializa o runtime (log "WAJContextInitWAMRuntime"), ver 4 | found |
| Java para nativo | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | registra evento | found |
| Java para nativo | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / variantes int, long | define atributo comum (null, string, boolean, double, integer) | found |
| Java para nativo | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | estado de conexão / flush / reset | found |
| Java para nativo | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | resultado do IQ de credencial (todos null em caso de falha) | found |
| Nativo para Java | `jnidispatchIO(6, byte[])` | envia um buffer regular como IQ `w:stats`, retorna 1 em `result` | found |
| Nativo para Java | `jnidispatchIO(7, byte[32])` | envia a requisição de credencial `privatestats` | found |

2.27.2.2: `JniBridge` ainda carrega as strings `privatestats` / `sign_credential` e `WamJniBridge/upload postponed` / `FieldStatsXmppImpl/error sending fieldstats IQ`; os números de slot acima não foram relidos lá (a leitura da 2.26.41.6 vale).

---

## 4. Inicialização do runtime

`RunnableC29323CoA` case 33 (2.27.2.2: `X/Of3`) constrói um mapa de configuração e chama a inicialização nativa uma vez. O caminho é `<filesDir>/wam`.

| Chave de config | Prop AB | Tipo | Significado provável | Camada |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | id de plataforma Android | found |
| `beacon_probability` | **6977** | int | probabilidade para o status de "beaconing" nativo por evento (`WAMBeacon`) | found; significado inferido |
| `storage_size` | **9822** (x 1024) | long | limite de armazenamento de buffer (KiB para bytes); o nativo registra "no-enough-storage" e descarta eventos | found; unidade inferida |
| `buffer_timeout` | **12399** | int | timer de rotação de buffer | found; significado inferido |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | limitação de upload e lista de isenção | found; significado inferido, formato desconhecido |
| `enable_extra_logging` | **14310** | bool | logging nativo verboso | found (2.26.41.6); **alterado na 2.27.2.2: a chave não é mais definida** (string ausente de todas as classes smali e de `libwhatsapp.so`; found, apenas ausência) |
| `enable_ps_upload_v2` | **15205** | bool (apenas quando ativo) | "beginning upload v2 logic" nativo no transporte privado | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (apenas quando ativo) / string | ativa `WAGAggregation` com suas regras | found; formato desconhecido (2.26.41.6); **alterado na 2.27.2.2: nenhuma das chaves é mais definida pelo Java** (nenhum hit de string no smali, mas `libwhatsapp.so` ainda contém ambas as strings de chave e `WAGAggregation`, então o nativo ainda procura as chaves e agora não recebe valor do Java; padrão nativo resultante desconhecido) |

2.27.2.2 (`X/Of3`, found): o mapa agora contém `platform_code`, `beacon_probability` (6977), `storage_size` (9822 x 1024), `buffer_timeout` (12399), `throttling_percentage` (9457), `throttling_exempt` (9456) e, somente quando 15205 está ativa, `enable_ps_upload_v2`; chaves, props e o caminho `<filesDir>/wam` são os mesmos nos demais aspectos. 12637 ainda controla o atributo 15 em `X/OhJ`.

A mesma chamada recebe um objeto `networkSession` criado por `C25810yb`; seu uso pelos wrappers HTTP nativos é inferido. Os padrões das props AB são entregues pelo servidor e não foram resolvidos.

---

## 5. Atributos comuns (globais)

Atributos globais são escritos por `RunnableC29340CoR` case 0 através de `C06590Fi.CYl(value, attrId, channel)` com canais 0..3. Um helper define os quatro canais de uma vez; outros definem apenas 0 e 1. Canais privados (2, 3), portanto, recebem um conjunto reduzido.

| Attr id | Origem do valor | Canais | Camada |
|---------|--------------|----------|------|
| 3 / 5 | MNC / MCC parseados de `TelephonyManager.getNetworkOperator()` (5 ou 6 dígitos, apenas GSM) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | código de plataforma `2` / código de plataforma `2` / constante `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (omitido com a prop AB **12637**) / versão do app `2.26.41.6` (`2.27.2.2` nessa build, `X/OhJ`) / `true` (flag de beta inferida; hard-coded neste APK beta; ainda `true` na 2.27.2.2) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / uma string de dispositivo (não resolvida) | 0 1 | found |
| 655 / 689 / 2617 | métricas de memória e classe do dispositivo (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found; nomes inferidos |
| 4473 | chave de config AB (`ab_key` da última resposta `<props>`, redefinida em cada atualização AB) | 0 1 | found |
| 5029 | ids de exposição a experimentos AB unidos por vírgula (`BxP`); com a prop AB **31830** um mapa mesclado de `ab-props` e `ab-private-abprop` | 0 1; também presente em um buffer privado (canal 2) | found |
| 6251 / 10255 | verificação de assinatura do app / flag de instalador da Play | 6251: 0 1 2 3; 10255: 0 1 | found, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | valores diversos de estado do app (12027 booleano do objeto de estado da conta, 707 `primary_platform_name` apenas quando 12027 é true, 13293 = prop AB **3664**, 15611 constante WASafe (ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)), 7335 `true` uma vez que os hooks de init executaram) | majoritariamente 0 1; 13293 todos os quatro | found; significados inferidos ou desconhecidos |
| 47 | horário de commit, int32 segundos, adicionado nativamente | todos | found (arquivo de buffer) |
| 6005 | valor do id de private-stats (string UUID ou `none`), adicionado nativamente | buffers privados | found (arquivo de buffer) |
| 2795, 105 / 6833 | adicionado nativamente, apenas buffers regulares / valor de `C21730rv`, apenas canais 2 e 3 | 0 / 2 3 | found; significados desconhecidos |

(2.27.2.2: atributos 3, 5, 11, 13, 15, 17, 21, 12027, 707 relidos em `X/OhJ`; o restante da tabela não foi relido.) Nenhum número de telefone, JID ou id de conta está entre os atributos comuns escritos pelo Java. O transporte regular é ligado à conta pela conexão autenticada sobre a qual é enviado (inferido, ver 9).

---

## 6. Armazenamento nativo

Strings da `libwhatsapp.so` (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) e os arquivos de um diretório de dados instalado da 2.26.41.6 coincidem.

### 6.1 Diretório `files/wam/`

| Arquivo | Conteúdo | Camada |
|------|---------|------|
| `wamt-a-<channel>-0-<seq>` | buffer ativo, 65.559 bytes (pré-alocado, preenchido com zeros); uma string nativa `wamt-o` sugere buffers rotacionados (inferido) | found |
| `wam-metadata` | contêiner `MTD` v4 com contadores por canal; a próxima sequência armazenada para o canal 0 é igual à maior sequência de arquivo mais um | found; layout inferido |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | um perfil de private-stats por hash de chave (8 arquivos observados) | found |
| `WAMMetadataPrivateCredential-<n>` | credencial armazenada para o transporte privado (`signed_credential`, chave, id de config; v2, ~120 bytes) | found; layout inferido |

O terceiro número no nome do arquivo é um id de stream (log "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"; sempre `0` na amostra), o último é a sequência do buffer.

### 6.2 Layout do arquivo de buffer

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

Found para cada byte listado com um valor; campos marcados "?" são desconhecidos.

### 6.3 Perfil de private-stats

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78 a 90 bytes), layout lido de todos os oito arquivos:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

Dias de rotação lidos dos arquivos: -1 (`default_ps_id`, `id_pre_metrics`), 1, 7, 30, 30, 30, 90 (ver 2.3). Strings nativas nomeiam as operações `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" e verificações de corrupção (`invalid rotationInDays`). O UUID é o que vai para o global 6005 dos buffers privados. Se a rotação é guiada por hora local ou pelo servidor é desconhecido.

---

## 7. Formato wire do WAM

Confirmado em buffers reais: um decodificador escrito a partir do esquema de tags abaixo parseou globais e eventos de dois buffers (regular e privado) sem resíduos.

### 7.1 Codificação de entrada

Cada entrada é `[tag][field id][payload]`.

| Parte | Codificação | Camada |
|------|----------|------|
| Nibble baixo da tag | papel: `0` global, `1` marcador de evento, `2` campo; OU `0x04` último-do-grupo; OU `0x08` id de campo é `u16 LE` em vez de `u8` | found |
| Nibble alto da tag | tipo de valor: `0x00` null, `0x10` int 0, `0x20` int 1, `0x30` int8, `0x40` int16 LE, `0x50` int32 LE, `0x60` int64 LE, `0x70` float64 LE, `0x80` string (comprimento u8), `0x90` string (comprimento u16 LE), `0xA0` string (comprimento u32 LE) | found para int 0/1, int8, int16, int32, string u8 e u16 (todos decodificados a partir de buffers); os demais são inferidos a partir do esquema e do encoder do Baileys |
| Inteiros, strings, ordem de bytes | menor forma inteira (0 e 1 vivem na tag); strings UTF-8; little-endian em todo lugar (o codec de stanza é big-endian) | found |

### 7.2 Marcador de evento

Um marcador de evento é o papel `1` com o id do evento como id de campo. Seu valor é o peso de amostragem, armazenado positivo nos buffers: eventos com peso de esquema 20 (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) carregam 20, eventos com peso 1 carregam 1 (found). Campos seguem com o papel `2` (a flag de último-campo `0x04` não foi verificada). Um bloco global (papel `0`) é escrito quando atributos mudam, então globais se repetem entre eventos (o horário de commit 47 é reescrito várias vezes, found).

O payload do IQ tem de 4 a 126.976 bytes (9). Que ele seja igual ao buffer a partir do offset 24 (a partir do header `WAM`) não é mostrado pelo código; é inferido a partir do layout e do Baileys enviando o mesmo header (15).

---

## 8. Amostragem e pesos por evento

### 8.1 Resolução (`C0Fg.A00`, simplificado; 2.27.2.2: `X/0Ek.A00`, mesma forma)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

| Item | Valor | Camada |
|------|-------|------|
| Sobrescritas locais | arquivo de prefs `field-stats-events-sampling` (chave = código do evento) e `app_launch_event_sampling_weight` (evento 1094); peso 1 é sempre mantido | found |
| Guarda nativa | "wameta/logger event weight exceeds max, dropped"; o limite é nativo | found; valor desconhecido |
| Amostragem por chamada | `WamCall`: o campo `logSampleRatio` (id 1120) do evento decide o peso, `new C036300x(i, i)` | found |

### 8.2 Entrega pelo servidor (resposta de props AB)

`C28894Cgv.CFS` trata o resultado de props AB (nó `<props>`). Cada filho `<prop>` é ou uma prop de config ou uma entrada de amostragem de evento:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

(2.27.2.2: as strings de pref `field-stats-events-sampling` e `app_launch_event_sampling_weight` e as strings de atributo `event_code` / `sampling_weight` ainda estão todas presentes, estas últimas em `X/1o7`, `X/OYK` e outras; o handler de `<props>` não foi re-resolvido para uma única classe; found como strings.)

Quando `hash` é não vazio, as prefs de amostragem são limpas e reescritas a partir de todos os pares `event_code`/`sampling_weight`; a entrada 1094 também escreve `app_launch_event_sampling_weight` (e a remove quando ausente). Assim, o servidor controla os pesos por evento, e os pesos são enviados de volta com cada evento para que o servidor possa escalar as contagens (inferido a partir do campo viajando com o evento; o uso pelo servidor é desconhecido).

O servidor, portanto, molda o WAM através de props AB, pesos de amostragem e a credencial privada; nada é empurrado no IQ de upload em si (o IQ só recebe `result`).

---

## 9. Upload regular (`w:stats`)

O código nativo chama `JniBridge.jnidispatchIO(6, bytes)`. O Java constrói e envia:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| Item | Valor | Camada |
|------|-------|------|
| Transporte | o stream de chat autenticado normal (`C10140Tq`), igual a qualquer IQ | found |
| `t`, limites, timeout | `t` = segundos unix atuais (adicionado apenas dentro de 1.577.865.600..4.102.473.600); payload verificado contra 4..126.976 bytes; timeout de IQ de 32.000 ms (espera síncrona) | found |
| Sucesso | atributo de resposta `type == "result"` -> contabilidade `C0VI.A02(len, 32)`, retorna 1 | found |
| Falha | outro tipo ou interrupção -> log "FieldStatsXmppImpl/error sending fieldstats IQ", retorna 0 (nativo decide retentativas; "_WAMTransportManagerUploadFailedPermanently" existe) | found |
| Postergado durante uma chamada | retorna 0 com log "WamJniBridge/upload postponed" se uma chamada estiver ativa, a menos que a prop AB **15507** esteja ativa, ou a chamada seja em grupo e a prop AB **468** esteja ativa | found (fluxo do decompilador, padrão da flag de grupo assumido como false) |
| Postergado durante processamento offline | retorna 0 se `C0A2.A0N()` (conectado e mensagens offline ainda não esvaziadas) e a prop AB **9654** estiver ativa; com 9654 desativada, o IQ é enviado | found |
| Vínculo com a conta / compressão | nenhum id de conta no payload, o servidor vê a sessão autenticada; nenhuma compressão no caminho Java | inferred / found |

(2.27.2.2: `JniBridge` ainda testa as props AB 9654, 15507 e 468 no caminho de postergação; found.) A mesma prop 9654 ativa o flush em `offlineProcessComplete` (3.3). Juntos: com 9654 ativa, uploads esperam até que a fila de mensagens offline seja esvaziada e um flush ocorra nesse momento (inferido a partir dos dois pontos de chamada; o timing de retentativa após uma tentativa postergada é nativo e desconhecido).

---

## 10. Upload privado

Canais privados (2 e 3) não são enviados como `w:stats`. O `WAMTransportPrivate` nativo envia via um transporte HTTP separado (`WCIHTTPImpl`) com uma credencial anônima. Tudo abaixo vem de strings de log nativas e do handler de credencial em Java.

### 10.1 Requisição de credencial

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| Parte | Detalhe | Camada |
|------|--------|------|
| Remetente | `JniBridge.jnidispatchIO(7, byte[32])`; código de erro no rastreador de IQ é 239, timeout 32.000 ms | found |
| Resposta (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`; os três arrays de bytes são entregues ao nativo com `jvidispatchIOOOO(4, ctx, ...)`; em caso de erro ou sem resposta o nativo recebe nulls | found |
| Telemetria | evento 2242 `wam_sign_credential` (canal regular) com status 3 = falha, 1 = sucesso, e tempo decorrido | found |
| Verificação e armazenamento | strings nativas "Invalid signature received from server", "fails validation" (o cliente valida a assinatura); armazenado em `WAMMetadataPrivateCredential-<n>`, renovado em 401 ("send failed, renew credentials") | found |
| Esquema | requisição cegada (blinded), resposta assinada, chave pública ACS: uma credencial anônima, então a credencial não vincula uploads privados à conta | inferred |

Um remetente genérico separado `C1N8` usa o mesmo namespace com `<sign_credential version="2">` e `project_name` para outros projetos ACS (prefs `acs_token_*`); não é o caminho do WAM.

### 10.2 Upload

| Item | Detalhe | Camada |
|------|--------|------|
| Endpoints | logs nativos "url/received", "fetch_endpoints/custom_endpoints - got endpoints: %d", "invalid_ps_endpoint, ignoring"; nenhum literal de URL em Java ou na `libwhatsapp.so` | found; origem da lista desconhecida |
| Tratamento de falhas e timer | "try next endpoint", "have next credentials", "401, no more endpoints"; timer do transporte ("timer/started - interval: %.1f seconds") iniciado em "connection_ready", parado em "connection_unavailable" | found; intervalo desconhecido |
| Realtime privado | buffers por evento: "create_buffer/realtime/buffer-created ... event id", "sendsingleeventimpl/realtime" | found |
| Headers, enquadramento de corpo, compressão | não visível | unknown |

O logger Falco `C40099Hdc` no modo 9 descarta eventos com canal 2 ou 3 ou um psId de seu próprio caminho e os conta como `wa:dropped_private_stats` (found), então eventos privados não são duplicados nesse logger (inferido).

---

## 11. `wam_daily` e eventos periódicos

Evento id 1158, nome Falco `wam_daily`, canal 0, peso 1, 218 campos numéricos / 205 nomeados. Para os campos de root, emulador, custom-ROM e mod-client, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); apenas o encanamento é registrado aqui.

### 11.1 Agendamento (found; 2.27.2.2 relido: classe de alarme `X/Mkp`, prop de jitter 5529, ações `DAILY_CRON` / `DAILY_CATCHUP_CRON` e pref `last_daily_cron` inalteradas)

| Peça | Detalhe |
|-------|--------|
| Alarme | `BEL.A01`: próxima meia-noite local + jitter aleatório `nextInt(prop AB 5529)` (unidade convertida por `C20D.A02`), ação `com.whatsapp.action.DAILY_CRON` |
| Recuperação (catch-up) | ação `com.whatsapp.action.DAILY_CATCHUP_CRON`, retentada a cada 15 minutos enquanto "last_daily_cron" não for de hoje |
| Guarda | pula com "too frequent" se o cron já executou hoje (pref `last_daily_cron`); pula todos os crons durante uma transferência de chat; crons que precisam do armazenamento de mensagens são pulados quando ele não está pronto |
| Executor | itera um conjunto de DI de crons `InterfaceC29983D2n` (`Bo5`); `C28643Ccj` (tag `WamDailyEventDailyCron`) executa apenas quando `anonymousClass091.BS3()` (estado de conta, significado não resolvido) |

### 11.2 População

`C28643Ccj.Bo5` cria `new C0Fp()`, chama `C4k(C0Fp)` em cada populador de um conjunto de DI (28 arquivos definem um populador `C4k(C0Fp)` na 2.26.41.6; **alterado na 2.27.2.2: 32 classes implementam a interface de populador `X/P46` (`CGD(MpA)`), found**; `X/OWS` chama `CGD` em cada uma, depois posta o evento, e também emite `wam_daily_permission` com as props AB 25576 / 34207 como antes), depois `CNW(c0Fp)` com o peso de esquema padrão. O populador de flag de dispositivo é apenas smali nesta build (`smali_classes7/X/Cdt.smali`; o decompilador falha nele) e lê e escreve a pref `last_daily_event` (2.27.2.2: a pref é lida no populador `X/OXo`, que também define root / custom-ROM / Plus no evento) (relógio de parede em ms), atribuindo `time_delta_since_last_event`. O ramo decompilado só altera o delta de 0 para 1, então nenhuma afirmação de unidade ou cadência é feita para esse campo. `last_daily_event` não é o agendador (o alarme em 11.1 é).

O mesmo cron emite um evento apenas-Falco `wam_daily_permission` (amostrado): status da permissão de contatos, permissão de galeria, concessões de câmera / gravação de áudio / localização aproximada e precisa, configuração de notificação do SO, tamanhos da agenda de contatos, contagens de threads opcionais (prop AB **25576**) e `profile_photo_is_set` (prop AB **34207**), `os_version` (found).

### 11.3 Outros eventos periódicos

Outros eventos de início de app e periódicos: 1094 `wam_app_launch` (peso sobrescritível por `app_launch_event_sampling_weight`), 3300 `wam_ps_app_launch` (privado, `id_pre_metrics`), 3178 `wam_clock_skew_difference_t` (privado, `id_ttl_90_days`), a família `*_daily` (5798 `wam_reaction_daily`, 3680 `wam_polls_daily_stats`; gatilhos inferidos).

### 11.4 Atualização de contagem de campos e bloco de migração de keystore `sg_*` (novo na 2.26.45.10 / reconfirmado na 2.26.47.6, atualizado para a 2.27.2.2, found/unknown)

A contagem de 218/205 campos da §11 é a classe `C0BR` como estava na 2.26.35.8. Duas re-extrações posteriores da mesma classe de evento (id 1158, Falco `wam_daily`, amostragem `(1,1,1,false)`, canal 0, psId -1 — tudo inalterado) aumentaram o esquema substancialmente:

| Versão do APK | Classe | Campos wire (`getFieldsMap()`) | Campos Falco (`getFieldsMapForFalco()`) | Novos ids wire vs. anterior | Removidos |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, superclasse `C0EN`) | 319 | 296 | 1 (365) | 0 |
| 2.26.48.10 / 2.26.49.6 | `X/YIT` (superclasse `C0EX`) | não re-derivado (o jadx envolve a maioria dos puts wire em helpers) | 308 na 48.10; 307 puts literais na 49.6 (método diferente, não comparável) | 48.10: 9 (370-378); 49.6: 379 (wire null, inferido) | 0 |
| 2.27.2.2 | `X/MpA` (`smali_classes12`, superclasse `X/0Ef`) | não totalizado; literais wire 264, 265, 267-365, 370-380 (112 ids em 264-380) | 308 chaves string em `getFieldsMapForFalco()` | 1 (380, wire null, sem nome Falco) | 0 |

(found para a 2.27.2.2: varredura smali de `X/MpA`, 308 chaves `const-string` em `getFieldsMapForFalco()`, literais de id wire até 380; a linha 48.10 / 49.6 vem das notas `wam-daily` da base de conhecimento, não foi re-medida. Linhas anteriores: found — diffs diretos de conjuntos de ids entre cada par de `research/<version>/field-catalog.json`, e na 2.26.47.6 um grep de `linkedHashMap.put(` sobre toda a árvore jadx: 319 puts wire, 296 puts Falco)

**Novos ids resolvidos de forma limpa:**

| wam_id | Nome Falco | Campo Java | Tipo | Primeira aparição |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | dormante desde 2.26.45.10 (ver abaixo; ainda órfão na 2.27.2.2: o id 173 é um put wire null, o nome Falco um put null) |
| **378** | `proximity_score_backfill_state` | `A11` | Integer | 2.26.48.10 (put Falco condicional, apenas quando não null / não 0 / não (-1); binding reverificado na 2.27.2.2 como `0x17a` -> `A11`) |
| **380** | – | – | – | 2.27.2.2: put wire null via um helper, sem contraparte Falco (found); significado desconhecido. 370-377 são puts wire null (48.10) e 379 também é um (inferido na 49.6, relido na 2.27.2.2) |

**ids 267/268 — par wire morto separado, não parte do bloco `sg_*` (found).** Dois dos 100 novos ids da 2.26.45.10 caem entre o par "resolvido de forma limpa" (264-265) e o bloco `sg_*` (269-364) e não pertencem a nenhum dos dois: os `wam_id` 267 e 268 são apenas-wire (`falco_name: null`, sem campo Java) e são agrupados pela própria ferramentagem de catálogo da base de conhecimento em uma série ambígua separada de 4 ids/2 nomes junto com os ids **207** e **208**, pré-existentes e até então não documentados — nomes Falco candidatos `webc_contacts_table_size` e `webc_filtered_contacts_size` (2 nomes para 4 ids, a mesma forma de ambiguidade irredutível que o gap de 97-vs-92 do bloco `sg_*`, mas um grupo distinto sem chave compartilhada com o subsistema de migração de keystore). Reconciliando a figura "100 novos ids" da tabela: 264-265 (2, resolvidos) + 267-268 (2, este par wire morto) + 269-364 (96, o bloco `sg_*` abaixo) = 100.

**Bloco de migração de keystore `sg_*` (ids 269-364, found):** os 96 novos ids wire restantes na 2.26.45.10 são um bloco de telemetria com prefixo `sg_*` para um subsistema de migração de credencial segura/Android Keystore: contadores de presença/estado-de-migração para credenciais `auth_token`/`package_key`/`request_token`/`sciek` (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`), contadores de falha de operação de keystore por intervalo, contadores de despacho de migração postergada, e indicadores de inventário/saúde de snapshot `sg_credential_*` (ex.: `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). Todos os 96 ids e todos os 91 nomes Falco `sg_*` existem individualmente no código-fonte (found; o "91" é a contagem da 2.26.45.10 / 47.6 — na 2.27.2.2 uma varredura simples de `getFieldsMapForFalco()` em `X/MpA` rende 96 chaves `sg_*` distintas, as mesmas 96 da contagem da 48.10, então o gap de 5 nomes abaixo não é reproduzido por esse método; found); o bloco é idêntico byte a byte entre 2.26.45.10 e 2.26.47.6, ou seja, inalterado nesse intervalo (found). Na 2.27.2.2 os ids wire 269-364 continuam todos presentes (found).

**Exceção do id 173 / `show_meta_ai_button_setting` (found, por identidade entre versões):** na 2.26.35.8 esse era um par limpo (`wam_id 173` <-> campo Java `A0h`). A partir da 2.26.45.10, `A0h` é reatribuído ao wam_id 172 (`secret_code_active`), deixando o id 173 e o nome `show_meta_ai_button_setting` ambos não populados (dormentes, não removidos) na mesma região de código-fonte do novo bloco `sg_*` — restaurado como um par confirmado por identidade entre versões, em vez de por qualquer referência dentro da classe.

**Não resolvido: pareamento de 97-vs-92 ids/nomes dentro do bloco `sg_*`.** Após remover a exceção do id 173, a série-âncora é de **96 novos ids wire sequenciais (269-364, ordem de declaração/alocação) vs. 91 novos nomes Falco `sg_*` (ordem alfabética estrita)** — um gap de 5, re-derivado independentemente na 2.26.47.6 a partir de uma decompilação jadx completa e limpa do projeto (descartando o método de remontagem de classe única da 2.26.45.10 como causa). As duas ordenações não compartilham chave comum dentro de `LX/0Tk;` ou sua superclasse `C0EN` (lida por completo na 2.26.47.6: apenas `code`/`samplingRate`/`bufferChannel`/`psId` e quatro métodos abstratos de mapa/serialize, nenhuma tabela de lookup de id de campo) — o zipping posicional é metodologicamente infundado aqui. Isso corresponde a um padrão pré-existente de id-wire-morto já nessa classe (os ids 49, 64, e uma série de 14 ids são cada um apenas-wire sem contraparte Falco), então a leitura mais plausível é que 5 dos 96 ids na faixa `sg_*` são apenas-wire — **mas quais 5 é desconhecido**, não recuperável a partir dessa classe ou de sua superclasse isoladamente. Resolver isso exige ou uma decompilação mais ampla de qualquer classe (se houver) que possua metadados de id de campo em outro lugar do app, ou um payload wire de `WamDaily` capturado em tempo real correlacionado com seu próprio payload Falco para a mesma instância de evento — ambos fora do escopo desta análise estática de evento único. (2.27.2.2: continua não resolvido; `X/MpA` não tem tabela de id/nome e a superclasse `X/0Ef` carrega apenas os quatro campos de metadados e métodos de mapa abstratos. Qual id wire carrega qual nome `sg_*` continua desconhecido, e com 96 chaves `sg_*` contra 96 ids wire o palpite de apenas-wire acima também não é sustentado pela contagem (inferido); desconhecido.)

Bindings da 2.27.2.2 relidos (found): 60 / 61 / 38 -> `A0V` / `A0W` / `A0X` (`is_rooted`, `is_using_custom_rom`, `is_whatsapp_plus_user`), 264 -> `A1b`, 265 -> `A0a`, 365 -> `A0Q`, 172 -> `A0i`, 378 -> `A11`; detector de root `X/00P.A0H`, detector de custom-ROM `X/00P.A0D`, populador `X/OXo`. Amostragem `(1,1,1,false)`, canal 0, psId -1 inalterados. A ordem das regras dos detectores não foi re-diffada.

Evidência: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`, `research/2.26.35.8/{analysis.md,field-catalog.json}`, `research/2.26.45.10/{notes.md,field-catalog.json}`, `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. Tratamento de privacidade

| Aspecto | Descoberta | Camada |
|--------|---------|------|
| Ids estáveis em lotes | nenhum JID ou número de telefone nos atributos comuns escritos pelo Java; `dedup_key` e `trace_id_int` são aleatórios por evento; o canal regular é autenticado pelo stream sobre o qual viaja | found / inferred |
| Ids de private-stats | UUID por chave em `WAMMetadataPSIDProfile-*`, global 6005 em buffers privados; rotação de 1, 7, 30, 90 dias ou nunca | found |
| Credencial anônima | token cegado assinado pelo servidor para uploads privados (10.1) | found; não-vinculabilidade inferida |
| Ids com hash e em texto puro | existem campos de id com hash (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`; função de hash não rastreada); também existem strings tipadas como JID (`reported_jid`, `e2e_sender_jid`; hashing antes do log não rastreado) | found (nomes), unknown |
| Reset | remoção de conta e nova inscrição chamam o reset nativo (`jvidispatchIO(12)`); um reset dos perfis PSID por ele não é demonstrado | found / unknown |
| Opt-out do usuário | nenhuma configuração, string ou flag encontrada que desative o WAM; a única string tipo-consentimento nos recursos diz respeito a diagnóstico de suporte. Uma configuração pode existir em caminhos de código não pesquisados | unknown |
| Controle pelo servidor | pesos por evento (8.2), props AB (13), config de `throttling_*` e `beacon_probability` (4); algoritmos são nativos | found; unknown |

---

## 13. Feature flags (props AB lidas nos caminhos de código acima)

| Prop | Tipo | Controla |
|------|------|----------|
| **9654** | bool | flush na conclusão do processamento offline (3.3); upload postergado enquanto mensagens offline estão sendo esvaziadas (9) |
| **15507** / **468** / **16047** | bool | upload não postergado durante uma chamada / durante uma chamada em grupo / flush após eventos de chamada |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | misto | chaves de config de inicialização do runtime (seção 4); na 2.27.2.2 apenas 6977, 9822, 12399, 9457, 9456 e 15205 ainda são lidas pelo código de init (`X/Of3`); 14310, 11981 e 11982 não alimentam mais uma chave de config (found) |
| **31314** | string | `"code:N;..."` taxa de gatilho de upload de log por código de evento |
| **5529** | int | jitter do cron diário |
| **12637** | bool | omite versão do SO, fabricante e atributos de companion (15, 287, 21, 12027, 707) |
| **31830** / **25576** / **34207** | bool | lista AB privada mesclada no atributo 5029 / campos opcionais de `wam_daily_permission` |
| **34494..34507, 35169, 35170** | – | array em `AbstractC38513Goh.A01` (16 ids, mesma contagem dos lotes de migração Falco 1..16); uso inferido |

Re-verificação 2.27.2.2 (found como constantes nas classes nomeadas): 9654 (`X/0RI`, `JniBridge`), 15507 e 468 (`JniBridge`), 5529 (`X/Mkp`), 12637 (`X/OhJ`), 31830 (`X/MKh`), 25576 e 34207 (`X/OWS`), 16047 e 31314 são props AB registradas (`X/09c` guarda 31314); seus pontos de leitura (flush no fim da chamada, gatilho de upload de log) não foram re-localizados, e o array de 16 ids `34494..35170` não foi re-verificado. Todos os valores são atribuídos pelo servidor; padrões não foram resolvidos.

---

## 14. Famílias de eventos notáveis

Os nomes são nomes Falco; ids e canais são das classes de evento. Listas de campos são os campos nomeados de `getFieldsMapForFalco()`. (2.27.2.2: ids, canal e peso relidos nos construtores para 854, 460, 2242, 5504, 2098, 2582 (todos inalterados); as listas de campos abaixo são a leitura da 2.26.41.6 e não foram re-extraídas.)

### 14.1 Mensagens

| Evento | id | Canal / peso | Campos notáveis |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 campos: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`, campos de efemeridade, edição/revogação, bot e IA privada |
| `wam_message_receive` | 450 | 0 / 20 | 58 campos: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`, campos de sticker e cartão de contato |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | privado (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 Chamadas

`WamCall` (id 462, canal 0) é criado a partir de estatísticas nativas (`ConvertFieldStats`, "can not construct com/whatsapp/fieldstats/events/WamCall") e tem aproximadamente 1.700 campos nomeados (1.716 pontos de `put` no mapa Falco). `WamJoinableCall` é o id 2572. A amostragem é `logSampleRatio` (campo 1120), e o evento recebe flush no fim da chamada (3.3). Outros eventos de chamada: 2582 `wam_call_stanza_receive` (peso 1000), 3452 `wam_call_critical_events`, 4568 `wam_call_user_journey`. A sinalização de chamada em si está em [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md).

### 14.3 Login e registro

| Evento | id | Campos |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 slots); ver [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | tempos de init (`contacts_sync_t`, `groups_init_t`, `total_t`); 30 campos incl. `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`, campos de foto de perfil e permissão |
| `wam_account_encryption_attestation` | 8164 | o nome sugere resultado de atestação (inferido); ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 Spam, denúncia, bloqueio

Os fluxos estão em [WA_REPORTING.md](WA_REPORTING.md) e [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) (`wam_wfacp_ban_action`, id 5028); lado WAM:

| Evento | id | Canal | Campos |
|-------|----|--------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | variantes do lado remetente |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | motivos de bloqueio de template de negócios |

### 14.5 Experimentos

`wam_wefr_client_exposure` (id 5504, realtime) registra exposição com `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily`. Carrega um campo LID de usuário (found; uso pelo servidor desconhecido). `wam_ui_action_real_time` (2098, peso 10) carrega apenas `chatd_internet_connectivity` e `dedup_key`.

---

## 15. Baileys (`baron-baileys-v2`, comparado com seu código-fonte)

O Baileys envia buffers WAM com o mesmo IQ do cliente Android.

| Aspecto | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | Android 2.26.41.6 | Camada |
|--------|--------------------------------------------------------|-------------------|------|
| Stanza de upload | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | mesma | found em ambos |
| Header | `"WAM"`, byte de versão 5, byte 4 = `1`, sequência `u16 BE` no offset 5, canal `0` no offset 7 | `"WAM"`, versão 5, byte 4 = `0`, sequência `u16 LE` no offset 29, canal no offset 31 (no arquivo com um contêiner `WMT` na frente) | found em ambos |
| Codificação de valor | `0/1` na tag, int8, int16/int32 LE, float64 LE, strings com comprimento u8/u16 LE/u32 LE, flag de id largo `0x08` | mesmos bits | found em ambos |
| Peso do evento | escrito como `-weight` | armazenado positivo nos arquivos de buffer | found em ambos |
| Canais, flush | apenas regular; flush a cada 30 s e após login, falhas apenas logadas | 0..3; rotação e transportes nativos | found |

A diferença na ordem de bytes da sequência e no sinal do peso não é um erro comprovado por este relatório: os arquivos em disco do Android não precisam ser iguais aos bytes que o transporte nativo envia, e o parser do servidor não foi observado. Nada nos caminhos de código de chat lidos aqui espera pelo estado do WAM; se o servidor reage a um upload ausente ou incomum é desconhecido (19).

---

## 16. Casos de erro

| Sintoma | Causa | Correção / observação |
|---------|-------|------------|
| Evento ausente nos buffers | sorteio de peso falhou (1-em-N), allowlist do canal 3, limite de armazenamento, "weight exceeds max" nativo, "have to drop event" | verificar peso 2.4 e props AB 8.2, 4 |
| Evento diário produz eventos de validação | a regra `ai_widget_installed` falha para todo `wam_daily` (3.2) | esperado nesta build |
| "WamJniBridge/upload postponed" | chamada ativa sem 15507 / 468, ou fila offline ainda esvaziando com 9654 | transitório; retentativas nativas (inferido) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | erro de IQ, timeout (32 s) ou interrupção | caminho de retentativa nativa / falha permanente |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | ordem de ciclo de vida nativa | Java espera em `A0K`; terminate é um estado nativo |
| Upload privado falha com 401 | credencial rejeitada | renovar via IQ `privatestats` (10.1) |

---

## 17. Distinções importantes

| Par | Diferença |
|------|------------|
| WAM vs Falco | eventos WAM passam pelo runtime nativo e buffers; o logger Java Falco (`C40099Hdc`, `FFLogger`) é um caminho paralelo que reutiliza as mesmas classes de evento pelo nome Falco. O lote de migração Falco 1..16 é por evento (`internalFalcoMigrationBatchNumber`) |
| Peso de evento vs feature flag | peso = amostragem 1-em-N e um multiplicador enviado com o evento; flags apenas controlam comportamento de transporte |
| Upload regular vs privado | regular = IQ `w:stats` no stream de chat; privado = transporte HTTP separado com uma credencial cegada |
| `psId` vs global 6005 | `psId` é um hash de chave estático na classe do evento; 6005 é um UUID rotativo escrito nativamente nos buffers privados |
| Id de campo vs id global | os espaços numéricos se sobrepõem (47 é um global; o campo 47 de um evento é diferente); o papel da tag desambigua |
| `wam-event/<name>` vs upload WAM | o primeiro envia logs do dispositivo pelo reporter de crash, o segundo envia buffers de métricas |
| Buffer em disco vs payload wire | o arquivo tem um contêiner `WMT` e padding; o layout do payload do IQ é inferido |

---

## 18. Fluxo completo

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. Desconhecidos

| Pergunta | Por que é desconhecido |
|----------|-------------|
| Bytes exatos do payload de upload versus o arquivo de buffer | transporte nativo não desmontado; apenas os limites do IQ foram vistos |
| Compressão e enquadramento de header dos uploads privados, origem da lista de endpoints | nenhum literal em Java ou nas strings; caminho HTTP nativo não rastreado |
| Intervalo de rotação nativo, cronograma de retentativa, peso máximo, regras de descarte, algoritmo de beaconing | código nativo stripado, sem decompilador para a biblioteca grande usada aqui |
| Significado dos atributos 495, 6833, 2795, 105 e várias flags de atributo; campos `WMT` nos offsets 8, 16, 20; campos `MTD` | origens não resolvidas, apenas valores |
| Se algum comportamento do servidor depende de WAM ausente ou incomum | lado do servidor |
| Hashing dos campos `*_jid`; presença de um opt-out voltado ao usuário | não rastreado por evento / não encontrado (ausência não é prova) |
| Timing de retentativa nativa, gatilho de rotação do PSID (tempo do cliente ou instrução do servidor), padrões das props AB | lógica nativa não rastreada; padrões vêm da config do servidor |
| Gatilho de crons diários além de `wam_daily` | apenas o registro de crons e o cron do `wam_daily` foram lidos |
| Qual wam_id mapeia para qual nome Falco `sg_*` para 5 dos 96 novos ids de migração de keystore (269-364) em `wam_daily`, a partir da 2.26.47.6 (§11.4; na 2.27.2.2 o pareamento continua desconhecido, e as contagens de ids e nomes são ambas 96) | 96 ids wire vs. 91 nomes `sg_*`, duas ordenações independentes sem chave compartilhada em `LX/0Tk;` ou sua superclasse `C0EN`; exige uma decompilação mais ampla ou uma correlação de payload wire-vs-Falco em tempo real |
| Qual dos `wam_id` 207, 208, 267, 268 mapeia para `webc_contacts_table_size` vs. `webc_filtered_contacts_size` em `wam_daily` (§11.4) | 4 ids apenas-wire, apenas 2 nomes Falco candidatos, nenhuma chave compartilhada; mesma forma de ambiguidade irredutível do bloco `sg_*`, mas um grupo separado |
