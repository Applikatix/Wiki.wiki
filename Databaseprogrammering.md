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
## Normalisering
Som eksempel har vi her en unormaliseret tabel.
| BrugerID | Navn | Email | Telefonnr. | Postnr. | By |
|-|-|-|-|-|-|
| 1 | Lars Larsen | lars@mail.dk | 32487010 | 2900 | Hellerup |
| 2 | Jens Jensen | jens@mail.dk | 73532236, 49235797 | 4000 | Roskilde |
| 3 | Hans Hansen | hans@mail.dk | 47213236 | 4000 | Roskilde |

### 1NF
Et felt kan kun have en værdi.

| BrugerID | Navn | Email | Postnr. | By |
|-|-|-|-|-|
| 1 | Lars Larsen | lars@mail.dk | 2900 | Hellerup |
| 2 | Jens Jensen | jens@mail.dk | 4000 | Roskilde |
| 3 | Hans Hansen | hans@mail.dk | 4000 | Roskilde |

| Telefonnr. | _BrugerID_ |
|-|-|
| 32487010 | _1_ |
| 73532236 | _2_ |
| 49235797 | _2_ |
| 47213236 | _3_ |

### 3NF
Hver kolonne er afhængige af primærnøglen.

| Postnr. | By |
|-|-|
| 2900 | Hellerup |
| 4000 | Roskilde |

| BrugerID | Navn | Email | _Postnr._ |
|-|-|-|-|
| 1 | Lars Larsen | lars@mail.dk | _2900_ |
| 2 | Jens Jensen | jens@mail.dk | _4000_ |
| 3 | Hans Hansen | hans@mail.dk | _4000_ |

| Telefonnr. | _BrugerID_ |
|-|-|
| 32487010 | _1_ |
| 73532236 | _2_ |
| 49235797 | _2_ |
| 47213236 | _3_ |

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

# Eksempler

```sql
CREATE DATABASE chatprogramDB;
GO
USE chatprogramDB;
GO

CREATE TABLE User (
    ID int IDENTITY(1,1) PRIMARY KEY,
    Username nvarchar(100) UNIQUE NOT NULL,
    Password nvarchar(100) UNIQUE NOT NULL,
    Email nvarchar(100) UNIQUE NOT NULL,
);

CREATE TABLE City (
    Postnr char(4) PRIMARY KEY,
    Name nvarchar(100),
);

CREATE TABLE Profile (
    ID int FOREIGN KEY REFERENCES User(ID) PRIMARY KEY,
    Firstname nvarchar(100),
    Lastname nvarchar(100),
    Birthday date,
    Gender bit,
    Postnr char(4) FOREIGN KEY REFERENCES City(Postnr),
);

CREATE TABLE Contact (
    Sender int FOREIGN KEY REFERENCES User(ID),
    Reciever int FOREIGN KEY REFERENCES User(ID),
    CONSTRAINT PK_Contact PRIMARY KEY (Sender, Reciever),
);

CREATE TABLE Message (
    ID int IDENTITY(1,1) PRIMARY KEY,
    Sender int,
    Reciever int,
    EditID int FOREIGN KEY REFERENCES Message(ID),
    [Time] datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
    [Text] nvarchar(500),
    CONSTRAINT FK_Message FOREIGN KEY (Sender, Reciever) REFERENCES Contact(Sender, Reciever),
);

CREATE INDEX idx_msg ON Message (Sender, Reciever, Time);
```

# Reference
## Syntax
* Generelt
  * `GO`
* Database
  * `CREATE DATABASE [database]`
  * `USE [database]`
  * `DROP DATABASE [database]`
* Tabel
  * `CREATE TABLE [tabel] ([kolonne] datatype constraint*, ...)`
  * `ALTER TABLE [tabel] ADD [kolonne] datatype constraint*`
  * `ALTER TABLE [tabel] DROP [kolonne]`
  * `ALTER TABLE [tabel] RENAME COLUMN [kolonne] TO [kolonne]`
  * `ALTER TABLE [tabel] ALTER COLUMN [kolonne] datatype constraint*`
  * `DROP TABLE [tabel]`
  * Constraint
    * `[kolonne] datatype NOT NULL`
    * `[kolonne] datatype UNIQUE`
    * `[kolonne] datatype PRIMARY KEY`
    * `[kolonne] datatype FOREIGN KEY REFERENCES [tabel]([kolonne])`
    * `[kolonne] datatype CHECK ([betingelse])`
    * `[kolonne] datatype DEFAULT værdi`
    * `[kolonne] datatype IDENTITY(int,int)`
    * `CONSTRAINT [constraint] UNIQUE ([kolonne], ...)`
    * `CONSTRAINT [constraint] PRIMARY KEY ([kolonne], ...)`
    * `CONSTRAINT [constraint] FOREIGN KEY ([kolonne], ...) REFERENCES [tabel]([kolonne], ...)`
    * `CONSTRAINT [constraint] CHECK ([betingelse])`
* Værdier
  * `INSERT INTO [tabel] ([kolonne], ...) VALUES (værdi, ...), ...`
  * `UPDATE [tabel] SET [kolonne] = værdi, ... WHERE [betingelse]`
  * `DELETE FROM [tabel] WHERE [betingelse]`
  * `SELECT [kolonne], ... FROM [tabel]`
  * `SELECT * FROM [tabel]`
  * `SELECT DISTINCT [kolonne], ... FROM [tabel]`
  * `SELECT TOP int [kolonne], ... FROM [tabel]`