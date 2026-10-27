# Documentation coverage report

The [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) is the itemized coverage ledger. It lists each tracked application file and the Wiki page that explains it. The inventory was derived from `git ls-files` on the `caretrack` repository's `main` branch; the repository had a clean working tree during analysis.

| Tracked category | Count | Coverage |
| --- | ---: | --- |
| Client source | 11 | 11 individual entries in [Frontend File Reference](https://github.com/MaazPro/caretrack/wiki/Frontend-File-Reference) |
| Server runtime source | 15 | 15 individual entries in [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference) |
| Server tests | 3 | 3 individual entries in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference) |
| Configuration, manifests, lockfile, templates | 12 | 12 individual entries in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference) |
| Existing README and `docs/` files | 9 | 9 reviewed inputs mapped to Wiki destinations in [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) |
| **Total tracked** | **50** | **50 inventoried; 41 technical entries and 9 reviewed documentation inputs** |

## Exclusions

Generated `dist/` output, `node_modules/`, local `.env` files, coverage output, logs, TypeScript build information, and Git metadata are excluded from individual technical entries. They are not part of the tracked file inventory and may contain local or generated data. The checked-in `.env.example` templates **are** covered; no private environment values are copied into the Wiki.

This is documentation verification against source files, not a run of the application, its automated tests, live Gemini, MongoDB Atlas, Vercel, or Render. See [Testing](https://github.com/MaazPro/caretrack/wiki/Testing) for what the checked-in tests cover and where live checks remain necessary.
