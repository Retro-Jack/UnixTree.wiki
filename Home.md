# UnixTree

A curses-based file manager for Unix/Linux, modelled on the classic ZTree/XTGOLD file managers from DOS. Three-panel interface — directory tree (upper left), disk and node statistics (upper right), and file list (lower) — controlled entirely from the keyboard.

This repository is a fork of [dokakod/unixtree](https://github.com/dokakod/unixtree), which preserves the original source by **Rob Juergens**.

![UnixTree](screenshot.png)

---

## Pages

- [[Installation]]
- [[Terminal Requirements]]
- [[Building from Source]]
- [[Command Reference]]
- [[Keyboard Reference]]
- [[Patches Applied]]
- [[Credits]]

---

## Quick Start

```sh
# Arch Linux
sudo pacman -U unixtree-3.0.2-*.pkg.tar.zst

# Debian / Ubuntu
sudo dpkg -i unixtree_3.0.2-1_amd64.deb

# Launch
xt
```

See [[Terminal Requirements]] if `xt` fails to start.
