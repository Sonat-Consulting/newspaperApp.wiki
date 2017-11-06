## Oppgave 6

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

6. Under "Portainer Settings" velger du "Docker Registries"

![Portainer Registry](./images/registry/6_portainer_registries.PNG)

7. Når du får opp settings, trykker du "Add registry"

![Add registry](./images/registry/7_Registry_add.PNG)

8. Her legger du så inn opplysninger fra steg 6. 

![Registry credentials](./images/registry/8_Credentials.PNG)

Resultatet vil da se noenlunde slik ut:

![Registry added](./images/registry/9_Added.PNG)