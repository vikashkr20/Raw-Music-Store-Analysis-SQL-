# 🎵 Music Store SQL Project

A PostgreSQL-based analysis of a digital music store's database (in the style of the classic *Chinook* dataset). The project includes the database schema, raw data, and a set of SQL queries answering business questions of increasing difficulty — from simple lookups to advanced window-function analytics.

## Project Overview

This project simulates a digital music store (think iTunes-style storefront) with employees, customers, invoices, tracks, albums, artists, genres, and playlists. The goal is to answer real-world business questions using SQL — such as identifying top customers, best-selling artists, and the most popular genre per country.

## Repository Contents

| File | Description |
|---|---|
| `Music_Store_database.sql` | Full database dump (schema + data) — the primary file to restore into PostgreSQL |
| `Music_Store-_Create_Tables_Query.txt` | `CREATE TABLE` statements defining the schema |
| `Music_Store_Query.sql` | All analysis queries, organized by difficulty (Easy / Moderate / Advanced) |
| `SQL_Music_Questions2.docx` | The original question set with accompanying answer queries |
| `schema_diagram.png` | Entity-relationship diagram (snake_case column names) |
| `MusicDatabaseSchema.png` | Entity-relationship diagram (CamelCase column names, alternate schema view) |
| `employee.csv` | Employee records |
| `customer.csv` | Customer records |
| `invoice.csv` | Invoice (order) headers |
| `invoice_line.csv` | Line items per invoice |
| `track.csv` | Track catalog |
| `album.csv` | Album catalog |
| `artist.csv` | Artist catalog |
| `genre.csv` | Music genres |
| `media_type.csv` | Media/file types |
| `playlist.csv` | Playlists |
| `playlist_track.csv` | Playlist-to-track mapping (junction table) |

## Database Schema

The database consists of 11 tables modeling a typical music retail business:

- **employee** — staff, with a self-referencing `reports_to` hierarchy
- **customer** — customers, each optionally assigned a `support_rep_id` (employee)
- **invoice** / **invoice_line** — orders and their line items
- **track** — individual songs, linked to `album`, `genre`, and `media_type`
- **album** — linked to `artist`
- **artist**, **genre**, **media_type** — lookup/reference tables
- **playlist** / **playlist_track** — playlists and their track membership (many-to-many)

See `schema_diagram.png` for the full entity-relationship diagram.

```
artist ─< album ─< track >─ genre
                     │  \
                     │   >─ media_type
                     │
              playlist_track >─ playlist
                     │
              invoice_line >─ invoice ─< customer >─ employee (support rep)
                                                          │
                                                    (self-referencing: reports_to)
```

## Setup

1. Install PostgreSQL (or use any Postgres-compatible service).
2. Create a new database:
   ```sql
   CREATE DATABASE music_store;
   ```
3. Restore the dump:
   ```bash
   psql -d music_store -f Music_Store_database.sql
   ```
   This creates all tables and loads the data. (Alternatively, run `Music_Store-_Create_Tables_Query.txt` to build empty tables, then import each `.csv` file individually with `\copy`.)
4. Run the analysis queries:
   ```bash
   psql -d music_store -f Music_Store_Query.sql
   ```

## Questions Answered

### Question Set 1 — Easy
1. Who is the senior most employee based on job title?
2. Which countries have the most invoices?
3. What are the top 3 values of total invoice?
4. Which city generated the highest total revenue (best city for a promotional festival)?
5. Who is the best customer (highest total spend)?

### Question Set 2 — Moderate
1. List the email, first name, last name, and genre of all Rock Music listeners, ordered alphabetically by email.
2. Which 10 artists have written the most Rock tracks?
3. Which tracks are longer than the average track length, ordered longest-first?

### Question Set 3 — Advanced
1. How much has each customer spent on the best-selling artist? (customer name, artist name, amount spent)
2. What is the most popular genre in each country (ties included)?
3. Who is the top-spending customer in each country (ties included)?

Each advanced question is solved two ways where applicable — using a standard CTE and using a recursive CTE / window-function approach — to illustrate multiple SQL techniques for the same result.

## Techniques Used

- Joins across multiple related tables (`JOIN`)
- Aggregations (`SUM`, `COUNT`, `AVG`)
- Subqueries and Common Table Expressions (`WITH`)
- Window functions (`ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`)
- Recursive CTEs
- Grouping, filtering, and ranking (`GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`)

## Notes

- Some column names differ slightly between the schema files (e.g., `miliseconds` vs. `milliseconds`, `invoiceline` vs. `invoice_line`) — check the specific table definition in `Music_Store-_Create_Tables_Query.txt` before running a query against your restored database.
- Two schema diagrams are included because the dataset draws on two naming conventions (snake_case vs. CamelCase); `schema_diagram.png` matches the table/column names used in the SQL files above.

