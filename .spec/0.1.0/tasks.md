# lockmesh-desktop 0.1.0 — Tarefas

> Requisitos em [spec.md](spec.md); desenho em [plan.md](plan.md).
> Executadas via `/orquestrador`. **Validador** revisa toda tarefa; **Seg** = passa também pela Segurança. `[P]` = pode rodar em paralelo.
> Formato: `- [ ] ID · descrição — agente · depende de · gate`. Dependências `C-xxx` são do `lockmesh-core`.
>
> **Definição de pronto (RNF-06, vale para toda tarefa com código, em qualquer gate):** a tarefa só recebe **APROVADO** se, no escopo tocado, (1) cada módulo de primeiro nível alterado tem cobertura de linhas **≥ 90%** (e o total do crate continua ≥ 90%), nos 3 SOs, com exclusões apenas as de plan.md §6.1; e (2) todo item público e privado relevante criado ou alterado tem doc no estilo Javadoc (plan.md §6.2), com lints de doc e `cargo doc -D warnings` verdes. Antes de D-008 existir no CI, a tarefa anexa ao relatório a saída de `cargo llvm-cov` e de `cargo clippy`/`cargo doc` rodados localmente. Tarefas só de documento ou de decisão não têm gate de cobertura. Os testes que levam aos 90% entram **na própria tarefa de implementação**; as tarefas de teste já previstas (D-01B, D-034) são complementares (cenários cruzados e integração).

## M0 — Esqueleto (F0), com core `v0.1.0-alpha.0`

- [ ] D-001 · Esqueleto do crate binário, `rust-toolchain.toml`, `.gitignore` (incluindo `.cargo/config.toml`), README com o fluxo de `[patch]` local — `rust-desktop` · C-00A · Validador
- [ ] D-002 · Confirmar versão e API do Iced (`Task`, `Subscription`) e fixar no `Cargo.toml`; registrar na ADR-001 — `rust-desktop` · — · Validador
- [ ] D-003 [P] · CI: fmt, clippy, test (3 SOs), audit, deny — `rust-desktop` · D-001 · Seg
- [ ] D-004 [P] · Escolher conjunto de ícones SVG e verificar licenças (ícones, Inter, JetBrains Mono) — `design` · — · Validador
- [ ] D-005 · `theme/` a partir de `vault-tokens` (claro/escuro, seguir o SO, forçar) — `rust-desktop` · D-001, D-002 · Validador
- [ ] D-006 · Shell de 3 colunas com dados falsos, fiel ao mockup v1 — `rust-desktop` · D-005 · Validador
- [ ] D-007 [P] · `widgets/`: campo de senha, item de lista, chip, selo de conflito, banner, toast, lista virtualizada — `rust-desktop` · D-005 · Validador
- [ ] D-008 · CI de cobertura e docs (RNF-06): `cargo-llvm-cov` em versão fixa (`--locked`) + `llvm-tools-preview`; job `coverage` nos 3 SOs com `--fail-under-lines 90` e script por módulo; job `docs` (`cargo doc -D warnings`); lints `missing_docs`, `clippy::missing_docs_in_private_items`, `missing_errors_doc`, `missing_panics_doc` em `deny` — `rust-desktop` · D-003 · Seg

## M1 — Desktop MVP (F2), com core `v0.1.0-alpha.1`

