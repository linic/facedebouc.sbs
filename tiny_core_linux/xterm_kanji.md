# Show kanji in `xterm` on Tiny Core Linux 17.x

## Goal

Read Japanese text in a terminal of Tiny Core Linux. The text console shows kanji and kana as small blocks, and `aterm`, the usual terminal in X, shows other characters: even `française` becomes `franÃ§aise`.

## What works

In X:

```bash
tce-load -wi xterm unifont
cat >> ~/.Xdefaults << 'EOF'
XTerm*locale: false
XTerm*utf8: always
XTerm*faceName: Unifont
XTerm*faceSize: 12
EOF
xterm
```

To test, in the new window:

```bash
echo '漢字 日本語 かな'
```

This is enough to read text. For `tmux` and `vim`, see experience 3.

## Why it doesn't work without settings

- **The console:** its fonts hold 512 characters at most, and Japanese needs thousands. No setting changes that, so it takes a terminal in X.
- **The font:** `unifont.tcz` (11 MB) has kanji, kana and accented letters. Without it, `xterm` draws boxes.
- **The language:** Tiny Core's is `C` unless you change it, and `C` isn't UTF-8. `xterm` follows it, and reads each byte of a kanji as one character.

## Experience 1: options of `xterm`

```bash
xterm -u8 -fa Unifont -fs 12
```

**Result:** the font is right, the characters are wrong: `franÃ§aise`.

```bash
xterm +lc -u8 -fa Unifont -fs 12
```

**Result:** it works.

**Explanation:** `-u8` means UTF-8, but the language of the system wins over it. `+lc` tells `xterm` not to follow that language.

`uxterm`, which comes with `xterm`, is meant to do this by itself. Here it doesn't open: it looks for a UTF-8 language, and Tiny Core has none installed.

## Experience 2: keep the settings

The four lines of `~/.Xdefaults` above are the same options:

| Option | Line in `~/.Xdefaults` |
|--------|------------------------|
| `+lc` | `XTerm*locale: false` |
| `-u8` | `XTerm*utf8: always` |
| `-fa Unifont` | `XTerm*faceName: Unifont` |
| `-fs 12` | `XTerm*faceSize: 12` |

**Result:** `xterm` alone, without options, shows Japanese.

**Explanation:** `xterm` reads this file each time it starts, so open a new window after a change. If `/home` is in RAM, save the file with `filetool.sh -b`.

## Experience 3: a UTF-8 language, for `tmux` and `vim`

The settings above are only for `xterm`. The programs inside it still see the language `C`:

| Program | With `C` | With `fr_CA.UTF-8` |
|---------|----------|--------------------|
| `tmux` | doesn't start: `need UTF-8 locale (LC_CTYPE) but have ANSI_X3.4-1968` | works |
| `vim` | wrong characters | works |
| `vi` (BusyBox) | works | not tried |
| `uxterm -fa Unifont -fs 12` | doesn't open | works |
| `aterm` | wrong characters | wrong characters |

To install a UTF-8 language:

```bash
tce-load -wil getlocale
sudo getlocale.sh
```

1. In the list, check a language that ends with `UTF-8/UTF-8`, with the space bar. It doesn't have to be Japanese: this page was tested with `fr_CA.UTF-8/UTF-8`.
2. Add it to the boot options, on the `APPEND` line of `extlinux.conf`: `lang=fr_CA.UTF-8`.
3. Reboot.

**Result:** `tmux` and `vim` show Japanese in `xterm`. Of the four lines in `~/.Xdefaults`, only the two about the font are still needed. The other two do no harm.

**Explanation:**

- `getlocale.sh` makes an extension, `mylocale.tcz`, and adds it to `onboot.lst`. `getlocale` itself isn't needed after that, so `-l` keeps it out of `onboot.lst`.
- It works in RAM, and needs a lot of it. With 128 MB and two languages checked, memory ran out and one language was missing. With 256 MB and one language, it took 14 seconds.
- On a computer with less, make `mylocale.tcz` on another one. [Du début jusqu'à `tmux`](./debut_a_tmux.html) shows this with a ThinkPad 560Z (in French).

To stay with `C`, `vim` only needs this line in `~/.vimrc`:

```
set encoding=utf-8
```

`tmux` has no such setting: `tmux -u` doesn't start either.

## Other sizes and fonts

- **Bigger:** `-fs 24`. Unifont is drawn on a grid of 16 pixels, which is size 12 here, so 12, 24 and 36 are the sharp sizes.
- **Smoother letters:** two fonts, as with `zutty`. `-fd` is the font for double-width characters:

```bash
tce-load -wi dejavu-fonts-ttf
xterm +lc -u8 -fa 'DejaVu Sans Mono' -fd Unifont -fs 12
```

- **`wqy-zenhei-fonts-ttf.tcz`** (8 MB) has Japanese too, but its letters are too far apart in `xterm`.

## What still doesn't work

- `ls` shows `???.txt` for a file named `日本語.txt`, in any language. It's BusyBox's `ls`: the file's name is right, and `echo *` shows it.
- Unifont doesn't draw the tilde of the phonetic alphabet's nasal vowels: `bɔ̃` looks like `bɔ`.
- Typing Japanese needs an input method (not tried).

## Tested with

Tiny Core Linux 17.1 x86, `Xvesa`, `xterm` 399 and `unifont` 12.1.03, in QEMU on an emulated 486, not on a real computer. `xterm` with Unifont used 13 MB of RAM, and `aterm` 3 MB.

## See also

- [Show kanji in `zutty` on Debian 13](../debian/zutty_kanji.html)
- [`xterm` manual](https://invisible-island.net/xterm/manpage/xterm.html), options and resources
- [`espeak-ng-tcz`](https://gitlab.com/linichotmailca/espeak-ng-tcz), which reads Japanese aloud: `make film` shows it in this terminal
