Here are custom, or just helpful keybindings to know for this config.

## Custom bindings
- `(visual mode) ctrl j` - Move the current selected line(s) down
- `(visual mode) ctrl k` - Move the current selected line(s) up  
- `<leader>es` - Disable eslint and autoformat on save
- `<leader>dd` - View LSP diagnostics for the current line in a floating window
- `ctrl-h` - in normal or insert mode, jump to the last file you were editing

## General bindings 
Regular vim bindings that are lesser known (to me)
- `dit` - Delete the text inside a pair of html tags (TODO: Does this require vim surround?)
- `zc` - Close the fold under the cursor.
- `zo` - Open the fold under the cursor.
- `zM` - Close all folds in the buffer.
- `zR` - Open all folds in the buffer.
- `[m` - Previous method start
- `[M` - Previous method end
- `J` - joins to pieces of text that are highlighted
- `ctrl-o` - in insert mode allows you to do a motion like `ctrl-o + $` in order to quickly get to the end of the line in insert mode. Can obviously be used with many other key bindings.
- `ctrl-o` - in normal mode jumps you back to where you just were
- `ctrl-i` - in normal mode jumps you forward to where you just jumped back from
- `#` - Search the current highlighted word in the current buffer

## [blink](https://github.com/Saghen/blink.cmp)
- `<Ctrl-y>` - Confirms selection.
- `<Ctrl-e>` - Cancel the completion.
- `<Down>` - Navigate to the next item on the list.
- `<Up>` - Navigate to previous item on the list.
- `<Ctrl-n>` - Go to the next item in the completion menu, or trigger completion menu.
- `<Ctrl-p>` - Go to the previous item in the completion menu, or trigger completion menu.

## [dartboard](https://github.com/markgandolfo/dartboard.nvim)
- `<leader>da` - Add/mark current file from dartboard
- `<leader>dr` - Remove/unmark the current file from dartboard
- `<leader>dl` - Show marked files in telescope
- `<leader>dc` - Clear/unmark all files from dartboard

## [gitportal](https://github.com/trevorhauter/gitportal.nvim)
- `<leader>gp` - Open the current file in your browser.
- `<leader>gc` - Copy the files current link to your clipboard
- `<leader>ig` - Requests a git host URL that it can use to open files locally

## [gitsigns](https://github.com/lewis6991/gitsigns.nvim) 
For more context, [go to the gitsigns wiki](https://github.com/lewis6991/gitsigns.nvim?tab=readme-ov-file#keymaps)
- `]c` - Next hunk
- `[c` - Prev hunk
- `<leader>hs` - Stage hunk
- `<leader>hr` - Reset hunk
- `<leader>hs` - Stage the highlighted section of the hunk
- `<leader>hr` - Reset the highlighted section of the hunk
- `<leader>hS` - Stage all the hunks in the current buffer
- `<leader>hu` - Undoes the staging of the hunks in the current buffer
- `<leader>hR` - Resets all of the changes in the current buffer (git restore essentially)
- `<leader>hp` - Preview the diff of the current hunk
- `<leader>hb` - View detailed blame of current line
- `<leader>tb` - View the git blame of the current line
- `<leader>hd` - Show the vimdiff of the current line
- `<leader>hD` - Show the vimdiff of the last commit
- `<leader>td` - Shows deleted lines (toggle on/off)

## [leap.nvim](https://github.com/ggandor/leap.nvim)
- `s` - Initiate a search in the current tab
- `S` - Initiate a search across all tabs

## [mini.comment](https://github.com/echasnovski/mini.comment)
This plugin is a bit weird. Read the README.md for more context
- `gc` - Toggle comment
- `gcc` - Toggle comment on the current line

## [neorg](https://github.com/nvim-neorg/neorg)
Read the tutorial for more information: https://github.com/nvim-neorg/neorg/wiki/Tutorial
- `:neorg <tab>` - Exposes the available options for opening neorg

## [nvim-spectre](https://github.com/nvim-pack/nvim-spectre)
- `<leader>R` - Start a project wide find/replace

## [nvim-treesitter-context](https://github.com/nvim-treesitter/nvim-treesitter-context)
- `ctrl-a` - Toggles treesitter contex

## [snacks.nvim](https://github.com/folke/snacks.nvim)
NOTE: For more information on how to use snacks finder, read [[How to get the most out of snacks.picker]]

#### Project & general navigation
- `<leader><space>` - Smart find files
- `<leader>,` - Find buffers
- `<leader>/` - Grep search
- `<leader>:` - Command history

#### Finders
- `<leader>fb` - Find buffers (not sure how this differs from above)
- `<leader>fc` - Find config file
- `<leader>ff` - Find files
- `<leader>ff` - Find files (including hidden files)
- `<leader>fg` - Find git files
- `<leader>fp` - Find projects
- `<leader>fr` - Find recent
- `<S-Up` - (while in finder) Search up through search history
- `<S-Down` - (while in finder) Search down through search history

#### Git (may be missing lazygit... Not sure if it matters)
- `<leader>gb` - Git branches
- `<leader>gl` - Git log
- `<leader>gL` - Git log line
- `<leader>gs` - Git status
- `<leader>gS` - Git stash
- `<leader>gd` - Git diff (Hunks)
- `<leader>gf` - Git log file

#### Grep
- `<leader>sb` - Buffer lines
- `<leader>sB` - Grep open buffers
- `<leader>sg` - Grep
- `<leader>sw` - Grep word

#### Search
- `<leader>s` - Search registers
- `<leader>s/` - Search history
- `<leader>sa` - Search autocommands
- `<leader>sb` - Search buffer lines
- `<leader>sc` - Command history
- `<leader>sC` - Commands
- `<leader>sd` - Diagnostics
- `<leader>sD` - Buffer diagnostics
- `<leader>sh` - Help pages
- `<leader>sH` - Highlights
- `<leader>si` - Icons
- `<leader>sj` - Jumps
- `<leader>sk` - Keymaps
- `<leader>sl` - Locations list
- `<leader>sm` - Search marks
- `<leader>sM` - Man pages
- `<leader>sp` - Plugin spec
- `<leader>sq` - Quickfix list
- `<leader>sR` - Resume
- `<leader>su` - Undo history
- `<leader>uC` - Colorschemes

#### LSP
- `gd` - Goto definition
- `gD` - Goto declaration
- `gr` - References
- `gI` - Goto implementation
- `gy` - Goto type definition
- `<leader>ss` - LSP Symbols
- `<leader>sS` - LSP Workspace Symbols

#### Other
- `<leader>z` - Toggle zen mode
- `<leaderZ` - Toggle zen + zoom
- `<leader>.` - Toggle scratch buffer
- `<leader>S` - Select scratch buffer
- `<leader>n` - Show notification history
- `<leader>bd` - Delete buffer
- `<leader>cR` - Rename file
- `<leader>un` - Dismiss all notifications
- `]]` - Next reference
- `[[` - Prev reference
- `<leader>N` - Neovim news

## [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)
- `ctrl+/` - opens a terminal right inside neovim!
- `ctrl+\+n` - enters normal mode in the terminal so you can scroll around

## [vim-surround](https://github.com/tpope/vim-surround)
NOTE: vim surround bindings `s` & `S` have been rebound to `rs` & `rS` for `leap.nvim` compatibility
You're better off reading the README on the repo to get started. 


