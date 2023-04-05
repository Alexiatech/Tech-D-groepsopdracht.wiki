## Client-side components in onze applicatie

In onze applicatie zijn er verschillende client-side componenten die de gebruikerservaring verbeteren en de functionaliteit optimaliseren.

### Location API

Een van de belangrijkste componenten is de Location API. Deze API bepaalt automatisch de locatie van de gebruiker op basis van de input die in het veld 'City' wordt ingevoerd. De API maakt gebruik van de web API om de breedte- en lengtegraad van de gebruiker op te halen en bepaalt vervolgens de locatie. De locatie wordt weergegeven op een kaart en in het invoerveld als de woonplaats van de gebruiker. Als de gebruiker op reis is en zich niet in zijn/haar eigen woonplaats bevindt, kan hij/zij ervoor kiezen om de woonplaats handmatig in te voeren in het invoerveld. Bovendien is er een fallback functie waarbij het oorspronkelijke invoerveld wordt weergegeven als de JavaScript-functionaliteit niet werkt.

<img width="472" alt="Scherm­afbeelding 2023-04-05 om 21 33 23" src="https://user-images.githubusercontent.com/47858242/230185878-5e29b25f-4301-42d0-8f2a-58b1f32b58e5.png">
 
### Input fields

Een andere belangrijke component zijn de input fields. We hebben de gebruikerservaring verbeterd door de verplichte velden te markeren met het 'required' attribute en een '*' toe te voegen om aan te geven dat deze velden moeten worden ingevuld. Voor de velden waarin alleen tekst is toegestaan, zoals voor -en achternaam, hebben we het "pattern" attribute gebruikt om te bepalen welke tekens in het veld kunnen worden gebruikt en welke niet. Om de verplichte velden uit te leggen, hebben we het "title" attribute gebruikt, zodat gebruikers informatie krijgen over wat er precies moet worden ingevuld als ze met hun muis over het veld gaan. Als een verplicht veld niet is ingevuld of onjuist is ingevuld, wordt dit gemarkeerd met een rode rand door gebruik te maken van de ":invalid" property. Om aan te geven dat verplichte velden op de juiste manier zijn ingevuld, hebben wij de ":valid" property gebruikt om deze velden een groene rand te geven.

<img width="477" alt="Scherm­afbeelding 2023-04-05 om 21 32 51" src="https://user-images.githubusercontent.com/47858242/230185911-9c885509-a392-4f56-a30b-54ac1bd959f6.png">

### Submit knop
De submit-knop van het editProfile.ejs formulier heeft ook een JavaScript-functie. Deze functie zorgt ervoor dat de knop groen en klikbaar wordt als alle verplichte velden correct zijn ingevuld. Als een verplicht veld niet is ingevuld of niet correct is ingevuld, wordt de knop rood en niet klikbaar. Als er een bewerking wordt uitgevoerd, wordt de knop groen en klikbaar. Als er geen wijzigingen zijn om op te slaan, blijft de knop grijs en niet klikbaar.

<img width="470" alt="Scherm­afbeelding 2023-04-05 om 21 32 57" src="https://user-images.githubusercontent.com/47858242/230185930-f22cceb6-6913-4119-9b3f-2f0169562ef6.png">

### Hello user
Tot slot hebben we een Hello User functie geïmplementeerd in onze applicatie. Dit is een eenvoudige maar effectieve functie die de aangemelde gebruiker begroet zodra hij/zij op de home page komt. De functie haalt de username op uit de database en plaatst deze vervolgens op de homepage. Als er geen user is aangemeld, gebruikt de functie de fallback 'Welcome user'.