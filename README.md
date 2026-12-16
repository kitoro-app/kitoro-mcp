<p align="center"><img src="assets/icon.png" width="96" alt="Kitoro icon"></p>

<h1 align="center">Kitoro MCP</h1>
<p align="center"><b>104 local Mac tools for Claude, Cursor, VS Code, Windsurf, Codex and LM Studio.</b><br>
Compress video, merge PDFs, remove backgrounds, transcribe audio, rename files, format JSON… all on your Mac, nothing uploaded.</p>

<p align="center"><a href="https://kitoro.app/?ref=github">kitoro.app</a> · <a href="https://kitoro.app/tools/?ref=github">All tools</a> · <a href="https://kitoro.app/install.html?ref=github">Install guide</a></p>

![Kitoro](assets/kitoro-mcp.jpg)

Kitoro is a native macOS app with 150 everyday tools. It includes a **local stdio MCP server**, so AI assistants can run its tools for you:

> “Compress every video in Downloads to under 25 MB.”
> “Merge these PDFs and make the scan searchable.”
> “Transcribe meeting.m4a and summarize it.”

- **Local:** the server runs on your Mac. Files are processed by the app and never uploaded.
- **Native:** Swift, Apple frameworks (Vision, AVFoundation, PDFKit) and bundled FFmpeg.
- **Paid app:** Kitoro is €20 once with free updates and a 5-day refund. This repository contains setup instructions only, not the app's source.

## Requirements

