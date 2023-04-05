# Verwijderen

In de afgelopen 2 weken ben ik aan de slag gegaan met de functie verwijderen. De functie zorgt ervoor dat de films die een gebruiker geliked heeft ook verwijderd kunnen worden. Hoe dit helemaal in zijn werk gaat vertel ik stapsgewijs hieronder.

## Database 

Allereerst laat ik de database structuur zien zodat je een beeld krijgt hoe het in elkaar steekt. Voor de functionaliteit van deze functie maak ik gebruik van 2 database collections in Mongodb. De eerste collection 'Movies' bevat alle films met de bijbehorende eigenschappen die wij hebben toegevoegd. 
<img width="1236" alt="Scherm­afbeelding 2023-04-05 om 12 49 07" src="https://user-images.githubusercontent.com/112852815/230059793-83b8a12e-30fe-4710-83b2-e829b7294788.png">

De tweede collection is de collection 'Users' deze bevat allerlei informatie over de gebruiker. 
<img width="1244" alt="Scherm­afbeelding 2023-04-05 om 12 48 55" src="https://user-images.githubusercontent.com/112852815/230059936-eb6a49f3-2413-4d26-8a45-4ed6b2c92f6e.png">

### Verhouding
Nu je weet hoe onze database structuur er uitziet, ga ik laten zien hoe deze twee database collecties nauw samenwerken. Zoals je kunt zien in de vorige twee afbeeldingen is er overeenkomst in waardes tussen de twee collecties. Dit is de titel 'The godfather', bij de Movies collectie staat deze als titel aangegeven en bij de collectie Users staat deze in een array genaamd Likes. 

<img width="174" alt="Scherm­afbeelding 2023-04-05 om 12 55 59" src="https://user-images.githubusercontent.com/112852815/230061381-182a323a-641d-4e2b-8ddb-4296386e0598.png">
<img width="173" alt="Scherm­afbeelding 2023-04-05 om 12 56 16" src="https://user-images.githubusercontent.com/112852815/230061486-42d9d2aa-cf71-4a66-86a8-49cb20de2d34.png">


Met deze overeenkomsten ben ik aan de slag gegaan om deze met elkaar te vergelijken en de films op te halen. 

## Code

### Ophalen films
**Route:**
`router.get('/likes/:username', async (req, res) => {`

Zonder gelikete films kan je moeilijk films verwijderen daarom laat ik eerst zien hoe ik de films uit de database ophaal.

`const account = await db.collection('Users').find({ Username: req.params.username }).toArray();
const likedMovies = await db.collection('Movies').find({ Title: { $in: account[0].Likes } }).toArray();`

De eerste regel zoekt de gebruiker op aan de hand van de Username die in de Url staat, vervolgens gebruik ik die unieke User om de films die de gebruiker in zijn likes heeft staan op te halen aan de hand van de titel. Deze twee regels samen halen dus alle filmdata op van de films die de gebruiker heeft geliked. 

Maar omdat Likes een array aan waardes is moet ik ervoor zorgen dat de `likedMovies` geloopt wordt zodat ik alle films krijg. Dit doe ik als volgt: 

`  for (let i = 0; i < likedMovies.length; i++) {
    const movie = likedMovies[i];
    console.log(likedMovies[0]);
  }`

Dit render ik naar de pagina aan de hand van een forEach function zodat alle films worden geladen in de pagina. Tussen de `<%= %>` worden variabel waardes geladen die uit de database worden gehaald. Door middel van de eerder benoemde code.

      `<% data.forEach(function(likedMovies) { %>
           <input type="checkbox" id="<%= likedMovies._id%>" name="movie" value="<%= likedMovies.Title %>">
           <label for="<%= likedMovies._id %>"><img src="/uploads/images/films/<%= likedMovies.Imgurl %>">
               <h4>
                   <%= likedMovies.Title %>
               </h4>
           </label>
       <% }); %>`


### Verwijderen
**Route:**
`router.post('/deleteMovie/:username', async (req, res) => {`

Nu de gelikete films op de pagina worden geladen kunnen we eindelijk films ook gaan verwijderen. 







