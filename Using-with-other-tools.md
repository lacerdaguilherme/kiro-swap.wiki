# Using kswap with other tools

## Scripts and agents (Claude Code, Claude Desktop, CI)

`list`, `status`, `switch` and `auto` accept `--json`. The output has `schemaVersion: 1`.

```bash
kswap list --json                       # accounts, usage, which one is active
kswap switch --strategy best --json     # {"switched": true, "from": {...}, "to": {...}, "reason": "switched", ...}
```

A switch that does nothing is not an error: exit code `0`, `"switched": false` and a `reason`: `already-active`, `only-one-account`, `no-valid-target`, `candidates-exhausted` or `unmanaged-account`. Errors exit with `1` (bad usage `2`) and, with `--json`, print `{"schemaVersion":1,"error":{"type":"...","message":"..."}}`.

`list --json` gives each account `usage.used`, `limit`, `percent`, `remaining` and `exhausted`. `used` is credits **spent** (`10000 / 10000` means exhausted). Credits of an account that is not active are the last reading (`usageStatus: "stale"`).

## When the credits run out

Measured on kiro-cli 3.13.0 with real accounts:

| Account | `kiro-cli chat --no-interactive` |
|---|---|
| exhausted | exit code `1`; stderr: `Error: You've reached your monthly usage limit. ... (code -32000): {"errorType":"UsageLimitReachedError", ...}` |
| with credit | exit code `0` |

To switch before or when the active account runs out, keep `kswap auto` running in a terminal (or call `kswap auto --once` before a job):

```bash
kswap auto                                 # check every 60 s, switch at the limit (default 99% used)
kswap config set autoswitch.threshold 95   # change the default limit
```

`auto` does not repeat a command that already failed. For that, a wrapper like this works. It runs the prompt, and if the account is exhausted it switches to the account with the most credits and runs the **same prompt again** from the start (continuing the interrupted work is not measured yet):

```bash
#!/usr/bin/env bash
# Run `kiro-cli chat --no-interactive ARGS...`. If the account is out of credits,
# switch to the account with the most credits left and run the same prompt once more.
set -u
out=$(kiro-cli chat --no-interactive "$@" 2>&1); rc=$?
if [ "$rc" -ne 0 ] && grep -q UsageLimitReachedError <<<"$out"; then
  switched=$(kswap switch --strategy best --json | python3 -c 'import sys, json; print(json.load(sys.stdin).get("switched"))')
  if [ "$switched" = "True" ]; then
    exec kiro-cli chat --no-interactive "$@"
  fi
fi
printf '%s\n' "$out"
exit "$rc"
```

Save it as `kiro-with-fallback.sh`, make it executable, and call it like `./kiro-with-fallback.sh "your prompt"`. It prints the output only when the command ends (no streaming). It was tested end to end with an exhausted account active.

## One account per terminal or project (experimental)

```bash
kswap run 2 -- chat                  # kiro-cli as account 2, in this process only
kswap map 2 ~/work/project           # `kswap run -- chat` there uses account 2
```

The global login does not change. See [what is not proven yet](https://github.com/lacerdaguilherme/kiro-swap#experimental-run-map-and-unmap).

## Which account is active?

```bash
kswap status --json     # active.number, active.email, active.usage
```

If the live login belongs to no saved account, `status` says `managed: false` and `switch` refuses (or, with `--force`, parks the live login in `kswap unclaimed` first). Run `kswap add` to save it.

## Two accounts on one machine, one browser

`kswap login` opens a browser (or, with `--use-device-flow`, shows a URL and a code). AWS reuses the session that is already open, so a second login may come back as the first user. Open the URL in a private window or another browser profile, and sign in as the other user.

---

# Português

## Scripts e agentes (Claude Code, Claude Desktop, CI)

`list`, `status`, `switch` e `auto` aceitam `--json`. A saída tem `schemaVersion: 1`.

```bash
kswap list --json                       # contas, uso, qual está ativa
kswap switch --strategy best --json     # {"switched": true, "from": {...}, "to": {...}, "reason": "switched", ...}
```

Uma troca que não faz nada não é erro: código `0`, `"switched": false` e um `reason`: `already-active`, `only-one-account`, `no-valid-target`, `candidates-exhausted` ou `unmanaged-account`. Erros saem com `1` (uso inválido `2`) e, com `--json`, imprimem `{"schemaVersion":1,"error":{"type":"...","message":"..."}}`.

O `list --json` traz em cada conta `usage.used`, `limit`, `percent`, `remaining` e `exhausted`. `used` é crédito **gasto** (`10000 / 10000` quer dizer esgotada). O crédito de uma conta que não está ativa é a última leitura (`usageStatus: "stale"`).

## Quando o crédito acaba

Medido no kiro-cli 3.13.0 com contas reais:

| Conta | `kiro-cli chat --no-interactive` |
|---|---|
| esgotada | código de saída `1`; stderr: `Error: You've reached your monthly usage limit. ... (code -32000): {"errorType":"UsageLimitReachedError", ...}` |
| com crédito | código de saída `0` |

Para trocar antes ou quando a conta ativa esgotar, deixe o `kswap auto` rodando num terminal (ou chame `kswap auto --once` antes de um job):

```bash
kswap auto                                 # checa a cada 60 s e troca no limite (padrão 99% usado)
kswap config set autoswitch.threshold 95   # muda o limite padrão
```

O `auto` não repete um comando que já falhou. Para isso, o script da seção em inglês funciona: ele roda o prompt e, se a conta estiver esgotada, troca para a conta com mais crédito e roda o **mesmo prompt de novo**, do começo (continuar o trabalho interrompido ainda não foi medido). Ele só imprime a saída quando o comando termina (sem streaming) e foi testado de ponta a ponta com uma conta esgotada ativa.

## Uma conta por terminal ou projeto (experimental)

```bash
kswap run 2 -- chat                  # kiro-cli como a conta 2, só neste processo
kswap map 2 ~/work/project           # ali, `kswap run -- chat` usa a conta 2
```

O login global não muda. Veja [o que ainda não foi provado](https://github.com/lacerdaguilherme/kiro-swap/blob/main/README.pt-BR.md#experimental-run-map-e-unmap).

## Qual conta está ativa?

```bash
kswap status --json     # active.number, active.email, active.usage
```

Se o login vivo não pertence a nenhuma conta salva, o `status` mostra `managed: false` e o `switch` recusa (ou, com `--force`, guarda o login vivo em `kswap unclaimed` antes). Rode `kswap add` para salvá-lo.

## Duas contas na mesma máquina e no mesmo navegador

O `kswap login` abre o navegador (ou, com `--use-device-flow`, mostra uma URL e um código). A AWS reaproveita a sessão que já está aberta, então o segundo login pode voltar como o primeiro usuário. Abra a URL em uma janela anônima ou outro perfil do navegador e entre com o outro usuário.
