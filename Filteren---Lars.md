# Verwijderen

De functie waar ik de afgelopen 2 weken mee aan de slag ben geweest is verwijderen. Ik ga jullie laten zien hoe ik dit heb aangepakt en hoe het in elkaar steekt.

## Database
Allereerst ga ik jullie laten zien hoe onze database eruitziet zodat jullie een idee krijgen van hoe het in zijn werking gaat. 

De eerste collectie in onze database 'Moviemates' is 'Movies. In deze collectie staan allerlei films met de daar bijbehorende informatie.
<img width="1236" alt="Scherm­afbeelding 2023-04-05 om 12 49 07" src="https://user-images.githubusercontent.com/112852815/230068217-5d58b326-c7e0-4b26-bacd-545f7ccd44c8.png">

De tweede collectie 'Users' bevat alle gebruikers die er zijn aangemaakt met de eigenschappen die ze hebben.
<img width="1244" alt="Scherm­afbeelding 2023-04-05 om 12 48 55" src="https://user-images.githubusercontent.com/112852815/230067857-22f87b5f-6e3a-49af-86e6-695328d5676e.png">

Zoals je misschien wel opvalt zijn er twee waardes die tussen deze collecties overeenkomen namelijk de likes van de users en de titels van movies. Allebei gebruiken ze titels als waardes. Dit is ook de connectie waardoor de twee collecties nauw samenwerken. 

<img width="174" alt="Scherm­afbeelding 2023-04-05 om 12 55 59" src="https://user-images.githubusercontent.com/112852815/230068603-fcd4441f-d06b-49b3-87d9-8647f43fe311.png">
<img width="173" alt="Scherm­afbeelding 2023-04-05 om 12 56 16" src="https://user-images.githubusercontent.com/112852815/230068625-2d1b5bfe-38ff-45ec-a5ab-0e5e4c674a02.png">



Nu ga ik je vertellen en laten zien hoe ik dat implementeer in mijn code.

## Code

### Ophalen films
**Route**
`router.get('/likes/:username', async (req, res) => {`

Zonder gelikete films kan je natuurlijk niet verwijderen daarom heb ik eerst de films nodig die de gebruiker heeft geliked. Om dat te bewerkstelligen heb ik de volgende code gebruikt:

`const account = await db.collection('Users').find({ Username: req.params.username }).toArray();`

`const likedMovies = await db.collection('Movies').find({ Title: { $in: account[0].Likes } }).toArray();`

Op de eerste regel zoek ik in de database Users naar de specifieke gebruiker waarvan de gebruikersnaam in de link staat. Hierdoor filteren we naar gebruiker. Vervolgens gaan we met die waarde naar regel 2 waarin we de likes van de desbetreffende gebruiker zoeken in de database Movies. 

Nou kan het natuurlijk zijn dat de gebruiker meerdere films heeft geliked. Om voor elke titel de gegevens op te halen uit de collectie 'Movies ', maken we gebruiken van een for loop zodat hij alle films ophaalt totdat hij elke titel heeft gehad.
`for (let i = 0; i < likedMovies.length; i++) {
     const movie = likedMovies[i];
     console.log(likedMovies[0]);
 }`

Om dit op de pagina weer te geven en uiteindelijk te kunnen gebruiken maak ik gebruik van form waarin dit geladen wordt als input types.

<img width="956" alt="Scherm­afbeelding 2023-04-05 om 13 50 02" src="https://user-images.githubusercontent.com/112852815/230071884-b9f8de6e-ffd2-4b7f-94b2-87c2e466a233.png">

Op de plekken waar EJS code wordt gebruikt, worden de gegevens van de database geladen en dat voor elke film die de gebruiker heeft geliked.

### Verwijderen
**Route**
`router.post('/deleteMovie/:username', async (req, res) => {`

Nu alle gelikete films op de pagina worden geladen kunnen we met het verwijderen aan de gang gaan. In plaats van een `router.get` gebruiken we nu `router.post` omdat we gebruik maken van een form die we informatie laten sturen.

Allereerst zorgen we ervoor dat alle waardes worden benoemd en dat we de desbetreffende films filteren. Dit doen we als volgt:

<img width="1279" alt="Scherm­afbeelding 2023-04-05 om 13 54 17" src="https://user-images.githubusercontent.com/112852815/230073113-ff46d343-7b3f-4098-8c62-404e867944aa.png">

De titel/titels die we in de form hebben geselecteerd worden nu meegegeven aan de let `titles`. Vervolgens zoeken we net als bij het laden van de films de gebruiker in de database weer op. Dan worden in `likedMovies` de filmtitels van de ene database met de andere vergeleken. Voor elke die overeen komt stuurt hij de titel door.

Omdat de gebruiker niet alleen 1 film, maar misschien ook meerdere tegelijk wilt verwijderen maak ik gebruik van if else statements waardoor het mogelijk wordt om zowel enkele als meerdere films tegelijk te verwijderen. Dit komt omdat je een bepaalde operator mee moet geven om een array te kunnen lezen in Mongodb. Dat kan dus fouten opleveren als je `$in` niet gebruikt voor meerdere films of als je `$in` wel gebruikt voor een enkele film. Dit heb ik met de volgende code opgelost:

<img width="428" alt="Scherm­afbeelding 2023-04-05 om 13 54 29" src="https://user-images.githubusercontent.com/112852815/230076142-ac9c3586-32b0-443f-b566-9c1faa87f919.png">

Hierdoor wordt er bekeken of de array 'titles' een array is of niet. Is titles een array dan geeft hij de waarde `$in` mee anders niet. Dat wordt geplaatst op de plek waar query staat in de code hieronder.

`await db.collection('Users').updateOne({ Username: user }, query);`
