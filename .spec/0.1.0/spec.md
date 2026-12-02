# lockmesh-desktop 0.1.0 — Especificação

> **O quê e por quê.** O *como* está em [plan.md](plan.md); as tarefas, em [tasks.md](tasks.md).
> Fonte: vault `Lockmesh/` (documento principal, ADR-001, ADR-003 a ADR-006, ADR-010) e o mockup aprovado. Em caso de divergência, a ADR aceita vence.

| Campo | Valor |
|---|---|
| Versão | 0.1.0 |
| Status | aprovado em 2026-12-01 (premissas confirmadas pelo usuário) |
| Fases do roadmap | F0 (esqueleto) · F2 Desktop MVP · F3 KDBX (telas) · F4 Sync (telas) |
| Depende de | `lockmesh-core` `v0.1.0` (tags intermediárias `alpha.0` a `alpha.3`) |
| Plataformas | Linux, Windows, macOS |
| Criado em | 2026-12-01 |

---

## 1. Contexto

App desktop do Lockmesh em **Rust + Iced** (ADR-001), um único binário, sem IPC. Toda a lógica de cofre, cripto e sync vem do `vault-engine` do `lockmesh-core`. A interface segue o **mockup v1 aprovado** (estilo limpo e moderno, 3 colunas, temas claro e escuro).

## 2. Objetivo da 0.1.0

Permitir **uso diário** do Lockmesh no computador: criar ou abrir cofres, encontrar e copiar credenciais com rapidez e segurança, editar itens, gerar senhas, importar/exportar `.kdbx` e sincronizar com outros dispositivos por pasta ou WebDAV, resolvendo conflitos.

## 3. Escopo

### Dentro
- Desbloqueio (senha, key file), criação de cofre com exibição única da recovery key, troca de senha.
- Vários cofres abertos com seletor na barra lateral.
- Layout de 3 colunas: barra lateral (cofres, categorias, tags, gerador, conflitos, lixeira, configurações, status de sync) | lista com busca | detalhe.
- CRUD de itens (Login, Nota, Cartão, Identidade, Chave SSH, campos `custom:*`), grupos/pastas, favoritos, tags, lixeira, anexos, histórico.
- Copiar com limpeza automática do clipboard; revelar segredo sob demanda; TOTP com contagem.
- Gerador de senha e frase-senha.
- Auto-lock por inatividade e bloqueio manual.
- Importar e exportar `.kdbx`.
- Configuração de endpoints (pasta e WebDAV), sync manual e periódico, status, modo offline, tela de conflitos.
- Temas claro e escuro (segue o sistema, com opção de forçar), a partir dos tokens v0.

### Fora
- Integração com navegador (decidido: nenhuma na v1).
- S3, SFTP, servidor próprio; KDBX "abrir direto"; passkeys; compartilhamento entre pessoas.
- Auto-type, atalho global do sistema.
- Atualização automática e assinatura de instaladores (avaliar na 0.2.0).

## 4. Histórias e critérios de aceitação

**D1 — Primeiro uso.** Sem cofres, o app oferece "Criar cofre", "Importar .kdbx" e "Conectar a um cofre existente" (D13).
- Criar pede nome, local (pasta) e senha mestra (com indicador de força); a recovery key aparece uma vez, com confirmação de que foi guardada.

**D2 — Desbloquear.** Na tela de desbloqueio escolho o cofre, digito a senha (opcional: key file) e desbloqueio.
- Senha errada mostra mensagem genérica; o campo não é limpo do histórico de digitação do SO além do necessário; após desbloquear, o campo é zerado.
- Desbloqueio não congela a UI (KDF em tarefa assíncrona, com indicador).

**D3 — Navegar e buscar.** Barra lateral filtra por categoria e tag; a busca (`Ctrl/Cmd+K`) filtra por título, usuário e site enquanto digito.
- A lista mostra ícone de inicial colorida, título e subtítulo; nunca exibe segredos.

**D4 — Copiar e revelar.** No detalhe, copio usuário, senha ou código 2FA.
- Após copiar um segredo, um aviso mostra "a área de transferência será limpa em N s" e o clipboard é limpo no tempo configurado (padrão 30 s) e ao bloquear, **se ainda contiver o valor copiado**.
- A senha fica oculta até eu clicar em "revelar"; volta a ocultar ao trocar de item.

**D5 — Editar.** Crio e edito itens com campos por tipo, campos personalizados (protegidos ou não), tags, pasta, favorito e anexos. Mudanças geram histórico visível ("Histórico (N)").

**D6 — Gerador.** Gero senha (tamanho, conjuntos, evitar ambíguos) ou frase-senha, vejo a força e copio ou uso no item em edição.

**D7 — Auto-lock.** O cofre bloqueia após inatividade (padrão 5 min), ao suspender/bloquear a sessão do SO (quando detectável) e manualmente. Ao bloquear, a UI volta ao desbloqueio e nenhum dado do cofre permanece na tela.

**D8 — Vários cofres.** Abro um segundo cofre pelo seletor; cada um tem seu auto-lock, seus endpoints e seu status de sync.

**D9 — Importar/exportar KDBX.** Importo um `.kdbx` para um cofre novo ou existente e vejo o relatório; exporto um snapshot `.kdbx` com aviso de que o arquivo exportado não sincroniza.

**D10 — Endpoints e sync.** Em Configurações → Sync, adiciono endpoints (pasta ou WebDAV), defino prioridade, escopo (LAN/nuvem) e modo (failover/espelho), e testo a conexão.
- Credenciais WebDAV ficam no chaveiro do SO (Secret Service, Keychain, Credential Manager), nunca em arquivo.
- A barra lateral mostra "Sincronizado · <endpoint> · há N min", "Offline · N alterações pendentes" ou erro.

