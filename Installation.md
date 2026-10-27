# Installation

raterm runs on Linux, on X11 and Wayland, and on macOS; on Windows, in WSL.
It is developed and tested on Arch Linux; the macOS view is tried by hand on
a Mac.

## Dependencies

On Linux:

- **WebKitGTK 4.1**, the web engine raterm shows rich blocks with (it brings
  GTK 3, which draws the text).
- **GStreamer plugins**, for videos and audio only: WebKitGTK plays media
  through GStreamer, and the base plugins alone only read Ogg (Theora, Vorbis,
  Opus). `good` adds MP4 and WebM (and VP8/VP9), WAV, FLAC and MP3, `libav`
  adds H.264 and AAC, the codecs of most MP4 and M4A files.
- **Rust** 1.89 or later, to build it. Install it with
  [rustup](https://rustup.rs): the packaged Rust of some distributions, like
  Ubuntu 24.04, is too old.

```sh
# On Ubuntu
sudo apt install build-essential pkg-config libwebkit2gtk-4.1-dev gstreamer1.0-plugins-good gstreamer1.0-libav

# On Arch Linux
sudo pacman -S webkit2gtk-4.1 gst-plugins-good gst-libav
```

On other distributions, install the WebKitGTK 4.1 development files and the
GStreamer good and libav plugins under their local names.

On macOS, the system's WebKit plays videos and audio itself: Rust (1.89 or
later, from [rustup](https://rustup.rs)) and the Xcode command line tools
(`xcode-select --install`) are enough. The background image
(`[background] image`) is not drawn on macOS yet.

On Windows, raterm does not run natively ([WSL](Spec-WSL)): it runs in
WSL2, whose WSLg shows its window on the Windows desktop (Windows 11, or
Windows 10 21H2 and later). In WSL's Ubuntu, install it as on Ubuntu, plus
`xdg-utils`, and have links open in Windows' default browser:

```sh
sudo apt install xdg-utils
echo 'export BROWSER=explorer.exe' >> ~/.profile
```

## Installing

From crates.io (`raterm-rat` installs the `rat` command):

```sh
cargo install raterm raterm-rat
```

Or the latest version, from a clone:

```sh
git clone https://github.com/tforgione/raterm
cd raterm
cargo install --path crates/raterm
cargo install --path crates/rat
```

Both binaries land in `~/.cargo/bin`, which must be in your `PATH`, including
the `PATH` your desktop session gives to application launchers (it may differ
from your shell's).

## Desktop entry and icon

On Linux, `extra/raterm.desktop`, in the repository, declares raterm as a terminal
emulator for application launchers, with the icon `extra/raterm.png`:

```sh
git clone https://github.com/tforgione/raterm
cd raterm
cp extra/raterm.desktop ~/.local/share/applications/
cp extra/raterm.png ~/.local/share/icons/hicolor/256x256/apps/
```

The window class is `raterm`, which window managers can match in their rules
(for instance `windowrule` in Hyprland).

## Updating

Reinstall with the same `cargo install` commands (from crates.io, a new version
only installs once published). Open windows keep running the
binary they started with: a fix only applies to windows opened afterwards.
