# APP_SPEC.md — Image Counter / 画像カウンター

## 1. Product identity

- **Name:** Image Counter / 画像カウンター
- **Version:** 1.0.4
- **Repository:** `ttomohisa/htmlapps-image-counter`
- **Distribution:** `dist/index.html`, `dist/index.self-extract.html`, and the tracked readable alias `image-counter.html`
- **Purpose:** Count objects in one or more photos manually by placing point or rectangle markers, without automatic recognition or uploads.
- **Primary users:** People doing inventory, part counting, inspection, field surveys, photo-based checks, and any task where double-counting or losing the current position is a problem.

## 2. Product principles

1. **Manual counting first.** The app does not guess with AI. A count is created only by explicit user action.
2. **Local-first.** Images, markers, notes, drafts, and exports stay in the browser. Runtime network access is blocked with `connect-src 'none'`.
3. **Fast repetitive work.** Undo/Redo, category switching, current-category emphasis, and mobile controls must remain reachable while counting.
4. **Editable source data, read-only sharing.** The main app edits projects. Exported viewer HTML is read-only, but can be imported back into the main app to resume editing.
5. **Single HTML.** The normal and self-extracting builds must work as self-contained browser apps.

## 3. Core workflow

1. Add one or more images, or open the camera.
2. Choose **Point**, **Rectangle**, or **Move** mode.
3. Choose the marker type currently being counted.
4. Place point markers by tapping/clicking, or rectangle markers by dragging around an object.
5. Select an existing marker only when it needs editing.
6. Move markers; resize selected rectangles from their corner handles; change type or delete from the contextual marker controls.
7. Correct image visibility if needed with brightness, contrast, grayscale, and 90° rotation. The original image data remains unchanged.
8. Mark each image complete and continue to the next unfinished image.
9. Review project-wide totals and per-type totals.
10. Export a read-only viewer HTML or a ZIP containing CSV files with optional annotated JPEG images.

## 4. Functional requirements

### Images and camera

- Accept one or multiple image files.
- Maximum 30 images per project.
- Maximum 35 MB per input image and 220 MB per in-memory project.
- Support drag-and-drop and clipboard image paste on desktop.
- Support live camera capture through `getUserMedia()` when available.
- Closing the camera dialog or leaving the page invalidates pending camera starts and stops tracks; late results cannot restart capture. Playback errors also release the acquired stream.
- Show a post-capture review with **Retake**, **Use this photo**, and **Use & capture next** before adding a camera image.
- Fall back to the device camera/file input when live camera access is unavailable.

### Marker modes

- **Point:** one tap/click creates one count.
- **Rectangle:** one drag creates one count and stores normalized `x`, `y`, `w`, and `h`.
- **Move:** pans the image without adding counts.
- New markers must not immediately open editing controls.
- Selecting an existing marker shows type-change, needs-review, and delete controls.
- Needs-review is an independent boolean flag on a marker; it must not alter marker type, numbering, or count.
- Flagged point and rectangle markers show a small amber `!` badge and can be unflagged from the same contextual control.
- Existing point and rectangle markers can be moved.
- Selected rectangles show four resize handles and can be resized after creation.
- A cancelled pointer action discards a pending point/rectangle or restores the moved/resized marker geometry and prior completion state. It must not add history, clear redo, update the project timestamp, or schedule an autosave. Starting a two-pointer pinch abandons an in-progress marker edit in the same way; extra pointers and late cancelled-pointer events cannot commit it.
- The most recently added marker is visually emphasized briefly.
- Marker numbering is **per marker type**, while project/image totals remain independent.

### Types and visibility

- The first type uses `#d15c52` by default.
- Types are switchable directly from the translucent dock along the lower edge of the canvas.
- Desktop numeric keys `1`–`9` select the corresponding type.
- Users can add, rename, recolor, hide/show, and delete types.
- Committing a type name normalizes the existing input without replacing dialog controls, preserving forward/reverse Tab navigation. Hide/Show updates its existing button and translated label/icon without taking focus from another control or dialog.
- Each type has its own marker visibility toggle.
- A global marker visibility toggle hides/shows all marker overlays without deleting data.
- Marker numbers can be shown/hidden.
- Marker size and opacity are configurable.

### Image correction

- Brightness.
- Contrast.
- Grayscale amount.
- 90° left/right rotation.
- Reset corrections. Resetting reopens a completed image; Undo/Redo restores corrections and completion together.
- Corrections are non-destructive and must be preserved in drafts, viewer HTML, JPEG export, and CSV metadata.

