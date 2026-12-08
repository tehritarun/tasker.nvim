# tasker.nvim

Neovim plugin for tasklist documents

## Features

- **Titles & Subtitles**: Easily create centered titles and subtitles with decorative borders.
- **Task Management**: Quickly create task items with checkboxes `- [ ]`.
- **Progress Tracking**: Mark tasks as done `- [X]` or unmark them.
- **Visual Mode**: Apply task changes to multiple lines at once in visual mode.
- **Markdown Tables**: Convert visually selected comma-separated (CSV) lines into a Markdown table.
- **Floating Terminal**: Persistent floating terminal for quick task execution.
- **Case Conversion**: Rename LSP symbols under the cursor between PascalCase, camelCase, and snake_case.

## Configuration

The plugin can be configured with the `setup` function.

```lua
require('tasker').setup({
    width = 50, -- Width for titles and subtitles (default: 50)
    target_file = "todo.md" -- Default file for Td command (default: "todo.md")
})
```

## Usage

The plugin exposes the following functions which can be mapped to keys:

- `makeTitle`: Converts the current line into a centered title.
- `makeSubTitle`: Converts the current line into a centered subtitle.
- `makeItem`: Converts line(s) into task items. Works in both normal and visual mode.
- `markItem`: Marks task item(s) as done `- [X]`. Works in both normal and visual mode.
- `unmarkItem`: Unmarks task item(s) `- [ ]`. Works in both normal and visual mode.
- `CreateMarkdownTable`: Converts visually selected comma-separated (CSV) lines into a Markdown table.
- `pascalToSnake`: Converts the symbol under the cursor from PascalCase/camelCase to snake_case using LSP rename.
- `snakeToPascal`: Converts the symbol under the cursor from snake_case to PascalCase using LSP rename.
- `snakeToCamel`: Converts the symbol under the cursor from snake_case to camelCase using LSP rename.

### Commands

- `:Td`: Opens the configured `target_file` in a floating window.
- `:Tt`: Toggles a persistent floating terminal.

## Installation

### Using `vim.pack`

``` lua
vim.pack.add {
  { src = 'https://github.com/tehritarun/tasker.nvim' },
}
local tasker = require 'tasker'

-- Optional: Configure width
require('tasker').setup { width = 60, target_file = '~/projects/snippets/todo.md' }

-- Keymaps
vim.keymap.set('n', '<leader>td', '<cmd>Td<cr>', { desc = 'Open Todo' })
vim.keymap.set({ 'n', 't' }, '<leader>tt', '<cmd>Tt<cr>', { desc = '[T]oggle [T]erminal' })

vim.keymap.set('n', '<leader>ct', tasker.makeTitle, { desc = 'Make Title' })
vim.keymap.set('n', '<leader>cs', tasker.makeSubTitle, { desc = 'Make Subtitle' })

vim.keymap.set({ 'n', 'v' }, '<leader>cc', tasker.makeItem, { desc = 'Make item' })
vim.keymap.set({ 'n', 'v' }, '<leader>cm', tasker.markItem, { desc = 'Mark item' })
vim.keymap.set({ 'n', 'v' }, '<leader>cu', tasker.unmarkItem, { desc = 'Unmark item' })

-- Keymaps for changing case for lsp symbols
vim.keymap.set('n', '<leader>cps', tasker.pascalToSnake, { desc = '[C]hange [P]ascal/camel case to [S]nake case' })
vim.keymap.set('n', '<leader>csp', tasker.snakeToPascal, { desc = '[C]hange [S]nake to [P]ascal case' })
vim.keymap.set('n', '<leader>csc', tasker.snakeToCamel, { desc = '[C]hange [S]nake to [C]amel case' })

-- Keymaps for markdown table
vim.keymap.set('v', '<leader>mt', tasker.CreateMarkdownTable, { desc = 'Convert to markdown' })
```

### Using `lazy.nvim`

``` lua
{
  'tehritarun/tasker.nvim',
  config = function()
    local tasker = require('tasker')

    -- Optional: Configure width
    tasker.setup { width = 60, target_file = '~/projects/tasker/todo.md' }

    -- keymaps for floating windows
    vim.keymap.set('n', '<leader>td', '<cmd>Td<cr>', { desc = 'Open Todo' })
    vim.keymap.set({ 'n', 't' }, '<leader>tt', '<cmd>Tt<cr>', { desc = 'toggle terminal' })

    -- Keymaps for tasker
    vim.keymap.set('n', '<leader>ct', tasker.makeTitle, { desc = 'Make Title' })
    vim.keymap.set('n', '<leader>cs', tasker.makeSubTitle, { desc = 'Make Subtitle' })

    vim.keymap.set({ 'n', 'v' }, '<leader>cc', tasker.makeItem, { desc = 'Make item' })
    vim.keymap.set({ 'n', 'v' }, '<leader>cm', tasker.markItem, { desc = 'Mark item' })
    vim.keymap.set({ 'n', 'v' }, '<leader>cu', tasker.unmarkItem, { desc = 'Unmark item' })

    -- Keymaps for changing case for lsp symbols
    vim.keymap.set('n', '<leader>cps', tasker.pascalToSnake, { desc = '[C]hange [P]ascal/camel case to [S]nake case' })
    vim.keymap.set('n', '<leader>csp', tasker.snakeToPascal, { desc = '[C]hange [S]nake to [P]ascal case' })
    vim.keymap.set('n', '<leader>csc', tasker.snakeToCamel, { desc = '[C]hange [S]nake to [C]amel case' })

    -- Keymaps for markdown table
    vim.keymap.set('v', '<leader>mt', tasker.CreateMarkdownTable, { desc = 'Convert to markdown' })
  end,
}
```
