Voor onze applicatie moesten we natuurlijk ook een structuur bedenken om de functionaliteiten en feautures zo efficient mogelijk te maken. Lynn & Lars hebben beide een deel gehad in de `TOUCH` van het design. Lars heeft de stijl bedacht en Lynn heeft het design opgesteld en uitgewerkt op figma. [Design & Styling](https://github.com/Alexiatech/Tech-D-groepsopdracht/wiki/Design-&-Styling) 

Voor nu heeft onze applicatie 12 verschillende pagina's, deze zijn: 

1. Sign in 
2. Register
3. Homepagina
4. Detailpagina
5. Opgeslagen
6. Opgeslagen(verwijderen)
7. MovieMatcher 1/4
8. MovieMatcher 2/4
9. MovieMatcher 3/4
10. MovieMatcher 4/4
11. Profielpagina
12. Profielbewerken

## Database

De data voor de bovenstaande pagina's slaan wij op in een database, hiervoor gebruiken wij [mongodb](https://www.mongodb.com/). Voor deze applicatie moeten wij gaan werken met twee soorten collecties binnen de database.

* 1 waarin de opgeslagen data van de movies op staan 
* 2 voor de opgeslagen gegevens van de gebruiker

## Collectie 1: `Movies`


| 'Field' (input)| 'Value' (input)| 
| ------------- |:-------------:|
| _ID (Automatic generated) | Random number made by mongoDB |
| title: | (You can put any title name here) | 
| descriptions: | (You can put any descriptions here) | 
| genre: | (Make sure to use the genre: Action, Sports, Animation & Horror) | 
| language: | (You can put any language here) |
| Imgurl: | (example: "Thegodfather.jpg") Make sure this matched with the name of the photo in the static map | 

Deze gegevens gebruiken we om bijvoorbeeld de film op de home.ejs pagina in te laden op genre. Maar ook voor de moviematcher.ejs functionaliteit. En als laatste op de moviePage.ejs pagina waar de specifieke informatie word ingeladen.

## Collectie 2: `Users`

| 'Field' (input)| 'Value' | 
| ------------- |:-------------:|
| _ID (Automatic generated) | Random number made by mongoDB |
| Username: | (value) | 
| Firstname: | (value) | 
| Lastname: | (value) | 
| Phonenumber: | (value) | 
| Password: | (value) | 
| City: | (value) | 
| email: | (value) | 
| DateOfBirth: | (value) | 
| Likes: | (value) | 

Deze gegevens gebruiken we voor de register.ejs, profile.ejs, home.ejs, liked.ejs pagina's. De laatste field heeft een array als value, hierin worden de opgeslagen films van de gebruiker opgeslagen. Deze specifieke array laden we in bijvoorbeeld pagina's zoals de home.ejs en liked.ejs.