- Mac with Apple silicon, macOS 15 Sequoia or later
- [Kitoro](https://kitoro.app/?ref=github) installed in `/Applications` and activated

## Setup

**Easiest:** open Kitoro → **Settings → Agents** and click **Connect** next to your AI app. Restart that app.

Or add it by hand. The server command is:

```
/Applications/Kitoro.app/Contents/Helpers/kitoro mcp
```

### Claude Desktop
`~/Library/Application Support/Claude/claude_desktop_config.json`
```json
{
  "mcpServers": {
    "kitoro": {
      "command": "/Applications/Kitoro.app/Contents/Helpers/kitoro",
      "args": [
        "mcp"
      ]
    }
  }
}
```

### Claude Code
```bash
claude mcp add kitoro -- /Applications/Kitoro.app/Contents/Helpers/kitoro mcp
```

### Cursor
`~/.cursor/mcp.json`
```json
{
  "mcpServers": {
    "kitoro": {
      "command": "/Applications/Kitoro.app/Contents/Helpers/kitoro",
      "args": [
        "mcp"
      ]
    }
  }
}
```

### VS Code (GitHub Copilot)
`~/Library/Application Support/Code/User/mcp.json`
```json
{
  "servers": {
    "kitoro": {
      "type": "stdio",
      "command": "/Applications/Kitoro.app/Contents/Helpers/kitoro",
      "args": [
        "mcp"
      ]
    }
  }
}
```

### Windsurf
`~/.codeium/windsurf/mcp_config.json`
```json
{
  "mcpServers": {
    "kitoro": {
      "command": "/Applications/Kitoro.app/Contents/Helpers/kitoro",
      "args": [
        "mcp"
      ]
    }
  }
}
```

### OpenAI Codex
`~/.codex/config.toml`
```toml
[mcp_servers.kitoro]
command = "/Applications/Kitoro.app/Contents/Helpers/kitoro"
args = ["mcp"]
```

### LM Studio
`~/.lmstudio/mcp.json`
```json
{
  "mcpServers": {
    "kitoro": {
      "command": "/Applications/Kitoro.app/Contents/Helpers/kitoro",
      "args": [
        "mcp"
      ]
    }
  }
}
```

Ready-made files are in [`configs/`](configs/).

## Tools (104)

`kitoro_status`: app version, license and helper status.

### Video

| Tool | What it does |
|---|---|
| [`download_video`](https://kitoro.app/tools/download-video/?ref=github) | Download videos or audio locally from links |
| [`compress_video`](https://kitoro.app/tools/compress-video/?ref=github) | Shrink video size with H.264 or HEVC encoding |
| [`convert_video`](https://kitoro.app/tools/convert-video/?ref=github) | Convert between MP4, MOV, M4V, WebM, and more |
| [`change_video_speed`](https://kitoro.app/tools/change-video-speed/?ref=github) | Speed up or slow down video playback smoothly |
| [`resize_video`](https://kitoro.app/tools/resize-video/?ref=github) | Scale video resolution with fit, fill, or blur pad |
| [`merge_videos`](https://kitoro.app/tools/merge-videos/?ref=github) | Join multiple video clips into one timeline |
| [`video_to_gif`](https://kitoro.app/tools/video-to-gif/?ref=github) | Turn video segments into looping animated GIFs |
| [`extract_frames`](https://kitoro.app/tools/extract-frames/?ref=github) | Capture still frames from video at intervals |
| [`trim_video`](https://kitoro.app/tools/trim-video/?ref=github) | Cut video clips cleanly without quality loss |
| [`mute_video`](https://kitoro.app/tools/mute-video/?ref=github) | Strip audio tracks cleanly without re-encoding |
| [`media_info`](https://kitoro.app/tools/media-info/?ref=github) | Inspect video and audio codecs, bitrate, and streams |
| [`video_thumbnail_sheet`](https://kitoro.app/tools/video-thumbnails/?ref=github) | One picture showing scenes from a whole video |
| [`loop_video`](https://kitoro.app/tools/loop-video/?ref=github) | Repeat a short clip several times |
| [`add_text_to_video`](https://kitoro.app/tools/video-text/?ref=github) | Put a title or caption on a video |
| [`photo_slideshow`](https://kitoro.app/tools/slideshow/?ref=github) | Turn photos into an MP4 slideshow |
| [`shift_subtitles`](https://kitoro.app/tools/shift-subtitles/?ref=github) | Shift SRT or VTT subtitles earlier or later |

### Audio

| Tool | What it does |
|---|---|
| [`clean_up_audio`](https://kitoro.app/tools/clean-up-audio/?ref=github) | Reduce background noise, hum, and balance voice |
| [`trim_audio`](https://kitoro.app/tools/trim-audio/?ref=github) | Trim audio files with optional fade-in and fade-out |
| [`convert_audio`](https://kitoro.app/tools/convert-audio/?ref=github) | Convert between M4A, MP3, WAV, FLAC, and AIFF |
| [`extract_audio`](https://kitoro.app/tools/extract-audio/?ref=github) | Save clean audio tracks out of video files |
| [`merge_audio`](https://kitoro.app/tools/merge-audio/?ref=github) | Join several audio files into one |
| [`audio_speed`](https://kitoro.app/tools/audio-speed/?ref=github) | Speed up or slow down audio, keeping the voice natural |
| [`make_ringtone`](https://kitoro.app/tools/ringtone/?ref=github) | Cut any song or sound into an iPhone ringtone |
| [`split_on_silence`](https://kitoro.app/tools/split-silence/?ref=github) | Cut a long recording into parts at the quiet gaps |

### Text & Speech

| Tool | What it does |
|---|---|
| [`transcribe`](https://kitoro.app/tools/transcribe/?ref=github) | Turn speech in audio or video into text & SRT |
| [`summarize_text`](https://kitoro.app/tools/summarize/?ref=github) | Distill long text into concise key points |
| [`extract_text`](https://kitoro.app/tools/extract-text/?ref=github) | Recognize and copy text from images and PDFs |
| [`word_count`](https://kitoro.app/tools/word-counter/?ref=github) | Count words, characters, sentences, and reading time |
| [`convert_case`](https://kitoro.app/tools/case-converter/?ref=github) | Transform text between camel, snake, title, and more |
| [`sort_lines`](https://kitoro.app/tools/sort-lines/?ref=github) | Sort lists and remove duplicate lines |
| [`clean_text`](https://kitoro.app/tools/clean-text/?ref=github) | Fix spacing, quotes and broken lines from PDFs |
| [`word_frequency`](https://kitoro.app/tools/word-frequency/?ref=github) | Most used words and phrases in a text |

### Docs

| Tool | What it does |
|---|---|
| [`make_pdf_fillable`](https://kitoro.app/tools/fill-forms/?ref=github) | Fill interactive PDF fields or auto-detect new ones |
| [`pdf_to_word`](https://kitoro.app/tools/pdf-to-word/?ref=github) | Convert PDF pages to editable Word, RTF, or text |
| [`compress_pdf`](https://kitoro.app/tools/compress-pdf/?ref=github) | Downsample embedded assets to shrink PDF size |
| [`add_pdf_password`](https://kitoro.app/tools/add-pdf-password/?ref=github) | Encrypt PDFs with open password and permissions |
| [`remove_pdf_password`](https://kitoro.app/tools/remove-pdf-password/?ref=github) | Unlock password-protected PDF files |
| [`markdown_to_pdf`](https://kitoro.app/tools/markdown-to-pdf/?ref=github) | Preview Markdown and export formatted PDFs |
| [`make_pdf_searchable`](https://kitoro.app/tools/make-pdf-searchable/?ref=github) | Add an invisible OCR text layer to scanned PDFs |
| [`split_pdf`](https://kitoro.app/tools/split-pdf/?ref=github) | Split PDFs by page ranges, size, or count |
| [`images_to_pdf`](https://kitoro.app/tools/images-to-pdf/?ref=github) | Combine images into an A4 or Letter PDF |
| [`pdf_to_images`](https://kitoro.app/tools/pdf-to-images/?ref=github) | Rasterize PDF pages to PNG, JPEG, or HEIC |
| [`merge_pdfs`](https://kitoro.app/tools/merge-pdfs/?ref=github) | Combine PDFs and images in any page order |
| [`pdf_page_numbers`](https://kitoro.app/tools/pdf-page-numbers/?ref=github) | Number the pages of a PDF |
| [`pdf_info`](https://kitoro.app/tools/pdf-info/?ref=github) | See and change a PDF's title, author and keywords |
| [`compare_pdfs`](https://kitoro.app/tools/compare-pdfs/?ref=github) | See what text changed between two PDF versions |
| [`grayscale_pdf`](https://kitoro.app/tools/grayscale-pdf/?ref=github) | Make a PDF grayscale to print cheaper |
| [`contact_sheet`](https://kitoro.app/tools/contact-sheet/?ref=github) | Print many photos on a few pages with names |

### Images

| Tool | What it does |
|---|---|
| [`add_watermark`](https://kitoro.app/tools/add-watermark/?ref=github) | Stamp text or logo watermarks on photos and PDFs |
| [`remove_image_background`](https://kitoro.app/tools/remove-background/?ref=github) | Isolate subjects onto transparent backdrops |
| [`compress_images`](https://kitoro.app/tools/compress-images/?ref=github) | Shrink photos while keeping crisp detail |
| [`convert_images`](https://kitoro.app/tools/convert-images/?ref=github) | Batch convert between JPEG, PNG, HEIC, TIFF, WebP |
| [`remove_image_metadata`](https://kitoro.app/tools/remove-metadata/?ref=github) | Strip EXIF, GPS, camera, and location tags |
| [`resize_images`](https://kitoro.app/tools/resize-images/?ref=github) | Batch scale images by pixels, percent, or fit |
| [`rotate_images`](https://kitoro.app/tools/rotate-images/?ref=github) | Rotate, flip, or straighten photos in bulk |
| [`upscale_images`](https://kitoro.app/tools/upscale-images/?ref=github) | Enlarge images 1.5×–4× with Lanczos detail & pixel modes |
| [`make_app_icons`](https://kitoro.app/tools/app-icon-studio/?ref=github) | Turn SVG or PNG graphics into .icns & Xcode icon sets |
| [`combine_images`](https://kitoro.app/tools/combine-images/?ref=github) | Put images side by side, stacked or in a grid |
| [`make_avatar`](https://kitoro.app/tools/avatar/?ref=github) | Round or rounded-square avatars, centered on the face |
| [`extract_palette`](https://kitoro.app/tools/palette/?ref=github) | Pull the main colors out of any image |
| [`images_to_gif`](https://kitoro.app/tools/images-to-gif/?ref=github) | Turn a set of pictures into an animated GIF |
| [`social_media_sizes`](https://kitoro.app/tools/social-sizes/?ref=github) | Resize photos for Instagram, YouTube, LinkedIn and more |

### Files

| Tool | What it does |
|---|---|
| [`qr_generate`](https://kitoro.app/tools/qr-code/?ref=github) | Generate and scan QR codes including Wi-Fi payloads |
| [`find_duplicates`](https://kitoro.app/tools/find-duplicates/?ref=github) | Scan folders to find byte-identical duplicate files |
| [`zip_archive`](https://kitoro.app/tools/zip-unzip/?ref=github) | Create and extract ZIP, TAR, 7z, and RAR archives |
| [`compare_folders`](https://kitoro.app/tools/compare-folders/?ref=github) | See what's different between two folders |
| [`change_file_dates`](https://kitoro.app/tools/file-dates/?ref=github) | Set created/modified dates, or use the photo's date taken |
| [`remove_empty_folders`](https://kitoro.app/tools/empty-folders/?ref=github) | Find empty folders and move them to the Trash |
| [`folder_tree`](https://kitoro.app/tools/folder-tree/?ref=github) | Print a folder's structure as a text tree |
| [`find_replace_in_files`](https://kitoro.app/tools/find-replace/?ref=github) | Change text across many files at once, safely |

### Developer

| Tool | What it does |
|---|---|
| [`json_format`](https://kitoro.app/tools/json-formatter/?ref=github) | Format, minify, validate, and sort JSON keys |
| [`base64_transform`](https://kitoro.app/tools/base64/?ref=github) | Encode and decode Base64 text, URL-safe, or files |
| [`hash_compute`](https://kitoro.app/tools/hash-generator/?ref=github) | Compute SHA-256, SHA-512, SHA-1, MD5, and HMAC |
| [`uuid_generate`](https://kitoro.app/tools/uuid-generator/?ref=github) | Generate UUID v4 and time-ordered v7 identifiers |
| [`jwt_inspect`](https://kitoro.app/tools/jwt-decoder/?ref=github) | Inspect JWT headers, claims, expiry, and signatures |
| [`timestamp_convert`](https://kitoro.app/tools/timestamp-converter/?ref=github) | Convert Unix timestamps to ISO-8601 and local time |
| [`diff_compare`](https://kitoro.app/tools/diff-checker/?ref=github) | Compare two texts with line and word-level diffs |
| [`regex_test`](https://kitoro.app/tools/regex-tester/?ref=github) | Test regular expressions in an isolated worker |
| [`clean_links`](https://kitoro.app/tools/clean-links/?ref=github) | Strip UTM, fbclid, and tracking parameters from URLs |
| [`convert_coordinates`](https://kitoro.app/tools/coordinate-picker/?ref=github) | Convert coordinates between decimal and DMS |
| [`unicode_inspect`](https://kitoro.app/tools/unicode-inspector/?ref=github) | Inspect hidden zero-width characters and codepoints |
| [`lorem_ipsum`](https://kitoro.app/tools/lorem-ipsum/?ref=github) | Generate customizable placeholder words and paragraphs |
| [`generate_password`](https://kitoro.app/tools/password-generator/?ref=github) | Create diceware passphrases and random passwords |
| [`table_convert`](https://kitoro.app/tools/csv-json/?ref=github) | Convert between CSV, TSV, and structured JSON |
| [`inspect_certificate`](https://kitoro.app/tools/inspect-cert/?ref=github) | Inspect X.509 SSL/TLS certificates, SANs, keys, and expiry |
| [`format_xml`](https://kitoro.app/tools/xml-format/?ref=github) | Pretty-print, minify and check XML |
| [`format_sql`](https://kitoro.app/tools/sql-format/?ref=github) | Make SQL queries readable |
| [`url_tool`](https://kitoro.app/tools/url/?ref=github) | Encode, decode and take apart links |
| [`html_entities`](https://kitoro.app/tools/html-entities/?ref=github) | Escape and unescape HTML characters |
| [`convert_number_base`](https://kitoro.app/tools/number-base/?ref=github) | Decimal, hex, binary and octal |
| [`explain_cron`](https://kitoro.app/tools/cron/?ref=github) | Read a cron schedule in plain English |
| [`chmod_calculator`](https://kitoro.app/tools/chmod/?ref=github) | chmod numbers ⇄ rwx, explained |
| [`subnet_calculator`](https://kitoro.app/tools/subnet/?ref=github) | IP ranges, masks and host counts |
| [`json_to_code`](https://kitoro.app/tools/json-to-code/?ref=github) | Turn JSON into Swift, TypeScript, Python or Go types |
| [`escape_string`](https://kitoro.app/tools/escape/?ref=github) | Escape text for JSON, code, shell, regex or CSV |
| [`http_request`](https://kitoro.app/tools/http/?ref=github) | Send a web request and see the reply |
| [`dns_lookup`](https://kitoro.app/tools/dns/?ref=github) | Look up A, MX, TXT and other records |
| [`generate_test_data`](https://kitoro.app/tools/test-data/?ref=github) | Fake names, emails and more as CSV, JSON or SQL |

### Mac

| Tool | What it does |
|---|---|
| [`system_monitor`](https://kitoro.app/tools/system-monitor/?ref=github) | CPU, memory and the apps using them most |
| [`find_ports`](https://kitoro.app/tools/ports/?ref=github) | Which app is using a network port |
| [`network_info`](https://kitoro.app/tools/network-info/?ref=github) | Your IP addresses, router and DNS at a glance |
| [`drive_health`](https://kitoro.app/tools/drive-health/?ref=github) | Health status and free space of your drives |
| [`world_clock`](https://kitoro.app/tools/world-clock/?ref=github) | Times around the world and the best hours to meet |

You can switch individual tools on or off in Kitoro → Settings → Agents.

## Terminal

The same tools run from the command line:

```bash
kitoro compress-video talk.mov --quality balanced
kitoro merge-pdfs a.pdf b.pdf --output combined.pdf
kitoro remove-background portrait.jpg
kitoro list --json
```

## Privacy

The MCP server only acts on files and text your AI app passes to it. Kitoro has no account, no analytics and no telemetry. Tools whose job is the network (HTTP request, DNS lookup, video download, web page to PDF) connect only to what you ask. Details: [kitoro.app/security.html](https://kitoro.app/security.html?ref=github).

## Support

Email **support@kitoro.app** or open an issue in this repository.

## License

The setup instructions and config files in this repository are MIT licensed. Kitoro itself is commercial software: see [kitoro.app](https://kitoro.app/?ref=github).
