# Changelog

What changed in each version of PPT Slide Preview. Installed copies update
themselves; the installers are on the [Releases](../../releases) page.

## 0.5.2 - 2026-12-02
### Improved
- Check for updates is now in the preview's settings (the gear icon), instead of the Start menu.

## 0.5.1 - 2026-12-02
### Improved
- Previewing a file no longer takes the keyboard: the arrow keys keep moving through the files in Explorer. Click into the preview to scroll it with the keyboard or to use its shortcuts.

## 0.5.0 - 2026-12-01
### New
- Copy without master: a toggle in the toolbar copies slides with their master merged in. Logos and backgrounds become part of the slide and theme colours become fixed colours, so slides keep their look when pasted into another template. Slide numbers and copyright lines are left out. Ctrl+Shift+C makes the other kind of copy.
- Settings (gear icon): version number, copy without master, whether to also copy a picture, and whether to include the master's unused layouts and images.
- The preview follows Windows dark or light mode.
### Improved
- Copied slides are much smaller: they bring only the layouts they use (a setting brings the whole master back).
- The toolbar, menus and section titles are sized for scaled displays, and toolbar buttons show what they do.

## 0.4.3 - 2026-12-01
### New
- Slides are drawn with the fonts embedded in the presentation, so decks with brand fonts look right even when the font isn't installed.
### Improved
- Slide rendering looks closer to PowerPoint: shadows, glows and reflections; 3-D bevels, extrusions and materials; WordArt text effects; gradient, pattern and custom-dash outlines; picture transparency, brightness/contrast and colour effects; tiled picture fills.
- Charts: scatter and bubble charts, axis titles, legends and trendlines.
- Text: multi-column text boxes, tab sizes, East Asian line breaking, highlight and underline colours, rotated and clipped text.
- Tables: table backgrounds and shadows, right-to-left tables.
### Fixed
- Slides are shown in the order the presentation lists them.
- Slide numbers follow the presentation's starting number.
- Slide and layout colour mappings are applied.

## 0.4.2 - 2026-11-29

### Improved
- Updates install without a command window flashing up.
- The "Check for updates" Start menu entry and the entry in Installed apps
  have an icon.

### Fixed
- Some slides could look slightly different from one preview to the next (a
  title shifted, a bullet missing). They now render the same way every time.

## 0.4.1 - 2026-11-29

Maintenance release, no visible changes. (The rendering fix first announced
here is in 0.4.2.)

## 0.4.0 - 2026-11-29

### New
- Slide sections: in decks that use sections, the gallery groups slides under
  a title bar per section (name and slide count). Click a bar to collapse or
  expand that section; Ctrl+click, or the new first toolbar button, collapses
  or expands them all.

### Improved
- Slide rendering is closer to PowerPoint: charts (bar order, axis ranges,
  missing data points, theme colours in bar and pie charts), bullets and
  indents, line spacing, gradients, tables, subtitles, symbol-font bullets and
  previews of embedded objects.

### Fixed
- Photos now appear with the same orientation as in PowerPoint.

## 0.3.1 - 2026-11-28

### New
- Select several slides: Shift+click selects a range, Ctrl+click adds or
  removes a slide, Ctrl+A selects all, Esc clears. **Copy N slides** (or
  Ctrl+C) copies them: PowerPoint gets all the slides, other apps one picture
  with the slides stacked.
- Start menu entry **PPT Slide Preview - Check for updates** installs a new
  version right away.

### Improved
- The "Slide copied" message is bigger and appears over the copied slide.

## 0.3.0 - 2026-11-28

First public release.

- Slide preview for `.pptx` files in the Explorer preview pane, as a column
  or a gallery, with zoom (toolbar, Ctrl + mouse wheel, Ctrl + `+` / `−` /
  `0`).
- Click a slide to copy it: pastes into PowerPoint as an editable slide,
  elsewhere as a picture.
- Space in an Explorer file list downloads the selected online-only OneDrive
  / Dropbox files.
- Per-user install (no administrator rights); updates itself.
