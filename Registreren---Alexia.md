# functie

Ik ben de afgelopen 2 weken bezig geweest met het uitwerken van de feature registeren. Hier ga ik je vertellen wat de code doet en wat ik heb aangesproken. ik heb voor mijn vorige opdracht ook een functie gemaakt om te registreren. met dit project ben heb ik deze functie verbonden met het inloggen zodat database collectie voor bij wordt gebruikt en samenwerken. 

# Registreren
Als je een formulier wilt maken voor een website moet je eerst input type invoeren zodat je de gegeven data kan opslaan. in de html heb ik de input een type gegeven zodat de server weet wat ik aanspreek op de website. deze data wordt dan doorgestuurd naar de database.
<br>
<img width="700" alt="Screenshot 2023-04-04 at 11 56 51" src="https://user-images.githubusercontent.com/118124953/229756877-fd6fc84a-3ce5-4419-b557-ad49d7796009.png"><br>
<img width="346" alt="Screenshot 2023-04-04 at 11 55 53" src="https://user-images.githubusercontent.com/118124953/229756889-8503748c-7b81-4db7-9ca4-832cc48cfc83.png">

Om alles data op te slaan hebben we een mongoDB database aangemaakt zodat de data wordt opgeslagen en terug kan vinden in de database. dus de gegevens die je hebt ingevuld bij het form komen hier staan. 
<img width="400" alt="Screenshot 2023-04-04 at 12 34 49" src="https://user-images.githubusercontent.com/118124953/229766049-238d7575-c09c-4c36-ae80-ff56b047290f.png">


De code: <br>

```Javascript
router.post('/submit', async (req, res) => {
  

      const userName = req.body.Username;
      const firstName = req.body.Firstname;
      const lastName = req.body.Lastname;
      const Phonenumber = req.body.Phonenumber; 
      const birthday = req.body.birthday;
      const email = req.body.email;
      const City = req.body.city;
      const password = req.body.password;

      // const confirmPassword = req.body.password2;
      // const error = "Password don't match";

      // console.log(firstName, email, password, birthday);
      
      const hashedPassword = await bcrypt.hash(password, 10);

        const userdata = {
          Username: userName,
          Firstname: firstName,
          Lastname: lastName,
          Phonenumber: Phonenumber,
          password: hashedPassword,
          city: City,
          email: email,
          dateOfBirth: birthday,
          Likes: []
        };

        console.log(userdata);
        await moviesUser.insertOne(userdata);

         // Maak sessie aan voor de gebruiker bij het registreren
        req.session.user = userdata;

        // redirect the user to the confirmation page
        res.redirect('/home/:username');

      
    });
```
Eerst heb ik alle input velden aangesproken zodat functie weet over welke objecten ik wil hebben. Voordat het wachtwoord in de database wordt opgeslagen, wordt het gehasht met behulp van de bcrypt bibliotheek om de veiligheid te verbeteren. daarna heb ik een variable gemaakt van alle "userdata" zodat ik gemakelijk kan wat heb ik aangesproken en wat ik in mijn database wil zien qua informatie van de gebruiker. Zodra dit is gebeurt kan de gebruikers verder op de applicatie. vanaf hier kan deze collectie van "gebruikers" gebruiken voor andere functies.



# inloggen

<img width="400" alt="Screenshot 2023-04-04 at 12 45 19" src="https://user-images.githubusercontent.com/118124953/229768547-fc849cfc-b6dc-45c2-b0e1-706bf558e31c.png">

wanneer je al een account hebt kan je al via inlog pagina je gegevens schrijven. zodat je op de webapplicatie komt. 

code: 
```Javascript
    // express session aanmelden 
    router.post('/login', async (req, res) => {
      const emailSignin = req.body.emailsign;
      const passwordSignin = req.body.passwordsign;
      console.log(moviesUser)
    
      const user = await moviesUser.findOne({ email: emailSignin });
    
      if (!user) {
        return res.render('signup', { title: 'sign in', error: 'Invalid email or password' });
      }
    
      const isMatch = await bcrypt.compare(passwordSignin, user.pwd);
    
      if (!isMatch) {
        return res.render('signup', { title: 'sign in', error: 'Invalid email or password' });
      }
    
      req.session.user = user;
    
      res.redirect('/home');
    });
```
    
Wanneer er een POST verzoek binnenkomt op dit eindpunt, dan wordt er gecontroleerd of de gebruikersnaam en het wachtwoord in de database overeenkomen met de ingevoerde waarden. Als dat het geval is, wordt er een sessie gemaakt voor de gebruiker en wordt de gebruiker doorgestuurd naar de home pagina. Als de gebruikersnaam of het wachtwoord niet overeenkomen, wordt de gebruiker teruggestuurd naar de signup pagina met een foutmelding.
