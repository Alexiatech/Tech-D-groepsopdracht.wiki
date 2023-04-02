## Client-side Javscript 
Leg uit wat en waarom ik dit heb toegepast

### Javscript pagina's

#### moviePage.js

#### savedMovies.js

Deze pagina voegt eigenlijk allerlei functionaliteiten toe aan de rest van het document door opgeslagen films op te halen en deze in te laden op de `home.ejs pagina`. Hier is een korte uitleg over de verschillende functionaliteiten.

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