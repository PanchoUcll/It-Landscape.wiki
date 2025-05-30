# Inleiding tot MongoDB

MongoDB is en NoSQL-database die gegevens opslaat in je JSON documenten.
In tegenstelling tot traditionele databases gebruikt MongoDB een flexibele datastructuur, wat het ideaal maakt voor snel veranderende of ongestructureerde gegevens.

## Voordelen van NoSQL en MongoDB

* Flexibele datastructuur 
* Hoge schaalbaarheid
* Gemakkelijk te gebruiken voor ontwikkelaars
* Ondersteunt automatische back-ups

## Praktische toepassing 

* Realtime analytics dashboards 
* CMS
* Iot gegevensopslag 
* Mobiele en webapplicaties met verandelijke data

# Installatie en Beheer

Maak een Folder aan (docker-DB)

![Schermafbeelding 2025-05-31 001018](https://github.com/user-attachments/assets/0a75a6d3-e3b0-44d1-a452-4f6a6e0b1291)

Vervolgens maak je een yml file aan (docker-compose.yml)


![Schermafbeelding 2025-05-31 001107](https://github.com/user-attachments/assets/9699a071-ffae-4101-9728-cf192c16638a)

Start MongoDB met het commando "docker-compose up-d"

![Schermafbeelding 2025-05-30 222950](https://github.com/user-attachments/assets/063e7fd7-5ce4-4fec-bbbd-dd6628818193)

Nu heb je een werkende Mongo Express omgeving, verbonden met je mongoDB container. Deze kan je terugvinden op je localhost:8081

http://localhost:8081/


![Schermafbeelding 2025-05-30 222847](https://github.com/user-attachments/assets/b53a1579-5b37-43c7-b0d9-1fa15e35cea9)






