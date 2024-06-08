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
  ```sh
  docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
  ```
  Voorbeeld:
  ```sh
  docker run -d -p 80:80 nginx
  ```
- **docker build:** Bouwt een Docker-image op basis van een Dockerfile.
  ```sh
  docker build [OPTIONS] PATH | URL | -
  ```
  Voorbeeld:
  ```sh
  docker build -t myimage .
  ```
- **docker ps:** Toont actieve containers.
  ```sh
  docker ps [OPTIONS]
  ```
  Voorbeeld:
  ```sh
  docker ps
  ```
- **docker images:** Toont beschikbare Docker-images.
  ```sh
  docker images [OPTIONS] [REPOSITORY[:TAG]]
  ```
  Voorbeeld:
  ```sh
  docker images
  ```

## Dockerfile

Een Dockerfile is een tekstbestand dat de stappen definieert die nodig zijn om een Docker-image te bouwen. Hier is een voorbeeld van een eenvoudige Dockerfile om een webserver te bouwen:

```Dockerfile
# Gebruik een basisimage met een lichte versie van nginx
FROM nginx:alpine

# Kopieer een HTML-bestand naar de juiste locatie binnen de container
COPY index.html /usr/share/nginx/html/index.html
```

### Uitleg van Dockerfile-instructies

- **FROM:** Specificeert de basisimage waarop de nieuwe image wordt gebouwd. In dit voorbeeld wordt de `nginx:alpine` basisimage gebruikt, die een lichte versie van de nginx-webserver bevat.
- **COPY:** Kopieert bestanden van de host naar de image. In dit voorbeeld wordt `index.html` gekopieerd naar de standaard locatie waar nginx de HTML-bestanden serveert.

### Een Docker-image maken

Om een Docker-image te maken op basis van een Dockerfile, gebruik je het `docker build` commando. Hier zijn de stappen:

1. Maak een nieuwe directory aan en navigeer ernaartoe:
   ```sh
   mkdir dockerimage
   cd dockerimage
   ```
2. Maak een `index.html` bestand aan met de inhoud van de webpagina:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <title>Welkom bij dockerimage!</title>
   </head>
   <body>
       <h1>Succesvol gecontaineriseerd met Docker!</h1>
   </body>
   </html>
   ```
3. Maak een `Dockerfile` aan in dezelfde directory met de bovenstaande inhoud.
4. Bouw de Docker-image:
   ```sh
   docker build -t dockerimageimage .
   ```
   Het `-t` vlaggetje specificeert een naam voor de image (`dockerimageimage`) en de `.` aan het einde geeft aan dat de Dockerfile in de huidige directory staat.

5. Na het bouwen kun je de image zien in de lijst van beschikbare images:
   ```sh
   docker images
   ```

6. Om een container te starten op basis van de nieuw gemaakte image:
   ```sh
   docker run -d -p 8080:80 dockerimageimage
   ```
   Dit commando start een container in gedetacheerde modus (`-d`), en mappt poort 8080 op de host naar poort 80 in de container.

Je kunt nu naar `http://localhost:8080` navigeren in je webbrowser om de gecontaineriseerde webpagina te bekijken.