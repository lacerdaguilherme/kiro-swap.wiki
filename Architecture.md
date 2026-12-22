# Architecture

## What kswap changes, and what it never touches

kiro-cli 3.13.0 keeps everything in one SQLite file, `~/.local/share/kiro-cli/data.sqlite3` (journal mode `delete`). Some rows are the **login**; the rest is machine data (telemetry, history). kswap only ever reads or replaces the login rows, matched by an allowlist of key prefixes (`kirocli:`): the OIDC token and device registration, the social and external-IdP tokens, and the IAM Identity Center start URL, region and profile. Everything else in the database is left as it is.

## The switch, step by step

1. Take a lock (`.lock` in kswap's data directory) so two `kswap` processes cannot interleave.
2. Read the live login rows in one `SELECT`.
3. **Prove who owns the live login.** The owner is the saved account with the same *fingerprint* (the first 16 hex characters of `sha256(client_id)`); logins without a client registration (social, external IdP) are matched by e-mail and start URL, plus a digest of the whole token row, so a login that changes during the call is never mistaken for another one.
4. Write the live login back to its slot, **only if** it is the same kind of login, has every key, and its token is not older than the saved one (no downgrades).
5. In **one** `BEGIN IMMEDIATE` transaction, replace the account rows with the target's, read them back, and commit. Before that, a backup of the database is made with SQLite's backup API (mode 0600).
6. If anything fails, the inverse transaction restores the previous account rows. The database file itself is never copied back over the live one.
7. If the live login has no owner, kswap refuses; with `--force` it parks the login in `kswap unclaimed` first, so nothing is lost.

`kswap login` never touches the live login: it runs `kiro-cli login` with `XDG_DATA_HOME` pointing at a fresh private directory, then captures the account rows from there.

## `run`: one account in one process (experimental)

`kswap run` starts kiro-cli with `XDG_DATA_HOME` pointing at a profile of that account (`profiles/<id>/xdg`), so the live login is not touched. When the child ends, a renewed token is written back to the account's slot. The account that holds the live login runs on the live login, never on a copy, and a lock inherited by kiro-cli makes `switch`, `remove`, `purge` and `auto` refuse an account while a run is using it. Details and open points: [README](https://github.com/lacerdaguilherme/kiro-swap#experimental-run-map-and-unmap).

## Where kswap keeps its data

```
~/.local/share/kiro-swap/        (KSWAP_HOME overrides)
├── sequence.json                account numbers, aliases, priorities, which one is active
├── credentials/<id>.json        one saved login per account (mode 0600)
├── backups/                     copies of the whole kiro-cli database
├── unclaimed/                   logins that no account owned when replaced
├── cache/usage.json             last credit reading per account
├── settings.json                kswap config
├── scratch/                     temporary login profiles (0700)
├── profiles/<id>/               one kiro-cli profile per account used by `run`
├── maps.json                    directory → account, for `run`
└── .lock
```

## Modules (`src/kiro_swap/`)

| Module | Job |
|---|---|
| `cli` | argument parser, validation, exit codes, cswap-style spellings |
| `switcher`, `accounts` | the switch and account management (add, remove, alias, priority, swap, move) |
| `ownership` | who owns a login (fingerprint, e-mail + start URL, token digest) |
| `kirodb` | read and replace the account rows; backups; refuse to write through a symlink |
| `kirocli` | find the real kiro-cli, `whoami`, `/usage`, running PIDs; always runs it in a private directory with a clean environment |
| `autoswitch` | `kswap auto`: check, decide, switch, cooldown |
| `runs`, `pathmap` | `run`, its profiles and locks; `map` and `unmap` |
| `login` | `kswap login` in a temporary profile; cleans up on SIGTERM/SIGHUP |
| `usage`, `strategy` | read `/usage`, cache it; `rotate`, `best`, `next-available` |
| `listing`, `printer`, `json_output` | `list` and `status`, as a table or JSON |
| `store`, `fsutil`, `locking`, `paths`, `models` | the data directory, atomic 0600 writes, the lock, paths, data types |
| `transfer`, `settings`, `maintenance`, `textsafe` | export and import, config, upgrade and purge, terminal-safe text |

## Safety rules

- No secret in any output, log, `repr`, traceback or command line.
- Files 0600, directories 0700, atomic writes that do not follow symlinks.
- Text from outside (an e-mail in `whoami`, an imported file) has control characters stripped before it reaches the terminal.
- Every `kiro-cli` child runs in a private directory (so a stray `.kiro/` in the current folder is not picked up) with a clean environment (no `KIRO_API_KEY`).
- Only absolute `PATH` entries are used to find `kiro-cli`, `uv` and `pipx`.

---

# Arquitetura

## O que o kswap muda e o que nunca toca

O kiro-cli 3.13.0 guarda tudo em um arquivo SQLite, `~/.local/share/kiro-cli/data.sqlite3` (modo de journal `delete`). Algumas linhas são o **login**; o resto é dado da máquina (telemetria, histórico). O kswap só lê ou troca as linhas de login, escolhidas por uma lista de prefixos de chave (`kirocli:`): o token OIDC e o registro do dispositivo, os tokens social e external-IdP, e a URL de início, a região e o perfil do IAM Identity Center. O resto do banco fica como está.

## A troca, passo a passo

1. Pega um lock (`.lock` no diretório do kswap), para dois `kswap` não se misturarem.
2. Lê as linhas do login vivo em um único `SELECT`.
3. **Prova quem é o dono do login vivo.** O dono é a conta salva com a mesma *impressão digital* (os 16 primeiros caracteres hexa de `sha256(client_id)`); logins sem registro de cliente (social, external IdP) casam por e-mail e URL de início, mais um resumo da linha de token inteira, então um login que muda durante a chamada nunca é confundido com outro.
4. Grava o login vivo de volta no slot dele, **só se** for do mesmo tipo, tiver todas as chaves e o token não for mais velho que o salvo (sem downgrade).
5. Em **uma** transação `BEGIN IMMEDIATE`, troca as linhas de conta pelas do alvo, relê e confirma. Antes disso, faz um backup do banco pela API de backup do SQLite (modo 0600).
6. Se algo falha, a transação inversa restaura as linhas de conta anteriores. O arquivo do banco nunca é copiado de volta por cima do vivo.
7. Se o login vivo não tem dono, o kswap recusa; com `--force` ele guarda o login em `kswap unclaimed` antes, então nada se perde.

O `kswap login` nunca toca o login vivo: ele roda `kiro-cli login` com `XDG_DATA_HOME` apontando para um diretório privado novo e captura as linhas de conta de lá.

## `run`: uma conta em um processo (experimental)

O `kswap run` inicia o kiro-cli com `XDG_DATA_HOME` apontando para um perfil daquela conta (`profiles/<id>/xdg`), então o login vivo não é tocado. Quando o processo termina, um token renovado volta para o slot da conta. A conta que detém o login vivo roda no login vivo, nunca em cópia, e um lock herdado pelo kiro-cli faz `switch`, `remove`, `purge` e `auto` recusarem a conta enquanto um run a usa. Detalhes e pontos em aberto: [README](https://github.com/lacerdaguilherme/kiro-swap/blob/main/README.pt-BR.md#experimental-run-map-e-unmap).

## Módulos e regras de segurança

A tabela de módulos e as regras de segurança acima valem igualmente aqui: um módulo por assunto em `src/kiro_swap/`; nenhum segredo em saída, log, `repr`, traceback ou linha de comando; arquivos 0600 e diretórios 0700 com escrita atômica que não segue symlink; texto externo sem caracteres de controle antes de chegar ao terminal; todo processo `kiro-cli` roda em um diretório privado com ambiente limpo (sem `KIRO_API_KEY`); só entradas absolutas do `PATH` para achar `kiro-cli`, `uv` e `pipx`.
