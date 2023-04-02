## Client-side Javscript 
Leg uit wat en waarom ik dit heb toegepast

### Javscript pagina's

#### moviePage.js

#### savedMovies.js

Deze pagina voegt eigenlijk allerlei functionaliteiten toe aan de rest van het document door opgeslagen films op te halen en deze in te laden op de `home.ejs pagina`. Hier is een korte uitleg over de verschillende functionaliteiten.

1. ```Javascript
   async function fetchSavedMovies():
   ```
Deze asynchrone functie haalt de opgeslagen films op via een API-endpoint en converteert het ontvangen antwoord naar JSON-formaat. Vervolgens roept het de displaySavedMovies-functie aan met de opgehaalde gegevens om de films op de pagina weer te geven. Als er een fout optreedt tijdens het ophalen, wordt er een foutmelding in de console weergegeven.

2. function displaySavedMovies(savedMovies): Deze functie neemt de opgeslagen films als argument en geeft ze weer op de webpagina. Eerst wordt de opgeslagen films lijst uit de DOM gehaald en wordt de innerHTML leeggemaakt. Vervolgens wordt er voor elke film in de lijst met opgeslagen films een nieuw 'li'-element gemaakt met de bijbehorende HTML-structuur. Tot slot wordt het 'li'-element toegevoegd aan de lijst met opgeslagen films.

3. fetchSavedMovies();: Deze regel roept de fetchSavedMovies-functie aan wanneer de pagina wordt geladen. Hierdoor wordt de lijst met opgeslagen films gevuld en weergegeven op de webpagina.

Samengevat zorgt de savedMovies.js JavaScript-pagina ervoor dat opgeslagen films op de webpagina worden weergegeven door gegevens op te halen via een API-endpoint en de ontvangen gegevens te gebruiken om een lijst met opgeslagen films op de pagina te maken en weer te geven.