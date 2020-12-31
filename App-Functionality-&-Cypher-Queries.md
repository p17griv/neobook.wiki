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
   ##### User gives 'First & Last Name' (Node's ```fullname```), 'Password' (Node's ```password```), 'Gender' (Node's ```gender```), 'Email' (Node's ```email```) and 'Year' - 'Month' - 'Day' (Node's ```birthDate)``` in order to sign-up to the app.

   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.email = ```Email (email)``` RETURN u.email; | Get an user email that's equal to the given email in order to check if already exists.
   MATCH (u:User) RETURN MAX(u.id) AS mx; | Get the maximum value of users' id in the database in order to create new user's id.
   CREATE (u:User { id: ```Max id + 1```, fullname: '```First & Last Name```', email: '```Email```', gender: '```Gender```', birthDate: '```Birth Date```', password: '```Password (hashed)```', profileImageUrl: 'https://www.nailseatowncouncil.gov.uk/wp-content/uploads/blank-profile-picture-973460_1280.jpg'}); | Create the new user with all given information as properties.

3. #### Watch other app's users who live in the same city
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
   CALL { MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p AS posts <br/> UNION <br/> MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:FOLLOWS]->(m:User) <br/> MATCH (m)-[:UPLOADS]->(p:Post) RETURN p AS posts } <br/> RETURN posts ORDER BY posts.timestamp DESC LIMIT 50; | Get the 50 most recent posts of all follows of current user (included logged-in user's posts) ordered by post time.
   MATCH (u)-[:UPLOADS]->(p:Post) WHERE p.id = ```current post's id``` RETURN u.id, u.profileImageUrl, u.fullname; | Get the user-owner of current post

6. #### Like a post
   Cypher Query | Description
   ------------ | ------------
   MATCH (p:Post) WHERE p.id = ```current post's id``` <br/> SET p.likesCount = p.likesCount + 1; | Increase current post's likes number by 1.
   MATCH (p:Post) WHERE p.id = ```current post's id``` <br/> RETURN p.likesCount; | Get the number of current post's likes. 

7. #### Watch overall statistics
   ##### User watches the number of posts created, the number of posts' images, the total posts' likes and the number of followers and follows.
   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p; | Get all posts of logged-in user in order to count them, to count their likes ```likesCount``` and their images ```imageUrl (!= '-')```.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN count(m) as nf; | Get the number of followers.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN m ORDER BY m.fullname LIMIT 6; | Get 6 followers of current user.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN count(m) as nf; | Get the number of follows.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN m ORDER BY m.fullname LIMIT 6"; // Get 6 follows of current user.

8. #### Search for app's users
   ##### User is able to search for other NeoBook users by typing a name in the search bar at the navigation menu.
   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.fullname =~ '(?i)```search term```.*' RETURN u LIMIT 5; | Get the 5 first fullnames that are equal or start with given term (Case-insensitive).

9. #### Follow a user
   ##### User is able to follow other NeoBook users when visiting their profiles.
   Cypher Query | Description
   ------------ | ------------
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User) WHERE m.id = ```user's id of current profile``` <br/> MATCH (u)-[:FOLLOWS]->(m) RETURN count(m) as cm; | Check if logged-in user follows user of current profile.
   MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (m:User) WHERE m.id = ```user's id of current profile``` <br/> CREATE (u)-[:FOLLOWS]->(m); | Logged-in user follows user of current profile.
   MATCH (u:User)-[r:FOLLOWS]->(m:User) WHERE u.id = ```logged-in user's id``` <br/> and m.id = ```user's id of current profile``` <br/> DELETE r; | Logged-in user unfollows user of current profile.

10. #### Watch all user's posts of current profile
    ##### User is able to watch all users' posts when visiting their profile pages or all his/her own posts when they're visiting their profile.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p ORDER BY p.timestamp DESC LIMIT 50; | Get the 50 most recent user's posts of current profile ordered by post time.
    MATCH (u)-[:UPLOADS]->(p:Post) WHERE p.id = ```current post's id``` RETURN u.id, u.profileImageUrl, u.fullname; | Get the user-owner of current post.

11. #### Watch all photos of user's posts of current profile
    ##### User is able to watch all photos of users' posts when visiting their profile pages or all his/her own posts' photos when they're visiting their profile.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (u)-[:UPLOADS]->(p:Post) RETURN p ORDER BY p.timestamp DESC LIMIT 50; | Get the 50 most recent user's posts of current profile ordered by post time in order to get their photos (if they have any).

12. #### Watch all followers and follows
    ##### User is able to watch all users' followers and follows when visiting their profile pages or all his/her own followers and follows when they're visiting their profile.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN count(m) as nf; | Get the number of followers.
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (m:User)-[r:FOLLOWS]->(u) RETURN m ORDER BY m.fullname; | Get all followers of current user ordered by their ```fullname```
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN count(m) as nf; | Get the number of follows.
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` <br/> MATCH (u)-[r:FOLLOWS]->(m:User) RETURN m ORDER BY m.fullname; | Get all follows of current user ordered by their ```fullname```

13. #### Watch all available information about a user
    ##### User is able to watch all users' information (Birth Date ```birthDate```, Age, City ```city```, Country ```Country```, Phone Number ```phone```, Email ```email```, Location (on a map) using ```Longitude``` & ```Latitude```, his/her Interests ```interests``` and Languages ```languages``` when visiting their profile pages or his/her own information when they're visiting their profile.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` RETURN u.fullname, u.birthDate, u.city, u.country, u.phone, u.email; | Get current user's info.
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` RETURN u.longitude, u.latitude; | Get current user's coordinates.
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` RETURN u.interests; | Get current user's interests.
    MATCH (u:User) WHERE u.id = ```user's id of current profile``` RETURN u.languages; | Get current user's languages.

14. #### Edit his/her information
    ##### User is able to edit his/her information (Fullname ```fullname```, Birth Date ```birthDate```, City ```city``` and Phone Number ```phone```.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> SET u.fullname = '```newFullname```', u.phone = ```newPhone```, u.birthDate = '```newBirthYear``` / ```newBirthMonth``` / ```newBirthDay```', u.city = '```newCity```', u.country = '```newCountry```', u.longitude = '```newLongitude```', u.latitude = '```newLatitude```'; | Update user information.
    
15. #### Change his/her profile image
    ##### User is able to change his/her profile image ```profileImageUrl``` by giving a new image URL.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> SET u.profileImageUrl = '```newProfileImageUrl```'; | Update user's profile image URL.

16. #### Change his/her email
    ##### User is able to change his/her Email ```email```.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.email = '```new email```' RETURN u.email; | Get a user email from database that's equal to the given email in order to check if it already exists.
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> SET u.email = '```new email```'; | Update user's email.

17. #### Change his/her password
    ##### User is able to change his/her Password ```password``` by giving a new password and the old password for authentication.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` RETURN u.password; | Get the hash of current user's password in order to check if it matches with the given one.
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> SET u.password = '```new password (hashed)```'; | Update user's password.

18. #### Delete account
    ##### User is able to delete his/her account from the settings menu.
    Cypher Query | Description
    ------------ | ------------
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:UPLOADS]->(p:Post) <br/> DELETE r, p; | Delete all user's posts.
    MATCH (u:User) WHERE u.id = ```logged-in user's id``` <br/> MATCH (u)-[r:FOLLOWS]-(m:User) <br/> DELETE r; | Delete all user's follow connections.
    MATCH (u:User {id: ```logged-in user's id```}) <br/> DELETE u; | Delete user account.

***