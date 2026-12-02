# QuickMarkPDF Changelog

## v5.1.0 — 2026-12-02

### Bug fixes

- Fixed the PDF preview resetting zoom when switching pages. It now keeps the manually chosen scale across pages of different sizes.

## v5.0.0 — 2026-11-23

### Features

- Markdown files can now contain HTML. A safe subset is shown (and exported to PDF) as HTML: text formatting (`<b>`, `<i>`, `<mark>`, `<sub>`, `<sup>`, `<kbd>`, ...), `<br>`, links, images with `width`/`height`/`align`, tables, `<details>`/`<summary>`, `<div align="center">`, headings, lists, ruby, and so on. Anything outside the allow-list is dropped without being shown as text: scripts, frames, forms, `style`, event handlers, and the `class`/`id`/`name` attributes. HTML comments are hidden. HTML inside code blocks and inline code is still shown as text. Images must be `http(s)` or base64; images with a relative path are not displayed. See the specification ("Raw HTML in Markdown") for the full list.

### Security

- Fixed a flaw where a crafted Markdown file could run script inside the app and, after a PDF was opened, write image files to arbitrary folders. The Markdown renderer now only produces allow-listed tags and URL schemes, the UI page has a Content-Security-Policy, and the app ignores messages that do not come from its own page, cancels navigation to other sites, and opens only `http(s)` and `mailto:` links in the default app.
- Image export rejects file-name prefixes that contain path characters, rejects relative and device-path folders, limits the resolution to 1-1200 dpi, and asks for confirmation before using an unconfirmed folder or overwriting a file.
- Saving PDFs that include password-protected sources now warns that the encryption is not kept, and does not offer to overwrite the original.
- DevTools and the browser shortcut keys are disabled. The WebView2 profile moved to `%LOCALAPPDATA%\QuickMarkPDF\WebView2` (the saved settings are copied over once).
- `pdfium.dll` is loaded from the exe's own folder by full path. Passwords are wiped from memory after use. Overwrite-saving writes a temporary file and replaces the original only when that succeeds. Page rendering and image export have size limits.
- Release builds carry a build provenance attestation, and downloaded build dependencies are verified by SHA-256.

### Bug fixes

- Fixed rendering and text extraction failing for password-protected PDFs even after they were opened with the password.
- Fixed the preview and the text layer showing the old content after pages were reordered and the source file was overwritten.

### Changes

- Updated bundled libraries: pdfium 153.0.8009 to 160.0.8165, WebView2 SDK 1.0.2903.40 to 1.0.4370.26, Mermaid 11.15.0 to 11.17.2 (MathJax stays at 3.2.2).
- Added a weekly check that compares the bundled library versions with the latest upstream releases.

## v4.3.0 — 2026-10-27

- Improved Markdown preview background styling: removed redundant card borders and shadows in favor of a clean, flat design matching the dark theme, and fixed the background being cut off when scrolling vertically.

## v4.2.0 — 2026-10-14

- Added page breaks in Markdown. Put `<div style="page-break-before: always;"></div>` or `<div class="page"></div>` on a line of its own and the PDF export breaks the page there.
- Fixed horizontal rules (`---`) being completely invisible in the exported PDF.

## v4.1.0 — 2026-10-14

- Fixed Markdown table borders becoming invisible when exporting to PDF.

## v3.3.1 — 2026-09-20

- Fixed the project restructure, build/package paths, and release verification.

This file records the major changes in each public version.

## Versioning rules

- First digit (for example, `1.0.0` to `2.0.0`): new features
- Second digit (for example, `1.0.0` to `1.1.0`): bug fixes
- Third digit (for example, `1.1.0` to `1.1.1`): other changes, such as documentation updates

## v3.3.0 (2026-09-14)

### Bug fixes

