# Historical STEM Figures — Database Project

A normalised SQLite database storing biographical information about 26 historical women in STEM, built as part of a university database systems assignment. Includes a booking/events system and 13 SQL queries covering data retrieval, updates, and inserts.

---

## Contents

```
├── historical_stem_database.sql   # Full database creation + insert script
└── README.md
```

---

## Database Structure

The database is designed to **Third Normal Form (3NF)**. Multi-valued attributes (research fields, employers) are separated into their own tables and linked via junction tables.

### Scientists

| Table | Description |
|---|---|
| `historical_figures` | One row per scientist — name, birth/death year, biography |
| `countries` | Country names (referenced by foreign key) |
| `fields` | Research fields e.g. Physics, Computing |
| `employers` | Organisations e.g. NASA, DuPont |
| `figure_fields` | Many-to-many: figures ↔ fields |
| `figure_employers` | Many-to-many: figures ↔ employers |
| `figure_collaborators` | Self-referencing: who worked with whom |

### Events / Booking

| Table | Description |
|---|---|
| `events` | Title, date, ticket required flag |
| `room_types` | Either `Lecture Room` or `Event Room` |
| `rooms` | Room name, capacity, type |
| `speakers` | Speaker name and affiliation |
| `event_speakers` | Junction: events ↔ speakers |
| `event_topics` | Junction: events ↔ historical figures |
| `event_rooms` | Junction: events ↔ rooms |
| `event_tickets` | Optional ticket pricing and seat tracking |

---

## Getting Started

You need SQLite installed. Most systems have it already — check with:

```bash
sqlite3 --version
```

If not, install it:

```bash
# macOS
brew install sqlite

# Ubuntu / Debian
sudo apt install sqlite3

# Windows — download from https://sqlite.org/download.html
```

### Run the script

```bash
sqlite3 stem.db < historical_stem_database.sql
```

That's it. The database is created, all tables are set up, and all data is inserted.

### Open an interactive session

```bash
sqlite3 stem.db
```

```sql
-- Try a query
SELECT full_name, birth_year FROM historical_figures ORDER BY birth_year;
```

Type `.quit` to exit.

---

## Example Queries

**Figures born in France**
```sql
SELECT hf.full_name, hf.birth_year, hf.death_year
FROM   historical_figures hf
JOIN   countries c ON hf.country_id = c.country_id
WHERE  c.country_name = 'France';
```

**Who contributed to Computing?**
```sql
SELECT hf.full_name
FROM   historical_figures hf
JOIN   figure_fields ff ON hf.figure_id = ff.figure_id
JOIN   fields f ON ff.field_id = f.field_id
WHERE  f.field_name = 'Computing';
```

**Who worked with Einstein?**
```sql
SELECT DISTINCT hf.full_name
FROM   historical_figures hf
WHERE  hf.biography LIKE '%Einstein%'
   OR  hf.figure_id IN (
         SELECT fc.figure_id
         FROM   figure_collaborators fc
         JOIN   historical_figures h2 ON fc.collaborator_id = h2.figure_id
         WHERE  h2.biography LIKE '%Einstein%'
       );
```

**Still alive?**
```sql
SELECT full_name, birth_year
FROM   historical_figures
WHERE  death_year IS NULL;
```

---

## Notes

- `death_year` is `NULL` for figures still living — not a placeholder like `0`
- Birth/death years are stored as integers to allow age calculations
- The script is safe to re-run — all tables are dropped and recreated at the top
- Tested with SQLite 3.x

---

## Figures Included

26 scientists spanning the 4th century AD to the present, from 12 countries:

Britain · Egypt · France · Germany · Iran · Italy · Japan · Poland · Russia · Serbia · Sweden · USA

---

## License

For educational use.

