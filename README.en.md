# Public Art Museum Open Data Collection DB (PostgreSQL)

Submission for the Codyssey "Relational Database Design & SQL Writing" mission.

This is the result of designing, loading, and querying **using only local PostgreSQL + SQL**, with no backend framework.
The domain is not "book rental" — instead, it brings in and normalizes public-domain artwork data (`data/art.db`, CC0) that I had already collected from the **The Met / Art Institute of Chicago / Cleveland Museum of Art**
open APIs in my earlier [AITOOLLEARN-7-1](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1) project (a public-domain masterpiece-finding chatbot).

## 1. Table Structure

| Table | Role | PK |
|---|---|---|
| `artists` | Artist information (name/nationality/biography) | `artist_id` |
| `departments` | Exhibition departments of the holding institutions (met/aic/cma) | `department_id` |
| `classifications` | Artwork classifications (12 types: painting/print/photograph/sculpture, etc.) | `classification_id` |
| `artworks` | The artwork entities themselves, referencing artist/department/classification as FKs | `artwork_id` |
| `curation_logs` | Curator work history for an artwork (registration review/re-appraisal/delisting, etc.) | `log_id` |

### Relationships (FK, 1:N)
- `artworks.artist_id` → `artists.artist_id` (1 artist : many artworks)
- `artworks.department_id` → `departments.department_id` (1 department : many artworks)
- `artworks.classification_id` → `classifications.classification_id` (1 classification : many artworks)
- `curation_logs.artwork_id` → `artworks.artwork_id` (1 artwork : many curation log entries)

### ERD
![ERD](docs/erd.png)

## 2. Data Source

- The actual collection scripts: `AITOOLLEARN-7-1/scripts/collect_met.py`, `collect_aic.py`, `collect_cma.py`
- Original DB: `AITOOLLEARN-7-1/data/art.db` (about 78,000 public-domain works from the MET/AIC/CMA)
- From this, 58 real artists and 92 artworks were selected and normalized (`sql/02_data.sql`) so that the 12 classification
  types (painting/print/photograph/sculpture/ceramics/jade carving/lacquerware/textile/book/metalwork/watercolor) are evenly represented.
- The 15 `curation_logs` (curator work history) records are educational sample data modeled on real museum operations.

## 3. File Composition

```
sql/01_schema.sql     -- 스키마 생성 (테이블 5개 + 인덱스 3개)
sql/02_data.sql       -- 샘플 데이터 INSERT (artists 58 / departments 10 / classifications 12 / artworks 92 / curation_logs 15)
sql/03_queries.sql    -- 쿼리 15개 (기본조회4 · 조인4 · 집계3 · 서브쿼리1 · 수정·삭제2 · 인덱스1)
results/query_results.txt  -- 위 15개 쿼리의 실제 실행 결과(텍스트 캡처)
```

## 4. How to Reproduce Locally

```bash
brew install postgresql@16
createdb public_art_db
psql -d public_art_db -f sql/01_schema.sql
psql -d public_art_db -f sql/02_data.sql
psql -d public_art_db -f sql/03_queries.sql
```

## 5. In-Depth Verification Questions and Execution Proof (`extra/`)

Four key questions related to database design and integrity were verified with actual PostgreSQL queries, with execution captures recorded.

| No. | Question Topic | Key Content and Verification Result | Execution Screenshot |
| :---: | :--- | :--- | :---: |
| **Q1** | **INNER JOIN vs LEFT JOIN** | Proves, by comparing actual execution results, that artworks with no review record (e.g. #1-3) are completely dropped under INNER JOIN, while LEFT JOIN preserves them all with NULL | ![Q1](extra/01_inner_vs_left_join.png) |
| **Q2** | **Composite UNIQUE constraint behavior** | Proves that with `UNIQUE (source_code, name)`, two different museums ('aic' and 'met') can both register a department named 'European Paintings', but a duplicate registration within the same museum ('met') is immediately blocked with an error | ![Q2](extra/02_unique_constraint_behavior.png) |
| **Q3** | **REFERENCES = Foreign Key** | Officially demonstrates, via an `information_schema` query, that the `REFERENCES` syntax in the SQL standard maps to a formal `FOREIGN KEY` constraint in the catalog | ![Q3](extra/03_references_is_foreign_key.png) |
| **Q4** | **1:N relationships & referential-integrity blocking** | Proves that 4 such 1:N relationships exist (e.g. `artists:artworks`), and that inserting an ID (`99999`) not present in the parent table is blocked by a foreign key constraint violation error, preventing data corruption | ![Q4](extra/04_fk_1_to_n_and_integrity_check.png) |
