# WhatsApp Media Extractor & Analyzer

Extract media from WhatsApp exports, read conversations with their attachments, analyze chat activity and generate technical reports. Everything runs locally in a single HTML file.

[![Latest release](https://img.shields.io/github/v/release/sirvishiny/whatsApp-media-extractor?label=release&color=18796b)](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest)
[![Standalone HTML](https://img.shields.io/badge/app-standalone%20HTML-345b87)](#quick-start)
[![Offline processing](https://img.shields.io/badge/processing-offline-18796b)](#privacy-and-limitations)
[![7 interface languages](https://img.shields.io/badge/languages-7-6750a4)](#interface-languages)
[![License: MIT](https://img.shields.io/badge/license-MIT-18796b)](LICENSE) <picture><img src="https://img.shields.io/github/downloads/sirvishiny/whatsApp-media-extractor/total?label=downloads&amp;color=18796b" alt="Total release downloads"></picture>

**[Download the latest release](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest)**

## Quick start

1. Download the standalone HTML file from **Assets** in the [latest release](https://github.com/sirvishiny/whatsApp-media-extractor/releases/latest).
2. Open the HTML file in your browser.
3. Export a chat from WhatsApp and drag the ZIP or TXT into the app, or click **Select ZIP or TXT**. Include media in the export to see attachments.

To run it from the repository, open `index.html`. The app needs no installation, build step or server.

![Start screen showing the ZIP upload area and language selector](assets/wme.webp)

## Using the app

![Results gallery showing category filters, search and two files selected for download](assets/gallery.webp)

- Filter by category, search by filename or extension and sort by name or size. Click a photo to enlarge it, use the arrow keys to browse and press **Esc** to close the viewer.
- To download files individually, use the download button on their cards. Select individual files or use **Select results**, then choose **Download selected (.zip)**. Your selection stays in place when you change the filter, search or sort order.
- Use the download button in the header to export the entire active category. With **All** selected, it exports all files still in the gallery, even when a search is active. To export only the search results, select them and use **Download selected (.zip)**.
- The trash icon on a card removes that file from the gallery and future downloads. Open **Trash** to restore individual files or all of them. A restored file returns to its original position in ZIP order and regains its previous selection mark.
- Progress indicators show how many supported files have been processed during import and how far the app has progressed while preparing a download.

From **Text files**, use a card’s download button to export the complete conversation directly as one ZIP with HTML, PDF and TXT. The HTML and PDF include available photos, and all three files include the export header. **Export chats (.zip)** creates one report folder per transcript when exporting multiple chats. Download the original TXT from its card in **All**.

## Read chat

After opening a ZIP, select **Read chat** in the file toolbar, after **Text files**. Opening a standalone TXT brings you directly to the reader.

![Chat reader showing text messages and an inline image beside search results](assets/chat-viewer-inline-image.webp)

- Use **Conversation** to switch between TXT files when the ZIP contains more than one. Search by message, filename or sender, narrow the results by participant, or jump to the first message on a date.
- Choose **Go to message** from a search result to read it alongside the surrounding conversation. Matching text is highlighted. Use the star by a message to save it to **Bookmarks** for the current archive session.
- Open **Export HTML, TXT and PDF** and choose the full conversation, current search results or bookmarked messages. Each option downloads a ZIP with standalone HTML, TXT and a paginated PDF. All three include the chat title, app version, export date and scope, and project URL. The HTML and PDF link to the project.
- **Include photos in HTML and PDF** is enabled by default. Available photos appear next to their messages. The export scales large photos for display and lists videos, audio and documents by name. Uncheck the photo option to reduce the ZIP size. The TXT preserves the original message text in the full export after the new header. PDF pages are rendered locally as images, so use the HTML or TXT for searchable or selectable text.
- Common Android and iOS export formats are read in their original order with their original date and time labels. Multiline messages stay together. For unrecognized formats, the viewer shows the original text.
- The viewer matches recognizable filenames to attachments in the export. It shows photos, plays compatible audio and video, and provides a download button for documents. Missing or ambiguous attachments are marked as unavailable. A TXT by itself contains the exported text.
- The reader shows the contents of an existing export. It cannot retrieve messages or media directly from WhatsApp.

## Chat analysis

Open **Read chat → Analysis** to explore activity in the current transcript. Use **Entire chat**, **Last 30 days of the chat**, or a custom date range. The 30-day window ends on the last dated message in the transcript. **Compare periods** has its own week or month selectors.

The summary cards show messages, participants, active days, and attachments for the selected date range.

![Chat analysis showing activity peaks, period comparison, participation, words, attachments and an hourly heat map](assets/analysis.webp)

- **Activity peaks** ranks days by message count. Select a day to see its messages in Analysis.
- **Compare periods** shows the change in message volume and each participant’s contribution. Weeks start on Monday.
- **Participation over time** shows clickable bars by participant and period.
- **Frequent words and emojis** counts occurrences and lets you filter by participant and date. Select a term to see the matching messages.
- **Attachment activity** counts files matched to the original ZIP and shows the busiest days for each media type.
- **Activity by day and hour** opens the messages in the selected weekday and hour, using the times recorded in the export.

Analysis displays matching messages and their attachments inline. Photos can be enlarged, compatible videos and audio can be played, and documents can be downloaded from the message. Text-only results offer a shortcut to the conversation. Use **Back to analysis** to return with the same filters and scroll position. Analysis counts dated messages with an identified sender. If the export has ambiguous dates, use **Date order** to choose the correct day/month or month/day interpretation. All calculations run locally in the browser.

## Technical report

In **Read chat**, select **Technical report** beside **Analysis**. The report uses the selected transcript and the original source archive, independent of gallery selections, search filters and bookmarks. It downloads one ZIP with `technical-report.pdf` and `manifest.json`.

![Technical report generated from a demo chat, with archive hashes, participant names, a visible sender phone number and a message timeline](assets/technical-report.webp)

- The PDF and manifest list transcript participants, their first source line, and phone numbers when shown as the sender or explicitly included in the sender label.
- The PDF shows the source and transcript hashes, the original message order and timestamps, source line references, an attachment register, an inventory of files and textual references such as URLs, IPv4 and IPv6 addresses, domains and hexadecimal strings of common hash lengths.
- The manifest records SHA-256 digests and sizes for the original source, the transcript, files exposed by the ZIP reader and the generated PDF. File and message IDs link the inventory, attachment references and source lines. A blank attachment reference indicates that the selected transcript has no resolved reference to that file.
- Attachment resolution lists unique matches, multiple candidates or missing references. Original timestamps stay as recorded, and the timezone remains unknown when absent. Textual references are extracted offline and treated as observations.

## Interface languages

English is the default. Choose **English**, **Català**, **Español**, **Français**, **Deutsch**, **Italiano** or **Português** from the globe menu in the top-right corner. The interface updates immediately and remembers your preference when browser storage is available. The language setting leaves filenames and chat contents intact.

## Supported files

| Category | Extensions | Folder in grouped downloads |
| --- | --- | --- |
| Photos | JPG, JPEG, PNG, WebP, GIF | `whatsapp_fotos/` |
| Videos | MP4, MOV, 3GP, AVI, M4V | `whatsapp_videos/` |
| Audio | OPUS, MP3, OGG, WAV, M4A, AAC | `whatsapp_audios/` |
| Text files | TXT | `whatsapp_chat_texto/` |
| Documents | PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX | `whatsapp_documentos/` |

Single-category ZIPs place files at the archive root. The app adds suffixes to duplicate filenames to preserve every file. Your browser determines which audio and video codecs it can preview.

## Privacy and limitations

The standalone app works offline. It processes ZIP and TXT files on your device without uploading them, collecting data or editing the original archive. Selections, bookmarks and trash contents stay in memory until you reload or successfully open another file. Password-protected and split archives are unsupported, and large archives require enough available memory.

## Project files

- `index.html` contains the complete standalone app, including JSZip and the Plus Jakarta Sans font.
- [CHANGELOG.md](CHANGELOG.md) covers the version history.
- [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) lists the bundled dependencies and their licenses.

WhatsApp Media Extractor & Analyzer is an independent tool and is not affiliated with WhatsApp or Meta.

## License

WhatsApp Media Extractor & Analyzer is free and open-source software released under the [MIT License](LICENSE).

Copyright © 2026 SiRviShiny.

Bundled dependencies retain their own licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for details.
