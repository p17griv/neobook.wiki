***

**All users' capabilities in the Social Network App with the corresponding Cypher queries running in the background**

***

Users are able to:
1. #### Log-in
   ##### User gives 'Username' (Node's ```id```) and 'Password' (Node's ```id```) in order to sign-in to the app.

   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```Username (id)``` RETURN u.password; | Get the password (hash) for the given username (id).

2. #### Register
   ##### User gives 'First & Last Name' (Node's ```fullname```), 'Password' (Node's ```password```), 'Gender' (Node's ```gender```), 'Email' (Node's ```email```) and 'Day' - 'Month' - 'Year' (Node's ```birthDate)``` in order to sign-up to the app.

   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.email = ```Email (email)``` RETURN u.email; | Get an user email that's equal to the given email in order to check if already exists.
   MATCH (u:User) RETURN MAX(u.id) AS mx; | Get the maximum value of users' id in the database in order to create new user's id.
   CREATE (u:User { id: ```Max id + 1```, fullname: '```First & Last Name```', email: '```Email```', gender: '```Gender```', birthDate: '```Birth Date```', password: '```Password (hashed)```', profileImageUrl: 'https://www.nailseatowncouncil.gov.uk/wp-content/uploads/blank-profile-picture-973460_1280.jpg'}); | Create the new user with all given information as properties.

3. #### Watch app's users who live in the same city
   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```id``` RETURN u.city; | Get logged-in user's city.
   MATCH (m:User) WHERE m.city = ```user's city``` RETURN m ORDER BY m.fullname LIMIT 15; | Get 15 users who live in the same city

4. #### Create new post
   ##### User gives some text and an 'image URL' (optional) in order to create a new post.
   Cypher Query | Description
   ------------ | ------------
   MATCH (p:Post) RETURN MAX(p.id) AS mx; | Get the maximum value of posts's id in the database in order to create new post's id.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> CREATE (u)-[:UPLOADS]->(p:Post {id: ```Max id + 1```, text: '```given text```', imageUrl: '```given image URL```', timestamp: '```current date & time```', likesCount: 0 }); | Create a new post with image.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> CREATE (u)-[:UPLOADS]->(p:Post {id: ```Max id + 1```, text: '```given text```', timestamp: '```current date & time```', likesCount: 0, imageUrl: '-' }); | Create a new text-only post.

5. #### Watch all posts of users that follows
   Cypher Query | Description
   ------------ | ------------
   CALL { MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p AS posts <br/> UNION <br/> MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:FOLLOWS]->(m:User) <br/> MATCH (m)-[:UPLOADS]->(p:Post) RETURN p AS posts } <br/> RETURN posts ORDER BY posts.timestamp DESC LIMIT 50; | Get 50 posts of all follows of current user (included logged-in user's posts) ordered by post time.
   MATCH (u)-[:UPLOADS]->(p:Post) WHERE p.id = ```current post's id``` RETURN u.id, u.profileImageUrl, u.fullname; | Get the user-owner of current post

6. #### Watch overall statistics
   ##### User watches the number of posts created, the number of posts' images, the total posts' likes and the number of followers and follows.
   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p; | Get all posts of logged-in user in order to count them, to count their likes ```likesCount``` and their images ```imageUrl (!= '-')```.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN count(m) as nf; | Get the number of followers.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN m ORDER BY m.fullname LIMIT 6; | Get 6 followers of current user.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN count(m) as nf; | Get the number of follows.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN m ORDER BY m.fullname LIMIT 6"; // Get 6 follows of current user.

7. #### Watch overall statistics
   ##### User watches the number of posts created, the number of posts' images, the total posts' likes and the number of followers and follows.
   Cypher Query | Description
   ------------ | ------------
