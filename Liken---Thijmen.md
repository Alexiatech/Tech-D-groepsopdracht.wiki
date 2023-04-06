## Mijn aandeel

Ik vindt de samenwerking in onze groep fijn! We hebben goed gewerkt met de [Planning tools](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/planning-tools). Ik heb geprobeerd de wiki up to date te houden met informatie die belangrijk was op het moment. Dit deden ik en alexia zoveel mogelijk samen. We hebben de front end eerst gemaakt en daarna de functionaliteiten uitgewerkt. Maar omdat mijn pagina home.ejs zoveel connectie heeft met de andere pagina's (functionaliteiten) kwamen we weleens in de knel. Toch vonden we samen altijd wel een oplossingen op problemen. Ik heb veel andere mensen kunnen helpen en andere hebben mij weer kunnen helpen, dus dat is fijn. De pagina's die ik heb uitgewerkt zijn vindt je hieronder in de inhoudsopgave.

## Inhoudsopgave

Hieronder kan je gemakkelijk navigeren naar het stukje code waarnaar jij benieuwd bent!

* ## [EJS (HTML) Structuur](#EJS-Structuur)

* ### [Home.ejs](#Home.ejs)
1. [Navigatiebalk](#Navigatiebalk)
2. [Opgeslagen films bekijken (STER)](#Opgeslagen-films-bekijken-(STER))
3. [Zoekbalk](#Zoekbalk)
4. [Welkomstbericht](#Welkomstbericht)
5. [MovieMatcher-knop](#MovieMatcher-knop)
6. [Opgeslagen films](#Opgeslagen-films)
7. [Filmlijst per genre](#Filmlijst-per-genre)

* ### [moviePage.ejs](#moviePage.ejs)
1. [Navigatie](#Navigatie)
2. [Filmtitel en poster](#Filmtitel-en-poster)
3. [Beoordelingssysteem](#Beoordelingssysteem)
4. [Beschrijving en extra informatie ](#Beschrijving-en-extra-informatie )
5. [Play Movie & Add movie](#Play-Movie-&-Add-movie)
6. [Terug naar de hoofdpagina](#Terug-naar-de-hoofdpagina)
7. [JavaScript-functionaliteit](#JavaScript-functionaliteit)

* ## [Server-side Javascript](#Serverside-Javascript)

* ### [thijmenroutese.js](#thijmenroutese.js)
1. [Middleware om CSS-bestanden te serveren](#Middleware-om-CSS-bestanden-te-serveren)
2. [Lijst op genre](#Lijst-op-genre)
3. [Route voor het renderen van de homepagina](#Route-voor-het-renderen-van-de-homepagina)
4. [Route voor het renderen van de filmpagina](#Route-voor-het-renderen-van-de-filmpagina)
5. [Route om een film op te slaan in de savedMovies-collectie](#Route-om-een-film-op-te-slaan-in-de-savedMovies-collectie)
6. [Route om opgeslagen films op te halen uit de savedMovies-collectie](#Route-om-opgeslagen-films-op-te-halen-uit-de-savedMovies-collectie)
7. [Route om de opgeslagen status van een film te wijzigen](#Route-om-de-opgeslagen-status-van-een-film-te-wijzigen)
8. [Route om de opgeslagen status van een film te controleren en te behouden.](#Route-om-de-opgeslagen-status-van-een-film-te-controleren-en-te-behouden)

* ## [Client-side Javscript](#Clientside-Javscript)

* ### [moviePage.js](#moviePage.js)
1. [Sterrenbeoordeling](#Sterrenbeoordeling)
2. [Read More/Less functie](#Read-More/Less-functie)
3. [Add to Movies You Like](#Add-to-Movies-You-Like)
4. [Functie Controleer of de film is opgeslagen](#Functie-Controleer-of-de-film-is-opgeslagen)
5. [Functie Wijzig de opgeslagen status van een film](#Functie-Wijzig-de-opgeslagen-status-van-een-film)


## EJS-Structuur

### `Home.ejs`

Deze pagina is een homepagina voor onze app "MovieMatcher". Vanuit deze pagina kan je navigeren naar elke functionaliteit van de MovieMatcher applicatie. 

* #### Navigatiebalk 

Onderaan de applicatie is een navigatiebalk met links naar verschillende delen van de website. De links worden weergegeven met iconen voor home, zoeken, (chat werkt niet) en profiel.

* #### Opgeslagen films bekijken (STER)

Vanuit de home pagina kan je ook gemakkelijk een overzicht openen van de opgeslagen films door op de ster rechts boven aan de homepagina te klikken. Deze verwijst de gebruiker door naar de feature van Lars waarin je meerdere films kan selecteren en kan verwijderen.

* #### Zoekbalk 

Er is een zoekbalk waarmee gebruikers naar films kunnen zoeken door een zoekterm in te voeren en op de zoekknop te klikken.

* #### Welkomstbericht 

Er is een welkomstbericht dat de gebruiker (Larsvv) begroet en de gebruiker eigenlijk uitnodigt om een film te kiezen om te bekijken.

* #### MovieMatcher-knop 

Er is een knop die de gebruiker doorverwijst naar een pagina waar ze de "MovieMatcher" kunnen proberen, dit is de functionaliteit waarbij er een gebruiker aan een film wordt gematched door een stappenplan te gaan.

* #### Opgeslagen films 

Er is een verschijnt een opgeslagen lijst zodra een gebruiker een film heeft opgeslagen in de moviePage.ejs. Deze film wordt opgeslagen in de database in de user collectie. Er wordt een array van Likes toegevoegd waarin de opgeslagen films worden opgeslagen. De gegevens in deze array worden ingeladen op de home.ejs. Zolang er nog geen films zijn opgeslagen word er een afbeelding laten zie die de gebruiker uitlegt hoe je een film kan opslaan. 

* #### Filmlijst per genre 

In dit gedeelte worden films per genre weergegeven, zoals Actie, Cartoon, Horror en Sport. Elk genre heeft zijn eigen lijst met filmitems, waarbij elke film wordt weergegeven met een afbeelding, titel en een link naar de filmpagina. Deze gegevens haal ik op in de movie collectie waarin de gegevens van de films staan bewaard. Elke film heeft een bepaald genre en ik heb ervoor gezorgd dat elk genre wordt ingeladen als een unieke lijst met een unieke titel.

De home.ejs pagina is er dus vooral om gebruikers te helpen bij het ontdekken en opslaan van films, en om de gebruiker naar een andere pagina te leiden.

### `moviePage.ejs`

Deze pagina biedt verschillende functionaliteiten die verband houden met een specifieke film. Hieronder staan de belangrijkste functionaliteiten:

* #### Navigatie

Er is een navigatiebalk onderaan de pagina met links naar de homepagina, zoekfunctie, (chatfunctie) en het gebruikersprofiel.

* #### Filmtitel en poster

De filmtitel wordt weergegeven, samen met een afbeelding van de film poster.

* #### Beoordelingssysteem

Gebruikers kunnen een film beoordelen met behulp van een ons 5 sterrensysteem. Ze kunnen kiezen uit 0 tot 5 sterren.

* #### Beschrijving en extra informatie 

Er wordt een korte beschrijving van de film weergegeven, met de mogelijkheid om op "Lees meer" te klikken om de volledige beschrijving te lezen. Onder de beschrijving worden ook het genre en de beschikbare talen van de film weergegeven. Deze zullen ook automatisch toegevoegd worden als je een genre of taal handmatig zou toevoegen in de mongodb database. Youri maakt ook gebruik van de informatie die ik hier weergeef.

* #### Play Movie & Add movie

Gebruikers kunnen op de "Play Movie" knop klikken om de film af te spelen, en op de "Add to 'Movies You Like'" knop om de film toe te voegen aan hun persoonlijke lijst met films die ze leuk vinden.

* #### Terug naar de hoofdpagina 

Er is een link om terug te keren naar de homepagina/

* #### JavaScript-functionaliteit 

De moviePage.js script zorgt voor de interactieve elementen van de pagina, zoals het uitbreiden en samenvouwen van de filmbeschrijving, het sterren beoordelingsysteem en het toevoegen van films aan de "Movies You Like"-lijst op de home.ejs.


Deze pagina is ontworpen om gebruikers gedetailleerde informatie over een bepaalde film te geven en hun waardoor ze een film kunnen beoordelen, te bekijken en toe te voegen aan hun favorietenlijst.


## Serverside-Javascript

### `thijmenRoutes.js`

bevat:

* routes
* middleware 
* functies 

Het is verantwoordelijk voor de routes van de `home.ejs` en `moviePage.ejs` die communiceren met de "Moviemates" MongoDB-database om films op te halen, op te slaan en te verwijderen. Dit bestand biedt de functionaliteit voor het weergeven van films op basis van hun genre, het opslaan van films, het ophalen van opgeslagen films en het bijwerken van de opgeslagen status van een film.

Hier is een overzicht van de functionaliteiten van het bestand:

* #### Middleware om CSS-bestanden te serveren

Deze middleware zorgt ervoor dat CSS-bestanden correct worden geserveerd met het juiste 'Content-Type' header. Hiermee kan de browser de CSS correct interpreteren en toepassen op de webpagina.

```Javascript
router.use('/static/styles', express.static(path.join(__dirname, '../static/styles'), {
  setHeaders: (res) => {
    res.setHeader('Content-Type', 'text/css');
  }
}));
```

* #### Lijst op genre

Functie getMoviesByGenre om films op te halen op basis van genre uit de "Movies"-collectie. Deze functie haalt films op basis van het gegeven genre uit de "Movies"-collectie in de MongoDB-database. Het wordt gebruikt om films per genre op de homepagina weer te geven.

```Javascript
async function getMoviesByGenre(genre) {
  // code om films op te halen op basis van genre
}
```

* #### Route voor het renderen van de homepagina

Deze route haalt films op per genre en opgeslagen films uit de database en rendert de homepagina met deze gegevens.

```Javascript
router.get('/', async (req, res) => {
  // code om homepagina te renderen met films per genre en opgeslagen films
});
```

* #### Route voor het renderen van de filmpagina

Deze route haalt een specifieke film op basis van het film-ID uit de "Movies"-collectie en rendert de filmpagina met de opgehaalde gegevens.

```Javascript
router.get('/movie/:id', async (req, res) => {
  // code om filmpagina te renderen met een specifieke film
});
```

* #### Route om een film op te slaan in de savedMovies-collectie

Deze route slaat een film op in de "savedMovies"-collectie van de database wanneer een POST-verzoek wordt ontvangen met het film-ID in de route-parameter.

```Javascript
router.post('/save-movie/:id', async (req, res) => {
  // code om film op te slaan in de 'savedMovies'-collectie
});
```



## Clientside-Javscript [ES6](https://www.w3schools.com/js/js_es6.asp)

### `moviePage.js`

Deze pagina verbeterd de gebruikers ervaring door interactieve elementen en functionaliteiten toe te voegen.

* #### Sterrenbeoordeling

Hiermee kunnen gebruikers een beoordeling kiezen, puur voor de visuele look en functionaliteit. Het idee was eigenlijk dat de beoordeling naar de server gestuurd wordt en dat we op deze beoordeling kunnen filteren. Door de stuurBeoordeling-functie te gebruiken, maar dat was een nice-to-have dingetje.

* #### Read More/Less functie

Deze functionaliteit toont of verbergt extra tekst op de detailpagina. Wanneer de "read-more" knop wordt geklikt, wordt de extra tekst getoond en wordt de "read-less" knop zichtbaar. Wanneer de "read-less" knop wordt geklikt, wordt de extra tekst verborgen en wordt de "read-more" knop weer zichtbaar.

* #### Add to Movies You Like

Hiermee kunnen gebruikers een film toevoegen aan of verwijderen uit hun lijst met favoriete films. De code voegt een eventlistener toe aan de "add-to-movies" knop. Wanneer deze knop wordt geklikt, wordt de opgeslagen status van de film opgehaald en bijgewerkt met behulp van de toggleSavedMovie-functie. De knoptekst, kleur en afbeelding worden ook bijgewerkt op basis van de opgeslagen status.

* #### Functie Controleer of de film is opgeslagen

```Javascript
Functie checkIfMovieIsSaved:
```

Deze functie controleert of een film al is opgeslagen in de lijst met favoriete films van een gebruiker. Dit wordt gedaan door een aanvraag te sturen naar de server met het film-ID. De server retourneert vervolgens de opgeslagen status van de film.

* #### Functie Wijzig de opgeslagen status van een film

```Javascript
Functie toggleSavedMovie:
```

Deze functie wijzigt de opgeslagen status van een film door een verzoek naar de server te sturen met het film-ID en de nieuwe opgeslagen status. De server verwerkt dit verzoek en retourneert de bijgewerkte opgeslagen status.

