<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# WhatsApp Protobuf Schema Recovery — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** como o schema protobuf completo do APK Android do WhatsApp é recuperado das classes protobuf-lite (layout e constantes do RawMessageInfo, arrays de nomes Object[], pipeline de extração), os resultados da 2.27.2.2 para consumer e Business, o diff independente de nomes contra a 2.26.49.6, deltas notáveis por tópico, como usar o `name_map` do Cobalt e os arquivos `.proto` reconstruídos disponíveis para download

---

## 1. Overview

O WhatsApp Android entrega cada mensagem de wire como uma classe protobuf-lite `GeneratedMessageLite`. Cada classe carrega seu próprio schema em uma única chamada dentro de `dynamicMethod()`: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (algumas classes constroem `new RawMessageInfo(...)` diretamente). A info string é o stream `RawMessageInfo` (números de campo, wire types, layout de oneof/has-bit); o `Object[]` contém os nomes dos campos (`"name_"`) e as referências de classe para campos enum, message repetidos, oneof e map. A ferramenta do research archive `Tools/proto-extractor` decodifica ambos e reconstrói um único arquivo `proto2` válido para o protoc, além de um `schema.json` legível por máquina. Esta é a fonte de todas as tabelas de campos proto dos relatórios deste repositório.

| Artifact | O que é | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Saída do extractor; os nomes de tipos de message e enum são ids de classe ofuscados | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | Mesmo schema com parte dos tipos renomeada para nomes reais por correspondência com o proto do WhatsApp-Web do Cobalt | `inferred` (renomeações) |
| `diff-from-<old>.md` | Diff estrutural independente de nomes entre dois builds | `found` (estrutura), `inferred` (interpretações) |
| Downloads (seção 10) | Reconstrução própria deste projeto da 2.27.2.2, consumer e Business, com cabeçalho de aviso | `found` / `inferred` como acima |

O que é recuperado exatamente (`found`): número do campo, nome do campo, wire type, label (optional / repeated / membro de oneof / map), agrupamento de oneof, tipos de chave e valor de map, vínculos de classe de campos message. O que **não** é recuperado: nomes reais de tipos (o build é ofuscado), a maioria dos valores de enum (seção 5.3), os nomes dos membros de oneof e de 83 campos consumer (seção 3.4).

A 2.27.2.2 em resumo (consumer `com.whatsapp`, Business `com.whatsapp.w4b`, ambos versionCode 270200200, `found`):

