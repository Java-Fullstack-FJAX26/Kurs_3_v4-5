# Boilerroom kurs 3 - v.5 – Projektbeskrivning: Databasmodellering, ER-diagram & Normalisering (BorrowBook)

Detta dokument utgör specifikationen för **Boilerroom v.5**.

Syftet med denna sprint är att påbörja övergången från filbaserad och in-memory persistering till en strukturerad relationsdatabas i PostgreSQL. Sprinten är placerad direkt efter genomförandet av Workshop 2 (ER-diagram & Normalisering) och inför Workshop 3 (Java JDBC-koppling).

Vi fokuserar arbetet på två huvudområden:
1. **Infrastruktur för databas**: Etablera en funktionell SQL-databas samt rita ett heltäckande ER-diagram för hela systemets domänmodell.
2. **Databasmodellering & Normalisering**: Modellera databastabeller som matchar systemets befintliga databärande Java-klasser, normalisera strukturerna till 3NF/BCNF samt integrera alla entiteter i ER-diagrammet.

Arbetet definieras på **Story- och Feature-nivå**. Teamen ansvarar själva för att analysera sina befintliga Java-klasser (Records, DTO:er, Entiteter), identifiera vilka fält som behöver permanentas och bryta ned arbetet i enskilda tasks i sin egen Kanban-tavla.

---

## Del 1: Översikt över alla Stories & Features 

### Story A1: Som en administratör vill jag kunna lägga till nya ledare
* **Feature A1.1 – Hantera ledare**
* **Feature A1.2 – Databasmodellering & Normalisering: Ledar- och Användardata (v.8)**
  * Modellera databastabeller för ledare och användarkonton (`User`, `Leader`) utifrån befintliga Java-datastrukturer.
  * Normalisera tabellstrukturen till 3NF/BCNF (avskilja behörigheter, kontaktuppgifter och kontostatus).
  * Dokumentera alla tabeller, primärnycklar (PK) och attribut i systemets ER-diagram.

### Story A2: Som en administratör vill jag kunna lägga till nya föremål
* **Feature A2.1 – Hantera utrustning**
* **Feature A2.2 – Utrustningskategorier**
* **Feature A2.3 – Utökad resursinformation**
* **Feature A2.4 – Hantera resursstatus**
* **Feature A2.5 – Leverantörs- eller tillverkarinformation**
* **Feature A2.6 – Refaktorering: Modernisering av Resurs- och Ledarhantering (v.5)**
* **Feature A2.7 – Expansionsfeature: Dynamisk Resursutskrotning & Garantispårning (v.5)**
* **Feature A2.8 – Databasmodellering & Normalisering: Utrustning, Kategorier och Leverantörer (v.8)**
  * Modellera databastabeller för resurser (`Equipment`), kategorier (`Category`), leverantörer (`Supplier`) och tillståndshistorik.
  * Normalisera strukturerna till 3NF/BCNF (upplösa N:M-relationer mellan resurser och leverantörer via kopplingstabeller).
  * Integrera entiteterna och deras främmande nycklar (FK) i ER-diagrammet.

### Story L1: Som en ledare vill jag kunna se vilka resurser som finns tillgängliga
* **Feature L1.1 – Översikt över resurser**
* **Feature L1.2 – Förbättrad resursöversikt**
* **Feature L1.3 – Mest använda resurser**
* **Feature L1.4 – Streams-baserad statistik och nyttjanderapportering (v.4)**
* **Feature L1.5 – Refaktorering: Förenkling av Rapport- och Analyslogiken (v.5)**
* **Feature L1.6 – Expansionsfeature: Interaktiv Exporthantering & CSV-rapporter (v.5)**
* **Feature L1.7 – Databasmodellering & Normalisering: Resursnyttjande och Rapportstatistik (v.8)**
  * Modellera databastabeller för aggregerad statistik, nyttjandegrad och historisk rapportdata.
  * Säkerställa att rapporttabeller normaliseras eller separeras från operativa transaktionstabeller.
  * Rita in statistik- och rapportstrukturer i ER-diagrammet.

### Story M1: Som en medlem vill jag kunna se vilka resurser som går att låna
* **Feature M1.1 – Söka resurser**
* **Feature M1.2 – Förbättrad sökning**
* **Feature M1.3 – Kombinerad filtrering**
* **Feature M1.4 – Favoriter**
* **Feature M1.5 – Flexibel sortering av resurser (v.3)**
* **Feature M1.6 – Funktionell filtrering och sökmotor (v.3)**
* **Feature M1.7 – Refaktorering: Sök- och Sorteringsarkitektur (v.5)**
* **Feature M1.8 – Expansionsfeature: Smarta Resursrekommendationer (v.5)**
* **Feature M1.9 – Databasmodellering & Normalisering: Medlemsfavoriter och Sökinställningar (v.8)**
  * Modellera databastabeller för medlemmars sparade favoriter, sökfilter och rekommendationsdata.
  * Upplösa N:M-relationen mellan medlem och favoritmarkerad utrustning via en dedikerad kopplingstabell.
  * Integrera favorit- och sökmodellen i ER-diagrammet.

