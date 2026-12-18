# Pipeline

Owns source PDF conversion into final sheets.

Reader choice remains provisional pending measurement in `muse-spike`.

| Stage | Pick | State | Disproved by |
|---|---|---|---|
| Read notes | Direct PDF symbol reader; 1 decoder per encoding | locked | Bar disagrees with source by eye |
| Cross-check | homr on every source page | locked | Unresolved real disagreement |
| Read chords and text | Direct PDF text extraction | locked | Missing chord or cue |
| Write | MusicXML with explicit system breaks | locked | Wrong MuseScore import |
| Transpose | MuseScore `--transpose` | locked | Verifier mismatch: notes, chords or key |
| Export | MuseScore `mscore` with fixed style file | locked | Header, footer or banned PDF text |

## Source encodings

#### Source and model

- Carry every source mark through model into its MusicXML element, preserving tuplet grouping; verify mark counts against source. Why: dropped marks change playing.

| Marks | Required content |
|---|---|
| Articulation | staccato, tenuto, accents, scoop |
| Ornament | tremolo, trill, inverted mordent, arpeggio, glissando |
| Grouping | slurs, ties, tuplets with source grouping |

- Read `<Name>-<Key>.mscz` beside source PDF through MuseScore's MusicXML export into the common `Score`. Why: writer files preserve exact music.
- Represent each bar in its own coordinate, events at onset as in audio songs, chords timed. Why: all decoders return the same model.
- Check writer-file readings against PDF print. Why: PDF decoding approximates exact notes, voices, drum changes and jumps.
- Keep chords, signs and directions on lead staff; carry any count of ordered lower staves per bar, with voices and texts. Why: fixed staff counts lose parts.
- Keep each staff's full and short names in score; write named MusicXML parts independently. Why: MuseScore hides empty staves as source does.
- Read every printed writer-file part; skip hidden parts only when noteless. Why: 3 simultaneous staves exceed a fixed 2-staff model.
- Carry each writer-file instrument change (`<sound><instrument-change>`) at its onset with its words, instrument names, MusicXML id and MIDI program from the part list's `midi-instrument`; after import, replace its staff text in place with MuseScore's `InstrumentChange` carrying that program in a `Channel`. Why: MuseScore imports the change as plain text, which neither switches the sound nor reads as a change.
- Take each change's words from the `.mscz` mscx `InstrumentChange` text per measure, never MusicXML direction order; refuse a bar whose change count differs. Why: MusicXML puts `<sound>` at measure level and orders directions unreliably.
- Count connectives "To" and "al" as jump words in the text-collision check ONLY on a line holding an anchor: "D.S.", "D.C." or "Coda". Why: "To Violin" spaces its words as 1 text; reading "To" as a jump refuses every size.

| Staff case | Measured limitation |
|---|---|
| piano, string line, oboe | 3 staves together |
| Fixed model | 2 staves; refuses source |
| PDF decode | Drops 2 lines unseen |

- Read malformed PDF cross-references through MuPDF repair; judge preflight word comparison and gate, preserving third-party files as received. Why: repair notices describe structure, not misreads.

| Repair fact | Value |
|---|---|
| Borrowed sources affected | 16 |
| ThaiHoc | All 11 |
| DinhDung | 5 of 8 |
| Notice on every open | `MuPDF error: syntax error: expected object number` |

- Decode every orchestral glyph in all 3 fonts. Why: unknown glyphs are refused, never skipped.

| Font | Glyphs |
|---|---|
| Text | Dynamics letters, text accidentals, tuplet digits |
| Music | tenuto, marcato, accent below, up-bow, down-bow, harmonic circle, bass clef, alto clef, time digit |
| 3rd | Augmentation dot, system bracket ends, wavy arpeggio line, treble-8vb clef, diamond notehead, tremolo slashes |

- Decode MuseScore lead-sheet exports with Leland vector glyphs, stems and beams in the 1-per-encoding table, without another dependency. Why: standard SMuFL glyphs need no error-prone image reading.
- Find drawn staff lines as longest touching stroke runs over 100pt at 1 height, never by a single long stroke. Why: exports draw staves barwise; short ledger strokes remain separate.
- Group lower staff with upper system when every lower barline aligns and both ends coincide or an upper barline joins downward. Why: parts enter late or leave early.
- Write minor mode for filenames ending in m, major otherwise; refuse unset mode. Why: false mode corrupts the owner's key.

#### Text and line ownership

- Assign each decoded mark, text and hairpin to exactly 1 line, bounding searches by shared neighbour midpoints. Why: overlapping reads double marks.
- Assign Leland text by its window, using the following ownership when 2 windows overlap. Why: distance alone confuses lyrics and stacked cues.

| Text | Owner | Evidence |
|---|---|---|
| Lyric hint | Line and, on 2-staff lines, staff directly above | Source lyric font FreeSerif below staff |
| Chord, cue, mark, ending | Line whose staff lies below | Printed above staff |
| Cue partly in plain Times | Same above-staff rule | Shares no lyric style |

