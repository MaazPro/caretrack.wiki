# `.gitignore` walkthrough

[Source at the documented commit](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/.gitignore#L1-L9). This file controls what Git omits; it does not delete files or protect secrets already committed.

| Lines | Effect |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/.gitignore#L1-L2) | Ignore installed dependencies and compiled output throughout the repository. |
| [3–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/.gitignore#L3-L5) | Ignore `.env` and all `.env.*` variants, then explicitly retain `.env.example` templates. No private values should be placed in examples. |
| [6–9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/.gitignore#L6-L9) | Ignore coverage, logs, TypeScript build metadata, and macOS Finder metadata. |

Related: [environment templates and configuration index](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Walkthroughs-Index).