### Story ML1: Som medlem eller ledare vill jag kunna se information om en bokning
* **Feature ML1.1 – Bokningsöversikt**
* **Feature ML1.2 – Hantera bokningshistorik**
* **Feature ML1.3 – Mina bokningar**
* **Feature ML1.4 – Bokningshistorik per medlem**
* **Feature ML1.5 – Avancerad händelseanalys och säker sökning med Optional (v.4)**
* **Feature ML1.6 – Refaktorering: Kraschfri Bokningshantering & Immutabilitet (v.5)**
* **Feature ML1.7 – Expansionsfeature: Bokningsförlängning & Om-bokning (v.5)**
* **Feature ML1.8 – Databasmodellering & Normalisering: Bokningar och Lånehistorik (v.8)**
  * Modellera databastabeller för aktiva bokningar (`BookingRecord`) och historiska lån.
  * Normalisera bokningsdata till 3NF/BCNF (separera användare, bokad utrustning, låneperiod och status).
  * Definiera tydliga primär- och främmande nycklar samt kardinaliteter i ER-diagrammet.

### Story A3: Som administratör vill jag kunna följa aktiviteter i systemet
* **Feature A3.1 – Aktivitetshistorik**
* **Feature A3.2 – Senaste aktiviteter**
* **Feature A3.3 – Refaktorering: Strukturering av Logg- och Auditsystemet (v.5)**
* **Feature A3.4 – Databasmodellering & Normalisering: Aktivitetshistorik och Auditloggar (v.8)**
  * Modellera databastabeller för systemloggar, audithändelser och användaraktiviteter (`ActivityLog`).
  * Normalisera loggtabeller för snabb uppslagning och minimal utrymmesåtgång.
  * Integrera auditmodellen i ER-diagrammet.

### Story A4: Som administratör vill jag kunna styra bokningsregler
* **Feature A4.1 – Begränsa antal aktiva bokningar**
* **Feature A4.2 – Förhindra dubbelbokningar**
* **Feature A4.3 – Hantera resurser som inte är tillgängliga**
* **Feature A4.4 – Funktionell regelvalidering för bokningar (v.3)**
* **Feature A4.5 – Anpassad domänfelhantering och valideringsinfrastruktur (v.4)**
* **Feature A4.6 – Refaktorering: Eliminering av Arrow Anti-Pattern i Regelmotorn (v.5)**
* **Feature A4.7 – Databasmodellering & Normalisering: Bokningsregler och Konfiguration (v.8)**
  * Modellera databastabeller för dynamiska bokningsregler, spärrar och systemkonfigurationer.
  * Normalisera regeltabeller så att reglerna kan ändras utan schemaändringar.
  * Dokumentera regelstrukturen i ER-diagrammet.

### Story A5: Som administratör vill jag ha automatisk notifiering och händelseloggning 
* **Feature A5.1 – Händelsedriven notifiering / Observer Pattern (v.4)**
* **Feature A5.2 – Refaktorering: Felisolering i Händelsepubliceraren Pub/Sub (v.5)**
* **Feature A5.3 – Databasmodellering & Normalisering: Notifieringar och Händelselogg (v.8)**
  * Modellera databastabeller för utskickade notifieringar, mottagare och händelseköer.
  * Normalisera notifieringstabeller i 3NF/BCNF.
  * Integrera notifieringsentiteterna i ER-diagrammet.

### Story R1: Kundbeställd Refaktorering & Kvalitetshöjning 
* **Feature R1.1 – Kundbeställd minskning av teknisk skuld (v.7)**
* **Feature R1.2 – Förbättring av testtäckning och regressionsskydd (v.7)**
* **Feature R1.3 – Arkitektonisk upprensning, modulmönster och dokumentation (v.7)**

### Infrastruktur 
* **Infrastruktur 1 – Repository**
* **Infrastruktur 2 – Projektstruktur**
* **Infrastruktur 3 – Tester**
* **Infrastruktur 4 – Kodkvalitet & Mönster**
* **Infrastruktur 5 – Skapa SQL-databas i infrastrukturen (v.8)**
  * Konfigurera och etablera en lokal eller container-baserad PostgreSQL-databas för projektet.
  * Skapa databasinstans (`borrowbook_db`), användare och behörigheter.
* **Infrastruktur 6 – Skapa ER-diagram för hela domänen (v.8)**
  * Skapa ett helhetstäckande ER-diagram i Diagrams.net (draw.io) med Crow's Foot-notation.
  * Dokumentera alla entiteter, attribut, primärnycklar (PK), främmande nycklar (FK) och kardinaliteter (1:1, 1:N, N:M).

