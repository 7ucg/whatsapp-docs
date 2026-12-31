<!-- src-sha1: 8ae340d2c370ca8ac37de305e65b42a783c1f775 -->
# WhatsApp Codificação de Nó Binário — Full RE Report
**Versão:** 2.27.2.2 (baseline 2.26.36.1; re-verificado na 2.26.45.10, 2.26.47.6, 2.26.48.10, 2.26.49.6; formato de wire inalterado exceto onde marcado) | **Data:** 2026-12-31
**Escopo:** codec de stanza binário-XMPP abaixo do transporte: byte de flags do frame, tabela de tag-byte, layout de nó (`LIST`), escada de compressão de string, codificação de JID (JID_INTEROP/AD_JID/JID_PAIR), dicionário de tokens v3, mapa de classes ofuscadas em várias builds, discrepâncias Cobalt (Web/Desktop) vs Android

---

## 1. Visão geral

Esta é a camada de wire diretamente abaixo do [transporte Noise do `chatd`](WA_NOISE_TRANSPORT.md): a sequência de bytes que um frame de transporte carrega como payload, e para a qual [USync](WA_USYNC.md) e todo outro namespace de IQ/stanza é, em última instância, serializado e deserializado. Não é o transporte (framing/criptografia, ver `WA_NOISE_TRANSPORT.md`) nem os corpos protobuf que viajam dentro de blobs `<enc>` — este codec apenas transforma uma árvore de stanza (nome de tag, mapa de atributos, conteúdo) em bytes compactos e vice-versa.

RE estática do WhatsApp Android, cruzada com o **Cobalt**, uma reimplementação em Java do cliente WhatsApp Web/Desktop (pacote `stanza.binary`: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). O Cobalt tem como alvo Web/Desktop; este report é o APK Android. Os bytes de tag, a escada de compressão, os formatos de JID, o layout de nó e o dicionário de tokens são **found** (classes citadas abaixo) e re-verificados em builds Android independentes; os bytes de tag, o layout de nó, as flags do frame e a versão do dicionário permanecem inalterados até a 2.27.2.2, mas os ordinais de token de um byte acima do índice ~42 mudaram na 2.26.48.10 e os detalhes de JID_INTEROP/nibble/DEFLATE de saída mudaram (marcados inline, §2/§5/§6/§7). Re-verificado na 2.27.2.2 (árvore consumer, leitura de smali; árvore Business não lida, nada **tested**). Nenhuma chave, token, JID ou conteúdo de dicionário é reproduzido por completo (ver a referência de spec bruta `info.md` no research archive para os arrays completos).

### 1.1 Componentes centrais

