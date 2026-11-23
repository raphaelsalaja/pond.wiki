Pond keeps every readable, non-empty file you import, in any format. This page lists which formats Pond can also show on a card and open in its own viewer.

Pond covers all 126 extensions in Eagle's current macOS and Windows manifests, plus 17 formats from Eagle's official format extensions. Files outside that list are kept too.

## What Pond promises

1. **The original stays as it is.** Pond copies the original file into your library and never replaces it with a preview.
2. **A card preview.** Pond uses its own renderer, a generated preview, the thumbnail Eagle supplied when you imported, or your computer's thumbnail provider.
3. **An in-app viewer** for browser-safe images, playable video and audio, PDFs, fonts, and text.
4. **Open and export** work for every file, even when no preview exists. You can open it in its default app, show it in the Finder or File Explorer, copy it, drag it out, or export it.

A card may show a plain file tile when macOS Quick Look or the Windows thumbnail provider can't render a format. The original is still there.

## Previews

| Format | Card preview | In-app viewer |
| --- | --- | --- |
| JPEG, PNG, GIF, WebP, AVIF, SVG, BMP, ICO | Image | Image |
| HEIC, HEIF, JPEG XL, TIFF | Generated WebP | Generated image preview |
| MP4, WebM, MOV, M4V, MKV | Image or video poster | Video player when the codec is available |
| MP3, WAV, M4A, AAC, FLAC, OGG, Opus | File tile or thumbnail | Audio player when the codec is available |
| PDF | First page | PDF viewer |
| TTF, OTF, TTC, WOFF, WOFF2 | System preview or file tile | Editable specimen and glyph preview |
| TXT, Markdown | Text tile | Text viewer |
| PSD, RAW, Office, iWork, and design files | System or Eagle-supplied preview | Full-size generated preview |
| GLB, FBX, OBJ, STL, PLY, 3MF, 3DS, DAE | System preview or model frame | 3D viewer you can orbit, with animation playback |
| EPUB | System or EPUB cover preview | Reader with contents, paging, and type controls. Scripts stay off |
| ZIP | File tile or thumbnail | Searchable list of what's inside |
| HTML | System preview or file tile | Offline rendering with scripts and network off, plus source view |
| Other files | System preview, file tile, or thumbnail | Full-size system preview, or Open and Export |

Audio and video playback depends on the codecs your computer has. Pond still keeps and exports a file it can't play.

## How far the viewer goes

| Depth | What Pond does | Examples |
| --- | --- | --- |
| Interactive | Opens the original directly, with controls for that format | Browser-safe images, video and audio, PDF, fonts, text and Markdown, EPUB, ZIP, HTML, and the open 3D formats |
| Generated preview | Asks your computer's preview provider for a full-size image | PSD and PSB, camera RAW, Word, Excel, PowerPoint, iWork, Affinity, Sketch, Cinema 4D, CAD, and mind maps |
| Open and Export only | Shows the file's name and type, with **Open** and **Export** | Formats with no preview provider installed, what's inside RAR and 7z, SWF, and unknown files |

Generated previews never replace the original. Office files preview their first page only, the same as Eagle.

## Every extension

| Category | Extensions | What Pond does |
| --- | --- | --- |
| Images | `avif`, `png`, `jpg`, `jfif`, `jxl`, `jpe`, `insp`, `gif`, `tiff`, `tif`, `jpeg`, `svg`, `bmp`, `icns`, `ico`, `webp`, `hdr`, `exr`, `hif`, `heic`, `heif`, `tga`, `dds`, `livp`, `base64` | Image viewer where it's safe. Otherwise a system thumbnail and Open |
| Camera RAW | `arw`, `cr2`, `cr3`, `crw`, `dng`, `raf`, `rw2`, `orf`, `nef`, `nrw`, `raw`, `3fr`, `erf`, `srw`, `sr2`, `pef`, `x3f`, `mrw` | Full-size system preview, with Open |
| Design and publishing | `psd`, `psdt`, `psb`, `ai`, `ait`, `eps`, `xd`, `clip`, `prd`, `fig`, `sketch`, `af`, `afpub`, `afdesign`, `afphoto`, `cdr`, `skt`, `pxd`, `indd`, `indt`, `idml`, `ps` | Full-size system preview, with Open |
| Video and animation | `afx`, `eva`, `vap`, `360`, `ts`, `3gp`, `mp4`, `mkv`, `mpg`, `mov`, `m4v`, `webm`, `avi`, `mts`, `wmv`, `flv`, `m2ts`, `f4v`, `av1`, `hevc`, `rm`, `rmvb`, `vp8`, `vp9`, `mpeg`, `ogv` | Plays in Pond when the codec works. Otherwise a system thumbnail and Open |
| Audio | `mp3`, `wav`, `ogg`, `flac`, `aac`, `m4a` | Plays in Pond when the codec is available |
| Documents and mind maps | `pdf`, `key`, `pages`, `number`, `numbers`, `potx`, `pptx`, `ppt`, `doc`, `docx`, `xls`, `xlsx`, `graffle`, `xmind`, `mindnode`, `eddx`, `emmx`, `epub` | PDF and EPUB open in Pond. Office, iWork, and mind maps get a full-size system preview |
| 3D, CAD, and scenes | `c4d`, `blend`, `skp`, `dwg`, `glb`, `fbx`, `obj`, `3ds`, `3mf`, `dae`, `ifc`, `ply`, `stl`, `blender` | 3D viewer for GLB, FBX, OBJ, 3DS, 3MF, DAE, PLY, and STL. A system preview for the rest |
| Fonts | `ttf`, `otf`, `ttc`, `woff`, `woff2` | Specimen viewer |
| Web and shortcuts | `url`, `html`, `mhtml`, `webarchive` | HTML opens with scripts and network off. The rest get a system preview |
| Archives | `zip`, `rar`, `7z` | ZIP shows what's inside. RAR and 7z get a system preview |
| Text | `txt` | Text viewer |
| Flash | `swf` | Kept but never run. File tile and Open |

`base64` and `blender` aren't standard extensions, but Eagle's manifests list them, so Pond does too. Regular `.blend` files are listed separately.

Pond never runs scripts in imported HTML, MHTML, web archives, or SWF files.

## Good to know

<details>
<summary><strong>Does Pond rename my files?</strong></summary>

Only to keep the name safe for your file system, or to add a number when two files would share a name. The contents stay the same.

</details>

<details>
<summary><strong>What happens if I delete the preview cache?</strong></summary>

Nothing happens to your files. Generated previews live in a separate cache, and Pond rebuilds them when it needs them. Open, copy, drag, and export always use the original.

</details>

<details>
<summary><strong>Can I pick my own thumbnail?</strong></summary>

Yes. See [Save Details](Save-Details). Pond writes it beside the original as `{filename}_thumbnail.png`, the same name Eagle uses, and it changes only the card.

</details>
