# CLI history and baselines

Every `sitevet audit` is saved to a local SQLite database, so you can list runs, render one again and see what changed.

## Where it lives

`history.db` in the folder named by `SITEVET_HOME`, or the OS data folder:

- macOS: `~/Library/Application Support/sitevet`
- Linux: `~/.local/share/sitevet`
- Windows: `%APPDATA%\sitevet`

Add `--no-save` (or `save = false` under `[cli]`) to skip saving a run.

## Managing saved runs

```bash
sitevet history                       # the 20 newest runs
sitevet history https://example.com   # only runs for this site
sitevet history --limit 50
sitevet show 12 --out run12.html      # render run 12 again, no crawl
sitevet show 12 --format json
sitevet history delete 12             # asks first; --yes skips the question
sitevet history prune --keep 10       # keep the 10 newest, delete the rest
```

```text
ID  DATE              SCORE  PAGES  URL
 6  2026-11-13 14:39     91    100  https://example.com
 5  2026-11-11 03:06     91    100  https://example.com
```

## Compare two runs

```bash
sitevet diff 5 6
sitevet diff 5 6 --format md
sitevet diff 5 6 --format json
```

The diff shows the overall score change, each category that moved, then fixed findings and new ones. A finding counts as fixed or new only when its check ran in both runs. Checks that ran in only one, such as a `--browser` run against one without, are counted as "not compared" so they never look like fixes.

## A changes panel in the report

`--baseline` compares the new run with an earlier one and adds a "Changes since" section to the HTML and Markdown reports:

```bash
sitevet audit https://example.com --baseline last --out report.html   # the newest saved run for this site
sitevet audit https://example.com --baseline 5 --out report.html      # run 5
sitevet audit https://example.com --baseline old.json --out report.html  # a saved JSON report
```

Site-wide findings are not part of the comparison yet; page findings and category scores are.
