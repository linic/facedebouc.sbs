# Show kanji in `zutty` on Debian 13

## Goal

Read Japanese text in `zutty` on a 4K screen. Kanji and kana show as empty boxes.

## Why there are boxes

`zutty` takes its characters from two fonts:

- `-font`: the main font.
- `-dwfont`: the double-width font, for Japanese, Chinese and Korean characters. The default is `18x18ja`.

`zutty` searches for both by file name. It does not use `fontconfig`, so installing a Japanese font is not enough: `zutty` must be told its name.

With `DejaVuSansMono` as the main font and `-fontsize 32`, the default `18x18ja` cannot be used. It is a bitmap font of one fixed size, and `zutty` says so when started from another terminal (the number after `px=` depends on the font size):

```
Warning: Failed to load double-width font: /usr/share/fonts/X11/misc/18x18ja.pcf.gz: size mismatch, expected px=42, got: 18
```

## Experience 1: keep `18x18ja` and use its matching main font

```
Zutty.font: 9x18
Zutty.fontsize: 32
Zutty.dwfont: 18x18ja
```

**Result:** the text is too small on a 4K screen.

**Explanation:** `9x18` and `18x18ja` are bitmap fonts, so `fontsize` does not enlarge them.

## Experience 2: a scalable Japanese font

```bash
sudo apt install fonts-dejavu-core fonts-vlgothic
```

Add to `~/.Xresources`:

```
Zutty.font: DejaVuSansMono
Zutty.fontsize: 32
Zutty.dwfont: VL-Gothic
```

Load it, then open a new `zutty`:

```bash
xrdb -merge ~/.Xresources
zutty
```

To test:

```bash
echo '漢字 日本語 かな'
```

**Result:** it works. Kanji and kana show, at the same size setting as the rest of the text.

**Explanation:**

- `VL-Gothic` is scalable, so it follows `fontsize`.
- The name matches the file `VL-Gothic-Regular.ttf`. To see the installed files: `find /usr/share/fonts -name 'VL-Gothic*'`.

## With `tmux` already running

`zutty` reads its settings only when it starts. To move a `tmux` session to a new window:

1. Detach: `Ctrl-b`, then `d`.
2. Close the window and open a new `zutty`.
3. Run `tmux attach`.

## Other font (not tried)

`fonts-wqy-zenhei`, with `Zutty.dwfont: wqy-zenhei`, covers more characters, but some kanji take their Chinese shape.

## See also

- [Bigger terminal text with `zutty`](./zutty_bigger_text.html)
- [Show kanji in `xterm` on Tiny Core Linux 17.x](../tiny_core_linux/xterm_kanji.html)
- [`zutty` user guide](https://tomscii.sig7.se/zutty/doc/USAGE.html), font options