| Papel | Classe 2.26.36.1 | Classe 2.26.45.10 | Classe 2.26.47.6 | Classe 2.27.2.2 | Contraparte Cobalt |
|---|---|---|---|---|---|
| Decodificador (bytes → árvore) | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` (`smali/`) (2.27.2.2) | `StanzaReader` |
| Codificador (árvore → bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` (`smali_classes2/`) (2.27.2.2) | `StanzaWriter` |
| Tabelas do dicionário de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` (`smali_classes2/`) (2.27.2.2) | `StanzaTokens` |
| Mapa de token de busca reversa | `C41311m3` (entradas `C41451mH`) | não re-localizado (`unknown`) | não re-localizado (`unknown`) | holder singleton `X/1o6` (mapa estático `A00`, string de null-guard `"tokenReverseLookup"`), entrada `X/1oh` (2.27.2.2) | índice hash de `StanzaTokens` |
| Header de intro/handshake (carrega a versão do dicionário) | `C40361kE` (`.A04`) | não re-localizado (`unknown`) | não re-localizado (`unknown`) | `X/1jx` (`.A04()`) (2.27.2.2) | n/a (transporte) |
| Tipo de nó / atributo decodificado | `C0PF` / `C0PD` | não re-localizado nesta passagem | não re-localizado nesta passagem | não re-localizado (`unknown`) | `Stanza` / `StanzaAttribute` |
| Interface do decodificador | não registrado | `LX/14C` | `LX/12s` | não re-localizado (`unknown`) | n/a |
| Holder de placeholder/campo do decodificador | não registrado | `LX/14B` | `LX/12q` | não re-localizado (`unknown`) | n/a |

Todos os papéis **found** por leitura de smali/jadx em cada versão listada, exceto as linhas marcadas `unknown`/"não re-localizado" (não necessárias para confirmar o formato de wire, deixadas em aberto). Builds intermediárias (2.26.48.10: decodificador `X/C11H`, codificador `X/C39201o8`, dicionário `X/AbstractC39681ov`; 2.26.49.6: dicionário `X/1mY`, codec `X/14Y`) não são colunas aqui. O holder de busca reversa e a classe do header de intro foram re-localizados na 2.26.48.10/2.27.2.2 (**found**); o holder inline da 2.26.48.10 `C39671ou`/`C39761p5` não é uma alegação de mudança estrutural, o R8 renomeia a cada build (**inferred**). Os rótulos de campo `isDouble`/`dictTag`/`index` de `X/1oh` são uma leitura **inferred** do uso dos campos.

---

## 2. Byte de flags do frame (`found`)

Toda stanza codificada é precedida por um header de flags de 1 byte, lido/escrito pelo decodificador/codificador acima:

| Máscara de bits | Significado | Evidência |
|---|---|---|
| **`& 2`** | O payload está comprimido com DEFLATE. O decodificador faz inflate quando setado (reprefixando o byte de flags antes de inflar via `InflaterInputStream`). | Ramo de inflate do decodificador; corresponde à `StanzaReader.COMPRESSION_FLAG = 2` do Cobalt |
| **`& 1`** | Flag de fragmentação. O decodificador lança `"server to client stanza fragmentation not supported"` quando setado. | A mesma string literal presente verbatim na classe do decodificador em todas as versões verificadas (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`, 2.26.48.10 `C11H`, 2.27.2.2 `X/15j`, onde ocorre duas vezes; `X/15j.Bko` testa `& 2` e depois `& 1`) |

O caminho de saída padrão escreve `0x00` para este byte — a compressão é **apenas de entrada por padrão**. Corresponde à emissão de flags `writeByte(0)` do Cobalt. (alterado na 2.27.2.2: a alegação anterior de que o writer nunca exercita `DeflaterOutputStream` está errada a partir da 2.26.48.10; o codificador tem um caminho de DEFLATE de saída condicionado por flag: `X/1nE.DEg(node)` chama `DEh(node, 1)`, e `DEh` testa `flags & 2`, escreve um header de 1 byte `0x02` mais um corpo `DeflaterOutputStream` quando setado, senão escreve `0` — **found**; se algum chamador passa a flag setada não está estabelecido, `unknown`.)

---

## 3. Bytes de tag (`found`)

O byte inicial de cada valor codificado seleciona sua forma. Inteiros multi-byte são **big-endian**. Valores de byte confirmados idênticos (hex, lidos diretamente do smali) em todas as builds verificadas (2.26.36.1 até 2.27.2.2): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, e `0xec` como início do intervalo `DICTIONARY_0..3` (2.27.2.2: `packed-switch` do decodificador `0xec..0xef` e `0xfa..0xff` em `X/15j`; nenhuma constante `0xf5`/`0xf6` em `X/15j` ou `X/1nE`).