- Fixed an issue where Ctrl+mouse wheel or browser zoom keyboard shortcuts (Ctrl++, Ctrl+-, Ctrl+0, etc.) zoomed the entire UI, distorting toolbar icons and thumbnail layouts. Browser-level zooming has been disabled, restricting Ctrl+wheel zoom strictly to the active PDF preview canvas.
- Fixed an issue where opening very large Markdown files (100MB+) caused heavy memory pressure or freezing. Implemented streaming chunk reading for files >=2MB (loading an initial 5,000 lines instantly) along with a "▼ Load more (+5,000 lines)" button to fetch subsequent chunks on demand. Also added a bypass for math syntax protection when no `$` symbols are present, dramatically speeding up Markdown rendering.
- Fixed slow preview/thumbnail display right after opening a PDF with many pages. All thumbnail `render_page` requests used to fire at once on open, and since the C++ side processes them one at a time on the UI thread, the preview itself was delayed proportionally to the page count. The preview is now requested first, and thumbnails are requested one by one via `IntersectionObserver` only as they actually scroll into view.

### Changes

- Improved right-click menu behavior in the preview pane: after panning via right-click and drag, releasing the mouse button no longer accidentally opens the context menu. The context menu is now triggered exclusively on short, stationary right-clicks (<400ms).
- Bundled the UI (`index.html`, Mermaid.js, MathJax) inside the exe as RCDATA resources, removing the external-file dependency. `index.html`/`vendor/` are no longer needed at runtime -- `QuickMarkPDF.exe` now runs with just `pdfium.dll` and `WebView2Loader.dll` alongside it (also dropped from the distribution ZIP).

## v3.2.0 (2026-08-30)

### Features

