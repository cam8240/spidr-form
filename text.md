Implement a universal file preview system similar to ChatGPT.

Currently, clicking an uploaded file displays its extracted raw
text. Update this to display a formatted visual preview by default,
while retaining raw text as an optional toggle.

Support:
- PDF: PDF.js
- Word and PowerPoint: server-side LibreOffice conversion to PDF
- Excel and CSV: interactive spreadsheet grid with sheet tabs,
  formatting, resizing and scrolling
- Images: zoomable image viewer
- Markdown: rendered markdown
- Code: syntax-highlighted viewer
- Unsupported formats: existing raw text fallback

Open previews in a resizable right-side panel that allows continued
chatting. Include fullscreen, zoom, search, page navigation where
applicable, download original, and close controls.

Preserve original files and existing LLM text extraction.
Lazy-load viewers, cache generated previews, and handle large files
efficiently. Keep processing local, isolate document conversion,
and enforce existing file access permissions.

Apply this consistently to uploaded files, project files, and
AI-generated files. Reuse existing components and follow the
established design system.

Inspect the current implementation first, then implement and test
the complete feature end to end.
