# Chord Studio

A standalone, browser-based chord chart editor and songbook manager for rehearsals, live performance and iReal Pro exchange.

**Live app:** [Open Chord Studio](https://farhanrahman.github.io/chord_studio/)

## Getting started

1. Open the [hosted application](https://farhanrahman.github.io/chord_studio/) or open `index.html` locally in a modern browser.
2. Select the preloaded song or click **+ New song**.
3. Edit the song metadata, arrangement and chords.
4. Use **Toggle chart preview** to inspect the chart before exporting.

No installation, server, package manager or build step is required. The application is a single HTML file containing HTML, CSS and JavaScript. iReal Pro must be installed separately to import its charts.

## Features

- Undo and redo songbook edits using toolbar buttons or keyboard shortcuts (Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z; Ctrl+Y also supported). History is limited to 100 undo steps and lasts for the current page session.

- Multiple songs in a single songbook, with selectable export membership and ordering.
- Song title, artist, composer, key, style, tempo (BPM), meter and bars per row.
- Editable chord grids and reusable named sections.
- Explicit repeat counts for individual sections and groups.
- Drag-and-drop reordering and movement arrows that are disabled at list boundaries.
- Custom dropdown menus and section creation dialogs.
- Independent section variations with visual highlighting and a revert option.
- Compact and expanded printable charts, combined songbook PDFs, iReal Pro import HTML and JSON backups.

## Editing a song

### Sections and chords

Click **+ New section** to enter a name and bar count. Use the section-description dropdown to select an existing name. To reuse a chord progression, select its definition in the reuse dropdown and click **+ Reuse section**.

Enter chords directly into each numbered bar. Examples below are generic notation examples, not a song transcription.

| Input | Meaning |
| --- | --- |
| `Am7` | One chord in a bar |
| `Am7 D7` | Two chord changes in a bar |
| `C/E` | Slash chord |
| `F#m7b5` | Half-diminished chord notation |
| `NC` | No chord |

Separate multiple chords within a bar with spaces. Each input field represents one bar. Precise beat or offbeat positions cannot currently be specified.

The **Bars** control accepts 1–256 bars. Increasing the count adds empty bars; reducing it permanently removes trailing bars, including their chords. Changes to a shared definition affect all sections referencing it.

### Repeats

Use the **Plays** dropdown directly on a section or group:

- **Once**: one pass, no repeat.
- **2 ×**: two total passes.
- **3 ×**: three total passes, and so on (normally up to eight).

For a 16-bar section with two plays, the editor stores 16 bars and the playback arrangement contains 32 bars. No manual duplication is needed.

### Groups

1. Select the **Group** checkboxes on at least two consecutive top-level sections.
2. Click **Group selected sections** and enter a group name.
3. Set the group's **Plays** count in its header.

A group repeats its complete sequence of children. Each child retains its own bar count and repeat control. Use **Add section** in the group header to create another child, or **Ungroup** to expand the group into individual section occurrences while retaining its total passes.

Drag handles and arrow buttons move sections within their current group, or move top-level items (including entire groups) within the song. Cross-group dragging and grouping existing groups are not supported by the current UI.

### Shared sections and variations

By default, reused sections share the same chord data. To make a particular arrangement item independent:

1. Click **Edit section separately** (when available).
2. Edit the independent chord grid or bar count.
3. The section is highlighted and marked **Edited separately**.
4. To discard the variation, click **Revert to shared section** and confirm.

A separate edit applies to every pass of that particular arrangement item. To vary just one pass of a repeated group, ungroup it first, then edit the relevant occurrence separately. The original shared definition is retained when creating a variation.

## Default songbook

The current template includes the user's supplied arrangement of *Ashes to Ashes* (David Bowie), in A-flat, 4/4, at 120 BPM.

| Arrangement item | Bars per pass | Plays |
| --- | ---: | ---: |
| Section A (group) | 66 | 2 |
| ↳ Head | 32 | 1 per group pass |
| ↳ Verse | 8 | 1 per group pass |
| ↳ Pre-chorus | 8 | 1 per group pass |
| ↳ Chorus | 18 | 1 per group pass |
| Outro | 16 | 2 |

The arrangement contains **82 compact written bars** and **164 played bars**. The Outro has its own 16-bar definition, independent of Head. The supplied metadata and chords are editable; they have not been independently verified against the recording.

## Exporting

### PDF

- **PDF · current song** prints the active song.
- **PDF · selected songs** prints all songs checked as **Include in book**, in sidebar order.
- Choose **Save as PDF** in the browser print dialog. Each song starts on a new page; longer songs may span pages.
- Charts include song title, artist, key, meter and tempo when specified.
- Compact charts use repeat blocks. Click **Use expanded PDF** to write every pass in sequence; **Enable compact charts** restores the compact view.

### iReal Pro (formerly iReal b)

1. Set the song key and fill every bar (use `NC` for no chord).
2. Click **iReal Pro · current** or **iReal Pro · selected**.
3. Open the downloaded `ireal-import.html` on a device with iReal Pro installed.
4. Follow the individual import link or **Import all charts**.

The exported HTML contains `irealbook://` links using the open exchange protocol, not native `irealb://` encoding. The browser must have a registered application handler for the link. If it reports that no handler is registered, install iReal Pro on that device and try again.

The exporter uses compact notation regardless of the PDF setting. It converts common chord spellings, supports up to four chord symbols per bar, and attempts to fit each chart into a maximum of 12 systems. If a chart cannot fit, it reports an error rather than splitting a song. Inner section repeats are written out inside repeated groups to avoid nested repeat notation. Tempo is included in PDFs but is not passed in the current iReal export payload. Import rendering, section label placement and playback repeat counts should be verified in iReal Pro itself; end-to-end compatibility has not been established.

## Saving, backups and migration

The application automatically saves to browser local storage under `chordstudio-v1`. Storage is local to the browser/profile and may vary by local file URL; there is no cloud sync.

- **Backup JSON** downloads `chord-studio.json` with the full editable songbook.
- **Import JSON** loads a backup and replaces the current songbook after confirmation.
- Back up before switching HTML versions, browsers or devices, and before clearing browser data.
- Previously saved songs take precedence over the embedded default template.
- Legacy flat arrangements are converted into explicit repeat items and groups. For the bundled song, a first group named `Main group` is renamed `Section A`.

## Technical overview

The app has no external runtime dependencies. Its data model uses:

| Field | Purpose |
| --- | --- |
| `defs` | Named chord definitions, each with an ID and array of bar strings |
| `tree` | Ordered arrangement of section nodes and group nodes |
| `ref` | Section node's reference to a chord definition |
| `repeat` | Total passes for a section or group |
| `children` | Ordered child sections of a group |
| `originalRef` | Original shared definition for a separately edited section |
| `order` | Expanded flat arrangement maintained for legacy compatibility |
| `compact` | Whether PDF output uses compact repeat blocks |

The main functions are `normalize()` (legacy migration), `expand()` (playback arrangement), `compactPlan()` (repeat-aware output), `render()` (editor), `chart()` (printable chart), `irealMusic()` and `exportIreal()` (iReal exchange), and `save()` (local persistence).

## Known limitations

- No cloud storage, collaborative editing, undo history or automatic recovery of deleted bars.
- No dedicated beat-level timing, first/second endings, D.S. or Coda controls.
- No native `irealb://` export or tempo transfer to iReal Pro.
- Long or dense charts may exceed the iReal exporter layout limit.
- Live browser interactions, print rendering and iReal Pro playback require manual verification.

## Project files

- `chord-studio-section-a.html` — current standalone application.
- `README.md` — this documentation.
- `chord-studio.json` — editable songbook backup generated by the app (when exported).
- `ireal-import.html` — iReal import document generated by the app (when exported).

No software license has been specified.
