# PlaySHN

Lyrion Music Server (LMS) plugin: **Shorten (SHN)**. Plays Shorten files.

## Features

- File types: `shn`
- Discogs release id (`ALBUM_EXTID` of the .tag file, else a tag such as `DISCOGS_RELEASE_ID`) is used as the album id `discogs:<id>`, the same form as the cue sheets, so different releases of the same album / artist are not merged into one album
- Scanner-safe registration (`Register.pm`): the tag handler is registered both in the server and in the scanner (`Importer.pm`), without any web / UI dependency
- Transcoding through `ffmpeg` (and `lame` for MP3 output) via `custom-convert.conf`; FLAC is preferred over PCM

## Requirements

- Lyrion Music Server 7.7 or newer (developed on 9.1.1)
- `ffmpeg`, `lame` (MP3 output) available to the server

## Installation

Copy the `PlaySHN` folder into the `Plugins` directory of the server cache (for example `/config/cache/Plugins`), then restart Lyrion and rescan the library.

## Files

| File | Purpose |
| --- | --- |
| `install.xml` | Plugin manifest |
| `Plugin.pm` | Server plugin, registers the handler |
| `Importer.pm` | Scanner entry point |
| `Register.pm` | Registers the tag handler (shared by server and scanner) |
| `Formats/` | Tag handler for the file type |
| `custom-types.conf` | File suffix / MIME type |
| `custom-convert.conf` | Transcoding rules |
| `strings.txt` | Text strings |

## Version

27.0.1

## Author

nicos

## Changelog

### 27.0.1
- Short description: "Add support for Shorten (SHN) files".

### 27.0.0
- Version numbering by year.
- The album id is `discogs:<release id>` (a bare id gets the prefix), the same form as the cue sheets and the other plugins, so the SHN tracks of a release join its other media instead of making a separate album.
- Length of an SHN file with no foobar duration in its .tag file (ffprobe gives none): measured by decoding it once with ffmpeg. Such tracks were skipped before.

### 1.1
- Previous release (bare Discogs release id as album id).