---

## Del 2: Specifikation av nya Features 

*Nedan följer beskrivningen av de nya infrastruktur- och databasmodellringsfeaturesen i Boilerroom v.8. Observera att specifikationen stoppar vid Feature-nivå. Inga undertasks specificeras i detta dokument – teamen ansvarar själva för att analysera sin källkod och bryta ned arbetet i enskilda tasks i sin Kanban-tavla.*

---

### Infrastruktur-features

#### Feature I5 – Skapa SQL-databas i infrastrukturen
* **Syfte:** Etablera databasinfrastrukturen som ska ersätta temporär fil- och in-memory-persistering.
* **Beskrivning:** Teamet installerar och konfigurerar en PostgreSQL-databasinstans (lokalt eller via Docker container). Databasen namnges lämpligt (t.ex. `borrowbook_db`) och konfigureras med rätt användarbehörigheter, teckenuppsättning (UTF-8) och anslutningsparametrar.
* **Krav:**
  * Databasen är igång och nåbar från utvecklarnas lokalmiljöer på port `5432`.
  * En grundläggande databasanvändare med läs- och skrivrättigheter har skapats.

#### Feature I6 – Skapa ER-diagram för hela domänen
* **Syfte:** Skapa en central, visuell arkitekturritning över systemets alla databastabeller och deras inbördes relationer.
* **Beskrivning:** Teamet använder webbverktyget Diagrams.net (draw.io) för att rita ett helhetstäckande ER-diagram. Diagrammet skall täcka alla entiteter som härleds ur källkoden och de olika användarstoriesen.
* **Krav:**
  * Diagrammet använder Crow's Foot-notation.
  * Alla entiteter innehåller kolumnnamn, datatyper, primärnycklar (PK) och främmande nycklar (FK).
  * Alla kardinaliteter (1:1, 1:N, N:M) är korrekt angivna, och alla N:M-relationer är upplösta med kopplingstabeller.
  * Diagrammet sparas som en källkodsfil (`.drawio` eller `.png`) i projektets dokumentationsmapp.

---

### Databasmodellering & Normaliseringsfeatures per Story

#### Feature A1.2 – Databasmodellering & Normalisering: Ledar- och Användardata
* **Beskrivning:** Analysera befintliga Java-klasser för användare och ledare (`User`, `Leader`). Designa motsvarande databastabeller, säkerställ att tabellerna uppfyller 3NF/BCNF och rita in dem i ER-diagrammet.

#### Feature A2.8 – Databasmodellering & Normalisering: Utrustning, Kategorier och Leverantörer
* **Beskrivning:** Analysera befintliga Java-klasser för utrustning (`Equipment`), kategorier (`Category`) och leverantörer (`Supplier`). Designa databastabeller med korrekt typer, upplös N:M-relationer mellan resurser och leverantörer via kopplingstabeller, säkerställ 3NF/BCNF och rita in dem i ER-diagrammet.

#### Feature L1.7 – Databasmodellering & Normalisering: Resursnyttjande och Rapportstatistik
* **Beskrivning:** Analysera datastrukturer som används för nyttjanderapporter och statistik. Designa normaliserade tabeller för historisk rapportdata och rita in dem i ER-diagrammet.

#### Feature M1.9 – Databasmodellering & Normalisering: Medlemsfavoriter och Sökinställningar
* **Beskrivning:** Analysera datastrukturer för medlemsfavoriter och sökpreferenser. Skapa en kopplingstabell för medlemmars favoritmarkerade resurser, normalisera till 3NF/BCNF och rita in i ER-diagrammet.

#### Feature ML1.8 – Databasmodellering & Normalisering: Bokningar och Lånehistorik
* **Beskrivning:** Analysera Java-klasser för bokningar (`BookingRecord`) och lån. Designa databastabeller med start- och slutdatum, status samt främmande nycklar till användare och utrustning. Normalisera till 3NF/BCNF och rita in i ER-diagrammet.

#### Feature A3.4 – Databasmodellering & Normalisering: Aktivitetshistorik och Auditloggar
* **Beskrivning:** Analysera Java-klasser för auditloggning och historik (`ActivityLog`). Designa normaliserade databastabeller för systemhändelser och rita in dem i ER-diagrammet.

#### Feature A4.7 – Databasmodellering & Normalisering: Bokningsregler och Konfiguration
* **Beskrivning:** Analysera datastrukturer för bokningsregler och begränsningar. Designa regeltabeller som kan lagra dynamiska systemparametrar, normalisera till 3NF/BCNF och rita in i ER-diagrammet.

#### Feature A5.3 – Databasmodellering & Normalisering: Notifieringar och Händelselogg
* **Beskrivning:** Analysera datastrukturer för notifieringar och domänhändelser. Designa normaliserade tabeller för utskick och händelsehistorik samt rita in dem i ER-diagrammet.
