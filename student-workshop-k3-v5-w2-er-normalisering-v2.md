# Studentworkshop: ER-diagram i Diagrams.net och Normalisering (1NF–3.5NF/BCNF)

Detta workshopdokument är utformat för studenterna under kursvecka 5 (Måndag 11 januari). Det täcker databasmodellering i Diagrams.net (draw.io) samt praktisk normalisering från o-normaliserad data upp till 3.5NF (Boyce-Codd Normal Form).

---

## 1. Syfte och Övningsmål

Syftet med denna workshop är att ge dig verktyg för att översätta verkliga verksamhetskrav till ett välstrukturerat ER-diagram samt lära dig rensa datamodeller från redundans och anomalier med hjälp av normaliseringsreglerna.

Efter genomförd workshop ska du kunna:
- Använda webbverktyget Diagrams.net (draw.io) för att rita ER-diagram med Crow's Foot-notation.
- Identifiera entiteter, attribut, primärnycklar (PK) och främmande nycklar (FK).
- Definiera kardinaliteter (1:1, 1:N, N:M) och lösa N:M-relationer med kopplingstabeller (junction tables).
- Förklara och identifiera databasanomalier: Insert-, Update- och Delete-anomalier.
- Tillämpa normaliseringsstegen 1NF, 2NF, 3NF samt 3.5NF (BCNF) på o-normaliserade datastrukturer.

---

## 2. Verktygsguide: Diagrams.net (draw.io)

Vi använder det kostnadsfria webbverktyget Diagrams.net. Ingen installation krävs.

