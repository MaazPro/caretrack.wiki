# MongoDB Atlas configuration

The API requires `MONGODB_URI` and connects before opening its HTTP listener. To use Atlas, create a cluster, an application database user, and a network access rule that permits the Render service. Put the resulting driver URI only in Render's server environment settings or local `server/.env`; do not commit it or place it in a `VITE_` variable.

The application creates three Mongoose collections from its `User`, `Claim`, and `Receipt` models. Claims store `customerId` and `receiptId` references, and receipts store binary bytes in MongoDB. Mongoose declares unique indexes for email, claim number, and sparse voucher code, plus query-supporting indexes described in [Database Models](https://github.com/MaazPro/caretrack/wiki/Database-Models). Ensure the deployment account has permission to create/read/update the application collections and indexes.

If the API logs `Database connection failed`, verify URI syntax, database user credentials, network access, and Atlas cluster availability. Do not troubleshoot by exposing the URI in logs or Wiki content. The application has no migration runner or seed data besides the one-time admin seed script.
