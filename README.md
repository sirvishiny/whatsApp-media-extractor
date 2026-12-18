# WhatsApp Media Extractor

Extract photos, videos, audio, documents, and chat text from WhatsApp exports. Open a single HTML file and process everything locally in your browser.

[![Latest release](https://img.shields.io/github/v/release/sirvishiny/whatsApp-media-extractor?label=release&color=18796b)](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest)
[![Standalone HTML](https://img.shields.io/badge/app-standalone%20HTML-345b87)](#quick-start)
[![Offline processing](https://img.shields.io/badge/processing-offline-18796b)](#privacy-and-limitations)
[![7 interface languages](https://img.shields.io/badge/languages-7-6750a4)](#interface-languages)
[![License: MIT](https://img.shields.io/badge/license-MIT-18796b)](LICENSE) <picture><img src="https://img.shields.io/github/downloads/sirvishiny/whatsApp-media-extractor/total?label=downloads&amp;color=18796b" alt="Total release downloads"></picture>

**[Download the latest release](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest)**

## Quick start

1. Download the standalone HTML file from **Assets** in the [latest release](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest).
2. Open the HTML file in your browser.
3. Export a chat from WhatsApp with media included, then drag the ZIP into the app or click **Select ZIP**.

To run it from the repository, open `index.html`. The app needs no installation, build step or server.

![WhatsApp Media Extractor start screen showing the ZIP upload area and language selector](assets/wme.webp)

## Using the app

![Results gallery showing category filters, search and two files selected for download](assets/gallery.webp)

- Filter by category, search by filename or extension and sort by name or size. Click a photo to enlarge it, use the arrow keys to browse and press **Esc** to close the viewer.
- To download files individually, use the download button on their cards. Select individual files or use **Select results**, then choose **Download selected (.zip)**. Your selection stays in place when you change the filter, search or sort order.
- Use the download button in the header to export the entire active category. With **All** selected, it exports all files still in the gallery, even when a search is active. To export only the search results, select them and use **Download selected (.zip)**.
- The trash icon on a card removes that file from the gallery and future downloads. Open **Trash** after **Documents** to restore individual files or all of them. A restored file returns to its original position in ZIP order and regains its previous selection mark.
- Progress indicators show how many supported files have been processed during import and how far the app has progressed while preparing a download.

## Interface languages

English is the default. Choose **English**, **Català**, **Español**, **Français**, **Deutsch**, **Italiano** or **Português** from the globe menu in the top-right corner. The interface updates immediately and remembers your preference when browser storage is available. The language setting leaves filenames and chat contents intact.

## Supported files

| Category | Extensions | Folder in grouped downloads |
| --- | --- | --- |
| Photos | JPG, JPEG, PNG, WebP, GIF | `whatsapp_fotos/` |
| Videos | MP4, MOV, 3GP, AVI, M4V | `whatsapp_videos/` |
| Audio | OPUS, MP3, OGG, WAV, M4A, AAC | `whatsapp_audios/` |
| Chat text | TXT | `whatsapp_chat_texto/` |
| Documents | PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX | `whatsapp_documentos/` |

Single-category ZIPs place files at the archive root. The app adds suffixes to duplicate filenames to preserve every file. Your browser determines which audio and video codecs it can preview.

## Privacy and limitations

The standalone app works offline. It processes ZIP files on your device without uploading them, collecting data or editing the original archive. Selections and trash contents stay in memory until you reload or successfully open another ZIP. Password-protected and split archives are unsupported, and large archives require enough available memory.

## Project files

- `index.html` contains the complete standalone app, including JSZip and the Plus Jakarta Sans font.
- [CHANGELOG.md](CHANGELOG.md) covers the version history.
- [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) lists the bundled dependencies and their licenses.

WhatsApp Media Extractor is an independent tool and is not affiliated with WhatsApp or Meta.

## License

WhatsApp Media Extractor is free and open-source software released under the [MIT License](LICENSE).

Copyright © 2026 SiRviShiny.

Bundled dependencies retain their own licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for details..
