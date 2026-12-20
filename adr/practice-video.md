Owns practice video score selection and MuseScoreLite export; `mslite-doc/adr/lean-build.md` owns everything shown and sounded by the app.

# Practice video

## MUST

#### Source

- Export from the favourite-key sheet's final score, `<work>/<song>-<variant>-<size>-final.mscz`, named by its build record. Why: another score shows another sheet.
- Apply `port.transpose_options` when the favourite sheet is transposed. Why: work scores stay untransposed at their sheet's chosen size.
- Refuse missing final scores and name the path. Why: another score shows another sheet.

#### Videos and vocal

- Export 2 videos per song, without and with its singer's vocal, in favourite key alone, never original key. Why: the owner practises only in favourite key.
- Take the vocal from the song's recording: its vocal stem, warped bar by bar to the score's played order and tempo, transposed to the favourite key, mixed under the score's playback by MuseScoreLite at export. Why: the singer's own voice, never a synthesized melody; the app mixes, as it draws.
- Give a song without a recording 1 video, named in the build report. Why: no vocal exists to mix.
- Name videos `<song>-<key>.mp4` and `<song>-<key>-vocal.mp4` by sounding key in a folder outside every repository. Why: videos serve private practice, never publication.
- Mix the vocal through MuseScoreLite's `MUSE_VOCAL_MIXES` entries, each naming stem, gain and score; refuse a missing stem, a missing or invalid gain, an invalid score root, a missing entry and a set-but-empty variable. Why: a silent or wrong-song vocal ships with exit 0 otherwise.
- Set the vocal and the drum stem each at the score's playback integrated loudness, measured on each part before encoding. Why: the owner plays along with the singer and the band's groove at full level.
- Add the recording's separated drum stem to the vocal video only, on the vocal's beat-to-beat time map, time-stretched and never pitch-shifted; give no second kit to a song whose playback already sounds one. Why: the drums carry the groove; pitch-shifted drums sound broken.

#### Export runs

- Export each song in its own worker: its own score copy, job file, staging folder, working folder and `TMPDIR`, through `mscore --view-mode practice -j` using `MUSE_MSCORE`; 4 workers by default, an explicit `MUSE_LAUNCH_SLOTS` share kept. Why: 1 shared job exports serially; MuseScore's `_saving` folder is per score.
- Choose 4 workers from the measured curve below. Why: every export shares Apple's 1 hardware HEVC encoder, about 95 to 100 frames per second in all, so more workers add memory, not speed.
- Replace a delivered video atomically from staging; an interrupted export keeps the old one. Why: a half-written video replaces a good one.
- Refuse silent exports with mean audio level under -60 dB; name the video and exporting app. Why: missing sound picks produce silent videos with exit 0, unnoticed until practice.
- End export only after the videos folder stops growing for 5 minutes, never after fixed total time. Why: machine load slows exports without stopping them.
- Account for measured export timing below. Why: fixed limits kill working exports.

| Load | Video duration | Fixed timeout | Result |
| --- | --- | --- | --- |
| 79 | 2.3 times length | 10 minutes per song | 2nd video killed mid-write |

| Workers | 13 HQH songs, seconds | Speedup | Peak memory, GiB |
| --- | --- | --- | --- |
| 1 | 1760 | 1.00 | 1.1 |
| 2 | 1374 | 1.28 | 3.0 |
| 4 | 1138 | 1.55 | 5.3 |
| 8 | 1367 | 1.29 | 9.0 |

## NEVER

- Never draw, mix or encode video in the pipeline. Cost: duplicate keyboards, scores or cursors drift from the practice app.

## Pairs with

| Read | For |
| --- | --- |
| `pipeline.md` | Build record and transpose options |
| `mslite-doc/adr/lean-build.md` | Practice view mode |
