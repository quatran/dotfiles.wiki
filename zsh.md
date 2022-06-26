# zsh

## Install zsh

### opensuse

```bash
zypper in zsh
```

## Install Oh My Zsh

[Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) is a zsh configuration manager

```bash
wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh

sh install.sh
```

## zsh plugins

The installation of a  zsh plugins with ohmyzsh is done in two steps:
1. Clone the plugin into the plugin folder. Usually it is `~/.oh-my-zsh/custom/plugins`
2. Add the plugin to the list of plugins to `.zshrc`

### Flatpak completion for Zsh

[GitHub Project Site](https://github.com/bilelmoussaoui/flatpak-zsh-completion)
1. Clone 
```
cd $ZSH_CUSTOM/plugins
git clone https://github.com/bilelmoussaoui/flatpak-zsh-completion flatpak
```
2. Add plugin `flatpak` to the plugin array in the `.zshrc`
```
plugins+=(flatpak)
```

### zsh-autocomplete

```bash
cd ~/.oh-my-zsh/custom/plugins
git clone https://github.com/marlonrichert/zsh-autocomplete
```
