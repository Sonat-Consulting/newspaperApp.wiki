Vi har lagt inn et oppsett for docker-compose til deg under portainerSetup

## Oppgave 3
1. Naviger til "Resource Groups" velg resource group'en du laget i [Oppgave 1](./Azure-Virtual-Machine-Images) 

![Resource Groups](./images/resource/1_Menu.PNG)

2. Her velger du maskinen du laget, du vil da få opp detaljene du trenger for å koble til maskinen. Se etter "Public IP address", kopier for neste steg.

![Public IP](./images/compose/1_Public_ip.PNG)

3. SSH til maskinen du opprettet i [Oppgave2](./Azure-Virtual-Machine-Images). Dersom du er usikker på hvordan dette gjøres, følg en av guidene under:
	1. SSH på windows med [Putty](http://booster.snabelprat.com/win-putty-guide.html) 
		* Putty kan lastes ned her: [Last ned putty](http://www.putty.org/)
	2. SSH på [mac](http://booster.snabelprat.com/ssh_mac_screens.html)
	3. NB! *Dersom du benyttet deg av "sjefen" som brukernavn, legger vi ut passordet til denne brukeren på slack*
4. Clone git repo som har portainer oppsettet vi skal bruke videre i workshoppen (Git skal være installert på maskinen du har laget)
```
git clone https://github.com/Sonat-Consulting/portainerSetup
```
5. cd inn til portainerSetup folderen
```
cd portainerSetup
```
6. Kjør opp container oppsettet med docker-compose
```
sudo docker-compose up -d
```
7. Sjekker docker-compose logger
```
sudo docker-compose logs
```

Du er nå ferdig og kan fortsette til [Oppgave 4](./Security-Groups)