| Byte (dec / hex) | Nome | Corpo | Notas |
|---|---|---|---|
| **0** / `0x00` | LIST_EMPTY / ausente / fim-de-stream | (nenhum) | O reader retorna vazio em 0; o writer escreve um `0` puro |
| **1..235** | SINGLE_BYTE_TOKEN | — | O próprio byte é o índice na tabela de tokens de um byte; string inteira em um único byte |
| **236** / `0xec` | DICTIONARY_0 | `index:u8` no slot 0 da tabela do dicionário | Início do intervalo de tag de dicionário de 4 slots |
| **237** | DICTIONARY_1 | `index:u8` no slot 1 da tabela do dicionário | |
| **238** | DICTIONARY_2 | `index:u8` no slot 2 da tabela do dicionário | |
| **239** | DICTIONARY_3 | `index:u8` no slot 3 da tabela do dicionário | |
| **244** / `0xf4` | JID_INTEROP | `(user:str, device:u16, integrator:u16, domain:u8=0)` | Ver §6 |
| **247** / `0xf7` | AD_JID (JID multi-dispositivo) | `(domain:u8, device:u8, user:str)` | Ver §6 |
| **248** / `0xf8` | LIST_8 | `count:u8` | |
| **249** / `0xf9` | LIST_16 | `count:u16` (BE) | |
| **250** / `0xfa` | JID_PAIR | `(user:str \| 0x00, server:str)` | Ver §6 |
| **251** / `0xfb` | HEX_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9A-F]` | |
| **252** / `0xfc` | BINARY_8 | `(len:u8, payload)` | |
| **253** / `0xfd` | BINARY_20 | `(len:u20 em 3 bytes, payload)` | |
| **254** / `0xfe` | BINARY_32 | `(len:u32, payload)` | |
| **255** / `0xff` | NIBBLE_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9]` + `-`/`.` | |

O decodificador rejeita qualquer byte inicial `>= 240` que não seja uma das formas acima.

---

## 4. Layout de nó (stanza) (`found`)

Um nó é `LIST(size)`, depois `description`, depois atributos, depois conteúdo opcional.

```
listSize    = readListSize(read())          // 0, or 248 -> u8, or 249 -> u16
tag         = read(); if tag == 2 -> null    // stream-end marker
description = readString(tag)
attrCount   = ((listSize - 2) + (listSize % 2)) / 2
for each attr: key = readString(read()); value = readAttrValue(read())
if listSize % 2 == 1 -> node has no content (odd size)
else content tag = read():
   0 | 248 | 249   -> child-node list
   252 | 253 | 254  -> binary blob (u8 / u20 / u32 length)
   255 | 251        -> packed nibble / hex string
   else              -> readString(tag)   (token / dict / utf8)
```

Contabilidade do slot `size`: **1** (description) + **2 por atributo** (chave + valor) + **1** slot de conteúdo opcional. Um `size` **ímpar** significa que o nó não tem conteúdo. O codificador espelha esta estrutura de forma idêntica; a ordem de inserção dos atributos é preservada via um `LinkedHashMap`.

---

## 5. Escada de compressão de string (`found`)

Toda description, chave de atributo, valor de atributo e conteúdo de texto passa, em ordem, por:

| Passo | Regra | Resultado |
|---|---|---|
| 1 | Correspondência exata no mapa reverso de tokens de um byte | 1 byte (o índice, `1..235`) |
| 2 | Correspondência exata em um dos 4 dicionários de dois bytes | 2 bytes (tag `236..239` + índice) |
| 3 | O slot permite um JID e a string tem a forma de um | Codificado como uma tag de JID (§6) |
| 4 | Comprimento UTF-8 `< 128` e empacotável: todo caractere `[0-9]`/`-`/`.` (alterado na 2.26.48.10, confirmado na 2.27.2.2: também `:`, empacotado como nibble `12`) | NIBBLE_8 (`255`) |
| 4b | Comprimento UTF-8 `< 128`, não empacotável em nibble, todo caractere `[0-9A-F]` (maiúsculo) | HEX_8 (`251`) |
| 5 | Caso contrário: UTF-8 prefixado por comprimento | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, senão) |

