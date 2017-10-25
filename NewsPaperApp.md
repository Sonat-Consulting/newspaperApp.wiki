## Oppgave 7

Denne oppgaven vil gi deg tilgang til en docker container som kjører et REST-API. Dette apiet tar inn en url til en nettavis som request-parameter. Og gir deg tilbake en liste med de siste synlige artiklene på nettsiden med nøkkelord, forfatter, hovedbilde, oppsummering av innholdet mm. 
Dette apiet vil kunne analysere nettaviser på Norsk, Engelsk, Spansk, Portugisisk, Fransk, Dansk, Finsk, Mandarin, Tysk t.o.m Russisk.

1. SSH til den virtuelle maskinen du laget i [Oppgave 2](./Azure-Virtual-Machine-Images)

2. Clone repoet fra git 
```
git clone https://github.com/Sonat-Consulting/newspaperApp.git
```
3. cd inn i folderen du clonet repoet til
```
cd newspaperApp
```
4. Bruk docker-compose til å bygge containeren. *Veldig viktig at du velger "build" her og ikke starter en container basert på Docker Imaget du bygger i dette steget* 
```
docker-compose build
```

5. Åpne Portainer urlen du åpnet i [Oppgave 5](/.Portainer)
Dette vil være http://publicip/portainer


