This configuration relies on [snacks.picker](https://github.com/folke/snacks.nvim/blob/main/docs/picker.md) for fuzzy file finding and searching throughout a project. This section is an attempt at making all the options available to you easy to understand, because I struggled! If you see an action that you aren't sure how to do, e.g. "Perform a grep search", please view the [[Keybinds]] page.

### 1. Search for a string inside a specific file or file type
- Perform a grep search for a string (e.g. `function`)
- Then press <C-g>, this toggles live mode. Your search filter will switch.
- You can now use matcher syntax, so type something like `file:lua$`
- You'll now see lua results containing function
- Press <C-G> again to change the search filter, while the filename will also still be used

Source: [3]

### 2. Search for a string inside multiple file types
- Perform a grep search for a string (e.g. `function`)
- In the same search bar that appears, add some text to specify file types like so `-- -g={*.cpp,*.hpp}`
- Your entire search string should read `function -- -g={*.cpp,*.hpp}`
- Your results should be filtered to only include files ending in the specified endings that contain the word `function`


#### References:
1. https://github.com/folke/snacks.nvim/blob/main/docs/picker.md#-features
2. https://junegunn.github.io/fzf/search-syntax/
3. https://github.com/folke/snacks.nvim/discussions/461
4. https://github.com/folke/snacks.nvim/discussions/957#discussioncomment-12412512