### Multi-image project

- Show image thumbnails with per-image count and completion state.
- Preserve capture-time metadata: prefer JPEG EXIF DateTimeOriginal/DateTimeDigitized, fall back to the source file timestamp, and use the actual capture time for in-app camera photos.
- Allow Left/Right arrow keys to move to the previous/next image when focus is not in an editable field or modal dialog.
- Navigate previous/next and jump directly to any image.
- Mark an image complete from the upper-right area of the canvas.
- Provide **Next incomplete** navigation.
- Editing a completed image makes it in-progress again when count data or image correction changes.
- Show project-wide total marker count, completed image count, needs-review count, and per-type totals.
- An image with one or more needs-review markers cannot be marked complete; the UI must state how many review items remain.

### Undo / Redo

Undo and redo must cover marker creation, deletion, movement, rectangle resize, type changes, visibility/display changes where appropriate, image completion, and supported image correction changes.

Undo/Redo must schedule autosave of the restored state, just like direct edits. Empty history stacks do not schedule a save.

### Local draft and storage

- Auto-save project state in IndexedDB.
- The previous-work offer belongs to the start screen. Accepting photos, a sample, viewer HTML, or a restored draft retires it; cancelled selection, malformed imports, and initial-image decode failures leave the previous work available.
- Stage viewer parsing and initial image decoding before replacing the active project. Delayed startup/restore reads or older viewer imports cannot replace newer accepted work.
- Re-render previous-work image/marker counts and timestamps in the selected language.
- Show current project data size, saved draft size, and available browser storage when available.
- Default to compressing the **draft copy only** to WebP to reduce local storage usage.
- Allow draft WebP quality adjustment.
- Restoring a compressed draft must preserve logical image dimensions, markers, categories, notes, completion state, and adjustments.

## 5. Export requirements

### Read-only viewer HTML

- One self-contained HTML file.
- Optional WebP compression for embedded viewer images with adjustable quality.
- Read-only presentation optimized for reviewing results, not editing.
- Project total, image count, completed image count, needs-review count, and per-type totals at the top.
- Image thumbnails and image navigation. Rapid navigation commits only the latest decoded image together with its markers and metadata. Decode failures keep the previously displayed image/state, report a localized error, and allow retry or another selection; current JPEG download stays disabled until an image has loaded.
- Structured current-image information: filename, captured time and its source, image dimensions, original format/size, completion status, count, and needs-review count.
- A visually separate Comment card with a comment icon and the image note.
- Previous/Next controls, thumbnails, and Left/Right arrow-key navigation without unexpected vertical page jumps.
- Global marker and number visibility controls.
- Per-type visibility controls.
- Marker numbering remains per type.
- Display image corrections and point/rectangle markers, including needs-review badges.
- Download the current annotated image as JPEG. Show a confirmation dialog before the download starts.
- Download `markers.csv`, `summary.csv`, and all annotated JPEG images as one ZIP. Show a confirmation dialog before the download starts.
- Embed sufficient project JSON so the viewer HTML can be imported by the main app to continue editing.

### CSV + optional JPEG ZIP

- The editor export card has an accessible **Include annotated JPEGs** checkbox, checked on a fresh page load. Its choice stays only in the current page session, including export-dialog close/reopen and language changes; it is not saved in project settings, drafts, or viewer data.
- Checked preserves the existing ZIP layout, JPEG names and rendering. Unchecked emits exactly `markers.csv` and `summary.csv`, without image decoding, canvas work, JPEG encoding, or viewer compression.
- Both modes use the same CSV serializers, UTF-8 BOM, CRLF rows, escaping, column order, original-image coordinates, and counts, including hidden markers/types. The editable output filename and sanitization are shared.
- Exported viewer HTML keeps its existing CSV + JPEG ZIP behavior.

Default ZIP layout (omit the entire `images/` directory for CSV-only):

```text
result.zip
├─ markers.csv
├─ summary.csv
└─ images/
   ├─ 01-counted-....jpg
   ├─ 02-counted-....jpg
   └─ ...
```

`markers.csv` includes at least:

- image index / id / name / completion / note
- captured timestamp and capture-time source (`image_captured_at`, `capture_time_source`)
- original image width / height
- brightness / contrast / grayscale / rotation
- marker id
- marker shape (`point` / `rect`)
- needs-review boolean (`needs_review`)
- global number within the image
- number within the marker type
- category name / id
- normalized x/y and normalized rectangle width/height
- pixel x/y and rectangle width/height

