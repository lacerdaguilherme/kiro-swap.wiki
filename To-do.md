# To-do

Status of the project: alpha, phase 1 done. Items marked **[to measure]** need a test with real accounts before anyone can say how kiro-cli behaves.

## Phase 2: react to exhausted credits

- [ ] `kswap run -- COMMAND`: run a command, detect `UsageLimitReachedError` (exit code 1 on kiro-cli 3.13.0), switch to the best account and run it again.
- [ ] `kswap auto`: switch by itself when the active account is exhausted or below a threshold.
- [ ] `kswap threshold`: set the credit level that triggers `auto`.
- [ ] `kswap map` / `kswap unmap`: parity with cswap (to be specified against cswap's behavior).
- [ ] **[to measure]** How to resume the interrupted work in kiro-cli after a switch (a session id? `--resume`?). Needed for `run` to continue instead of restart.
- [ ] **[to measure]** Does a running `kiro-cli acp` re-read the token after a switch, or does it need a restart?

## Later phases

- [ ] Phase 3: `kswap tui` and `kswap watch`.
- [ ] v2: Kiro IDE support.
- [ ] v3: Kiro Crew support.
- [ ] `export --full` and `import -` (stdin).

## Platforms

- [ ] **Windows port.** Today the code imports `fcntl` and uses `os.geteuid`, `signal.SIGHUP`, `O_NOFOLLOW` and `/proc`. Needs a lock without `fcntl`, no `SIGHUP`, another way to refuse symlinks and to list processes, and the real location of kiro-cli's data on Windows **[to measure]**.
- [ ] **macOS.** Confirm where kiro-cli keeps its data **[to measure]**; find a running kiro-cli without `/proc` (for example with `ps`).
- [ ] Test on WSL.
- [ ] Test with Python 3.13 and later.

## Accounts and logins

- [ ] **[to measure]** Google, GitHub and external-IdP logins (no client fingerprint): ownership proof is weaker today and these were never tested.
- [ ] **[to measure]** Credits of an account that is not active: today they only refresh while the account is active. Is there a way to read them without switching?
- [ ] **[to measure]** Does kiro-cli rotate refresh tokens (single use)?

## Security and data

- [ ] Encrypt saved logins and backups (OS keyring or a passphrase). Today they are plain text with mode 0600/0700.
- [ ] `backups/` copies the whole kiro-cli database (tokens and chat history) and keeps at least 5. Offer an option to keep fewer, expire them, or back up only the account rows.
- [ ] A power loss between saving a slot and saving `sequence.json`, when the login fingerprint changes, leaves them disagreeing (no data is lost; the error names the repair). Consider a two-step protocol.
- [ ] `import --force` with more than 5 accounts prunes the oldest copies in `unclaimed`. It now says so; decide whether it should refuse instead.
- [ ] `purge --yes` on a `KSWAP_HOME` shared by several users.

## Project

- [ ] CI on GitHub Actions: tests on every pull request (Linux, Python 3.12 and 3.13).
- [ ] Publish to PyPI, so `uv tool install kiro-swap` works.
- [ ] Changelog and tagged releases.
- [ ] Document the `export` file format and the `--json` schema (`schemaVersion: 1`) as a stable contract.
- [ ] Shell completion.
- [ ] Contribution guide and issue templates.

---

# Português

Estado do projeto: alfa, fase 1 pronta. Os itens **[a medir]** precisam de um teste com contas reais antes de dizermos como o kiro-cli se comporta.

## Fase 2: reagir ao crédito esgotado

- [ ] `kswap run -- COMANDO`: roda o comando, detecta `UsageLimitReachedError` (código de saída 1 no kiro-cli 3.13.0), troca para a melhor conta e roda de novo.
- [ ] `kswap auto`: troca sozinho quando a conta ativa esgota ou fica abaixo de um limite.
- [ ] `kswap threshold`: define o nível de crédito que dispara o `auto`.
- [ ] `kswap map` / `kswap unmap`: paridade com o cswap (a especificar em cima do comportamento dele).
- [ ] **[a medir]** Como retomar o trabalho interrompido no kiro-cli depois da troca (id de sessão? `--resume`?). O `run` precisa disso para continuar em vez de recomeçar.
- [ ] **[a medir]** Um `kiro-cli acp` aberto relê o token depois da troca, ou precisa reiniciar?

## Fases seguintes

- [ ] Fase 3: `kswap tui` e `kswap watch`.
- [ ] v2: suporte ao Kiro IDE.
- [ ] v3: suporte ao Kiro Crew.
- [ ] `export --full` e `import -` (stdin).

## Plataformas

- [ ] **Port para Windows.** Hoje o código importa `fcntl` e usa `os.geteuid`, `signal.SIGHUP`, `O_NOFOLLOW` e `/proc`. Precisa de lock sem `fcntl`, sem `SIGHUP`, outra forma de recusar symlink e de listar processos, e do local real dos dados do kiro-cli no Windows **[a medir]**.
- [ ] **macOS.** Confirmar onde o kiro-cli guarda os dados **[a medir]**; achar um kiro-cli em execução sem `/proc` (por exemplo com `ps`).
- [ ] Testar no WSL.
- [ ] Testar com Python 3.13 em diante.

## Contas e logins

- [ ] **[a medir]** Logins Google, GitHub e external-IdP (sem impressão digital do cliente): a prova de dono é mais fraca hoje e eles nunca foram testados.
- [ ] **[a medir]** Crédito de uma conta que não está ativa: hoje só atualiza enquanto ela está ativa. Existe jeito de ler sem trocar?
- [ ] **[a medir]** O kiro-cli rotaciona o refresh token (uso único)?

## Segurança e dados

- [ ] Cifrar os logins salvos e os backups (keyring do sistema ou senha). Hoje ficam em texto puro com modo 0600/0700.
- [ ] `backups/` copia o banco inteiro do kiro-cli (tokens e histórico de conversa) e guarda no mínimo 5. Oferecer opção de guardar menos, expirar, ou copiar só as linhas de conta.
- [ ] Uma queda de energia entre salvar o slot e salvar o `sequence.json`, quando a impressão digital do login muda, deixa os dois em desacordo (nada se perde; o erro nomeia o reparo). Avaliar um protocolo em dois passos.
- [ ] `import --force` com mais de 5 contas poda as cópias mais antigas de `unclaimed`. Agora avisa; decidir se deveria recusar.
- [ ] `purge --yes` em um `KSWAP_HOME` compartilhado por vários usuários.

## Projeto

- [ ] CI no GitHub Actions: testes em todo pull request (Linux, Python 3.12 e 3.13).
- [ ] Publicar no PyPI, para `uv tool install kiro-swap` funcionar.
- [ ] Changelog e releases com tag.
- [ ] Documentar o formato do arquivo de `export` e o schema do `--json` (`schemaVersion: 1`) como contrato estável.
- [ ] Autocompletar do shell.
- [ ] Guia de contribuição e templates de issue.
