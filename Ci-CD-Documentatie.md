## Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment.

### Continuous Integration (CI)
Elke keer als een ontwikkelaar code pusht naar de repository,
worden er automatisch taken uitgevoerd zoals builden en testen.

### Continuous Deployment (CD)
De geteste code wordt automatisch uitgerold,
in dit geval als Docker image gepubliceerd op GitHub Packages.

### Voordelen van CI/CD
- Fouten worden sneller ontdekt
- Handmatig werk wordt verminderd
- Elke wijziging is traceerbaar
- Software wordt sneller en betrouwbaarder opgeleverd
- Minder kans op menselijke fouten


---


## Hoe heb ik dit opgezet?



### Stap 1 - Repository geforkt van Docker
Ik heb de officiële Docker getting-started-app repository geforkt
naar mijn eigen GitHub account.
<img width="1798" height="1123" alt="Screenshot 2026-05-25 202124" src="https://github.com/user-attachments/assets/dbce48b0-227e-4a44-a7c1-7cba9009bc57" />




### Stap 2 - Dockerfile aangemaakt
Ik heb een Dockerfile aangemaakt in de root van de repository.
<img width="1821" height="654" alt="Screenshot 2026-05-25 202401" src="https://github.com/user-attachments/assets/f30843b1-22a3-4011-8f33-0d8fb3daba62" />
<img width="1830" height="1147" alt="Screenshot 2026-05-25 202434" src="https://github.com/user-attachments/assets/5a6631e7-abd5-4062-bedf-ed6f226bfce1" />




### Stap 3 - GitHub Action aangemaakt
Ik heb het bestand .github/workflows/docker-publish.yml aangemaakt.
Deze workflow wordt automatisch gestart bij elke push naar main.
<img width="1853" height="1736" alt="Screenshot 2026-05-25 203229" src="https://github.com/user-attachments/assets/0283fada-a7f6-4d54-aef1-756849632681" />
<img width="1833" height="814" alt="Screenshot 2026-05-25 203254" src="https://github.com/user-attachments/assets/091ed6fe-8c8c-4301-b4bf-a5baef74954b" />



### Stap 4 - Action succesvol uitgevoerd
De GitHub Action heeft de Docker image gebouwd en gepubliceerd
naar GitHub Packages.
<img width="1860" height="617" alt="Screenshot 2026-05-25 204519" src="https://github.com/user-attachments/assets/5052a8f0-fbd5-43e5-87fc-6dd2225f5aed" />
<img width="1902" height="1107" alt="Screenshot 2026-05-25 204533" src="https://github.com/user-attachments/assets/693a86e1-c8f0-4a56-bf48-a3eda6e85953" />
<img width="1834" height="934" alt="Screenshot 2026-05-25 204612" src="https://github.com/user-attachments/assets/ed15094d-6d48-415b-892b-bfb7612813d6" />




### Stap 5 - Package gepubliceerd op GitHub Packages
De Docker image is zichtbaar onder Packages in de repository.
<img width="1844" height="1171" alt="Screenshot 2026-05-25 204750" src="https://github.com/user-attachments/assets/8d669f0c-1f81-4cb4-8e15-4adf1a50db2c" />
<img width="1808" height="1287" alt="Screenshot 2026-05-25 204802" src="https://github.com/user-attachments/assets/f11e49c5-4c60-4b09-b76f-0a55fe8e631a" />




### Stap 6 - Trigger getest na bestandswijziging
Na het aanpassen van bestanden werd de workflow automatisch
opnieuw getriggerd en een nieuwe image aangemaakt.
<img width="1857" height="621" alt="Screenshot 2026-05-25 205023" src="https://github.com/user-attachments/assets/61fdf8dd-5df8-4383-90e9-df453e65c481" />
<img width="1857" height="671" alt="Screenshot 2026-05-25 205258" src="https://github.com/user-attachments/assets/6363315a-871b-4974-8aaa-4b678c463c65" />
