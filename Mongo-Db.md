#### Setup van MongoDB met Docker Compose

**Stap 1: Installatie**

Zorg ervoor dat Docker en Docker Compose zijn geïnstalleerd op je systeem:
- Volg de [Docker installatiehandleiding](https://docs.docker.com/get-docker/).
- Volg de [Docker Compose installatiehandleiding](https://docs.docker.com/compose/install/).

**Stap 2: Projectdirectory aanmaken**

Maak een nieuwe directory aan voor je project en navigeer naar deze directory:

```bash
mkdir my-mongo-project
cd my-mongo-project
```

**Stap 3: `docker-compose.yml` bestand aanmaken**

Maak een `docker-compose.yml` bestand met de volgende inhoud:

```yaml
version: '3.8'

services:
  mongo:
    image: mongo:latest
    container_name: mongo-container
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password

volumes:
  mongo-data:
```

**Stap 4: Start de MongoDB container**

Start de container met:

```bash
docker-compose up -d
```

**Stap 5: Verifieer de container**

Controleer of de container draait met:

```bash
docker ps
```

**Stap 6: Inloggen MongoDB Compass**
1. **Download en installeer MongoDB Compass**:
   Ga naar de [MongoDB Compass downloadpagina](https://www.mongodb.com/try/download/compass) en download de versie die compatibel is met jouw besturingssysteem. Volg de installatie-instructies om Compass te installeren.

2. **Start MongoDB Compass**:
   Open MongoDB Compass na de installatie.

3. **Maak verbinding met je MongoDB container**:
   - Klik op de knop "New Connection" om een nieuwe verbinding toe te voegen.
   - Vul het volgende in bij het veld "Connection String":

     ```plaintext
     mongodb://admin:password@localhost:27017
     ```

   - Klik op "Connect" om verbinding te maken met je MongoDB database.

4. **Verifieer de verbinding**:
  

### Troubleshooting

**Probleem: MongoDB container start niet**

- Controleer de logbestanden met `docker-compose logs`.
- Zorg ervoor dat er geen andere services draaien op poort 27017.
- Controleer de `docker-compose.yml` op syntaxfouten.

**Probleem: Authenticatiefout**

- Controleer of de juiste gebruikersnaam en wachtwoord worden gebruikt.
- Controleer de environment variabelen in het `docker-compose.yml` bestand.

**Screenshots**

- Login MongoDP Compass
![Image_Connecting_Database](https://github.com/Experalex1000/IT-Landscape/assets/57832853/15f1cbc7-aa97-48a0-9901-5c9a9993623c)
