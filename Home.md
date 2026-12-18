# Onzoku Wiki

**Onzoku** is a fast, self-hosted **OpenSubsonic 1.16.1** music server written in Go — built as the companion backend for **[Kikite](https://github.com/Pulsar-DT/kikite)** (with Kikite Web bundled out of the box), featuring shared, guest, and federated Listen-Along sessions, server-side Discord Gateway Rich Presence, a multi-worker Sonic Analyzer, real-time library watching, smart playlists, synced lyrics persistence, direct tag editing, and visual MusicBrainz tagging with Beets.

---

## Documentation Index

| Guide | What's Covered |
|---|---|
| **[Getting Started](Getting-Started)** | Docker Compose (PostgreSQL & SQLite), building from source, first-run admin setup, embedded Kikite Web App, and reverse proxy configuration (`X-Forwarded-Proto` / `X-Forwarded-Host`). |
| **[Configuration and Environment](Configuration-and-Environment)** | Complete reference for CLI flags, `ONZOKU_*` environment variables (including `ONZOKU_TRUSTED_PROXIES`), `config.json`, live runtime settings, data/cache layout, SQLite WAL read/write pool split & PostgreSQL, and FFmpeg transcoding. |
| **[Libraries, Permissions and Users](Libraries-Permissions-and-Users)** | Multi-library architecture, per-user & per-library vs. `PermAdmin` permission boundaries, personal API keys, scanning, `"; "` multi-artist formatting, and absolute `artistImageUrl` resolution. |
| **[Listen-Along and Federation](Listen-Along-and-Federation)** | Shared Sessions, cross-server Federated Listen-Along, Temporary Guest Access, peer-track routing (`X-Onzoku-Session-Token`, allowlists, SSRF protection), cross-library fallback, `GET /session/<CODE>` URI handoff, and `SeekRevision`. |
| **[Discord RPC and Integrations](Discord-RPC-and-Integrations)** | Server-side Discord Gateway Presence & QR login, multi-artist RPC, Join Listen-Along buttons, federated `publicCover.view` thumbnails, ListenBrainz scrobbling & sync, and MusicBrainz enrichment. |
| **[Lyrics, Tagging and Beets](Lyrics-Tagging-and-Beets)** | Multi-provider synced lyrics (4-slot concurrency & anti-poisoning), Beets upload & library re-tagging, direct existing-library tag editing, and the 96-dim MIR Sonic Analyzer with Z-score, CSLS, MMR & `CorpusCache`. |
| **[API and OpenSubsonic](API-and-OpenSubsonic)** | OpenSubsonic 1.16.1 compliance, `/healthz`, `/readyz`, `/metrics`, Smart Playlist preview, `.m3u8` import/export, and `/rest/onzoku/*` extension overview. |
| **[API Contracts](API-Contracts)** | Authoritative subsystem invariants for lyrics, upload deduplication, dual-DB SQLite/Postgres parity, permission scoping, sessions/federation, streaming, and ops/playlists. |
| **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** | Reverse proxy / `ONZOKU_TRUSTED_PROXIES`, SSE, `/healthz`/`/readyz`/`/metrics`, FFmpeg transcoding & **Server admin → Transcoding** cache clearing, permissions, federation, and backups. |

---

## Quick Links

- **Onzoku Repository:** [Pulsar-DT/onzoku](https://github.com/Pulsar-DT/onzoku)
- **Releases & Changelog:** [GitHub Releases](https://github.com/Pulsar-DT/onzoku/releases) · [CHANGELOG.md](https://github.com/Pulsar-DT/onzoku/blob/main/CHANGELOG.md)
- **Companion Client:** [Kikite](https://github.com/Pulsar-DT/kikite) · [Kikite Wiki](https://github.com/Pulsar-DT/kikite/wiki)
