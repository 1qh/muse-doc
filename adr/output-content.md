Owns final sheet content.

# Output content

## MUST

#### What prints

- Keep notes, chords, tempo, section marks, repeats, band cues and hint lyrics; drop source text containing only punctuation. Why: performance sheets need music, not lone-dot print dust.
- Refuse sizes where segno or coda touches a neighbouring chord on its baseline. Why: sign and chord root merge into 1 smudge.
- Print the title small, once, at every page's top right. Why: readers find stacked sheets by their corners.
- Set all text in SF Pro Display, installed from Apple on every score-editing machine. Why: all 4 styles carry every Vietnamese letter.
- Make chords biggest, with at least 0.75 chord font size of clear space between 2 chords. Why: chords get read first.

#### Chords and signs

##### Chord placement

- Keep chord baselines within 2.5 staff spaces of staff tops on lines without notes. Why: the gate needs a stated distance; layout seats chords just above.
- Assign chords to bars holding the note or rest beneath, never by fixed barline distance. Why: long names can start left of their bars.
- Assign eventless chords whose names cross barlines to the next bar. Why: name starts alone do not locate bars.
- Place chords on true beats using the event rules below; read written rests exactly like notes. Why: early chords sound wrong despite looking right.
- Check chord beats against independently read onsets in the gate, never the placement function. Why: placer-based checks pass every placement error.
- Left-align beat-1 chords exactly at barlines without gaps, with or without notes; place them immediately after clef and key at line starts. Why: consistent placement reads quickly; centring shifts with name width.
- Left-align mid-bar chords to their beats. Why: placement must show musical time.
- Seat chords about 1 staff space above staff on 1 baseline per line, clearing its highest note. Why: close chords belong visibly to their bars.
- Judge chord height on noteless lines from the highest mark under the chord row, else staff top, using the marks below. Why: shared baselines must clear those marks.

| Bar contents | Lone chord | Several chords |
| --- | --- | --- |
| Whole-bar rest only | Beat 1 | Real beats by order |
| Notes or rests with individual lengths | Beat 1 unless exactly over a source event in the 2nd half | Source-aligned events |
| Half rest and 2 quarter rests | Same event rule | Beats 1, 3 and 4, never even spread |

| Mark under chords | Height reference |
| --- | --- |
| Volta bracket | Bracket |
| Volta number or other text | Text |
| Hairpin | Hairpin |

##### Chord spelling

