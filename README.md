# aur-aria-softphone-bin

This repository mirrors the AUR package
[`aria-softphone-bin`](https://aur.archlinux.org/packages/aria-softphone-bin)
for [Aria](https://aria-softphone.com), the SIP softphone from 5060 Solutions.

The package repackages the official `.deb` from the
[Aria GitHub releases](https://github.com/5060-Solutions/aria/releases). Aria is
proprietary software, free for non-commercial use; see the installed `LICENSE`.

## Install

```sh
yay -S aria-softphone-bin     # or any other AUR helper
```

Or build by hand:

```sh
git clone https://aur.archlinux.org/aria-softphone-bin.git
cd aria-softphone-bin && makepkg -si
```

## Updating for a new release

1. Bump `pkgver` in `PKGBUILD` and reset `pkgrel=1`.
2. Run `updpkgsums`, then `makepkg --printsrcinfo > .SRCINFO`.
3. Test with `makepkg -f`, then push to the AUR (and to this mirror).

Support: support@5060solutions.com