Strings empacotadas (NIBBLE_8/HEX_8) armazenam dois caracteres por byte, nibble alto primeiro. O bit alto do byte de comprimento (`0x80`) sinaliza uma contagem ímpar de caracteres, então `nibbleCount = byteCount*2 - oddBit`. Alfabeto de nibble (lado da escrita): `0-9`, `- = 10`, `. = 11`, `: = 12` (o caso de escrita `:`=12 é novo na 2.26.48.10, `X/1nE.A06` `packed-switch 0x2d..0x3a` na 2.27.2.2; builds anteriores emitiam apenas `10`/`11`). Alfabeto hex: `0-9`, `A-F = 10..15` (apenas maiúsculas). Bit de contagem ímpar: `(len & 1) << 7 | byteCount` (2.27.2.2, `X/1nE.A06`). Tamanhos de lista: `0` -> `0x00`, `<256` -> `0xf8`, `<65536` -> `0xf9`, senão erro `"list too long; count="`; limites binários `<256` / `<0x100000` / senão (**found**, 2.27.2.2 `X/1nE.A04`/`A06`).

---

## 6. Codificação de JID (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
interop group JID       -> 244, user(str), 0x0000, 0x0000, 0x02         (new in 2.26.48.10, confirmed 2.27.2.2)
agent>0 || device>0      -> 247, domainByte(u8), device(u8), user(str)     (AD_JID)
otherwise                 -> 250, (user(str) | 0x00 if empty), server(str)   (JID_PAIR)
```

### 6.1 Byte de domínio do AD_JID (máscara)

| Bit / valor | Significado |
|---|---|
| `& 1` | Seleciona o espaço de endereço LID |
| `& 128` | Seleciona o espaço de endereço de negócio hospedado |
| `0` | `s.whatsapp.net` |
| `1` | `lid` |
| `128` | `hosted` |
| `129` | `hosted.lid` |

Corresponde às constantes `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` do Cobalt. 2.27.2.2: o decodificador `X/15j.A02` testa `& 1` e `& 0x80`; o codificador escreve `0x80` para hosted (`X/1nE.A00`) (**found**). Nova observação na 2.27.2.2 (**found**; se é nova vs 49.6 é `unknown`): `X/15j.A02` compara o id de dispositivo `0x63` (99) com a flag hosted e, em caso de divergência, registra no log `"Hosted flag mismatch on jid; user="` / `"invalid-hosted-flag"`, e então prossegue.

### 6.2 JID_INTEROP (`244`)

Remonta para `"{integrator}-{user}:{device}@interop"`. (alterado na 2.26.48.10, confirmado na 2.27.2.2: o byte de domínio final é `0x00` para um JID interop simples **ou** `0x02` para um JID de grupo interop, que decodifica para `interop.g.us` e exige device 0 e integrator 0, senão `"invalid interop group jid, invalid device or integrator ID, device="`; qualquer outro byte lança `"invalid domain received for JID_INTEROP tuple: "` (`X/15j.A03`, **found**). O texto anterior permitia apenas `0x00`.)

---

## 7. Dicionário de tokens — versão 3 (`found`)

As tabelas de token (um byte, equivalente a `A00`, 236 entradas com índice-0-reservado; dois bytes, equivalente a `A01`, `String[4][256]`) são o dicionário **v3** em todas as builds verificadas (2.27.2.2: `X/1o7.<clinit>` aloca `0xec` = 236 slots de um byte, índice 0 nulo, `A01` = 4 × 256, 0 nulos; **found**). A versão viaja como o 4º byte do header de intro do transporte:

| Variante | Bytes | Byte de versão do dicionário |
|---|---|---|
| Multi-dispositivo / web | `"WA" 0x06 0x03` | `0x03` (2.27.2.2: `X/1jx.A04()` monta `0x57,0x41,0x06,0x03`, **found**) |
| Mobile | `"WA" 0x05 0x03` | `0x03` (não localizado em nenhuma build após a 2.26.36.1, `unknown`) |

Corresponde à `StanzaTokens.DICTIONARY_VERSION = 3` do Cobalt; "4º byte = versão do dicionário" é uma nomenclatura **inferred** a partir do valor. As tabelas do APK foram verificadas por amostragem como byte-idênticas, em ordem, aos arrays v3 do Cobalt na 2.26.36.1 (o Cobalt usa `""` onde o APK usa `null` no índice 0). (alterado na 2.26.48.10, mesmos ordinais na 2.27.2.2: essa paridade não vale mais para a tabela inteira: índices `<=41` são estáveis, mas tokens acima de ~índice 42 deslocaram; a paridade com o Cobalt v3 e com 49.6/48.10 além dos tokens de sonda é **unknown**, fonte do Cobalt não re-verificada.) Tokens de um byte representativos (índice = valor), 2.27.2.2 (calculados por um simulador de const-string/aput de `<clinit>`, **found**): estáveis: `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `5=participant`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `42=read`; deslocados vs 2.26.36.1: `50=skmsg`, `83=pkmsg` (era 80), `86=ping` (era 84), `87=w:p` (era 85), `100=call` (era 98), `121=usync` (era 123); `118=lid` (não listado anteriormente aqui). Os arrays completos de 236 + 4×256 não são reproduzidos aqui (ver spec bruta no research archive).