- [ ] D-010 · Raiz de composição (`main.rs`) criando o `Engine`; `ctx` com vários handles — `rust-desktop` · C-03A, D-006 · Seg
- [ ] D-011 · Onboarding: criar cofre (força da senha, recovery key exibida uma vez) e entrada para importar — `rust-desktop` · D-010 · **Seg**
- [ ] D-012 · Desbloqueio (senha, key file, seletor de cofre), KDF assíncrono, zerar buffer — `rust-desktop` · D-010 · **Seg**
- [ ] D-013 · Tela do cofre: sidebar (categorias, tags, contadores), lista, busca `Ctrl/Cmd+K`, detalhe sem segredos — `rust-desktop` · D-012 · Seg
- [ ] D-014 · `platform/clipboard.rs`: copiar sensível + limpeza agendada condicional + limpar ao bloquear; toast — `rust-desktop` · D-013 · **Seg**
- [ ] D-015 · Revelar segredo sob demanda e ocultar/zerar ao trocar de item; TOTP com contagem — `rust-desktop` · D-013 · **Seg**
- [ ] D-016 · Editor: tipos de item, campos custom (protegidos), tags, pasta, favorito, anexos, histórico, lixeira/restaurar/excluir — `rust-desktop` · D-013 · Seg
- [ ] D-017 [P] · Gerador (senha/frase, força, copiar, usar no editor) — `rust-desktop` · D-013 · Seg
- [ ] D-018 · Auto-lock: inatividade, `platform/session.rs`, bloqueio manual; descartar estado de telas — `rust-desktop` · D-012 · **Seg**
- [ ] D-019 · Vários cofres: seletor na sidebar, abrir segundo cofre, auto-lock independente — `rust-desktop` · D-013 · Seg
- [ ] D-01A [P] · Configurações: tema, tempo de auto-lock, tempo do clipboard, trocar senha — `rust-desktop` · D-018 · Seg
- [ ] D-01B [P] · Testes de `update()` das telas, clipboard e auto-lock — `testador-rust` · D-014, D-018 · Validador

## M2 — KDBX (F3), com core `v0.1.0-alpha.2`

- [ ] D-020 · Importar `.kdbx` (diálogo nativo, senha/key file do arquivo, relatório) para cofre novo ou existente — `rust-desktop` · C-04A · Seg
- [ ] D-021 · Exportar `.kdbx` com aviso "o arquivo exportado não sincroniza"; temporários com permissão restrita — `rust-desktop` · C-04A · **Seg**

## M3 — Sync (F4), com core `v0.1.0-alpha.3`

- [ ] D-030 · `platform/keyring.rs`: credenciais de endpoint no chaveiro do SO — `rust-desktop` · C-05A · **Seg**
- [ ] D-031 · Tela de endpoints: adicionar pasta/WebDAV, prioridade, escopo, modo, testar conexão — `rust-desktop` · D-030 · Seg
- [ ] D-032 · Status de sync na sidebar (sincronizado/offline/pendentes/erro), sync periódico e manual, aviso de relógio adiantado — `rust-desktop` · D-031 · Seg
- [ ] D-033 · Tela de conflitos: comparar versões por campo e resolver — `rust-desktop` · D-032 · Seg
- [ ] D-036 · "Conectar a cofre existente" no onboarding e no seletor de cofres (usa `vault_join`) — `rust-desktop` · D-031, C-059 · **Seg**
- [ ] D-034 [P] · Testes de integração com pasta temporária e WebDAV de teste — `testador-rust` · D-033, D-036 · Validador
- [ ] D-035 · Aceite manual: dois desktops (pasta e WebDAV), offline, conflito resolvido. O `validador` escreve o roteiro; **o usuário executa** e registra o resultado — usuário · D-034 · usuário

## Release 0.1.0

- [ ] D-090 · Atualizar para core `v0.1.0` e rodar toda a suíte — `rust-desktop` · C-093 · Validador
- [ ] D-091 · Revisão de segurança: segredos na UI, clipboard, auto-lock, chaveiro, temporários — `seguranca` · D-090 · **Seg**
- [ ] D-092 · Empacotamento: AppImage/.deb, Windows, .dmg — `rust-desktop` · D-091 · Validador
- [ ] D-093 · README, CHANGELOG, vault (Roadmap F2) — `documentador` · D-092 · Validador
- [ ] D-094 · Tag `v0.1.0` (com OK do usuário) — orquestrador · D-093 · usuário
