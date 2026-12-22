# StockSense AI (release)

StockSense AI is an inventory, buying and stock-control system with an AI assistant, for small food & beverage
distributors. This repository holds **only the compiled application**. No source code is included.

**License:** free to use for personal, educational or evaluation purposes, under the End-User License Agreement in
[`EULA.txt`](EULA.txt). It is also shown when you first sign in, and you must accept it. Copying, modifying,
reverse-engineering and redistributing are not allowed.

## What is in this release

| File | What it is |
|---|---|
| `stocksense-images-1.0.tar.gz` (attached to the GitHub Release) | The two compiled application images: backend (compiled Python, no source) and frontend (minified build, no source maps) |
| `docker-compose.yml` | Starts the application and its database |
| `.env.example` | Settings to copy into `.env` |
| `EULA.txt` | The End-User License Agreement |
| `CHECKSUM.txt` | SHA-256 fingerprints of the release files |
| `CHECKSUM.txt.sig`, `signing-public-key.pem` | Signature of the checksum file, and the public key to check it (self-signed, academic use) |

## Check the download has not been changed

```
sha256sum -c CHECKSUM.txt
openssl dgst -sha256 -verify signing-public-key.pem -signature CHECKSUM.txt.sig CHECKSUM.txt
```

The first command should print `OK` for every file. The second should print `Verified OK`.

On Windows PowerShell, compare the output of `Get-FileHash stocksense-images-1.0.tar.gz -Algorithm SHA256` with the
value in `CHECKSUM.txt`.

## Run it (needs Docker Desktop)

1. Copy `.env.example` to `.env` and fill in the values: database password, a long random `JWT_SECRET`, and a
   `SETUP_KEY`.
2. Load the images and start:
   ```
   docker load -i stocksense-images-1.0.tar.gz
   docker compose up -d
   ```
3. Open http://localhost:3000.
4. Optional, to load the demo company:
   ```
   docker compose exec backend python scripts/seed_demo.pyc --reset
   ```
5. Optional, to turn on the AI: sign in as Admin, go to **Settings → AI assistant**, and paste your own OpenAI key.
   It is stored encrypted. Without a key, everything except the AI features works.

## Built-in protection

- **Startup integrity self-check:** at every start, the backend and frontend compare their files with the SHA-256 list
  made when they were built. If any file was changed, added or removed, they print *"Integrity check failed - this copy
  may have been modified"* and refuse to start.
- **No source code** is in the images: the backend is compiled Python bytecode, and the frontend is a minified bundle
  with no source maps.
- The EULA must be accepted by every user on first sign-in.

These are reasonable deterrents, not a guarantee against a determined attacker. The legal basis is the EULA.

© 2026 Nur Hannani Hanis. All rights reserved.