**D11 — Conflitos.** "Conflitos (N)" lista itens em conflito; para cada campo vejo as duas versões (com dispositivo e data) e escolho uma, ou mantenho ambas no histórico.

**D13 — Conectar a cofre existente.** No primeiro uso (ou pelo seletor de cofres), posso conectar a um cofre que já existe numa pasta ou WebDAV: o app confere o cofre, pede a senha e baixa tudo para a réplica local.

**D12 — Tema.** O app segue o tema claro/escuro do sistema; posso forçar um em Configurações.

## 5. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF-01 | Telas: desbloqueio, criação de cofre, cofre (3 colunas), editor, gerador, conflitos, endpoints/sync, importar/exportar, configurações |
| RF-02 | Toda operação de cofre passa pelo `vault-engine`; nenhuma dependência de crates internos do core |
| RF-03 | KDF, I/O, sondagem e sync rodam como tarefas assíncronas; resultado volta como `Message` |
| RF-04 | Busca incremental sobre resumos sem segredo; atalho `Ctrl/Cmd+K` |
| RF-05 | Clipboard: limpeza agendada (configurável) e ao bloquear, só se o conteúdo ainda for o copiado |
| RF-06 | Auto-lock por inatividade (configurável), bloqueio manual e por evento de sessão do SO quando disponível |
| RF-07 | Vários cofres abertos; seletor na barra lateral |
| RF-08 | Perfis e endpoints por dispositivo; credenciais no chaveiro do SO |
| RF-09 | Sync periódico (configurável) + manual; eventos de status refletidos na UI |
| RF-10 | Tela de conflitos com resolução por campo |
| RF-11 | Import/export KDBX com diálogo de arquivo nativo |
| RF-12 | Temas claro/escuro a partir de `vault-tokens` (tokens v0) |

## 6. Requisitos de segurança

| ID | Requisito |
|---|---|
| RS-01 | Segredos revelados ficam em memória o mínimo possível e são zerados ao ocultar, trocar de item ou bloquear |
| RS-02 | Nenhum segredo em log, título de janela, notificação do SO ou mensagem de erro |
| RS-03 | Senha mestra digitada é zerada após o uso; sem "lembrar senha" |
| RS-04 | Credenciais de endpoint apenas no chaveiro do SO |
| RS-05 | Sem telemetria; sem rede fora do sync |
| RS-06 | Sem `unsafe` próprio; dependências novas passam por `cargo audit`/`cargo deny` |
| RS-07 | Arquivos temporários (export) criados com permissões restritas e removidos |

## 7. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-01 | Lista fluida com 5.000 itens (lista virtualizada) |
| RNF-02 | Busca responde em < 50 ms com 5.000 itens |
| RNF-03 | Acessibilidade: contraste AA, navegação completa por teclado, foco visível |
| RNF-04 | Interface em português (pt-BR) na 0.1.0, com textos centralizados para tradução futura |
| RNF-05 | Visual fiel ao mockup v1 e aos tokens v0 |
| RNF-06 | **Cobertura e documentação (regra transversal, igual ao RNF-08 do core).** (a) Cobertura de **linhas** ≥ **90%** medida por `cargo llvm-cov` no CI, no total do crate e **por módulo de primeiro nível** (`app`/`ctx`, cada `screens/<tela>`, `widgets`, `theme`, `platform`, `i18n`, `subs`); exclusões só as listadas em plan.md §6.1, com justificativa. (b) Todo item público **e** privado relevante tem doc no estilo Javadoc (`//!` em crate/módulo, `///` em item, com resumo e seções de argumentos, retornos, erros, panics e segurança quando aplicável). **Verificação automática:** `missing_docs`, `clippy::missing_docs_in_private_items`, `missing_errors_doc`, `missing_panics_doc` em `deny`, `cargo doc` sem warnings e o job de cobertura falham o CI. **Verificação manual (Validador):** relevância e completude das seções |

## 8. Critérios de pronto da 0.1.0

- [ ] F0 (RNF-06): CI com gate de cobertura (≥ 90% no total e por módulo) e de documentação (lints em `deny` + `cargo doc` sem warnings) desde o esqueleto.
- [ ] F2: uso diário possível com cofre local (D1–D8, D12) nos 3 SOs.
- [ ] F3: import/export KDBX pela UI (D9) usando o core `alpha.2`+.
- [ ] F4: endpoints, sync, offline, conexão a cofre existente e conflitos pela UI (D10, D11, D13) usando o core `alpha.3`+.
- [ ] Teste manual guiado: dois desktops sincronizando pela mesma pasta e por WebDAV, com conflito resolvido.
- [ ] Pareceres APROVADO da Segurança (clipboard, auto-lock, segredos na UI, chaveiro) e do Validador.
- [ ] RNF-06 cumprido em cada tarefa entregue (ver "Definição de pronto" em tasks.md).
- [ ] Depende de `lockmesh-core` `v0.1.0`; tag `v0.1.0` do desktop.

## 9. Referências

- `Lockmesh/00 - Documento Principal.md`: Arquitetura dos apps → Desktop; Design system compartilhado; Sincronização e conflitos.
- ADR-001 (Iced MVU), ADR-010 (dependência do core por tag).
- Mockup v1 e tokens v0: https://claude.ai/artifact/1xmeqykLViresvoNAcaScV
- Spec do core: `lockmesh-core/.spec/0.1.0/spec.md`.
