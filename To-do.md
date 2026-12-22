# To-do

Status of the project: alpha, phases 1 and 2 done (0.2.0, on [PyPI](https://pypi.org/project/kiro-swap/)). Items marked **[to measure]** need a test with real accounts before anyone can say how kiro-cli behaves.

## Phase 2: react to exhausted credits

- [x] `kswap auto`: switches by itself when the active account is exhausted or at its limit.
- [x] `kswap threshold`: the credit level that triggers `auto`.
- [x] `kswap run [ACCOUNT] -- ARGS`: run kiro-cli as one account, in that process only (**experimental**).
- [x] `kswap map` / `kswap unmap`: the account `run` uses in a directory (**experimental**).
- [ ] Run a command again on another account when it fails with `UsageLimitReachedError` (today: the script in [Using kswap with other tools](Using-with-other-tools)).
- [ ] **[to measure]** How to resume the interrupted work in kiro-cli after a switch (a session id? `--resume`?).
- [ ] **[to measure]** Does a running `kiro-cli acp` re-read the token after a switch, or does it need a restart?
- [ ] **[to measure]** The experimental points of `run` with real accounts ([list](https://github.com/lacerdaguilherme/kiro-swap#experimental-run-map-and-unmap)).

## Later phases

- [ ] Phase 3: `kswap tui` and `kswap watch`.
- [ ] v2: Kiro IDE support.
- [ ] v3: Kiro Crew support.
- [ ] `export --full` and `import -` (stdin).

## Platforms

- [ ] **Windows port.** Today the code imports `fcntl` and uses `os.geteuid`, `signal.SIGHUP`, `O_NOFOLLOW` and `/proc`. Needs a lock without `fcntl`, no `SIGHUP`, another way to refuse symlinks and to list processes, and the real location of kiro-cli's data on Windows **[to measure]**.
- [ ] **macOS.** Confirm where kiro-cli keeps its data **[to measure]**; find a running kiro-cli without `/proc` (for example with `ps`).
- [ ] Test on WSL.
- [x] Test with Python 3.13 (CI).
- [ ] Test with Python 3.14 and later.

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

- [x] CI on GitHub Actions: tests on every pull request (Linux, Python 3.12 and 3.13).
- [x] Publish to PyPI, so `uv tool install kiro-swap` works.
- [x] Tagged releases (a `v*` tag publishes to PyPI and GitHub).
- [ ] Changelog.
- [ ] Document the `export` file format and the `--json` schema (`schemaVersion: 1`) as a stable contract.
- [ ] Shell completion.
- [ ] Contribution guide and issue templates.

---

# Português

Estado do projeto: alfa, fases 1 e 2 prontas (0.2.0, no [PyPI](https://pypi.org/project/kiro-swap/)). Os itens **[a medir]** precisam de um teste com contas reais antes de dizermos como o kiro-cli se comporta.

## Fase 2: reagir ao crédito esgotado

- [x] `kswap auto`: troca sozinho quando a conta ativa esgota ou chega ao limite.
- [x] `kswap threshold`: o nível de crédito que dispara o `auto`.
- [x] `kswap run [CONTA] -- ARGS`: roda o kiro-cli como uma conta, só naquele processo (**experimental**).
- [x] `kswap map` / `kswap unmap`: a conta que o `run` usa em um diretório (**experimental**).
- [ ] Rodar o comando de novo em outra conta quando ele falha com `UsageLimitReachedError` (hoje: o script de [Usando o kswap com outras ferramentas](Using-with-other-tools)).
- [ ] **[a medir]** Como retomar o trabalho interrompido no kiro-cli depois da troca (id de sessão? `--resume`?).
- [ ] **[a medir]** Um `kiro-cli acp` aberto relê o token depois da troca, ou precisa reiniciar?
- [ ] **[a medir]** Os pontos experimentais do `run` com contas reais ([lista](https://github.com/lacerdaguilherme/kiro-swap/blob/main/README.pt-BR.md#experimental-run-map-e-unmap)).

## Fases seguintes

- [ ] Fase 3: `kswap tui` e `kswap watch`.
- [ ] v2: suporte ao Kiro IDE.
- [ ] v3: suporte ao Kiro Crew.
- [ ] `export --full` e `import -` (stdin).

## Plataformas

- [ ] **Port para Windows.** Hoje o código importa `fcntl` e usa `os.geteuid`, `signal.SIGHUP`, `O_NOFOLLOW` e `/proc`. Precisa de lock sem `fcntl`, sem `SIGHUP`, outra forma de recusar symlink e de listar processos, e do local real dos dados do kiro-cli no Windows **[a medir]**.
- [ ] **macOS.** Confirmar onde o kiro-cli guarda os dados **[a medir]**; achar um kiro-cli em execução sem `/proc` (por exemplo com `ps`).
- [ ] Testar no WSL.
- [x] Testar com Python 3.13 (CI).
- [ ] Testar com Python 3.14 em diante.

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

- [x] CI no GitHub Actions: testes em todo pull request (Linux, Python 3.12 e 3.13).
- [x] Publicar no PyPI, para `uv tool install kiro-swap` funcionar.
- [x] Releases com tag (uma tag `v*` publica no PyPI e no GitHub).
- [ ] Changelog.
- [ ] Documentar o formato do arquivo de `export` e o schema do `--json` (`schemaVersion: 1`) como contrato estável.
- [ ] Autocompletar do shell.
- [ ] Guia de contribuição e templates de issue.
