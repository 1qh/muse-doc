# Output content

Owns what a final sheet carries.

## MUST
#### What prints
- Keep notes, chords, tempo, section marks, repeats, band cues and hint lyrics, and drop a source text that is only punctuation. Why: the sheet is for performing, and a lone dot is print dust.
- Refuse a size where a segno or coda prints on the baseline of the chord beside it and touches it. Why: the sign and the chord root read as 1 smudge.
- Print the song title small, once, at the top right of every page. Why: a printed sheet is found in a stack by its corner.
- Set all text in SF Pro Display, installed from Apple on every machine that edits a score. Why: it carries every Vietnamese letter in all 4 styles.
- Make chords the biggest text with at least 0.75 chord font size of clear space between 2 chords. Why: chords are what gets read first.
#### Chords and signs
- Keep a chord baseline within 2.5 staff spaces of the staff top on a line with no notes. Why: the gate needs a stated distance, and the layout seats chords just above that.
- Assign a chord to the bar holding the note or rest under it, never by a fixed distance from the barline; a chord with no event under it whose name crosses the barline belongs to the next bar. Why: a long name can start left of the barline it serves.
- Place each chord on its true beat, reading a written rest as a rhythmic event exactly like a note: in a bar holding only a whole-bar rest, a lone chord on beat 1 and several on real beats by their order; in a bar holding notes or rests of their own lengths, a lone chord on beat 1 unless the source prints it exactly over an event in the 2nd half, and several chords on the events the source aligns them to. Why: a chord that looks right and plays a beat early sounds wrong, and a bar of a half rest and 2 quarter rests sets beats 1, 3 and 4, never an even spread.
- Check chord beats in the gate against an onset read independently of the placement code, never against the same function that placed them. Why: a check that calls the placer passes every misplacement the placer makes.
- Print every beat-1 chord with its left edge exactly at the barline, no gap, with or without notes, and right after the clef and key on a line start; left-align a mid-bar chord to its beat. Why: the same position everywhere reads at a glance, and centred chords shift with their width.
- Seat chords close above the staff, about 1 staff space, on a shared baseline per line that clears the highest note. Why: a chord reads as belonging to the bar it sits on.
- Judge a chord's height on a line with no notes from the highest mark under the chord row, a volta bracket, a volta number or other text, or a hairpin, else the staff top. Why: the line's 1 shared baseline rises over that mark by right.
- Print every chord in its shortest form that plays the same as its long form: `maj7` as `Δ7`, `maj9` as `Δ9`, `add2` and `add9` as `2`, `sus4` as `sus`, `m7(b5)` as `ø`, `dim` as `°`, `dim7` as `°7`, `7(b9)` as `7♭9`, `m7(add4)` as `m7add4`, `mmaj7` (printed `mM7` or `mMaj7` in a source) as `mΔ7`; other forms stay. Why: short names read faster and leave more room on a line.
- Require identical MuseScore playback between a chord's long and short forms on every MuseScore file, with printing through a custom chord file; a form that cannot match keeps its long name. Why: a chord that prints right must also sound right.
- Write segno and coda as the score application's own built-in signs, enlarged through its own size setting. Why: a raw character behaves as plain text.
- Print segno and coda signs at least 1.6 times the chord size, each in an outlined box bolder than the source's, red for segno and blue for coda, in the chord row, on every sheet. Why: a performer must spot a jump at a glance; the signs are the only exception to chords being biggest.
- Keep every dynamic and tempo glyph clear of every printed word, judged by ink. Why: the word check reads letters only, so a word over a dynamic passes unseen.
- Keep a sign's box clear of every other printed word: a sign opening a line sits right of that line's bar number, and the chord after a sign starts past its box, not only its glyph. Why: a box over a number or chord hides the very thing the reader navigates by.
- Print no jump words: a jump is the same boxed sign as its target, at the end of its bar with its whole box inside that bar, never across the barline, nearer its own line than the line above, beside any other sign in that bar, which widens to hold both, and never over a chord; a target opens its line at the line's left edge, before the clef. Why: the sign alone reads faster, and it stays on the bar it belongs to.
- Print Fine and D.C. as the words the sheet prints, unboxed: Fine marks no jump target, and D.C. returns to the start, which carries no sign. Why: a coda or segno box there points at a sign the song does not have.
- Keep every jump a real jump in every MuseScore file built. Why: playback must still follow it.
#### Layout
- Print no empty staff on a line that shares it with another staff, in any file; a cue on a staff with no notes in that bar moves to the staff above. Why: an empty staff takes height and looks like missing music.
- Count a staff carrying chord symbols as holding music, even over a bar of written rests. Why: the band reads the chords and the rest rhythm from that staff, as the source prints it.
- Take as many pages as the song needs, on every sheet; a page count is never a limit. Why: readability and consistency outrank page turns.
- Lay out lines for reading, independent of the source and with no bars-per-line count: a section mark or a verse, pre-chorus, chorus or end label starts a line; no line starts on a chordless bar or breaks on a tied note where avoidable; no stranded single bar on any sheet, which the final checks refuse; each line fills until the next bar does not fit; between equal options, break at the chord change nearest a phrase boundary. Why: a count knows nothing about the music and forces bad breaks.
- Scale each sheet to the size giving the fewest lines, from 2.0 down to the smallest readable size, then the one whose lines fill at least 85% of every page they need, then the largest; with at most 15% of lines holding 2 bars or fewer, lines spread evenly, and a short line first taking a bar from the line above it. Judge the choice on finished sheets: once a size finishes, finish too every size whose planned line count beats its finished one, and keep the finished sheet with the fewest lines. Why: a dense sheet reads more of the song per glance, and at a fixed size the clear chord gap, not the plan, sets how many lines a sheet needs. A plan's line count is an estimate that finishing can raise.
- WHEN no size holds a song to 15% short lines, allow up to 30% for it and list the song; judge the share on the finished sheet, in the layout's final checks and in the gate, and refuse a sheet past 30%. Why: bigger notes outrank fuller lines, and a share judged only on the plan lets a finished sheet drift past it.

