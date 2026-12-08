Owns recording readings, decoding to `Score`, per-note lyrics and the homr replacement; readers and measured evidence register live in spike repo's audio2sheet folder.

# Audio source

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

#### Decoding the readings

- Decode readings folders into the same `Score` as PDF decoders; retain layout, final checks, favourite tone, piano sheet and practice video unchanged. Why: another downstream path drifts from the proven pipeline.
- Let readers write readings files and decoders only read them. Why: model-free decoder tests and individual reader reruns rebuild only dependent readings.
- Encode readings as plain text or JSON parsed with the standard library, using the formats below. Why: readers' model environments keep MIDI and chord libraries outside muse.
- Route audio through every source-PDF consumer in the audit table below. Why: each reads or assumes a source PDF.
- Retain PDF-only readers `bravura`, `leland`, `symbolfont`, `pdftext` for PDF sources and generated-PDF checks for both sources. Why: generated sheets share checks.

| Reading | Format |
| --- | --- |
| Repaired grid | `<seconds>\t<beat in bar>` per beat |
| Chords | `<start>\t<end>\t<root>:<quality>[/<bass>]`, Harte syntax |
| Melody, each key line | JSON list of `{start, end, pitch}`, seconds and MIDI numbers |
| Placed words | JSON list of `{start, end, lyric, line}` |
| Fold plan, cues | JSON already written by readers |

| Consumers | Scope |
| --- | --- |
| Discovery, source descriptor | Source discovery |
| `song`, `model`, `musicxml`, `preflight`, `oracle` | Decoding and checks |
| `buildcache`, `build`, `layout`, `port`, `piano` | Builds |
| `verify`, `navigate`, `inverse`, `gate`, `fullcheck` | Verification |
| `status`, `publish`, `practice`, `report` | Delivery |

#### Voices and lyrics

- Carry each given sung syllable on its own note, preserving spelling and syllabic role: single, begin, middle or end. Why: MusicXML stores words on individual notes.
- Carry lyrics from model through `musicxml.write` as `<lyric number="1">`. Why: un-emitted lyrics disappear from printed sheets.
- Write male voices an octave above sounding pitch and female voices at pitch, deciding per sung phrase. Why: vocal register determines readable pitch.
- Split melody at rests; group phrase medians; treat 2 groups more than 7 semitones apart as a duet and raise only low-group phrases. Why: female solos' low phrases must stay at pitch.
- Raise the whole melody with 1 group whose median lies below middle C. Why: solo medians identify register.
- Use the register measurements below to distinguish solos and duets. Why: per-phrase cuts alone raise low female solo phrases.
- End notes at divergent bar lines and start the next unbound, using the boundary table below. Why: nonadjacent unrolled halves prevent MuseScore unrolling, exiting 1 without reason.
- Exclude the demo's 1 tie out of its To Coda bar from valid scores. Why: this tie breaks its gate.
- Keep every syllable-carrying note unmerged. Why: merged notes lose printed words.

| Measurement | MIDI pitch |
| --- | --- |
| Male medians | 56 to 57 |
| Female median | 64 |
| 2 duets' phrase groups | Near 50 and near 65 |
| Female solo's lowest phrases | 58 |

| Direction | Divergent boundaries |
| --- | --- |
| Out of | To Coda, jump, end-repeat bar |
| Into | Segno, coda, start-repeat bar |

#### Finding and keying a song

- Discover `<Name>-<Key>.audio` readings folders beside source PDFs; decode by suffix, derive key from name and check decoded key like PDF printed keys. Why: downstream songs share name-and-key identity.
- Read audio titles from source folder's `titles.json`; refuse missing entries and name the file. Why: recordings lack title pages; guesses print on sheets.
- Key build records on recording, description and every reading, as PDF builds key on source. Why: recording changes and reader reruns must stale sheets.
- Keep fetched compression for `recording.<ext>` inside its `.audio` folder. Why: cross-checks need recordings; private source repos avoid raw recording sizes.

#### The gate and the extras

- Render finished scores through MuseScoreLite; compare each played bar's chroma against recording and shuffled-bar control in the gate. Why: homr needs absent source PDFs; gate evidence must be independent of decoding.
- Refuse median below 0.6 or control margin below 0.15; name bars below 0.6 diagnostically. Why: the demo measures 0.908 median against 0.675 shuffled.
- Run external `MUSE_AUDIOCHECK`, else `audiocheck` on path, as `<command> <recording> <grid.txt> <rendered.wav> <rendered.mid>`; judge exit status, reporting output as reason. Why: chroma needs numerical libraries in readers' environments, outside muse.
- Select the command like homr's `MUSE_HOMR`; key passes on its `--identity` output, a judging-code digest, never its path. Why: code changes must invalidate passes.
- Refuse status or gate runs finding audio songs without the command. Why: audio requires independent checks.
- Build audio extras from its own build: favourite tone by tone map, piano sheet and practice video from its own final scores. Why: rebuilding finished scores re-lays fixed lines and fails layout.

## NEVER

- Never publish recordings or stems. Cost: sheets repo carries scores and prints only.
- Never skip audio's independent gate check because homr cannot run. Cost: decoder judges itself.

## Pairs with

| Read | For |
| --- | --- |
| `pipeline.md` | Build, gate and records shared with PDF songs |
| `practice-video.md` | Video from audio's own final score |
| `tone-map.md` | Printed favourite tone |
