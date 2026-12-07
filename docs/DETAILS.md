# Leaflet in detail

## Privacy and safety

- **No network.** The window is served from a private `leaflet://` scheme, its Content-Security-Policy allows
  nothing else, and its web view's proxy is a closed port, so a document can't load anything from the internet,
  not even a picture. Links in documents open in your browser only when you click one and say yes.
- **A PDF's JavaScript never runs.** PDF.js is bundled without its scripting support and without the JavaScript
  engine it would use (`quickjs`); there's nothing in Leaflet that could run a PDF's scripts. Launch actions are
  ignored.
- **Nothing added to the files you save.**
  - Saved PDFs: the author, creator, producer, keywords, subject and dates in the document info are removed, and so
    are the XMP metadata packets (the document's, and those on its pages and pictures). The title is kept, because
    viewers show it. Notes and other annotations lose the name of whoever made them and their dates; what they say
    stays. Pictures stored as JPEG lose their EXIF (camera, place, time), XMP, IPTC, thumbnails and comments.
  - Pages you deleted, and old versions of changed parts, are removed from the file rather than left hidden in it,
    and that includes what pointed at a deleted page: its bookmarks, links to it, its form fields and their values,
    and its entries in the tag (structure) tree.
  - Exported PDFs (from a document): the same; there's no "created with" or creation date.
  - DOCX and ODT: written without a metadata part (`docProps/core.xml`, `meta.xml`), so no author, company,
    editing time or program name; every file inside the zip has the same fixed date. Author names and the like that
    were in the original file are not carried over either. Pictures are written without their EXIF (GPS position,
    camera, time), XMP, IPTC, comments and text; the picture itself is copied as it is, not re-compressed.
  - What a picture keeps is what it needs to look the same: its colour profile (ICC) and colour markers, and the one
    EXIF field that says which way up it is.
  - An encrypted PDF is the exception: Leaflet can't rewrite it, so it is saved with its metadata as it was, and
    Leaflet says so before saving.
- **No list of recent files** unless you switch it on in Settings. Opened files aren't added to the desktop's
  "Recent files" either.
- **No telemetry, no update checks.** The only file Leaflet writes on its own is `~/.config/leaflet/settings.json`
  (theme, window size, and the recent list if you switched it on). Printing a PDF and exporting one go through a
  private temporary folder, which is removed as soon as the job is done, and when Leaflet quits or is stopped.
- **Untrusted files are handled with care.** Word and OpenDocument files are read with Python's standard library:
  sizes are checked before anything is unpacked, XML with a DOCTYPE is refused by the parser itself, whatever the
  file's encoding (no entity tricks), and the editor only ever gets HTML that Leaflet built itself from known
  pieces. Pasted content is cleaned the same way. PDFs are parsed by PDF.js inside WebKit's sandboxed web process.
- **The document view can't choose files.** The part of Leaflet that shows a document (and so runs on whatever is
  in it) never names a file to read or write. A file is opened because you picked it in the file dialog, named it
  on the command line, dropped it on the window or clicked it in the recent list; it is saved to the file that is
  open, or where you say in the "Save as" dialog. Nothing else is accepted.

## What Leaflet doesn't do (yet)

Leaflet keeps documents simple, and is honest about it: when a file has something it can't keep, a bar at the top
says what, before you save over the original.

- Documents lose on saving: headers and footers, footnotes, comments, tracked changes (shown as accepted), text
  boxes and shapes, charts, equations, fonts, colours and sizes of text, line spacing, columns, page size and
  margins (saved as A4 with standard margins), cell borders and shading, rows merged across cells (split again).
  Pictures in EMF/WMF/SVG aren't shown. Old binary `.doc` files can't be opened.
- RTF files can be opened and edited, but are saved as DOCX, ODT or text.
- PDFs: no editing of the existing text, no signing (a signed PDF's signature stops being valid when it's saved),
  no XFA forms, no OCR. Highlights are made from selected text; note and drawing colours use PDF.js's defaults.
  Fields and annotations on pages merged in from another PDF come along, but bookmarks (outlines) of the merged
  file don't.
- Saving a PDF removes the names on its notes and comments (see above), which a review that depends on who said
  what won't want. Metadata inside JPEG 2000 pictures in a PDF is not removed, and neither is anything in an
  encrypted PDF.
- A file dropped from a program that hands over only its contents (not a file on disk) opens as a copy: "Save" asks
  where to put it.
- One document per window, no tabs.

