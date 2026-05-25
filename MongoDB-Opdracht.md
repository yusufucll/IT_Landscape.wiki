# MongoDB Opdracht

---

## 1. Inleiding tot MongoDB

### Wat is MongoDB?
MongoDB is een **NoSQL database** die data opslaat in flexibele, JSON-achtige documenten in plaats van traditionele tabellen met rijen en kolommen.

### Voordelen van een NoSQL database

| Voordeel | Uitleg |
|---|---|
| **Flexibel schema** | Geen vaste tabelstructuur, elk document kan anders zijn |
| **Schaalbaarheid** | Makkelijk horizontaal schalen over meerdere servers |
| **Snelheid** | Snelle lees- en schrijfoperaties |
| **JSON-formaat** | Data wordt opgeslagen als BSON (Binary JSON) |
| **Geen joins** | Gerelateerde data wordt samen opgeslagen in één document |

### Praktische toepassingen van MongoDB
- **E-commerce** → productcatalogi met verschillende attributen per product
- **Social media** → gebruikersprofielen en berichten
- **IoT** → sensordata opslaan in real-time
- **Gaming** → spelersdata en scores bijhouden
- **Content management** → artikelen, blogs, media

---

## 2. Installatie via Docker

### Vereisten
- Docker Desktop geïnstalleerd en actief

### Stap 1 – docker-compose.yml aanmaken

Maak een map aan op je bureaublad genaamd `mongodb-opdracht`.
Maak daarin een bestand `docker-compose.yml` aan met de volgende inhoud:

```bash
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: admin123
      ME_CONFIG_MONGODB_URL: mongodb://admin:admin123@mongodb:27017/
      ME_CONFIG_BASICAUTH: false
    depends_on:
      - mongodb

volumes:
  mongodb_data:
```

<img width="2638" height="643" alt="Screenshot 2026-05-25 234953" src="https://github.com/user-attachments/assets/d4c4f041-03f2-4454-9709-7c2ddd237a76" />

<img width="1972" height="1289" alt="Screenshot 2026-05-26 000227" src="https://github.com/user-attachments/assets/49de59f0-8407-41b4-8c47-f04d6c21a0e8" />


### Stap 2 – Containers starten

Open een terminal in de map en voer uit:

```bash
docker compose up -d
```
<img width="2820" height="1334" alt="Screenshot 2026-05-25 235131" src="https://github.com/user-attachments/assets/6cf29a53-77d3-471d-88df-814ce90bb84d" />


### Stap 3 – Controleren of containers actief zijn

```bash
docker ps
```
<img width="2825" height="516" alt="Screenshot 2026-05-25 235230" src="https://github.com/user-attachments/assets/820197d8-e22c-46b3-9482-5868d7a58ffa" />

---

## 3. Docker commando's voor beheer

### Container logs bekijken
```bash
docker logs mongodb
```
<img width="3832" height="1098" alt="Screenshot 2026-05-25 235330" src="https://github.com/user-attachments/assets/1f43ddf5-294a-4ac0-a712-16f669836d67" />


### Container details bekijken
```bash
docker inspect mongodb
```
<img width="3701" height="1227" alt="Screenshot 2026-05-25 235428" src="https://github.com/user-attachments/assets/cf7d2c0b-ad7a-4c48-b583-1e2f52e9c6fc" />


### Verbinden met MongoDB shell
```bash
docker exec -it mongodb mongosh -u admin -p admin123
```
<img width="3795" height="1004" alt="Screenshot 2026-05-25 235652" src="https://github.com/user-attachments/assets/feefdf29-03b8-42ca-861e-5c388611d283" />

### Basis MongoDB commando's

```javascript
// Databases tonen
show dbs

// Database aanmaken/selecteren
use mijnDatabase

// Document toevoegen
db.studenten.insertOne({naam: "Yusuf", leeftijd: 21, stad: "Leuven"})

// Documenten tonen
db.studenten.find()

// Afsluiten
exit
```

<img width="2905" height="1011" alt="Screenshot 2026-05-25 235704" src="https://github.com/user-attachments/assets/1344632c-0293-4484-89c1-48982b6780e3" />

---

## 4. Beheerssoftware – Mongo Express

### Wat is Mongo Express?
Mongo Express is een **webgebaseerde beheersinterface** voor MongoDB.
Het laat je toe databases, collections en documenten visueel te beheren via de browser.

### Starten
Mongo Express wordt automatisch gestart via de `docker-compose.yml`.
Ga naar: http://localhost:8081

<img width="1746" height="747" alt="Screenshot 2026-05-25 235824" src="https://github.com/user-attachments/assets/11fa06b7-cd29-4db1-973f-96c330fa71c3" />


### Database aanmaken
1. Klik op **"New Database"**
2. Geef de naam `pokemonDB`
3. Klik op **"Create"**

<img width="1627" height="662" alt="Screenshot 2026-05-25 235916" src="https://github.com/user-attachments/assets/dc3f7462-b75e-4ca4-b2f3-1991ba8bd00b" />


### Collection aanmaken
1. Klik op `pokemonDB`
2. Klik op **"New Collection"**
3. Geef de naam `pokemons`
4. Klik op **"Create"**

<img width="1658" height="905" alt="Screenshot 2026-05-25 235958" src="https://github.com/user-attachments/assets/d614dd9f-06f3-40d7-aee0-c91c3b7f7548" />

### Document toevoegen
1. Klik op de `pokemons` collection
2. Klik op **"New Document"**
3. Voeg het volgende document toe:

```json
{
  "naam": "Pikachu",
  "type": "Electric",
  "level": 25
}
```
<img width="1602" height="708" alt="Screenshot 2026-05-26 000045" src="https://github.com/user-attachments/assets/876dde3f-975f-4d75-92e1-46f7dd28465a" />


---

## 5. Beheer

### Back-up maken
```bash
docker exec mongodb mongodump -u admin -p admin123 --out /data/backup
```

### Back-up kopiëren naar je computer
```bash
docker cp mongodb:/data/backup ./backup
```

### Container stoppen
```bash
docker compose stop
```

### Container verwijderen
```bash
docker compose down
```

### Data bewaren maar containers verwijderen
```bash
docker compose down
```
> De data blijft bewaard in het **Docker volume** `mongodb_data`.

### Schaalbaarheid
MongoDB is horizontaal schaalbaar via **replicasets** en **sharding**.
Met Docker kan je eenvoudig meerdere instanties opstarten door de `docker-compose.yml` uit te breiden.

---

## 6. Docker Volumes voor persistente opslag

### Wat is een Docker volume?
Een Docker volume zorgt ervoor dat data **bewaard blijft** ook als de container gestopt of verwijderd wordt.

### Volume bekijken
```bash
docker volume ls
```

### Volume inspecteren
```bash
docker volume inspect mongodb_data
```

### Waarom volumes gebruiken?
- Data gaat niet verloren bij het herstarten van containers
- Makkelijk back-ups maken
- Data kan gedeeld worden tussen meerdere containers

---


