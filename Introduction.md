This Wiki provides all informations about the server side application of Voting PoC.

## General information
The application is built with
* Java 8
* Apache Maven
* Spring Boot (version 1.3.5)
* MongoDB (version 3.2.4)

The application requires a running and initialized instance of MongoDB on start up. All functions are exposed via REST interface. For monitoring purposes a JMX based interface is implemented. Authorization between client and server applications is secured by JWT.  
The application is a three tier, multiple modules maven project. For further information see the corresponding pom.xml files.

## Content
[1. Prepare system environment](https://github.com/JochenSchnaidt/pac-server/wiki/Prepare-system-environment)  
[2. Setup Database] (https://github.com/JochenSchnaidt/pac-server/wiki/Setup-Database)  
[2.1 Installation development environment](https://github.com/JochenSchnaidt/pac-server/wiki/Installation-of-development-environment)  
[2.2 Installation production environment](https://github.com/JochenSchnaidt/pac-server/wiki/Installation-of-production-environmentt)  
[3. Eclipse Setup] (https://github.com/JochenSchnaidt/pac-server/wiki/Eclipse-Setup)  
[4. Start the application] (https://github.com/JochenSchnaidt/pac-server/wiki/Start-the-application)  