- Added drag-and-drop opening: dropping a PDF or Markdown file from Explorer onto the window opens it, whether or not a document is already open (an already-open session appends the dropped file, matching the menu's "Open" behavior exactly). Dropping onto the thumbnail list no longer conflicts with the existing thumbnail-reorder drag.

## v3.1.0 (2026-08-30)

### Bug fixes

- Fixed the main window failing to reappear on the primary monitor after being moved to a second display that was later disconnected: the saved window position was restored unconditionally, even when it no longer intersected any currently connected monitor, leaving the window running (visible in the taskbar) but off every live desktop. The saved position is now discarded in favor of the default when this happens.
- Reduced the default window size from 1280x820 to 1024x768 so it fits comfortably on smaller displays out of the box.

## v3.0.0 (2026-08-29)

### Features

- Added a "Extract text" right-click menu item: choose all pages, a typed page range (e.g. "1,3,5-8"), or the page currently shown in the preview, then save the extracted text as a .txt file via a "Save As" dialog. Text is read in top-left-to-bottom-right order, reusing the existing pdfium-based line-box text extraction (`PdfBackend::get_text_layout`) that already backs the preview's text-selection layer; runs on the same visual row are grouped and joined left-to-right so bullet/numbered-list markers stay attached to their line where the source PDF exposes them as real text objects.

## v2.2.1 (2026-08-28)

### Features

- Added text selection and copy on the PDF preview: a transparent text layer, built from line-level bounding boxes pdfium's text-extraction API returns, is overlaid on the rendered page image, enabling standard browser drag-selection and Ctrl+C copy. Enabled by default; a "Switch to crop-area selection" item on the right-click menu switches the left-drag back to the existing crop-selection behavior (reverts to text-selection whenever a page is reopened). MathJax equations and scanned-image PDFs have no selectable text where no text objects exist.
- Added a Japanese/English UI language toggle button at the right end of the menu bar. Every UI string — toolbar, menus, modals, status messages — as well as native dialogs on the C++ side (save confirmation, password prompt, etc.) now switch language. The JS side persists to `localStorage` and the C++ side to the registry, independently, kept in sync via a dedicated message on every toggle.

### Performance

- Made the preview's render resolution dynamic instead of a fixed 900px width: a page opens at 900px right away for responsiveness, then re-renders at the actual on-screen pixel count once zooming settles, fixing blurry text at high zoom levels.

### Bug fixes

- Fixed switching between text-selection and crop-selection mode leaving the previous mode's selection (a text highlight, or a crop rectangle) visible on screen.
- Fixed the thumbnail panel's Up/Down arrow-key page switching no longer working when the panel had focus. It relied on an unguaranteed browser behavior (implicitly focusing a scroll container on click); a thumbnail click now explicitly focuses the panel instead.
- Fixed the app icon not appearing in the window's titlebar/taskbar. The window class registration never set `hIcon`/`hIconSm` — the icon embedded in the .exe's own resources (what Explorer shows) is a separate thing from the running window's own icon, which must be loaded and set explicitly.

### Design

- Refreshed the app icon: a large "PDF" label in front, with a "Q" (the Quick app series' shared motif) overlaid on the document icon.

## v1.2.1 (2026-08-27)

### Features

- The thumbnail panel now switches pages with the Up/Down arrow keys when it has focus, instead of just scrolling the panel.

### Performance

- Sped up opening PDFs (and the file-association double-click launch, which goes through the same code path) by caching the currently-open PDFium document per source file, instead of re-reading and re-parsing the whole file from disk on every single page thumbnail/preview render.

### Documentation

- Brought the About dialog in line with the Quick app series specification: app name, a cyan version line, a divider, bracketed "[Development environment]" / "[Author]" sections, the author's circular badge image, and a cyan glow border on the card.
- Documented the new Up/Down shortcut in the in-app Help dialog and in `document/spec.md` / `spec_jp.md`.

## v1.1.0 (2026-08-21)

### Bug fixes

- Fixed the right-click context menu rendering outside the window when opened near the bottom/right edge (e.g. the last page of a long thumbnail list) — it now clamps to stay fully visible.
- Fixed Markdown-to-PDF export: heading text (h1-h6) rendered near-invisible (light gray on white) in the exported PDF because the dark-theme heading color wasn't overridden by the print stylesheet.
- Fixed Markdown-to-PDF export producing only 1 page regardless of document length: `html`/`body`'s `height:100%; overflow:hidden` (needed for the app's own chrome) was clipping print output to a single viewport-height page. The print stylesheet now lets content grow to its natural height. Verified with a 40-section test document exporting to 14 pages.

### Documentation

- Unified README, `document/`, distribution readme, HISTORY, and LICENSE to the Quick app template: C++/WebView2 is the shipped product, Python is an evaluation prototype, UI is Japanese-only, and third-party redistributions (PDFium, WebView2 Loader, Mermaid, MathJax) are listed.
- Stated in user-facing docs that the app is free, with no ads, no donation requests, and no paid features.

## v1.0.0 (2026-08-21)

### Native (C++/WebView2) — now the shipped product

- Completed the second C++/WebView2 port to feature parity with the Python prototype: page split, PNG/JPEG image export with crop, keyboard shortcuts, right-click menu, Markdown preview mode (with Mermaid diagrams and MathJax math), Markdown-to-PDF export, and a PDF+Markdown mixed-selection guard.
- `python/` (PySide6) is now a development-time evaluation prototype only; it is not distributed.

### Design

- Switched to the Modern Dark / Glassmorphism theme shared with QuickDiskBench/QuickFolderSize.
- New application icon.
- Added an in-app Help menu (usage guide and keyboard shortcuts) and an About dialog.

### Documentation

- Rewrote README.md / README_jp.md to reflect the native version as the shipped product.
- Added `document/spec.md`, `spec_jp.md`, `about.md`, `about_jp.md`.
- Rewrote `dist/documents/readme.txt` / `readme_jp.txt` to cover the native distribution and full usage, including how Save behaves with multiple files open (merges them into one new PDF).

## Unreleased (2026-08-18)

### GUI

- Refreshed the PDF editing core and UI.
- Added page tagging, thumbnail reordering, Markdown preview, and background processing improvements.

### Documentation

- Adopted the Quick app shared document and distribution structure.