| | Consumer | Business | consumer 2.26.49.6 |
|---|---|---|---|
| Classes message | **1102** | **971** | 1087 |
| Declarações enum | **256** | **256** | 248 |
| Placeholders `fieldN` | 83 | 84 | 82 |
| Diff contra o build anterior, como emitido (idênticas / alteradas / sem correspondência) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Mesmo diff, normalizado para map (seção 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

Relatórios relacionados: contexto do pipeline e as demais etapas de extração em [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) seção 6; os relatórios de tópicos citados na seção 7 para o que cada campo novo faz.

---

## 2. Where the schema sits in the APK

### 2.1 The two carriers

| Carrier | Conteúdo | Forma em smali / Java |
|---|---|---|
| Info string | Layout binário: números de campo, bits de tipo, índices de has-bit/oneof | Uma `String` Java de chars UTF-16 passada a `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | Nomes de campo com underscore final (`"mimetype_"`), nomes de oneof e holders de has-bit, refs de classe (enum verifier, classe message, holder de map-entry) | Um array literal, ou montado por métodos auxiliares (`X.A1b(2)` retorna o array; `X.A0v(objArr, "name_")` preenche slots; `X.A1F("type_", verifier, objArr)` recebe o array como argumento não inicial) |

Campos singulares do tipo message **não** carregam ref no array; sua classe vem da declaração do campo Java. Campos enum carregam uma ref `EnumVerifier`, cujo alvo `forNumber` é a classe enum. Campos map carregam um holder `MapEntryLite(...)` que fornece os tipos de chave e valor (valores message mantêm sua classe).

### 2.2 Classes without a decompiled body

Diretórios de pesquisa antigos vieram de uma execução completa do jadx. Uma execução completa do jadx sobre o `base.apk` (1.5.6 e 1.5.7 igualmente) grava apenas cerca de 740 de cerca de 1075 classes protobuf (`found` no `NOTE.md` do research archive para a 2.26.49.6; o comentário do script diz "about 390 of about 1130", as duas cifras não foram reconciliadas). A causa é `unknown`. O método de referência desde a 2.26.49.6 alimenta o jadx somente com o smali das classes protobuf (seção 4).

---

## 3. Decoding the RawMessageInfo stream

Tudo isto é lido de `Tools/proto-extractor/wa_proto_extractor.py` (`found`) e foi validado campo a campo contra `ClientPayload` no research archive.

### 3.1 Reader

A info string é lida como um stream de inteiros. Um char abaixo de `0xD800` é o valor; um char em `0xD800` ou acima inicia uma continuação: os 13 bits baixos (`& 0x1FFF`) de cada char são deslocados 13 bits por vez até que um char abaixo de `0xD800` encerre o número.

### 3.2 Header and per-field layout

| Parte | Ints lidos | Significado |
|---|---|---|
| Header | `flags`, `fieldCount` | `fieldCount == 0` encerra o stream (message vazia, 3 na 2.27.2.2: `PUe`, `D1V`, `D1U`) |
| Header, se `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Contagens do layout; `numEntries` é o número de registros de campo que seguem |
| Por campo | `number`, `typeBits` | Número do campo e word de tipo |
| Por campo, condicional | terceiro int | Índice de has-bit (campo proto2 singular) ou índice de oneof (membro de oneof); ausente para campos repeated, packed e map |

Headers de exemplo do `schema.json` da 2.27.2.2: `Any` tem `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (campos 1 `string`, 2 `bytes`); `EngineState` tem `entries 2, repc 1` (campo 1 `Any` repeated, campo 2 message singular).

### 3.3 Constants (type word)

| Constante | Valor | Uso | Tier |
|---|---|---|---|
| Máscara de ordinal | `typeBits & 0x3F` | ordinal de `FieldType` do protobuf-lite | `found` |
| Flag de presença | `typeBits & 0x1000` | Segue um terceiro int (índice de has-bit) | `found` |
| Membro de oneof | `typeBits & 0xFF` em **51..101** | Ordinal = valor − **51**; o terceiro int é o índice do oneof; os membros compartilham o slot de nome do seu oneof | `found` |
| Faixa regular | ordinais 0..50 (também 0..50 com flag `0x80`, segundo o comentário do código) | Nunca cai em 51..101, o que mantém o teste de oneof inequívoco | `found` (comentário); significado do bit `0x80` não documentado, seção 11 |

Tabela de ordinais usada pelo extractor:

| Ordinal | Tipo | Label |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | os mesmos tipos escalares na mesma ordem, não packed | repeated |
| 35..48 | tipos escalares packed (`double` .. `sint64`) | repeated |
| 49 | lista de `group` | repeated |
| 50 | map | map |

### 3.4 Pairing with the Object[] and naming rules

| Regra | Detalhe | Tier |
|---|---|---|
| Slots iniciais | `oneofCount * 2 + hasBitsCount` slots no início do array são ignorados (holders de nome/case de oneof, nomes de campos de has-bit) | `found` |
| Campo regular | Consome um slot `name_`; campos enum, message repeated, message/enum de oneof e map consomem adicionalmente um slot de ref de classe | `found` |
| Nome de membro de oneof | Não recuperável: nomeado `<oneofName>__<number>` (ex.: `request__19`, `result__2`); são placeholders, não nomes do WhatsApp | `found` |
| Slot de nome ausente | Nomeado `field<number>`, a classe recebe um `warn`: 82 messages consumer avisam no campo #1, uma no campo #2 (83 no total); causa: uma forma de helper que a inlining do construtor de array não resolveu | `found` (contagem), causa `inferred` |
| Nomes de classe Java inválidos | o jadx mantém nomes como `1Tb` do smali bruto; o extractor prefixa `C` para que o protoc aceite (daí ids como `C0258DAx`) | `found` |
| Enums abertos | enums abertos no estilo proto3 não guardam verifier, então a classe não é recuperável: campo tipado `int32 /* open enum, class not recoverable */` (132 campos consumer, 47 Business) | `found` |
| Nomes de valores de enum | Nomes de valores que colidem entre enums recebem prefixo (valores de enum proto têm escopo global); enums sem nenhum valor recuperado ganham um `<id>_UNSET = 0` sintetizado | `found` |

### 3.5 Parse acceptance

`decode_info` tenta duas estratégias de presença em ordem: (a) um terceiro int apenas para ordinais singulares abaixo de 18 com `0x1000`, (b) um terceiro int sempre que `0x1000` está setado. Um parse só é aceito se o leitor chega ao fim da string, exatamente `numEntries` campos foram lidos, os números de campo são ascendentes e estão dentro de `[minFieldNum, maxFieldNum]`. Resultado na 2.27.2.2: **0 falhas de parse** nos dois builds (`found`, `parse_ok` no `schema.json`).

---

## 4. Extraction pipeline

| Etapa | Comando / ferramenta | Detalhe |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | Seleciona arquivos smali que mencionam `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` ou `forNumber`, exceto `com/google`, `org`, `androidx`, `kotlin` |
| 2 | mesmo script | Adiciona as classes auxiliares que preenchem os arrays `Object[]` (alvos `invoke-static` que retornam `Object[]` ou recebem `[Ljava/lang/Object;`) |
| 3 | `jadx -j 2` (`-Xmx4g`) somente sobre esses arquivos | Saída em `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | Grava `whatsapp.proto` e `schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | Grava `name_map.json` e `whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | Verificação de validade (`protoc OK` para as duas saídas da 2.27.2.2, reexecutado nos downloads da seção 10) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Diff estrutural, seção 6 |

Armadilhas encontradas na 2.26.49.6 e mantidas como regras (`NOTE.md` do research archive, `found`):

| Sintoma | Causa | Correção |
|---|---|---|
| Nomes de campo deslocados em relação aos números (campo 2 de AudioMessage chamado `seconds`) | Classes auxiliares ausentes da entrada do jadx | Incluir o smali auxiliar (etapa 2) |
| Campos enum perdem sua classe (15 enums em vez de 248) | Alias local do verifier (`Internal.EnumVerifier v = X.A00;`) não resolvido por inlining | Fazer inline do alias no extractor |
| `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` e outras ausentes | Essas classes chamam `new RawMessageInfo(...)` diretamente | `RawMessageInfo` deve estar na seleção |
| `protoc` rejeita um id | O nome da classe começa com dígito | Prefixo `C` (seção 3.4) |
| Contagens e diffs baseados em nomes para 2.26.47.6 / 2.26.48.10 e anteriores não são evidência | Execuções completas do jadx são incompletas e seus nomes podem estar deslocados | Usar o diff independente de nomes; reextrair pela rota do smali |

Reverificação contra as árvores da 2.27.2.2 (este relatório, `found`): arquivos smali fora de pacotes de bibliotecas que mencionam `newMessageInfo` ou `RawMessageInfo` somam **1102** (consumer) e **971** (Business), iguais às contagens de messages extraídas. Sites diretos `new-instance ... RawMessageInfo`: 4 (consumer) e 8 (Business), contra 12 classes de construtor direto citadas para a 2.26.49.6; não reconciliado (seção 11).

---

## 5. 2.27.2.2 results

### 5.1 Counts

Contado a partir dos arquivos `schema.json` e `.proto` em `Tools/proto-extractor/research/` (`found`):

| Métrica | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| Classes message | 1102 | 971 | 1087 |
| Classes com pelo menos um campo | 1099 | 969 | 1084 |
| Campos | 5255 | 4728 | 5156 |
| optional / repeated / membro de oneof / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Messages contendo um oneof | 45 | não contado | não contado |
| Maior classe | `C0260DAz`, 119 campos (o contêiner `Message` de nível superior, ver 5.4) | `C0175CTq`, 119 campos | não contado |
| Declarações enum | 256 | 256 | 248 |
| Campos do tipo enum (com classe / abertos) | 432 (300 / 132) | 346 (299 / 47) | não contado |
| Falhas de parse | 0 | 0 | 0 |
| Tamanho do `.proto` (arquivo desofuscado) | 9.899 linhas | 8.968 linhas | não contado |

Tamanhos de builds anteriores para contexto (README do research archive, `found`): 2.26.36.1 1035 messages / 4778 campos, 2.26.38.10 1052 / 4864; ambos de execuções completas do jadx e incompletos pelo achado da seção 2.2.

### 5.2 Consumer versus Business

| Achado | Valor | Tier |
|---|---|---|
| Classes message somente no consumer (diferença de contagem) | 131 | `found` |
| Classes consumer cuja assinatura estrutural (número do campo, tipo, label) não ocorre em nenhuma classe Business | 61 | `found` (reexecução própria) |
| Classes Business sem equivalente consumer | 3 | `found` (reexecução própria) |
| Conteúdo das 61 | Quase tudo um único cluster: protocolo de host de wearable / óculos inteligentes (estado do call-engine, controle de câmera e codec-avatar, registros de thread / message / contato / transferência de arquivo, estado de dispositivo e bateria); exemplos `Call`, `CallIntent`, `CameraHardware`, `D91` (chamadas, checklists, estados de hold), `DAD` (dobradiça, suporte, térmica dos óculos), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (nomes de campo); papel `inferred` |
| As 3 somente Business | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); formatos de provedor de onboarding e lista de tarefas | `found` (campos); papel `inferred` |

O cluster de wearable exclusivo do consumer corresponde à nota do call-engine Hera em [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) e ao pareamento tethered/peripheral em [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 Enum values are mostly not recovered

| Fato (2.27.2.2) | Consumer | Business | Tier |
|---|---|---|---|
| Declarações enum no `.proto` gerado | 256 | 256 | `found` |
| Declarações que são apenas um stub `<id>_UNSET = 0` sintetizado | 240 | 241 | `found` |
| Declarações com valores reais | 16 (389 valores no arquivo) | 15 | `found` |
| O mesmo na 2.26.49.6 | 15 com valores, 233 stubs de 248 | | `found` |

As cifras "256 enums resolved" no `NOTE.md` do research archive contam portanto **declarações e vínculos** de enum, não enums com valores. Exemplo trabalhado: o campo 4 de `C0170D7k` (`CompanionEphemeralIdentity`, pairing) é tipado `enum Q32` e o proto mostra `Q32_UNSET = 0`; o smali de `X/Q32` carrega o nome de constante `XWING`, e [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) registra `XWING = 1`. Para obter valores de um enum stub, leia a classe enum no smali do apktool (strings de constantes mais os argumentos ordinal/valor do construtor). A causa dos stubs coincide com a nota de acoplamento ao decompilador no README do research archive (o jadx 1.5.6 renderiza enums protobuf como inicializadores `new Enum("NAME", ord, number)` que o parser `NAME(value)` / `forNumber` do extractor não lê), mas não reverifiquei esse mecanismo aqui: `inferred`.

Os 16 enums com valores no arquivo consumer incluem `ConnectType` (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` e assim por diante).

### 5.4 Which classes carry real names

O `deobfuscate.py` renomeia apenas classes que consegue casar com o proto do WhatsApp-Web do Cobalt, e nenhum dos grandes contêineres do lado Android está entre elas:

| Classe (2.27.2.2) | Papel | No `name_map`? |
|---|---|---|
| `C0260DAz` (119 campos) | `Message` de nível superior | não |
| `PXV` (96 campos) | `SyncActionValue` (app-state, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | não |
| `C0241DAd` (66 campos) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | não |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | não |
| `C0257DAw` (45 campos) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | não |
| `C1lg`, `C28Z` | `ClientHello` do Noise, detalhes da cadeia de certificados ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | não |

Os papéis na coluna do meio vêm dos relatórios de tópicos (identificação por conjunto de campos e pontos de chamada, `inferred` onde esses relatórios dizem), não do `name_map.json`.

---

## 6. Diff between builds

### 6.1 Method

O `diff_versions.py` identifica uma classe pelo seu conjunto de `(field number, normalised type, label)`. O tipo é normalizado por `re.sub(r'^(msg|enum):.*', r'\1', type)`, de modo que refs de message e enum perdem seu id de classe (rotativo). Ordem de correspondência por classe nova: conjunto idêntico; senão a classe antiga com maior similaridade de Jaccard se pelo menos 0,6 ("changed"); senão sem correspondência. Nomes não provam nada, porque os ids de classe rotacionam a cada build. A evidência é `found` (estática), nunca `tested`.

### 6.2 Map-holder artefact

A normalização **não** cobre campos map: o tipo de um campo map é `map:<holder class id>`, e o id do holder rotaciona como todos os outros ids (exemplo: `configOverrides` é `map:Ptf` em `POb` na 2.26.49.6 e `map:QGR` em `PY5` na 2.27.2.2, com números de campo, nomes e tipos idênticos). Toda classe com um campo map cai, portanto, fora de "identical". Reexecutei o mesmo algoritmo com `map` adicionado aos tipos normalizados (verificação própria sobre os arquivos `schema.json` do research archive, `found`):

| | Consumer como emitido | Consumer normalizado para map | Business como emitido | Business normalizado para map |
|---|---|---|---|---|
| Identical | 1046 | **1067** | 924 | **945** |
| Changed (similaridade >= 0,6) | 37 | **25** | 30 | **19** |
| Unmatched (novas ou muito alteradas) | 16 | **7** | 15 | **5** |
| Classes antigas sem parceira | 12 | 2 | 11 | 1 |

12 das 37 linhas changed e 9 das 16 linhas unmatched são artefatos de map-holder (todos `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` e similares). O `NOTE.md` do research archive formula isso como mudança do tipo de chave/valor do map na normalização do extractor; a causa visível no `diff_versions.py` é o id da classe holder. [WA_META_AI.md](./WA_META_AI.md) já afirma que as adições de `configOverrides` são um artefato do extractor.

Das 25 linhas changed restantes, 23 adicionam campos (seção 7). Duas (`D6Y`, `D7G`) não adicionam nada: são classes de 3 campos cuja assinatura é subconjunto de uma classe antiga de 4 campos não relacionada (similaridade 0,75), então a linha "changed" é coincidência, não um campo removido.

### 6.3 What the diff cannot see

| Ponto cego | Efeito |
|---|---|
| Renomeações de campo com número e tipo inalterados | Reportadas como idênticas |
| Mudança de tipo dentro de um mesmo tipo-base (`int32` para `int64`, uma classe enum para outra) | Reportada como idêntica |
| Mudanças de valores de enum | Não diffadas por esta ferramenta; apenas 16 enums têm valores (5.3) |
| Classe message trocada por outra de mesmo formato | Reportada como idêntica |
| Campos removidos em uma classe correspondida | Listados na coluna "removed" apenas quando a classe ainda casa com 0,6 ou mais |

---

## 7. Notable deltas by topic (2.26.49.6 to 2.27.2.2)

Ids consumer primeiro, gêmeo Business entre parênteses quando o diff fornece um. Os ids são ids da 2.27.2.2 e rotacionam. Números de campo, nomes e tipos são `found`; a finalidade é `inferred`, salvo quando o relatório vinculado diz o contrário. Os ids de message ofuscados abaixo não têm nome real no `name_map`, salvo indicação.

| Tópico | Id da classe (Business) | Delta | Relatório |
|---|---|---|---|
| App-state sync | `PXV` (`C0375F1n`), `SyncActionValue` | Novos campos **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Tier do cluster TEE | `PWE` (`a28`) | Campo **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Label schedule | `D9D` (`F1J`), unmatched como nova | 6 campos: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Migração de canais | `C0171D7l` (`C0354F0s`) | Campo **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Pairing, pós-quântico | `C0170D7k` (`C0351F0p`) identidade do companion | Campo **4** `offeredSuite` (enum `Q32`, valor `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, pós-quântico | `PWQ` (`C0352F0q`) identidade primária | Campo **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, pós-quântico | `D6Y` primeira message; `C0400PVd` (`Ui9`) unmatched | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: campos **16** `primaryEphemeralIdentity` e **17** `shortcakeMessage2` (bytes), referenciados por nenhuma outra classe do schema | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Handshake Noise | `C1lg` (`C1l6`) `ClientHello` | Campo **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Cadeia de certificados Noise | `C28Z` (`C27j`) | Campos **6** `altKey` (bytes), **8** `certificateProfile` (enum, 7 valores com nomes `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65`, valores recuperados) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / bot | `C0257DAw` (`C0172CTn`) `BotMetadata` | Campos **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / bot | `D83` (`CRV`), alcançada pelo campo 20 `requestWelcomeMessageMetadata` de `C0259DAy` | Campo **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / requisição de private processing | `C0477PYc` (`C0461Ujp`) requisição de chat TEE | Campo **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / resposta de private processing | `C0479PYe` (`C0463Ujr`) metadados comuns de resposta | Campos **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (enums) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `C0488PYn` (`C0471Ujz`) | Campo **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `PYU` (`C0453Ujh`), membro de requisição 19 do envelope `C0489PYo` | Cresceu de 3 campos (`userJid`, `labyrinthReadBundle`, `userRootKey`, antiga `SaG`) para 6: novos **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | não coberto em outro lugar; apenas nomes de campo |
| TEE / private processing | `C0557Xvz` (`a31`), referenciada como `indexStatus` por `PY4` | status de índice de 20 campos: enum `status`, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (a cópia Business nomeia o campo 1 `field1`) | não coberto em outro lugar; apenas nomes de campo |
| Messages / histórico | `C0241DAd` (`C0374F1m`) `Conversation` | Campo **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Messages | `PXT` (`C0440Uiu`) registro de message de 36 campos | Campos **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | não coberto em outro lugar |
| Status agendado | `V7E` (`KOL`), unmatched como nova | 7 campos (`content` é o contêiner `Message`, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); payload local em disco de posts de status agendados, não payload de stanza | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Respostas de periférico tethered | `PXH` (`C0480a2i`) | Campo **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Host de wearable (somente consumer) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** e `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Host de wearable / periférico | `PWM` unmatched; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` unmatched | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` campo **3** `sortOrder` (enum); `C0448PWz` campo **7** `isGroup`; `C0415PVs`: `threadId`, oneof result (`PXL` ou enum) | não coberto em outro lugar |
| Coexistence / edição de agente | `C28Y` (`C27i`) | Campo **6** `sentByAgentPairingId` (string) | não coberto em outro lugar |
| Adições de enum (conjuntos de valores) | `AssociationType` de 25 valores (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | não coberto em outro lugar |
| Adições de enum (conjuntos de valores) | enum de plataforma de 45 valores (`C1bP`, no formato do `PlatformType` do companion) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Adições de enum (conjuntos de valores) | `C1lo` de 7 valores (perfil de certificado) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; sem contraparte com valores na 2.26.49.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

As linhas de enum vêm da minha própria comparação de conjuntos de nomes de valores dos 16 enums com valores (Jaccard 0,96, 0,93 e 0,00 contra o melhor enum antigo); todas as outras mudanças de enum são invisíveis (5.3). O Business mostra os mesmos deltas não-map nas classes cujo id Business é dado; linhas sem um (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) não têm gêmeo Business alterado, coerente com o bloco de wearable exclusivo do consumer da seção 5.2 (`D6Y` e `D7G` têm gêmeos Business que o diff lista sem pareamento de nome, não atribuídos aqui).

---

## 8. Using name_map.json

### 8.1 Structure

O `name_map.json` tem três chaves: `message_map` (`{obfuscatedId: realName}`), `enum_map` (igual para enums) e `detail` (`{obfuscatedId: {real, qualified, method}}`). A chave é o id que o extractor mostrar, incluindo ids que o jadx deixou legíveis (`EngineState`, `Device`, `Call`).

| Estatística (2.27.2.2) | Consumer | Business |
|---|---|---|
| Entradas de message / nomes reais distintos | 459 / 399 | 449 / 398 |
| Entradas de enum / nomes reais distintos | 150 / 139 | 150 / 139 |
| Método de correspondência (messages) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Nomes reais atribuídos a mais de uma classe (nomes / classes) | 38 / 98 | 35 / 86 |
| Campos em classes message mapeadas | 1583 de 5255 (30%) | 1559 de 4728 (33%) |

Significado dos métodos (README do research archive): `field-names` é uma correspondência exata da assinatura de nomes de campo contra o proto com nomes reais do Cobalt; `combined` adiciona a impressão digital estrutural; `structural` é somente `(number, type category, label)` (messages) ou um Jaccard de nomes de valores de pelo menos 0,6 (enums).

### 8.2 Recipes

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Resolva um id em um build novo pela forma, não pelo nome: pegue o conjunto de campos `(number, name, type kind)` da classe antiga no `schema.json` antigo e procure no `schema.json` novo a classe com o mesmo conjunto; o `diff_versions.py` faz exatamente isso em escala. Nomes de classe nunca são carregados entre builds.

### 8.3 Pitfalls

| Armadilha | Evidência | Regra |
|---|---|---|
| Um nome real em várias classes | `URLMetadata` em 7 classes consumer (todas de 1 campo, em sua maioria `structural`); `ADVSignedDeviceIdentity` em 4 (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` em `C0411PVo`, `V7C`, `C0469PXu` (conjuntos de campos `musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields`, papéis claramente diferentes) | No máximo uma classe por nome real está certa. Trate nomes em classes minúsculas como `unknown`, não como correspondência, a menos que `method` seja `field-names` e a classe tenha vários nomes distintivos |
| Correspondência estrutural espúria | `EngineState` mapeia para `UnCountedAssociatedMessageListWithMessageBytes` embora o jadx tenha mantido o nome legível `EngineState` | Prefira o nome legível da classe quando o extractor o manteve |
| Vintage do Cobalt | A referência é um proto do WhatsApp-Web vendorizado do Cobalt (MIT); o Android carrega cerca de 40% mais messages internas que o Web (README, 2.26.36.1), e os maiores contêineres Android não estão mapeados (5.4) | Um nome ausente significa "não está na referência", não "não existe" |
| Nomes não são versões | Nomes reais são estáveis entre builds, ids não | Cite ids com sua tag de versão, nunca um id antigo como atual |

---

## 9. Reproducing and re-checking

| Tarefa | Como |
|---|---|
| Reextrair um build | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (requer `jadx` e `protoc`); entradas da 2.27.2.2: `WA-APK-BETA/2.27.2.2/apktool-base` e `2.27.2.2-business/apktool-base` |
| Diffar dois builds | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; adicione `map` à regex de normalização para a correção do map-holder (6.2) |
| Verificar uma contagem de classes | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` menos caminhos de bibliotecas (5.4 deste relatório: 1102 e 971) |
| Ler os valores de um enum | Abra o smali do enum nomeado pelo `enum:<id>` do campo e leia as strings de constantes e os ordinais (5.3) |
| Validar | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

Os diretórios de pesquisa do research archive para a 2.27.2.2 são `Tools/proto-extractor/research/2.27.2.2/` (consumer) e `.../2.27.2.2-business/` (Business). `NOTE.md` e `diff-from-2.26.49.6.md` ficam no diretório consumer, `diff-from-2.26.49.5-business.md` no do Business. Diretórios até a 2.26.48.10 vêm de execuções completas do jadx e são incompletos (2.2).

---

## 10. Downloads

Ambos os arquivos são reconstrução própria deste projeto, **não arquivos da Meta e não um schema oficial**. Cada um começa com um comentário de cabeçalho que diz isso. São o `whatsapp-deobfuscated.proto` do research archive para a 2.27.2.2 com esse cabeçalho prefixado; o `protoc` aceita ambos.

| Arquivo | Build | Messages / enums | Linhas |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | consumer `com.whatsapp` | 1102 / 256 | 9.910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8.979 |

O que esperar ao lê-los:

| Item | Regra de leitura |
|---|---|
| Ids de tipo como `C0260DAz` | Ids de classe ofuscados da 2.27.2.2, válidos somente para este build |
| Tipos renomeados | `inferred` (seção 8); verifique duplicatas |
| Nomes `fieldN` e `<group>__<number>` | Placeholders, não nomes do WhatsApp (3.4) |
| Enums `<id>_UNSET = 0` | Stubs sem valores (5.3) |
| `int32 /* open enum */` | Enum aberto, classe desconhecida (3.4) |
| `syntax = "proto2"` | Presença e labels conforme lidos do build |

---

## 11. Notes / limits

Toda a análise é estática (smali do apktool, jadx sobre smali selecionado, a saída do extractor do research archive). Nada foi testado contra um servidor ao vivo, nenhum tráfego foi interceptado e nenhum campo deste relatório é `tested`; se o cliente lê ou escreve um determinado campo novo está fora desta página e é informado, quando conhecido, nos relatórios de tópicos vinculados.

Não reverificado aqui: a extração em si (não reexecutei o `extract_from_smali.sh`); recontei classes, campos, labels, enums e estatísticas do name-map a partir dos arquivos de saída do research archive, refiz o grep das contagens de classes smali (5.4), reexecutei o algoritmo de diff com normalização de map (6.2) e recomputei as comparações de conjuntos de valores de enum e consumer versus Business.

| # | Item desconhecido ou não verificado | Tier |
|---|---|---|
| 1 | Por que uma execução completa do jadx descarta cerca de 390 de cerca de 1075 classes protobuf (e por que o comentário do script diz cerca de 1130) | `unknown` |
| 2 | Mecanismo por trás dos 240 stubs de enum sem valores; a explicação da renderização de enum do jadx vem do README do research archive e não foi reverificada | `inferred` |
| 3 | Classes enum concretas de 132 campos de enum aberto consumer / 47 Business | `unknown` |
| 4 | Nomes reais dos 83 / 84 slots `fieldN` e de todos os membros de oneof (`<group>__<number>`) | `unknown` |
| 5 | Qual classe é dona de um nome real que o `name_map` atribui a várias classes (38 nomes no consumer) | `unknown` |
| 6 | Nomes reais dos grandes contêineres não mapeados (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`): tomados dos relatórios de tópicos, não do `name_map` | `inferred` |
| 7 | Vintage do proto de referência do Cobalt vendorizado | `unknown` |
| 8 | As 2 classes antigas consumer e 1 Business deixadas sem parceira pelo diff normalizado para map não foram inspecionadas | `unknown` |
| 9 | Construtores diretos de `RawMessageInfo`: 4 e 8 sites encontrados, 12 classes citadas para a 2.26.49.6; não reconciliado | `unknown` |
| 10 | Significado do bit `0x80` e das demais flags do type word que o extractor ignora (apenas `0x3F`, `0x1000` e a faixa de oneof 51..101 são decodificados) | `unknown` |
| 11 | Finalidade das classes unmatched ou novas `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, campos de álbum de `PXT`, id de pairing de agente de `C28Y` (nomes de campo `found`, papéis inferred ou em aberto) | `inferred` / `unknown` |
| 12 | Se `D6Y` é nova ou reestruturada: não existe classe da 2.26.49.6 com esse formato, o formato antigo não é conhecido | `unknown` |
| 13 | Renomeações de campo, mudanças de tipo dentro do mesmo tipo-base e mudanças de valores de enum entre builds (invisíveis ao diff, 6.3) | `unknown` |
| 14 | Diretórios de pesquisa 2.26.38.10 a 2.26.48.10: mudariam se reextraídos pela rota do smali; não há APKs antigos nem decompiles locais | `unknown` |
| 15 | Deltas específicos do Business além das três classes somente Business (5.2): o diff Business mostra as mesmas mudanças não-map que o consumer, outras diferenças não foram examinadas | `unknown` |

Regras de versão: contagens e deltas são 2.27.2.2 contra 2.26.49.6 (consumer) e 2.26.49.5 (Business); os ids ofuscados da seção 7 são ids da 2.27.2.2 e os ids "antigos" nos arquivos de diff do research archive são ids da 2.26.49.6 / 2.26.49.5. `Q32` e `XWING` são o enum de pairing verificado de forma cruzada em [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) na 2.27.2.2.
