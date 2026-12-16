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
- **AI agents, with written rules.** I develop with AI coding agents. Each repository has a `CLAUDE.md` with the project rules the agents follow, and `docs/` keeps the handoff notes.
- **Small, explained changes.** Commits follow Conventional Commits and say why a change was made, not only what changed.
