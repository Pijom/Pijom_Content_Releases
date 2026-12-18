# Pijom_Content_Releases

Encrypted content that the Pijom app downloads. **Nothing here is edited by hand**: every release is built and published by the `release` workflow in the private repo [Pijom/Pijom_Content](https://github.com/Pijom/Pijom_Content), which holds the original files. This repo only holds releases; its `main` branch holds this README.

## What a release contains

| Book | Files | Asset name | Processing |
|------|-------|------------|------------|
| `bible` | 20 Bible copies + `index.json` | `bible.<id>.json.gz.enc` | gzip, then encrypt |
| `agpeya` | 9 hour MP3s (`compression_x2`) | `agpeya.<id>.mp3.enc` | encrypt only (MP3 is already compressed) |

Plus `manifest.json`, which is not encrypted. Which files go in is set per book by `content/<book>/release.json` in Pijom_Content, so new books (hymns, euchologion) only add that file.

## Tags and channels

`content-vYYYY.MM.DD_N`, where `N` counts that day's releases (1, 2, 3...). It is not tied to the app version.

- `content-v2026.12.18_1` → normal release, marked **latest** (prod).
- `content-v2026.12.18_2-beta` (any `-suffix`) → **prerelease** (internal, alpha, beta).

To publish, push the tag in Pijom_Content:

```bash
git tag content-v2026.12.18_1 && git push origin content-v2026.12.18_1
```

## manifest.json

```json
{
  "schema": 1,
  "release": "content-v2026.12.18_3",
  "files": [
    {
      "book": "agpeya",
      "id": "01_1st_hour",
      "version": 1,
      "size": 7532947,
      "sha256": "…",
      "gzip": false,
      "key_id": 1,
      "key_ver": "2026.12.18_3",
      "source_sha256": "…",
      "url": "https://github.com/Pijom/Pijom_Content_Releases/releases/download/content-v2026.12.18_3/agpeya.01_1st_hour.mp3.enc"
    }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `version` | Goes up only when the original file changes. The app re-downloads a file only when its `version` is higher than the one it has. |
| `size`, `sha256` | Of the encrypted asset, to check the download. |
| `gzip` | `true`: gunzip after decrypting. |
| `key_id`, `key_ver` | Which base key, and the value mixed into the file key. |
| `source_sha256` | Of the original file, used by the pipeline to spot changes. |
| `url` | Where to download it. A file that did not change keeps the entry, and the asset, from the release where it last changed, so the url may point to an older release. **Never delete an old release**, or those urls break. |

The newest prod manifest is always at:

```
https://github.com/Pijom/Pijom_Content_Releases/releases/latest/download/manifest.json
```

## Decrypting (app side)

For each manifest entry:

1. `key = HKDF-SHA256(ikm = base key, salt = "pijom-content", info = "<key_ver>/<book>/<id>", length = 32)`
2. The asset is `nonce (12 bytes) || ciphertext || GCM tag (16 bytes)`. Decrypt with AES-256-GCM, no associated data.
3. If `gzip` is `true`, gunzip the result.

The base key (32 bytes, base64) is the `PIJOM_CONTENT_KEY` secret in Pijom_Content and is passed to the app at build time. The reference implementation is `utils/build_release.py` in Pijom_Content.
