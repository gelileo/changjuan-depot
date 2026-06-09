# changjuan-depot

Hosted catalog and single-file book bundles for the **changjuan** project
(<https://github.com/gelileo/changjuan>). Consumed by **changjuan-reader** (B2).

---

## What is this?

`changjuan-depot` is a public GitHub repository that acts as a static file server.
Each book is published as a single self-contained `.sqlite` file that a reader app
can download once and query locally.  The root `catalog.json` index lets the reader
discover available books and verify integrity before download.

---

## catalog.json contract

```json
{
  "catalog_schema": 1,
  "generated_at": "<ISO-8601 UTC timestamp>",
  "source": {
    "name": "changjuan depot",
    "baseUrl": "https://raw.githubusercontent.com/gelileo/changjuan-depot/main/"
  },
  "books": [
    {
      "book_id":       "dzl",
      "slug":          "dongzhoulieguozhi",
      "title":         "东周列国志",
      "author":        "冯梦龙 / 蔡元放",
      "edition":       "明刊本",
      "cover":         null,
      "language":      "zh-CN",
      "capabilities":  ["cast", "timeline", "states"],
      "schema_version": 6,
      "counts":        { "persons": 1234, "events": 5678 },
      "version":       "2026-06-v8",
      "bundle": {
        "path":   "books/dzl/dzl-2026-06-v8.sqlite",
        "bytes":  16777216,
        "sha256": "64-hex-digest"
      }
    }
  ]
}
```

### Field notes

| Field | Description |
|---|---|
| `catalog_schema` | Always `1` for this generation. Bump if the shape changes. |
| `source.baseUrl` | Prepend to `bundle.path` to get the raw download URL. |
| `bundle.path` | Relative path within this repo; absolute URL = `baseUrl + path`. |
| `bundle.bytes` | File size in bytes (after copying; used by the reader's progress bar). |
| `bundle.sha256` | Hex SHA-256 of the `.sqlite` file; verify after download. |
| `schema_version` | SQLite schema version inside the bundle (6 = includes `chapter_texts`). |
| `version` | Opaque version label matching the changjuan export label (e.g. `2026-06-v8`). |

---

## Bundle format

Each `.sqlite` bundle is a self-contained export of one book's knowledge graph plus
full chapter prose. It includes:

- The canonical knowledge-graph tables (`persons`, `events`, `event_participants`,
  `states`, `places`, `person_relations`, …) plus the export-enrichment tables
  (`citations`, `deed_importance`, `events`/`persons` prominence columns,
  `events.narrative_seq`).
- `chapter_texts(chapter INTEGER PRIMARY KEY, markdown TEXT)` — full chapter prose
  folded in by `pipeline.export_enrich.build_chapter_texts` at export time so the
  downloaded file is standalone. The bundled reader uses a separate `texts/` payload;
  this table is for the downloaded-book path only.

**There is no `manifest` table in the bundle.** Book metadata
(`schema_version`, `version`, `counts`, `capabilities`, title/author/…) lives in the
catalog entry, not inside the `.sqlite` — the catalog entry *is* the manifest, so a
reader can register a book from `catalog.json` alone and treat the `.sqlite` purely as
queryable data.

---

## baseUrl

```
https://raw.githubusercontent.com/gelileo/changjuan-depot/main/
```

Full bundle URL example:

```
https://raw.githubusercontent.com/gelileo/changjuan-depot/main/books/dzl/dzl-2026-06-v8.sqlite
```

---

## How to publish a new version

From the `changjuan` factory repo (on `feat/depot-b1` or `main`):

```bash
# 1. Run the export (in the changjuan repo)
uv run changjuan export 2026-06-vN

# 2. Publish into this depot
uv run changjuan publish-depot --depot ../changjuan-depot --version 2026-06-vN

# 3. Commit and push (in this depot repo)
cd ../changjuan-depot
git add catalog.json books/
git commit -m "publish: dzl 2026-06-vN (schema_version 6)"
git push
```

Bundle files are committed directly (git history grows with each version; acceptable
for a small number of books — each bundle is ~16 MB).

---

## Directory layout

```
changjuan-depot/
├── catalog.json           # machine-readable index of all books
├── README.md              # this file
└── books/
    └── dzl/
        └── dzl-2026-06-v8.sqlite   # single-file bundle, schema_version 6
```