`summary.csv` contains per-image, per-type, and project-level counts plus `review_count`.

## 6. UI / UX requirements

- Smartphone usage is a first-class workflow, not a reduced desktop layout.
- Mobile must avoid horizontal page scrolling at 390 px and remain usable from 320 px upward.
- Mobile top controls clearly show **Point / Rectangle / Move**.
- The canvas includes a low-profile translucent type-switching dock along its lower edge, showing type color/name/count and allowing one-tap switching without leaving the image. The dock can be minimized to a small corner control when it covers something that must be counted.
- On smartphone widths, the old duplicate type-switching area below the canvas is hidden; type management remains available from the canvas `+` button and the fixed bottom bar.
- Type switching is one tap.
- Mobile fixed bottom controls prioritize **Undo / Redo / Add image / Add or manage type / Export**.
- Undo/Redo must be easy to reach on both desktop and mobile.
- The complete-image control sits around the upper-right of the canvas.
- Needs-review state must be visible in the marker, image list/current-image status, and project summary without turning it into a separate marker type.
- Advanced display settings remain discoverable but do not dominate the counting workflow.
- Destructive actions use confirmation where data loss is meaningful; single-marker deletion is immediately undoable.
- Keyboard focus is visible and motion respects `prefers-reduced-motion`.
- Header language and Help controls remain visible and reachable from 320 px upward; the title can truncate while the version and action controls retain space.
- Help is titled **使い方と注意事項 / How to use & notes**. A non-shrinking header and flexible, scrollable body share the dialog height, keeping the final paragraph reachable on short screens. Native Escape, Close button, backdrop dismissal, and the modal background-scroll lock remain available. The redundant language-switch/close-instructions paragraph is not displayed.
- At widths up to 760 px, hide the Help Build info section and page footer; retain both on wider screens. An expanded desktop Build info section must not clip Help after resizing. Keyboard activation of desktop Build info must not dismiss Help.
- At widths up to 760 px, the start card uses a compact, left-aligned introduction, full-width stacked photo/camera actions and a separate two-column row for import/sample (stacked up to 380 px). Hide desktop-only drop/paste instructions on mobile. Keep the start screen free of bottom-bar space when no workspace is open.
- After Types or Export closes across a desktop/mobile layout change, a hidden or wholly offscreen paired opener can yield focus to its visible desktop/mobile counterpart. This applies only while focus remains on the recorded opener, BODY, or inside that now-closed dialog; a reopened dialog, another modal, or unrelated focused control keeps ownership. Other launchers and ordinary native Tab/BODY stops remain unchanged.
- Japanese/English switching updates accessible labels, tooltips, camera preview alternative text, confirmation buttons, and dynamic type controls without changing project values or unfinished type-name input.

## 7. Privacy and network

- No upload server.
- No account.
- No analytics or telemetry.
- No runtime CDN or remote font.
- CSP includes `connect-src 'none'`.
- Camera input is handled locally by browser media APIs.

## 8. Browser target

Current stable desktop and mobile Chromium, Safari, and Firefox where the used browser APIs are available. Live camera behavior depends on browser permission and secure-context requirements; device camera/file fallback remains available.

## 9. Non-goals for v1.0.0

- Automatic / AI object detection.
- OCR-based counting.
- Cloud collaboration or shared server projects.
- XLSX export (planned for a later version).
- Automatic duplicate-marker detection.

## 10. Acceptance criteria

- `src/index.template.html` contains each build placeholder exactly once.
- `build-standalone.bat` / `build-standalone.ps1` can generate the normal and self-extracting builds on the template's supported Windows environment.
- `dist/index.html` contains no unresolved build placeholders or external runtime URLs.
- CSP blocks runtime network access.
- Self-extract payload restores `dist/index.html` byte-for-byte.
- Default builds synchronize `image-counter.html` with the readable output; custom output builds do not change the alias.
- Repository checks fail when the tracked alias differs from a fresh readable build, ignoring only the build manifest timestamp.
- Point marker add/select/move/delete works.
- Rectangle add/select/move/resize/delete works.
- A new marker does not show editing controls until selected later.
- Per-type numbering and category switching work.
- Multi-image totals, needs-review totals, and completion state work.
- Needs-review can be toggled on both point and rectangle markers; completion is blocked until current-image review flags are cleared.
- Camera capture presents a review before image acceptance.
- Draft size/compression controls work when IndexedDB storage is available.
- Image corrections persist into viewer/export data.
- Default app ZIP and viewer ZIP contain CSV + JPEG images with needs-review flags preserved in CSV and annotated images; unchecking the editor image option produces a two-CSV ZIP with identical CSV bytes.
- Cancelled point, rectangle, move, and corner-resize actions leave counts, geometry, completion, history, redo, and autosave unchanged at 0/90/180/270 degrees in portrait and landscape. Normal release remains undoable.
- Repository checks run camera, pointer/cancellation, ZIP, language, restore-ownership, Help/header, type-dialog focus, and paired-dialog return regressions against source, readable, root-alias, and self-extract payload variants.
- Viewer can download current JPEG and ZIP.
- Viewer HTML can be imported back into the main app with images and marker data intact.
- At 390 px viewport width, the application has no page-level horizontal overflow; the canvas type dock and mobile bottom bar remain usable.


