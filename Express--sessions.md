### wat is express-session ? 

Express-session zorgt ook voor automatisch aanmaken van een unieke session ID en encryptie van de sessie-informatie voordat deze in de cookie wordt opgeslagen. Dit maakt het moeilijk voor aanvallers om de sessiegegevens te onderscheppen en te manipuleren. Sessie-informatie kan worden gebruikt om de gebruiker te identificeren, toegangscontrole te bieden en persoonlijke instellingen en voorkeuren op te slaan tijdens hun bezoek aan de website.

voor onze applicatie kunnen wij een express session gebruiken. zodat de gebruiker dingen kan aanpassen 

const session = require('express-session');
const app = express();

app.use(session({
    secret: 'geheime sleutel',
    resave: false,
    saveUninitialized: false,
    cookie: { secure: true }
}));

## voorbeeld session Facebook : <br>
Facebook slaat deze informatie op in een server-side database en gebruikt deze om de gebruiker een gepersonaliseerde ervaring te bieden. Bijvoorbeeld, als de gebruiker vrienden heeft die ook Facebook gebruiken, zal de site dit detecteren en suggesties doen voor andere gebruikers die hij kan kennen.

Als de gebruiker zijn sessie beëindigt door uit te loggen of door zijn browser te sluiten, wordt het sessie-ID verwijderd en kan de gebruiker niet langer worden geïdentificeerd.
<img width="1085" alt="Screenshot 2023-04-04 at 13 47 17" src="https://user-images.githubusercontent.com/118124953/229782253-8afef162-1a3a-436b-9b2d-8d3ebcaf91bb.png">



