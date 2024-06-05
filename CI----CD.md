# CI/CD Pipeline voor Docker met GitHub Actions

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

   ```sh
   touch .github/workflows/docker-image.yml
   ```

3. Voeg de volgende inhoud toe aan `docker-image.yml`:

   ```yaml
   name: Build and Push Docker image

   on:
     push:
       branches:
         - master

   jobs:
     build:
       runs-on: ubuntu-latest

       steps:
         - name: Checkout repository
           uses: actions/checkout@v2

         - name: Set repository name variable
           id: vars
           run: echo "::set-output name=repo::${GITHUB_REPOSITORY,,}"

         - name: Log in to GitHub Container Registry
           uses: docker/login-action@v2
           with:
             registry: ghcr.io
             username: ${{ github.actor }}
             password: ${{ secrets.GITHUB_TOKEN }}

         - name: Build the Docker image
           run: docker build -t ghcr.io/${{ steps.vars.outputs.repo }}/my-docker-app:latest .

         - name: Push the Docker image
           run: docker push ghcr.io/${{ steps.vars.outputs.repo }}/my-docker-app:latest
   ```

### 7. Uitleg van de GitHub Actions workflow

Beschrijving: Dit gedeelte geeft een gedetailleerde uitleg van de verschillende stappen in het `docker-image.yml` workflow-bestand.

#### Uitleg van de workflow

- **name**: De naam van de workflow. Dit is hoe de workflow zal worden geïdentificeerd in het GitHub Actions tabblad.

- **on**: Definieert de gebeurtenis die de workflow triggert. In dit geval wordt de workflow geactiveerd wanneer er een push is naar de `master` branch.

- **jobs**: Bevat een lijst van taken (jobs) die moeten worden uitgevoerd als onderdeel van de workflow. In dit geval is er één job genaamd `build`.

- **runs-on**: Specificeert de omgeving waarin de job moet worden uitgevoerd. `ubuntu-latest` betekent dat de job zal draaien op de laatste versie van Ubuntu.

- **steps**: Bevat een lijst van stappen die moeten worden uitgevoerd binnen de job.

  - **Checkout repository**: Deze stap gebruikt de `actions/checkout@v2` actie om de repository code naar de runner te klonen.

    ```yaml
    - name: Checkout repository
      uses: actions/checkout@v2
    ```

  - **Set repository name variable**: Deze stap zet de repository naam in kleine letters en slaat deze op als een output variabele genaamd `repo`.

    ```yaml
    - name: Set repository name variable
      id: vars
      run: echo "::set-output name=repo::${GITHUB_REPOSITORY,,}"
    ```

  - **Log in to GitHub Container Registry**: Deze stap gebruikt de `docker/login-action@v2` actie om in te loggen bij de GitHub Container Registry met de `GITHUB_TOKEN` secret.

    ```yaml
    - name: Log in to GitHub Container Registry
      uses: docker/login-action@v2
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    ```

  - **Build the Docker image**: Deze stap bouwt de Docker image met de repository naam en tag `latest`.

    ```yaml
    - name: Build the Docker image
      run: docker build -t ghcr.io/${{ steps.vars.outputs.repo }}/my-docker-app:latest .
    ```

  - **Push the Docker image**: Deze stap pusht de Docker image naar de GitHub Container Registry.

    ```yaml
    - name: Push the Docker image
      run: docker push ghcr.io/${{ steps.vars.outputs.repo }}/my-docker-app:latest
    ```

### 8. Pushen van de workflow naar GitHub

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

### 9. Controleren van de GitHub Actions workflow

Beschrijving: Controleer of de GitHub Actions workflow correct wordt uitgevoerd na het pushen van wijzigingen naar de repository.

#### Uitvoering

1. Ga naar het `Actions` tabblad van de GitHub repository om de status van de workflow te controleren.

### 10. Testen van de Docker-image

Beschrijving: Test de Docker-image lokaal of in een testomgeving om te controleren of alles correct werkt.

#### Uitvoering

1. Pull de Docker-image vanuit de GitHub Container Registry.

   ```sh
   docker pull ghcr.io/username/repository/my-docker-app:latest
   ```

2. Run de Docker-image en controleer of de gewenste functionaliteit correct werkt.

   ```sh
   docker run -d -p 8080:80 ghcr.io/username/repository/my-docker-app:latest
   ```

---

Je kunt deze structuur aanpassen en uitbreiden op basis van de specifieke behoeften en complexiteit van je project.