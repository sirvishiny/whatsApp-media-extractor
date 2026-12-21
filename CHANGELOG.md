# Changelog

## 1.9.2

- Renamed the app to **WhatsApp Media Extractor & Analyzer** in the interface and generated reports.

## 1.9.1

- Export conversations directly from Text files in the standard format.
- List participants and phone numbers recorded in the sender field in the technical report and manifest.

## 1.9.0

- Moved technical reporting from Classic export to a **Technical report** button beside **Analysis** in **Read chat**.
- Added a ZIP containing the technical PDF and a JSON manifest with SHA-256 file inventory, original message line references, attachment resolution status, and textual technical references.

## 1.8.1

- Removed the export preview from Classic and Editorial album.
- Classic now always includes a separate landscape A4 technical PDF with source and integrity details, a timeline, and an attachment register.

## 1.8.0

- Added Classic and Editorial album export designs in **Text files**.
- Added an optional technical HTML report to Classic with SHA-256 hashes, source line references, original timestamps and an attachment register.
- Added a print preview, a light HTML print stylesheet and a selectable-text A4 PDF for Editorial album.

## 1.7.2

- Hide **Download all (.zip)** in **Read chat**, including its Analysis view. Chat exports remain available through **Export HTML, TXT and PDF**.

## 1.7.1

- Added complete chat export from **Text files**. Each transcript is exported in HTML, PDF and TXT with the export header and available photos in HTML and PDF.

## 1.7.0

- Added a paginated PDF to chat exports and optional inline photos in standalone HTML and PDF.
- Added an export header with the chat title, app version, date, scope, message count when available, and project URL.

## 1.6.2

- Show matching messages and their attachments inside Analysis. Enlarge photos, play supported audio and video, and download documents from the result.

## 1.6.1

- Redesigned the analysis dashboard with grouped date controls, summary counts, clearer comparison cards, activity bars, and a full-width heat map with a color legend.

## 1.6.0

- Added local chat analysis with activity peaks, week and month comparisons, participation, frequent words and emojis, and attachment activity.
- Added shared date filters, an interactive weekday and hour heat map, and message navigation that preserves the analysis view.

## 1.5.2

- Added a single chat export menu for the full conversation, search results and bookmarked messages. Each option downloads a ZIP containing matching HTML and TXT files.

## 1.5.1

- Redesigned **Read chat** with a conversation timeline, a search results sidebar and message bookmarks.
- Added participant filtering, highlighted matches, date jumps and navigation from search results to the surrounding messages.
- Added offline HTML exports for the full transcript and search results. The exported HTML includes attachment references as text.
- Centered the category toolbar and made **Text files** use the same TXT cards as **All**.

## 1.5.0

- Added **Read chat** to the existing file toolbar. Renamed **Chat text** to **Text files** and moved it after **Documents**.
- Open WhatsApp ZIP exports or standalone TXT files. Browse messages with their original order, sender, dates and times, and search or filter by date.
- Preview matched photos, audio and videos inline and download attachments. Unavailable attachments are identified and unrecognized transcripts remain readable as plain text.
- Added the chat reader to all seven interface languages and refreshed the README screenshots.

## 1.4.1

- Matched the language menu width to its button on desktop and mobile.

## 1.4.0

- Added a language picker for English, Català, Español, Français, Deutsch, Italiano and Português. English is the default.
- Localized the full interface, accessibility labels, progress indicators and error messages. Numbers, file sizes and percentages follow the selected locale.
- The app switches languages immediately and remembers the preference locally when browser storage is available.

## 1.3.1

- Added a Trash tab after Documents with a counter and a list of removed files.
- Replaced the bottom Undo banner with individual and bulk restore from Trash. Restoration preserves ZIP order and previous selection marks.

## 1.3.0

- Added Undo for file removals, including original position and selection marks.
- Added a progress indicator for opening ZIP files and a count of supported files processed during extraction.
- Added progress percentages when preparing ZIP downloads for all files, a category or a selection.

## 1.2.0

- Added search by filename or extension, alongside category filters.
- Added per-file selection, bulk selection of search results and ZIP downloads for selected files.
- Added a full photo viewer with keyboard navigation.
- Added filename and size sorting, visible file sizes and an option to return to ZIP order.

## 1.1.1

- Made the import screen adapt to the available height so the ZIP button and privacy notice remain visible.

## 1.1.0

- Redesigned the import screen and results gallery with ZIP artwork, filter icons and a five-column gallery on wide screens.
- Added individual downloads and video thumbnails with a play button and duration where supported.
- Displayed the local processing notice on both screens.

## 1.0.0

- Added local ZIP import, category filters, a paginated gallery and previews for supported media and chat text.
- Added file removal and ZIP downloads for a category or the full gallery.
- Bundled JSZip and Plus Jakarta Sans for standalone offline use.
- Added ZIP validation messages, support for opening another ZIP and protection against overwriting entries with duplicate filenames.
