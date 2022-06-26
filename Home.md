Welcome to the dotfiles wiki!

## Requirements

* git
* stow

For openSUSE

```
zypper install git stow
```

## First Usage

Clone the dotfiles into the home folder

```
git clone git@github.com:quatran/dotfiles.git 
```

## Usage

### Import dotfiles from repo to local dotfiles

```
stow xfce
```


### Export local dotfiles to dotfiles repo

```
stow --adopt xfce
```