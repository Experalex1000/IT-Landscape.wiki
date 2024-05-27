# Docker Documentatie

## Inleiding tot Docker

Docker is een containerisatieplatform dat wordt gebruikt om applicaties te bouwen, te distribueren en te draaien in geïsoleerde omgevingen, bekend als containers. Het biedt een gestandaardiseerde manier om applicaties te verpakken met al hun benodigde software en bibliotheken, waardoor ze consistent kunnen worden uitgevoerd op verschillende omgevingen.

Belangrijkste concepten van Docker zijn onder meer:

- **Containers:** Geïsoleerde uitvoeringsomgevingen die de applicatie en alle afhankelijkheden bevatten, waardoor ze draagbaar en consistent zijn.
- **Images:** Statische snapshots van containers, bestaande uit bestanden en configuratie, die kunnen worden gebruikt om containers te maken en uit te voeren.
- **Dockerfile:** Een tekstbestand met instructies voor het bouwen van Docker-images, inclusief de configuratie van de applicatie en het besturingssysteem.
- **Docker Hub:** Een publiek register waar gebruikers Docker-images kunnen vinden, delen en distribueren.

## Installatie-instructies

### Windows

1. Ga naar de officiële Docker-website: [Docker for Windows](https://docs.docker.com/desktop/windows/install/).
2. Download en installeer Docker Desktop.
3. Start Docker Desktop na installatie.

### macOS

1. Ga naar de officiële Docker-website: [Docker for Mac](https://docs.docker.com/desktop/mac/install/).
2. Download en installeer Docker Desktop.
3. Start Docker Desktop na installatie.

### Linux

1. Ga naar de officiële Docker-website: [Docker for Linux](https://docs.docker.com/desktop/linux/install/).
2. Volg de instructies voor je specifieke Linux-distributie.
3. Start Docker na installatie.

### Bronnen voor hulp

- [Docker-documentatie](https://docs.docker.com/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/docker)

## Basiscommando's

- **docker run:** Start een nieuwe container op basis van een Docker-image.
- **docker build:** Bouwt een Docker-image op basis van een Dockerfile.
- **docker ps:** Toont actieve containers.
- **docker images:** Toont beschikbare Docker-images.

## Dockerfile

Een Dockerfile is een tekstbestand dat de stappen definieert die nodig zijn om een Docker-image te bouwen. Hier is een voorbeeld van een eenvoudige Dockerfile om een webserver te bouwen:

```Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
