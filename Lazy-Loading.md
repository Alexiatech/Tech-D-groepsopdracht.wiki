Lazy loading is een techniek die wordt gebruikt bij webdevelopment. Het gaat er eigenlijk om dat het laden van bepaalde objecten, zoals afbeeldingen, video's of andere elementen, uit te stellen totdat ze op het beeldscherm zichtbaar zijn. Dus eigenlijk worden de afbeeldingen, video's of andere elementen niet weergeven tot dat ze nodig zijn. Hierdoor wordt de algemene presentatie van een applicatie of website zoals die van ons verbeterd omdat de laadtijd wordt verminderd waardoor de website sneller gaat.

Lazy loading wordt bijvoorbeeld toegepast op de volgende manieren:

* Websites: 

Bij het scrollen van een website worden afbeeldingen pas geladen als ze in het zichtbare gedeelte van het scherm komen. Dit bespaart laadtijd voor gebruikers, vooral op langzamere netwerken of mobiele apparaten.

* Webapplicaties: 

In webapplicaties kan lazy loading worden gebruikt om het laden van code uit te stellen tot het moment dat bepaalde functionaliteiten echt nodig zijn. Dit kan de opstarttijd van een applicatie erg verkorten en zorgt ervoor dat gebruikers alleen de code gebruiken die ze echt nodig hebben op dat moment.

* Mobiele apps: 

In mobiele apps kan lazy loading worden gebruikt om gegevens of inhoud pas te laden wanneer een gebruiker die echt nodig heeft. Bijvoorbeeld, in een sociale media-app kunnen de profielfoto's van gebruikers pas worden geladen als ze zichtbaar worden tijdens het scrollen.

## Hoe passen wij dit toe?

Dit is de server-side javascript.

```Javascript
const lazyLoad = new LazyLoad({
    elements_selector: ".lazy",
    threshold: 200,
    callback_loaded: function(element) {
        console.log("Afbeelding geladen");
    }
});
```

```HTML
<img src="afbeelding.jpg" class="lazy">
```

```CSS
.lazy {

}
```

