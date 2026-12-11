# Neovim cheatsheet

`Space` = leader.

## Lost?

| | |
|---|---|
| `Space` (wait) | which-key menu. Works on `g`, `]`, `[`, `z` too |
| `Space ?` | this cheatsheet in a popup (`q` closes, `/` searches) |
| `Space K` | keys for this buffer (LSP, git) |
| `Space fk` | fuzzy-search every keymap |

## Find (Telescope)

| | |
|---|---|
| `Space ff` / `fr` / `fb` | files / recent / open buffers |
| `Space fg` / `fw` / `fc` | grep project / word under cursor / this file |
| `Space fs` / `fS` | symbols: file / project |
| `Space fd` / `ft` | diagnostics / TODOs |
| `:Telescope resume` | reopen last picker |
| in picker | `C-j`/`C-k` move, `C-q` → quickfix, `Esc` close |

## Move

| | |
|---|---|
| `h` `j` `k` `l` | left / down / up / right (`5j` = 5 lines down) |
| `w` / `b` / `e` | next word / previous word / end of word |
| `0` / `^` / `$` | start of line / first character / end of line |
| `gg` / `G` / `42G` | first line / last line / line 42 |
| `C-d` / `C-u` | half page down / up |
| `C-f` / `C-b` | full page down / up (PgDn / PgUp) |
| `C-e` / `C-y` | scroll one line, cursor stays put |
| `zz` / `zt` / `zb` | put this line in the middle / top / bottom |
| `M` | middle of the screen (`H`/`L` are buffers here) |
| `{` / `}` | previous / next blank line (paragraph) |
| `%` | matching bracket |
| `f x` / `t x` | to / just before the next `x` on the line (`;` repeats) |
| `/text` / `?text` | search down / up, then `n` / `N` |
| `*` | search for the word under the cursor |

## Navigate

| | |
|---|---|
| `gd` `gr` `gi` `gt` | definition / references / implementation / type |
| `K` | hover docs |
| `C-o` / `C-i` | jump back / forward |
| `H` / `L` | prev / next buffer |
| `Space .` | alternate file |
| `Space ha` / `hh` / `1`–`5` | harpoon add / menu / jump |
| `C-h/j/k/l` | move between windows |
| `]m` `]d` `]h` `]t` `]q` | next function / diagnostic / hunk / TODO / quickfix (`[` = prev) |
| `M-n` / `M-p` | next / prev use of word under cursor |
| `Space cs` | code outline |

## Edit

| | |
|---|---|
| `Space rn` / `Space ca` | rename / code action |
| `Space lf` | format (only way for PHP) |
| `gcc` / `gc{motion}` | comment |
| `ys{motion}"` `ds"` `cs"'` | surround add / delete / change (visual: `S`) |
| `A-j` / `A-k` | move line or selection |
| `Space a` / `Space A` | swap argument right / left |
| `Space o` / `O` | blank line below / above |
| visual `p` | paste, keeps your register |

## Select

| | |
|---|---|
| `C-Space` … / `BS` | grow / shrink selection by syntax node |
| `af` `if` · `ac` `ic` | function · class |
| `aa` `ia` · `ab` `ib` · `aq` `iq` · `at` `it` | argument · brackets · quotes · tag |
| `ih` | git hunk |

## Insert / completion

| | |
|---|---|
| `C-j` / `C-k` | next / prev item |
| `CR` | accept (only if something's selected) |
| `Tab` | next item → accept Copilot → next snippet field |
| `C-Space` / `C-e` | open / close menu |
| `C-s` | signature help |
| Copilot | `M-]` / `M-[` cycle, `C-]` dismiss |

## Git

| | |
|---|---|
| `Space gg` / `gf` | lazygit / lazygit file history |
| `Space gp` | preview hunk |
| `Space gs` / `gr` · `gS` / `gR` | stage / reset: hunk · whole file |
| `Space gb` / `gB` | toggle line blame / full blame popup |
| `Space gd` | diff this file |
| `Space gl` / `go` / `gm` | log / branches / changed files |
| `:Gitsigns blame` | blame the whole file |

## Diagnostics, tree, terminal

| | |
|---|---|
| `Space xx` / `xd` | problems panel: all / this file |
| `C-w d` or `Space ld` | diagnostic under cursor |
| `Space e` / `E` | file tree / reveal current file |
| in tree | `a` add, `d` delete, `r` rename, `m` move, `c` copy, `v`/`s` split, `?` help |
| `C-\` | toggle terminal (`Esc` = normal mode) |
| `Space sv` / `sh` / `sx` | split vertical / horizontal / close |
| `za` / `zR` / `zM` | toggle fold / open all / close all |

## Commands

| | |
|---|---|
| `:Lazy` / `:Mason` | plugins / language tools |
| `:lsp restart` | kick a stuck language server |
| `:checkhealth` | diagnose anything |
| `:ConformInfo` | why didn't it format? |
| `:TSInstall <lang>` | add a syntax parser |
| `:Copilot auth` / `status` | sign in / check |
| `:GuessIndent` | re-detect indentation |
| `:Inspect` | highlight group under cursor |
| `:messages` | see errors you missed |

`A-` / `M-` keys only work if your terminal sends Option as Meta.
