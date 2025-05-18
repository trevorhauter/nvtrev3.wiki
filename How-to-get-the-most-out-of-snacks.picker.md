This configuration relies on [snacks.picker](https://github.com/folke/snacks.nvim/blob/main/docs/picker.md) for fuzzy file finding and searching throughout a project. This section is an attempt at making all the options available to you easy to understand, because I struggled! 

## Filtering files upon grep search
This goes over how to filter down the results when performing a grep search.

First, perform a grep search of a string, e.g. `function` (view [[Keybinds]] page for specific binding). Then, you can filter those results further by doing the following...

#### Narrow results down to include or exclude a particular file type
- Press <C-g>, this toggles live mode. Your search filter will switch.
- You can now use matcher syntax, so type something like `file:lua$`
- You'll now see lua results containing function, alternatively, you could do `file:!lua$` to exclude lua files.
- Press <C-G> again to change the search filter, while the filename will also still be used

Source: [3]

### 2. Search for a string inside multiple file types
- Perform a grep search for a string (e.g. `function`)
- In the same search bar that appears, add some text to specify file types like so `-- -g={*.cpp,*.hpp}`
- Your entire search string should read `function -- -g={*.cpp,*.hpp}`
- Your results should be filtered to only include files ending in the specified endings that contain the word `function`

Source: [3]

### 3. Search for a string inside any file except specified type
- Perform a grep search for a string (e.g. `function`)
- Then press <C-g>, this toggles live mode. Your search filter will switch.
- You can now use matcher syntax, so type something like `file:lua$`
- You'll now see lua results containing function
- Press <C-G> again to change the search filter, while the filename will also still be used

#### References:
1. https://github.com/folke/snacks.nvim/blob/main/docs/picker.md#-features
2. https://junegunn.github.io/fzf/search-syntax/
3. https://github.com/folke/snacks.nvim/discussions/461
4. https://github.com/folke/snacks.nvim/discussions/957#discussioncomment-12412512