# CI/CD Pipeline voor Docker met GitHub Actions

Deze wiki beschrijft de stappen om een CI/CD pipeline op te zetten met GitHub Actions voor het automatisch bouwen en pushen van een Docker-image naar de GitHub Container Registry.

## Stappen

### 1. Initialiseren van de Git-repository

Beschrijving: In deze stap initialiseren we een nieuwe Git-repository voor het project.

#### Uitvoering

1. Navigeer naar de lokale projectdirectory.

   ```sh
   cd path/to/your/local/project
   ```

2. Voer `git init` uit om een nieuwe Git-repository te initialiseren.

   ```sh
   git init
   ```

### 2. Toevoegen van bestanden aan de Git-repository

Beschrijving: Voeg alle bestanden in de projectdirectory toe aan de Git-repository.

#### Uitvoering

1. Voer `git add .` uit om alle bestanden toe te voegen.

   ```sh
   git add .
   ```

2. Voer `git commit -m "Initial commit"` uit om de wijzigingen te committen.

   ```sh
   git commit -m "Initial commit"
   ```

### 3. Aanmaken van een GitHub repository

Beschrijving: Maak een nieuwe GitHub repository aan voor het project.

#### Uitvoering

1. Ga naar [GitHub](https://github.com/).
2. Klik op de groene knop "New" en volg de instructies om een nieuwe repository aan te maken.

### 4. Toevoegen van de remote repository

Beschrijving: Voeg de nieuwe GitHub repository toe als remote voor de lokale Git-repository.

#### Uitvoering

1. Voer `git remote add origin <repository-url>` uit om de remote repository toe te voegen.

   ```sh
   git remote add origin https://github.com/username/repository.git
   ```

### 5. Pushen van de code naar GitHub

Beschrijving: Push de lokale code naar de GitHub repository.

#### Uitvoering

1. Voer `git push -u origin master` uit om de code naar de GitHub repository te pushen.

   ```sh
   git push -u origin master
   ```

### 6. Opzetten van GitHub Actions workflow

Beschrijving: Maak een GitHub Actions workflow aan voor het automatisch bouwen en pushen van de Docker-image.

#### Uitvoering

1. Maak een directory `.github/workflows` aan.

   ```sh
   mkdir -p .github/workflows
   ```

2. Voeg een YAML-bestand toe met de gewenste configuratie voor de workflow. Bijvoorbeeld `docker-image.yml`.

### 7. Pushen van de workflow naar GitHub

Beschrijving: Push de GitHub Actions workflow naar de GitHub repository.

#### Uitvoering

1. Voer `git add .github/workflows/docker-image.yml` uit om het YAML-bestand toe te voegen.

   ```sh
   git add .github/workflows/docker-image.yml
   ```

2. Voer `git commit -m "Add GitHub Actions workflow for Docker image"` uit om de wijzigingen te committen.

   ```sh
   git commit -m "Add GitHub Actions workflow for Docker image"
   ```

3. Voer `git push origin master` uit om de workflow naar GitHub te pushen.

   ```sh
   git push origin master
   ```

### 8. Controleren van de GitHub Actions workflow

Beschrijving: Controleer of de GitHub Actions workflow correct wordt uitgevoerd na het pushen van wijzigingen naar de repository.

#### Uitvoering

1. Ga naar het `Actions` tabblad van de GitHub repository om de status van de workflow te controleren.

### 9. Testen van de Docker-image

Beschrijving: Test de Docker-image lokaal of in een testomgeving om te controleren of alles correct werkt.

#### Uitvoering

1. Pull de Docker-image vanuit de GitHub Container Registry.

   ```sh
   docker pull ghcr.io/username/repository/image:tag
   ```

2. Run de Docker-image en controleer of de gewenste functionaliteit correct werkt.

   ```sh
   docker run -d -p 8080:80 ghcr.io/username/repository/image:tag
   ```