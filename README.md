# Celestial Universe Relational Database

A fully normalized PostgreSQL database modeling a celestial universe, featuring interconnected structures for galaxy types, galaxies, stars, planets, and moons. This project was developed as part of the **freeCodeCamp Relational Database Certification** to demonstrate proficiency in SQL, relational database design, and data normalization principles.

## Key Features & Architecture

- **5 Core Tables:** Built with a strict hierarchical relationship: `galaxy_types` ➔ `galaxy` ➔ `star` ➔ `planet` ➔ `moon`.
- **Data Normalization:** Implemented a separate lookup table for galaxy morphological classifications (`galaxy_types`) to eliminate data redundancy and enforce data integrity.
- **Strict Data Integrity:** Enforced using primary keys (`SERIAL PRIMARY KEY`), foreign keys (`REFERENCES`), unique constraints (`UNIQUE`), and mandatory fields (`NOT NULL`).
- **High-Precision Metrics:** Uses `NUMERIC(30,6)` data types to store astronomical distances and variables without floating-point rounding errors or data truncation.

##  Entity-Relationship Diagram (ERD)

The database follows a clean one-to-many (`1:N`) downward hierarchy:


[galaxy_types]
│ (galaxy_type_id)
▼
[galaxy]
│ (galaxy_id)
▼
[star]
│ (star_id)
▼
[planet]
│ (planet_id)
▼
[moon]


## Tech Stack & Tools

- **Database Engine:** PostgreSQL
- **Environment:** GitHub Codespaces / Linux Bash
- **Scripting:** SQL (DDL for schema creation, DML for data population and relational updates)

## Sample Query

The architecture allows for complex relational analysis across the entire celestial chain. For example, joining all tables to trace a moon back to its specific galaxy type:

```sql
SELECT 
    gt.name AS galaxy_type,
    g.name AS galaxy, 
    s.name AS star, 
    p.name AS planet, 
    m.name AS moon
FROM moon m
INNER JOIN planet p ON m.planet_id = p.planet_id
INNER JOIN star s ON p.star_id = s.star_id
INNER JOIN galaxy g ON s.galaxy_id = g.galaxy_id
INNER JOIN galaxy_type gt ON g.galaxy_type_id = gt.galaxy_type_id
ORDER BY g.galaxy_id, s.star_id, p.planet_id;
```


## **How to Rebuild the Database**

If you want to replicate this database locally, clone the repository and restore the dump file using PostgreSQL:

On Bash:
# Clone the repository
git clone https://github.com/danielopezpiepoli/freecodecamp-universe-database-daniel_lopez_piepoli.git

# Restore the schema and data into a local Postgres instance
psql -U postgres -d your_local_database_name < universe.sql
