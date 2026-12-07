# Leaflet

A light PDF and document app for Linux, for the jobs that don't need an office suite. It is a small GTK 4 app around a WebKit view and runs fine on a 1 GB machine.

## What it does

- Read PDFs, fill in forms, highlight, add notes and drawings
- Turn, delete, reorder and merge pages, then save or print
- Open and edit DOCX, ODT, RTF and plain text, and export them as PDF
- Light, dark and a classic look that suits a Windows 95 style desktop

Leaflet never goes online, and a PDF's JavaScript never runs. When you save, it strips author names, dates, editing programs and photo EXIF data from the file. It keeps no recent-files list unless you turn one on. [docs/DETAILS.md](docs/DETAILS.md) explains exactly what is removed and what Leaflet can't keep yet.

## Run

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
python3 leaflet.py [FILE ...]
./install.sh    # adds it to the app menu and "Open with"; --uninstall removes it
```

Tests: `tests/run.sh`, or `tests/run.sh --live` to drive the real window on a virtual screen.

## Shortcuts

| | |
| --- | --- |
| Open, new, save, save as | Ctrl+O, Ctrl+N, Ctrl+S, Ctrl+Shift+S |
| Find, print | Ctrl+F, Ctrl+P |
| Zoom, fit width | Ctrl+= / Ctrl+−, Ctrl+0 |
| PDF: select, highlight, note, draw | Esc, H, N, D |
| Export as PDF | Ctrl+Shift+E |
| All shortcuts | F1 |

## License

MIT. PDF.js is Apache 2.0 and pdf-lib is MIT ([ui/vendor](ui/vendor/README.md)).
