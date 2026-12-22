# Studentworkshop: PostgreSQL Installation, DDL och DML-repetition

Detta workshopdokument är utformat för studenterna under kursvecka 4 (Torsdag 7 januari). Det täcker installation och uppsättning av PostgreSQL, DML-repetition från jullovet samt grunder i DDL (Data Definition Language).

---

## 1. Syfte och Övningsmål

Syftet med denna workshop är att etablera en fungerande lokal PostgreSQL-databasmiljö, repetera DML-satser för datamanipulering samt lära sig bygga egna relaterade databastabeller från grunden med DDL.

Efter genomförd workshop ska du kunna:
- Installera, starta och ansluta till en lokal PostgreSQL-instans.
- Använda ett databasverktyg (pgAdmin 4, psql CLI eller DBeaver) för att exekvera SQL-frågor.
- Repetera och tillämpa centrala DML-satser: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`, `ORDER BY` och `JOIN`.
- Skriva och exekvera DDL-satser: `CREATE TABLE`, `DROP TABLE`, `ALTER TABLE`.
- Tillämpa nyckelrestriktioner: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE` och `DEFAULT`.

---

## 2. Installations- och Konfigurationsguide

Välj ett av följande två alternativ för att sätta upp din PostgreSQL-miljö.

### Alternativ A: Lokal Installation (Windows / macOS / Linux)

1. Ladda ner PostgreSQL-installeraren från den officiella hemsidan: [https://www.postgresql.org/download/](https://www.postgresql.org/download/)
2. Kör installeraren och välj standardkomponenter (PostgreSQL Server, pgAdmin 4, Command Line Tools).
3. Välj ett lösenord för databasens superuser (`postgres`). **Kom ihåg detta lösenord!** (Standardlösenord i kursövningar brukar sättas till `postgres` eller `secret`).
4. Behåll standardporten `5432`.
5. Starta verktyget **pgAdmin 4** eller öppna terminalen och kör:
   ```bash
   psql -U postgres
   ```

### Alternativ B: Docker Container (För utvecklare med Docker installerat)

Öppna din terminal och kör följande kommandorad för att starta PostgreSQL i en container:

```bash
docker run --name postgres-db -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres
```

Verifiera att containern snurrar med `docker ps` och anslut via pgAdmin eller DBeaver mot `localhost:5432` med användare `postgres` och lösenord `postgres`.

---

## 3. Pass 1: DML-repetition (Data Manipulation Language)

### Förberedelse: Skapa övningsdatabas och ladda startdata

1. Öppna Query Tool i pgAdmin eller din terminal.
2. Skapa en ny databas för övningen:
   ```sql
   CREATE DATABASE workshop_db;
   ```
3. Anslut till `workshop_db` och klistra in följande startskript för att skapa och fylla tabellerna:

```sql
DROP TABLE IF EXISTS loans;
DROP TABLE IF EXISTS books;
DROP TABLE IF EXISTS members;

CREATE TABLE members (
    member_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    joined_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    author VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    published_year INT
);

INSERT INTO members (first_name, last_name, email, joined_date) VALUES
('Amina', 'Al-Mansoor', 'amina@example.com', '2025-09-01'),
('Erik', 'Svensson', 'erik@example.com', '2025-10-15'),
('Klara', 'Lindberg', 'klara@example.com', '2025-11-01');

INSERT INTO books (title, author, category, published_year) VALUES
('Clean Code', 'Robert C. Martin', 'Programmering', 2008),
('Effective Java', 'Joshua Bloch', 'Programmering', 2018),
('Designing Data-Intensive Applications', 'Martin Kleppmann', 'Databaser', 2017),
('The Hobbit', 'J.R.R. Tolkien', 'Skönlitteratur', 1937);
```

### Övningsuppgifter DML

Skriv SQL-frågor i Query Tool för att lösa följande uppgifter:

1. **Sökning och filtrering**: Hämta alla böcker inom kategorin 'Programmering' som är publicerade efter år 2010.
2. **Sortering**: Lista alla medlemmar sorterade efter efternamn i stigande ordning (A-Ö).
3. **Uppdatering (`UPDATE`)**: Byt e-postadress för medlemmen 'Erik Svensson' till `erik.svensson@newdomain.com`.
4. **Inläggning (`INSERT`)**: Lägg till en ny bok: "Java Concurrency in Practice" av "Brian Goetz", kategori "Programmering", år 2006.
5. **Radering (`DELETE`)**: Radera boken med titeln "The Hobbit" från databasen.

---

## 4. Pass 2: DDL (Data Definition Language)

### Teoretisk bakgrund

DDL används för att definiera och ändra databasens struktur. De tre viktigaste kommandona är:
- `CREATE TABLE`: Skapar en ny tabell med specifika kolumner och datatyper.
- `ALTER TABLE`: Ändrar en existerande tabell (lägger till/tar bort kolumner eller restriktioner).
- `DROP TABLE`: Tar bort en tabell helt och hållet från databasen.

Vanliga datatyper i PostgreSQL:
- `INT` / `INTEGER`: Heltal.
- `SERIAL`: Automatiskt inkrementerande heltal (lämpligt för primärnycklar).
- `VARCHAR(n)`: Textsträng med maxlängd `n`.
- `BOOLEAN`: `TRUE` eller `FALSE`.
- `DATE` / `TIMESTAMP`: Datum och tidsstämplar.

### Övningsuppgift DDL: Bygg ett lånesystem från grunden

Du ska skriva ett helt nytt DDL-skript för att modellera två relaterade tabeller: `categories` och `inventory_items`.

#### Kravspecifikation DDL:

1. **Skapa tabellen `categories`**:
   - `category_id`: Automatiskt inkrementerande primärnyckel (`SERIAL PRIMARY KEY`).
   - `category_name`: Textsträng max 50 tecken, får inte vara tom (`NOT NULL`), måste vara unik (`UNIQUE`).

2. **Skapa tabellen `inventory_items`**:
   - `item_id`: Automatiskt inkrementerande primärnyckel (`SERIAL PRIMARY KEY`).
   - `item_name`: Textsträng max 100 tecken, får inte vara tom (`NOT NULL`).
   - `serial_number`: Textsträng max 50 tecken, unik (`UNIQUE`).
   - `is_available`: Boolskt värde, standardvärde `TRUE` (`DEFAULT TRUE`).
   - `category_id`: Heltal som refererar till `category_id` i tabellen `categories` som en främmande nyckel (`FOREIGN KEY`).

3. **Ändra tabellen med `ALTER TABLE`**:
   - Lägg till en ny kolumn `purchase_date` av typen `DATE` i tabellen `inventory_items`.

4. **Testa din DDL-kod**:
   - Exekvera skriptet.
   - Sätt in minst två kategorier i `categories`.
   - Sätt in minst tre artiklar i `inventory_items` som kopplar till kategorierna via deras `category_id`.

---

## 5. Inlämning och Egenkontroll

Verifiera din miljö och dina SQL-kunskaper:
- PostgreSQL snurrar och du kan ansluta utan felmeddelanden.
- Du kan förklara skillnaden mellan DML (`SELECT`, `INSERT`, `UPDATE`) och DDL (`CREATE`, `ALTER`, `DROP`).
- Du kan förklara varför `PRIMARY KEY` och `FOREIGN KEY` är avgörande för dataintegritet.
- DDL-skriptet för `inventory_items` körs utan fel.
