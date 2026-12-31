<!-- src-sha1: b7f0fe664f5163456ab8fb6687db054c21ebe2d7 -->
# WhatsApp Client Mod Detection — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Detecção client-side de clientes Android modificados/não-oficiais (repacks da família GB WhatsApp, módulos de hook Xposed/LSPosed como o WaEnhancer, APKs reassinados) — a única heurística dedicada a mods encontrada (`is_whatsapp_plus_user`), busca por artefatos de hook-frameworks (Xposed/Frida/Substrate), o que o client faz com a telemetria de assinatura/origem-de-instalação/root já catalogada em `WA_CLIENT_INTEGRITY.md`, o tratamento da UI de ban do WFAC para motivos de ban enviados pelo servidor, e a superfície de ataque que um módulo de hook de terceiros (WaEnhancer) é conhecido por atingir dentro do processo host

---

## 1. Visão geral

Este relatório tem escopo em **detecção de mod/tamper**, não em atestação de conta. Keystore attestation, Play Integrity, WASafe, o self-check de assinatura (WAM **6251**) e a flag de origem de instalação (WAM **10255**) estão totalmente documentados em [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md); este relatório só declara o que eles contribuem para a detecção de mod e não repete seus mecanismos.

| Mecanismo | Detecta | Reportado como | Enforcement encontrado |
|-----------|---------|-------------|--------------------|
| `is_whatsapp_plus_user` (probe reflexivo de classe) | Um client de terceiros que empacota a biblioteca de crash-report ACRA | Campo de telemetria `wam_daily`; string `diagnostic` no contact-us (`nw-wap`) e no debug report (`NW-WAP-1`) | nenhum |
| Self-check de assinatura do app (`AbstractC38241gg` / `C27965CCj` em 2.26.41.6; o gate é `X/1dT` em 2.27.2.2, ver §2.3) — ver relatório de integridade §5 | APK reassinado/repackaged (certificado de assinatura ≠ valor embutido do WhatsApp) | Atributo comum WAM **6251** | nenhum |
| Flag de origem de instalação (`CHH`) — ver relatório de integridade §5.4 | Instalação via sideload / não-Play | WAM **10255**, `install_source_official` | apenas roteamento de download de módulo, sem gate |
| Flags de root / emulador / custom-ROM (`C00L`, `Cdt` em 2.26.41.6; `X/00P` em 2.27.2.2) — ver relatório de integridade §6 | Dispositivo com root ou emulado (um facilitador comum, não um sinal de mod em si) | `wam_daily` | nenhum |
| Probe de VM/emulador `WASafeSignalsPrepare` da `libwasafe.so` (novo em 2.27.2.2, §3.1) | Marcadores de emulador/VM via propriedades de sistema e probes de existência de arquivo (propósito `inferred`) | palavra de estado dentro do token WASafe criptografado | não observável (server-side) |
| Strings de artefatos de hook-framework (Xposed, Frida, Substrate, LSPosed, TracerPid) | — | — | **não encontrado** nesta build (§3) |
| Checksum próprio de biblioteca nativa / dex | — | — | **não encontrado** nesta build (§3; re-verificado no smali para 2.27.2.2) |
| UI de ban do WFAC (`WfacBanActivity`) | — | exibe `ban_violation_type` / `ban_violation_source` / `ban_violation_reason` enviados pelo servidor | decisão do servidor, opaca para o client (§5) |

Nenhum caminho de código foi encontrado em qualquer lugar do client decompilado que recuse executar, degrade uma feature, ou bloqueie uma ação por causa de qualquer um dos itens acima. Todo mecanismo encontrado é **telemetria**, consistente com a conclusão já alcançada para integridade de conta.

Re-verificado em 2.27.2.2 (2026-12-31, consumer `com.whatsapp`, apenas smali/apktool): o probe ACRA, a ausência de strings de hook-framework/pacotes de mod, os extras da UI de ban do WFAC e a conclusão "apenas telemetria" continuam valendo. O que mudou foram os ids de classe (rotacionados), algumas contagens (§3) e a `libwasafe.so` nativa, que não é mais o stub (§3.1). As tags de versão no nível de seção abaixo indicam quais afirmações foram re-verificadas.

---

## 2. A única heurística dedicada a mods: `is_whatsapp_plus_user`

### 2.1 O que ela verifica

