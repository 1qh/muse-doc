Owns each repo's contents.

# Repo layout

## MUST

#### The sheets repo

- Keep only PDF and MuseScore files in `muse-sheets`, including history. Why: this repo holds deliverables only.
- Keep `muse-sheets` public. Why: the owner shares deliverables.
- Name every published song in its commit message, `feat: publish <songs>`. Why: readers find songs in commit lists.
- Purge historical PDF and MuseScore versions absent from current sheets by blob; preserve every current file in every commit carrying it. Why: light history preserves each commit's changed-song list.
- Publish per song only through `muse.publish`; publish passing songs, retain failing songs' last good folders, and list failures with reasons. Why: 1 failure must not block other songs.
- Refuse the whole publish run only for repo-wide problems, such as stray files. Why: song failures remain independent.
- Reset local sheets to remote before copying each song for publication. Why: interrupted publication leaves rewritten history behind; remote alone records publication, with no local work.
- Purge replaced binaries with git-filter-repo after each publish; force-push only when the purge preserves the HEAD tree id. Why: remote binaries accumulate; purges touching current files must push nothing.

#### Song folders

- Give each song 1 `<name>/` folder with the files below. Why: all uses share 1 home.
- Give orchestral scores only `<name>-<original>.mscz` and `<name>-<original>.pdf`. Why: orchestral scores have no favourite tone or piano sheet.
- Skip `<name>-<favourite>.pdf` when original and favourite tones match. Why: it duplicates `<name>-<original>.pdf`.
- Keep MuseScore files in original tone only. Why: favourite tone ships as print.

| File | Content |
| --- | --- |
| `<name>-<original>.mscz` | Original score |
| `<name>-<original>.pdf` | Original print |
| `<name>-<favourite>.pdf` | Favourite print |
| `<name>-<favourite>-piano.pdf` | Piano print |

#### Homes

- Keep each kind in its listed home. Why: 1 home per kind prevents duplication.
- Keep source PDFs in private `muse-spike` at `private/source`, 1 folder per source. Why: borrowed sheets stay private; both Macs build from the same tracked copy.
- Keep song titles and reading pins in private `muse-spike`, never public repos. Why: public repos carry no sheet content.

| Home | Contents |
| --- | --- |
| `muse` | Code |
| `muse-doc` | Docs |
| `muse-spike` | Experiments; private correction lists, verdicts, pins and banned names quoting sheets and naming people |
| `muse-sheets` | Outputs |

## NEVER

- Never commit source PDFs, rendered pages or transcribed scores to public repos. Cost: republishes third-party work.
