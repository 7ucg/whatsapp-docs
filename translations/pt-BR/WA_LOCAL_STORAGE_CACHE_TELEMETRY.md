<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp Local Storage: Caches and Telemetry — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Diretórios de cache no dispositivo (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, pequenos diretórios de controle), traces de desempenho QPL, registros de métricas VoIP, caches de transporte (Tigon, Fizz/mvfst, watls, Bloks, Flows), staging de crash/ANR e os armazenamentos de telemetria em `files/` (Falco `FFLogger.sql`, contadores de saúde, Lacrima, `app_state`): locais, formatos, retenção, o que é armazenado localmente. Somente estrutura, sem valores

---

## 1. Visão geral

Este relatório é o complemento de cache e telemetria de [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (bancos de dados, prefs, backups, comportamento de limpeza; os §9 e §10 dele trazem a forma curta do que é detalhado aqui). O pipeline de eventos WAM está em [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md), as AB props em [WA_AB_PROPS.md](WA_AB_PROPS.md), as libs nativas embarcadas em [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md), a sinalização de chamadas em [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Não repetidos aqui: schemas SQLite de `msgstore.db` e afins, a matriz de limpeza/logout, o inventário de chaves de SharedPreferences.

A evidência vem de três fontes de idades diferentes. Toda afirmação cita sua fonte quando ela não é a versão do cabeçalho:

| Tag | Fonte | O que pode provar |
|-----|-------|-------------------|
| 2.27.2.2 | smali do apktool consumer + strings de `Libs/*.so` (re-verificação do research archive em 2026-12-30, conferência pontual por `rg` na árvore 2.27.2.2 para este relatório) | literais de classe/campo/nome de arquivo, código de parsing de formato |
| 49.6 device | extração privada da estrutura de uma instalação 2.26.49.6 (apenas nomes de arquivo/tabela/coluna) | layout, tamanhos, contagens naquele build |
| 34.4 capture | levantamento do data-root de uma instalação de teste em 2026-08-28 (era 2.26.34.x) | layouts originais, formatos de bytes de arquivos pequenos |

Nada neste relatório é `tested` (nenhum caminho de código foi exercitado). Não existe data root de dispositivo 2.27.2.2, então todo tamanho, contagem e conteúdo de diretório abaixo é `unknown` para a 2.27.2.2, salvo indicação. Toda a análise é estática.

| Armazenamento | Caminho (sob o data root) | Formato | Dono | Backup | Seção |
|---------------|---------------------------|---------|------|--------|-------|
| Traces QPL | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, writer Java) | não (cache) | 3.1 |
| Config de amostragem QPL | `app_qpl/qpl_sampling_config_v2.<hash>` | serialização Java | Meta QPL / diretiva Falco | `unknown` | 3.2 |
| Registros de métricas VoIP | `cache/voip/*.json` | fragmento JSON, primeira linha com inteiro puro | stack de chamadas de `libwhatsapp.so` | não (cache) | 4 |
| Caches de transporte Tigon | `cache/tigon_http_client/`, `cache/tigon_cache/` | blobs binários | Meta Tigon/Fizz/mvfst | não (cache) | 5.1 |
| Cache de sessão watls | `cache/watls-sessions` | JSON + PSK serializado em Java | WhatsApp `com.whatsapp.net.tls13` | não (cache) | 5.2 |
| Cache de componentes Bloks | `cache/bloks_entrypoints_shared_templates_session_scoped/` | blob + metadados serializados em Java | biblioteca Bloks derivada do Instagram | não (cache) | 5.3 |
| Cache de entrypoints Flows | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | cache em disco com limite de tamanho | WhatsApp Flows | não (cache) | 5.4 |
| Caches de imagem / miniatura / sticker | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | binários de imagem | UI do WhatsApp | não (cache) | 6 |
| DB do WorkManager | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | excluído por design | 7.1 |
| Perfil WebView embutido | `app_webview/` | layout de perfil Chromium | navegador in-app | `unknown` | 7.2 |
| Registro de contas, controle de módulos/DSO | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / texto / bytes de flag | WhatsApp | `unknown` | 8 |
| Staging de crash / ANR | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | dumps, lista de hashes | reporters de crash | não (cache) / `unknown` | 9 |
| Armazenamento de eventos Falco | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Contadores de saúde Falco | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | registros com prefixo de comprimento | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Cache de experimentos Lacrima | `files/lacrima/experiments.bin` | binário, trailer CRC32 | `liblacrimajni.so` + Java | `unknown` | 11 |
| Tombstone de ciclo de vida do app | `files/app_state/<slot>` | texto preenchido com nulos | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Classes de backup e despejo (found, semântica do framework Android)

| Classe | API de diretório | Comportamento de despejo / backup |
|--------|------------------|-----------------------------------|
| Cache | `getCacheDir()` → `cache/` | o SO pode despejar a qualquer momento; nunca faz parte do auto-backup do Android |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | nunca incluído em backup, não é despejado |
| Arquivos privados | `getFilesDir()` → `files/` | persiste até a limpeza; inclusão em backup regida pelas regras do manifest em [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| Diretórios do app | `getDir(<name>)` → `app_<name>/` | mesma classe de `files/` |

---

## 2. Layout do data root das partes de cache/telemetria

```
<data root>/
├── cache/                      OS-evictable (43 subdirs, 14.9 MB on the 49.6 device; ~35 / 5.2 MB at 34.4)
│   ├── qpl/                    QPL NDJSON traces
│   ├── voip/                   call metric records
│   ├── tigon_http_client/  tigon_cache/   transport caches
│   ├── watls-sessions          TLS 1.3 PSK cache
│   ├── bloks_entrypoints_shared_templates_session_scoped/
│   ├── FLOWS_ENTRYPOINT_METADATA_CACHE/
│   ├── Crash Reports/ANR Variations/
│   └── thumb_decoded_cache/ webp_static_cache/ stickers_cache/ ...
├── no_backup/                  WorkManager DB, GMS marker
├── app_webview/                Chromium profile of the in-app browser
├── app_qpl/                    QPL sampling configs
├── app_account_switching/  modules/  lib-assets/  app_light_prefs/
├── files/
│   ├── falco/                  FFLogger.sql, fflogger_health_counters.bin, hc_v2/
│   ├── lacrima/                experiments.bin (+ .lock)
│   ├── app_state/              lifecycle tombstone
│   └── wam/                    WAM runtime dir (see WA_WAM_ANALYTICS.md)
└── accounts/<dir_id>/          per-account root: cache, databases, files, no_backup, shared_prefs
```

Contas secundárias mantêm seus próprios `cache/`, `files/` e `no_backup/` sob `accounts/<dir_id>/` (found, 49.6 device: o dir `1013` tinha cerca de 169 MB; `1008`/`1009` eram esqueletos quase vazios). Quais das classes de cache abaixo são duplicadas por conta é `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL é o framework de instrumentação de desempenho Android da Meta. É independente do WAM: o WAM define eventos de analytics, o QPL registra traces de marcadores cronometrados e tem sua própria config de amostragem. Sem evidência de que um use o transporte do outro (found: ausência no código/dados levantados, `inferred` que são independentes).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (found, literais do writer 2.27.2.2; layout de 34.4 / 49.6)

JSON delimitado por quebra de linha, um arquivo por versão do app (49.6 device: `qpl_2.26.47.5_0.txt` 109 KB / 143 linhas e `qpl_2.26.49.6_0.txt` 42 KB / 53 linhas; 34.4: dois arquivos de cerca de 14 KB e 22 KB, 46 registros no maior). O writer é o writer de sistema de arquivos do QPL (`X/0C7` na 2.27.2.2; `X/0C3` na 49.6; apenas localizador). As partes de nome de arquivo `qpl` e `qpl_` são literais ali.

Linha 1 (cabeçalho): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Chave | Tipo | Significado |
|-------|------|-------------|
| `marker_id` | int | id do marcador QPL (também literal em `X/1fs`) |
| `instance_id` | int | instância desse marcador |
| `action_id` | int | ação terminal do marcador |
| `method` | string | método de amostragem, valor observado `random_sampling` |
| `per_user` | literal no writer | presente como string de chave na 2.27.2.2/49.6; se é emitido em todo registro é `unknown` |
| `sample_rate` | number | taxa de amostragem aplicada |
| `duration_ns` | int | duração do marcador |
| `wa_ab_key2`, `wa_ab_expo_key` | string CSV | chaves de AB prop / chaves de exposição ativas para o marcador |
| `points[]` | array | linha do tempo `{name, time_since_start_ns}`; nomes observados `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | observados `operation_name`, `data_format`, `doc_id` (strings) |
| `annotations_bool` | object | observados `has_data`, `is_pando` |

Classe de conteúdo observada (34.4): marcadores de tempo de requisição GraphQL/MEX, ou seja, um trace de desempenho de requisição de rede do lado do cliente, indexado por `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` a partir das anotações `operation_name` / `doc_id` e dos nomes em `points`. Se marcadores não relacionados a rede são escritos é `unknown`. A política de rotação / poda de arquivos de versões antigas é `unknown` (duas versões coexistiam no 49.6 device).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (found)

| Propriedade | Valor | Fonte |
|-------------|-------|-------|
| Padrão de nome | `qpl_sampling_config_v2.%s` (`%s` = hash de 64 hex); `qpl_sampling_config_v2_%s` também aparece em `FFSamplingBridgeJava` (2.27.2.2; se é novo vs 49.6 é `unknown`) | smali 2.27.2.2 (`X/XeS`, `FFSamplingBridgeJava`) |
| Contêiner | `java.io.ObjectInputStream`, magic `AC ED 00 05` | 34.4 capture + smali |
| Primeiro campo | `int` versão da config, conferido contra uma versão suportada (`unsupported config version %d`) | smali 2.27.2.2 |
| Tag de log / erro | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | smali 2.27.2.2 |
| Diretiva relacionada | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (diretiva Falco HyperThrift carregada na config) | smali 2.27.2.2 |
| Contagem / tamanho de arquivos | 4 arquivos, 6,5 a 7,4 KB (34.4); 5 arquivos, 6.559 a 8.986 B (49.6 device) | capturas |
| Vocabulário legível | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | strings de 34.4 |

O vocabulário se lê como configuração de amostragem de câmera/efeitos AR (`inferred`: os nomes de campo `effect_instance_id`, `model_type`, `style_type`). Os valores de taxa de amostragem por marcador não foram desserializados (`unknown`).

**Sensibilidade (found, 34.4 capture):** as strings extraídas das quatro configs continham strings em formato de token ativas e um identificador numérico de dispositivo/sessão, aparentemente de um objeto de contexto de autenticação serializado junto com as regras de amostragem (causa `inferred`). Trate `app_qpl/` como um diretório de credenciais; nenhum valor é reproduzido aqui. Se as configs da 49.6/2.27.2.2 ainda embutem strings de token não foi verificado.

---

## 4. `cache/voip/*.json`: registros de métricas de chamada no dispositivo

Armazenamento local e despejável de registros de qualidade e histórico de chamadas, escrito pela stack nativa de chamadas (`libwhatsapp.so`). As strings de tipo de registro e de campo estão presentes na lib 2.27.2.2 (found: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**Formato de arquivo (found, 34.4 capture):** não é JSON padrão apesar da extensão. A primeira linha é um inteiro decimal puro (valores de 10 dígitos observados; o significado, comprimento ou checksum, é `unknown`), seguida de um fragmento JSON sem chaves envolventes:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

Todos os valores, inclusive números, são strings entre aspas.

| Arquivo | Campos de registro observados (34.4) | No 49.6 device |
|---------|--------------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (com hash, não IPs brutos), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | ausente |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | ausente |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | presente |
| `kCallingHistoryDialRecordType_record.json` | mesmo wrapper, histórico de chamadas do caminho de discagem (2,2 KB em 34.4; campos não enumerados) | presente |
| `uaqc_record_record.json` | mesmo wrapper, registro de qualidade de chamada (2,9 KB em 34.4; campos não enumerados; a expansão de `uaqc` é `unknown`) | ausente |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | presente |

Seis arquivos em 34.4 (202 B a 2,9 KB), três no 49.6 device. `call_participants_identifier` é um valor de agrupamento por chamada; se é reversível a um JID é `unknown`. Este armazenamento são métricas locais, distinto das mensagens de sinalização em [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Se esses registros alimentam um evento WAM de chamada (por exemplo `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)) é `unknown`.

---

## 5. Caches de rede e de componentes

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon é a stack de cliente HTTP/QUIC da Meta. `tigon_http_client` é um literal no smali (`X/1gD`, também `tigon_http_client_dgw`); `tigon_cache` é montado por `TeeTigonHttpClient` via `File(getCacheDir(), "tigon_cache")` (2.27.2.2, found). Os nomes de arquivo de retomada `mvfst_resumption_fizz` e `secure_tcp_resumption_fizz` são strings apenas em `libwhatsappmerged.so`, não na nova `libdgw-tigon-service.so` (found, 2.27.2.2).

| Arquivo | Função | Tamanho 34.4 | Tamanho 49.6 device | Tier |
|---------|--------|--------------|---------------------|------|
| `tigon_http_client/dns` | hostname + timestamps + campos em formato de TTL; os hosts legíveis são nomes de CDN/API do WhatsApp (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | found (nomes); limites de campo `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | cache de retomada de sessão QUIC (mvfst/Fizz) | 4,9 KB | 7.164 B | found (nome); conteúdo `inferred` como tickets TLS/QUIC |
| `tigon_http_client/secure_tcp_resumption_fizz` | cache de retomada de sessão TCP TLS 1.3 (Fizz) | 708 B | 1.408 B | idem |
| `tigon_cache/dns` | segundo cache de DNS | n/d | 302 B | found (49.6) |
| `tigon_cache/secure_tcp_resumption` | segundo cache de retomada | n/d | 686 B | found (49.6) |

Os blobs de retomada são sensíveis por padrão (`inferred`: guardam segredos de session ticket); não decodificados e não transcritos. O conteúdo de qualquer um dos diretórios na 2.27.2.2 é `unknown`.

### 5.2 `cache/watls-sessions`: cache de PSK TLS 1.3 do WhatsApp

Descrição completa em [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md); aqui só o delta. Código: `X/0nU` (`WtPersistentSessionCacheImpl`, tags de log `readSession`, `putSession`, `removeSession`, `getCacheDir`) na 2.27.2.2.

| Aspecto | 34.4 capture | Código 2.27.2.2 (found) |
|---------|--------------|-------------------------|
| Local | `cache/watls-sessions` como um arquivo, nome = base64 de `<sni>#<port>#<cipher>` | diretório `watls-sessions` sob `getCacheDir()`; no 49.6 device era um **diretório vazio** |
| JSON | `{sni, port, cipher, psks[]}` | adiciona `certs[]` de `{type, data}` (tipo de certificado + bytes codificados) |
| Classe PSK | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; nenhuma string `WatCache` permanece |
| Campos PSK | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

O layout em disco na 2.27.2.2 (nome de arquivo, conteúdo JSON) é `unknown`: o código escreve as mesmas chaves, mas nenhuma instância preenchida da 2.27.2.2 ou 49.6 foi observada. Os bytes secretos do PSK são material de chave ativo e não são transcritos.

### 5.3 Cache de component-query do Bloks (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Item | Valor | Tier |
|------|-------|------|
| Layout | um blob com nome de hash (24 KB em 34.4) + `__disk_metadata`; subdir `__out_of_scope__/` em 34.4; subdirs `1013/` e `__out_of_scope__/` na 49.6 (apenas arquivo de metadados) | found (capturas) |
| Classe de metadados | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (serializada em Java; `smali_classes6` na 2.27.2.2) | found |
| Campos | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, novo desde a 49.6), `resources` (`BloksComponentQueryResources`); `toString` ainda nomeia apenas o primeiro | found (2.27.2.2) |
| Tamanho de `__disk_metadata` | 332 B em 34.4; 26 B no 49.6 device (começa com `AC ED 00 05 73 72`, curto demais para o objeto completo) | found; motivo da queda de tamanho `unknown` |

Os nomes de pacote `com.instagram.*` mostram que a biblioteca Bloks é código compartilhado Instagram/Meta, não específico do WhatsApp (found). Contexto de UI orientada pelo servidor em [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Item | Valor | Tier |
|------|-------|------|
| Código | `X/EK6` monta `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` com limite de 1 MiB (`0x100000`) por meio de uma classe de cache Closeable (`X/HXx`) | found (2.27.2.2) |
| Chaves | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | found (2.27.2.2) |
| Em disco (34.4) | duas entradas de 105 bytes com nome de hash + `journal` no formato `libcore.io.DiskLruCache` (linha magic, versão `1`, `DIRTY`/`CLEAN <key> <size>`) | found (34.4) |
| Em disco (49.6 device) | diretório ausente | found |
| Que a classe é um `DiskLruCache` | pelo formato do journal em 34.4; para a 2.27.2.2 apenas `inferred` (classe não nomeada por essa string) | `inferred` |

Guarda metadados de entry points do WhatsApp Flows (chaves de contexto de clique em anúncio / CTWA por nome; semântica `inferred`).

---

## 6. Caches de mídia e imagem (`cache/`)

Apenas estrutura e nomes; o conteúdo das imagens não foi aberto. Binários com nome de hash ou id.

| Diretório | Classe de conteúdo | Tamanho / contagem | Tier |
|-----------|--------------------|--------------------|------|
| `thumb_decoded_cache` | miniaturas decodificadas, LRU em disco de **52.428.800 B (50 MiB)** (`0x3200000` ao lado do nome; `X/Gtc` na 2.27.2.2) | 27 arquivos em 34.4 | found |
| `webp_static_cache` | webp estático (sticker/emoji) | 45 arquivos em 34.4 | found (nome) |
| `stickers_cache`, `stickers_preview_images` | dados e prévias de stickers | `unknown` | found (nome) |
| `Profile Pictures/` | `.jpg` nomeado por um id numérico puro, escopo de conta | 4 arquivos em 34.4; esquema numérico `unknown` (derivado de JID/LID é `inferred`, não confirmado) | found |
| `ProfilePictureTemp/`, `avatar-temporary/` | staging | vazios em 34.4 | found |
| `interop_image_cache` | cache de imagens para chats de interop | 4 arquivos em 34.4 | found (nome) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | artwork, assets de efeitos AR, assets de UI de ML para digitalização de documentos | `unknown` | found (nome) |
| `WebView` | cache HTTP do WebView do sistema, distinto de `app_webview/` | `unknown` | found (nome) |
| `.facebook_cache` (75 arquivos), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | novos no 49.6 device vs 34.4 | contagens `unknown` exceto `.facebook_cache` | found (49.6 device) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | nomeados em [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) a partir do código | `unknown` | found (código) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | diretórios de staging, vazios em 34.4 (`bk_cache_dir` tinha um `journal` de 31 bytes); finalidade pelos nomes, `inferred` | vazios | found (nomes) |

Arquivos soltos apenas em 34.4: seis arquivos `.tmp` com nome numérico (514 a 744 B) e `MessageHistory.db.lck` (0 B); ambos ausentes no 49.6 device. `MessageHistory.db.lck` não está presente no smali/assets da 2.27.2.2 e é tratado como não-stock (ver §8.2). A mídia persistente (a árvore `Media/WhatsApp <Category>/`) não é cache: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` e `app_webview/`

### 7.1 `no_backup/` (found, 34.4 e 49.6 device: exatamente estas entradas, 632 a 640 KB)

| Arquivo | Conteúdo | Por que aqui |
|---------|----------|--------------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | DB SQLite do AndroidX WorkManager (jobs em segundo plano adiados), modo WAL; 112 KB + 32 KB + 495 KB em 34.4 | um dispositivo restaurado não deve retomar jobs de uma instalação anterior (justificativa `inferred`) |
| `com.google.android.gms.appid-no-backup` | marcador de 0 byte do Play Services | convenção padrão do GMS (o instance-id não deve ser restaurado); não é código do WhatsApp |

### 7.2 `app_webview/`: perfil Chromium privado do app para o navegador in-app

Diretório de dados padrão do Chromium WebView (perfil `Default/`), separado do cache de sistema `cache/WebView`. A origem IndexedDB presente é `https_flows.whatsapp.net_0`, então o perfil carregou páginas do WhatsApp Flows (found). Contexto de script injetado: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) e o tópico do research archive `in-app-browser-scripts`.

| Caminho | Conteúdo | Estado observado |
|---------|----------|------------------|
| `Default/Cookies` (+ `-journal`) | armazenamento de cookies SQLite (schema não extraído) | presente |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | IndexedDB em LevelDB da origem Flows | minúsculo (maior arquivo 208 B em 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | LevelDBs de web storage | quase vazios |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | armazenamentos de recursos do Chromium | vazios / quase vazios |
| `Default/Preferences` | JSON; em 34.4 90 B apenas com `aw_client_hints_cached_per_origin_map` para `https://flows.whatsapp.net` (lista de códigos numéricos de UA-hint) | não tem mais 90 B na 49.6 |
| `Default/blob_storage/<uuid>` | armazenamento de blobs do Chromium | novo no 49.6 device |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; controle de saída limpa do WebView | 81 B em 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (seed UMA de baixa entropia do Chromium, por design não é um id estável de dispositivo) | 196 B em 34.4 |
| `webview_data.lock` | marcador de lock de 18 bytes | presente |

49.6 device: 45 arquivos, 240 KB, todas as partes nomeadas presentes. Este é estado próprio do Chromium, não código do WhatsApp; o conteúdo de cookies/IndexedDB não foi lido.

---

## 8. Pequenos diretórios de controle

### 8.1 Arquivos e formatos

| Caminho | Formato | Conteúdo (somente nomes) | Tier |
|---------|---------|--------------------------|------|
| `app_account_switching/accounts` | JSON, 224 B (34.4), 354 B (49.6 device) | `allAccounts[]` (cada um uma string JSON contendo JSON escapado), `current_max_multi_account_unique_dir_id`; por conta `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 adicionam `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` como strings), `paymentsOnboardedLid` (`X/18L` `AccountsRegistryFile` readJson/writeJson na 2.27.2.2) | found |
| `app_account_switching/active_account` | 0 B em 34.4 e 49.6 | dir id ativo conforme [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | found |
| `modules/usage_log` | uma linha ASCII tipo CSV por módulo | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore` literal `usage_log`) | found |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | módulo comprimido de recursos de locale | `i18n_de` em 34.4; `i18n_de` e `i18n_en` no 49.6 device | found (nomes) |
| `lib-assets/dso_deps` | 220 B, binário/texto misto | caminho de instalação de `base.apk` sob `/data/app/~~<random>/...` contra o qual a resolução de DSO foi calculada | found |
| `lib-assets/dso_lock` | marcador de lock de 0 B | n/d | found |
| `lib-assets/dso_state` | 1 byte (`0x01` no 49.6 device) | flag de estado | found |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | binário de 5 B | arquivo de flag; chaves `AppModules::*` e `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` em `X/0sM` | found (nomes); layout `inferred` como bitset/booleano bruto |

Os nomes DSO (`dso_state`, `dso_lock`, `dso_deps`) são literais em `X/OeX`, `X/OET`, `X/MUK` (2.27.2.2). Isto é o controle de carregamento dinâmico de bibliotecas nativas do sistema de módulos, não dados do usuário.

### 8.2 Artefatos que não são stock

| Artefato | Por que excluído | Tier |
|----------|------------------|------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | diagnósticos do módulo Xposed WAEnhancer vistos na captura 34.4; nenhuma das strings ocorre no smali ou assets da 2.27.2.2. Apenas evidência de ausência: "não está no APK stock", não prova sobre o mod. Ver [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | found (ausência) |

Nenhum desses existe no data root do 49.6 device, e nenhum arquivo de mod foi observado ali (found).

---

## 9. Buffers de crash, ANR e log

Arquivos de log e staging de minidump estão listados em [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (`files/Logs/whatsapp.log` com rotação para `.gz` datados, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Adições deste levantamento:

| Item | Observação | Tier |
|------|------------|------|
| `cache/Crash Reports/ANR Variations/<hash>` | pequeno arquivo de texto: 5 tokens `<hex>-<hex>` separados por vírgula (34.4); arquivo de 92 B ainda presente no 49.6 device; sem texto de stack nem símbolos; a leitura como chave de agrupamento (deduplicar ANRs semelhantes antes do upload) é `inferred` | found (layout); finalidade `inferred` |
| Origem de `ANR Variations` | a string não está no smali da 2.27.2.2; provavelmente framework ou nativo, não afirmado | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | vazios em 34.4; finalidade de staging pelos nomes | found (nomes) |
| `last-exit-info` do WebView | registro de saída limpa em nível de WebView (7.2) | found |
| Traces QPL | marcadores de tempo, sem dados de crash (§3.1) | found |

Se arquivos de crash/ANR carregam JIDs ou conteúdo de mensagens não foi examinado (`unknown`). O upload de logs do dispositivo guiado por WAM (AB string prop 31314, `code:N;code:M`) está em [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco é o substrato de logging de eventos de cliente multiproduto da Meta, embutido no APK do WhatsApp em `libffsingletonmerged.so` (2.419.144 B na 2.27.2.2; 2.379.240 B na 49.6; possui as strings `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version`; found). O lado Java apenas cria o diretório.

### 10.1 Relação com o WAM (found / inferred)

Eventos WAM são espelhados no Falco como eventos `wam_<name>_shadow` / `_shadow_sampled`; o logger Java `X/1fv` anexa `_shadow` ou `_shadow_sampled` a um nome e registra `event.logged` (found, 2.27.2.2). Chamar o Falco de "o transporte/armazenamento Android pelo qual o WAM faz shadow-logging" é uma arquitetura `inferred` a partir de nomenclatura e coocorrência; nenhum caminho de código ponta a ponta foi rastreado. O Falco também guarda eventos não-WAM, portanto não é específico do WhatsApp (found: `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated` entre os nomes configurados). Se a convenção `_shadow` no Android está ligada em código ao campo `falcoName` das classes de evento WAM é `unknown` (ver [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 Schema de `FFLogger.sql`

Banco SQLite ativo apesar da extensão `.sql`. 34.4: writer SQLite 3.53.2, versão de schema 4, 11 MB incl. WAL. 49.6 device: SQLite 3.54.1, `user_version` 18, 643 KB + 4,4 MB de WAL. Na 2.27.2.2 o conjunto de strings `CREATE`/`ALTER` da lib nativa é idêntico ao da 49.6 (found).

| Tabela | Colunas (DDL 34.4) | Função | Linhas 34.4 | Linhas 49.6 device |
|--------|--------------------|--------|-------------|--------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | uma linha por contexto de identidade/sessão de logging; carrega todo identificador de dispositivo/sessão/conta ao qual os eventos são atribuídos | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | eventos registrados; payload em `extra`/`extra_binary` (não inspecionado) | 95 | 3 |
| `buffer_event` | como `event` sem `debug_token`, `lane` | staging pré-flush | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | cache de claims de consentimento/autorização com TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | lote de upload preparado/enviado (`request_data` = payload serializado, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | restrições de coleta/amostragem baseadas em expressão | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | catálogo de configuração por evento | 2.616 | 3.479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | cache de checksum de integridade | 1 | 2 |

Índices: `event_0` em `event(requested_latency)`, `collection_constraint_0` em `collection_constraint(identities_hash)` (34.4); o 49.6 device adiciona `event_1` e `event_2`.

Mudanças no 49.6 device (found): `event` e `buffer_event` ganham `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` é declarado `DEFAULT 0`; as migrações são baseadas em `ALTER`. `amendment_outbox` **não** é uma tabela de `FFLogger.sql`: é um conjunto de strings de um armazenamento separado de outbox de request-stream do bladerunner na mesma lib nativa (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), ausente do DB do 49.6 device; se persiste em arquivo é `unknown`. Novas strings da 2.27.2.2 perto dele: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (found; significado não rastreado).

`batch` crescer mais rápido que `event` (357 vs 95 em 34.4) combina com uma linha de `batch` por contexto de sessão/login mesmo com poucos eventos (`inferred`; nenhum caminho de código rastreado). `batch` guarda identificadores de dispositivo, family-device, sessão, conta e actor: a atribuição de identidade da telemetria local vive aqui, valores não lidos.

### 10.3 Nomes de evento na tabela `event`

| Captura | Valores distintos de `event.name` | Tier |
|---------|-----------------------------------|------|
| 34.4 (11 valores) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | found |
| 49.6 device (2 valores, 3 linhas) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | found |

Todos os 11 nomes de 34.4 são literais na tabela de nomes shadow da 2.27.2.2 (`X/0uR`); `canonical_ent_recovery_primary` também em `X/FRP`, `X/Fir`; `wa_android_storage_monitoring` em `X/RHz`; `wam_ts_navigation_shadow` em `X/0uR`, `X/Fic`; `wa_pathfinder_android` em `X/1gO` (found, 2.27.2.2). Quais nomes um dispositivo 2.27.2.2 guarda é `unknown`.

### 10.4 Catálogo `event_config`

| Medida | 34.4 | 49.6 device | Tier |
|--------|------|-------------|------|
| `event_name` distintos | 2.616 | 3.479 (todos os 2.616 mantidos, 863 novos) | found |
| Contendo `wam_` | 2.353 (90%) | 2.842 (82%) | found |
| Sem `wam_` | 263 (10%) | 637 | found |
| Com prefixo `_test$` | 659 | 659 (inalterado) | found |

O catálogo é o conhecimento configurado do cliente sobre eventos registráveis, não o que foi registrado. `_test$` é um literal no smali (`X/1fv`, `X/1P6`, `X/0yj` na 2.27.2.2; em `X/1fv` concatenado a um nome de evento; na classe `X/0oq` da 49.6 um elemento de uma lista de dois itens `{"", "_test$"}`): uma variante de prefixo de nome de evento (`inferred`); sua semântica (QA, coorte, namespace) é `unknown`.

### 10.5 `fflogger_health_counters.bin` e `hc_v2/`

| Propriedade | Valor | Tier |
|-------------|-------|------|
| Tamanho | exatamente 2.097.152 B (2 MiB), `file(1)` = `data`, sem magic | found (ambas as capturas) |
| Ocupação | 7.514 bytes não nulos (0,36%) em 34.4; 3.515 (0,17%) no 49.6 device | found |
| Registro | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | found (layout); largura do contador `inferred` |
| Forma da chave | `<event_or_component>$#<stage>` (separador `$#`), algumas chaves sem sufixo | found |
| Stages vistos | `event.logged`, `event.persisted`, `event.captured` (novo na 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | found |
| Valores | inteiros pequenos (1 a 8 amostrados) | found (34.4) |
| `hc_v2/` | novo diretório no 49.6 device com um arquivo de 56 bytes nomeado pelo hex do package id | found; formato `unknown` |

Lê-se como o Falco contando os próprios stages do pipeline (`inferred`): `event.logged` / `event.persisted` / `event.captured` estão na lib nativa; `wa:wa_analytics_captured` é um literal em `X/1fv` e `WAFalcoLoggerImpl`, não no nativo; `$#` é um literal em `X/0qC` (2.27.2.2). Cerca de 100 chaves são parseadas sequencialmente no arquivo 49.6. Um buffer fixo de 2 MiB com ocupação abaixo de 1% é consistente com uma tabela pré-dimensionada (`inferred`).

### 10.6 Prefs adjacentes ao Falco (somente nomes, 49.6 device)

| Arquivo | Chaves |
|---------|--------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | por conta `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Stamps de sincronização de relógio na lib Falco (2.27.2.2 vs 49.6, found por diff de `strings`)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | todos ausentes |
| n/d | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | adiciona `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` |

Que os stamps passaram de uma tag estilo HMAC para campos de identidade de boot é `inferred` pela ausência/presença de strings; se a tag ainda é com chave é `unknown`; o código não foi desmontado.

---

## 11. Cache de experimentos Lacrima (`files/lacrima/`)

O layout de bytes, o trailer CRC e a leitura big-endian corrigida estão em [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). Resumo e adições:

| Item | Valor | Tier |
|------|-------|------|
| `experiments.bin` | 59 B (34.4 e 49.6 device, ambas as contas); `experiments.bin.lock` 0 B | found |
| Formato (leitor 2.27.2.2 `X/07J`) | magic `LEXP` (`0x4c455850`), versão de 1 byte = 1, contagem de entradas u16 BE, por entrada comprimento de nome u16 BE + nome + valor tipado (byte/short/int/long), trailer CRC32; "CRC mismatch, deleting experiments file" | found |
| Flags presentes | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, valores zero | found (34.4 / 49.6) |
| Sidecars | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ variantes `.tmp`); escrita via `experiments.bin.tmp`, "Atomic rename failed, falling back to direct write" | found (literais smali) |
| `libmlock.so` (novo na 2.27.2.2, 42.048 B) | `MLockedFile.mlockBuffer/munlockBuffer`; o fallback registra "Failed to initialize mlocked file, using fallback" e depois "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | found; "fixa buffer na RAM" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4), 163.144 B (2.27.2.2) | found |
| Relação com AB props | finalidade semelhante (cache de experimentos do cliente), mas um blob binário de 2 entradas vs milhares de props com código numérico; sem nomenclatura nem formato de wire compartilhados | found (ausência) / relação `unknown` |

---

## 12. `files/app_state/<slot>`: tombstone de navegação da UI

| Propriedade | Valor | Tier |
|-------------|-------|------|
| Tamanho | exatamente 2.048 B, texto preenchido com nulos, sem magic | found (34.4, 49.6 device) |
| Nome do slot | `0` em 34.4, `1` no 49.6 device; derivação não rastreada para a 2.27.2.2 | `unknown` |
| Conteúdo | primeira linha numérica (descartada pelo leitor), depois tokens de stage separados por quebra de linha | found |
| Tokens (34.4) | `AppInit Resume`, `AppInit End` | found |
| Tokens (49.6 device) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (mais) | found |
| Tokens (código 2.27.2.2, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | found |
| Leitor | `UiNavigationPersistenceManager` (log: `uitombstone not initialized`), `BufferedReader`, primeiro `readLine()` descartado, preenchimento `\u0000` tratado (era `X/0Bq` na 49.6) | found |
| Significado da linha 1 (PID, contador de boot, outro) | não parseada pelo leitor; descartado como constante fixa | `unknown` |

Lê-se como um breadcrumb de navegação de tamanho fixo para crash/reinício (`inferred`).

---

## 13. `files/e2e/`

Levantamento 34.4: o diretório existia, 0 arquivos. 49.6 device: **não existe** em nenhuma das contas. Nenhum smali constrói um diretório chamado `e2e` (os únicos literais `e2e` são tags de tipo de job como `SendE2eStatusJob`, found, 49.6). O estado Signal vive em `databases/axolotl.db` (WAL presente no 49.6 device; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Se algum caminho da 2.27.2.2 cria `files/e2e/` não foi reverificado (`unknown`).

---

## 14. O que telemetria e caches guardam localmente

| Armazenamento | Classes de dados guardadas | Identificadores armazenados | Tier |
|---------------|----------------------------|-----------------------------|------|
| Traces QPL | tempo de requisição, chaves AB, `doc_id`, nome da operação, flags de formato de payload | nenhum id de conta observado no conjunto de chaves (found); strings de chave AB expõem a participação em experimentos | found |
| Config de amostragem QPL | regras de amostragem, vocabulário de efeitos AR, contexto de autenticação serializado | strings em formato de token e um id numérico de dispositivo/sessão (34.4) | found (34.4) |
| `cache/voip` | bitrates, RTT, perda de pacotes, duração de chamada, motivos de término, contagens de participantes | IPs próprio/par com hash, id de grupo de participantes por chamada | found (34.4) |
| Falco `batch` | contexto de identidade/sessão | device id, family device id, session id, account id, actor id, uid (nomes de coluna; valores não lidos) | found (schema) |
| Falco `event` | eventos WAM shadow-logged + eventos nativos do Falco | `trace_id`, `debug_token`, sessão via `identities_hash` | found (schema) |
| Falco `claim` | claims de consentimento/autorização | principal com hash | found (schema) |
| Contadores de saúde | contadores de stage por evento | nenhum | found |
| Lacrima | flags de experimento | chave `waxl_user_id` em `lacrima.xml` (apenas nome da pref) | found (nomes) |
| `app_state` | breadcrumbs de stage da UI | primeira linha numérica (significado `unknown`) | found |
| Caches de rede | entradas de DNS, tickets TLS/QUIC e segredos PSK, payloads de componentes | nomes de host de CDN do WhatsApp; segredos de ticket/PSK | found / `inferred` para o conteúdo dos tickets |
| `app_account_switching/accounts` | registro de contas | JID, LID, nome de exibição, username por conta | found (nomes de chave) |

Retenção (o que o código ou o formato realmente limita):

| Armazenamento | Limite | Tier |
|---------------|--------|------|
| `thumb_decoded_cache` | LRU de 50 MiB | found |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | limite de 1 MiB | found (2.27.2.2) |
| Falco `claim` | TTL `expires_at` | found (coluna) |
| Contadores de saúde | buffer fixo de 2 MiB | found |
| `app_state` | fixo 2.048 B | found |
| `experiments.bin` | excluído em CRC mismatch | found |
| PSK TLS / tickets | `ticketLifetime` por ticket (campo da RFC 8446) | found (nome do campo) |
| Qualquer entrada de `cache/` | despejo pelo SO | found (semântica do framework) |
| Arquivos QPL, `cache/voip`, rotação e limpeza pós-upload de Falco `event` / `batch` / `upload` | não determinado | `unknown` |

---

## 15. Resumo do delta de versão

| Item | 34.4 capture | 49.6 device / 49.6 code | 2.27.2.2 |
|------|--------------|-------------------------|----------|
| `cache/` | 5,2 MB, ~35 subdirs | 14,9 MB, 43 subdirs | `unknown` |
| Classe PSK watls | `WatCache$WsPsk` | `WtCachedPsk`, `certs[]` adicionado | `WtCachedPsk` confirmada |
| Bloks `DiskCacheMetadata` | 2 campos | + `responseWallClockTimestampMs` | confirmado |
| Configs `app_qpl` | 4 arquivos | 5 arquivos; int de versão + diretiva Falco | `qpl_sampling_config_v2.%s` + literal da variante `_%s` |
| `cache/voip` | 6 arquivos | 3 arquivos | strings confirmadas em `libwhatsapp.so` |
| `tigon_cache/` | ausente | presente (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` o monta |
| FFLogger | 8 tabelas, schema v4 | + colunas de relógio, `user_version` 18 | strings de tabela/coluna idênticas à 49.6 |
| Sincronização de relógio Falco | n/d | strings de stamp estilo HMAC | campos de identidade de boot |
| Formato Lacrima | lido como u16 LE | CRC32 verificado, BE | confirmado; + `libmlock.so` |
| JSON `accounts` | 6 chaves | + campos de logout, `paymentsOnboardedLid` | confirmado |
| `files/e2e/` | dir vazio | ausente | `unknown` |
| Artefatos WAEnhancer | presentes | ausentes | não está no smali stock |

---

## 16. Distinções importantes

| Não confundir | Distinção |
|---------------|-----------|
| Falco vs WAM | O WAM define eventos e o formato de wire TLV; o Falco é o logger/armazenamento de toda a Meta pelo qual as cópias shadow passam no Android (`inferred`). O Falco também registra eventos não-WAM |
| QPL vs WAM | QPL = traces de marcadores cronometrados + sua própria config de amostragem; sistemas independentes |
| Lacrima vs AB props | ambos são caches de experimentos do cliente; formato, escala e proveniência de plataforma diferentes |
| `watls-sessions` vs `tigon_http_client/*_resumption_fizz` | dois armazenamentos independentes de retomada TLS: caminho de CDN de mídia específico do WhatsApp vs a stack Meta Tigon/Fizz compartilhada |
| `app_webview/` vs `cache/WebView` | perfil Chromium privado do app vs cache HTTP do WebView do sistema |
| `no_backup/` vs `cache/` | ambos excluídos do backup; `no_backup/` não é despejado, `cache/` é |
| `amendment_outbox` vs tabelas do FFLogger | o outbox é um armazenamento bladerunner separado, não está em `FFLogger.sql` |
| Capturas de dispositivo vs 2.27.2.2 | tamanhos e conteúdos vêm de builds mais antigos; a evidência da 2.27.2.2 é apenas código/strings de lib |

---

## 17. Notas / limites

Somente análise estática; nada aqui foi exercitado em runtime e nenhum tráfego foi interceptado. Todas as afirmações sobre dados de dispositivo vêm de levantamentos de layout de arquivos de outros builds (instalação de teste 2.26.34.x, dispositivo 2.26.49.6); apenas nomes, tamanhos, nomes de chave e de coluna foram lidos, nunca valores. Segredos presentes nos dados levantados (tokens embutidos no QPL, bytes de PSK TLS, blobs de retomada do Tigon, identificadores do Falco, valores do registro de contas) são descritos apenas por local e nome de campo e não são reproduzidos. Os ids de classe ofuscados (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` e outros) são localizadores da 2.27.2.2 que mudam a cada build, não nomes estáveis.

Reverificado por `rg` na árvore apktool 2.27.2.2 para este relatório: presença de `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk`. Todo o resto é herdado da re-verificação do research archive de 2026-12-30, não foi relido.

| # | Item desconhecido / não verificado |
|---|------------------------------------|
| 1 | Qualquer layout, tamanho, contagem ou conteúdo de arquivo no dispositivo da 2.27.2.2 (não existe data root 2.27.2.2) |
| 2 | Nome de arquivo e conteúdo em disco de `cache/watls-sessions` na 2.27.2.2 (o diretório da 49.6 estava vazio) |
| 3 | Taxas de amostragem por marcador dentro de `qpl_sampling_config_v2.*` (grafo de objetos Java não desserializado) |
| 4 | Se as configs `app_qpl` da 49.6/2.27.2.2 ainda embutem strings de token |
| 5 | Se a variante `qpl_sampling_config_v2_%s` é nova vs 49.6 |
| 6 | Rotação/poda de arquivos de trace QPL; se marcadores não relacionados a rede são escritos; se `per_user` aparece em todo registro |
| 7 | Significado do inteiro inicial em `cache/voip/*.json`; expansão de `uaqc`; reversibilidade de `call_participants_identifier`; se os registros voip alimentam um evento WAM de chamada |
| 8 | Limites de campo de `tigon_http_client/dns` e `tigon_cache/dns`; conteúdo real de ticket dos blobs Fizz/mvfst (apenas `inferred`) |
| 9 | Por que o `__disk_metadata` do Bloks encolheu de 332 B para 26 B na 49.6 |
| 10 | Se `FLOWS_ENTRYPOINT_METADATA_CACHE` é um `DiskLruCache` por classe na 2.27.2.2 (só por nome `inferred`); sua ausência no 49.6 device |
| 11 | Esquema numérico de nome de arquivo em `Profile Pictures/` (derivado de JID/LID não confirmado) |
| 12 | Origem de `cache/Crash Reports/ANR Variations`; se arquivos de crash/ANR carregam JIDs ou conteúdo |
| 13 | Semântica do prefixo de nome de evento `_test$` |
| 14 | Se a convenção `_shadow` do Falco está ligada em código ao `falcoName` do WAM; nenhum caminho de código Falco-WAM ponta a ponta rastreado |
| 15 | Estado estável de `collection_constraint` / `upload` (vazios em 34.4) e linhas de `buffer_event` |
| 16 | Se `amendment_outbox` persiste em arquivo; significado das novas strings de outbox da 2.27.2.2 |
| 17 | Se a tag do stamp de sincronização de relógio do Falco ainda é com chave após as mudanças de string; código não desmontado |
| 18 | Formato de arquivo de `hc_v2/`; largura exata do contador dos registros de contadores de saúde |
| 19 | Derivação do nome do slot de `app_state` e significado da linha 1 |
| 20 | Se algo cria `files/e2e/` na 2.27.2.2 |
| 21 | Inclusão em backup de `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` (regras do manifest não relidas para este relatório) |
| 22 | Quais diretórios de cache são duplicados por conta secundária em `accounts/<dir_id>/` |
| 23 | Mudanças em nível de função nas libs nativas para os arquivos de cache/telemetria entre as 63 libs alteradas (apenas presença de strings verificada) |
| 24 | Conteúdo dos caches de mídia e dos armazenamentos Chromium de `app_webview/` (conteúdo nunca aberto) |
| 25 | Caminho de upload, cadência e tratamento no servidor das linhas `upload` do Falco e dos traces QPL (apenas armazenamento no cliente; nenhum comportamento de rede documentado) |

A Versão do cabeçalho é 2.27.2.2 porque as afirmações em nível de código (nomes, listas de campos, parsing de formato) foram verificadas contra esse build; cada afirmação de layout de dispositivo mantém sua própria tag de fonte.
