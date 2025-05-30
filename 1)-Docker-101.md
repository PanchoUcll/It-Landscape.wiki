# Wat is Docker?
Docker is een programma voor het bouwen, verzenden en draaien van applicaties in containers. In een container zit alles wat je software nodig heeft zoals: code, een bibliotheek, instellingen. Hierdoor ontstaat er:

Portabiliteit: Containers werken overal (lokaal, server, cloud). 

Consistentie: Het vermijd "het werkt op mijn machine" problemen.

Efficiëntie: Gebruikt minder geheugen

Isolatie: Containers starten snel, als er een probleem is beïnvloed dit de andere containers niet.


# Waarom wordt Docker gebruikt?
1. Consistente omgeving
Iedereen (Testers en ontwikkelaars) werk(t)en altijd met dezelfde containerbeeld. Zo weet je zeker dat je code 
overal op dezelfde manier werkt.

2. Snelle deployment
Containers zijn snel in opstarten en licht in gewicht. Dit versnelt (CI/CD) piplines.

3. Schaalbaarheid
Door snelle opstart en lage footprint kunnen duizenden containers tegelijk naast elkaar horizontaal draaien. Dat gaat snel en kost weinig extra geheugen of schijfruimte

4. Microservices
Je kunt één grote applicatie opsplitsen in kleinere onderdelen, elk in een eigen container. Dat maakt onderhoud en uitbreiding overzichtelijker.

# Geschiedenis Docker
In 2010 richtten Kamel Founadi, Solomon Hykes en Sebastien Pahl in Parijs het bedrijf dotCloud Inc. op. Ze werkten aan een platform om makkelijk applicaties in de cloud te draaien. Tijdens dat project bedachten ze een slimmere manier om software in containers te draaien.

In 2013 maakten ze deze technologie open-source onder de naam Docker. Het doel was software makkelijk te verpakken zodat het overal hetzelfde draaide, van je laptop tot de cloud.

Doordat Docker zo populair werd, veranderde dotCloud zijn naam naar Docker Inc. in 2013. Daarna groeide het snel, met samenwerkingen met grote Tech bedrijven zoals Microsoft, Google en Amazon.

Vandaag de dag is Docker Inc. een standaardtool voor developers, vooral in combinatie met Kubernetes.

Kubernetes: Een robot die jouw containers automatisch opstart, verdeelt en in de gaten houdt

# Installatie Docker

 ga naar: https://www.docker.com/products/docker-desktop/

of klik op de volgende link (alleen als je bezit over een Windows AMD64): https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module

![Schermafbeelding 2025-05-27 214628](https://github.com/user-attachments/assets/424c6579-b5c7-401b-a005-87af17c2ca65)

![Schermafbeelding 2025-05-27 214644](https://github.com/user-attachments/assets/1e423c9e-aeca-4018-ad34-d751e37d7083)

dubbel klik op het gedownloade bestand

![Schermafbeelding 2025-05-27 215122](https://github.com/user-attachments/assets/748ab1dd-7caf-4f74-a6e5-0e7fb5046f99)

Als de installatie is gelukt klik op close.
Docker voegt dingen toe aan je systeem die pas na een herstart werken.
Zoek naar "Docker Desktop" in je startmenu en open het.

![Schermafbeelding 2025-05-27 221908](https://github.com/user-attachments/assets/18719e5c-5883-425e-97af-17ce1e84023f)

Voer de commando "docker --version" in zo zie je over welke versie van Docker Inc. je bezit.


# Wat is een Dockerfile?
Een Dockerfile is een tekstbestand waarin staat hoe je een Docker image moet bouwen.
Het bevat instructies zoals:

* welk besturingssysteem je gebruikt

* welk software je installeert

* welk bestanden je toevoegt

* welk commando je app opstart

De Dockerfile wordt dus kort gezegd gebruikt voor een eigen container-image te maken.

# Wat is een Docker Compose?
Docker Compose is een tool waarmee je meerdere containers tegelijk kunt opstarten met één configuratiebestand (docker-compose.yml). Ipv alles apart op te starten kan je nu met Docker Compose alles in één keer opstarten.

Docker Compose is ideaal voor:

* Meerdere containers die samenwerken

* Testomgeving
 
* Lokale ontwikkeling 




