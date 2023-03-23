Op deze page kan je de afgesproken regels tussen de teamleden terug vinden.

## De regels

### Algemene rules 

1. Als we functies schrijven dan schrijven we dat op de camelCase manier
> Voorbeeld: dierenTuin, groteSchool. Het tweede woord in de functie krijgt een hoofdletter.

2. Als we een functie schrijven gebruiken we single quotes '' en GEEN ""
```Javascript
const voorbeeld goed = document.querySelector('goed');
const voorbeeld fout = document.querySelector("fout");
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

### Linters

1. [ESLint](https://eslint.org/)
2. [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)

### Formatters

1. [Prettier](https://prettier.io/)

### Commits

1. Vermeld altijd een korte beschrijving wat de commit inhoudt

2. Je werkt vanuit jouw eigen `BRANCH`.
> Dit zal voornamelijk de branch zijn waar we aan onze eigen functionaliteiten werken.