- Spell a chord root inside the key's scale with the scale's letter, whatever the source printed (D#m: E#, never F; Gm: Eb, never D#); keep chromatic roots as printed. Why: a player reads the key's own letters; a twin letter breaks the scale.
- Spell a slash bass that is a tone of its chord with the chord tone's letter (D/F#, never D/G♭); otherwise by the root rule. Why: the bass names a chord tone.
- Keep note spellings as the printed source has them. Why: composers spell chromatic notes by harmony, flat-side or sharp-side.
- Refuse in the gate every built score, transposed variants included, whose root or bass breaks these rules. Why: transposition copies a source misspelling into every key.

##### Chord forms

- Print shortest equivalent chord forms from the table; retain other forms. Why: short names read faster and save line space.
- Require identical MuseScore playback for long and short forms in every MuseScore file; print through a custom chord file. Why: printed chords must sound right.
- Keep long names when short forms cannot match playback. Why: playback equivalence outranks brevity.

| Long form | Short form |
| --- | --- |
| `maj7` | `Δ7` |
| `maj9` | `Δ9` |
| `add2`, `add9` | `2` |
| `sus4` | `sus` |
| `m7(b5)` | `ø` |
| `dim` | `°` |
| `dim7` | `°7` |
| `7(b9)` | `7♭9` |
| `m7(add4)` | `m7add4` |
| `mmaj7`, source `mM7` or `mMaj7` | `mΔ7` |

##### Signs and jumps

- Use built-in segno and coda signs, enlarged through the score application's size setting. Why: raw characters behave as plain text.
- Print signs in the chord row on every sheet, at least 1.6 times chord size, in outlined boxes bolder than source boxes. Why: jumps need instant recognition; only signs exceed chord size.
- Colour segno red and coda blue. Why: distinct signs speed navigation.
- Keep every dynamic and tempo glyph clear of printed words, judging ink. Why: letter-only word checks miss dynamic collisions.
- Keep sign boxes clear of every other printed word; place line-opening signs right of bar numbers and following chords beyond boxes. Why: boxes can hide navigation even when glyphs clear it.
- Replace jump words with the target's same boxed sign at bar end, keeping its entire box inside that bar. Why: signs read faster and stay with their bars.
- Place jump boxes nearer their own line than the line above, beside other signs, never over chords; widen bars to hold both signs. Why: jump placement must remain unambiguous.
- Place targets at their line's left edge, before clefs. Why: target signs open their lines.
- Print Fine and D.C. as source words, unboxed; give neither a target sign. Why: Fine has no jump target; D.C. returns to the unsigned start.
- Keep every jump functional in every built MuseScore file. Why: playback must follow jumps.

#### Layout

- Omit empty staves sharing lines with another staff in every file; move cues from noteless bars to the staff above. Why: empty staves waste height and resemble missing music.
- Count chord-bearing staves as music, even over written rests. Why: bands read source chords and rest rhythm there.
- Use as many pages as needed on every sheet, without page limits. Why: readability and consistency outrank page turns.
- Lay out for reading independently of source lines, without bars-per-line counts, using the rules below. Why: counts ignore music and force bad breaks.
- Select size by finished results using the ranking below, from 2.0 down to smallest readable size. Why: dense sheets show more music per glance.
- Finish every size whose planned line count beats an already finished count; retain the finished sheet with fewest lines. Why: plans estimate; finishing can add lines through clear chord gaps at fixed size.
- Allow up to 30% short lines WHEN no size achieves 15%; list the song. Why: bigger notes outrank fuller lines.
- Judge short-line shares on finished sheets in layout final checks and gate; refuse shares past 30%. Why: plan-only checks permit finished drift.

| Line decision | Rule |
| --- | --- |
| Start | Section marks and verse, pre-chorus, chorus or end labels start lines |
| Repeats | A start repeat opens a line; a repeat's closing bar, or its last ending, closes one; a size that cannot keep this is refused, in every sheet and variant; a bar these edges leave alone on its line prints wide, filling the line like the lone-bar rule's wide bar (owner's pick over a short lone bar or a mid-line repeat) |
| Avoid | Chordless starts and tied-note breaks where avoidable |
| Refuse | Stranded single bars on every sheet, through final checks |
| Fill | Add bars until the next does not fit |
| Break ties | Chord change nearest a phrase boundary |

| Rank | Size criterion |
| --- | --- |
| 1 | Fewest lines |
| 2 | Lines fill at least 85% of every needed page |
| 3 | Largest size |
| Constraints | At most 15% of lines hold 2 bars or fewer; spread lines evenly; short lines first take bars from above |

#### Source mistakes

- Correct source mistakes when repeated sections, harmony, bar length or sibling verses settle notation. Why: outputs must be correct rather than copy errors.
- List each correction per song with bar, source reading, corrected reading and evidence. Why: corrections remain checkable against sources.
- Flag unsettled suspected mistakes in that list and leave notation unchanged. Why: guesses presented as corrections create errors.

- Put readability ahead of tightness: readable notation, clear line gaps, small margins, evenly spread lines and no page-edge ink. Why: sheets serve performance.
- Spread lines over every full page, including last pages, through MuseScore vertical justification; use layout's chosen line gap as minimum distance. Why: wider readable gaps replace empty bands otherwise filling a page's bottom third.

## Print mode

- Build strict unless the owner requests every song printed for rehearsal; enter print mode only on that request. Why: strict rules set the standard; print mode loosens only polish musicians read past.
- Return to strict mode when the owner says so. Why: rehearsal print mode remains an explicit exception.
- Loosen only the listed print tolerances. Why: these preserve what musicians read and play.
- Keep all other rules strict, including the listed invariants. Why: these determine sheet correctness.
- Key builds on mode; never reuse print-mode builds as strict. Why: strict rules return unchanged.

| Print tolerance | Limit |
| --- | --- |
| Beat-1 chord offset | Within 2 points of barline |
| Clear chord gap | 0.5 chord sizes between 2 chords |
| Page fill | No floor |
| Short lines | At most 40% hold 2 bars or fewer |
| Empty bar widths per line | Within 4 points |
| Crowded bar | Widen for its own chords |
| Even-bars exemption | 2 or more chords spaced by beat, or chord gaps within even-bars tolerance of clear chord gap |

| Strict invariants | Scope |
| --- | --- |
| Notes, chords, keys | Correct notation |
| Jumps, repeats, boxed signs | Correct navigation |
| Chords in correct bars | Correct placement |
| No text on text, nothing past page | Clear print |
| Piano kept bars, no lone bar except a wide one (60% of a line or more) | Correct layout |

## NEVER

- Never print composer or performer credits, copyright lines, contacts, watermarks, headers, footers or page numbers. Cost: sheets stop being music only.

## Piano PDF

#### Kept music

- Print 1 staff per line in favourite tone. Why: pianists voice from chords.
- Keep notes in intro, interlude, outro and every accented bar. Why: pianists must play fills and accented hits.
- Keep notes from any bar cued fill or tutti through following bars until the next chord change. Why: these passages belong to the pianist.
- Leave other bars empty with chords above and rests hidden. Why: other notes do not concern pianists.
- Keep whole bars containing any accented note. Why: surrounding notes place hits.
- Infer parts by the table and list each inferred boundary per song. Why: many sheets omit labels.
- Take other-staff notes when a kept bar's chosen staff has none. Why: instrumental passages can switch staves.
- Keep the staff cued Piano or Key in kept parts with 2 staves, else top staff; list each choice per song. Why: pianist's notes can sit on either staff.

| Passage | Classification |
| --- | --- |
| Before first verse or section mark | Intro |
| Labelled interlude or instrumental stretch without lyric labels | Interlude |
| After last chorus section | Outro |
| Coda without lyric label | Sung until song-ending unbroken run of note bars, the outro |
| Shorter coda stretch before lyric label | Sung |
| Lone kept bar inside song | Sung; isolated hits belong to band |
| Ending lyric repeating earlier section | Sung for that section's length |
| After repeat end, cued piano without lyric label | Interlude; piano-only passage |

#### Bar spacing

- Never let chord text set bar widths on any sheet; derive note-bar widths from notes and reduce bars per line when chords cannot fit. Cost: bar length must show time, never name length.
- Open insufficient chord gaps before the later chord alone in both strict and print modes. Why: note spacing cannot separate 2 chords an eighth apart or 3 over 1 triplet beat.
- Move only notes after that chord by exactly the needed gap; preserve other note spacing. Why: sources print these close chord changes.
- Widen all empty bars equally per line until its densest bar preserves clear chord gaps, in strict and print modes. Why: empty bars otherwise lose room beside dense bars; equal widening preserves readable rhythm.
- Widen note bars for their own chords only in print mode. Why: strict note spacing determines bar width.
- Equalize empty piano bars except those carrying segno or coda signs. Why: equal widths show rhythm; signs legitimately widen their bars.
- Join short empty runs to preceding lines, including noteful lines, when notes remain legible. Why: 2 empty bars waste line height.
- Allow lyric labels or section marks second on any sheet's line WHEN a 1-bar section opens it. Why: starting both strands that section; mid-line marks remain readable.
- Avoid lone piano bars by moving neighbouring bars, including kept-note bars, unless the lone bar truly fills its line. Why: stretched lone bars look wide and empty.
- Space 2 chords in empty bars by beat position. Why: position shows changes without extra marks.

#### Cues and density

- Keep every cue, repeat, volta, jump sign, section mark, tempo and style. Why: these map the song.
- Shorten hint lyrics to first few words per label when texts stack labels; preserve shared bold cues whole. Why: hint lines consume height.
- Size piano sheets for density, without lone bars or page limits and with at most 15% of lines holding 2 bars or fewer. Why: pianists want as many chords as possible per glance.
- Decide layout from performers' use without asking the owner: band players read 1 part with room; pianists scan chords. Why: performer's common sense supplies the owner's expectation.
