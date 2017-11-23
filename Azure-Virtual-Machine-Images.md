Vi har laget et Virtual Machine Image som har docker og docker-compose ferdig installert. Du finner dette ved å følge stegene under.

## Oppgave 2 - Virtual Machines

1. Åpne browsere din og skriv inn: [https://portal.azure.com](https://portal.azure.com) Du vil da se en side som ser noenlunde ut som på bildet under. Trykk på "All resources"

![Portalen](./images/image/1_Dashboard.PNG)

2. I filteret finner du "Sonat Playground" på subscription, velg slik at du bare ser ressurser knyttet til dette. Du finner også det du leter i "Resource Group" med navn "AzureFagdagEuropeNorth"

![Resouces](./images/image/1_1_Resources.PNG)

3. Se etter "AzureFagdagUbuntu1604-image

![Ubuntu Image](./images/image/2_UbuntuImage.PNG)

4. Trykk på "AzureFagdagUbuntu1604-image", her velger du "Create VM"

![Ubuntu Image selected](./images/image/3_UbuntuImageCreateVM.PNG)

5. Fyll ut ønskede opplysninger. NB! Bruk "Resource Group" du laget i forrige oppgave her, blir det lettere for deg seinere å finne igjen tjenester du har opprettet. 
*NB! Om du velger brukernavnet "sjefen", vil passordet du velger her, være definert på forhånd. Dette vil bli lagt ut på slack dersom du oppretter denne brukeren*

![Settings a](./images/image/4_Settings_a.PNG)

6. Velg så instans type. Dersom du bare ser et begrenset antall, trykk "View All" bla til du ser DS2_V2 Standard. Denne skal ha 2 vCPU'er og 7 GB minne.

![Instance Type](./images/image/5_InstanceType.PNG)

7. Så kommer instillinger på IP adresse, security group, Virtual Network osv. Dersom du ikke velger noe her, vil alt det du trenger bli opprettet her. Bla til bunnen her og trykk "OK"

![Settings b](./images/image/4_Settings_b.PNG)

* Siste innstiling er Diagonstisk storage account. Velg å lage en ny, som på de andre punktene over.

![settings b2](./images/image/4_Settings_b2.PNG)


Når du har den virtuelle maskinen deployet og klar, kan du fortsette til [Oppgave 3](./Docker-Compose)