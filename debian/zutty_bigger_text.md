# Bigger terminal text with `zutty` on Debian 13

## Goal

Get larger text in the terminal on a 4K screen, with an FLTK desktop started by `startx`.

## Experience 1: Find which terminal is running

**Result:** the terminal is `zutty`.

**Explanation:**

- `ps -o comm= -p $PPID` answers `tmux: server` inside `tmux`, which hides the terminal.
- `pstree -s $(tmux display -p '#{client_pid}')` shows the programs above the `tmux` client. It showed `x-terminal-emul` (a truncated name).
- `readlink -f /usr/bin/x-terminal-emulator` gives the real program: `/usr/bin/zutty`.

Note: if `pstree` is not find, `sudo apt search pstree` reveals `psmisc` contains it and `sudo apt install psmisc` installs it.

## Experience 2: Try a bigger font

**Result:** the text is readable.

```bash
zutty -font DejaVuSansMono -fontsize 32
```

**Explanation:**

- The default font, `9x18`, is a small bitmap font. `DejaVuSansMono` is scalable, and `-fontsize` is then its height in pixels.
- If the font is not found: `sudo apt install fonts-dejavu-core`.
- This warning appears and is harmless:

```
Warning: Failed to load double-width font: /usr/share/fonts/X11/misc/18x18ja.pcf.gz: size mismatch, expected px=42, got: 18
```

- It concerns the second font, used for double-width (Chinese, Japanese, Korean) characters. Those show as empty boxes: see [Show kanji in `zutty`](./zutty_kanji.html).

## Experience 3: Keep the setting

**Result:** new `zutty` windows use the bigger font.

Add to `~/.Xresources`:

```
Zutty.font: DejaVuSansMono
Zutty.fontsize: 36
```

Then load it:

```bash
xrdb -merge ~/.Xresources
```

**Explanation:**

- Close the terminal, open a new one, then run `tmux attach` to get the session back.
- Debian loads `~/.Xresources` when the X session starts. With your own `~/.xinitrc`, add the `xrdb` line to it, above the line that starts the desktop.

## Other option: lower the resolution (not tried)

```bash
xrandr
xrandr --output HDMI-1 --mode 1920x1080
```

- The first command lists the outputs and modes. Replace `HDMI-1` with your output.
- On a 4K screen, `1920x1080` uses exactly 2x2 physical pixels per pixel, so it usually looks cleaner than `2560x1440`.
- To keep it, put the second command in `~/.xsessionrc`, or in your own `~/.xinitrc` if you have one.

## About `zutty`

- A terminal for X11, written in C++ by Tom Szilagyi, which draws its text on the GPU with OpenGL ES compute shaders.
- It is a niche choice compared with `xterm` or the desktop terminals.
- `update-alternatives --list x-terminal-emulator` lists the other terminals installed.
- To read: ["How Zutty works"](https://tomscii.sig7.se/zutty), linked from the project page.
