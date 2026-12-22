# Studentworkshop: Enklaste möjliga Java-till-Databas-koppling (JDBC)

Detta workshopdokument är utformat för studenterna under kursvecka 5 (Torsdag 14 januari). Det täcker uppkopplingen från en ren Java-applikation till PostgreSQL med hjälp av JDBC (Java Database Connectivity), `PreparedStatement` samt säker resurshantering.

---

## 1. Syfte och Övningsmål

Syftet med denna workshop är att avdramatisera databaskopplingar i Java genom att bygga direkt mot lågnivå-API:et JDBC innan tunga ORM-ramverk som Spring Data JPA introduceras.

Efter genomförd workshop ska du kunna:
- Importera och konfigurera PostgreSQL JDBC-drivrutinen (`org.postgresql:postgresql`) i ditt Java-projekt.
- Upprätta en databasanslutning via `DriverManager.getConnection()`.
- Exekvera SQL-frågor och läsa ut resultat med `Statement` och `ResultSet`.
- Förstå risken med SQL Injections och förhindra dem genom att använda `PreparedStatement` med parametrar (`?`).
- Använda `try-with-resources` för automatisk stängning av databasresurser och förhindra minnesläckor.

---

## 2. Projektuppsättning och Beroenden

### Skapa ett nytt Java-projekt i din IDE (VS Code / IntelliJ)

Skapa ett standard Maven-projekt eller lägg till följande beroende i din `pom.xml`:

```xml
<dependencies>
    <!-- PostgreSQL JDBC Driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.2</version>
    </dependency>
</dependencies>
```

Om du kör ett fristående Java-projekt utan Maven behöver du ladda ner PostgreSQL JDBC JAR-filen och lägga till den i projektets Classpath.

---

## 3. Pass 1: Grundläggande JDBC – Koppling och Läsning

### Teoretisk genomgång

JDBC byggs kring fyra centrala klasser/gränssnitt i paketet `java.sql`:
1. `DriverManager`: Hanterar databasdrivrutiner och skapar anslutningar.
2. `Connection`: Representerar den aktiva sessionen mot databasen.
3. `Statement`: Skickar råa SQL-satser till databasen.
4. `ResultSet`: En pekares baserade tabellvy över sökresultatet från en `SELECT`-fråga.

### Anslutningssträng (Connection URL)

```java
String url = "jdbc:postgresql://localhost:5432/workshop_db";
String user = "postgres";
String password = "your_password";
```

### Övningsuppgift JDBC1: Läs ut böcker från databasen

1. Skapa en ny Java-fil `SimpleJdbcReader.java`.
2. Skriv en `main`-metod som kopplar upp sig mot databasen `workshop_db` (som du skapade i Workshop 1).
3. Exekvera frågan `SELECT book_id, title, author, published_year FROM books;`.
4. Stega igenom `ResultSet` med en `while(rs.next())`-loop och skriv ut boktitel och författare till konsolen.

#### Startkod för Pass 1:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class SimpleJdbcReader {
    public static void main(String[] args) {
        String url = "jdbc:postgresql://localhost:5432/workshop_db";
        String user = "postgres";
        String password = "postgres"; // Ändra till ditt lösenord

        String sql = "SELECT book_id, title, author FROM books";

        try (Connection conn = DriverManager.getConnection(url, user, password);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            System.out.println("--- BÖCKER I DATABASEN ---");
            while (rs.next()) {
                int id = rs.getInt("book_id");
                String title = rs.getString("title");
                String author = rs.getString("author");

                System.out.println("ID: " + id + " | " + title + " av " + author);
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 4. Pass 2: PreparedStatement, Säkerhet och CRUD

### Varför `PreparedStatement`?

När du bygger SQL-strängar genom konkatenering:
```java
// FARLIG KOD! Sårbar för SQL Injection!
String sql = "SELECT * FROM users WHERE email = '" + userInput + "'";
```
Om `userInput` innehåller `' OR '1'='1`, raderas säkerhetskontrollen helt.

Med `PreparedStatement` skickas frågemallen och parametrarna separat till databasen. Databasen kompilerar frågeplanen först, vilket gör SQL Injection omöjligt:

```java
// SÄKER KOD!
String sql = "SELECT * FROM users WHERE email = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, userInput);
```

### Övningsuppgift JDBC2: Bygg `BookRepositoryJdbc`

Skapa en klass `BookRepositoryJdbc.java` som kapslar in JDBC-logiken och erbjuder rena Java-metoder för CRUD.

#### Krav på klassen:

1. **`public void addBook(String title, String author, String category, int year)`**:
   - Använder `PreparedStatement` med `INSERT INTO books (title, author, category, published_year) VALUES (?, ?, ?, ?)`.
   - Sätter parametrarna säkert och exekverar med `executeUpdate()`.
2. **`public void findBooksByAuthor(String authorName)`**:
   - Använder `PreparedStatement` med `SELECT * FROM books WHERE author LIKE ?`.
   - Skriver ut alla träffar.

#### Testa din klass i `main`:

```java
public class MainApp {
    public static void main(String[] args) {
        BookRepositoryJdbc repo = new BookRepositoryJdbc();
        
        // Lägg till en ny bok
        repo.addBook("Domain-Driven Design", "Eric Evans", "Arkitektur", 2003);
        
        // Sök på författare
        repo.findBooksByAuthor("Eric Evans");
    }
}
```

---

## 5. Inlämning och Egenkontroll

Verifiera din Java-till-databas-koppling:
- Maven/Gradle laddar ner PostgreSQL JDBC-drivrutinen utan fel.
- Programmet kan ansluta och läsa rader från PostgreSQL.
- Alla databasresurser stängs automatiskt med `try-with-resources`.
- Alla parametriga SQL-frågor använder `PreparedStatement` för att förhindra SQL Injections.