Byte de versão do dicionário na 2.26.45.10/2.26.47.6 não re-confirmado (classe do header de intro não re-localizada então); re-localizada na 2.26.48.10 (`C38691mt.A04()` retornando `{87,65,6,3}`) e na 2.27.2.2 (`X/1jx`).

---

## 8. Verificação entre builds (`found`)

Cinco passagens de RE estática (2.26.36.1, 2.26.45.10, 2.26.47.6 abaixo; 2.26.48.10, 2.26.49.6, 2.27.2.2 adicionadas depois, ver as três últimas linhas), cada uma uma leitura direta de smali/jadx contra um decode do apktool (sem execução completa de jadx sobre o APK inteiro, conforme a regra de segurança do repositório):

| Build | Método | Resultado |
|---|---|---|
| 2.26.36.1 | Leitura completa de `java_src/` via jadx | Derivação base: todo §2–§7 acima |
| 2.26.45.10 | Leitura direta de smali (decode do apktool presente; sem nova decompilação completa) | Byte-idêntico à baseline. Apenas os nomes ofuscados mudaram |
| 2.26.47.6 | Leitura direta de smali (existe uma árvore jadx completa para esta build em `WA-APK-BETA/sources/`, usada apenas para uma checagem de vocabulário irmã não relacionada — não para este codec) | Byte-idêntico à baseline e à 2.26.45.10. Apenas os nomes ofuscados mudaram |
| 2.26.48.10 | Leitura direta de jadx dessa árvore | Tags/flags/layout inalterados; **mudanças de conteúdo vs baseline**: tokens de um byte acima de ~42 deslocados, byte final do interop-group `2`, codificador empacota `:` como nibble 12, DEFLATE de saída condicionado por flag; holder de busca reversa e header de intro re-localizados |
| 2.26.49.6 | Re-checagem de smali | Ordinais dos tokens de sonda coincidem com a 48.10 (`pkmsg=83`, `ping=86`, `w:p=87`, `call=100`, `usync=121`); header de intro, ramo `:`=12 e DEFLATE de saída não re-lidos ali |
| 2.27.2.2 | Re-checagem de smali, árvore consumer (Business não lida) | Codec inalterado vs 48.10/49.6; apenas nomes de classe e o layout do holder de busca reversa mudaram; os itens não re-lidos da 49.6 confirmados (header de intro, `:`=12, DEFLATE de saída) |

