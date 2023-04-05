## Functie
Ik ben de afgelopen weken bezig geweest met mijn functie profiel bewerken/aanmaken. Het moest ervoor zorgen dat de gegevens die geregistreerd werden op de pagina van Alexia op het profiel kwamen te staan, en dat je deze gegevens vervolgens ook kan bewerken en opslaan. Daarnaast moesten die gegevens ook veranderen in de database als je ze aanpaste op editProfile.ejs.

## Hoe heb ik dit gedaan? (Back-end)

### Stap 1. Database

Allereerst hebben in onze database 'Moviemates' een collectie aangemaakt met 'Users'. Hierin hebben we een user aangemaakt waar we alle gegevens die we van de gebruiker wouden weten neer hebben gezet zoals de username, email en password. 

`const collection = client.db('Moviemates').collection('Users');`

<img width="414" alt="Scherm­afbeelding 2023-04-05 om 20 13 34" src="https://user-images.githubusercontent.com/47858242/230168150-d895d83d-6546-4886-80eb-254d6d7f4aa3.png">

### Stap 2. Form

Vervolgens ben ik begonnen met de FORM. Hierin heb ik voor elk object van de user een input field gemaakt met de bijhorende attributes, text en functies. Ook heb ik er een POST method op gezet omdat de ingevulde gegevens in de input fields moeten worden opgeslagen in de database. Als laatste heb ik een submit button toegevoegd die de functie uitvoert en redirect naar de profile.ejs pagina.

<img width="1130" alt="Scherm­afbeelding 2023-04-05 om 20 14 41" src="https://user-images.githubusercontent.com/47858242/230168404-5bd65b98-bca9-4831-a8e0-614e98586a0b.png">

### Stap 3. Router

In mijn router.js heb ik verschillende routes aangemaakt voor de pagina's met een POST of GET request a.d.h.v. wat er met de database moet gebeuren (opslaan of eruit halen). Als eerst wordt er een POST request op de profile.ejs gedaan. Alles wat daar binnen komt wordt dan naar de database gestuurd, ofwel als je de input fields invult en vervolgens op de submit button klikt, dan redirect je naar de profile.ejs en wordt dus de functie uitgevoerd. Daarna komt de GET functie van profile.ejs, deze zorgt ervoor dat de ingevulde informatie in de input fields op het profile.ejs komen te staan. Als laatste heb ik ook een GET functie voor de editProfile.ejs zodat de gebruiker kan zien wat er al in de input fields staat.

**( Klein stukje uit mijn router.js)**

<img width="449" alt="Scherm­afbeelding 2023-04-05 om 20 16 08" src="https://user-images.githubusercontent.com/47858242/230168688-87edccaf-a059-4087-916a-392e7f5f9b14.png">

### Stap 4. EJS

Met EJS heb ik ervoor gezorgd dat de data uit de database op een dynamische manier in wordt geladen en een fallback heeft waardoor er ten aller tijden een resultaat te zien zal zijn. Daarnaast heb ik EJS in de input fields gestopt om ook daar de resultaten te laten zien: `value="<%= profile.Username %>"`

<img width="332" alt="Scherm­afbeelding 2023-04-05 om 20 15 07" src="https://user-images.githubusercontent.com/47858242/230168469-5ab1f294-cb4f-43b8-8b1d-1902314d9396.png">

### Stap 5. Verhouding

Omdat ik de functie profiel bewerken/aanmaken had, werkte ik nauw samen met de functie van Alexia (registreren/login). Ik heb  ervoor gezorgd dat de gegevens die op Alexia's register pagina worden ingevuld, dat die ook op mijn profile.ejs komen te staan. Vervolgens kun je deze gegevens bewerken in editProfile.ejs en zal het ge-update worden in de database. Dit is simpelweg gedaan door dezelfde variablen te gebruiken voor de gegevens van de user én om elke keer de laatst aangemaakt user te pakken uit de database met de volgende code waardoor het wordt geupdate als je de gegevens op de register pagina invult: `const profile = await collection.find().sort({ _id: -1 }).limit(1).toArray();`