#### Source mistakes
- Correct a mistake in a source sheet wherever evidence inside the song settles the right notation: a repeated section, the harmony, the bar length, the sibling verse. Why: the output must be musically correct, not a copy of an error.
- List every correction per song with bar, source reading, corrected reading and evidence. Why: each correction stays checkable against the source.
- Flag a suspected mistake in that list, unchanged, when the song holds no evidence that settles it. Why: a guess presented as a correction is a new error.

- Put readability ahead of tightness: readable notation size, clear gaps between lines, small margins, lines spread evenly across pages, no ink at the page edge. Why: the sheet is read while performing.
- Spread every page's lines down the whole page through MuseScore's own vertical justification, every page of every sheet, the last included, with the line gap the layout chose as the least distance between 2 lines. Why: a balanced sheet otherwise stops a third short of each page's bottom, and wider gaps read easier than an empty band.

## Print mode
- Build in strict mode; print mode applies only while the owner asks for every song printed for a rehearsal; trigger to return to it: the owner says so. Why: the strict rules are the standard, and print mode loosened only polish a musician reads past.
- In print mode, loosen only these: a beat-1 chord within 2 points of its barline, 0.5 chord sizes of clear space between 2 chords, no page-fill floor, at most 40% of lines holding 2 bars or fewer, empty bars of a line within 4 points of each other, and a bar whose own chords crowd may widen to hold them, leaving the even-bars judgement when it holds 2 or more chords spaced by beat or its chords leave a gap within the even-bars tolerance of the clear chord gap. Why: none of them changes what a musician reads or plays.
- Keep every other rule strict in print mode: notes, chords, keys, jumps, repeats, boxed signs, chords in the right bar, no text on text, nothing past the page, piano kept bars, no lone bar. Why: these decide whether the sheet is right.
- Key every build on the mode, so a sheet built in print mode is never reused as strict. Why: the strict rules return unchanged.

