# sitevet

sitevet audits a website. Give it a URL and it crawls the site, checks every page against 105 rules and 9 site-wide checks (SEO, content, links, images, structured data, security, accessibility, performance and more), and returns a scored report as HTML, Markdown or JSON.

It ships two ways from one codebase:

- **The CLI**, `sitevet`, for audits from the terminal or as a CI step that fails when the score drops.
- **The library**, the `sitevet` crate, for Rust apps that want audits inside their own product: typed reports, streaming progress events and your own rules.

This wiki covers sitevet 0.7.0.

## Start here

| I want to | Read |
| --- | --- |
| Install the CLI or add the crate | [Installation](Installation) |
| Run my first audit | [CLI quick start](CLI-quick-start) |
| See every flag and `sitevet.toml` key | [CLI configuration](CLI-configuration) |
| Keep runs and compare them | [CLI history and baselines](CLI-history-and-baselines) |
| Fail a CI build on a low score | [CLI in CI](CLI-in-CI) |
| Call sitevet from Rust | [Library quick start](Library-quick-start) |
| Show progress in my own UI, or run without tokio | [Library events and spawn](Library-events-and-spawn) |
| Add my own checks | [Library custom rules and collectors](Library-custom-rules-and-collectors) |
| Read the report in code | [Library report and history](Library-report-and-history) |
| Know what is checked and how it is scored | [Checks and scoring](Checks-and-scoring) |

The full rule list, generated from the code, is in [`docs/rules.md`](https://github.com/Abdulkader-Safi/sitevet/blob/main/docs/rules.md) in the repo.
