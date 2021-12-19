### [Neovim](https://github.com/neovim/neovim)

Install [Neovim](https://github.com/neovim/neovim):
```
sudo pacman -Syy neovim
```

Install plugin/package manager ([packer.nvim](https://github.com/wbthomason/packer.nvim):
```
sudo pacman -Syy nvim-packer-git
```

Create neovim config directory:
```
mkdir -p ~/.config/nvim
```

Go to this repository an run:
```
stow neovim -t ~/.config/nvim
```

Open neovim and run:
```
:PackerSync
```

Additional step for [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim)):
```
:call mkdp#util#install()
```

Fix all the problem in :checkhealth 

---

### [Tmux](https://github.com/tmux/tmux)

Create tmux config directory:
```
mkdir -p ~/.config/tmux/plugins
```

Go to tmux plugins directory:

1. Clone tmux plugins manager ([tpm](https://github.com/tmux-plugins/tpm)):  
```
git clone https://github.com/tmux-plugins/tpm
```

2. Clone [tmux-sensible](https://github.com/tmux-plugins/tmux-sensible):  
```
git clone https://github.com/tmux-plugins/tmux-sensible
```

3. Clone powerline theme for tmux([tmux-power](https://github.com/wfxr/tmux-power)):  
```
git clone https://github.com/wfxr/tmux-power
```

4. Clone plugin that highlights when you press tmux prefix key([tmux-prefix-highlight](https://github.com/tmux-plugins/tmux-prefix-highlight)):  
```
git clone https://github.com/tmux-plugins/tmux-prefix-highlight
```


Go to this repository and run:  
```
stow tmux -t ~/.config/tmux
```

---

### [Rofi](https://github.com/davatorium/rofi)

Make sure you have rofi installted or else run:
```
sudo pacman -S rofi
```

Create rofi config directory:
```
mkdir -p ~/.config/rofi
```

Go to this repository and run:
```
stow rofi -t ~/.config/rofi
```
