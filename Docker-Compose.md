Vi har lagt inn et oppsett for docker-compose til deg under portainerSetup

## Oppgave 3
1. SSH til maskinen du opprette i [Oppgave2](./Azure-Virtual-Machine-Images). Dersom du er usikker på hvordan dette gjøres, følg en av guidene under:
	1. SSH på windows med [Putty](http://booster.snabelprat.com/win-putty-guide.html)
	2. SSH på [mac](http://booster.snabelprat.com/ssh_mac_screens.html)
2. Clone git repo som har portainer oppsettet vi skal bruke videre i workshoppen (Git skal være installert på maskinen du har laget)
```
git clone https://github.com/Modulus/portainerSetup.git
```
3. cd inn til portainerSetup folderen
```
cd portainerSetup
```
4. Kjør opp container oppsettet med docker-compose
```
docker-compose up -d
```
5. Sjekker docker-compose logger
```
docker-compose logs
```

Du er nå ferdig og kan fortsette til [Oppgave 4](./Portainer)