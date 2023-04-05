### Wat is express-session ? 

Express-session zorgt ook voor automatisch aanmaken van een unieke session ID en encryptie van de sessie-informatie voordat deze in de cookie wordt opgeslagen. Dit maakt het moeilijk voor aanvallers om de sessiegegevens te onderscheppen en te manipuleren. Sessie-informatie kan worden gebruikt om de gebruiker te identificeren, toegangscontrole te bieden en persoonlijke instellingen en voorkeuren op te slaan tijdens hun bezoek aan de website.
 

## Voorbeeld session Facebook : <br>
Facebook slaat deze informatie op in een server-side database en gebruikt deze om de gebruiker een gepersonaliseerde ervaring te bieden. Bijvoorbeeld, als de gebruiker vrienden heeft die ook Facebook gebruiken, zal de site dit detecteren en suggesties doen voor andere gebruikers die hij kan kennen.

Als de gebruiker zijn sessie beëindigt door uit te loggen of door zijn browser te sluiten, wordt het sessie-ID verwijderd en kan de gebruiker niet langer worden geïdentificeerd.
<img width="1085" alt="Screenshot 2023-04-04 at 13 47 17" src="https://user-images.githubusercontent.com/118124953/229782253-8afef162-1a3a-436b-9b2d-8d3ebcaf91bb.png">


## Onze webapplicatie 

Voor onze applicatie kunnen wij een express-session gebruiken om te kunnen inloggen. Door tijd te kort hebben wij ervoor gekozen om geen express-session te gebruiken voor onze webapplicatie. wij hebben we onderzocht wat wij nodig zouden hebben om express-session toe te voegen. 

Als wij een session willen toevoegen dan moeten wij een in onze nieuw database maken van "sessions" zodat daar de sessions kunnen worden opgeslagen. als je dit heb gedaan moet je deze aan spreken in je server.js : 
Hier haal de express-session op. <br>
<img width="353" alt="Screenshot 2023-04-04 at 14 02 33" src="https://user-images.githubusercontent.com/118124953/229785700-91a3fe4d-e76e-4e75-ab5a-92a9b5d3eac1.png"> <br>
Dit betekent dat bij elk inkomend verzoek (request) van een gebruiker, de middleware een nieuwe sessie-ID zal genereren, indien deze nog niet bestaat, en deze zal koppelen aan de huidige verzoek (request).
<img width="720" alt="Screenshot 2023-04-04 at 14 02 23" src="https://user-images.githubusercontent.com/118124953/229785705-c34a67ea-5eca-4c1f-a660-89be1d5a3236.png">

De server.js haalt een gebruiker op uit een MongoDB database. 
<img width="521" alt="Screenshot 2023-04-04 at 14 08 45" src="https://user-images.githubusercontent.com/118124953/229787257-0b662c4e-d2b9-4512-bf4a-a9bbe3264355.png">

De informatie over de huidige gebruiker wordt opgeslagen in de user-eigenschap van het sessie-object met behulp van de toekenning-operator =. Dit betekent dat de informatie van de gebruiker kan worden opgehaald en gebruikt in andere delen van de applicatie waar de sessie beschikbaar is. <br>
<img width="249" alt="Screenshot 2023-04-04 at 14 08 50" src="https://user-images.githubusercontent.com/118124953/229787169-c18f09c1-97d2-4d3b-9439-088abe367003.png">

## Homepage session
Wanneer er iemand op de home is ingelogd wordt de username van de Url opgeslagen als session waarde `req.session.gebruikersnaam`. Deze wordt meegeven aan de volgende pagina's die de gebruiker opent. Zo kun je als verschillende gebruikers door de webapp heen navigeren. Het is ons dus uiteindelijk toch gelukt om gebruik te maken van express-session. Het werkt naar behoren, maar is nog niet volledig en is ook nog niet volledig getest of echt alles werkt. Door tijdsnood/tijdsdruk hebben we het nog niet volledig kunnen testen of perfect uit kunnen werken, maar in de gevallen die wij getest hebben is het gelukt. Als we meer tijd hadden gehad, zouden we dit perfectioneren en volledig foutloos werkend krijgen.


