# Målpinde
## H1
1. Eleven kan udarbejde et avanceret databasedesign, og anvende SQL syntaxen og ORM (Object Relational Mapping) til at opbygge databaser, suppleret af en tilhørende dokumentation.
2. Eleven kan anvende SELECT til at foretage forespørgsler op imod en tabel, herunder sortering, gruppering, filtrering, aggregering, funktioner.
3. Eleven kan anvende INSERT, UPDATE, DELETE til at foretage manipulationer af en tabel.
4. Eleven kan oprette, redigere og slette tabeller samt dokumentere vha. E/R-diagram.
5. Eleven kan anvende relationstyperne 1:mange, mange:mange og 1:1 med tilhørende nøgler.
6. Eleven kan implementere konsistenskrav, reference integritet, relationer og forskellige constraints.
7. Eleven kan anvende JOIN og SUBQUERIES til at foretage forespørgsler fra flere tabeller.
8. Eleven kan oprette og slette en database.
9. Eleven kan oprette Views og begrunde sikkerhedsaspektet.
## H2
10. Eleven kan anvende avancerede SQL-kommandoer som parametre, kontrolstrukturer, rettighedsstyring o.l.
11. Eleven kan redegøre for baggrunden for konsistenskrav, referenceintegritet, relationer og forskellige constraints. r
12. Eleven kan oprette, redigere og slette Stored Procedures med et administrations- og databehandlingsformål.
13. Eleven kan oprette og administrere Triggers med henblik på at holde databasen konsistent.
14. Eleven kan træffe korrekte forholdsregler til at imødegå SQL Injection.
15. Eleven kan oprette og administrere indexes så der opnås optimal performance.
16. Eleven kan udføre performance-måling på en stor database.
17. Eleven kan normalisere en database.

# Design
# T-SQL

## Database

```sql
CREATE DATABASE testDB;
GO
USE testDB;
GO
```

```sql
DROP DATABASE testDB;
```

# Reference
## Structure
* Server
  * Database
    * Tabel (Relation)
      * Kolonne (Attribut)
      * Constraint
      * Index
      * Række (Record)
        * Celle (Feldt)
    * View
    * Stored Procedure

## Syntax
### Database
* `CREATE DATABASE [database]`
* `DROP DATABASE [database]`
* `USE [database]`
* `GO`
### Tabel
* `CREATE TABLE [tabel] ([kolonne] datatype, ...)`
* `DROP TABLE [tabel]`
### Kolonne
* `ALTER TABLE [tabel] ..`
  * `ADD [kolonne] datatype`
  * `DROP [kolonne]`
  * `RENAME COLUMN [kolonne] TO [kolonne]`
  * `ALTER COLUMN [kolonne] datatype`
### Constraint
* `.. [kolonne] datatype ..`
  * `NOT NULL`
  * `UNIQUE`
  * `PRIMARY KEY`
  * `FOREIGN KEY REFERENCES [tabel]([kolonne], ...)`
  * `CHECK ([betingelse])`
  * `DEFAULT værdi`
  * `IDENTITY(int,int)`
* `CONSTRAINT [constraint] ..`
  * `PRIMARY KEY ([kolonne], ...)`
  * `FOREIGN KEY ([kolonne], ...) REFERENCES [tabel]([kolonne], ...)`
  * `UNIQUE ([kolonne], ...)`
  * `CHECK (betingelse)`
* `ALTER TABLE [tabel] ..`
  * `ADD CONSTRAINT [constraint] ..`
  * `ADD ..`
    * `PRIMARY KEY ([kolonne])`
    * `FOREIGN KEY ([kolonne]) REFERENCES [tabel]([kolonne])`
    * `UNIQUE ([kolonne])`
    * `CHECK (betingelse)`
  * `DROP [constraint]`
### Række
* `INSERT INTO [tabel] ([kolonne], ...) VALUES (værdi, ...), ...`
* `DELETE FROM [tabel] WHERE betingelse`
* `UPDATE [tabel] SET [kolonne] = værdi, ... WHERE betingelse`
### Select
* `SELECT [kolonne], ... FROM [tabel] ..`
* `SELECT * FROM [tabel] ..`

* `SELECT ..`
* `SELECT DISTINCT ..`
* `SELECT TOP int ..`
* `SELECT TOP int PERCENT ..`

* `WHERE betingelse`
* `[[INNER|LEFT|RIGHT|FULL]] JOIN [tabel] ON [tabel].[kolonne] = [tabel].[kolonne]`
* `ORDER BY [kolonne] [[ASC|DESC]], ...`