Três sites independentes, cada um executando o **mesmo probe reflexivo** em vez de chamar um helper compartilhado:

```smali
; 2.26.41.6: smali_classes7/X/Cdt.smali, method C4k (fills LX/0Fp; = wam_daily event)
const-string v0, "org.acra.ACRA"
invoke-static {v0}, Ljava/lang/Class;->forName(Ljava/lang/String;)Ljava/lang/Class;
; ClassNotFoundException -> false, success -> true
iput-object v0, p1, LX/0Fp;->A0W:Ljava/lang/Boolean;   ; -> wam_daily.is_whatsapp_plus_user
```

**Alterado em 2.27.2.2 (ids rotacionados, probe inalterado, `found`, smali):** mesmos três sites, mesmo `Class.forName("org.acra.ACRA")`. `Cdt.C4k` -> `smali_classes12/X/OXo.smali` método `CGD(LX/MpA;)` (preenche `X/MpA`, o evento `wam_daily`; campo `A0W` -> `A0X`, `LX/MpA;->A0X:Ljava/lang/Boolean;`); `C1Z` (contact-us, `nw-wap `) -> `smali_classes12/X/Nc7.smali` método `A01` (ao lado da string `diagnostic`); `C10V` (debug report, `NW-WAP-1 `) -> `smali/X/18P.smali`. `MpA` coloca `is_whatsapp_plus_user` no mapa de atributos do `wam_daily` duas vezes (`put` em :4663, `CfF` em :9053); `A0X` é lido apenas em métodos estilo serializer de `MpA` (4 leituras), sem branch comportamental (`found`, ausência).

```java
// C1Z.java (contact-us diagnostics)
try { Class.forName("org.acra.ACRA"); sbA0m.append("nw-wap "); } catch (ClassNotFoundException unused) {}

// C10V.java (debug report builder)
try { Class.forName("org.acra.ACRA"); sb10.append("NW-WAP-1 "); } catch (ClassNotFoundException unused2) {}
```

| Item | Valor | Tier |
|------|-------|------|
| Verificação | `Class.forName("org.acra.ACRA")` tem sucesso (classe presente no classpath) | found |
| Nome do campo | `is_whatsapp_plus_user` (`LX/0Fp;->A0W`; `LX/MpA;->A0X` em 2.27.2.2), evento `wam_daily` | found |
| Sinks | telemetria `wam_daily`; string `diagnostic` do contact-us (`nw-wap `); texto do debug-report (`NW-WAP-1 `) | found |
| Racional | ACRA (`org.acra`) é uma biblioteca de crash-reporting de terceiros; o WhatsApp oficial não a empacota. Historicamente empacotada por repacks da família "WhatsApp Plus" para sua própria telemetria de crash (`inferred`: o nome do campo é uma escolha de label do próprio WhatsApp, não um valor lido do mod) | found (probe) / inferred (significado do label) |
| Lacuna de decompilação | `Cdt.java` em si não decompilou (só existe o `CDT.java`, uma classe irmã); a verificação é lida a partir do smali (2.26.41.6; 2.27.2.2 foi lido apenas do smali) | found |

### 2.2 O que ela NÃO faz

- Nenhuma allowlist/denylist de nomes de pacote de mods (`com.gbwhatsapp`, `com.yowhatsapp`, `com.fmwhatsapp`, `com.wmods.wppenhacer`, …) existe em nenhum lugar do client decompilado — nenhuma dessas strings ocorre em `java_src` ou `smali*` (2.26.41.6; re-varrido no smali, `assets`, `res` e manifest de 2.27.2.2: `gbwhatsapp`/`yowhatsapp`/`fmwhatsapp`/`ogwhatsapp`/`wppenhacer` continuam ausentes, ausência `found`).
- O probe é uma única busca reflexiva de classe, não uma assinatura, hash, ou verificação de comportamento. Um mod que simplesmente não empacota `org.acra.ACRA` (ou faz shade/rename da classe) a derrota trivialmente; este relatório não afirma o contrário.
- Os três sinks são texto de diagnóstico/telemetria e um evento de analytics diário. Nenhum branch lendo `A0W`/`is_whatsapp_plus_user` foi encontrado que altere o comportamento do client.

### 2.3 Ids do self-check de assinatura em 2.27.2.2 (re-resolvidos)

