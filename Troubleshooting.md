# Troubleshooting

raterm prints its warnings and errors on its standard error: start it from
another terminal to see them.

## The window does not open (Wayland, Nvidia)

The GPU buffers of WebKitGTK's DMA-BUF renderer crash with `Error 71
(Protocol error)` on Wayland with Nvidia drivers. raterm never uses them: it
picks WebKit's fallback renderer, or the DMA-BUF renderer with shared-memory
buffers (`[blocks] renderer` in the [configuration](Configuration)), unless
`WEBKIT_DISABLE_DMABUF_RENDERER` or `WEBKIT_DMABUF_RENDERER_FORCE_SHM` is
already set: make sure neither is set to `0` in your environment.

## Rich blocks look bolder each time (text that smears)

With WebKit's fallback renderer, WebKitGTK 2.54 and later paint transparent
blocks over themselves: their text gets thicker when the image viewer opens,
another block comes into view or the window gets the focus back, and a
selection in a block stays drawn. raterm only uses it for transparent blocks
with `[blocks] renderer = "fallback"`, or with
`WEBKIT_DISABLE_DMABUF_RENDERER=1` in your environment: remove either, set
`renderer = "dmabuf"`, or give blocks an opaque color with
`[blocks] background`.

## The configuration is ignored

If `config.toml` cannot be read, raterm uses the defaults for everything and
prints why, for instance:

```
raterm: /home/you/.config/raterm/config.toml: TOML parse error at line 1, column 1
  |
1 | scrolback = 10
  | ^^^^^^^^^
unknown field `scrolback`, expected one of `shell`, `scrollback`, `bold_is_bright`, ...
```

Unknown keys are errors on purpose. The configuration is read when a window
opens: changes only apply to new windows.

## The font is not used

`font.family` must be the exact name fontconfig knows: other terminals often
accept approximations. Check with `fc-list : family`. For instance, the Nerd
Font version of Ubuntu Mono is `UbuntuMono Nerd Font`, not
`Ubuntu Mono Nerd Font`.

## Some characters are misaligned or look different

Characters missing from your font come from fallback fonts. raterm keeps them
in their cells, but they may overflow them or look different from the rest.
Use a font that covers the characters you need, such as a Nerd Font for
prompt symbols.

## Videos or audio do not play

WebKitGTK plays media through GStreamer. Without the good plugins, only Ogg
plays; without libav, no H.264 nor AAC (most MP4 and M4A files). See
[Installation](Installation).

## rat prints plain text instead of blocks

`rat` only emits blocks when `RATERM` is set. Inside raterm it always is; over
ssh it is not, unless you forward it (`SendEnv RATERM` on the client,
`AcceptEnv RATERM` on the server) or use `rat --force`. Videos and audio are
never sent over ssh.

## A fix does not show up

Open windows keep running the binary they started with: reinstall
(`cargo install raterm`, or `cargo install --path crates/raterm` from a clone)
and open a new window.
