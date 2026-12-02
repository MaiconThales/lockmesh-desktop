# lockmesh-desktop 0.1.0 — Plano técnico

> **Como.** Requisitos em [spec.md](spec.md); tarefas em [tasks.md](tasks.md).

## 1. Estrutura

```text
lockmesh-desktop/
├─ Cargo.toml                  # vault-engine + vault-tokens por git, fixados por tag do core
├─ rust-toolchain.toml
├─ deny.toml
├─ .cargo/config.toml          # NÃO commitado: [patch] → ../lockmesh-core (ADR-010)
├─ src/
│  ├─ main.rs                  # raiz de composição: cria Engine com adapters, chaveiro, clipboard
│  ├─ app.rs                   # App { screen, ctx }; Message raiz; roteamento entre telas
│  ├─ ctx.rs                   # cofres abertos (handles), tema, preferências
│  ├─ screens/
│  │  ├─ onboarding/           # primeiro uso: criar cofre / importar
│  │  ├─ unlock/
│  │  ├─ vault/                # 3 colunas: sidebar, lista, detalhe
│  │  ├─ editor/
│  │  ├─ generator/
│  │  ├─ conflicts/
│  │  ├─ endpoints/            # perfis, endpoints, teste de conexão, status
│  │  ├─ import_export/
│  │  └─ settings/             # tema, auto-lock, clipboard, intervalo de sync
│  ├─ widgets/                 # campo de senha, item de lista, chip, selo de conflito, banner, toast
│  ├─ theme/                   # Theme do Iced a partir de vault-tokens (claro/escuro)
│  ├─ platform/
│  │  ├─ clipboard.rs          # copiar + limpeza agendada condicional
│  │  ├─ keyring.rs            # credenciais de endpoint no chaveiro do SO
│  │  ├─ session.rs            # eventos de bloqueio/suspensão do SO (melhor esforço)
│  │  └─ dialogs.rs            # diálogos nativos de arquivo
│  ├─ i18n/pt_br.rs            # textos centralizados
│  └─ subs.rs                  # subscriptions: inatividade, timer do clipboard, sync periódico, eventos do engine
└─ tests/
```

Cada tela: `mod.rs` com `State`, `Message`, `update()`, `view()` (MVU modular, ADR-001).

## 2. Dependências e versões

| Função | Crate | Observação |
|---|---|---|
| UI | `iced` | ⚠️ **versão a confirmar e fixar** (API de `Task`/`Subscription` muda entre versões) — tarefa D-002 |
| Core | `vault-engine`, `vault-tokens` | git, `tag = "v0.1.0-alpha.N"` |
| Clipboard | `arboard` (ou equivalente) | limpeza condicional; avaliar suporte Wayland |
| Chaveiro | `keyring` | Secret Service / Keychain / Credential Manager |
| Diálogos | `rfd` | diálogo nativo de arquivo |
| Async | runtime do Iced + `tokio` via core | — |

Toda dependência nova passa pela Segurança (`cargo audit`, `cargo deny`).

## 3. Fluxos principais

- **Desbloqueio:** `unlock::Message::Submit` → `Task` assíncrona `engine.vault_open` → `VaultOpened(handle)` ou `Error(VaultError)`; buffer da senha zerado em ambos os casos.
- **Copiar segredo:** `engine.field_reveal` → `clipboard.copy_sensitive(bytes, ttl)` → toast; timer em `subs.rs` compara e limpa; zera os bytes locais.
- **Auto-lock:** subscription de inatividade (eventos de teclado/mouse) + `session.rs`; ao disparar: `engine.vault_lock(h)` para cada handle, limpar clipboard se for nosso, descartar estados de tela com dados.
- **Sync:** subscription de eventos do engine (`SyncStatus`, `Conflict`, `ClockSkew`, `Locked`) → atualiza sidebar/banners; timer periódico chama `sync_now`.
- **Endpoints:** formulário → credenciais para `keyring` → `profile_upsert` no engine com referência à credencial; "Testar conexão" usa a sondagem do core.

## 4. Interface (mockup v1)

- Tokens via `vault-tokens`: cores claro/escuro, raios (8/10–12/14–16/18), espaçamento múltiplo de 4, Inter na UI e JetBrains Mono em senhas (fontes embutidas no binário, licenças OFL verificadas).
- Ícones: um único conjunto SVG open-source, traço de 2 px (licença a confirmar — tarefa D-004).
- Ícone de item: inicial em quadrado colorido (cor derivada do ID); **não** buscar favicons na internet.
- Lista virtualizada para RNF-01.

## 5. Marcos

| Marco | Depende do core | Entrega |
|---|---|---|
| M0 | `alpha.0` | esqueleto, CI, tema a partir dos tokens, shell de 3 colunas com dados falsos |
| M1 — F2 | `alpha.1` | desbloqueio, criação, vault, editor, gerador, clipboard, auto-lock, vários cofres |
| M2 — F3 | `alpha.2` | importar/exportar KDBX |
| M3 — F4 | `alpha.3` | endpoints, sync, offline, conflitos |
| Release | `v0.1.0` | gates + pacotes por SO |

## 6. Testes e CI

- Unitários dos `update()` de cada tela (MVU é testável sem renderizar).
- Testes de integração com `vault-engine` real sobre cofre temporário.
- Teste de clipboard: limpa após TTL; não limpa se o usuário copiou outra coisa.
- Teste de auto-lock: estado de telas descartado; handles bloqueados.
- CI: fmt, clippy `-D warnings`, test em Linux/Windows/macOS, audit, deny; build de release por SO.
- Roteiro manual de aceite (dois desktops, pasta + WebDAV, conflito).
- CI (RNF-06): job `coverage` e job `docs` (§6.1 e §6.2); os lints de doc rodam no job `clippy`.

