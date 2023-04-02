## Server-side Javascript [Node.js](https://nodejs.org/en)

### `thijmenRoutes.js`

thijmenroutes.js bevat verschillende routes, middleware en functies voor de MovieMatch applicatie. Het is verantwoordelijk voor de routes van de `home.ejs` en `moviePage.ejs` die communiceren met de "Moviemates" MongoDB-database om films op te halen, op te slaan en te verwijderen. Dit bestand biedt de functionaliteit voor het weergeven van films op basis van hun genre, het opslaan van films, het ophalen van opgeslagen films en het bijwerken van de opgeslagen status van een film.

Hier is een overzicht van de functionaliteiten van het bestand:

`1. Middleware om CSS-bestanden te serveren.`

Deze middleware zorgt ervoor dat CSS-bestanden correct worden geserveerd met het juiste 'Content-Type' header. Hiermee kan de browser de CSS correct interpreteren en toepassen op de webpagina.

```Javascript
router.use('/static/styles', express.static(path.join(__dirname, '../static/styles'), {
  setHeaders: (res) => {
    res.setHeader('Content-Type', 'text/css');
  }
}));
```

`2. Functie getMoviesByGenre om films op te halen op basis van genre uit de "Movies"-collectie.`

Deze functie haalt films op basis van het gegeven genre uit de "Movies"-collectie in de MongoDB-database. Het wordt gebruikt om films per genre op de homepagina weer te geven.

```Javascript
async function getMoviesByGenre(genre) {
  // code om films op te halen op basis van genre
}
```

`3. Route voor het renderen van de homepagina, die films per genre en opgeslagen films ophaalt en weergeeft.`

Deze route haalt films op per genre en opgeslagen films uit de database en rendert de homepagina met deze gegevens.

```Javascript
router.get('/', async (req, res) => {
  // code om homepagina te renderen met films per genre en opgeslagen films
});
```

`4. Route voor het renderen van de filmpagina, waarbij een enkele film wordt opgehaald op basis van het film-ID.`

Deze route haalt een specifieke film op basis van het film-ID uit de "Movies"-collectie en rendert de filmpagina met de opgehaalde gegevens.

```Javascript
router.get('/movie/:id', async (req, res) => {
  // code om filmpagina te renderen met een specifieke film
});
```

`5. Route om een film op te slaan in de "savedMovies"-collectie.`

Deze route slaat een film op in de "savedMovies"-collectie van de database wanneer een POST-verzoek wordt ontvangen met het film-ID in de route-parameter.

```Javascript
router.post('/save-movie/:id', async (req, res) => {
  // code om film op te slaan in de 'savedMovies'-collectie
});
```

`6. Route om opgeslagen films op te halen uit de "savedMovies"-collectie.`

Deze route haalt alle opgeslagen films uit de "savedMovies"-collectie en stuurt ze als JSON terug naar de client.

```Javascript
router.get('/saved-movies', async (req, res) => {
  // code om opgeslagen films op te halen uit de 'savedMovies'-collectie
});

```

`7. Route om de opgeslagen status van een film te wijzigen (tussen opgeslagen en niet-opgeslagen).`

Deze route controleert of een film al is opgeslagen. Zo ja, dan wordt de film verwijderd uit de "savedMovies"-collectie. Zo nee, dan wordt de film opgeslagen in de "savedMovies"-collectie.

```Javascript
router.post('/toggle-movie/:movieId', async (req, res) => {
  // code om de opgeslagen status van een film te wijzigen
});

```

`8. Route om de opgeslagen status van een film te controleren en te behouden.`

Deze route controleert of een film is opgeslagen in de "savedMovies"-collectie. Het stuurt 'true' als JSON-antwoord als de film is opgeslagen, en 'false' als de film niet is opgeslagen.

```Javascript
router.get('/is-movie-saved/:movieId', async (req, res) => {
// Definieer een route-handler voor GET-verzoeken naar '/is-movie-saved/:movieId'
```

## Client-side Javscript [ES6](https://www.w3schools.com/js/js_es6.asp)

### `moviePage.js`

Deze pagina verbeterd de gebruikers ervaring door interactieve elementen en functionaliteiten toe te voegen.

`1. Sterrenbeoordeling:`

Hiermee kunnen gebruikers een beoordeling kiezen, puur voor de visuele look en functionaliteit. Het idee was eigenlijk dat de beoordeling naar de server gestuurd wordt en dat we op deze beoordeling kunnen filteren. Door de stuurBeoordeling-functie te gebruiken

`2. "Read More" en "Read Less" knoppen:`

Deze functionaliteit toont of verbergt extra tekst op de detailpagina. Wanneer de "read-more" knop wordt geklikt, wordt de extra tekst getoond en wordt de "read-less" knop zichtbaar. Wanneer de "read-less" knop wordt geklikt, wordt de extra tekst verborgen en wordt de "read-more" knop weer zichtbaar.

`3. "Add to Movies You Like" knop:`

Hiermee kunnen gebruikers een film toevoegen aan of verwijderen uit hun lijst met favoriete films. De code voegt een eventlistener toe aan de "add-to-movies" knop. Wanneer deze knop wordt geklikt, wordt de opgeslagen status van de film opgehaald en bijgewerkt met behulp van de toggleSavedMovie-functie. De knoptekst, kleur en afbeelding worden ook bijgewerkt op basis van de opgeslagen status.

4. ```Javascript
   Functie checkIfMovieIsSaved:
   ```

Deze functie controleert of een film al is opgeslagen in de lijst met favoriete films van een gebruiker. Dit wordt gedaan door een aanvraag te sturen naar de server met het film-ID. De server retourneert vervolgens de opgeslagen status van de film.

5. ```Javascript
   Functie toggleSavedMovie:
   ```

Deze functie wijzigt de opgeslagen status van een film door een verzoek naar de server te sturen met het film-ID en de nieuwe opgeslagen status. De server verwerkt dit verzoek en retourneert de bijgewerkte opgeslagen status.

### `savedMovies.js`

Deze pagina voegt eigenlijk allerlei functionaliteiten toe aan de rest van het document door opgeslagen films op te halen en deze in te laden op de `home.ejs pagina`. 

1. ```Javascript
   async function fetchSavedMovies():
   ```

Deze asynchronische functie haalt de opgeslagen films op via een API en zet het ontvangen antwoord om naar een JSON-formaat. Daardoor roept het de displaySavedMovies-functie aan met de opgehaalde gegevens om de films op de `home.ejs` pagina weer te geven. Als er een fout is wordt deze aangegeven in de console.

2. ```Javascript
   function displaySavedMovies(savedMovies):
   ```

Deze functie neemt de opgeslagen films als argument en geeft ze weer in de `home.ejs`. Eerst worden de opgeslagen films uit de DOM gehaald en wordt de innerHTML leeggemaakt. Vervolgens wordt er voor elke film in de lijst met opgeslagen films een nieuw 'li'-element gemaakt met de juiste HTML-structuur. Als laatste wordt het 'li'-element toegevoegd aan de lijst met opgeslagen films.

3. ```Javascript
   fetchSavedMovies();:
   ```

Deze regel roept de fetchSavedMovies-functie aan wanneer de pagina wordt geladen. Hij vraagt de opgeslagen lijst met films op en weergeeft ze op de `home.ejs`. 

_Samengevat zorgt de savedMovies.js pagina ervoor dat opgeslagen films op de webpagina worden weergegeven door gegevens op te halen via een API. En deze zet eigenlijk de ontvangen gegevens om in en lijst van opgeslagen films en zet deze op de `home.ejs`. 