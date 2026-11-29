# PPT Slide Preview

PowerPoint slides in the Windows Explorer preview pane, plus one-key download
of online-only OneDrive / Dropbox files.

This repository only hosts the installers ([Releases](../../releases)) and the
[changelog](CHANGELOG.md); the source code is private.

## Features

- **Slide preview** for `.pptx` files in Explorer's preview pane (Alt+P), as a
  scrollable column or a gallery of several slides per row. Slides appear as
  they are rendered.
- **Zoom:** toolbar in the top-right corner, Ctrl + mouse wheel, or Ctrl + `+`
  / `−` / `0`. Double-click a gallery slide to open it in the column.
- **Click a slide to copy it.** Paste into PowerPoint for an editable slide
  (with its layout and design), or anywhere else as a picture.
- **Copy several slides:** Shift+click selects a range, Ctrl+click adds or
  removes a slide, Ctrl+A selects all, Esc clears. Click **Copy N slides** at
  the bottom of the pane, or press Ctrl+C.
- **Space to download:** in an Explorer file list, Space downloads the
  selected online-only OneDrive / Dropbox files (Explorer never previews
  those), without pinning them, so the sync client can free the space later.
- **Updates itself** in the background.

## Install

1. Download `PptSlidePreview-<version>.msi` from the
   [latest release](../../releases/latest).
2. Double-click it. No administrator rights are needed; it installs for the
   current Windows user only.
   - The installer is not code-signed, so Windows SmartScreen may say
     "Windows protected your PC": choose **More info** > **Run anyway**.
3. Open the preview pane in Explorer (View > Preview pane, or Alt+P) and
   select a `.pptx` file. If Office's preview still shows, close and reopen
   the pane.

Requires 64-bit Windows 10 or 11 on an x64 (Intel/AMD) PC.

## Updates

The app checks this repository at sign-in and every 6 hours and installs new
versions silently. To update right away, open the Start menu and run
**PPT Slide Preview - Check for updates** (from version 0.3.1).

To turn automatic updates off, set the DWORD value `AutoUpdate` to `0` under
`HKEY_CURRENT_USER\Software\PptSlidePreview`.

## Uninstall

Settings > Apps > Installed apps > **PPT Slide Preview** > Uninstall. If
Office is installed, its own PowerPoint preview comes back automatically.
