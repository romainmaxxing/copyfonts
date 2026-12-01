# CopyFonts

Fancy Unicode text, big letters, translators, symbols, kaomoji and text art. Copy, paste, done.
On the web at **https://copy-fonts.com**, and in your terminal.

```
$ copyfonts "CopyFonts" -s boldScript
𝓒𝓸𝓹𝔂𝓕𝓸𝓷𝓽𝓼
```

| | |
|---|---|
| **88 text styles** | cursive, bold, gothic, bubble, small caps, upside down, glitch, strikethrough, world scripts, decorated… |
| **Translators** | Morse code (with sound on the site), binary, Wingdings, both ways |
| **Big letters** | ASCII big text in 8 looks, giant emoji letters |
| **5,600+ symbols** | 53 groups: hearts, stars, arrows, box drawing, math, zodiac, Greek, Japanese, Braille… |
| **1,250+ kaomoji** | 56 moods, plus a lenny face builder |
| **Text art** | 207 ASCII drawings, 554 one-line arts, 87 emoji pixel drawings |
| **Decoration** | 983 emoji combos, 369 dividers, 243 frames, text boxes, nickname generator |
| **Invisible characters** | blank names and empty messages |

No account. The CLI works offline and never sends anything. The website makes the styles in your browser; for anonymous stats it records page views, likes and, when you copy something, what you typed and what you copied (kept 90 days).

## Install the CLI

```sh
curl -fsSL https://copy-fonts.com/install.sh | sh
```

One file in `~/.local/bin/copyfonts` (change it with `COPYFONTS_DIR`), Node.js 16+, no dependencies.
Uninstall: `rm ~/.local/bin/copyfonts`.

## Use

```sh
copyfonts "your text"                  # every style at once
copyfonts "your text" -s cursive       # one style (copyfonts styles lists them)
echo "hello" | copyfonts -s gothic     # from a pipe
copyfonts nick "Neo"                   # stylish nickname ideas
copyfonts big "GG" -f block            # big ASCII letters
copyfonts banner "GG" -e 🔥 -b ⬛ -c    # giant emoji letters, copied to the clipboard
copyfonts morse "SOS"                  # translators: morse, binary, wingdings (-d decodes)
copyfonts kaomoji love -r -c           # one random face from a mood, copied
copyfonts lenny                        # a random lenny face
copyfonts symbols arrows               # → ⇒ ➜ …
copyfonts combos cottagecore           # 🍄🧺🌿 …
copyfonts ascii cat                    # a drawing (ascii alone lists them)
copyfonts frame "Neo" gamer            # your text in frames
copyfonts blank 3 -c                   # 3 invisible characters
copyfonts search heart                 # find anything in the library
```

Every library command lists its groups when called without one. `-n` limits the output, `-r` picks one random item,
`-c` copies the result (pbcopy, wl-copy, xclip, xsel or clip.exe). `copyfonts --help` shows everything.

## License

MIT
