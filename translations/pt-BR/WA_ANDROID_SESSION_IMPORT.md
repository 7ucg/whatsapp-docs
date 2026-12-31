<!-- src-sha1: 304f436a9863f0d3eb75930acfdc537e40e9cee7 -->
# WhatsApp Android Session Import — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** armazenamento da chave estática Noise no `keystore.xml` (duas variantes de proteção), o algoritmo de decriptação baseado em senha, o layout do `axolotl.db` (estado do Signal), o mapeamento completo de campos de uma raiz de dados Android para um estado de autenticação de dispositivo primário, o modelo de autenticação de login primário, e o que mudou (ou não) até a 2.27.2.2

---

## 1. Visão geral

O próprio material de sessão de conta do WhatsApp Android — o par de chaves estáticas Noise, a identidade/prekeys do Signal, os dados de registro — fica inteiramente na raiz de dados privada do app (`/data/data/com.whatsapp/`), não atrás de um segredo exclusivo do servidor. Este relatório documenta, a partir de análise estática, o que é armazenado, em qual formato, e como um leitor de tier `found` (alguém com acesso a essa raiz de dados) reconstrói cada valor, como o `WA_LOCAL_STORAGE.md` §5.1 primeiro verificou ao vivo em um dispositivo real. O escopo aqui é **o mecanismo de armazenamento/criptografia e o mapeamento de campos**, não um guia para agir sobre a conta de outra pessoa — toda a evidência vem da própria raiz de dados do dono do dispositivo.

| Entidade | Papel | Onde |
|---|---|---|
| Par de chaves estáticas Noise (`noiseKey`) | autentica o cliente no servidor de chat durante o handshake Noise XX ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) | `shared_prefs/keystore.xml` |
| Chave de identidade Signal, registration id | identidade de conta libsignal | `databases/axolotl.db`, linha `identities` `recipient_id=-1` |
| Signed prekey | `SignedPreKeyRecordStructure` do libsignal | `databases/axolotl.db`, `signed_prekeys` |
| Sessões / prekeys de uso único / sender keys | estado de ratchet E2E com pares e grupos | `databases/axolotl.db` |
| Identidade de registro (número, LID, roteamento) | endereçamento do lado do servidor | `files/me`, `shared_prefs/*light.xml`, pref `routing_info` |

Este é um tópico distinto de **linked-device pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)): o pairing provisiona um *novo* dispositivo companheiro via QR/código e a identidade ADV `account`/`advSecretKey`. Este relatório cobre a leitura do material já registrado do próprio dispositivo primário *existente* diretamente do disco — sem handshake de pairing envolvido.

> **Nota de risco** (herdada do texto `tested` do research archive, conclusão de tier `found` não afetada): apresentar esse material a um cliente não-Android como se fosse um dispositivo primário é o padrão que as heurísticas antiabuso do WhatsApp foram feitas para pegar ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md)); a consequência realista é banimento ou logout forçado daquele número. Este relatório descreve o mecanismo como encontrado, não um fluxo de trabalho endossado.

---

## 2. `keystore.xml`: duas variantes de proteção da chave estática Noise

`found`, ambos os builds analisados (baseline 2.26.36.1, reconfirmado na 2.27.2.2 — §10).

| Chave de pref | Tipo de array | Classe responsável (2.27.2.2) | Classe responsável (builds antigos) | Proteção | Legível offline |
|---|---|---|---|---|---|
| `client_static_keypair_enc` | `0` | — (caminho inalterado) | `C40291k6` | AES/GCM, chave guardada no **AndroidKeyStore** (alias `aes_auth_key`, ligada à TEE) | não — precisa de extração no dispositivo (root + hook de Keystore/Frida) |
| `client_static_keypair_pwd_enc` | `2` | `X/18W` (parseia), `X/18c` (cripto), `X/18b` (orquestra) | `C18270m9` / `C18240m6` → `C18260m8` | baseada em senha (PBKDF2 + AES-OFB, independente de dispositivo) | **sim** |
| `can_user_android_key_store` | boolean | `X/18W` | — | seleciona qual das duas variantes está ativa | — |

`can_user_android_key_store=false` ⇒ a variante PWD está em uso e a chave é decriptável offline a partir de uma cópia fria da raiz de dados; `true` ⇒ a chave nunca sai da TEE e este método não se aplica.

---

## 3. Algoritmo de decriptação da variante PWD

