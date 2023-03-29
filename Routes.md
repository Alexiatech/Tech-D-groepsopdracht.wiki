We wouden onze unieke routes opdelen in een aparte map in de root van de hoofd map, in plaats van alle routes in een grote server.js bestand te schrijven. 

## De voordelen

1. **Hiërarchie:** Door routes op te splitsen in aparte bestanden, wordt onze code makkelijker te begrijpen en te onderhouden.

2. **Leesbaarheid:** Veel verschillende routes in de server.js zorgen ervoor dat het onoverzichtelijk en moeilijk te lezen is, als onze applicatie groter wordt. Daarom wordt de code beter leesbaar als we deze opsplitsen in verschillende routes

3. **Specificatie:** Door routes op te splitsen in verschillende bestanden, kunnen we zien beter zien welke code voor welk stukje van de applicatie is. Hierdoor wordt het ook makkelijker om bijvoorbeeld fouten te herkennen en het oplossen ervan.

4. **Samenwerking:** We verdelen de taken per pagina aan de hand van onze unieke features. Door deze routes in aparte routes pagina's te schrijven per pagina wordt de kans veel minder om een `merge conflict` te krijgen als wij onze code naar de main branch willen uploaden.
