# Database Schema Design
**Project**: Emanuel Vogt Digital Archive
**Technology**: SQLite (initially), upgradeable to PostgreSQL.

## 1. Overview
The database serves as the single source of truth for the archive website. It links **Works** (abstract musical compositions) to **Files** (concrete digital assets like PDFs).

## 2. Table Definitions

### `works`
Represents a musical composition.
| Field | Type | Description |
|-------|------|-------------|
| `id` | INTEGER PK | Auto-incrementing ID |
| `work_number` | TEXT | The catalog number (e.g., "1", "14a", "1975"). Unique index. |
| `title` | TEXT | Main title of the work (e.g., "Psalm 23"). |
| `sort_title` | TEXT | Title for sorting (e.g., "Psalm 023"). |
| `composer` | TEXT | Default "Emanuel Vogt". |
| `year` | INTEGER | Year of composition. |
| `genre` | TEXT | e.g., "Psalm", "Choral", "Organ". |
| `instrumentation` | TEXT | e.g., "SATB", "Orgel". |
| `notes` | TEXT | Any additional metadata. |
| `created_at` | DATETIME | Record creation timestamp. |
| `has_musicxml` | INTEGER | 1 if a MusicXML file exists for the work. |
| `comment` | TEXT | Free-text note edited in the WP plugin, shown in the work dialog (Phase 12). |
| `transcription_attachment_id` | INTEGER | WP media-library ID of the transcribed PDF ("Neusatz"); site-specific (Phase 12). |
| `audio_attachment_id` | INTEGER | WP media-library ID of the recording ("Aufnahme"); site-specific (Phase 12). |
| `updated_at` | TEXT | Set by the plugin on every change (UTC). No default: SQLite forbids non-constant defaults in ALTER TABLE (Phase 12). |
| `transcription2_attachment_id` | INTEGER | Second transcribed PDF, same rules as the first (plugin schema 2). |
| `audio2_attachment_id` | INTEGER | Second recording, same rules as the first (plugin schema 2). |
| `audio_on_home` | INTEGER NOT NULL DEFAULT 1 | 1 = recording 1 is listed in the homepage "Aufnahmen" section; 0 = only in the work dialog (plugin schema 3). |
| `audio2_on_home` | INTEGER NOT NULL DEFAULT 1 | Same for recording 2 (plugin schema 3). |

### `files`
Represents a digital file in the archive.
| Field | Type | Description |
|-------|------|-------------|
| `id` | INTEGER PK | Auto-incrementing ID |
| `work_id` | INTEGER FK | References `works(id)`. |
| `filename` | TEXT | e.g., "14a - Hör, hör.pdf". |
| `filepath` | TEXT | Relative path (e.g., "files/Werke.../14a.pdf"). |
| `file_type` | TEXT | "pdf", "jpg", "mxl". |
| `size_bytes` | INTEGER | File size. |
| `page_count` | INTEGER | Number of pages (if PDF). |
| `width` | INTEGER | Width in pixels/points. |
| `height` | INTEGER | Height in pixels/points. |
| `dpi` | INTEGER | Estimated DPI. |
| `is_public` | BOOLEAN | Visibility toggle (default True). Set to 0 by the plugin's "ausblenden" tick box: the scan is left out of the website's work dialog, but the file stays reachable by direct URL. |

### `collections` (Optional for later)
Groupings like "Christmas Oratorio" or "Juvenilia".
| Field | Type | Description |
|-------|------|-------------|
| `id` | INTEGER PK | |
| `name` | TEXT | |
| `description` | TEXT | |

### `collection_items`
Join table.
| Field | Type | Description |
|-------|------|-------------|
| `collection_id` | INTEGER FK | |
| `work_id` | INTEGER FK | |

## 3. Indexes
-   `works.work_number`: Unique, indexed for fast lookup.
-   `works.title`: Indexed for search.
-   `files.work_id`: Indexed for joins.

## 4. Implementation Plan
1.  **Init Script**: Python script to create the SQLite DB.
2.  **Import Script**: Python script to read `file_inventory.csv` and populate `works` and `files`.
    -   Logic: Extract `work_number` from CSV. Create `Work` if not exists. Add `File`.
3.  **Validation**: Check for orphan files or works with no files.