## UI / UX layout notes

- PC side panel order: Project → combined current image/project summary → Marker display → collapsed Work data.
- Redundant progress and persistent display-correction cards are not shown in the side panel; completion is visible on the canvas and thumbnails, and correction is opened from the canvas toolbar.
- Image notes open without shifting the page layout and auto-save while typing. The memo icon sits beside Complete at the upper-right of the canvas. On desktop the memo floats at the lower-right of the canvas and its header can be dragged to reposition it within the canvas area; on mobile it opens directly below the canvas. A note indicator remains visible when content exists.
- Image deletion is a direct current-image header action, is disabled for the last remaining image, and always uses the existing confirmation dialog.

- Persistent canvas instruction bubbles are not shown during normal counting.

## Brand icon consistency

- Brand backgrounds use #16624f with corner radii equal to exactly 25% of each background axis. Preserve foreground artwork, placement, and existing canvas padding across SVG assets, app headers, and embedded favicons.

## Import validation and spreadsheet safety

Viewer imports accept the native app identifier and schema version 4 only; local unversioned drafts retain compatible optional defaults. Validate types, unique IDs, category references, finite geometry/settings/dates, embedded raster signatures, 30-image count, 35 MiB actual bytes per image, and 220 MiB aggregate image-plus-metadata budget before committing. Reject external image URLs and SVG. Pre-read HTML ceiling is 661 MiB to accommodate JSON/base64 expansion and the viewer shell. Failed validation must preserve active work and the restore offer. Logical image dimensions remain independent of compressed dimensions. Previously oversized or SVG-based exports/drafts are not accepted under the stricter policy.

Editor and viewer CSV use the same serializer: formula-like text receives a leading apostrophe before CSV escaping; actual numbers keep numeric meaning, and project text remains unchanged. The apostrophe may be visible in spreadsheet programs. Repository checks exercise these boundaries and normal native roundtrips in all four source/release variants.

Compatibility exception: the former native resize handler could create an exact 0.003-wide/high rectangle extending past the right/bottom image edge by at most 0.003. Import/restore moves only that affected origin inward, retaining its minimum size. Out-of-range origins and other oversized rectangles still fail validation. New resizes keep the minimum rectangle fully inside the image.

- Equivalent English local-processing labels use “Fully local processing”; existing mobile footer/build-info behavior is preserved.

## Offline application information

- Keep the app title, language switch and Help in the header. Use the desktop footer for the version, the app license and the configured GitHub link. At 820 CSS pixels or less hide the informational footer, preserving controls and operational notices.
- Finish Help with a collapsed **アプリ情報 / About this app** section. Show the same release version, a UTC build timestamp and the original license. Keep the source address readable offline. A repository link opens only at the user's request.
- Copy only the public app name, version, build time, variant and source revision when available. If clipboard access fails, offer the same text for manual copying. Never read the clipboard or include file paths or user input in this operation.
- Test both languages with a keyboard, a narrow viewport and a clean offline browser. Verify the last line of the license is reachable, Escape closes Help and keyboard focus returns to the trigger.
- Keep `src/app-info.json` aligned with `LICENSE`, the repository configuration and the actual distributed components. The builder reads these files locally through `scripts/expand-app-info.ps1`. Review the original attribution, license, notice, applicable source and distribution terms before changing a component or its recorded digest. Bundled text hashes use UTF-8 without BOM, trimmed and with LF line endings.
- Keep the viewer license and credits in recipient HTML. Check the exported file in another offline browser context. Do not apply the software license to the user’s content.

## v1.0.5 — Interaction requirements

Show focus on display switches and name marker controls and the compact Add images action.

## v1.0.6 — Interaction requirements

Project controls now have distinct names for assistive technology. Assistive technology can announce status messages. Image thumbnails no longer repeat adjacent file names.