(alterado na 2.27.2.2: a afirmação anterior de "nenhuma mudança de protocolo entre três builds / mesma tabela de 236 entradas" vale apenas da 2.26.36.1 à 2.26.47.6. Inalterados em todas as builds: bytes de tag, tamanho da tabela de 236 entradas e layout `String[4][256]`, a string de guarda de fragmentação e a condição do JID_PAIR. O codificador da 2.26.47.6 condiciona o ramo JID_PAIR a `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, caindo para AD_JID caso contrário; a condição da 2.27.2.2 foi lida como `agent>0 || device>0` -> AD_JID, senão JID_PAIR, `X/1nE.A00`.)

### 8.1 Rotatividade de nomes ofuscados (`found`, causa `inferred`)

Apenas os nomes mudaram entre as builds, não a estrutura ou o comportamento (a própria rotatividade é **found**; atribuí-la a um remapeamento normal de ProGuard/R8 por build, em vez de qualquer outra causa, é **inferred**):

| Papel | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 | 2.27.2.2 |
|---|---|---|---|---|
| Decodificador | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` |
| Codificador | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` |
| Dicionário de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` |
| Interface do decodificador | — | `LX/14C` | `LX/12s` | não re-localizado |
| Holder de placeholder do decodificador | — | `LX/14B` | `LX/12q` | não re-localizado |

O nome interno do codificador, `"frame-tree-node-writer"`, é **found** já na baseline 2.26.36.1 (não é novo). O que é novo na 2.26.47.6 é o literal de diagnóstico mais longo construído sobre ele: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, literal de string; o nome base mais curto é anterior a esta build, apenas o sufixo de falha `writeJid` é recém-confirmado aqui) Ainda presente na 2.27.2.2 (`X/1nE.smali` linha 337, **found**).

O estilo de nomenclatura de token curto de duas letras (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) difere estilisticamente do estilo mais longo `C#####xN` na 2.26.36.1, sugerindo que o próprio esquema de nomenclatura do obfuscador mudou entre essas builds, não apenas o mapeamento (**inferred**, não confirmado independentemente contra uma versão intermediária).

---

## 9. Discrepâncias Cobalt (Web) vs Android (sinalizadas)

| # | Discrepância | Android (este codec) | Cobalt (Web/Desktop) | Status |
|---|---|---|---|---|
| 1 | Byte de tag JID_INTEROP | **244** | 245 | `found` no APK; `245` não aparece em nenhum lugar do caminho de codificador/decodificador Android |
| 2 | Tag JID_FB | Ausente — nenhuma tag de JID Facebook/Messenger dedicada | **246** | `found`; `245` e `246` estão ambas ausentes do codec Android. O endereçamento interop/hospedado no Android passa por `244` (interop) ou `247` (AD_JID com um domínio hospedado) |
| 3 | Slot 12 do alfabeto de nibble | Mapeia para `':'` (`0x3A`) na decodificação | Caractere de substituição (`U+FFFD`) | `found`; (alterado na 2.26.48.10, confirmado na 2.27.2.2: o **codificador** Android agora também emite `12` para `:` (`X/1nE.A06`); na 2.26.36.1 emitia apenas `10`/`11` (`-`/`.`). O lado do codificador do Cobalt não foi re-verificado: `unknown`) |

Estas três são **inferred** como divergências de plataforma/versão (o Cobalt acompanha Web/Desktop; outros clientes de terceiros também documentam `245`/`246` para seus próprios alvos), não erros em nenhuma das implementações — para o wire Android, os valores do APK em §3/§6 prevalecem. Uma reconciliação definitiva Web-vs-Android exigiria uma captura em tempo real em cada plataforma; nenhuma foi feita (**unknown**, nada **tested** neste report — toda a análise aqui é estática).

---

## 10. Desconhecidos

