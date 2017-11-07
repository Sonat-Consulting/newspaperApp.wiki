## Oppgave 5
Du må ha fullført [Oppgave 4](./Security-Groups) før du kan ta denne oppgaven. Dersom du kjenner godt til docker og docker-compose, kan du godt løse de andre oppgavene uten Portainer. Men resten av oppgavene benytter seg av dette verktøyet.

1. Finn "Public IP address" til den virtuelle maskinen du laget tidligere
2. Åpne en nettleser fane og lim denne inn, og legg til /portainer "http://ipadresse/portainer" trykk Enter

![Url](./images/portainer/0_PortainerIp.PNG)

3. Du vil nå få spørsmål om å opprette en admin bruker i portainer. Gjør dette.

![Portainer Admin](./images/portainer/1_AdminUser.PNG)

4. Neste dialog vil be deg om å koble til en unix socket. Her velger du "local", trykk connect

![Socket](./images/portainer/2_local.PNG)

5. Du får nå opp dashboardet til portainer. Se deg litt rundt her for å bli kjent. Legg spesielt merke til "Images" og "Containers"

![Dashboard](./images/portainer/3_Dashboard.PNG)

Du er nå klar til å begynne på [Oppgave 6](./Azure-Docker-Registry)