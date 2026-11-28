# lvim-fuzzy-zsh

The completion menu of zsh, in **lfz** ([lvim-fuzzy-cli](../lvim-fuzzy-cli)).

zsh's own completion system finds what can be typed — paths, commands, options, sub-commands, hosts, git branches, anything a completion function
offers, each with its description. This plugin shows all of it in lfz instead of zsh's menu: `Tab` completes as usual until the word is ambiguous,
then lfz opens with every candidate and what it is for, and the one you choose goes into the line.

```
❯ git <Tab>
  type to search…
  add       -- add file contents to the index
  bisect    -- find by binary search the change that introduced a bug
  branch    -- list, create, or delete branches
  ...
```

The look is lfz's `--minimal`: the prompt and the list, no title, counter, preview or footer.

## Install

Needs `lfz` (`lvim-fuzzy-cli`, `scripts/install.sh`) and zsh with `compinit`. In `~/.zshrc`, **after** `compinit` and before the plugins that wrap
widgets (zsh-autosuggestions, zsh-syntax-highlighting):

```zsh
source /path/to/lvim-fuzzy-zsh/lvim-fuzzy-zsh.plugin.zsh
# or with zinit:  zinit light lvim-tech/lvim-fuzzy-zsh
```

It replaces `fzf-tab`: do not load both.

## Use

| key | |
|---|---|
| `Tab` | complete; when there is a choice and nothing more is common, lfz opens |
| type | filter (lfz's own matching) |
| `Enter` | choose the word under the cursor and close: it goes into the line the way zsh would have put it (quoted, with the `/` of a directory, with a space after a command) |
| `Tab` | on a directory: go into it — the line gets it and the finder opens again on what is inside (directories, and files where the command takes them), until there is nothing more to choose; on anything else it chooses like Enter. `Shift-Tab` does nothing (inside the finder `Tab` does not move or mark) |
| `Ctrl-P` | the preview of the row under the cursor, on and off: a directory shows what is in it, a text file its beginning, any other file what it is, any other candidate its whole text. The finder grows to make room for it |
| `Esc` | nothing chosen: the line stays as it was |

## Settings

With `zstyle`, before or after loading (the finder `command` and its `flags` are read at every Tab; the key `bind` when the plugin loads, and again at the first prompt):

```zsh
zstyle ':lvim-fuzzy-zsh:*' command lfz                    # the finder (default: lfz, else lvim-fuzzy-cli)
zstyle ':lvim-fuzzy-zsh:*' flags --minimal --height=~60%  # its options (default: --minimal --height=~40%; the preview grows it to this)
zstyle ':lvim-fuzzy-zsh:*' disabled-on files              # contexts where zsh's own menu stays: any, files
zstyle ':lvim-fuzzy-zsh:*' bind '^I'                      # the key (default: Tab)
```

## When a candidate has no icon or preview

`LVFZ_DEBUG=/tmp/lvfz.log zsh` (or `export LVFZ_DEBUG=…` before pressing `Tab`) writes down what each completion function offered: whether it says the words are files
(`isfile`), the prefixes, and the first word. A candidate gets its file (for the icon and the preview) from `-f` and the typed directory, or, when the function
says neither, from the word itself when that names a file that exists (`~/` is expanded).

`bind` keeps what the key did before: when it was `menu-complete` or `expand-or-complete-prefix`, that widget is the one that runs the completion.
`lvfz-disable` gives the real completion and the old key binding back for the rest of the session. The plugin wants `compinit` to have run (load it after);
loaded before, it says so and tries again at the first prompt. `compadd` is ours only while the Tab widget runs, so other plugins that wrap it are not disturbed.

## How it works

- `compadd` — what every completion function calls to offer words — is wrapped: it remembers each word with its description and the context it is
  valid in (the prefix and suffix, `-P` / `-S` / `-f` and the like), and hands the words to zsh as well, so the completers know something matched.
- `_main_complete`, which runs the completion, is wrapped: when it has run, the finder opens with what was remembered. When all the candidates
  start with the same text, zsh's own insertion of it happens first (the next `Tab` opens the finder), as it does without the plugin.
- The chosen word is added in a second completion pass under the context it was offered in, so zsh inserts it exactly as it would from its menu.

## Not (yet) in it

Several choices at once, the group titles of zsh's menu.

## License

BSD-3-Clause
