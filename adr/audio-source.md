# Audio source

Owns how a recording enters muse as 1 more source encoding: the folder a recording's readings live in, the decoder that turns them into the same `Score` every PDF decoder produces, the per-note lyric that model and writer carry, and the check that stands in for homr; the readers that produce the readings live in the spike repo's audio2sheet folder, beside the register holding their measured evidence.

```mermaid
flowchart LR
    Rec[recording + its description] --> Readers[readers: stems, grid, chords, words, melody, fold, key lines, cues]
    Readers --> Folder[readings folder]
    Folder --> Decoder[audio decoder]
    Decoder --> Score[Score with a lyric per note]
    Score --> Pipeline[layout, final checks, favourite tone, piano sheet, practice video]
    Score --> Cross[gate: score rendered back to audio, compared bar by bar with the recording]
```

## MUST
- Decode a recording from a readings folder into the same `Score` a PDF decoder returns, so layout, the final checks, the favourite tone, the piano sheet and the practice video run unchanged. Why: the downstream pipeline is proven, and a second path through it would drift from it.
- Carry each sung syllable on its own note as the given lyrics spell it, with its syllabic role (single, begin, middle or end), from the model through `musicxml.write` as `<lyric number="1">`. Why: MusicXML keeps a word only on its note, so a lyric the writer does not emit is lost from the sheet.
- Write a male voice an octave above its sounding pitch and a female voice at pitch, deciding per sung phrase: split the melody into phrases at rests, group the phrase medians, and when they fall into 2 groups more than 7 semitones apart treat the song as a duet, raising the low group's phrases only; with 1 group, raise the whole melody when its median lies below middle C. Why: measured, male medians sit at 56 to 57 and a female at 64, and the 2 duets' phrases split into groups near 50 and near 65; a female solo's lowest phrases reach 58, so a cut per phrase alone would raise them.
- Never merge away a note that carries a syllable. Why: a merged note drops its word from the printed line.
- Keep a readings folder as files the readers write and the decoder only reads: the repaired grid, the chords, the melody, the placed words, the fold plan, the key lines and the cues. Why: a decoder that reads files is testable without any model, and a rerun of 1 reader rebuilds only what it feeds.
- Write every reading as plain text or JSON the decoder parses with the standard library: the grid as `<seconds>\t<beat in bar>` per beat, the chords as `<start>\t<end>\t<root>:<quality>[/<bass>]` in Harte syntax, the melody and each key line as a JSON list of `{start, end, pitch}` in seconds and MIDI numbers, the words as a JSON list of `{start, end, lyric, line}`, and the fold plan and cues as the JSON the readers already write. Why: the readers run in their own model environment, so muse needs no MIDI or chord library to read them.
- Find an audio song in a source folder as a folder named `<Name>-<Key>.audio` holding its readings, beside the PDF sources, and decode it by that suffix; take its key from the name and check it against the decoded score exactly as a PDF's printed key is checked. Why: every later step keys a song on its name and key, so an audio song keeps the same shape.
- Take an audio song's title from the source folder's `titles.json` and refuse a song with no entry, naming the file. Why: a recording has no page to read a title from, and a guessed title would print on the sheet.
- Key an audio song's build record on its recording, its description and every reading, the way a PDF song's is keyed on its source. Why: a changed recording or a rerun reader must make the sheet stale.
- Cross-check an audio source in the gate by rendering its finished score back to audio with MuseScoreLite and comparing each bar's chroma with the recording's, beside a shuffled-bar control, refusing a bar under 0.6 or a margin over the control under 0.15. Why: homr reads a source PDF, which a recording has none of, and the gate needs evidence independent of the decoder; the demo scores a median of 0.908 against 0.675 shuffled.
- Make an audio song's extras from its own build: its favourite tone by the tone map, its piano sheet and its practice video from its own final scores. Why: feeding a finished score back into a build re-lays fixed lines and fails layout.
- Route an audio source through every module that assumes a source PDF, as an audit of every PDF read in muse found them: discovery and the source descriptor, `song`, `model`, `musicxml`, `preflight` and `oracle`, `buildcache`, `build`, `layout` and `port`, `piano`, `verify`, `navigate` and `inverse`, `gate`, `fullcheck`, `status`, `publish`, `practice` and `report`; keep the PDF-only readers (`bravura`, `leland`, `symbolfont`, `pdftext`) for PDF sources and every generated-PDF check for both. Why: every one of them reads or assumes a source PDF.

## NEVER
- Never publish a recording or its stems. Cost: the sheets repository carries scores and prints only.
- Never skip the gate's independent check for an audio source because homr cannot run. Cost: the decoder would then judge itself.

## Pairs with
- `pipeline.md` — the build, the gate and the records an audio song shares with every PDF song.
- `practice-video.md` — the video an audio song's own final score produces.
- `tone-map.md` — the favourite tone an audio song prints in.
