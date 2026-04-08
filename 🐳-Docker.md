## 📌 Inhoud (Menu)

- [Inleiding tot Docker](#inleiding-tot-docker)  
- [Installatie-instructies](#installatie-instructies)  
- [Basiscommandos](#basiscommandos)  
- [Dockerfile](#dockerfile)  
- [Docker Compose](#docker-compose)  

---

## 🧠 Inleiding tot Docker <a name="inleiding-tot-docker"></a>

Docker is een tool die gebruikt wordt om applicaties te draaien in **containers**.  
Een container is een lichte en snelle manier om software te starten.

👉 Met Docker werkt een applicatie **altijd hetzelfde**, op elke computer.

### Waarom Docker gebruiken?

Zonder Docker:
- Programma werkt op mijn pc  
- Maar niet op een andere pc  
- Problemen met versies en instellingen  

Met Docker:
- Alles zit in één container  
- Zelfde omgeving voor iedereen  
- Minder fouten  

### Welke problemen lost Docker op?

- “It works on my machine” probleem  
- Verschillende software versies  
- Moeilijke installatie  

### Historische context

Docker werd populair rond 2013.  
Het is gebaseerd op Linux containers.  

Vandaag wordt Docker gebruikt in:
- Web development  
- Cloud (AWS, Azure)  
- DevOps  

### Toepassingen vandaag

- Websites draaien  
- Databases starten  
- Microservices  
- Testing  

---

## ⚙️ Installatie-instructies <a name="installatie-instructies"></a>

Hier leg ik stap voor stap uit hoe ik Docker heb geïnstalleerd.

### Stap 1: Docker Desktop downloaden

https://www.docker.com/products/docker-desktop  

<img src="https://github.com/user-attachments/assets/240f6910-fb69-4d8c-ac3b-7eb8c407d7a6" />

---

### Stap 2: Installatie starten

- Open de installer  
- Klik op “Install”  
- Wacht tot installatie klaar is  

---

### Stap 3: WSL2 controleren

```bash
wsl --install
```

<img src="https://github.com/user-attachments/assets/e4b9e800-e33f-4e44-b7b9-6393b1f618eb" />

---

### Stap 4: Docker starten

- Open Docker Desktop  
- Wacht tot alles gestart is  

<img src="https://github.com/user-attachments/assets/44815724-4969-42c1-8137-e92d1da095e8" />

---

### Stap 5: Test installatie

```bash
docker run hello-world
```

<img src="https://github.com/user-attachments/assets/014d86fc-c196-4a1c-9490-3e1cbdb1a015" />

---

## 💻 Basiscommandos  <a name="basiscommandos"></a>

### docker run

```bash
docker run hello-world
```

<img src="https://github.com/user-attachments/assets/9bbeef17-20d3-42f3-9d62-2e5bc1ba0a51" />

---

### docker ps

```bash
docker ps
```

<img src="https://github.com/user-attachments/assets/5193df62-8142-49f1-b539-78096012ebc1" />

---

### docker ps -a

```bash
docker ps -a
```

<img src="https://github.com/user-attachments/assets/eced6761-aaf9-454b-b9f3-e66419515071" />

---

### docker images

```bash
docker images
```

<img src="https://github.com/user-attachments/assets/c4223460-2d0e-4b65-b47f-a6c4d9c042e2" />

---

### docker build

```bash
docker build -t mijn-app .
```

<img src="https://github.com/user-attachments/assets/1a1f24d5-8f18-42d6-a48b-db2f605e01b3" />

---

### docker stop

```bash
docker stop <container_id>
```

<img src="https://github.com/user-attachments/assets/1c80c90e-be99-4229-90d8-5d75ced6d019" />

---

### docker exec

```bash
docker exec -it <container_id> bash
```

<img src="https://github.com/user-attachments/assets/d2cbc024-d485-41fd-b200-7f70fada0ed4" />

---

## 📦 Dockerfile <a name="dockerfile"></a>

### Wat is een Dockerfile?

Een Dockerfile is een bestand met instructies om een Docker image te maken.

<img src="https://github.com/user-attachments/assets/0916a678-0ab1-450e-be19-fc8eb84079a7" />

---

## 🔗 Docker Compose <a name="docker-compose"></a>

### Wat is Docker Compose?

Docker Compose wordt gebruikt om meerdere containers tegelijk te starten.

### Voorbeeld

<img src="https://github.com/user-attachments/assets/2d6d19fc-bc4f-4565-a8d4-5e529eead66c" />

### Starten

```bash
docker-compose up
```

<img src="https://github.com/user-attachments/assets/8151ef6f-2bee-4fbd-8a6d-ca75d7160b42" />

---

## ✅ Conclusie

Docker maakt development makkelijker.  
Je kan snel applicaties starten zonder installatieproblemen.
