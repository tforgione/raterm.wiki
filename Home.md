<p align="center">
  <img src="https://git.tforgione.fr/tforgione/raterm/wiki/raw/raterm.png" alt="raterm" width="160">
</p>

# raterm

raterm is a terminal emulator for Linux, written in Rust, that draws its text
with GTK and shows rich blocks with WebKit. It behaves like a regular terminal (colors, scrollback, vim, htop, ssh),
and programs can also insert rich blocks at the cursor: rendered Markdown,
HTML, SVG, images, videos and audio. Its companion tool `rat`, a pun on `cat`, shows a
file as a rich block.

```sh
rat report.md      # a rendered Markdown block, wide tables included
rat photo.png
rat clip.mp4
```

## Pages

- [Installation](Installation): dependencies, building, the desktop entry
- [Usage](Usage): command line options, shortcuts, selection, search, links, images, videos and audio
- [Configuration](Configuration): `config.toml` and `user.css` reference
- [Rich output](Rich-output): the escape sequence, `rat`, emitting blocks from your own scripts
- [Architecture](Architecture): how raterm works inside, and why
- [Troubleshooting](Troubleshooting): known problems and their fixes
- [Development](Development): tests and conventions
