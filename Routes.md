Wij hebben onze unieke routes op gedeeld in een aparte map in de root van de hoofd map(main), in plaats van alle routes in een grote server.js bestand te schrijven. 

## De voordelen

1. **Hiërarchie:** Door routes op te splitsen in aparte bestanden, wordt onze code makkelijker te begrijpen en te onderhouden.

2. **Leesbaarheid:** Veel verschillende routes in de server.js zorgen ervoor dat het onoverzichtelijk en moeilijk te lezen is, als onze applicatie groter wordt. Daarom wordt de code beter leesbaar als we deze opsplitsen in verschillende routes

3. **Specificatie:** Door routes op te splitsen in verschillende bestanden, kunnen we zien beter zien welke code voor welk stukje van de applicatie is. Hierdoor wordt het ook makkelijker om bijvoorbeeld fouten te herkennen en het oplossen ervan.

4. **Samenwerking:** We verdelen de taken per pagina aan de hand van onze unieke features. Door deze routes in aparte routes pagina's te schrijven per pagina wordt de kans veel minder om een `merge conflict` te krijgen als wij onze code naar de main branch willen uploaden.

## Hoe passen we dit dan handig toe?

In onze server.js hebben wij al onze basisconfiguratie ingesteld & middlewear toegevoegd. Wij moeten nu er voor zorgen dan onze unieke routes aan onze server.js, dit doen we als volgd:

1. Wij maken een map in de root aan genaamd: routes
2. In deze map maken we bijvoorbeeld: homeroute.js 
3. In deze bestanden definiëren we de unieke routes

De code in `homeroute.js` zou er dan zo uit moeten zien

```Javascript
const express = require('express');
const router = express.Router();

// Definieert de gebruikersroute
router.get('/home', (req, res) => {
  res.send('alle gebruikers');
});

// Exporteert de router
module.exports = router;

```

En dit zouden wij moeten toevoegen aan onze `server.js`

```Javascript
// Importeert de route
const homeRoutes = require('./routes/home');

// Gebruik de geïmporteerde routes
app.use(homeRoutes);

```

In deze speciale route bestanden gebruiken we router. ipv app te gebruiken, omdat deze informatie direct naar de server.js gestuurd wordt zolang wij die in de `server.js` definiëren.

* router.use       =      app.use
* router.get       =      app.get
* router.post      =      app.post
* router.delete    =      app.delete
* router.put.use   =      app.use
