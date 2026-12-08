Owns practice video score selection and MuseScoreLite export; `mslite-doc/adr/lean-build.md` owns everything shown and sounded by the app.

# Practice video

## MUST

- Export from the favourite-key sheet's final score, `<work>/<song>-<variant>-<size>-final.mscz`, named by its build record. Why: another score shows another sheet.
- Apply `port.transpose_options` when the favourite sheet is transposed. Why: work scores stay untransposed at their sheet's chosen size.
- Export 2 videos per song, without and with its singer's vocal, in favourite key alone, never original key. Why: the owner practises only in favourite key.
- Take the vocal from the song's recording: its vocal stem, warped bar by bar to the score's played order and tempo, transposed to the favourite key, mixed under the score's playback by MuseScoreLite at export. Why: the singer's own voice, never a synthesized melody; the app mixes, as it draws.
- Give a song without a recording 1 video, named in the build report. Why: no vocal exists to mix.
- Put every song's export in 1 entry of 1 MuseScore job file; run once through `mscore --view-mode practice -j`, using `MUSE_MSCORE`. Why: 1 app launch serves every song; entries carry transpose options.
- Name videos `<song>-<key>.mp4` by sounding key in a folder outside every repository. Why: videos serve private practice, never publication.
- Refuse silent exports with mean audio level under -60 dB; name the video and exporting app. Why: missing sound picks produce silent videos with exit 0, unnoticed until practice.
- End export only after the videos folder stops growing for 5 minutes, never after fixed total time. Why: machine load slows exports without stopping them.
- Account for measured export timing below. Why: fixed limits kill working exports.
- Refuse missing final scores and name the path. Why: another score shows another sheet.

| Load | Video duration | Fixed timeout | Result |
| --- | --- | --- | --- |
| 79 | 2.3 times length | 10 minutes per song | 2nd video killed mid-write |

## NEVER

- Never draw, mix or encode video in the pipeline. Cost: duplicate keyboards, scores or cursors drift from the practice app.

## Pairs with

| Read | For |
| --- | --- |
| `pipeline.md` | Build record and transpose options |
| `mslite-doc/adr/lean-build.md` | Practice view mode |
