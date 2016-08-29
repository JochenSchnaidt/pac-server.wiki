The following chapter describes how to setup the database for development and production.

## Version
The Voting PoC application is developed and runs with release 3.2.4 (April 2016) of MongoDB. The installer /packages are available on [https://www.mongodb.com/download-center#community].

## Installation
There is a very good installation guide for MongoDB available on [https://docs.mongodb.org/manual/installation]. Therefore this guide will concentrate onto the application specific installation and setup.

For the ease of usage, define the path to the MongoDB binaries/executables in the environment variables.

## Installation of development environment

The installation database is a single instance MongoDB. The application is designed to work with authentication even on development level. To keep the installation as simple as easy, default scripts for the basic setup are provided. 

### Prepare the file system to host the MongoDB 

On the root directory create a directory structure like shown in the picture. Place the initialization scripts from the tools repository in the “dev” directory.

### Setup the actual database
* Start the MongoDB via command prompt  
    `> mongod –config init_mongo.conf`  
    Check if the start was successful via "log/database/init.log"
* Open a new command prompt and execute the js file via mongo shell 
    `> mongo 01_prepare_database.js`  
* Shut down the MongoDB instance
* Restart the the database with the other configuration file  
    `> mongod –config mongo.conf`  
    Check if the start was successful via "log/database/node.log"
* Execute the following js scripts via mongo shell   
    `> mongo 02_init_database_user.js`  
    `> mongo 03_init_database.js`  
* Import an initial data set with mongoimport (optional)  
    `> mongoimport -u voting_app -p 12345678 --authenticationDatabase application_users -d voting_poc -c users < users.json`  
    `> mongoimport -u voting_app -p 12345678 --authenticationDatabase application_users -d voting_poc -c votes < votes.json`

MongoDB is now ready to be used in development mode.

**Note:**  
If your directory structure is differing from the proposed structure, you need to adapt the "init_mongo.conf" and "mongo.conf" configuration files.

### Native working with the mongo shell
To start the mongo shell to connect as administrator use:  
`> mongo -u "databaseAdmin" -p "abc123" --authenticationDatabase "admin"`

To start the mongo shell to connect as application user use:  
`> mongo -u voting_app -p 12345678 --authenticationDatabase application_users`

