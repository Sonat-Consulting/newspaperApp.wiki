## Oppgave 4 - Security Groups
1. Når du laget maskinen i [Oppgave 2](./Azure-Virtual-Machine-Images) valgte du å opprette en sikkerhets gruppe knyttet til denne virtuelle maskinen. Åpne "All resources" via Azure hovedmenyen

![Resources](./images/resource/1_Menu.PNG)

2. Velg din Resource Group i filteret

![Resource Group](./images/resource/4_Group.PNG)

3. Trykk på den virtuelle maskinen du laget i  [Oppgave 2](./Azure-Virtual-Machine-Images). Evt. ser du etter en ressurs med type "Virtual Machine" Når du får opp settings, velger du "Networking". Du vil her få opp regler for portåpninger.

![Ports](./images/security/2_Nettworking.PNG)

4. Trykk på "Add inbound port rule"

![Inbound](./images/security/3_inbound.PNG)

5. Fyll ut port åpninger for port 80 slik. Trykk "OK"

![HTTP](./images/security/4_Port.PNG)

6. I denne fanen vil du se "Public IP" øvers på skjermen. Kopier denne ut og lim denne inn i en ny fane i nettleseren din, legg til /portainer slik at det da blir http://13.79.224.165/portainer i dette eksempelet. Bytt da ipadressen ut med din public ip.

![IP](./images/security/5_Ip.PNG)

Du er nå ferdig med Oppgave 4 og kan fortsette med [Oppgave 5](./Portainer)