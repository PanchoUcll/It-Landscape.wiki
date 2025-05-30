# Inleiding tot jouw gekozen CMS
Ik heb gekozen voor Drupal. Drupal is CMS dat gebruikt wordt voor het bouwen en beheren van websites. Het is zeer flexibel en veilig waardoor dit zeer populair is bij onder andere overheidsdiensten, NGO's en grote bedrijven.
Ik koos voor Drupal omdat deze als eerste stond gedocumenteerd in Toledo. 

# Belangrijkste concepten van Drupal
* Content Type: verschillende soorten inhouden zoals "Artikel", "Pagina", "Evenementen" en je kunt zelf types aanmaken.

* Node: Elk stuk content is een node van een bepaalde type

* Thema's: Thema's bepalen de visuele stijl van u website

* Block & Regions: Content kan ik blocks geplaatst worden en worden weergegeven in regions van je thema

* Vieuw: Krachtige tool om lijsten van content te maken

* Achterliggende programmeertaal: Drupal is geschreven in PHP

# Bekende websites die Drupal gebruiken

* Nasa website: https://www.nasa.gov/

* Vlaamse Overheid: https://www.vlaanderen.be/

* Universiteiten (Harvard): https://www.harvard.edu/

* NGO's: https://www.unicef.be/nl

# Installatiegids Dupal in Docker Inc.
Benodigdheden: https://www.docker.com/products/docker-desktop/ en https://code.visualstudio.com/

1. Projectmap aanmaken

Open Visual Studio Code maak een nieuwe map aan met de naam druppal-docker en open die map via VS Code

![Schermafbeelding 2025-05-29 195129](https://github.com/user-attachments/assets/155ea576-a063-4858-a95b-83d163e8e04f)

2. Docker Compose-bestand aanmaken

maak een nieuwe bestand aan in je projectmap: docker-compose.yml en plak onderstaande inhoud in het bestand 

![Schermafbeelding 2025-05-29 195439](https://github.com/user-attachments/assets/59e2bb88-1ccf-44f0-af3e-7e834f77cb39)

* Drupal: Draait Drupal 10-container

* ports: Toegankelijk op http://localhost:8080/

* db: Draait een MariaDB 10.6-container als database

* depends_on: Zorgt dat Drupal pas start nadat de database klaar is

* volumes: Zorgt dat data bewaard blijft, zelfs bij herstart


3. Start je omgeving

Open de terminal in VS Code.

![Schermafbeelding 2025-05-29 211445](https://github.com/user-attachments/assets/42652a62-b8f2-4228-9c3c-e90b75adc757)

vervolgens start je de containers: 
docker-compose up -d



![Schermafbeelding 2025-05-29 204422](https://github.com/user-attachments/assets/8cb37662-5025-49ee-9a59-89d4bfbd3067)

4. Drupal Setup Voltooien

open je browser en ga naar http://localhost:8080/

## Doorloop de Drupal-installatie

1. Taal kiezen: Hier kies je een taal naar keuze.

2. Profiel kiezen: Kies meestal STANDAARD als je nieuw bent.

3. Vereiste controle: Drupal checkt nu of alles goed is ingesteld op de server

4. Database instellen: 
![Schermafbeelding 2025-05-29 204525](https://github.com/user-attachments/assets/ee24c16b-d22b-4c1e-8da6-cfb1471a4749)

5,6 en 7. Website instellen:

![Schermafbeelding 2025-05-29 204911](https://github.com/user-attachments/assets/1d01ac8b-4423-4e1e-9bd3-59bc029aa2b2)


8. Installatie voltooid

![Schermafbeelding 2025-05-29 204938](https://github.com/user-attachments/assets/94b1d5a9-f4af-42c8-9052-6005e46f4acd)


# CV pagina aanmaken

Ik begon met het raadplegen van de introductiepagina van Drupal. Deze biedt drie duidelijke stappen om aan de slag te kunnen gaan. Ik koos voor puntje twee "Inhoud maken".

![Schermafbeelding 2025-05-29 205051](https://github.com/user-attachments/assets/576769e6-208f-4225-ae96-229112eb424a)


Vervolgens ging ik in het beheermenu naar het onderdeel structuur om inhoudstypes toe te voegen. Hier krijg je toegang tot: blokindeling, bloktypes, contactformulier, inhoudstypen, menu's.

![Schermafbeelding 2025-05-29 205518](https://github.com/user-attachments/assets/ed7fbaf8-e3ee-4589-89b5-b6cd4f8f3882)

In het beheeronderdeel structuur selecteerde ik inhoudstypen. Hiermee kun je nieuwe inhoudstypes zoals een cv-pagina aanmaken.

![Schermafbeelding 2025-05-29 220721](https://github.com/user-attachments/assets/4be50239-2df1-4f99-adf6-b3faa5fa9e90)

Tot slot heb ik inhoud toegevoegd op basis van het aangemaakte inhoudstype. Hierin heb ik mijn persoonlijke gegevens, naam, adres, telefoonnummer, geboortedatum, e-mail en een foto weergegeven.





