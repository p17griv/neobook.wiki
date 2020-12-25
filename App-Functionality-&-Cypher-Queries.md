***

**All users' capabilities in the Social Network App with the corresponding Cypher queries running in the background**

***

1. #### Log-in
   ##### User gives 'Username' (Node's ```id```) and 'Password' (Node's ```id```) in order to sign-in to the app.

   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```Username (id)``` RETURN u.password | Get the password (hash) for the given username (id).

2. #### Register
   ##### User gives 'First & Last Name' (Node's ```fullname```), 'Password' (Node's ```password```), 'Gender' (Node's ```gender```), 'Email' (Node's ```email```) and 'Day' - 'Month' - 'Year' (Node's ```birthDate)``` in order to sign-up to the app.

   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.email = ```Email (email)``` RETURN u.email | Get an user email that's equal to the given email in order to check if already exists.
   MATCH (u:User) RETURN MAX(u.id) AS mx | Get the maximum value of users' id in the database in order to create new user's id.
   CREATE (u:User { id: ```Max id + 1```, fullname: '```First & Last Name```', email: '```Email```', gender: '```Gender```', birthDate: '```Birth Date```', password: '```Password (hashed)```', profileImageUrl: 'https://www.nailseatowncouncil.gov.uk/wp-content/uploads/blank-profile-picture-973460_1280.jpg'}) | Create the new user with all given information as properties.


