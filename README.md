# ninjarmm-ncplayer

A standalone Nix flake that packages [NinjaOne](https://www.ninjaone.com/)'s remote
session player (`ncplayer`) for NixOS and registers it as the handler for
`ninjarmm://` URLs.

NinjaOne ships `ncplayer` only as an x86_64 RPM. This flake fetches that RPM, extracts
the self-contained binary, wraps it in an FHS environment to satisfy its runtime
library dependencies, and (via the NixOS module) installs a desktop entry so remote
sessions launched from the NinjaOne web console open the native player.

Only `x86_64-linux` is supported (the upstream RPM is x86_64-only).

## Usage

### As a NixOS module (recommended)

Add the flake as an input and import its module:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    ncplayer.url = "github:lcleveland/ninjarmm-ncplayer";
  };

  outputs = { nixpkgs, ncplayer, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ncplayer.nixosModules.default
        {
          programs.ninjarmm-ncplayer.enable = true;
        }
      ];
    };
  };
}
```

This installs the player, adds the `ninjarmm-ncplayer.desktop` entry, and sets it as
the default handler for `x-scheme-handler/ninjarmm`.

Options:

- `programs.ninjarmm-ncplayer.enable` — enable the player and URL handler.
- `programs.ninjarmm-ncplayer.package` — override the package (defaults to the one
  built from this flake).

### As a package

```console
$ nix build github:lcleveland/ninjarmm-ncplayer#ncplayer
$ nix run github:lcleveland/ninjarmm-ncplayer#ncplayer -- ninjarmm://…
```

### As an overlay

```nix
nixpkgs.overlays = [ ncplayer.overlays.default ];
# then pkgs.ncplayer is available
```

## Verifying it works

After a rebuild with the module enabled:

```console
$ xdg-mime query default x-scheme-handler/ninjarmm
ninjarmm-ncplayer.desktop
$ xdg-open 'ninjarmm://test'   # should launch the player
```

## Updating the version

The pinned `version` and `hash` live in [`package.nix`](./package.nix).

### Finding the newest version

NinjaOne publishes no release feed, and the download host has no "latest" URL
(it returns 403). Use either of these:

- **NinjaOne console:** open a device, choose **Remote Control → NinjaOne Remote**.
  The "To connect, you must have NinjaOne Remote installed" panel lists
  `Download for Linux (x64, RHEL/CentOS/Fedora) vX.Y.Z`, the current version.
- **AUR:** [ninjarmm-ncplayer](https://aur.archlinux.org/packages/ninjarmm-ncplayer)
  packages the same RPM. Its PKGBUILD has `pkgver` and an x86_64 `sha256sums` entry:

  ```sh
  curl -s 'https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=ninjarmm-ncplayer' \
    | grep -E '^pkgver|sha256sums_x86_64'
  ```

Confirm the RPM exists (expect `200`):

```sh
v=X.Y.Z
curl -sI -o /dev/null -w '%{http_code}\n' \
  "https://resources.ninjarmm.com/development/ninjacontrol/$v/ninjarmm-ncplayer-${v}_x86_64.rpm"
```

### Bumping

1. Set `version` to the new release.
2. Set `hash`. Either convert the AUR sha256, which also cross-checks the download:
   `nix hash convert --hash-algo sha256 --to sri <aur-sha256>`. Or set
   `hash = lib.fakeHash;` and let the build in step 3 print the real hash.
3. Build. The package is unfree, so allow it:
   `NIXPKGS_ALLOW_UNFREE=1 nix build --impure .#ncplayer`
4. If you used `lib.fakeHash`, paste the real hash back into `package.nix` and
   build again.
5. On a major-version jump, compare the binary's `NEEDED` libraries with the
   previous version
   (`nix run nixpkgs#patchelf -- --print-needed <bin>/…/ncplayer`) and add any new
   ones to the FHS env.

If the extraction path inside the RPM changes, update the `installPhase` in
`package.nix` (currently `opt/NinjaRemote/ncplayer/ncplayer`).
