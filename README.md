# Barline

A quick chord chart editor that runs in the browser. Everything is in one file, `index.html`, with no build step.

## Features

- **Edit right on the chart:** click a lyric, chord line, note or section name to edit that line in place (Enter starts a new line, ↑/↓ move between lines, Esc cancels). Click a chord to change or delete it, or click the space above a word to add one. Click the title area for song details (title, artist, key, tempo, CCLI…). **+ Line** and **+ Section** add parts, you can paste a chart anywhere on the page, and Ctrl+Z / ⌘Z undoes. **Edit text** shows the whole song as text.

- **Lyrics with chords:** `[G]Lights on the [D/F#]harbor` puts each chord above its word.
- **Copy straight from a web page:** when you copy a chart from a site like SongSelect, Barline reads the page's formatting, so each chord lands on its word and the header (title, writers, key, tempo, time) and CCLI footer are filled in. If a paste comes out wrong, **⋯ → Save last paste** saves exactly what was copied so it can be looked at.
- **Paste from other chord charts:** chords written on the line above the lyrics are converted to `[bracketed]` chords automatically, and labels like `Chorus (x2)` or `Verse 1:` become sections. Extra spaces between words (often used to show a held note) are removed, and a chord that sat over a gap attaches to the next word. The song header is filled in too: title and artist from a first line like `Song chords by Artist` or `Song - Artist`, the key worked out from the chords (or taken from a pasted `Key:` line), and empty Tempo and Time lines ready to fill. Use **Paste as-is** in the notice to undo, or **[C] Bracket chords** to convert text already in the editor.
- **Bar charts:** `C | Am | F G | C`, with repeat signs (`||: … :|| x2`), `%`, `N.C.` and beat slashes.
- **Song info buttons** (Title, Artist, Key, Tempo, Time, Capo, Feel): click one to jump to that header line with its value selected. A missing line is added in the right place with a placeholder such as `Title here`. A ✓ shows which ones are filled in.
- **Drag chords** in the chart to move them to another word or syllable; hold **Option** (Alt) while dropping to copy instead. A marker shows where the chord will land, and dropping in the gap after a word snaps to the next word.
- **Chord palette** for the current key, with extensions (7, maj7, sus4, add9…). Click a chord in the chart to select it, then tap a palette chord to replace it.
- **Transpose** with the toolbar, Alt+↑/↓, or the Key menu. Switch to Nashville numbers with one click.
- **Lead sheet style** (the default): Verdana title and credits with a bold `Key - E | Tempo - 125 | Time - 4/4` line, Open Sans chart, bold uppercase section names, bold chords tight over the lyrics with raised extensions (C#m⁷, A², B⁽⁴⁾), two columns, no bar lines. Add `CCLI:`, `Copyright:` and `License:` lines to print a copyright block at the end. Format → Style → Barline switches back to the original look.
- **Format panel:** fonts, chord and lyric sizes, chord colour, section label style, one or two columns, spacing, paper size.
- **Duplicate:** ⋯ → Duplicate chart (or Duplicate in a library preview) makes an editable copy, titled “(copy)”, “(copy 2)”…, with the same formatting.
- **Preview:** tap a song in the library to preview its chart without leaving the list; Open (or a double-click) opens it, and + Add to set puts it straight into a set.
- **Sets:** in Songs → Sets, build an ordered set list: + Add songs… lets you tick several songs at once (👁 previews each) and adds them in the order you ticked them. Open a song from a set and a bar above the chart steps back and forth through the set (‹ ›, or Alt+[ / Alt+]); Stage view then plays the set from that song. Export the whole set as separate PDFs (one per song, saved into a folder you pick in Chrome/Edge, or as a .zip elsewhere), one print job of every chart, one Word file (each song on a new page), or a .zip of ChordPro or text files. Drag the ⠿ handle to reorder and play it in stage view. Swipe, use the ‹ › buttons or the arrow keys to change songs. Page Down and Page Up work too, which suits page-turner pedals.
- **Nashville number charts:** charts written in numbers (1, 6m, b7/7b, 2m7, 5/7) are converted to chords in the song's key, taken from a Key line or the file name (…_C.pdf), else C. Show them as numbers again with ⋯ → Nashville numbers.
- **Lead sheets are skipped:** sheet-music lead sheets (staves, "Words and Music by", D.S. al Fine) are listed as needing attention instead of being imported as a messy chart.
- **Chart from audio** (Songs → ♫ Chart from audio…): choose a recording (mp3, m4a, wav…) and Barline works out the chords, key, tempo and time signature in your browser. It recognises major, minor, 7, maj7, m7, sus2, sus4, dim and slash chords, follows tempo drift, corrects for recordings not tuned to A=440, detects 4/4, 3/4 and 6/8, and allows up to four chords per bar. Paste the lyrics too and tap along (Space) as each line starts, and the chords are placed on the lyrics (taps snap to the beat); without lyrics you get a bar-line chart. Always check by ear.
- **Not a chord chart?** Pasting text with no chords onto the page shows a message instead of pasting it (the Edit text editor still accepts anything).
- **Auto-add charts from this device:** in Songs, click **Choose charts folder** and pick the folder where you keep downloaded charts. Every chart in it (SongSelect PDFs, other chords-over-lyrics PDFs including web pages saved as PDF, PDFs that are only a picture of a chart (read with OCR), ChordPro .cho/.chopro/.pro files, Word .docx files, photos or screenshots (.png/.jpg, read with OCR) and plain text charts) is converted and added to your library: chords bracketed, title, writers, key, tempo, time and CCLI details filled in. New and changed files are picked up whenever you open Songs (or with **Rescan**); songs you have edited are never overwritten, and songs you delete are not re-added. Charts that can't be converted are listed with the reason. Folder access is remembered in Chrome and Edge; other browsers ask each visit.
- **Find charts on this device:** search the chosen folder; each match has **Open** (or **Add**) and **Copy**. **Import…** also accepts PDFs, ChordPro, Word documents and images.
- **Stage pages:** when a song is too big for the screen, stage view breaks it into screen-sized pages instead of scrolling, keeping sections and chord/lyric pairs together. Swipe, use Prev/Next, or press →/←, Page Down/Up or Space; in a set, paging past the last page moves to the next song.
- **Fit to screen** in stage view scales each song so all of it is visible, using two columns on wide screens when that gives bigger text. A+ and A− switch back to manual size.
- **Light and dark mode:** **⋯ → Theme** switches between Auto (follows your device), Light and Dark, and remembers your choice.
- **Editable downloads** (⋯ menu): **Word (.docx)** with chords on their own line above the lyrics in a fixed-width font so they stay aligned while you edit (opens in Word, Pages and Google Docs), and **ChordPro (.cho)** for chord chart apps such as OnSong and Planning Center.
- **Print / PDF** via the browser's print dialog (choose "Save as PDF").
- **Song library** saved in the browser, plus .txt download and import. Stage view for performing.

Barline opens on a blank song each time. Start typing or paste a chart, and the song joins your library; open earlier songs from **☰ Songs**.

## Use it

Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Chart syntax

```
Title: Harbor Lights
Key: G
Tempo: 92
Time: 4/4

[Verse 1]
[G]Lights on the [D/F#]harbor, [Em7]boats coming [C]in

[Chorus] x2
||: C | G | D | Em :||
> Drums in
```
