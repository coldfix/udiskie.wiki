The preferred method of installing udiskie is via your distributions package manager.
Some examples are given below:

## Archlinux or Manjaro or CachyOS

1. Update package database.

```bash
sudo pacman -Syu
```

2. Install udiskie.

```bash
sudo pacman -S udiskie
```

## Ubuntu or Debian or Pop! OS or Linux Mint
1. Update package database.

```bash
sudo apt-get update
```

2. Install udiskie.

```bash
sudo apt-get install udiskie
```

## Fedora

1. Update package database.

```bash
sudo dnf update
```

2. Install udiskie.

```bash
sudo dnf install udiskie
```

## Opensuse

1. Update package database.

```bash
sudo zypper refresh
```

2. Install udiskie.

```bash
sudo zypper install udiskie
```

## NixOS

1. Add `udiskie` to systemPackages inside your configuration.nix.

2. Rebuild system configuration and switch to it.

```bash
sudo nixos-rebuild switch
```

## Gentoo

1. Update package database.

```bash
sudo emaint --auto sync
```

2. Compile and install udiskie

```bash
sudo emerge -a udiskie
```


