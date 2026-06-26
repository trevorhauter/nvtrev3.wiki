# Quickstart tutorial for nvtrev3

If you run into any issues with this setup or have anything to add, please open an issue!

### Prerequisites
#### macOS
- [brew](https://brew.sh/)

## 1. Install NeoVim
#### Linux
```sh
sudo apt-get install neovim
```
- [Neovim docs [Debian]](https://github.com/neovim/neovim/blob/master/INSTALL.md#debian)
#### macOS
```sh
brew install neovim
```
- [Neovim docs [macOS]](https://github.com/neovim/neovim/blob/master/INSTALL.md#homebrew-on-macos-or-linux)


## 2. Clone the repo
Create a directory for nvtrev2, cd into it, and clone this repo there
```sh
mkdir ~/.config/nvim # This is where the neovim configuration lives by default
cd ~/.config/nvim
git clone $URL . # This clones our project into the directory without the project folder
```


## 3. Install nerd fonts
### Note: You do not have to do this
I'm pretty sure I conflated font setup with neovim configuration but it's terminal specific. I'm just not removing it until I have a different repo for my terminal config 

#### Linux
- https://www.nerdfonts.com/font-downloads
- Linux (Ubuntu specifically)
    - Install nerd font https://www.nerdfonts.com/font-downloads (I used UbuntuMono)
    - Copy the file into your fonts folder
        - `cp ~Downloads/UbuntuMono.zip ~/.local/share/fonts/`
        - If the directory doesn't exist... `mkdir ~/.local/share/fonts`
        - Unzip the file... `unzip ~/.local/share/fonts/UbuntuMono.zip`
    - https://bytexd.com/how-to-install-nerd-fonts-on-linux/
    - Update your terminal to use the new font!
#### macOS
```sh
brew install --cask font-jetbrains-mono-nerd-font
```
- NOTE: You can use whatever font you want, but I recommend a mono font (especially if you're using iterm2)

You will want to update your terminal to use the newly downloaded font.
     
## 4. Install NPM (package manager) (used for LSP installation)
#### Linux
??? Need to fill this part out.

#### macOS

```sh
brew install node
```

[Read more about node-js with homebrew on mac](https://changelog.com/posts/install-node-js-with-homebrew-on-os-x) 

## 5. Install treesitter globally
```sh
npm install -g tree-sitter-cli
```

## 6. Install gnu-sed
This is required to use [nvim-spectre](https://github.com/nvim-pack/nvim-spectre) (search/replace)
#### Linux
Might not need to do this

#### macOS
```sh
brew install gnu-sed
```
Read more: https://formulae.brew.sh/formula/gnu-sed#default

## 7. Install ripgrep
Used for [snacks.picker](https://github.com/folke/snacks.nvim/blob/main/docs/picker.md)
https://github.com/BurntSushi/ripgrep?tab=readme-ov-file#installation

## 8. [optional] Install black (python autoformatter)
Only necessary if writing Python
```sh
pip install black # you will need to install python if it isn't already installed
```

## 9. [optional] Install StyLua
Only necessary if writing lua
#### macOS
```sh
brew install stylua
```


## 10. [optional] Install clang-format
Only necessary if writing C/C++
#### macOS
```sh
brew install clang-format
```

## 11. [optional] Install [eslint_d](https://github.com/mantoni/eslint_d.js/)
Only necessary if writing JS/TS/TSX/JSX
This is used to autoformat w/ eslint on save in tandem w/ [conform.nvim](https://github.com/stevearc/conform.nvim).
```sh
npm i -g eslint_d
```

## 12. [optional] If using [zeal.nvim](https://github.com/paradoxical-dev/zeal.nvim)

- Install [ZealDocs](https://zealdocs.org/download.html)

- Install [w3m](https://w3m.sourceforge.net/)

#### macOS
```sh
brew install w3m
```