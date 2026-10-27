# Installation and local development

Use a supported Node.js version for the checked-in Vite release (the project README specifies Node 20.19+ or 22.12+) and a reachable MongoDB database. From the application repository root:

```bash
npm ci
cp server/.env.example server/.env
cp client/.env.example client/.env
npm run dev
```

Set `MONGODB_URI` and a `JWT_SECRET` of at least 32 characters in `server/.env`. `CLIENT_URL` defaults to `http://localhost:5173`; `PORT` defaults to `5000`. The client uses `VITE_API_BASE_URL`, defaulting in code to `http://localhost:5000/api`. The Vite application normally opens at `http://localhost:5173`. `GEMINI_API_KEY` is optional; without it, claims are submitted with `aiStatus: UNAVAILABLE`. `PICKUP_ADDRESS` is optional and defaults to a visibly fictional address.

To create the first admin, set `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` (at least eight characters) in the server environment and run `npm run seed:admin`. Public registration creates customers only. The seed refuses an existing email.

| Command | Effect |
| --- | --- |
| `npm run dev` | Run API and Vite together via `concurrently` |
| `npm run dev -w server` | Watch and restart the API with `tsx` |
| `npm run dev -w client` | Run the Vite development server |
| `npm test` | Run server Vitest tests |
| `npm run build` | Compile server TypeScript, then build the client |

Local `.env` files are ignored by Git. Only the placeholder `.env.example` files belong in source control. See [MongoDB Atlas](https://github.com/MaazPro/caretrack/wiki/MongoDB-Atlas) for a hosted database and [Troubleshooting](https://github.com/MaazPro/caretrack/wiki/Troubleshooting) for common setup errors.
