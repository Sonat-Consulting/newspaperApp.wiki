## Oppgave 7

Du skal nå opprette en container registry for docker containere. Deretter skal du knytte denne til portainer instansen du satt opp i [Oppgave 5](./Portainer). Deretter skal du deploye en docker container via Portainer.

1. I menyen på portalen, trykker du "New"

![new](./images/registry/1_New.PNG)

2. Så velger du "Container" i menyen, deretter velger du "Azure Container Registry"

![Container](./images/registry/2_Container_Registry.PNG)

3. Fyll inn settings for din Azure Container Registry, her bør du gjenbruke "Resource Group" fra [Oppgave 1](./Resource-Groups)

![Settings](./images/registry/3_Settings.PNG)

4. Du vil nå kunne se din nyoppretede "Azure Container Registry" under Hovedmenyen -> "All Resources" -> velg din resource group. Trykk så på din nyopprettede Registry for å se på settings.

![Registry resource](./images/registry/4_Resource.PNG) 

5. Når du får opp settings trykk på "Access keys", denne ligger øverst på "Settings" Listen

![Access keys](./images/registry/5_Access_keys.PNG)

6. Her ser du "Login Server" "Username", "password" og "password2". Ha denne siden åpen, du trenger disse detaljene for de neste stegene.

![Password](./images/registry/5_Passwords.PNG)

7. Åpne en ny fane i nettleseren din, åpne så portainer dashboardet på portainer instansen du laget i [Oppgave 5](./Portainer)
![Portainer Dashboard](./images/portainer/3_Dashboard.PNG)

6. Under "Portainer Settings" velger du "Registries"

![Portainer Registry](./images/registry/6_portainer_registries.PNG)

7. Når du får opp settings, trykker du "Add registry"

![Add registry](./images/registry/7_Registry_add.PNG)

8. Her legger du så inn opplysninger fra steg 6. 

![Registry credentials](./images/registry/8_Credentials.PNG)

Resultatet vil da se noenlunde slik ut:

![Registry added](./images/registry/9_Added.PNG)

9. Naviger til "Images" i hoved menyen

![Menu images](./images/newspaperApp/6_Containers.PNG)

![Newspaper image](./images/newspaperApp/1_ImageList.PNG)

10. Lag en tag på newspaperApp imaget, knytt dette mot registrien du laget tidligere i oppgaven. Husk å oppgi en versjon, denne kan være vilkårlig. Trykk på "Tag" når du er ferdig

![Tag](./images/newspaperApp/2_Tag.PNG)

Du vil få en melding når taggingen gikk bra

![Tagged](./images/newspaperApp/3_tagged.PNG)

Trykk så på "Upload"-knappen. (Disken med pil opp) på imaget du nettopp tagget.

![Upload](./images/newspaperApp/4_Upload1.PNG)

Vent til du får beskjed at upload gikk bra. NB! Dette kan ta litt tid, så vær vennlig å vente...

![Upload ok](./images/newspaperApp/5_Upload2.PNG)

11. Du skal nå lage en container instans av denne. Husk å stoppe en evt. newspaperApp container, dersom du har en kjørende. I menyen til portainer, trykker du på "Containers" -> "Add container"

![Containers](./images/newspaperApp/6_Containers.PNG)

![Containers Add](./images/newspaperApp/7_AddContainer.PNG)

* Fyll så ut instillinger for newspaperApp containeren. Husk at port 5000 må eksponeres, slik at nginx kan nå containeren internt. Trykk på "map additional ports" og legg inn 5000 og 5000

![CreateContainer](./images/registry/14_CreateContainer.PNG)

* Legg inn en variablel under "Env", trykk "add environment variable" og sett "ARTICLE_AMOUNT" til en fornuftig verdi. (Her satt til 25). Dette er for å begrense hvor mange articler som blir parset av appliaksjonen.
![Environment vars](./images/registry/19_container.PNG)

12. Trykk så på "Start container"

![Start](./images/registry/15_StartContainer.PNG)

Dersom du trykker på "Containers" får du opp en liste over status på alle containere på vm'en din.

![Staring](./images/registry/16_Staring.PNG)

Etter en liten stund skal containeren kjøre og være "healthy". Husk du må trykke på "Refresh" her

![Healty](./images/registry/containers_finished.PNG)


13. For å teste at api'et du nå har deployet funger, må du åpne en ny port. I hovedmenyen velger du "Virtual Machines". Her velger du maskinene du laget tidligere.

![Virtual Machines](./images/newspaperApp/8_VM.PNG)


14. Åpne "Networking" i settings for maskinen din.

![Networking](./images/newspaperApp/9_Networking.PNG)

15. Trykk på "Add inbound port rule"

![Inbound](./images/newspaperApp/10_Inbound.PNG)

16. Fyll ut portinstillinger slik. Du trenger å eksponere port 5000, siden det er denne som er satt opp for denne containeren tidligere i denne oppgaven.

![Ports](./images/newspaperApp/11_Port.PNG)

17. Åpne nettleseren din med public ip og port 5000. Du må også ha en request parameter. Fra eksempelet blir dette da http://13.79.224.165:5000/?url=vg.no

![Test](./images/newspaperApp/12_Test.PNG)

Du er nå ferdig med alle oppgavene i denne delen :D