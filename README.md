# awww pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [awww](https://codeberg.org/LGFae/awww), the Wayland wallpaper daemon formerly called swww.

## Set up

```bash
pimp module install awww
```

On every theme apply the module sends the theme's wallpaper to `awww-daemon`, which must be running. A wallpaper in `fill` mode is cropped to the screen, one in `fit` mode is scaled to fit, with the theme's `normal.bg` around it.

A module installed as `swww` before the rename keeps that folder name. Run `git pull` in `modules/swww` to switch it to awww.