- Assign lyrics to their own line. Why: assignment to the next line brings performers in 1 bar early.
- Read bold boxed text as section marks before chords, regardless of font; accept unfilled rectangles and quads. Why: `C` and `A` also parse as chords.
- Assign section boxes to opening barlines under or within a few points of boxes, nearest box middle; otherwise use containing bar. Why: boxes centre on barlines, sometimes starting inside preceding bars.
- Assign symbol-font section marks beside line-opening bar numbers to that printed bar. Why: A2 or interlude entries 1 bar early lose performers.
- Assign text to its printed bar; assign text starting just before and crossing a barline to the following bar, like chords. Why: slightly left-starting lyrics filed 1 bar late bring performers in 1 bar early.
- Assign Leland repeat dots to their containing bar, opening near left edge and closing near right. Why: key changes separate start repeats from double barlines; nearest-edge assignment reverses them.
- Split Leland chord rows at spaces and capital A to G, except after slashes. Why: close chords merge `A♭ Aø`; chord kinds contain no capitals A to G.
- Match decoded Leland line starts to printed left bar numbers. Why: dropped or split staves shift every later bar despite readable individual bars.
- Preserve mid-song key changes and transpose them by song interval. Why: changes belong to songs.

#### Repeatable extension edits

- Derive extension edits from score state; require unchanged output over 3 further runs on stacked cues. Why: repeated runs must not accumulate edits.
- Undo recorded text lift before layout, measurement and recording of new lift above chords. Why: accumulating lifts move text 60 staff spaces up and staff a quarter-page down.
- Refuse blank bands exceeding 15% of page height between first and last ink in final checks and gate. Why: visible empty bands expose every cause of excess reserved room.
- Write wordless tempos as metronome marks alone; refuse empty score text in gate. Why: empty text reserves space above chords, pushing first line a quarter-page down.

## Orchestral score

#### Reading

- Assign each word, dynamic, mark and hairpin to 1 system within staff reach and neighbour halfways. Why: 2 fixed reaches overlap, doubling glyphs or assigning wrong parts.
- Assign clefs only within their staff's lines and ledger reach. Why: a neighbouring system's clef misreads bottom-staff notes by 46 octaves.
- Read sources from `Orchestral` beside lead-sheet folders, named `<name>-<concert key>.pdf`. Why: folder selects pipeline; filename supplies gate key.
- Identify staves by each system's printed labels, assigning labels centred between 2 braced staves to both. Why: hidden empty staves change counts; harp shares 1 label across 2 staves.
- Read stems, beams, voices, dots and tuplets by the following geometry. Why: full scores engrave these distinct structures.

| Structure | Reading |
|---|---|
| Stem | 1 event with all heads |
| Beamed figure | Staff served by beam |
| Voices | Separate only where 2 stems or heads coincide |
| Flat beams | Beams |
| Double dots | 7/4 |
| Bracketed 3 or 5 | Scale every enclosed stem and rest |
| Thaïs measurement | 1,215 of 1,219 staff-bars whole |

- Carry note marks into their MusicXML elements: tenuto, marcato above/below, up-bow, down-bow, harmonic, arpeggio, tremolo, accent, fermata and trill. Why: dropped articulation or bowing changes playing.
- Read hairpins as 2 straight strokes meeting at 1 end, crescendo when meeting left; write wedges between underlying start/end notes. Why: drawn geometry, not glyphs, identifies hairpins.
- Keep harp lines crossing 2 staves as 1 line. Why: absent rests leave each separate staff reading half a bar.

#### Writing

- Port every printed staff in original key, retaining transposing instruments, into only 2 MuseScore files and 1 PDF. Why: full scores need neither piano sheets nor favourite tones.
- Exempt orchestral scores from size and line-layout rules; preserve source system breaks. Why: players read full scores system by system.
- Choose largest staff space from 0.9 mm downward by 0.05 mm with every source system on 1 MuseScore line; refuse otherwise. Why: wrapped systems break source phrases.
- Print full instrument names on indented first system, short names thereafter. Why: players find staves by names hidden by lead-sheet style.
- Spread systems across whole page height. Why: source width sets size; top-only systems leave broken-looking prints.
- Write tempo words with metronome marks whose notes use music font, never text note characters. Why: missing text-font notes trigger foreign fallback fonts refused by gate.

## Build cost

#### Keys and publishing

- Digest source, code and style for each song's build and gate; skip unchanged songs. Why: adding 1 song or fixing 1 sheet type must not rebuild others.
- Key caches by input contents, never names or paths. Why: imports from older code can refuse every layout.
- Store embedded chord lists by name in published score styles. Why: build paths resolve only on their machine.
- Publish songs immediately after gate passes. Why: finished songs owe readers nothing further.
- Purge superseded sheet history once after last publication, never per song. Why: each purge serialises publishing through mirror clone, filter and aggressive repack.
- Build songs in separate staging folders; copy into sheets repo only under publish lock. Why: publishing resets that repo and wipes concurrent builds there.

#### MuseScore service

- Serve every render and extension run through pooled fork `mscore --serve` processes, 1 persistent process per launch slot. Why: served rendering and seating match fresh-launch layout.
- Restart pooled processes that die or exceed deadlines. Why: failed servers must release slots.