`found` (derivação estática, ambos os builds); o algoritmo e o layout de bytes foram adicionalmente confirmados `tested` contra a raiz de dados de uma conta real e registrada na 2.26.36.1 em [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — veja essa seção para a derivação completa e a prova de autoconsistência (round-trip X25519 + checagem de clamp Curve25519); os valores não são reproduzidos aqui.

### 3.1 Formato do array JSON

`client_static_keypair_pwd_enc` guarda um array JSON `[version, ciphertext, iv, salt, suffix]`:

| Índice | Campo | Conteúdo | Tamanho |
|---|---|---|---|
| `[0]` | version | literal `2` | — |
| `[1]` | ciphertext | saída do AES-OFB | 64 B |
| `[2]` | iv | IV do OFB | 16 B |
| `[3]` | salt | salt do PBKDF2 | 4 B |
| `[4]` | sufixo de senha | mantido como a string base64 crua, **não decodificada** | 22 caracteres |

### 3.2 KDF e cifra

```
password      = <app-fixed prefix string> + array[4]      # concatenation, then UTF-8 encode
key           = PBKDF2(HMAC-SHA1, UTF8(password), salt=array[3], iterations=16, dkLen=16 bytes)
plaintext(64) = AES-128/OFB/NoPadding(key, iv=array[2]).decrypt(array[1])
noiseKey      = { private: plaintext[0:32], public: plaintext[32:64] }   # libsignal keypair split
```

O prefixo de senha fixo do app está, ele mesmo, ofuscado no APK como uma string crua com XOR por caractere com `0x12` (18). Ele precisa ser reextraído por versão do APK a partir da constante de string crua da classe responsável — ver §10 para a classe dona na 2.27.2.2.

---

## 4. Mapeamento de campos: raiz de dados Android → estado de autenticação de dispositivo primário

`found` salvo quando indicado; a migração ao vivo campo a campo (incluindo a conversão `session`/`pre-key`) foi `tested` na 2.26.36.1 em [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state).

| Campo de destino | Fonte Android | Formato / nota |
|---|---|---|
| `noiseKey` `{private, public}` | `keystore.xml` → decriptar conforme §3 | 32+32 B, private pré-clampado |
| `signedIdentityKey` `{private, public}` | `axolotl.db` `identities WHERE recipient_id=-1` | `public_key` 33 B (prefixo `0x05`, remover para 32 B), `private_key` 32 B |
| `registrationId` | `axolotl.db` `identities.registration_id` | inteiro |
| `signedPreKey` `{keyPair, signature, keyId}` | `axolotl.db` `signed_prekeys.record` | protobuf libsignal, §5 |
| id de conta / LID / código de país | `files/me`, `shared_prefs/*light.xml` | identificadores de endereçamento do servidor |
| `routingInfo` | pref `routing_info` (base64) | blob opaco, ≤256 B ([WA_NOISE_TRANSPORT.md §3.1](WA_NOISE_TRANSPORT.md)) |
| server-static (padrão do handshake) | pref `server_static_public` | chave estática Noise atual do servidor, como vista por último por este dispositivo |
| flag `registered` | n/a | definida como true na importação — não é, ela mesma, um campo armazenado |
| `account` (identidade de dispositivo assinada ADV), `advSecretKey` | n/a | **não necessário** para login primário — §7 |

`files/key` (158 B, serializado em Java) é a chave local de criptografia de backup para backups crypt15 de `msgstore.db`/`wa.db` ([WA_LOCAL_STORAGE.md §7](WA_LOCAL_STORAGE.md)) — não relacionado a login, não faz parte deste mapeamento.

---

## 5. `signed_prekeys.record`: `SignedPreKeyRecordStructure`

`found` (números/tipos de campo); o layout de bytes em si é um protobuf de propriedade do **libsignal**, não parte do pipeline de extração de `.proto` da WA ([WA_RE_METHODOLOGY.md](WA_RE_METHODOLOGY.md)) e não coberto pelo diff de proto da 2.27.2.2 — a reverificação do layout na 2.27.2.2 é `unknown` (§13).

| Campo | # | Tipo | Conteúdo |
|---|---|---|---|
| id | 1 | uint32 | id da prekey |
| publicKey | 2 | bytes(33) | prefixo `0x05` + chave pública de 32 B |
| privateKey | 3 | bytes(32) | chave privada |
| signature | 4 | bytes(64) | assinatura da forma de 33 bytes da chave pública, pela chave de identidade |
| timestamp | 5 | fixed64 (LE) | milissegundos |

---

## 6. Migração do estado E2E do Signal (`axolotl.db` → session store)

`tested` na 2.26.36.1 (migração ao vivo de 13 sessões + 2405 prekeys, todas recarregando como sessões abertas — [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) para o esquema de onde vêm essas linhas).

| Tabela `axolotl.db` | Entrada de destino no store | Formato | Status da migração |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | idêntico byte a byte a um `SessionRecord` libsignal serializado | cópia direta |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf → `{private(32), public(32, strip 0x05)}` | direta, com desembrulho |
| `sender_keys` | `sender-key` | stores de destino tipicamente querem `JSON(SenderKeyRecord.serialize())`, não o registro cru do libsignal que `axolotl.db` mantém | **não migrado** na execução testada — sessões de grupo se recuperam via distribuição SKDM em vez disso |
| `identities` (linhas de pares) | — | confiança no primeiro uso; nenhuma flag explícita "confiável" precisa ser importada | não necessário |

Mapeamento de endereço: `recipient_account_type` `0` = PN (`@s.whatsapp.net`, domain type 0), `1` = LID (`@lid`, domain type 1); um endereço de protocolo Signal é construído como `<user>[_<domainType>]` e `.{device}`.

---

## 7. Login primário não precisa de `account` nem de `advSecretKey`

`found` (lado Android, por cruzamento de referências): o caminho de verificação de identidade de dispositivo assinada ADV (lógica no estilo `configureSuccessfulPairing`) pertence exclusivamente ao **linking de companheiro** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)), um caminho de código separado da autenticação primária. Um dispositivo primário se autentica puramente através do **handshake Noise XX usando `noiseKey`** ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) mais o número de telefone registrado no `ClientPayload`. Todo campo que esse handshake precisa é derivável apenas da raiz de dados conforme §4 — nenhum estado de companheiro do lado do servidor precisa ser reconstruído.

