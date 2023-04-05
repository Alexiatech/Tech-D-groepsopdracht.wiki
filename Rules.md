Hier hebben wij een documentatie gemaakt over de afspraken die wij gemaakt hebben. Waar wij aanhouden om gemakkelijk te coderen. 

## De regels

### Algemene rules 

1. Als we functies schrijven dan schrijven we dat op de camelCase manier
> Voorbeeld: dierenTuin, groteSchool. Het tweede woord in de functie krijgt een hoofdletter.

2. Als we een functie schrijven gebruiken we single quotes '' en GEEN ""
```Javascript
const voorbeeldGoed = document.querySelector('goed');
const voorbeeldFout = document.querySelector("fout");
```

3. Commentaar bij je code schrijven in het Nederlands
```
// Hier schrijf je dan het commentaar 
```
4. We sluiten onze code af met een: `;`
```css
Goed {
    margin-bottom: 7em;
    }
```

```css
fout {
    margin-bottom: 7em
    }
```

5. Vier spaties tussen de elementen, waardoor het overzichtelijk wordt

```css
/*********/
/* Eerste styling */
/*********/

@font-face {
    font-family: 'Red Hat Display', sans-serif;
    src: url(../fonts/RedHatDisplay-Regular.woff);
}




/**************/
/* Tweede styling */
/**************/
```

6. De [branches](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/Branches) krijgen een specifieke naam die over een functionaliteit gaat

7. We gebruiken de [ROOT](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/Root-CSS) configuraties om een consistente CSS stijling te gebruiken

### Branches

Zoveel mogelijk in onze feature [branches](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/Branches) commit's maken en een pull request doen naar de main branch. Zodat de wijzigingen klein en overzichtelijk blijven

<img width="1018" alt="Screenshot 2023-04-05 at 21 03 49" src="https://user-images.githubusercontent.com/118124953/230179716-9e7856b9-1e46-44cf-a175-a039c9a97963.png">



### Linters

1. [ESLint](https://eslint.org/)
2. [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)

### Formatters

1. [Prettier](https://prettier.io/)

### Git strategie | Commits

Wij hebben voordat we zijn begonnen met coderen gezorgd dat iedereen de zelfde code setup heeft als de rest. Wij werken als groep via visual studio code, en ook beheren de commits hier ook. We hebben hiervoor gekozen omdat je via VSC heel overzichtelijk kan inzien waarin je aan het werken bent en welke wijzigingen er zijn tegen over een CLI interface. Wij hanteren de volgende regels voor `GIT`

1. Vermeld altijd een korte beschrijving wat de commit inhoudt

2. Je werkt vanuit jouw eigen `BRANCH`.
> Dit zal voornamelijk de branch zijn waar we aan onze eigen functionaliteiten werken.

3. Er voor zorgen dat de code op de main altijd werkend blijft. Mochten er veel aanpassingen zijn geweest dan gaan we per lid pullen en gestructureerd verder. 

4. Als wij een mijlpaal hebben bereikt allemaal tegelijk de nieuwe `MAIN` clonen, en vanuit dit punt verder werken aan onze eigen feature in onze persoonlijke [branches](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/Branches).