| Operation | Cost |
|---|---|
| Launch startup | About 1 second |
| Served render | About 0.2 second |
| Server acquisition | Wait at most 1 second per check |
| Acquisition limit | 3 job deadlines; machine fault names seconds waited |

- Recheck free launch slots on every server wait. Why: failed jobs free slots while threads wait; checking only once starves waiters forever.
- Preserve unmatched server output and include it with sampled stack in timeout messages. Why: idle input stacks expose lost or unmatched answers only through stray output.
- Gather concurrent render requests into 1 request. Why: grouped renders share a pool turn.
- Export WAV, MP3, FLAC and OGG through 1-off launches outside pool. Why: served MuseScore exits 1 on audio after PDF export, failing during busy publication.
- Give every MuseScore process a build-owned temp folder removed at exit. Why: shared temp sockets connect to the owner's open app.
- Require executable `MUSE_MSCORE` naming an installed MuseScoreLite copy with distinct bundle identifier. Why: macOS routes owner files to running servers sharing app identity.
- Refuse unset or nonexecutable `MUSE_MSCORE`; exclude installed app itself. Why: official app lacks `--serve` and fails mid-song.
- Run every MuseScore test against `MUSE_MSCORE`; fail when unset rather than skip. Why: path-based skips hide extension tests.
- Fail every render in a raising job with its error; continue serving later requests. Why: uncaught batch errors leave flushing stuck and later renders waiting forever.
- Delete launch logs only for seconds within launch duration when every conversion reads under launch folder; retain all others, especially owner sessions. Why: only pipeline conversions establish ownership.

| Log measurement | Value |
|---|---|
| Accumulated launch logs, never pruned by MuseScore | 120 thousand |
| Simultaneous launches | 8 |
| Slowdown | 2.2 times |

#### Failure scope and evidence

- Stop runs on locked-Mac device faults; name cause and instruct unlocking Mac, never refuse individual songs. Why: login or lock windows deny every song the same session devices.

| Tool | Locked-session fault |
|---|---|
| MuseScore | Window server denies pasteboard; aborts |
| homr CoreML model | Cannot compute prediction |

- Sample native MuseScore stack immediately at deadline, before killing; name sample file in timeout error. Why: killed hangs lose evidence needed to distinguish faults from load.
- Print all thread stacks on SIGUSR1. Why: hung builds reveal waits without a root debugger.
- Ignore SIGTTOU and SIGTTIN from build start, inherited by every child. Why: background terminal writes under `tostop` freeze all workers in state T until resumed.
- Stop runs on tool startup failures in song children or collector, naming tool. Why: missing or broken tools fail every song alike.
- Stop runs on ENOSPC or EDQUOT in songs, children, gates, refusal files or collector, naming path. Why: full disks fail every later song.
- Keep ordinary missing files as song refusals naming file. Why: song faults must not stop other songs.
- Run publishing tools homr and git-filter-repo once before songs; refuse build naming unresponsive tool. Why: presence checks accept missing executables and waste hours before gate failure.
- Preflight decode, key, piano parts, tests, lint and control anchors in seconds, then layout, then confirmation gate. Why: cheap defects must fail before hours of work.
- Stop songs at first refusal; continue other songs; refuse chains with failed tests or controls before building. Why: failed checks cannot run on; 1 song cannot block others.
- Stop immediately when collector ends early, print cause, kill running song workers and all their children. Why: orphaned workers wait hours without publication or explanation.

#### Scheduling and cost

- Admit heavy launches only when last-second CPU idle leaves 1 core free, using 1 shared reading per second. Why: saturated machines cause deadlines despite correct work.
- Bound CPU waits and name idle share on timeout; avoid per-launch blocking measurements and load average. Why: load counts waiting threads: 19 on 10 cores despite 82% idle CPU.
- Start 1 worker per song up to core count; divide core-count launch slots among workers; report time per song. Why: startup load snapshots otherwise serialize all songs despite later idle CPU.
- Lay out original, favourite-tone and piano sheets concurrently in separate threads. Why: only build record is shared; concurrent renders share 1 launch.
- Raster chord ink once per first letter and size from an uncrowded chord; reuse offset from text box. Why: per-chord rastering dominates hard songs.

| Ink measurement | Value |
|---|---|
| Same-letter, same-size offset variation | Under 0.1 points |
| Tolerance | 0.4-point |
| Repeated reading of 1 render | 2 to 3 times |
| Per-chord raster and character scan | A third of song build |

- Read rendered chord lines once per file version. Why: repeated checks share identical data.
- Read chord ink from 1 raster of line band; find nearby characters by height in 1 sorted page index. Why: per-chord renders and full scans repeat work.
- Key measurements on complete score archive contents, transpose options and noted bars; reuse candidates at finishing. Why: identical candidates need no duplicate measurement.
- Export only measure positions consumed by measurement. Why: natural-width PDF has no reader.

| Measurement case | Result |
|---|---|
| Candidate measurements without reuse | Twice with identical inputs |
| SaiLamCuaAnh without reuse | 294 to 310 s |
| SaiLamCuaAnh with reuse | 258 s; every sheet pixel-identical |