1. Öppna webbläsaren och gå till: [https://app.diagrams.net/](https://app.diagrams.net/)
2. Välj **Create New Diagram** och välj **Blank Diagram**.
3. Aktivera formbiblioteket för databaser:
   - Klicka på **+ More Shapes** längst ner i den vänstra panelen.
   - Bocka i **Entity Relation** under sektionen Software.
   - Klicka på **Apply**.
4. Använd entitetsrutorna (Table/Entity) för att rita dina tabeller med kolumnnamn, PK och FK.
5. Koppla samman tabellerna med relaterande pilar (Crow's Foot notation).

---

## 3. Pass 1: ER-diagram och Databasmodellering

### Domänscenario: TechStore – E-handelsportal

Du har fått i uppdrag att rita ett ER-diagram för e-handelsföretaget **TechStore**. Verksamheten beskriver följande regler:
- En **Produkt** (`Product`) har artikelnummer (SKU), produktnamn, beskrivning och pris.
- En produkt tillhör exakt en **Kategori** (`Category`), men en kategori kan innehålla många produkter (t.ex. "Laptops", "Tillbehör").
- En produkt kan levereras av en eller flera **Leverantörer** (`Supplier`), och en leverantör kan leverera flera olika produkter.
- En **Kund** (`Customer`) har kundnummer, förnamn, efternamn, e-post och telefonnummer.
- En kund kan lägga flera **Beställningar** (`Order`). En beställning registrerar orderdatum, leveransadress och orderstatus.
- En beställning består av en eller flera produkter. Kopplingen mellan `Order` och `Product` hanteras via **Orderrader** (`OrderItem`) där antal (`quantity`) och faktiskt enhetspris vid köptillfället lagras.

### Övningsuppgift ER1

1. Öppna Diagrams.net och skapa entiteterna: `Product`, `Category`, `Supplier`, `Customer`, `Order` och `OrderItem`.
2. Sätt ut alla relevanta attribut för respektive entitet.
3. Markera primärnycklar (PK).
4. Identifiera relationerna mellan entiteterna:
   - Vad är kardinaliteten mellan `Category` och `Product`? (1:N)
   - Vad är kardinaliteten mellan `Supplier` och `Product`? (N:M). **Hur löser du denna N:M-relation?** Skapa kopplingstabellen `ProductSupplier` med sammansatt primärnyckel (`product_id`, `supplier_id`).
   - Vad är kardinaliteten mellan `Customer` och `Order`? (1:N).
   - Vad är kardinaliteten mellan `Order` och `Product` i samband med ett köp? (N:M via kopplingstabellen `OrderItem`).
5. Sätt ut främmande nycklar (FK) i alla relaterade tabeller.

---

## 4. Pass 2: Normalisering i Praktiken (1NF till 3.5NF/BCNF)

### Teoretisk sammanfattning

Normalisering är en stegvis process för att eliminera duplicerad data och förhindra datakorruption.

- **1NF (Första normalformen)**:
  - Varje cell innehåller endast atomära (odelningsbara) värden (inga komma-separerade listor).
  - Varje rad identifieras unikt av en primärnyckel.
- **2NF (Andra normalformen)**:
  - Uppfyller 1NF.
  - Inga partiella beroenden existerar (gäller vid sammansatta primärnycklar: alla icke-nyckelkolumner måste bero på *hela* primärnyckeln).
- **3NF (Tredje normalformen)**:
  - Uppfyller 2NF.
  - Inga transitiva beroenden existerar (en icke-nyckelkolumn får inte bero på en annan icke-nyckelkolumn).
- **3.5NF / BCNF (Boyce-Codd Normal Form)**:
  - Strikta varianten av 3NF: Varje determinant i en funktionell dependens måste vara en kandidatnyckel.

---

### Övningsuppgift N1: Normalisera "O-normaliserat Orderark"

Du får följande o-normaliserade kalkylarkstabell från en kunds gamla system:

| OrderID | CustomerName | CustomerEmail | OrderDate | ItemNames | ItemPrices | StoreBranch | BranchCity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1001 | Anna Sundberg | anna@test.se | 2026-01-10 | Laptop Stand, USB Hub | 450, 520 | City-butiken | Stockholm |
| 1002 | Björn Ek | bjorn@test.se | 2026-01-11 | Laptop Stand | 450 | Nord-butiken | Uppsala |
| 1003 | Anna Sundberg | anna@test.se | 2026-01-12 | Wireless Mouse | 480 | City-butiken | Stockholm |

#### Uppgifter:

1. **Identifiera databasanomalier**:
   - Förklara vad som händer om Anna Sundberg byter e-postadress (Update anomaly).
   - Förklara vad som händer om vi raderar Order 1002 (Delete anomaly).
   - Förklara vad som krävs för att lägga till en ny butiksgren utan att ha lagt en order än (Insert anomaly).

2. **Steg 1: Omvandla till 1NF**:
   - Splitta upp de upprepade grupperna (`ItemNames`, `ItemPrices`) så att varje cell innehåller endast *ett* atomärt värde.
   - Definiera den sammansatta primärnyckeln.

3. **Steg 2: Omvandla till 2NF**:
   - Identifiera partiella beroenden (vilka kolumner beror bara på `OrderID` och inte på artikeln?).
   - Dela upp i separata tabeller (`Orders`, `OrderItems`).

4. **Steg 3: Omvandla till 3NF**:
   - Identifiera transitiva beroenden (beror `BranchCity` på `StoreBranch` snarare än på `OrderID`?).
   - Bryt ut butiksinformationen till en egen tabell (`Stores`).

5. **Steg 4: Verifiera BCNF (3.5NF)**:
   - Kontrollera att alla determinanter är giltiga kandidatnycklar i de uppdelade tabellerna.

---

## 5. Inlämning och Egenkontroll

Gå igenom din modell och normaliseringslösning:
- ER-diagrammet i Diagrams.net har tydliga entiteter, PK/FK samt kardinalitetspilar.
- Alla N:M-relationer är upplösta med kopplingstabeller.
- Du kan förklara skillnaden mellan ett partiellt och ett transitivt beroende.
- Den slutgiltiga datamodellen är i godkänd 3NF/BCNF utan duplicerad kund- eller butiksdata.
