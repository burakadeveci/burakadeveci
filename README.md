### Hi, I'm Burak

I build small plugins for [Zotero](https://www.zotero.org), the open-source reference manager, in TypeScript.

#### Zotero plugins

| Plugin | What it does |
| --- | --- |
| [Column Filters](https://github.com/burakadeveci/zotero-column-filters) | Excel-style filters in the column headers of the items list |
| [Tags Column](https://github.com/burakadeveci/zotero-tags-column) | A sortable Tags column for the items list |

Both are free and open source (AGPL-3.0). Bug reports and ideas are welcome in each repository's issues.

#### How I work

- **Tested against real Zotero.** Every push runs lint, a build and the test suite in CI, on Linux (Zotero release and beta) and on Windows.
- **AI agents, with written rules.** I develop with AI coding agents. Each repository has an `AGENTS.md` with the project rules, the checks to run before a change is done and the steps for recurring work such as releases.
- **Decisions on record.** Each README has a "Design decisions" section: what was chosen, what was dropped and why.
- **Small, labelled changes.** Commits follow the Conventional Commits format.