- Import each sheet once with size-independent style; edit copies for candidate sizes. Why: importing per size multiplies launches.
- Gate publishing songs in separate children against staged folders; record passes by filenames within song folders. Why: identical bytes retain passes after copying into sheets repo.
- Check shared chord names once per process. Why: every song shares them.
- Build each song in a child reporting through a file parent reads; assign next song to each free slot. Why: fixed batches wait for slowest song; shared result queues stall.
- Publish serially from parent collector; run planted-bug controls concurrently. Why: publishing rewrites shared history.

| Process measurement | Result |
|---|---|
| Gates in 1 publishing process | Serial 20 to 220 s per song |
| Shared result queue | Stalls with 10 workers despite all songs finished |

- Build private `muse-spike` priority order first, then remaining songs by name; publish from 1 collector. Why: wanted songs arrive first; collector serialises publishing without lock file.
- Prove pipeline changes end to end on 1 song before full runs. Why: untested changes waste hours.
- Never change code loaded by a running build. Cost: mid-run changes invalidate hours of builds.

#### PDF text and ties

- Rewrite ToUnicode U+00D0 entries to U+0110 at render collection in every PDF; compare letters without folding. Why: lyrics and titles contain no Icelandic eth.

| Mapping | Effect |
|---|---|
| SF Pro Display | Capital Đ and Icelandic eth share 1 glyph |
| Qt PDF writer | Records lower code point |
| Printed Đ | Copies/searches as Ð without rewrite |
| Folding comparison | Hides error |

- Verify adjacent halves of every tie in every final played order, for every source kind; name failing bar. Why: ties across jumps or repeats make MuseScore unroll fail without reason after layout.

## Jumps

- Model every jump with target and end; carry segno labels and Fine bars. Why: D.C. al Fine, D.S. al Fine and 2 numbered segnos need distinct routes.

| Field | Values |
|---|---|
| Target | Start for D.C.; labelled segno, `segno` when unnumbered |
| End | Coda, Fine or score end |
| `Jump` target | Target label; `start` for D.C. |
| `Jump` end | `playUntil` `coda` or `fine`; empty or `end` for score end; native custom labels preserved |
| Segno | `Marker` with own label |
| Fine | `fine` marker |
| `Bar.coda_label`, `Bar.to_coda_label`, `Bar.fine_label` | Native marker labels; defaults `codab`, `coda`, `fine` |
| `Bar.jump_until` | Native `playUntil`, including explicit `end`; unset follows Fine or To Coda |
| `Bar.jump_continue` | Native `continueAt`; unset derives `codab` for Coda, empty preserves no continuation |
| `Bar.jump_play_repeats` | Native `playRepeats`; omitted means false, as MuseScore specifies |

- Read writer-file labels and jump properties from native `Marker` and `Jump` elements, never printed words. Why: MusicXML loses route facts.
- Preserve duplicate native labels; resolve each jump to its nearest preceding matching marker. Why: MuseScore uses that marker, regardless of printed numbers.
- Replay repeats during a jump only with `jump_play_repeats`. Why: MuseScore skips them otherwise.
- Release repeat suppression when a score-end or unset-end jump returns to its departure bar. Why: later repeats remain playable.
- Check a source's 2 segnos for 2 distinct native labels; 2 markers both labelled `segno` route D.S. to the nearest one, a writer slip the recording disproves (a 73-bar native route against a 63-bar recording). Why: the native route is MuseScore's, so the slip plays wrong silently.

- Share 1 played-order walker among decoder check, final route and tie-route check. Why: separate walkers drift; 1-segno models lacking D.C. misplay routes.
- Write jumps and markers with MuseScore's labelled elements above. Why: playback follows labels, verified on 2 labelled segnos and D.C. al Fine.
- Apply source-folder `corrections.json` after decoding, requiring song, bar, kind and evidence per entry. Why: rushed, unreplayed writing by ear needs evidenced corrections.

| Entry | Effect |
|---|---|
| `sign` | Add intended unprinted coda or Fine invisibly; playback corrects while print matches source |
| `chord-onset` | Move bar chord at `index` to `onset` quarters for wrong-beat typing |
| `jump-target` | `{"bar": <jump bar>, "kind": "jump-target", "segno": <segno bar>, "evidence": "..."}` targets that segno with a distinct model and built-score label |
| Missing `corrections.json` | No corrections, as missing `titles.json` means no audio song |

- Refuse `jump-target` when its destination bar holds no segno or its departure holds no D.S. jump, naming song and bar. Why: corrections require existing signs.
- Choose jump targets only when the measured route matches the recording; compare every candidate's bars and beats against its grid. Why: printed numbering alone cannot settle mismatched form.

## MuseScore Studio exports

- Read second staves WHEN their barlines align with staff above. Why: extra parts print on only some lines.
- Read mid-song key or time changes from signs beside no note. Why: songs change key late.
- Read paired segnos as target then jump, paired codas as jump then target. Why: sheets print bare signs without words.
- Cross-check every export with homr, like every source. Why: vector and image reads share no failure.

