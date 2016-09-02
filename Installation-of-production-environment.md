To fulfill the minimum requirements of MongoDB specification for a production system, the application will run on a replication set consisting of three MongoDB instances. To keep the installation as simple as easy, default scripts for the basic setup are provided. 

**Note:**  
The scripts are examples to setup a replication set on a single host. For real production setup follow the instructions on [https://docs.mongodb.com/v2.6/tutorial/deploy-replica-set-with-auth/] and install each MongoDB instance on a separate host.

### Prepare the file system to host the MongoDB 

On the root directory create a directory structure like shown in the picture. Place the initialization scripts from the tools repository in the "prod" directory.

**Optional:**  
The tools repository provides a default keyfile. When you create a new keyfile for the usage on Windows hosts, use the old  "cmd.exe" to call `> openssl`  
MongoDB expects an ASCII or UTF-8 encoded keyfile. While the "cmd.exe" generates this, the new "powershell.exe" of Windows creates UTF-16 encoded files which are not usable by MongoDB.


### Setup the actual database
* Start the first MongoDB via command prompt  
    `> mongod –config mongo1.conf`  
    Check if the start was successful via "log/database/node1.log"
* Open a new command prompt and start the second instance  
    `> mongod –config mongo2.conf`  
    Check if the start was successful via "log/database/node2.log"
* Open a new command prompt and start the third instance  
    `> mongod –config mongo3.conf`  
    Check if the start was successful via "log/database/node3.log"
* Open a new command prompt and execute the js file via mongo shell   
    `> mongo 01_init_replica_set.js`  
    This step takes a while to complete  
    Check if the initialization on each node was successful  
* Open a mongo shell by typing "mongo" and check the status of the replication set  
    `> rs.status()`  
    Check the host and port number of the PRIMARY node, see image
* Execute the following js scripts via mongo shell   
   **Note:** check if you need an additional "--port" or "--host" parameter to execute these scripts on the primary node  
   `> mongo 02_prepare_database.js`  
   `> mongo 03_databasae_user.js`  
   `> mongo 04_init_database.js`  
* Import an initial data set for the first application administrator with mongoimport, to grant the administrator role to other accounts  
   `> mongoimport -u voting_app -p 12345678 --authenticationDatabase application_users -d voting_poc -c users < users.json`

**Note:**  
If your directory structure is differing from the proposed structure, you need to adapt the ".conf" configuration files.
When you work with differing hosts or port numbers you need to adapt the ".conf" configuration files and "01_init_replica_set.js".

MongoDB is now ready to be used in production mode.

**Important:**  
Names of users and databases are suggestions for the PoC and needed to be adapted according to enterprise standards and compliance during setup of the actual database 

The imported administrator acount can be accessed with the following credentials:  
`email: "initial_administrator@no_valid_domain.___"`     
`password: "absolutly_secret_password"`    
Delete the imported administrator account after a native person was granted with the administrator role.


### Native working with the mongo shell
To start the mongo shell to connect as administrator use:  
`> mongo -u databaseAdmin -p abc123 --authenticationDatabase admin`

To start the mongo shell to connect as application user use:  
`> mongo voting_poc -u voting_app -p 12345678 --authenticationDatabase application_users`

### Script overview
The scripts for development and production setup both execute the same setup:  
1. An administrator is added who has the privileges to manage other users  
2. A new database called "application_users" is created  
    Database "application_users" is the central store of all technical user accounts which are used by applications to secure the access to the database.  
3. A new application user "voting_app" is added to the database.  
4. Index creation  
   The application uses the email address as unique identifier for authentication. Therefore a unique index is created on the field in the according "users" collection.

On production setup an additional cluster administrator is created.
