<p align="center">
█░█ ▀█▀ █▄░█ ▀█▀ ▄▀█ █▀▀ █▀▀ █▀ ▀█▀ █▀█ █▀█ ▀▄▀ ▄▄ █▄░█ ▀█▀ ▀▄▀<br>
▀▄▀ ▄█▄ █░▀█ ░█░ █▀█ █▄█ ██▄ ▄█ ░█░ █▄█ █▀▄ ░█░ ░░ █░▀█ ▄█▄ ▄▀▄
</p>

---

<p align="center">
A flake to help you on your
<a href="https://www.vintagestory.at">Vintage Story</a> journey on NixOS.
<br><br><b>Documentation</b><br>
<kbd><a href="https://codeberg.org/PierreBorine/vintagestory-nix/src/branch/master/packages"><b>📦Packages</b></a></kbd>
<kbd><a href="https://codeberg.org/PierreBorine/vintagestory-nix/src/branch/master/tools"><b>🔧Tools</b></a></kbd>
</p>

## Features

### 📦 All game versions, down to 1.18.8

Get the full list using the following command:

```shell
nix flake show git+https://codeberg.org/PierreBorine/vintagestory-nix
```

### 🧪 Release Candidates and Pre Releases

### 🔧 Modding tools with Home Manager modules

- VS Launcher (MIT) (**ABANDONED**) -
[github](https://github.com/XurxoMF/vs-launcher) -
[moddb](https://mods.vintagestory.at/show/mod/16326)
- **Rustique** (MIT) - [github](https://github.com/Tekunogosu/Rustique) -
[moddb](https://mods.vintagestory.at/rustique)
- **VS Model Creator** (Apache 2.0) -
[github](https://github.com/anegostudios/vsmodelcreator) -
[wiki](https://wiki.vintagestory.at/Modding:VS_Model_Creator)
- **MVL** (MIT) - [github](https://github.com/scgm0/MVL) -
[moddb](https://mods.vintagestory.at/mvl) -
[module](https://github.com/PierreBorine/vintagestory-nix/tree/master/tools#mvl)

> [!TIP]
> [Lithic](https://github.com/NotAShelf/lithic) is a fork of Rustique with a GUI.
> Great recommendation, they already have a nix flake.

## Usage

Add this flake as an input to yours

```nix
# flake.nix
inputs = {
  vintagestory-nix = {
    url = "git+https://codeberg.org/PierreBorine/vintagestory-nix";
    inputs.nixpkgs.follows = "nixpkgs";
  };
};
```

Add the overlay

```nix
# configuration.nix
{inputs, ...}: {
  nixpkgs.overlays = [inputs.vintagestory-nix.overlays.default];
}
```

### Vintage Story packages

See the [relevant README](https://codeberg.org/PierreBorine/vintagestory-nix/src/branch/testing/packages)
for more complete docs.

```nix
{pkgs, ...}: {
  home.packages = [
    pkgs.vintagestoryPackages.v1-20-12
    pkgs.vintagestoryPackages.v1-21-1-rc-2
    pkgs.vintagestoryPackages.v1-19  # ignores RCs
    pkgs.vintagestoryPackages.latest # ignores RCs
  ];
}
```

### Modding Tools

See the [relevant README](https://codeberg.org/PierreBorine/vintagestory-nix/src/branch/testing/tools)
for more complete docs.

```nix
{inputs, pkgs, ...}: {
  imports = [inputs.vintagestory-nix.homeModules.default];

  home.packages = [
    pkgs.vintagestoryPackages.rustique
    pkgs.vintagestoryPackages.vsmodelcreator
  ];

  # Recommended !!
  # As the builtin game downloader
  # won't work on NixOS.
  programs.mvl = {
    enable = true;
    settings.gameVersions = [
      pkgs.vintagestoryPackages.v1-21-1
    ];
  };
}
```

### Server Module

See the [module file](https://codeberg.org/PierreBorine/vintagestory-nix/src/branch/testing/module/default.nix)
for more infos

```nix
# configuration.nix
{inputs, pkgs, ...}: {
  imports = [inputs.vintagestory-nix.nixosModules.default];

  services.vintagestory = {
    enable = true;
    package = pkgs.vintagestoryPackages.v1-21-0;
    openFirewall = true;
  };
}
```
