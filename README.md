# Sentry — Security Utility Suite

A single-file, client-side security toolkit. No build step, no backend, no
data collection — open the HTML file in a browser and it runs.

**Tagline:** Find the signal. Hide the signal.

Built by [Sisco Ask](https://siscoask.vercel.app).

## Features

### Cloud
- **IAM and S3 policy analyzer**: flags wildcards, public principals and escalation paths.
- **CloudTrail triage**: flags root use, logging changes, open security groups and more.

### Files
- **Hide any file** (including zip) or a message, encrypted, inside an image.
- **File inspector**: metadata, GPS, false extensions, appended data, metadata removal.

## Threat model
Encryption protects hidden content, not the fact that it exists: sequential LSB embedding is detectable. Analyzers are rule-based, not a full audit.

### Assess
- **Password Strength & Entropy** — estimates entropy from character-pool
  size and length, flags common passwords, sequences, repeats, and
  keyboard-walk patterns, and gives rough crack-time estimates for offline
  and rate-limited attacks.
- **Password check** — checks a password against the Have I Been Pwned
  `pwnedpasswords` range API using k-anonymity. Only the first 5 characters
  of the SHA-1 hash ever leave the browser — never the password, and never
  the full hash.
- **Security Headers Analyzer** — paste raw response headers (from
  `curl -I` or browser DevTools) and get a scored A–F breakdown of HSTS,
  CSP, X-Frame-Options, Referrer-Policy, Permissions-Policy, and
  Server-header disclosure, each with a remediation note.

### Conceal
- **Steganography (Hide / Reveal)** — hides a password-encrypted message
  inside an ordinary photo using LSB (least significant bit) encoding, so
  the image looks visually identical. The message is encrypted with
  AES-GCM using a key derived from your password via PBKDF2 (150,000
  rounds) *before* it's embedded, so even someone who extracts the raw
  bits gets ciphertext, not plaintext.

### Utilities
- **CIDR / Subnet Calculator** — network address, broadcast address,
  subnet mask, usable host range, and host count from CIDR notation.
- **IOC / Log Extractor** — pulls IPv4 addresses, domains, URLs, emails,
  CVE IDs, and MD5/SHA-1/SHA-256 hashes out of pasted text, deduplicated
  and grouped, with one-click copy per group.

### Cross-cutting
- **Inline explainers** — a "?" next to jargon (entropy, k-anonymity,
  HSTS, LSB, PBKDF2, CIDR notation) opens a short plain-language
  explanation with an analogy, aimed at readers who aren't specialists
  in that particular corner of security.
- **Posture strip** — a persistent bar that fills in as you run checks
  (password / breach / headers), giving one glance at what's been
  assessed so far.
- **Export report** — turns whatever's been run into a clean text
  summary, copied to your clipboard (or downloaded as `.txt` if
  clipboard access isn't available).

## File size
Files up to 10 MB. Small ones are hidden in the pixels; larger ones are encrypted and attached after the image data, which is easier to detect. This overrides the capacity note below.

## Running it

No installation needed. Open `index.html` directly in a browser,
or serve it from any static file host (GitHub Pages, Netlify, a local
`python3 -m http.server`, etc).

## Honest limitations

- **Breach Check needs outbound network access** to
  `api.pwnedpasswords.com`. If you're viewing this inside a sandboxed
  preview environment that blocks external fetches, that one feature will
  show a network error. It works normally once self-hosted or opened as a
  local file in a regular browser.
- **Steganography capacity is tied to image size.** Roughly
  `(width × height × 3 − 32) / 8 − 44` bytes of message can be hidden in a
  given image (3 color channels per pixel, minus a length header, minus
  encryption overhead). The tool shows a live character counter so this
  isn't a surprise.
- **The hidden message only survives lossless formats.** The tool always
  outputs PNG. Re-saving or re-uploading that PNG through something that
  recompresses images (some chat apps do this automatically) will destroy
  the hidden bits.
- **Nothing persists between sessions, on purpose.** There's no
  localStorage, no server, no history. Close the tab and everything —
  passwords typed, messages hidden, reports generated — is gone. For a
  security tool, that's a feature, not a gap: nothing lingers for someone
  else to find.
- **No TLS/certificate inspection or malware-hash reputation lookups.**
  Both would require a live backend making authenticated calls to paid
  APIs (SSL Labs, VirusTotal, etc.), which a static HTML file can't
  honestly provide. Worth knowing if you were expecting those — they'd be
  a legitimate next step for a backend-backed version, not something this
  build pretends to do.

## Tech notes

- Password hashing for the breach check uses `crypto.subtle.digest('SHA-1', ...)`
  — fine here since it's only used for k-anonymity lookups, not for
  password storage.
- Steganography encryption uses AES-256-GCM with a PBKDF2-SHA256 derived
  key (150,000 iterations, random salt + IV per message).
- No external JS dependencies. Fonts are loaded from Google Fonts;
  everything else is vanilla HTML/CSS/JS in one file.
