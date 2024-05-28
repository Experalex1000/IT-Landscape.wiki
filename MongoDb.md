### Documentatie voor de Wiki van je GitHub Project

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

**Stap 6: Toegang tot MongoDB**

Toegang krijgen tot de MongoDB shell met:

```bash
docker exec -it mongo-container mongo -u admin -p password
```

### Beheren van de MongoDB container

**Container stoppen:**

```bash
docker-compose down
```

**Container opnieuw starten:**

```bash
docker-compose up -d
```

**Logboeken bekijken:**

```bash
docker-compose logs
```

**Container status controleren:**

```bash
docker ps
```

### Troubleshooting

**Probleem: MongoDB container start niet**

- Controleer de logbestanden met `docker-compose logs`.
- Zorg ervoor dat er geen andere services draaien op poort 27017.
- Controleer de `docker-compose.yml` op syntaxfouten.

**Probleem: Authenticatiefout**

- Controleer of de juiste gebruikersnaam en wachtwoord worden gebruikt.
- Controleer de environment variabelen in het `docker-compose.yml` bestand.

Plaats deze stappen en informatie in de Wiki-sectie van je GitHub-project voor een duidelijke en beknopte handleiding voor teamleden en toekomstige referentie.