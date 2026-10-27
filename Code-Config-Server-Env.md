# `server/.env.example` walkthrough

[Source at the documented commit](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/.env.example#L1-L10). These are names and demo defaults, not working private credentials. [`env.ts`](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment) validates runtime values.

| Lines | Meaning |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/.env.example#L1-L3) | API port and blank MongoDB connection and JWT signing secret placeholders. |
| [4–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/.env.example#L4-L5) | Blank Gemini API key and model placeholders; the integration requires runtime configuration. |
| [6–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/.env.example#L6-L7) | Local frontend origin and a clearly mock collection address for voucher text. |
| [8–10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/.env.example#L8-L10) | Blank initial admin name, email, and password for the seed script. |

Never put real keys or passwords in this tracked template. A missing or invalid required value is reported by runtime validation or the consuming script, not by this text file.
