***

**Step-by-step instructions for creating and filling a Neo4j graph database with random users and posts and running NeoBook (the social network app) local on your machine or on a server!**

***

##### Create and fill a graph database
1. Run ``` git clone (url of the repository) ``` into a directory in order to download the project.
2. Download, install **[Neo4j](https://neo4j.com/download-center/)** Desktop or Server and create a database
3. Change the ```url```, ```username``` and ```password``` values in 'connect_to_db.py' file to match your server credentials.
4. Start your neo4j database. (if you already haven't)
5. Filling Database with Dummy Data
   - **Option 1** - [In 'Fill Database (200,000 Users)' directory]: 
       - Install python dependencies (Install Python 3 if you haven't)
          - ```pip install neo4j``` ([Neo4j Driver for Python](https://neo4j.com/developer/python/))
          - ```pip install names``` ([Name generator library](https://pypi.org/project/names/)) (Run as administrator if needed)
       - Run the 'insert_users.py' with: (Creates 200k users with random information)
          - ```python insert_users.py``` command
       - Run 'insert_relationships.py' with: (Creates 'follow' relations between users using 'Data/Slashdot0902.txt' relationship data.
          - ```python insert_relationships.py``` command
       - Run the 'insert_posts.py' with: (Creates posts with random content for each user)
          - ```python insert_posts.py``` command
          - give the minimum and maximum number of users' posts
   - **Option 2** - [In 'Fill Database (50 Users) - **Test Mode**' directory]:
       - Install python dependencies (Install Python 3 if you haven't)
          - ```pip install neo4j``` ([Neo4j Driver for Python](https://neo4j.com/developer/python/))
          - ```pip install names``` ([Name generator library](https://pypi.org/project/names/)) (Run as administrator if needed)
       - Run the 'insert_users.py' with: (Creates 50 users with random information)
          - ```python insert_users.py``` command
       - Run 'insert_relationships.py' with: (Creates 'follow' relations between the 50 users using 'Data/Slashdot0902.txt' relationship data.
          - ```python insert_relationships.py``` command
       - Run the 'insert_posts.py' with: (Creates posts with random content for each user)
          - ```python insert_posts.py``` command
          - give the minimum and maximum number of users' posts
#### Running NeoBook - App
6. Copy the 'app' folder (or only the contents of the folder) to 'htdocs' directory (if you're using [XAMPP](https://www.apachefriends.org/index.html)) or 'var/www' directory (if you're using [Apache HTTP Server](https://httpd.apache.org/download.cgi) on Linux)
7. Open the website with your browser using the following address:
    - [http://127.0.0.1/app](http://127.0.0.1/app) (or [http://127.0.0.1/](http://127.0.0.1/) if you removed app folder)
8. Create a new user or sign-in as an existing one with his ```id``` as 'Username' and 'Password'

***

##### Notes
- Python scripts at step '6.' should be executed only once.
- In some cases additional PHP dependencies may be needed:
   - Install '[Composer](https://getcomposer.org/download/) Dependency Manager for PHP' (on Windows)
   - In 'app' directory (or 'htdocs' directory) run:
       - ```composer require neoxygen/neoclient``` command (Adds a [Neo4j Driver for PHP](https://github.com/neoxygen/neo4j-neoclient))