### 6.1 Cobertura (RNF-06)

- **Ferramenta:** `cargo-llvm-cov` + componente `llvm-tools-preview` (no `rust-toolchain.toml`), instalado com `cargo install --locked` em **versão fixa** (mesma do core). Ferramenta nova de CI: passa pela Segurança na D-008.
- **Total:** `cargo llvm-cov --all-features --locked --ignore-filename-regex '<exclusões>' --fail-under-lines 90`.
- **Por módulo:** `--fail-under-lines` só olha o total; o CI gera `cargo llvm-cov report --json --summary-only` e um script (`scripts/check-coverage.sh`, `bash` + `jq` do runner, sem dependência nova) agrupa os arquivos por módulo de primeiro nível (`src/app.rs`+`src/ctx.rs`, cada `src/screens/<tela>/`, `src/widgets/`, `src/theme/`, `src/platform/`, `src/i18n/`, `src/subs.rs`) e falha se algum ficar < 90%. Módulo sem linhas instrumentáveis = "n/a".
- **Nos 3 SOs:** o job de cobertura roda em Linux, Windows e macOS, porque o código com `#[cfg(target_os = ...)]` de `platform/` só é instrumentado no SO correspondente; o gate vale em cada um.
- **Como chegar a 90% numa UI Iced:** `update()` é puro e testável (MVU); `view()` é chamado nos testes para construir o `Element` (sem renderizar) nos dois temas e nos estados relevantes; `platform/*` fica atrás de traits (`Clipboard`, `Keyring`, `SessionEvents`, `Dialogs`) com fakes nos testes, deixando o adapter real o mais fino possível. Se um adapter real não puder ser coberto no CI (ex.: clipboard sem display), a saída é teste com servidor/display virtual no runner ou uma **ADR** para nova exclusão, nunca exclusão silenciosa.
- **Exclusões permitidas** (lista fechada):

  | Caminho | Justificativa |
  |---|---|
  | `src/main.rs` **somente se trivial** | "Trivial" = `fn main` que só chama uma função coberta por testes e devolve o resultado, sem outra lógica. Se a raiz de composição (criar `Engine`, adapters, chaveiro, clipboard) ficar em `main.rs`, como prevê a D-010, o arquivo **não** é trivial e **conta** na cobertura; a alternativa é extraí-la para um módulo coberto e deixar `main.rs` trivial. A escolha é feita na D-010. Exclusão pelo nome do arquivo (`--ignore-filename-regex`); se `#[coverage(off)]` estiver estável na toolchain fixada, pode ser usado só em `fn main` (confirmar na D-008). |

  `vault-tokens` e `vault-engine` são dependências externas (core) e não entram na medição do desktop. Como o `cargo-llvm-cov` trata módulos `#[cfg(test)]` embutidos em `src/` (se entram ou não na conta) é confirmado na D-008 e registrado aqui; `tests/` não é código de produção.

### 6.2 Documentação (RNF-06)

Mesma regra e mesmos lints do core (`lockmesh-core/.spec/0.1.0/plan.md` §5.2):
```toml
[lints.rust]
missing_docs = "deny"

[lints.rustdoc]
broken_intra_doc_links = "deny"
private_intra_doc_links = "deny"

[lints.clippy]
all = { level = "warn", priority = -1 }
missing_docs_in_private_items = "deny"
missing_errors_doc = "deny"
missing_panics_doc = "deny"
```
- `//!` em cada módulo (cada tela: o que mostra, `State`, `Message`, transições); `///` em `State`, cada variante de `Message`, `update()`, `view()`, widgets e adapters, com `# Errors`, `# Panics` (títulos literais exigidos pelo clippy, ver pendência no core) e `# Segurança` onde houver segredo (clipboard, revelar, desbloqueio).
- Módulos de teste: `//!` obrigatório; funções de teste isentas de `///` via `allow` no módulo de teste.
- CI: `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --document-private-items --all-features --locked`.
- Como o projeto nasce com os lints em `deny` (D-008 entra no M0), não há retrofit: todo código já nasce documentado.

## 7. Empacotamento (0.1.0)

- Linux: AppImage e `.deb` (Flatpak avaliado depois).
- Windows: instalador MSI ou portátil.
- macOS: `.dmg` (assinatura/notarização fica para 0.2.0).

## 8. Riscos

| Risco | Mitigação |
|---|---|
| Mudança de API do Iced | versão fixada; atualização só com tarefa própria |
| Clipboard no Wayland / gerenciadores de histórico | documentar limitação; marcar conteúdo sensível quando a plataforma permitir |
| Detecção de bloqueio de sessão varia por SO | melhor esforço + inatividade como garantia |
| Widgets sob medida (campo de senha, lista virtual) | componentes isolados em `widgets/` com testes |

## 9. Decisões pendentes

| Pendência | Bloqueia | Tarefa |
|---|---|---|
| Versão e API do Iced | M0 | D-002 |
| Licença (ADR-009) | M0 | C-002 (core) |
| Conjunto de ícones e licença | M1 | D-004 |
| Títulos `# Errors`/`# Panics` em inglês (exigidos pelo clippy) vs. tudo em português | M0 | C-00C (core) / usuário |