## NEVER
- Never print a composer or performer credit, copyright line, contact, watermark, header, footer or page number. Cost: the sheet stops being music only.

## Piano PDF
- Print 1 staff per line, in the favourite tone. Why: a pianist voices from chords.
- Keep notes in the intro, interlude and outro, in every bar holding an accent, and from any bar whose cue contains fill or tutti through the following bars until the next chord change; every other bar is empty with chords above and its rest hidden. Why: fills and accented hits are what the pianist must play with, and other notes are not the pianist's concern.
- Keep a whole bar when any note in it is accented. Why: the notes around a hit place it.
- Treat bars before the first verse or section mark as the intro, a labelled interlude or an instrumental stretch without lyric labels as an interlude, and bars after the last chorus section as the outro; list each inferred boundary per song. Why: many sheets do not label these parts.
- Treat a coda without a lyric label as sung until the unbroken run of note bars that ends the song, which is the outro; treat a shorter coda stretch before a lyric label, and any lone kept bar inside the song, as sung. Why: isolated hits belong to the band, while the closing run is the pianist's.
- Treat an ending lyric that repeats an earlier section as sung for that section's length. Why: the singer still carries those bars.
- Treat a stretch after a repeat's end, cued for piano with no lyric label, as an interlude. Why: a piano-only passage there is the pianist's.
- In a kept bar whose chosen staff has no notes, take the notes of the other staff. Why: an instrumental passage can move between staves.
- In a kept part with 2 staves, keep the staff cued Piano or Key, otherwise the top staff; list each choice per song. Why: the staff the pianist plays can sit on either line.
- Never let chord text set a bar's width, on any sheet: bars with notes take width from their notes, and chords that do not fit put fewer bars on the line. Why: a bar's length shows time, not the length of a name.
- Open the clear gap between 2 chords a sheet prints closer than its own notes allow as space before the later chord alone, in strict mode as in print mode: only the notes after it move, by exactly what the gap needs, and the rest of the bar keeps its note spacing. Why: 2 chords an eighth apart, or 3 over 1 triplet beat, never part by note spacing at any width, and the source prints them so.
- Widen the empty bars of a line together and equally, in strict mode as in print mode, until the one holding the most chords keeps the clear gap between them; a bar with notes widens for its own chords in print mode only. Why: an empty bar beside dense bars gets almost no room, and widening all of a line's empty bars evenly keeps them equal while every chord reads.
- Make empty bars in a piano line equal width, leaving out a bar that carries a segno or coda sign. Why: even bars show the rhythm at a glance, and a sign's own room widens its bar by right.
- Join a short run of empty bars to the line above, even a line with notes, when the notes stay legible. Why: a line of 2 empty bars wastes height.
- Let a lyric label or a section mark sit second on a line of any sheet WHEN a section of 1 bar opens that line. Why: starting both would strand the 1-bar section alone, and a reader takes a mark mid-line as easily.
- Avoid a lone bar on a piano line: move a neighbouring bar onto its line, even from a line of kept notes, unless the bar alone truly fills the line. Why: a stretched lone bar reads as wide and empty.
- Space 2 chords in an empty bar by beat position. Why: position shows the change without extra marks.
- Keep every cue, repeat, volta, jump sign, section mark, tempo and style; shorten each hint lyric to its first few words, per label where 1 text stacks several, and keep a bold cue sharing that text whole. Why: these are the map of the song and hint lines cost height.
- Size a piano sheet for density like every sheet, with no lone bar and at most 15% of lines holding 2 bars or fewer, and no page limit. Why: a pianist voices from chords and wants as many as possible in 1 glance.
- Decide every layout question from the performer's own use of that sheet, never by asking the owner: a band player reads 1 part with room, a pianist scans chords. Why: the owner's expectation is the performer's common sense.