## Song file

- Extract source once into verified JSON in private `muse-spike`, holding beats and other musical facts without PDF positions. Why: later stages need only song file; decoder changes rebuild nothing.
- Edit song file for music corrections. Why: each fix has 1 home and history.
- Key builds on song file, style, writer-module import closure and installed extension, excluding no module by hand. Why: only code shaping sheets must trigger builds; manual exclusions rot.

| Manual key error | Consequence |
|---|---|
| Included status reporter | Irrelevant changes rebuild sheets |
| Excluded module used by every sheet | Relevant changes fail to rebuild |

## Calculated layout

#### Measurement and planning

- Measure once per candidate size, all sizes in 1 MuseScore job, with wide page and unjustified last line yielding natural widths. Why: measured widths predict line breaks without trial renders.
- Run extension measure mode on natural render; return each bar's growth share through score tag to meet clear chord gap. Why: chord needs belong in plan.

| Chord | Required room |
|---|---|
| Beat-1 | Distance from barline past signs, plus own room, before next chord's share |
| Later, crowded inside its bar | Absolute lack before it, opened by its segment's `leadingSpace`; a bar grows only where its chords crowd |
| Later, clear | Share of bar |
| Sign | Fixed room, never width share; share interpretation grows narrow bars a hundredfold |

- Balance pages from final rendered line heights after seating and every line-gap change; repeat layout until page breaks hold. Why: raised text and gaps increase heights, stranding overflow lines alone.
- Refuse sizes whose printed pages differ from balanced split; gate PDFs through same judgement using printed bar-number line starts. Why: final pages must match their own heights.
- Apply gate functions in final checks, including line-end ties and strict-mode even empty bars; try next size on refusal. Why: gate-only rules otherwise block whole songs after size choice.
- Search every section break optimally in code; choose size from plan using following rules. Why: rules hold by construction in milliseconds, avoiding greedy repair.

| Plan component | Rule |
|---|---|
| Objective | Fewest lines, then most even fill to 93% width |
| Penalties | Lone bar and 2-bar lines; a wide bar (width grown by chord share at 60% of the line cap or more) stands alone free |
| Tie | No break after tied bar |
| Chordless opening | Only where source opens on same chordless bar |
| Piano mark bar | Join following label block |
| Bar budget | Natural width grown by chord share |
| Empty bars | Widest empty bar on line |

- Sum chord-widened bar widths with empty bars evened to widest in both modes. Why: plans must budget actual printed width.
- Record the plan's wide bars in the score file as meta tag `museWideBars`; the gate's lone-bar rule exempts exactly those. Why: dense openings (16ths over 5 staves) cannot pair at the size floor, and a bar filling a line is no stranded bar.
- Change line starts only through replanning after measured wraps, seated crowding or ink past margin. Why: moving individual bars strands lone bars outside rule checks.
- Name every overflow cause in a refusal: a line MuseScore wrapped, chords printed merged, and each crowding, each with its line's first bar. Why: a refusal naming none (`[]`) cost a trace to diagnose.
- Move any text on a line's last bar that runs past the margin left to end inside the line, above or below the staff. Why: a hint lyric under a short closing bar cannot fit by planning.
- Grow width estimates for affected line bars; for crowded lines, grow only chord-needy bars when any exist. Why: widening dense bars for neighbours' chords inflates them into lone lines.
- Refuse text overlap with its own final-check reason, never as width fault. Why: line width cannot fix text ownership or height.
- Finish sizes serially by fewest planned lines, ties in size order; retain fewest finished lines, ties in original order. Why: songs already fill cores; concurrent sizes waste work.
- Skip unstarted sizes and stop running sizes at next plan once line counts cannot beat best finished candidate. Why: planned counts bound finished counts below, preserving exhaustive ordered choice.

| All 25 songs | Exhaustive sizes | Bounded sizes |
|---|---|---|
| Finished sizes | 193 | 113 |
| Run time | 2,466 s | 2,126 s |
| Sheets | Identical | Identical |

- Replan while overflowing bars reach new lows; refuse after 6 nonimproving plans or exhausted untried plans, naming cause. Why: fixed limits reject improving layouts, choosing unnecessarily small sizes.

Overflow control: 30 bars falls to 3 and still improves.

#### Extension seating

- Disable automatic placement for all chord symbols and jump signs. Why: chords must not set widths; code placements must hold.
- Fit and seat through pipeline extension `--extension`, recomputing layout after changes within same process. Why: 1 launch replaces dozens of render-and-parse attempts.
- Apply extension operations in following table. Why: seating must preserve clearances and line structure.

| Operation | Bounds and placement |
|---|---|
| Open a crowded pair through `leadingSpace` | The later chord's segment of a pair crowded inside 1 bar, by the pair's absolute lack in staff spaces; measure mode reports that lack, never a share of the bar |
| Widen through `userStretch` | Bars lacking next-chord gap across a barline; exclude lone bars already spanning line |
| Correct beat-1 chords | Move to barline or line start; refuse corrections beyond 10 staff spaces through final checks; measured chords never approach bound |
| Even empty bars | Match widest on line |
| Start first chord | After opening sign |
| Lift chord row | 1 baseline; only above notes, tuplet brackets, slurs, ties and voltas |
| Slur and tie obstacles | Wherever located |
| Volta and other spanners | Only within 10 staff spaces of own line; MuseScore leaves volta numbers on manually placed chords |
| Opening clef and signatures | Exclude from lift obstacles; no chord sits above them |
| Cue, mark, tempo | Raise touched text above chords and already raised text sharing span; stack without overprint |

