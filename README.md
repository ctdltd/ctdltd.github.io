# ctdltd.github.io

GitHub Pages for Certification Tool and Die, Ltd. The pages here are embedded in the Google Sites web site
("Insert → Embed → By URL"), so updating a file here updates the site without editing it in Google Sites.

| Page | URL | Source |
|---|---|---|
| Exam Advantage course statistics | https://ctdltd.github.io/course-statistics/ | `tools/course_stats/make_course_stats.py` in the ExamAdvantage repo |
| Examulator question pool statistics | https://ctdltd.github.io/examulator-statistics/ | `_poolstats.py` in the Examulator repo |

## Updating the Examulator pool statistics
`_pushdb.ps1` in the Examulator repo runs `_poolstats.py --publish` after every pool upload (`-SkipStats` turns it off):
it counts the published pools of both generations (`published.json` in each pool folder), writes
`examulator-statistics/index.html` here, commits it if it changed and pushes. By hand:
`python _poolstats.py --publish` in the Examulator build tree.

## Updating the course statistics
After each course release, regenerate the table and copy it to `course-statistics/index.html`, then commit and push.
GitHub Pages republishes within a minute or two.

`.nojekyll` turns off Jekyll processing, so files are served exactly as committed.
