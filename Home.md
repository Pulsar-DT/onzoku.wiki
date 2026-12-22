# Onzoku Wiki

> **简体中文文档：** [文档目录 (`docs/zh-CN`)](https://github.com/Pulsar-DT/onzoku/blob/main/docs/zh-CN/README.md) · [中文 README (`README.zh-CN.md`)](https://github.com/Pulsar-DT/onzoku/blob/main/README.zh-CN.md)

**Onzoku** is a fast, self-hosted **OpenSubsonic 1.16.1** music server written in Go — built as the companion backend for **[Kikite](https://github.com/Pulsar-DT/kikite)** (with Kikite Web `v0.0.93` bundled out of the box), featuring HLS adaptive streaming, server-side ReplayGain transcoding, shared/guest/federated Listen-Along sessions, TV QR device pairing, server-side Discord Gateway Rich Presence, signed outbound webhooks, M3U auto-sync & `.cue`/`.m4b` chapters, ListenBrainz/MusicBrainz artist top songs, a multi-worker Sonic Analyzer, smart playlists, synced lyrics & prefetch, direct tag editing, and a Picard-style AcoustID + MusicBrainz tagger.

---

## Documentation Index

| Guide | What's Covered |
|---|---|
| **[Getting Started](Getting-Started)** | Docker Compose (PostgreSQL & SQLite), building from source, first-run admin setup, embedded Kikite Web App (`v0.0.93`), TV QR pairing, and reverse proxy configuration (`ONZOKU_TRUSTED_PROXIES`). |
| **[Configuration and Environment](Configuration-and-Environment)** | Complete reference for CLI flags, `ONZOKU_*` environment variables (proxy auth, CORS allow-list, ReplayGain transcoding, webhooks, podcasts, `mpv` Jukebox), `config.json`, live runtime settings, SQLite/PostgreSQL, and **HLS adaptive streaming**. |
| **[Libraries, Permissions and Users](Libraries-Permissions-and-Users)** | Multi-library architecture, per-user & per-library vs. `PermAdmin` permission boundaries, TV QR device pairing, reverse-proxy header auth, personal API keys, M3U auto-sync, `.cue`/`.m4b` chapters, per-user shared playlists, and custom cover art/avatars. |
| **[Listen-Along and Federation](Listen-Along-and-Federation)** | Shared Sessions, cross-server Federated Listen-Along, Temporary Guest Access, peer-track routing (`X-Onzoku-Session-Token`, allowlists, SSRF protection), cross-library fallback, `GET /session/<CODE>` URI handoff, SSE hardening, and `SeekRevision` restart/loop sync. |
| **[Discord RPC and Integrations](Discord-RPC-and-Integrations)** | Server-side Discord Gateway Presence & QR login, Join Listen-Along buttons, **HMAC-SHA256 signed outbound webhooks**, **ListenBrainz** scrobbling, global artist top songs, Labs similarity & scrobble export/import, and MusicBrainz enrichment. |
| **[Lyrics, Tagging and Beets](Lyrics-Tagging-and-Beets)** | Multi-provider synced lyrics + background lyrics prefetch, **Picard-style AcoustID + MusicBrainz tagger** (clustering, interactive candidates, per-track diffs, search/reidentify, manual MBID/URL attach, manual tag overrides, library enqueue), direct tag editing, and the 96-dim MIR Sonic Analyzer (`autoAnalyze`, artist centroids, `CorpusCache`). |
| **[API and OpenSubsonic](API-and-OpenSubsonic)** | OpenSubsonic 1.16.1 compliance (`sonicSimilarity`, ListenBrainz `getTopSongs`), HLS streaming, ReplayGain, chapters, webhooks, TV QR pairing, Library Health Audit, hot SQLite backup, `/healthz`, `/readyz`, `/metrics`, and `/rest/onzoku/*` extensions. |
| **[API Contracts](API-Contracts)** | Authoritative subsystem invariants for lyrics, upload deduplication, dual-DB SQLite/Postgres parity (`028_wave2b_ecosystem.sql`), permission scoping, sessions/federation, streaming/HLS/ReplayGain, webhooks, chapters, Picard tagger, and ops/metrics. |
| **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** | Reverse proxy / `ONZOKU_TRUSTED_PROXIES`, SSE hardening, `/healthz`/`/readyz`/`/metrics`, FFmpeg/HLS cache clearing, webhook SSRF, Library Health Audit, permissions, federation, and hot SQLite backups. |

---

## Quick Links

- **Onzoku Repository:** [Pulsar-DT/onzoku](https://github.com/Pulsar-DT/onzoku)
- **Releases & Changelog:** [GitHub Releases](https://github.com/Pulsar-DT/onzoku/releases) · [CHANGELOG.md](https://github.com/Pulsar-DT/onzoku/blob/main/CHANGELOG.md)
- **Companion Client:** [Kikite](https://github.com/Pulsar-DT/kikite) · [Kikite Wiki](https://github.com/Pulsar-DT/kikite/wiki)
- **Ecosystem Integrations:** [Kikite Integrations](https://github.com/Pulsar-DT/kikite-integrations)
