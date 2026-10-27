# Receipt upload and storage

The customer submits `POST /api/claims` as `multipart/form-data`, with one required file field named `receipt`. The new-claim drawer accepts JPEG, PNG, or PDF, shows a 5 MB limit, and refuses other file types or larger files before submission. The server independently enforces the same maximum through Multer's in-memory storage and file count limit.

The API checks the declared MIME type and leading bytes: JPEG starts with `FF D8 FF`, PNG with its eight-byte signature, and PDF with `%PDF-`. A missing file, unsupported MIME type, or mismatched signature returns `400`. These checks identify common file types; they do not deeply parse document contents.

For an accepted file, the API creates a `Receipt` document with random generated filename, original filename, MIME type, size, and bytes, then creates the claim with `receiptId`. If claim creation throws, it deletes that receipt. Normal receipt queries exclude `data`. The authorized download route explicitly selects `+data` and sends the original MIME type, an inline filename based on type, `private, no-store`, and `nosniff`. Customers can access only their own claim's receipt; admins can access claim receipts.

The browser downloads the blob through Axios and opens it in a new tab when possible. A failed binary request is normalized to a readable API error toast. See [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference) and [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference).