- Even empty bars toward line mean in both directions from each fresh render, using gate measure after clef, key and time signature. Why: extension layout leaves printed bars several points apart.
- Exclude signs from bar-width measure. Why: signs move only first-chord start.
- Leave bar widths to notes and evening; replan fewer bars for remaining crowded or merged chords. Why: chord text must never determine width.
- Measure and correct latest render until chords hit targets and empty bars pass final evenness; finish with matching measured render. Why: stretches after seating move chords off barlines.
- Render again before measuring or returning whenever score file is newer than render. Why: changed files require their own print evidence.
- Judge seating rounds from fresh renders of saved scores, never extension PDFs from same launch. Why: in-launch seating can print 3 spaces off on reload.

#### Signs and ink

- Refuse sign boxes crossing into bars without score targets; grow reach by measured crossing, as for word overlaps. Why: jump boxes break bar boundaries even without nearby chords.
- Grow sign reach score tags by fresh-render box/word overlap; reseat until clear. Why: extension cue positions differ by several points; wider line gaps cannot separate same-line objects.
- Freeze signs at automatic height before disabling automatic placement and shifting sideways. Why: active placement stacks signs over cues; fixed arbitrary heights hit chords.
- Share sign room definition across seating and touch checks: farther of drawn box and printed glyph, with chord-letter side-bearing clearance. Why: conflicting edges make every size fail.
- Seat chords beside signs using drawn box alone, never grown reach; finish through measured corrections. Why: global word-driven reach pushes chords 30 points past target.
- Pass clear gap in staff spaces and each chord's text-box-to-ink offset through score tags; rerun until ink hits target. Why: gap has 1 code home; extension measures boxes, gate judges ink.
- Read only black ink of chord letters, using first-letter side bearing from uncrowded PDF chords when another character box enters window. Why: foreign ink causes false corrections.

| False ink source | Failure |
|---|---|
| Key-signature sharp beside low chord | Reads as chord's first ink |
| Red or blue opening-sign box | Reads as chord's first ink |
| Music-font character boxes | Too tall to mask foreign ink reliably |

- Stop moving any chord, bar stretch, leading space or evened bar whose last move changed nothing measured; every round of seating, widening and evening holds this. Why: an unresponsive item otherwise grows each round, driving chords off the page.
- Scale next chord correction by measured ink response to last correction. Why: overresponsive or underresponsive ink otherwise overshoots and flips sides.
- Apply measured correction offsets only within 5 staff spaces; ignore larger offsets. Why: wrongly paired chords shift onto neighbours.

| Offset source | Scale |
|---|---|
| Extension versus check line opening | Up to about 3 spaces |
| Wrongly paired score chord | A chord's distance |

- Refuse size through final checks for score chords missing in print, retaining song for other sizes. Why: off-page chords fault 1 layout; next size can fit.

#### Crowding and refusal

- Widen line gaps stepwise on final text collisions, including sign boxes over words; retry layout up to base plus 20 staff spaces. Why: manually placed chords reserve no room; neighbouring lines can collide.
- Never stop line-gap retries after a fixed step count. Cost: required spacing depends on measured collision.
- Count opposing cues within 2 staff spaces over shared page span as text collisions; assign lines from score placement. Why: nearby cues read doubled; page guesses cannot establish ownership.
- Match printed spans only to whole consecutive cue words; retain ambiguous matches on both lines. Why: repeated cues must remain detectable beside twins.

| Substring error | Measured cost |
|---|---|
| Chord `A` matched inside `BASS IN` | Own cue falsely crowds preceding line at every gap |
| Each affected size | Widens gap 10 times before refusal |

- Refuse fitting plans breaking line rules before seating. Why: seating is dearest and cannot repair a broken line rule.

| Early refusal measurement | Result |
|---|---|
| Corpus | All 25 songs |
| Chosen sheets | Identical |
| Slowest song | 619 s to 468 s |

- Judge crowding, chord collisions and text collisions only after seating, never on plans or wrap corrections. Why: unseated chords collide by construction.
- Fail unreadable measurements instead of returning neutral values. Why: zero chord need packs 12 bars onto 1 line, masquerading as seating failure.

#### Extension installation

- Install extension once before workers start servers; replace any pooled server older than extension named by job, at every entry point. Why: servers read extensions only at startup; stale ones return `failed convert`.
- Install code-repo extension into MuseScoreLite `~/mslite/extensions` using name and address containing its byte digest; run that address. Why: builds need reproducible installs; 2 versions, including planted controls, cannot share copies.
- Never carry learned bar-width growth across candidate sizes. Cost: growth at 1 size wrongly widens bars fitting another.

