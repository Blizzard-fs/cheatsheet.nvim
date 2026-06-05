# cheatsheet.nvim

Auto-generates and displays a keymap cheatsheet in a floating window. Scans all active keymaps and writes them to a markdown file, grouped by mode.

## Requirements

- Neovim >= 0.9

## Install

**lazy.nvim:**

```lua
{
  "blizzard-fs/cheatsheet.nvim",
  cmd  = { "Cheatsheet", "CheatsheetGenerate" },
  keys = { { "<F1>", "<cmd>Cheatsheet<cr>", desc = "open cheatsheet" } },
  opts = {},
}
```

## Usage

| Command               | Description                              |
|-----------------------|------------------------------------------|
| `:Cheatsheet`         | Open the cheatsheet in a floating window |
| `:CheatsheetGenerate` | Regenerate the cheatsheet file           |

Default keymap: `<F1>` (normal mode).

The cheatsheet is automatically regenerated after all plugins load (`VeryLazy`), so it always reflects your full keymap set.

## Configuration

Pass options to `setup()` via `opts`:

```lua
opts = {
  -- where to write the generated markdown file
  path = vim.fn.stdpath("config") .. "/CHEATSHEET.md",

  -- keymap to open the cheatsheet, or false to disable
  keymap = "<F1>",

  -- floating window size as a fraction of the editor
  width  = 0.7,
  height = 0.8,

  -- auto-regenerate on VeryLazy
  auto_generate = true,
}
```

## License

MIT
