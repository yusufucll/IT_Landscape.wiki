# CMS Opdracht – Drupal Pokemon Site

---

## 1. Inleiding tot Drupal

### Wat is Drupal?
Drupal is een open-source Content Management System (CMS) waarmee je websites en webapplicaties kunt bouwen zonder diepgaande programmeerkennis. Het is bijzonder krachtig voor gestructureerde content dankzij het systeem van content types, velden en modules.

### Waarom heb ik Drupal gekozen?
Ik heb gekozen voor Drupal omdat:
- Het een krachtig systeem heeft voor het aanmaken van **custom content types**
- Het uitbreidbaar is via modules zoals **Pathauto** voor automatische URL's
- Het geschikt is voor gestructureerde data zoals een Pokémon-database
- Het een van de meest gebruikte CMS-systemen ter wereld is

### Belangrijkste concepten van Drupal

| Concept | Uitleg |
|---|---|
| **Content types** | Sjablonen voor content, zoals een Pokémon met ID en afbeelding |
| **Nodes** | Individuele content-items, elke Pokémon is een node |
| **Views** | Overzichtspagina's die content filteren en tonen |
| **Modules** | Uitbreidingen die extra functionaliteit toevoegen |
| **Themes** | Bepalen de visuele stijl van de website |
| **Pathauto** | Module die automatisch nette URL's aanmaakt |

### Programmeertaal
Drupal is gebouwd in **PHP** en gebruikt **MySQL/MariaDB** als database.

### Populaire websites die Drupal gebruiken
- nasa.gov
- whitehouse.gov
- weather.com
- stanford.edu

---

## 2. Opstart-instructies via Docker

### Vereisten
- Docker Desktop geïnstalleerd
- Internettoegang

### Stap 1 – docker-compose.yml aanmaken

Maak een bestand `docker-compose.yml` aan in de project folder.


### Stap 2 – Drupal starten

Open een terminal in de map waar je `docker-compose.yml` staat en voer uit:

```bash
docker compose up -d
```

### Stap 3 – Drupal installeren


---

## 3. Pokemon Site – Stap voor stap

### Stap 1 – Custom content type aanmaken

Via **Structure → Content types → Add content type** heb ik een nieuw content type `Pokemon` aangemaakt met de volgende velden:

- **Title** – naam van de Pokémon (standaardveld)
- **ID** – nummer van de Pokémon (integer veld)
- **Pokemon Image** – afbeelding van de Pokémon (image veld)

### Stap 2 – Pokémons aanmaken

Via **Content → Add content → Pokemon** heb ik meerdere Pokémons aangemaakt.
Elk met een naam, ID-nummer en afbeelding.

Hieronder zie je een voorbeeld van een aangemaakte Pokémon (Butterfree):
<br>

<img width="1687" height="1969" alt="Screenshot 2026-03-17 235121" src="https://github.com/user-attachments/assets/6cb31f43-fde5-42f2-94bb-0b7a17c213e5" />


En een detailpagina van Wartortle:
<br>

<img width="1740" height="1833" alt="Screenshot 2026-03-17 232403" src="https://github.com/user-attachments/assets/4c3be4b7-79c0-420e-b2e2-2156487e5cd7" />


### Stap 3 – Views instellen (overzichtspagina)

Via **Structure → Views → Add view** heb ik een overzichtspagina aangemaakt die alle Pokémons toont in een grid met afbeelding en naam gesorteerd op ID.

Eindresultaat van de Pokémon-lijst:
<br>

<img width="1742" height="1917" alt="Screenshot 2026-03-17 232333" src="https://github.com/user-attachments/assets/b20bb894-0075-4e71-9740-3be234c86465" />


### Stap 4 – Welkomstpagina aanmaken

Via **Content → Add content → Basic page** heb ik een welkomstpagina aangemaakt met de naam **"Welcome to PokéSphere: The Ultimate Digital Monster Ecosystem"**.
<br>

<img width="1970" height="1874" alt="Screenshot 2026-03-17 235342" src="https://github.com/user-attachments/assets/4366ca3c-b5ab-4efe-bde5-2a74736ff6c6" />


### Stap 5 – Pathauto module installeren

Via **Extend → Install new module** heb ik de **Pathauto** module geïnstalleerd.
Deze module zorgt voor automatisch gegenereerde, nette URL's.

Na installatie heb ik via **Configuration → Search and metadata → URL aliases → Patterns** een patroon aangemaakt:

| Veld | Waarde |
|---|---|
| Pattern type | Content |
| Content type | Pokemon |
| URL patroon | `/pokemon/[node:title]` |
<br>

<img width="1967" height="830" alt="Screenshot 2026-03-17 235448" src="https://github.com/user-attachments/assets/fc5aaa51-ca9f-4c20-b0eb-630a3cd4f9bf" />


Resultaat: alle Pokémons kregen automatisch nette URL's zoals `/pokemon/bulbasaur`, `/pokemon/charizard`, etc.
<br>

<img width="1910" height="1760" alt="Screenshot 2026-03-17 235431" src="https://github.com/user-attachments/assets/d19bb5f4-100f-4dd0-b002-6dfc7a6ff889" />


### Stap 6 – Eindresultaat

De volledige Pokemon World site met overzichtspagina, detailpagina's en nette URL's:
<br>

<img width="1742" height="1917" alt="Screenshot 2026-03-17 232333" src="https://github.com/user-attachments/assets/755fc9ab-c785-4fdc-b298-a792f91fa5e4" />


---

## 4. Samenvatting

Met Drupal heb ik een volledige Pokémon-website gebouwd.
- Een **custom content type** voor Pokémons
- Een **Views-overzichtspagina** met grid-layout
- Een **welkomstpagina** als homepage
- **Pathauto** voor automatische URL's
- Een **custom thema** voor de visuele stijl