| Item | Status | Notas |
|---|---|---|
| Classe do mapa de token de busca reversa na 2.26.45.10 / 2.26.47.6 | `unknown` | Não re-localizada em nenhuma das passagens; re-localizada na 2.26.48.10 e 2.27.2.2 (`X/1o6` / `X/1oh`, **found**) |
| Classe do header de intro (portadora da versão do dicionário) na 2.26.45.10 / 2.26.47.6 | `unknown` | Não re-localizada então; re-localizada na 2.26.48.10 e 2.27.2.2 (`X/1jx.A04()`, `0x03`, **found**). A variante mobile `"WA" 05 03` não é localizada em nenhuma build após a 2.26.36.1 (`unknown`) |
| Classes de tipo de nó/atributo decodificado na 2.26.45.10 / 2.26.47.6 / 2.27.2.2 | `unknown` | Não re-localizadas; também as classes de interface/placeholder do decodificador na 2.27.2.2 |
| Tabela de token inteira idêntica à 2.26.49.6/48.10 e ao Cobalt v3 | `unknown` | Apenas tokens de sonda comparados (2.27.2.2); o resto `inferred` inalterado. A identidade byte a byte com o Cobalt da era 2.26.36.1 não vale acima de ~índice 42 |
| Se algum chamador de saída seta a flag DEFLATE (`X/1nE.DEh(node, flags & 2)`) | `unknown` | O caminho de envio padrão passa `1` (flag `0`); sem captura de wire |
| Codec do Business (`com.whatsapp.w4b`) 2.27.2.2 | `unknown` | Árvore Business não lida neste refresh |
| Divergências Cobalt-vs-Android (§9), reconciliação em tempo real | `unknown` | Nenhuma captura de wire/tráfego foi feita em nenhuma plataforma; todos os três itens sinalizados são observações apenas estáticas |
| Mudança no esquema de nomenclatura do obfuscador (estilo de token curto vs. estilo longo `C#####xN`) | `inferred` | Observada entre a 2.26.36.1 e a 2.26.45.10/47.6; não confirmada contra uma build intermediária, então se a mudança foi gradual ou um único release não está estabelecido |
| Se o sufixo de caminho de falha `writeJid` (`"frame-tree-node-writer/writeJid/failed to write jid: "`) existia antes da 2.26.47.6 | `unknown` | O nome base `"frame-tree-node-writer"` é confirmado na 2.26.36.1; apenas este sufixo de diagnóstico mais longo é recém-confirmado na 2.26.47.6, builds anteriores não foram especificamente pesquisadas (grep) quanto ao sufixo |

---

## Evidência

**found**: classes de decodificador, codificador e dicionário de tokens, bytes de tag, byte de flags do frame, layout de nó, escada de compressão de string, formas de codificação de JID e versão 3 do dicionário — todos citados por nome de classe por build em §1 e §8, cruzados contra o pacote `stanza.binary` do Cobalt. Os valores e a estrutura de bytes das tags, flags do frame, layout de nó e layout do dicionário são idênticos em todas as builds verificadas (2.26.36.1 até 2.27.2.2); os ordinais de token de um byte acima de ~42, o byte de JID interop-group, o `:`=12 do codificador e o DEFLATE de saída condicionado por flag mudaram na 2.26.48.10 e permanecem inalterados na 2.27.2.2 (**found**); os nomes de classe ofuscados mudam a cada build (**inferred**: remapeamento normal de ProGuard/R8 por build). **inferred**: as três discrepâncias Cobalt-vs-Android em §9 como divergências de plataforma/versão em vez de erros. **unknown**: classes de tipo de nó/atributo decodificado, paridade da tabela completa com o Cobalt v3, o header mobile `05 03`, Business 2.27.2.2, reconciliação em tempo real das discrepâncias do Cobalt (§9, §10). Toda a análise é estática (leitura de jadx/smali); nenhum tráfego foi capturado ou interceptado em nenhuma build.

Referências cruzadas: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (o transporte que faz o framing e criptografa estes bytes; também a fonte do header de intro/versão do dicionário), [`WA_USYNC.md`](WA_USYNC.md) (um consumidor de IQ binário deste codec).
