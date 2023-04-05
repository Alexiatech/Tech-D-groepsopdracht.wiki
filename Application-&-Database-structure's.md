Ons cluster op MongoDB heeft 1 database genaamd MovieMatcher met twee verschillende collecties. 

1. De eerste collectie heet "Movies" hier staat alle opgeslagen data van de films op de movieMatch applicatie.
>  Voorbeeld van hoe deze eruit ziet op onze mongodb account

| 'Field' (input)| 'Value' (input)| 
| ------------- |:-------------:|
| _ID (Automatic generated) | Random number made by mongoDB |
| title: | (You can put any title name here) | 
| descriptions: | (You can put any descriptions here) | 
| genre: | (Make sure to use the genre: Action, Sports, Animation & Horror) | 
| language: | (You can put any language here) |
| Imgurl: | (example: "Thegodfather.jpg") Make sure this matched with the name of the photo in the static map | 

2. De tweede collectie heet "Users" hierin worden alle gegevens van de gebruiker bewaard. Maar ook de opgeslagen films van de gebruiker zelf.
>  Voorbeeld van hoe deze eruit ziet op onze mongodb account

| 'Field' (input)| 'Value' (input)| 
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