| Cross-size growth measurement | Result |
|---|---|
| Corpus | All 25 songs |
| Build time | Halved |
| Sheets longer | 13 |
| Sheets shorter | 3 |

## Measured MuseScore behaviour

- Rewrite imported Expression elements as staff text with unchanged placement before layout. Why: italic-only Expressions share 1 below-staff row without avoidance, overprinting later cues.
- Run builds only from shells started inside logged-in session. Why: MuseScore requires login window server.

| Mechanism | Measured behaviour |
|---|---|
| Shell outside login session | Every file aborts with `PasteBoard: Error creating pasteboard ... [-4960]` |
| Multiplexer surviving restart | Can retain invalid session |
| `open -a` outside session | Refuses with `kLSNoExecutableErr` |
| `mscore -j` | Loads all job scores in 1 process; entries accept output lists and `transpose` object; upstream exits between jobs |
| Fork `--serve` | Reads 1 job per standard-input line; stays running |
| `mscore --extension <uri>` | Runs installed extension on each loaded score before writing; exposes page positions, boxes and offsets; relayout after `endCmd` |
| Plugin API | Score functions only; no process API |
| `writeScore` | Exports only launched score |
| `readScore` noninteractive flag | Unimplemented; returns nothing |
| `newQProcess` | Undefined |
| Extension scope | 1 run serves 1 score; upstream cannot persist 1 process across many |
| Layout after extension changes | Differs on fresh load; seated chord can print several spaces away; only fresh render proves placement |
| Automatic chord placement | Widens bars for names regardless of `minHarmonyDistance` and `harmonyHarmonyDistance` |
| Disabled chord placement | Never widens bars; no automatic clearance from cues, brackets or voltas |
| Natural-width page | 200 inches wide, `lastSystemFillLimit` 1: whole song on 1 line |
| Ordinary-width page | Stretches every bar to fill line |
| `stretch` | Only widens; repeat barlines and fixed elements prevent narrowing |
| Score tag (`metaTag`) | Bidirectional; `curScore.metaTag` reads, `setMetaTag` saves |
| `userStretch` | Extension-writable; relayout after `endCmd` |
| Automatic chord gap | Less than required; natural render still has 29 collisions; pipeline sets room |
| Overlapping chords | Merge into 1 PDF text span; spans cannot count chord names before separation |
| Text box versus ink | Differ by up to about 0.5 point per chord; measure after 1 run and return offset |
| Line-opening correction | Some chords move several times requested offset; fixed scale overshoots |
| Line grouping | Page and height; height alone merges first lines of 2 pages |
| First chord | After clef, key and opening signs; start-repeat barline does not move it |

## Class mechanisms

#### Shared measurements and rules

- Draw PDF and measure positions in 1 score-load job; stamp published positions with PDF digest; refuse mismatches without rerendering. Why: separate renders falsely accuse correct sheets.

| Position comparison | Measured variation |
|---|---|
| 2 renders of 1 file | Up to 1 point between bar positions |

- Share 1 function per rule between layout plans, final renders and published-file gate. Why: gate-only rules reject finished layouts; copies drift.

| Shared rule | Scope |
|---|---|
| Line rules | Plan and print |
| Paper size | Plan and print |
| Ink at edge | Print |
| Short-line share | Plan and print |
| Page balance | Plan and print |

- Read ink rows and columns through 1 reader at 1 ink level; refuse blank pages wherever ink determines line height. Why: 4 readers drift in threshold and stride; blank pages lack first ink row.
- Build against newest apps, tools and dependencies; write, pin or branch on no versions in docs or code. Why: machine keeps newest releases; recorded versions become stale.
- Define shared SMuFL code points and geometry in 1 module; test duplicate constant names unless declared 2 distinct facts. Why: duplicate facts drift silently.
- Compare source text-layer words with decoded score in preflight, excluding only credits, chord fragments and jump words. Why: decoder-derived checks cannot detect lost cues.
- Check planted-bug anchors during seconds-long preflight before controls or builds. Why: stale controls must fail early.
- Refuse ink beyond every page edge in layout checks, including top and non-right edges. Why: raised text can leave page while passing vector checks.
- Digest layout code and style for saved layouts, never hand-raised numbers. Why: forgotten bumps republish stale sheets.

#### Tests and state

- Gate pushes on whole suite, private-input tests included; refuse a push at once when `MUSE_SOURCES` or `MUSE_PINS` is unset. Why: hand-picked suites let broken tests reach remote; tests reading sources outside `test_sources.py` failed minutes in.
- Run fast suite a 2nd time in print mode on every push; state asserted mode in mode-dependent tests. Why: unused modes rot; environment-derived assertions vary by machine.
- Mark MuseScore-driven tests; run controls on fast tests unless planted code runs only in MuseScore. Why: minute-long MuseScore tests make repeated controls take hours.
- Write trial records only under own `MUSE_BUILD_STATE` folder; `build` and `gate` refuse a sheets folder whose origin is not the sheets repo without it. Why: scratch-sheet builds otherwise overwrite published records judged by `muse.status`.
- Brief Codex lanes writing `muse` tests on 2 recurring gate refusals and accepted forms below. Why: untold lanes repeat both errors, costing a gate round each.

