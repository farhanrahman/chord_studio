# Chord Studio

A lightweight, browser-based chord chart editor, songbook manager and performance reference for rehearsals, gigs and iReal Pro exchange.

**[Open Chord Studio](https://farhanrahman.github.io/chord_studio/)** · [Shared songbook](https://farhanrahman.github.io/chord_studio/?s=~songbook) (replaces local songs on import)

Documented application build: `2026.11.30.19`.

## Getting started

1. Open the hosted application or open `index.html` in a modern browser.
2. Choose a song from the Songbook sidebar, or create one with **+ New song**. On mobile, open the sidebar using the menu button.
3. Select **Edit** to change metadata, sections, chords and arrangement.
4. Select **View** to read the compact chart. Optionally enable **Arrangement** to hide chords.
5. Export the current song, export selected songs from the sidebar, or back up the editable songbook as JSON.

The core editor is a single HTML file with embedded CSS and JavaScript. No installation, package manager, backend or build step is required. Online features require network access; iReal Pro must be installed separately for native chart imports.

## Features at a glance

- Multi-song songbook with ordering and individual selection for combined exports.
- Read-only View mode, Edit mode and optional arrangement-only performance view.
- Named, reusable chord definitions; editable bars; independent section variations.
- Song-wide key transposition, including chord extensions and slash bass notes.
- Nested groups, section and group repeats, explicit Coda marking and compact repeat-aware charts.
- Drag-and-drop section movement, grouping controls, ordering arrows and session undo/redo.
- Light, dark and system appearance; responsive mobile sidebar.
- Single-song and combined PDF printing, direct native iReal Pro import, JSON backup and import.
- Read-only import of public HTTPS JSON backups, shareable songbook URLs and optional URL shortening.
- Automatic local saving, legacy backup migration, original-song and songbook resets, repository-backed default loading and hosted update checks.
- Optional, consent-based usage analytics on the hosted application.

## View and performance modes

**View** is the default and displays the compact chord chart without editing controls. Named groups remain visible even when played once. Repeated sections appear once with their total play count; adjacent identical section occurrences can be consolidated. Nested group repeats remain nested.

**Arrangement View** in the top navigation is available in View mode and is off by default. It hides chord grids, reduces vertical spacing and retains group names, section names, bar counts, repeat counts, Coda labels and song metadata. The preference applies across songs during the current page session and resets on reload. It does not affect exports or backups.

**Edit** exposes song metadata and arrangement controls. The colour scheme distinguishes blue groups, green sections and amber Coda markings or independent section edits. Light and dark themes adapt the colours. Use the appearance menu to select Light, Dark or System.

## Editing songs

### Metadata and chord definitions

Edit title, artist, composer, key, style, tempo (BPM), meter and bars per row. Supported meters are 4/4, 3/4, 2/4, 6/8, 5/4, 7/8 and 12/8; row widths are 2, 3, 4, 6 or 8 bars.

Click **+ New section** to choose a name and bar count, or **+ Reuse section** to open a custom picker and insert an existing definition. The section dropdown changes the referenced definition, not just its label. The occurrence retains its position and repeat count. **Rename** changes the display name of an occurrence or renames the shared definition and linked occurrences; chords and repeats are preserved.

Each numbered input is one bar. Generic notation examples:

| Input | Meaning |
| --- | --- |
| `Am7` | One chord |
| `Am7 D7` | Multiple chords in a bar |
| `C/E` | Slash chord |
| `F#m7b5` | Half-diminished chord |
| `NC` | No chord |

Separate chords with spaces. Precise beat and offbeat positions are not supported. The Bars control accepts 1–256 bars; reducing it removes trailing bars. Shared definition edits affect every referencing occurrence.

### Transpose a song

Tap the interactive **Key** card in View mode, or **Change key / transpose** in Edit mode. Set a valid starting key in Edit mode if necessary, then select a target key using the custom key-tile picker. The interval is shown in semitones. **Apply transpose** changes the saved song key and all chord definitions, including private variations and occurrence-level bar overrides.

Major/minor tonality, chord suffixes and slash bass notes are preserved; notes are respelled using sharps or flats according to the target key. No-chord and recognised repeat placeholders are left alone. Shared definitions are transposed once, and group structure, repeats and Coda markers are unchanged. Unrecognised chord tokens can block transposition before any changes are applied.

The picker highlights the current key separately from the selected target. The operation is undoable in the current session. PDF, iReal Pro and JSON exports reflect the new key. Editing the key metadata directly does not transpose chords; use the interactive Key card or Change key / transpose control for that operation.

### Repeats and groups

**Plays** means total passes, not additional repeats. For example, four bars with Plays set to 4 represent 16 played bars. The UI normally offers 1–8 passes.

1. In Edit mode, select two or more consecutive items using their selection controls.
2. Choose **Create group**, enter a name and set total plays.
3. Each child retains its own repeats. Groups may contain nested groups.
4. Use **Add section** to insert a new child, and drag individual sections into groups or between levels. Moving a section across a repeated group boundary changes its playback count.

Arrow buttons reorder items within their current list. Whole groups can be reordered within their current list; cross-level group moves are restricted. **Ungroup** dissolves a single-pass group; a repeated group becomes an ungrouped repeat range so its playback is preserved. Use **Restore group** to restore it or **Remove group repeat** to release the children without the outer repeat. Undo is available for these changes.

### Independent section edits

Choose **Edit section separately** when available to create a private definition for that occurrence. It is highlighted as **Edited separately**. Changes apply to every pass of that occurrence, but not to other occurrences using the original definition. **Revert to shared section** discards the variation after confirmation.

### Coda

Check **⊕ Coda** on an individual section to mark the start of the final ending. The designation is occurrence-specific, saved in JSON, and visible in the chart. The section name need not be Outro or Coda.

For the current iReal exporter, the supported explicit Coda structure is a repeated main group at the beginning of the song, followed immediately by the marked ending section. Mark only that first ending section; subsequent sections also belong to the ending. The main form uses player-level repeats, while the ending has its own section repeats. Unsupported marker placements result in an export error.

Older backups without explicit Coda flags can still use automatic detection for a repeated main group with internal repeats followed by sections named Outro, Coda or Tag (case insensitive). Explicit flags take precedence.

### Undo and redo

Use the Edit toolbar or Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z (Ctrl+Y also supported). History retains up to 100 undo steps for the current page session, not across reloads. Back up important edits.

## Exporting

### PDF

- **PDF · current song** prints the active song.
- **PDF · selected songs** prints checked songs in sidebar order.
- Choose Save as PDF in the browser print dialog. Each song begins on a new page; longer charts can span pages.
- Compact PDF charts retain group hierarchy, section repeats, Coda labels and metadata. In Edit mode, **Use expanded PDF** writes out all passes; **Enable compact charts** restores compact PDF output.
- Arrangement-only mode does not change PDF output. Printed charts use monochrome-friendly styling.

### iReal Pro

1. Set the key and fill every bar (use NC for no chord).
2. Choose **iReal Pro · current** or **iReal Pro · selected songs**.
3. Allow the browser to open iReal Pro if prompted. No intermediate HTML download is required.
4. Verify imported notation, tempo, repeat counts and playback in iReal Pro.

The exporter generates native `irealb://` URLs with song metadata, chord notation, tempo and player repeat count. It supports up to four chord symbols per bar and converts common chord spellings. It consolidates identical consecutive sections and tries a denser row layout if the initial layout exceeds 12 systems of 16 cells. Charts that still exceed the limit produce an error instead of being split.

Nested repeat blocks are not emitted directly. Where necessary, the outer repeat is written out while retaining inner repeats. For eligible Coda arrangements, the exporter instead attempts to represent the main form using player-level repeats and the ending with a Coda marker.

A non-blocking launch notification offers **Didn't open?** for installation and retry assistance. An automatic error dialog appears only if requesting the launch throws an exception. The browser cannot reliably detect external application installation or successful launch.

## Saving, backup and sharing

Local saving uses browser localStorage (`chordstudio-v2`); data is isolated by browser profile and origin. The app migrates legacy `chordstudio-v1` data. JSON backups use schema version 2, with support for older formats. There is no automatic cloud synchronisation.

### Local and URL import

- **Backup JSON** downloads the complete editable songbook.
- **Import songbook → JSON file** reads a local backup.
- **Import songbook → From URL** accepts public HTTPS endpoints returning valid songbook JSON, including S3, other object storage and web servers. GitHub /blob/ links are automatically converted to raw links. The source must permit cross-origin browser requests (CORS). Imports are read-only and do not upload or modify the source.
- For a non-empty local songbook, ordinary imports offer Merge or Replace. Merge skips matching IDs with identical content; changed songs with matching IDs become separate imported copies. Replace overwrites the songbook. An empty songbook imports directly.
- Imports validate the schema and arrangement before changing local data. The local file limit is 10 MB; remote imports also have a size limit.

### Shared links

Use **Share songbook link** to generate a URL pointing to a public HTTPS JSON backup. This shares the published remote file, not local edits. The current remote source is remembered locally and prefilled; local-file replacements or merged imports have no single remote source. Do not share private or signed URLs, and note that URL shortening sends the entire sharing URL, including source query parameters, to the selected provider.

**Important:** Opening a shared songbook link automatically replaces the recipient's local songbook after successful validation, without a merge/replace prompt. Back up local work first. Replacement establishes a new original baseline and clears the undo/redo history.

The repository's short built-in link is [`?s=~songbook`](https://farhanrahman.github.io/chord_studio/?s=~songbook). It loads the latest available remote backup when opened; it is not a pinned historical snapshot. The full link uses a URL-encoded public HTTPS source in the `songbook` query parameter.

Optional **Shorten URL** uses is.gd or v.gd. It sends the public sharing URL to the chosen third-party service. If shortening fails, copy the full URL instead. Only publish material you have permission to share.

### Repository songbooks

The sidebar dropdown automatically discovers JSON files in the public GitHub repository's `songbooks/` directory on the main branch. Load opens the ordinary import flow; Copy link generates a sharing URL. Refresh to discover new files. If discovery fails, the application retains its known list (initially default.json and songbook.json).

### Default songbook and resets

On first use, when no current or legacy local songbook exists, the app fetches and validates [songbooks/default.json](songbooks/default.json). It contains the latest Ashes to Ashes arrangement copied from songbook.json. No chart template is embedded in index.html. A shared songbook URL takes precedence over first-run default loading. Saved local songbooks, including intentionally empty ones, remain unchanged on ordinary page loads. If the default cannot be fetched, the app displays an error and offers retry using the retry button; existing data is not replaced by a failed request.

**Reset song** restores the current song from its stored original baseline and clears its undo/redo history while retaining other songs' history. **Reset original songbook** restores the stored baseline and clears all history. Imports that replace the book establish a new baseline; merged and newly created songs add their original states. The baseline is persisted locally.

To load the latest default.json again, choose it from the Repository songbooks dropdown and replace the current book. Resets and replacement imports are not undoable. Back up changes first.

### Application updates

The hosted app displays its build number in the sidebar and checks for updates on load, when returning to the page or reconnecting, and roughly every two minutes while visible. **Check for updates** triggers a manual check. When a different build is detected, **Save & reload** verifies local storage before reloading with a versioned URL; **Later** dismisses the offer. Undo history does not survive a reload. Update checks are not available for local file URLs.

## Privacy

Songbook editing and storage are local. Public URL import contacts the source host, repository discovery contacts GitHub, optional link shortening contacts the selected provider, and hosted update checks fetch the application HTML.

Optional Umami Cloud analytics run only on the hosted app after consent. The application sends page/feature usage and basic browser context, not song titles, chord progressions or backup contents. Accept or reject at first launch, or change the choice via **Analytics preferences**. See [Umami privacy policy](https://umami.is/privacy).

## Technical overview

| Field | Purpose |
| --- | --- |
| `schemaVersion`, `templateVersion` | Backup format and legacy template compatibility metadata |
| `songs` | Songbook entries and metadata |
| `defs` | Chord definitions with IDs, names and bar strings |
| `tree` | Ordered nested arrangement |
| `ref` | Reference to a chord definition |
| `repeat` | Total plays of a section or group |
| `children` | Group children |
| `coda` | Explicit ending marker on a section occurrence |
| `originalRef` | Original definition for independent edits |
| `detached` | Ungrouped repeat range |
| `order` | Expanded arrangement for compatibility |
| `compact` | Compact versus expanded PDF setting |

Key functions: `transposeSong()`, `transposeBar()`, `parseSongKey()`, `normalize()`, `expand()`, `displayPlan()`, `chart()`, `render()`, `irealCompactPlan()`, `irealForm()`, `packIrealRows()`, `irealMusic()`, `exportIreal()`, `launchIreal()`, `validateImport()`, `mergeImported()`, `save()` and `checkAppUpdate()`.

## Known limitations

- No server-side storage, accounts, live collaboration or persistent undo history.
- No precise beat-position editor, arbitrary D.S./D.C. or first/second-ending controls.
- iReal export has finite chart capacity and restricted nested repeat/Coda handling.
- External protocol launch detection is browser-dependent.
- Remote imports require publicly accessible HTTPS files with CORS permission; URL shortening depends on third-party availability.
- Live browser interactions, print layouts and actual iReal Pro import/playback require manual verification. The supplied song arrangements have not been independently verified against recordings.

## Project files

- [index.html](index.html) — standalone application, hosted through GitHub Pages.
- [README.md](README.md) — documentation.
- [songbooks/songbook.json](songbooks/songbook.json) — shared editable songbook backup.
- [songbooks/default.json](songbooks/default.json) — first-run songbook.
- `chord-studio.json` — locally generated backup when exported.

No software license is specified in this documentation.
