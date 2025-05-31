# Wat is CI/CD?

CI/CD staat voor Continuous Integration / Continuous Deployment
CI gaat automatisch testen en bouwen van je applicatie bij elke wijziging 
CD gaat automatisch publiceren of deployen van je app bv via Docker.

## Waarom is CI/CD handig?
* Minder fouten
* Sneller ontwikkelen
* Altijd up-to-date
* Geen handmatige deploys 

#  Het opzetten van een CI/CD pipeline

Ik begon met het downloaden van de officiële Docker voorbeeldapplicatie.

* git clone https://github.com/PanchoUcll/docker-ci-cd.git

(ik maakte in het begin een fout door geen naam op te geven bij het toevoegen van de remote)

Vervolgens navigeerde ik naar de juiste map waar de applicatie staat.

* cd getting-started

Dan maakte ik van de git een lokale repository.

* git init

Erna hernoemde ik mijn "master" naar "main", Dit omdat Github standaard de main branch gebruikt.

* git branch -M main

Als voorlaatste stap voegde ik alle bestanden toe aan Git en maakte een commit.

* git add

* git commit -m "Initial commit"

Ten slotte pushde ik alles naar Github

* git push -u origin main




![Schermafbeelding 2025-05-31 152528](https://github.com/user-attachments/assets/7fc6d72b-c983-404d-b7aa-c33eeac212df)




