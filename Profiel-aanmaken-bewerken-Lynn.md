## Functie
Ik ben de afgelopen weken bezig geweest met mijn functie profiel bewerken/aanmaken. Het moest ervoor zorgen dat de gegevens die geregistreerd werden op de pagina van Alexia op het profiel kwamen te staan, en dat je deze gegevens vervolgens ook kan bewerken en opslaan. Daarnaast moesten die gegevens ook veranderen in de database als je ze aanpaste op editProfile.ejs.

## Hoe heb ik dit gedaan?

### Database

Allereerst hebben in onze database 'Moviemates' een collectie aangemaakt met 'Users'. Hierin hebben we een user aangemaakt waar we alle gegevens die we van de gebruiker wouden weten neer hebben gezet zoals de username, email en password. 

<img width="414" alt="Scherm­afbeelding 2023-04-05 om 20 13 34" src="https://user-images.githubusercontent.com/47858242/230168150-d895d83d-6546-4886-80eb-254d6d7f4aa3.png">

### Form

Vervolgens ben ik begonnen met de FORM. Hierin heb ik voor elk object van de user een input field gemaakt met de bijhorende attributes, text en functies. Ook heb ik er een POST method op gezet omdat de ingevulde gegevens in de input fields moeten worden opgeslagen in de database. Als laatste heb ik een submit button toegevoegd die de functie uitvoert en redirect naar de profile.ejs pagina.

<img width="1130" alt="Scherm­afbeelding 2023-04-05 om 20 14 41" src="https://user-images.githubusercontent.com/47858242/230168404-5bd65b98-bca9-4831-a8e0-614e98586a0b.png">

### Router

In mijn router heb ik

<img width="449" alt="Scherm­afbeelding 2023-04-05 om 20 16 08" src="https://user-images.githubusercontent.com/47858242/230168688-87edccaf-a059-4087-916a-392e7f5f9b14.png">

### EJS

<img width="332" alt="Scherm­afbeelding 2023-04-05 om 20 15 07" src="https://user-images.githubusercontent.com/47858242/230168469-5ab1f294-cb4f-43b8-8b1d-1902314d9396.png">

### Verhouding