A afirmação específica de que o construtor de payload de login de um cliente mobile externo (não-WhatsApp) não envia nenhum campo `account`/`advSecretKey` é sobre código fora do APK do WhatsApp e **não** é reverificada aqui — tier `unknown`, fora do escopo de análise estática deste repositório (§13).

---

## 8. Checklist pré-importação (dump fresco da raiz de dados)

Operacionalmente relevante, `found`/procedural — aplica-se ao dump fresco do próprio dono do dispositivo, não ao de terceiros:

1. **Qual variante de keystore?** `client_static_keypair_pwd_enc` presente + `can_user_android_key_store=false` → §3 se aplica. Apenas `client_static_keypair_enc` + `can_user_android_key_store=true` → chave ligada à TEE, não solucionável a partir de um dump frio.
2. **A versão do APK bate?** A constante do prefixo de senha (§3.2) pertence a uma classe específica por build; reextraia-a do APK que corresponde à versão instalada no dispositivo do dump, não de um build não relacionado.
3. **Releia todo valor ao vivo** — ciphertext/IV/salt/sufixo, identidade, registration id, prekey, routing info são todos por conta/por dispositivo; nenhum deles é uma constante fixa.

---

## 9. Notas operacionais

- `w:auth:key` é a tag de pref/rotação do Android para a chave estática Noise (rotação no estilo `AuthKeyRotationManager`). O WhatsApp rotaciona essa chave; uma importação deve sempre ler o `client_static_keypair_pwd_enc` **atual**, não uma cópia desatualizada.
- `msgstore.db`/`wa.db` (histórico de chat/contatos) não são necessários para login ou continuidade de sessão E2E — opcionais, importação separada.
- `advSecretKey`/`account` só importam se a identidade importada precisar, ela mesma, **vincular companheiros**, o que está fora da operação primária simples.

---

## 10. Reverificação na 2.27.2.2

`found` salvo quando marcado. Reverificado contra as árvores apktool locais da 2.27.2.2 por string/comportamento (nomes de classe rotacionam a cada build; os ids da era 2.26.36.1 `C18240m6`/`C18260m8`/`C18270m9`/`C0UI` não existem mais na 2.27.2.2). Nenhuma entrada relacionada no diff de proto da 2.27.2.2 (37 alterados / 16 sem correspondência) ou no diff de doc_id GraphQL/MEX — este tópico não tem `doc_id`s associados (é cripto local no dispositivo, não uma superfície GraphQL/MEX; compare com [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)).

