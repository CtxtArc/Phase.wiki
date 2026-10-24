Two pieces, usable separately (full setup:
[`editors/README.md`](https://github.com/CtxtArc/Phase/blob/main/editors/README.md)):

- **Highlighting** — a TextMate grammar
  (`editors/vscode/syntaxes/phase.tmLanguage.json`, for any editor that
  reads TextMate grammars) and a Vim syntax file (`editors/vim/`).
- **`phase lsp`** — the compiler's own language server, on stdin/stdout. It
  needs nothing but the `phase` binary.

## What the language server does

- Runs the same parser and analysis as `phase check` on every change and
  shows the same errors and warnings, each note ("'b' is moved to @DMA
  here") as related information you can jump to. An error inside an
  imported file shows on its `import` line.
- **Hover** over a buffer: who owns it at that line, and the statements
  that got it there. Over a function, register, field, event or constant:
  its declaration (a constant's value too).
- **Go to definition**, into imported files too.
- **Document symbols**: functions, and devices with their registers.

Not yet: completion and rename.

## VS Code

The extension in `editors/vscode/` highlights `.phase` files and starts
`phase lsp`. It has been tested run from source:

```sh
code --extensionDevelopmentPath=/path/to/Phase/editors/vscode
```

To package and install it instead:

```sh
cd editors/vscode
npm install
npx @vscode/vsce package                 # writes phase-language-<version>.vsix
code --install-extension phase-language-*.vsix
```

It finds `phase` on your `PATH`, or set `phase.serverPath`. An empty
`phase.serverPath` keeps highlighting only.

## Neovim (0.11+), LazyVim

Save as `~/.config/nvim/lua/plugins/phase.lua`, with your clone's path on
the first line:

```lua
local phase_repo = vim.fn.expand("~/path/to/phase")

vim.filetype.add({ extension = { phase = "phase" } })
vim.lsp.config("phase", {
  cmd = { "phase", "lsp" },
  filetypes = { "phase" },
  root_markers = { "runtime", ".git" },
})
vim.lsp.enable("phase")

local syntax_dir = phase_repo .. "/editors/vim"
return {
  {
    dir = syntax_dir,
    name = "phase-syntax",
    lazy = false,
    cond = vim.fn.isdirectory(syntax_dir) == 1,
  },
}
```

`K` shows the hover, `gd` goes to a definition, and
`vim.diagnostic.open_float()` (LazyVim: `<leader>cd`) shows an error with
its notes. Without lazy.nvim, put the first block in `init.lua` and add
`editors/vim` to `runtimepath`.

## Vim

Copy `editors/vim/ftdetect` and `editors/vim/syntax` into `~/.vim/`; any LSP
plugin can run `phase lsp` for `phase` buffers.

## Helix

In `languages.toml`:

```toml
[language-server.phase]
command = "phase"
args = ["lsp"]

[[language]]
name = "phase"
scope = "source.phase"
file-types = ["phase"]
comment-token = "//"
language-servers = ["phase"]
```

## Emacs (eglot)

```elisp
(define-derived-mode phase-mode prog-mode "PHASE")
(add-to-list 'auto-mode-alist '("\\.phase\\'" . phase-mode))
(add-to-list 'eglot-server-programs '(phase-mode "phase" "lsp"))
```

## Without an editor

`phase --error-format=short check file.phase` prints one
`file:line:col: error: message` line per problem, for scripts and editors'
quickfix lists.
