# Spec: WSL

Part of the [specification](Spec).

raterm does not run natively on Windows, and will not (decided on Oct 27,
2026). On Windows, it runs in WSL: a Linux raterm, in a Linux shell, its
window on the Windows desktop through WSLg. Nothing goes further.

## Why not natively

- Rich blocks go through the pty. Windows' own pseudo console (ConPTY, in
  `kernel32`) passes an unknown OSC on at once but the text only when it
  repaints, so a block would land before the command that printed it, and
  it drops kitty and Sixel images. Measured in a Windows 11 virtual
  machine: the first OSC 7117 came out at byte 64, the line written before
  it at byte 65,691. The newer ConPTY of Windows Terminal (`conpty.dll` and
  `OpenConsole.exe`, from nuget.org) keeps everything intact and in order,
  but raterm would have to ship it.
- A native port would be a third view (Direct2D and DirectWrite, WebView2
  blocks), three DLLs to ship next to the binary in an archive per release,
  and no test but by hand in a virtual machine. Those who would use raterm
  on Windows, people who live in a terminal, mostly have WSL already.

## WSL

Tried on Oct 27, 2026, in a Windows 11 virtual machine, with Ubuntu in WSL2
and WSLg: the grid, the shell, Markdown, images, an H.264 video and links
all work, with raterm built for Ubuntu 24.04 and nothing changed.

- **Requirements**: WSL2 with WSLg (Windows 11, or Windows 10 21H2 and
  later); raterm and `rat` installed in WSL as on Ubuntu
  ([Installation](Installation)).
- **Links**: WSL's Ubuntu has no `xdg-open`, and `wslu` is no longer
  packaged. With `xdg-utils` installed and `BROWSER=explorer.exe`,
  `xdg-open` hands links to Windows' default browser. `explorer.exe` only
  ever gets an http, https or mailto URL without spaces, double quotes, backticks nor
  backslashes ([Rich output](Spec-Rich-output)); `cmd.exe /c start` would
  read `&`, `|` and `^`, and is not to be used.
- **Not covered**: PowerShell and cmd. A Windows program started from WSL
  (`powershell.exe`) goes through Windows' own ConPTY, with the reordering
  above.