| Afirmação | Veredito | Tier | Classe 2.27.2.2 (id antigo) |
|---|---|---|---|
| Chaves de pref `client_static_keypair_pwd_enc` / `_enc` / `can_user_android_key_store` ainda presentes | confirmado | `found` | `X/18W` |
| Variante AndroidKeyStore ainda com alias `aes_auth_key` | confirmado | `found` | `X/18W` |
| Formato do array JSON `[version, ct, iv, salt, suffix]`, dispatch em `version==2` | confirmado, mesma lógica de índice | `found` | `X/1iW` (era `C18260m8`) |
| PBKDF2 `HmacSHA1And8BIT`, 16 iterações, chave de 128 bits | confirmado | `found` | `X/18c` (era inline em `C18260m8`) |
| Cifra AES/OFB/NoPadding, IV de 16 B, salt de 4 B | confirmado | `found` | `X/18c` |
| Password = prefixo fixo do app + array[4] (sufixo base64 não decodificado) | confirmado | `found` | `X/18b` → `X/18c` |
| Bytes crus do prefixo de senha do app **inalterados** entre 2.26.36.1 → 2.27.2.2 (apenas a classe dona foi renomeada, `X/0UI.A0X` → `LX/0qC;->A0Y`) | confirmado; restringe a suposição geral de "o prefixo rotaciona por versão" para este prefixo específico | `found` | `LX/0qC;->A0Y` (era `X/0UI.A0X`) |
| Helper de desofuscação de string XOR-18 mantido | confirmado | `found` | `X/0qC.A00` |
| Orquestração de decriptação PWD mantida, classe renomeada | confirmado | `found` | `X/18c.A02` (era `C18270m9.A02`) |
| Tag de rotação `w:auth:key` ainda presente | confirmado | `found` | `X/1TK` |
| Strings relacionadas ao `axolotl.db` (`signed_prekeys`, `identities`, `sender_keys`, `routing_info`, `server_static_public`) ainda referenciadas | confirmado | `found` | `JniBridge` + diversos `X/*` |
| Layout de campos de `SignedPreKeyRecordStructure` (§5) inalterado | não reverificado de forma independente | `unknown`/`inferred` | — protobuf de propriedade do libsignal, fora do diff de proto da WA |
| Construtor de payload de login não-WhatsApp não envia `account`/`advSecretKey` (§7) | não reverificado, fora do escopo do repo | `unknown` | — código externo, não parte do APK |

---

## 11. Distinções importantes

| Este tópico | Não confundir com |
|---|---|
| Ler a chave estática/estado Signal já emitidos do *próprio* dispositivo primário direto do disco | **Linked-device pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) — provisionar um *novo* companheiro via QR/código de pareamento e troca de identidade ADV |
| `noiseKey` = o par de chaves **estáticas** Noise usado em todo handshake | as chaves **efêmeras** do handshake Noise XX, geradas por conexão ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) |
| Wrap de chave de cripto local baseado em senha (tipo 2) do `keystore.xml` | login de **senha de conta / OPAQUE** do lado do servidor (`#PWD_WA`) em [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) — credencial não relacionada, mesma área do repositório |
| `files/key` (chave local de criptografia de backup para `msgstore.db`/`wa.db`) | a chave estática Noise — propósito diferente, arquivo diferente, não necessária para login |

---

## 12. Notas / limites

- Toda a análise aqui é estática (inspeção de APK/smali/string); os únicos itens deste relatório que vêm de um teste **ao vivo** são os explicitamente marcados `tested` em §3, §4 e §6, todos restritos ao WhatsApp **2.26.36.1** e documentados por completo (com a prova ao vivo) em [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — não repetidos aqui para evitar duplicar aquela seção.
- Valores reais de sessão (chaves, número de telefone, LID, registration id, bytes de routing-info) do exemplo trabalhado do research archive intencionalmente **não são reproduzidos** neste relatório (por política do repositório: sem dados reais de conta).
- O layout exato de campos de `SignedPreKeyRecordStructure` (§5) é `unknown`/`inferred` na 2.27.2.2 — é um protobuf interno do libsignal fora da extração de `.proto` da WA deste repositório e fora do diff de proto da 2.27.2.2; não reverificado de forma independente nesta rodada.
- A afirmação em §7 sobre o conteúdo do payload de login de um cliente externo, não-WhatsApp, é `unknown` aqui — descreve código fora do APK do WhatsApp e está fora do escopo de análise estática deste repositório; incluída apenas porque a evidência do research archive a cita para explicar por que `account`/`advSecretKey` não bloqueiam o login primário.
- A variante ligada ao AndroidKeyStore (`client_static_keypair_enc`, §2) não é analisada mais a fundo — extrair uma chave ligada à TEE precisa de ferramental no dispositivo/nível root, fora da análise estática de APK.
- Nenhum `doc_id` GraphQL/MEX se aplica a este tópico (confirmado contra o catálogo da 2.27.2.2 de [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)) — o mecanismo é inteiramente cripto local no dispositivo e armazenamento SQLite, não uma superfície wire/GraphQL.
- Não reverificado nesta rodada: se a *localização* da constante de prefixo de senha do app (em oposição ao seu valor em bytes, confirmado inalterado em §10) é estável em builds futuros além da 2.27.2.2 — a orientação do research archive é sempre reextraí-la por versão alvo.
</content>
