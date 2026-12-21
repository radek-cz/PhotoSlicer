# PhotoSlicer

PhotoSlicer turns flatbed scans that hold several photos into separate,
catalogued image files. It finds each photo on the scan, lets you fix the
crops, collects metadata for every photo and exports everything as one ZIP.

Everything runs in the browser. Images are never uploaded to a server.

The workflow has four steps:

1. **Import** scans (PNG or JPEG).
2. **Detection & cropping**: review and adjust the photo regions that were found automatically.
3. **Metadata & correction**: add a title, description, date and tags, and fix the orientation.
4. **Export & archive**: download a ZIP and, if you want, save the session in the browser.

---

## 1. Import

Drag scans onto the drop zone or click it to choose files. You can select
several files at once. Before the import starts you can check the queue and
remove files from it.

![Importing scans](docs/media/01-import.gif)

## 2. Automatic photo detection

Each scan is analysed with OpenCV in a Web Worker, and every photo that is
found becomes a region. A preview of every crop is shown next to the canvas.
Use **Previous** / **Next** to move between scans. The batch status bar shows
how many crops each scan has. The canvas can be zoomed (−, +, 100%, Fit) and
can show a grid.

![Browsing detected photos, zoom and grid](docs/media/02-detection.gif)

## 3. Editing regions

- Drag a **corner** to reshape a region. A magnifier shows the pixels under
  the cursor so the corner can be placed precisely.
- Drag an **edge handle** to move a whole side.
- Drag the **centre handle** to move the whole region.
- Hold **Ctrl** while dragging to snap the movement to 15° steps. A guide line
  shows the snapped direction.

The crop previews update as you edit, and changes are saved automatically.

![Editing regions](docs/media/03-edit-regions.gif)

## 4. Adding and deleting regions

Delete a wrong detection with the **×** on its chip. Use **Add new region**
for a photo the detector missed, then move it into place and fit its corners
by hand.

![Deleting and adding a region](docs/media/04-add-delete-region.gif)

## 5. Detection sensitivity

The gear button opens the detection settings: edge connection, smoothing,
Canny thresholds, minimum region size, contour simplification, rectangularity
and maximum side ratio. Settings are saved on the device. **Find edges** runs
detection again on the current scan with the current settings. **Restore
defaults** resets all values.

In the recording, the maximum side ratio is lowered to 1.5, so only one of
the three photos is detected. Restoring the defaults brings all three back.

![Tuning detection sensitivity](docs/media/05-sensitivity.gif)

## 6. Metadata

Each crop gets a record with:

- a **title** (required before export),
- a **description** or transcription of the back of the photo,
- an **object date**, given as an exact date, a year or a decade,
- **people**, **locations** and **topics** tags.

The progress bar at the top shows how many records are complete.

![Filling in metadata](docs/media/06-metadata.gif)

## 7. Orientation, bulk actions and filters

Rotate a crop by −90°, +90° or 180°, mirror it, or reset its orientation.
**Rotate all records +90°** and **Reset all orientations** apply to every crop
at once. The filters show all records, only incomplete ones or only complete
ones.

![Orientation tools and filters](docs/media/07-orientation-filters.gif)

## 8. Export

The export step builds a ZIP that contains:

- the full-resolution JPEG crops, with title, description, keywords and dates
  also embedded in the JPEG metadata (EXIF),
- one JSON metadata file per crop, including its region coordinates in the
  source scan,
- `metadata.json`, an index of all crops,
- `index.txt`, a searchable tab-separated text index,
- a `README.txt` that describes the format.

Downloading the ZIP and saving the session are separate actions. **Save
session in this browser** stores the ZIP, the source scans, the regions and
the metadata in IndexedDB on this device. See [docs/archives.md](docs/archives.md)
for details.

![Generating, downloading and saving the export](docs/media/08-export.gif)

## 9. Saved archives

The **Saved archives** page lists sessions saved on this device. From there
you can download a saved ZIP again or delete a session. Deleting a session
does not affect ZIP files you have already downloaded.

![Saved archives library](docs/media/09-archives.gif)

## 10. Work queue (drafts)

Work in progress is saved automatically as a local draft. The **Work queue**
on the start page lists the drafts, with the last step reached and the time
left. A draft is deleted after one hour of inactivity. **Resume** takes you
back to where you left off. Saving drafts can be turned off; doing so
deletes all saved drafts.

![Resuming a draft from the work queue](docs/media/10-work-drafts.gif)

## 11. Languages

The interface is available in English and Polish. Use the switch in the
header to change the language.

![Switching the interface language](docs/media/11-language.gif)

---

## Tech stack

- React 19, TypeScript and Vite
- OpenCV.js for photo detection, running in a Web Worker
- Konva / react-konva for the region editor canvas
- Dexie (IndexedDB) for drafts and saved sessions
- JSZip and piexifjs for the export package
- i18next for translations (English and Polish)

## Development

```bash
npm install
npm run dev      # start the dev server at http://localhost:5173
npm test         # run the unit tests (Vitest)
npm run lint     # run ESLint
npm run build    # type-check and build into dist/
```

The GitHub Actions workflow in `.github/workflows/deploy-pages.yml` builds
the app and deploys it to GitHub Pages.