| Item | 2.26.41.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Gate (janela de versão + SHA-1 do certificado de assinatura) | `AbstractC38241gg.A00` | `smali/X/1dT.smali` `A00(Context)J`: lê o version code instalado via `X/1dV.A00`, aceita `0x101aed88..0x101aed90` (270200200..270200208, ou seja, a janela de version-code da própria build), depois assinaturas `X/1dV.A08`, `MessageDigest "SHA-1"`, Base64 | found |
| Callers | | `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; comparado com `1L` (match) | found |
| Verificador (pacote + SHA-256 do certificado) | `C27965CCj.A00(pkg, certBytes)` | `X/JQL.A00(PackageManager, String)` retorna uma `Signature` (chamado ao lado do gate em `X/OhJ`, `X/Of3`); papel inferido apenas pelo formato da chamada | inferred |
| Atributo comum WAM **6251** / **10255** | declarado no relatório de integridade §5 | não re-resolvido (as tabelas de ids de atributo são switches numéricos; nenhum label por id foi re-lido) | unknown |

---

## 3. Busca por artefatos de hook-framework e repack (não encontrados)

Buscado em toda a árvore decompilada (`java_src/`, todos `smali*/`) para 2.26.41.6; re-buscado em 2.27.2.2 em todos os diretórios `smali*` (`smali` .. `smali_classes16`) e em `assets` com as mesmas âncoras, resultados na última coluna onde diferem:

| String(s) de ancoragem | Alvo | Resultado |
|-------------------|--------|--------|
| `Xposed`, `XposedBridge`, `de.robv`, `LSPosed` | Presença do hook framework Xposed/LSPosed | não encontrado (2.27.2.2: continua nenhum; apenas hits não relacionados `Exposed`/`isExposedToListExperiments`/`wam_username_exposed` em uma varredura case-insensitive) |
| `frida`, `Frida`, `re.frida`, `frida-server`, porta `27042` | Servidor de instrumentação Frida | não encontrado (o único hit de substring `frida` está dentro de um literal de regex de public-suffix/TLD, não relacionado; igual em 2.27.2.2, `smali_classes2/X/27b`) |
| `substrate`, `Substrate` | Hook framework Cydia Substrate | não encontrado |
| `TracerPid` | detecção clássica de tracer via ptrace em `/proc/self/status` | não encontrado (2.27.2.2: continua nenhum) |
| `GBWhatsApp`, `gbwhatsapp`, `com.gbwhatsapp`, `FMWhatsApp`, `YoWhatsApp`, `OGWhatsApp`, `com.wmods.wppenhacer` | strings de pacotes de mod-clients nomeados | não encontrado |
| `modded`, `unofficial`, `tampered`, `fake whatsapp`, `clone app` | strings genéricas de prosa/log de detecção de mod | não encontrado |
| usos de `CRC32` (10 hits) | checksum próprio de dex/asset | todos em carregamento multidex (`dextricks`) ou empacotamento de zip de crash-report, nenhum é um self-check de tamper do app (alterado em 2.27.2.2: 12 arquivos smali referenciam `CRC32`; os lidos são `dextricks/InputDex`, `ExceptionsUploadService`, checksum de listagem de assets `X/OE0`, código de EXIF/mídia e de arquivos QPL/experiments; nenhum é um self-check de tamper do app; os demais não foram todos lidos, então isto é `found` apenas para os arquivos lidos) |
| `checkSignatures` (3 hits) | comparação de assinatura | todos são verificações de confiança IPC/caller (verificação de caller com mesma assinatura do `FileSharingHelper`, uma verificação de confiança de app companion do Pixel) não relacionadas a detectar um client WhatsApp modificado (alterado em 2.27.2.2: 10 hits em 8 arquivos: `X/1dV` (`FileSharingHelper/checkSameSignatureCaller`), `X/04r` (`PackageManagerCompat.checkSignatures`), `X/NlW` (`CompatibilityChecker/isIntentTrusted`, `isCreatorAppTrusted`, pacote de relationships do Pixel), `MigrationProviderOrderedBroadcastReceiver`, mais `X/K3L`, `X/JYQ`, `X/JJN`, `X/Nh4` não lidos; os lidos são de confiança de caller, então "não relacionado a detectar um client modificado" é `found` para esses e `inferred` para os quatro não lidos) |
| `isDebuggerConnected` | anti-debug | só no detector de ANR (`SigquitBasedANRDetector`) e helpers de crash, não um gate de tamper (confirma `WA_CLIENT_INTEGRITY.md` §6.4) (2.27.2.2: mesmo formato de conjunto de arquivos, `SigquitBasedANRDetector` mais `X/WYG`, `X/Mxs`; os dois ofuscados não foram lidos) |
| `/proc/self/status` (4 hits, `KGi`/`KGw`/`KH8`/`KGp`) | — | leitores de estatísticas de memória (provavelmente coleta de `VmRSS` para diagnósticos); nenhuma parsing de `TracerPid` encontrada lá (2.27.2.2: 5 arquivos `X/RS5`, `X/WaF`, `X/Wa5`, `X/WZy`, `X/WZs`; ids rotacionados, `TracerPid` ausente em todo o smali, então não existe parsing de tracer; o propósito dos leitores não foi re-lido) |

**Correção ao enquadramento de uma nota de pesquisa anterior:** uma nota de análise estática anterior descreve o WaEnhancer como "exatamente o tipo de client modded/não-oficial que o sistema de integridade do app oficial tem como alvo", mas não afirma que o app oficial o detecta pelo nome — essa leitura é confirmada aqui: não há código de detecção específico para WaEnhancer, específico para GB, ou específico para Xposed em 2.26.41.6 (igual no smali de 2.27.2.2; a varredura nativa do research archive sobre as 63 libs alteradas só buscou identificadores de mod, então a detecção no lado nativo é `unknown`, ver §3.1). O único sinal client-side que dispararia para uma instalação do WaEnhancer é o probe genérico de ACRA do `is_whatsapp_plus_user`, e só se o módulo (ou uma dependência empacotada) por acaso embarcar aquela classe — não verificado de nenhuma forma especificamente para o WaEnhancer (`unknown`).

Isso estende `WA_CLIENT_INTEGRITY.md` §6.4, que apontou o CRC de dex/asset como "não buscado exaustivamente" — agora foi buscado e ainda não encontrado.

### 3.1 Novo em 2.27.2.2: `libwasafe.so` não é mais um stub

Delta do research archive (`native-libs/libwasafe.so`, `Protocols/client-integrity`), tiers conforme registrados lá; não re-desmontado para este relatório.

| Item | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Tamanho da `libwasafe.so` | 12.960 B | 21.608 B (sha256 `3a1c8321...d9a6`) | found |
| `WASafeSignalsPrepare` | stub (ignora o arg, armazena `0x1092`) | recebe um bitmask; com o bit 0 setado decodifica 14 strings e executa 10 checks: comparações de propriedades de sistema, um classificador de blocklist de valores de propriedade, 3 probes de existência de arquivo (`stat`) | found |
| Códigos de hit | apenas `0x1092` | `0x564d01`..`0x564d0a` em um hit (`0x1092` = nada encontrado); misturado no último campo do blob WASafe, então o token carrega qual check disparou | found (wiring) |
| Significado dos códigos | | a metade alta `0x564d` é ASCII "VM": marcadores de VM/emulador detectado | inferred |
| Nomes de propriedades, caminhos de arquivo, plaintexts do token | criptografados em repouso | ainda criptografados em repouso (dois novos decoders de string, 39 strings), não decodificados | unknown |
| Detecção de mod/hook | | nada na estrutura decodificada aponta para Xposed/Frida/arquivos de mod; os plaintexts não foram decodificados, então isto não descarta a possibilidade | unknown |
| Uso server-side da palavra de estado | | não observável | unknown |
| Clients GPIA do Play Integrity | | `com/whatsapp/integritysignals/waiutils/GpiaLowLatencyClient`, `GpiaSuspendingClient` existem (prefs `pref_last_gpia_prepare_call_timestamp`, `GPIA_PREPARE_CALL_`); se são novos em relação a 49.6 é desconhecido | found (presença) / unknown (novidade) |
| `.rodata` `ro.arch`, `exynos9810` | | o construtor escolhe um caminho de atomics não-LSE no Exynos 9810; workaround de hardware, não lógica de segurança | inferred |

Consequência para este relatório: a conclusão "nenhum probing de ambiente client-side além de telemetria" continua valendo para a camada Java, mas a única `libwasafe.so` agora é um probe real de emulador/VM cuja saída é enviada ao servidor, então a afirmação de §1 "nenhum check de root/emulador/Frida/Xposed em `libs.so`" é mais fraca do que em 2.26.41.6 (`unknown` para o que ela lê). Detalhes e mecânica: `WA_CLIENT_INTEGRITY.md`.

---

## 4. Consequências server-side visíveis client-side

### 4.1 UI de ban do WFAC

`WfacBanActivity` (`com.whatsapp.waffle.wfac.p191ui`; caminho smali `com/whatsapp/waffle/wfac/ui/`, `smali_classes10`, em 2.27.2.2) lê três extras fornecidos pelo servidor e os renderiza; ela não computa um motivo. Re-verificado em 2.27.2.2: os três extras `ban_violation_type` / `ban_violation_reason` / `ban_violation_source` continuam sendo lidos; a activity também os persiste como prefs `wfac_ban_violation_*` e o corpo do reset vive no helper `X/Hy9`:

```java
int violationType   = getIntent().getIntExtra("ban_violation_type", -1);
String violationReason = getIntent().getStringExtra("ban_violation_reason");
int violationSource  = getIntent().getIntExtra("ban_violation_source", -1);
```

| Item | Tier |
|------|------|
| `ban_violation_type` / `ban_violation_source` são inteiros opacos; nenhum enum que os resolva para causas nomeadas (ex.: "client modificado") foi encontrado client-side (2.27.2.2: `X/Hy9.A1d()` apenas limita `wfac_ban_violation_source` a 0/1/2, senão -1 (research archive, `found`); nenhuma tabela código->nome, e os labels do research archive para 0/1/2 não são uma causa "client modificado") | found (absence) |
| `ban_violation_reason` é uma string de texto livre, presumivelmente templated pelo servidor | found |
| Nenhum caminho de código conecta qualquer um dos sinais de detecção de §1–§3 (`is_whatsapp_plus_user`, mismatch de assinatura, root, origem de instalação) a um valor `ban_violation_*` | found (absence) |

A máquina de estados de ban completa, a GraphQL (`BizIntegrityQuery`), os níveis de confiança (trust tiers), e as stanzas XMPP de falha estão em [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md); este relatório não repete esse conteúdo. Se o servidor usa qualquer um dos itens de telemetria de §1 (mismatch de assinatura, `is_whatsapp_plus_user`, root) como input de ban é **unknown** — é server-side e não observável estaticamente, mesma conclusão de `WA_CLIENT_INTEGRITY.md` §13.

### 4.2 Bloqueio de feature

Nenhum branch client-side foi encontrado que desabilite uma feature com base nos sinais de §1. O único "bloqueio" observado em toda a superfície de integridade/mod é o throttling das próprias requisições de attestation/token (ab-props, documentado no relatório de integridade) — não uma resposta à detecção de um mod.

---

## 5. Superfície de ataque: o que um módulo de hook tem como alvo (WaEnhancer, `com.wmods.wppenhacer`)

Esta seção descreve o outro lado da fronteira — o que um módulo Xposed/LSPosed representativo faz hook dentro do processo host — para enquadrar o que a detecção client-side (em grande parte ausente) precisaria cobrir. Fonte da evidência: artefatos que uma instalação modificada pelo WaEnhancer deixou em um diretório `wa-data-root/` de teste capturado (`Protocols/waenhancer-mod/info.md`), não análise estática do próprio APK do WhatsApp. Tiers conforme registrados lá. Re-verificado em 2.27.2.2 (research archive, grep em smali/assets/Libs, consumer e Business): nada nesta seção mudou; nenhum dos identificadores do mod (`wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache`, `hide_seen_messages`) ocorre no 2.27.2.2 oficial, então os arquivos de pegada continuam escritos pelo mod (`found`, ausência). A versão do próprio mod e seu comportamento anti-detecção não foram verificados. A entrega via Xposed/LSPosed e "cripto nativa intocada" continuam `inferred`. Os ids de classe oficiais rotacionam a cada build (ex.: rollback de sender-key `X/Gsl` -> `X/EfQ`), e é por isso que o mod precisa do Unobfuscator.

| Capacidade | Mecanismo | Tier |
|------------|-----------|------|
| Entrega | Módulo Xposed/LSPosed executando **dentro** do processo `com.whatsapp` (não um app separado, não um repack) | found |
| Tratamento de obfuscação | "Unobfuscator" em runtime: resolve nomes de classe/método obfuscados do WhatsApp na inicialização do módulo e armazena em cache os handles resolvidos (`UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`), com chave vinculada ao nome de versão do próprio WhatsApp, de modo que o cache invalida quando qualquer um dos dois lados atualiza | found |
| Ocultação de presença ("ghost mode") | Faz hook de métodos relacionados a presença; configuração armazenada em `WaGlobal.xml` (`ghostmode`) | found (artifact) |
| Anti-revoke / anti-read-receipt | Intercepta os caminhos de código de delete-for-everyone e read-receipt; mantém cópias-sombra em seus próprios stores (`com_waenhancer_message_history.db`, e um `MessageHistory.db` baseado em Room — o próprio WhatsApp não usa Room para armazenamento de mensagens) | found |
| Visibilidade do protocolo bruto | `StanzaLogger.logStanza(...)` escreve stanzas XMPP de envio/recebimento em um arquivo em texto plano (`wae_stanzas.txt`) — ou seja, o módulo capta o próprio caminho de envio/recebimento de stanza do client depois que a camada Noise/E2E já descriptografou | found |
| Registro de hooks | Logging de diagnóstico por execução registrando uma contagem de hooks (`devtrace_logs/*.jsonl`, `eventType:"hook_config_loaded"`, `payload.hookCount`) | found |
| Limite de escopo | Faz hook só da camada Java/UI; não parece substituir a cripto nativa ou o transporte Noise/chatd (store axolotl/Signal, prekeys pós-quânticas, keystore, nativos OHAI/OPAQUE/WAFFLE intocados) | inferred |

Lido junto com §3: o client oficial não tem código que enumere módulos Xposed/LSPosed carregados, escaneie sua própria memória de processo por trampolins de hook, ou verifique `TracerPid`/`/proc/self/maps` por bibliotecas injetadas. A única coisa entre essa superfície de ataque e a detecção é o único probe genérico de classe `is_whatsapp_plus_user` (§2), que tem como alvo uma biblioteca de crash-reporting, não um hook framework.

---

## 6. Casos de erro / armadilhas

| Sintoma | Causa | Observação |
|---------|-------|------|
| `is_whatsapp_plus_user = true` no `wam_daily` sem nenhum efeito adicional no client | `org.acra.ACRA` resolvível no classpath | apenas telemetria, por design |
| `diagnostic` contém `nw-wap` / `NW-WAP-1` no contact-us ou em debug reports | mesmo probe de ACRA, sink diferente | texto de fluxo de suporte, não um gate |
| Nenhum motivo na tela de ban do WFAC além de um código numérico | `ban_violation_type`/`ban_violation_source` não têm enum client-side | controlado pelo servidor, não pode ser resolvido estaticamente |
| Buscar por "Xposed"/"Frida" não retorna nada | correto — esta build não contém detecção de hook-framework | não é uma lacuna de decompilação para essas strings específicas (busca em toda a árvore) |
| Uma instalação do WaEnhancer altera o comportamento de mensagem/read-receipt sem nenhum log do lado do WhatsApp | O WaEnhancer faz hook da camada Java antes que a própria telemetria do WhatsApp possa observar a chamada original | esperado dado o escopo de §5 |

---

## 7. Distinções importantes

| Não confundir | Fato |
|-----------------|------|
| `is_whatsapp_plus_user` vs. uma allowlist de mod-clients | um probe reflexivo para uma classe de biblioteca de terceiros; não existe lista de nomes de pacote de mod |
| Detecção de mod/tamper (este relatório) vs. atestação de conta (`WA_CLIENT_INTEGRITY.md`) | problemas diferentes: este relatório é sobre detectar um *binário/runtime de client modificado*; o relatório de integridade é sobre *atestar um dispositivo/chave genuíno* para o servidor — eles se sobrepõem só no fato de ambos serem telemetria, não enforcement |
| UI de ban do WFAC (`WfacBanActivity`) vs. lógica de decisão de ban | a activity renderiza códigos/strings fornecidos pelo servidor; ela não decide nem computa um motivo de ban |
| O tap `StanzaLogger` do WaEnhancer vs. quebrar a criptografia E2E | o módulo lê stanzas dentro do processo do client já descriptografado; ele não ataca a criptografia Signal/Noise em si |
| Telemetria de `safety-net-attestation` / assinatura / origem de instalação | esses existem e estão documentados em `WA_CLIENT_INTEGRITY.md`; este relatório não adiciona nenhum mecanismo novo para eles, só declara que nenhum deles bloqueia nada |
| "Não encontrado" neste relatório | significa ausente do Java/smali/strings decompilados da build citada naquela linha (2.26.41.6, re-verificado em 2.27.2.2 onde indicado); não é uma afirmação sobre detecção server-side, que é inobservável estaticamente |

---

## 8. Fluxo de ponta a ponta

```
[Device boots WhatsApp, possibly under a hook module or with a bundled crash-reporter lib]
    │
    ▼
[Cdt.C4k / C1Z / C10V  (2.27.2.2: X/OXo.CGD / X/Nc7.A01 / X/18P)]  Class.forName("org.acra.ACRA")
    │  success ──► is_whatsapp_plus_user = true ─► wam_daily
    │  success ──► "nw-wap" / "NW-WAP-1" ─► contact-us / debug-report text
    │  (no further branch — nothing reacts to this value in the client)
    ▼
[AbstractC38241gg / C27965CCj  (2.27.2.2: X/1dT / X/JQL, inferred)]  signature self-check → WAM 6251   (see WA_CLIENT_INTEGRITY.md §5)
[CHH]                           install-source flag  → WAM 10255  (see WA_CLIENT_INTEGRITY.md §5.4)
[C00L / Cdt  (2.27.2.2: X/00P)] root / emulator / custom-ROM     → wam_daily  (see WA_CLIENT_INTEGRITY.md §6)
[libwasafe.so Prepare]          VM/emulator probe (2.27.2.2)     → state word in WASafe token (§3.1)
    │
    ▼
[WA telemetry backend]  (server-side use of all of the above: unknown, not observable)
    │
    ▼
[If the server bans the account]
    │  ban_violation_type / ban_violation_source / ban_violation_reason sent as intent extras
    ▼
[WfacBanActivity]  displays the server's values verbatim — no client-side cause mapping
```

```
[Attack surface, other side of the boundary — not WhatsApp code]
[Xposed/LSPosed host process: com.whatsapp]
    │
    ▼
[WaEnhancer module loads] ─ Unobfuscator resolves WhatsApp's classes at runtime
    │
    ├─► hooks presence methods ──────► ghost mode (WaGlobal.xml)
    ├─► hooks delete/read-receipt ───► shadow stores (MessageHistory.db, com_waenhancer_message_history.db)
    └─► taps stanza send/receive ────► wae_stanzas.txt (post-decryption plaintext)
```

---

## 9. Incertezas

| Pergunta | Por que é desconhecida |
|----------|-------------|
| Se o servidor usa `is_whatsapp_plus_user`, mismatch de assinatura (6251), origem de instalação (10255) ou flags de root como inputs de ban/trust-score | server-side, nenhum tráfego observado |
| Se `org.acra.ACRA` está de fato presente em uma build atual do WaEnhancer/GB WhatsApp (ou seja, se a única heurística existente dispararia nele) | não verificado contra uma build de mod real nesta passagem |
| Mapeamento nomeado de motivo de ban para os valores de `ban_violation_type` / `ban_violation_source` | nenhum enum resolvido client-side; definido pelo servidor |
| Se algum código nativo (`libwhatsapp.so`, `libwasafe.so`) realiza detecção de hook/tamper além do que `WA_CLIENT_INTEGRITY.md` já encontrou ausente | bibliotecas nativas stripped não re-rastreadas exaustivamente para este relatório além da busca por strings em §3; em 2.27.2.2 a `libwasafe.so` tem um probe real de strings criptografadas (§3.1) cujos alvos não foram decodificados, então pode incluir caminhos de hook/mod (`unknown`) |
| O que os 10 checks de propriedade/arquivo da `libwasafe.so` leem (2.27.2.2) | strings decodificadas em runtime, plaintexts não recuperados (requer port do decoder ou dump no dispositivo) |
| Ids de atributo WAM 6251/10255 e o holder de origem de instalação `CHH` em 2.27.2.2 | não re-resolvidos contra a nova árvore |
| Tratamento server-side de uma visibilidade no estilo `wae_stanzas.txt` captada pelo WaEnhancer (ou seja, se o servidor pode distinguir um client com hook de um genuíno no nível de protocolo) | não observável estaticamente |
