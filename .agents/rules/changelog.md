# Auto-Update Change Log Rule

Whenever you modify API specifications, endpoints, webhook payloads, schemas, or documentation in `docs.html`, `docs/`, or `openapi.yaml`:

1. **Update `docs.html` Change Log (`#sec-changelog`):**
   - Prepend a new `<article class="api-card">` entry at the top of `#sec-changelog` (moving `id="changelog"` to the newest entry) with today's date (`YYYY-MM-DD`), a category badge (`Docs`, `Schema`, `Webhooks`, `Breaking / Sync`, or `Feature`), and concise Thai bullet points describing **what changed** (and **from X → to Y** for breaking/type changes).
   - Update the sidebar link (`2026-XX-XX` + `LATEST` badge) and the mobile `<select>` option in `docs.html` to reflect the latest date.
2. **Sync `README.md`:**
   - Add a matching entry under `## 📝 ประวัติการเปลี่ยนแปลง (Change Log)` in `README.md`.
