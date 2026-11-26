# ctdltd.github.io

GitHub Pages for Certification Tool and Die, Ltd. The pages here are embedded in the Google Sites web site
("Insert → Embed → By URL"), so updating a file here updates the site without editing it in Google Sites.

| Page | URL | Source |
|---|---|---|
| Exam Advantage course statistics | https://ctdltd.github.io/course-statistics/ | `tools/course_stats/make_course_stats.py` in the ExamAdvantage repo |

## Updating the course statistics
After each course release, regenerate the table and copy it to `course-statistics/index.html`, then commit and push.
GitHub Pages republishes within a minute or two.

`.nojekyll` turns off Jekyll processing, so files are served exactly as committed.
