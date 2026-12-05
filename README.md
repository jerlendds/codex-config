# ~/.codex/


## ~/.codex/config.toml

The codex `status_line` was taken [from here](https://github.com/matcluck/codex-statusline/blob/main/recommended-config.toml), thank you @matcluck !

## ~/.codex/herdr.config.toml

Used for my https://herdr.dev setup, if you want to mirror this on your system add the following to your `~/.bashrc`:

```bash
if [[ -n ${HC_TERMINAL_ID:-} ]]; then
  alias codex='codex --profile herdr'
fi
```