| Subject | Accepted | Refused |
|---|---|---|
| Test fake | Small typed class or plain function | `unittest.mock` with attributes assigned after construction: vulture; constructor keywords: type checker |
| Docstring | Exactly sections named by ruff help | Other section shapes |

- Report publication only through `muse.status`, reading private HEAD and build records against writer-derived keys and delivered song-folder files. Why: recalled runs do not prove current state.

## Dependencies

| Dependency | Role and installation | Maintenance / revisit |
|---|---|---|
| PyMuPDF | Glyph code/font/position, vector paths, page rasters for ink checks | Active; revisit if pipeline calls need an engine, reported by test |
| MuseScoreLite | Owner's MuseScore 4 from sibling `mslite` code and `mslite-doc` docs; newest upstream plus `--serve`; extension runner and PDF, measure position, MIDI, MusicXML, MuseScore exports; import, transpose, export all published files | Active |
| homr | Independent cross-check only; `cpu` extra supplies onnxruntime; `homr --init` fetches models once; plain install imports nothing | Active |
| psutil | Idle CPU measurement for launch gate; standard Python system-load reader | Weekly repository commits, releases far apart; revisit if archived |
| Python and dependencies | Newest releases resolved fresh by `setup.sh` from manifest; newest Python all dependencies install on; no recorded or pinned versions | Machine updates apps often; recorded versions stale |
| pytest | Tests in `muse` | Active |
| lintmax-py (`1qh/lintmax-py`) | Sole gate for every Python, shell and other `muse` file; `lintmax-py fix`, `lintmax-py check`; no project rule config; every ruff rule, ty at error, dead code, unused dependencies, vulnerabilities, spelling, shell scripts | Full gate |
| git-filter-repo | Strip superseded sheets from repo history by blob | Active repository; Git documentation recommends it; releases far apart; revisit if archived or Git supplies capability |

- Install PyMuPDF without unused required engines (`pymupdf-layout`, `pymupdf4llm`, onnxruntime) through `setup.sh` override `tools/unused-deps.txt`. Why: unused engines constrain Python to newest release onnxruntime supports.
- Test core glyph/path reading and rendering with onnxruntime absent. Why: engine-free operation must remain proven.

| Rejected alternative | Evidence |
|---|---|
| pypdfium2 | All 25 sources: drops 444 printed glyphs; 92% within 6 points of identical glyph; real stacked noteheads, repeated beams/flags; no other per-glyph position |
| pdfplumber | Built on `pdfminer.six`; releases outside maintenance window |
| poppler text output | No path data |
| homr as reader | No chords or text |
| Audiveris | 53 of 62 comparison-page bars exact; no chords |
| oemer | Unmaintained |
| PDFtoMusic Pro | Paid, unneeded |
| Load average | Counts waiting threads |
| Parsing `top` | Hand-rolls psutil capability |
| Hand-picked ruff with mypy | Misses most full-gate findings |
| BFG | Deletes by filename, emptying earlier commits of current sheets too |

## Mechanism

- Rewrite MuseScore 4 imported jump/sign staff text into jumps and markers carrying `<sym>`, `markerType`, `markerCenterOnSymbol` and `musicSymbolSize`. Why: untyped markers print at bar ends.
- Write chord kinds as `other` with text. Why: standard kinds lose extensions on import.
- Print through code-repo chord description, rendering circles and triangles as SF Pro letters and slash bass level with root. Why: MuseScore 4 embeds its description; printing definitions must live beside writer code.
- Judge beat-1 chords from the following shared music-opening edge, mid-line and at line starts, matching extension seating. Why: 2 edge definitions refuse correctly seated chords.

| Opening component | Rule |
|---|---|
| Barline | Default opening |
| Key/time signature | End of tight run starting directly at barline |
| Signature end | First note, even far above/below staff on ledger lines |
| Courtesy signature at far bar end | Opens nothing |
| Segno/coda box | Opening past box when middle lies just beyond barline within bar's first half |
| Target versus jump | Opening target qualifies; jump ending narrow bar never does |

- Judge chords against exported `.mpos` measure boxes; read only chord ink from PDF. Why: drawn-stroke barline guesses confuse stems, beams and short staves.

## Refusals

- Refuse unknown music encodings, naming fonts. Why: wrong decoders produce confident garbage.
- Refuse undecoded music symbols. Why: silent skips lose music.
- Refuse missing SF Pro Display. Why: MuseScore silently substitutes fonts.

## Gate

- Pass `muse.gate` before publishing against all checks below. Why: 1 command reports every failure together.

| Check group | Checks |
|---|---|
| Music | Bars, pitches, chords, keys, navigation, inverse transposition |
| Print | Removed text, fonts, chord gap, margins, title, A4, ink edges |
| Route and independent read | Ties over line ends, homr cross-check |

- Check chord beats by `output-content.md` and built-in boxed wordless jump signs on every built MuseScore file. Why: chords in correct bars can still play late.
- Report line-end ties only when tied runs exceed 1 line. Why: those breaks are forced.
