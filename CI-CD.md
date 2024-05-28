**Inleiding:**

Een CI/CD (Continuous Integration/Continuous Deployment) pipeline is een essentieel onderdeel van moderne softwareontwikkeling. Het stelt ontwikkelaars in staat om code snel en efficiënt te testen, integreren en implementeren. In deze wiki gaan we stap voor stap door het proces van het opzetten van een CI/CD pipeline om Docker images automatisch naar de GitHub Container Registry te pushen.

---

**Stappenplan:**

1. **Dockerfile maken:**
   - Maak een Dockerfile in de hoofdmap van je project met de configuratie voor je Docker image. Dit omvat het specificeren van de basisafbeelding, het instellen van de werkdirectory, het kopiëren van bestanden, het installeren van afhankelijkheden, het instellen van het opstartcommando en het blootstellen van de poort.

2. **GitHub Actions configureren:**
   - Maak een GitHub Actions workflow aan om het bouwen en pushen van Docker images te automatiseren. Dit omvat het maken van een YAML-bestand (bijvoorbeeld docker-publish.yml) in de .github/workflows directory van je repository, waarin de stappen voor het inloggen, bouwen en pushen van het Docker image worden gespecificeerd.

3. **GitHub Personal Access Token genereren:**
   - Ga naar je GitHub instellingen en genereer een Personal Access Token (PAT) met de scopes repo, write:packages en read:packages. Kopieer de gegenereerde token.

4. **Token toevoegen als een secret:**
   - Ga naar de instellingen van je GitHub repository en voeg de gekopieerde token toe als een geheim (secret) met een beschrijvende naam, bijvoorbeeld GHCR_PAT.

---

**Voorbeeld Workflow:**

Hieronder staat een voorbeeld van een GitHub Actions workflow die wordt gebruikt om het Docker image automatisch te bouwen en te pushen:

```yaml
name: Publish Docker image

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Log in to GitHub Container Registry
      run: echo ${{ secrets.GHCR_PAT }} | docker login ghcr.io -u ${{ github.actor }} --password-stdin

    - name: Build Docker image
      run: docker build . -t ghcr.io/${{ github.repository }}/getting-started:${{ github.sha }}

    - name: Push Docker image
      run: docker push ghcr.io/${{ github.repository }}/getting-started:${{ github.sha }}
```

Deze workflow wordt geactiveerd bij elke push naar de main branch, bouwt het Docker image, en pusht het vervolgens naar de GitHub Container Registry.

---

**Verwijzingen:**

- [GitHub Actions documentatie](https://docs.github.com/en/actions)
- [Docker documentatie](https://docs.docker.com/)
- [GitHub Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

---

**Conclusie:**

Met dit stappenplan kunnen ontwikkelaars een volledig geautomatiseerde CI/CD pipeline opzetten om Docker images automatisch naar de GitHub Container Registry te pushen bij elke code push naar de main branch. Door het volgen van deze stappen kunnen ontwikkelaars de productiviteit verhogen en de ontwikkelingsworkflow stroomlijnen.