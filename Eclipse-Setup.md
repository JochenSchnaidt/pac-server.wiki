## General
The application is build with  
Eclipse Java EE IDE for Web Developers.  
Version: Neon Release (4.6.0)
![Eclipse about](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_about.png)

## General workspace settings
* Text file encoding: UTF-8
* New text file delimiter: UNIX

![Eclipse workspace settings](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_workspace_settings.png)

Let Eclipse also remove trailing whitespaces in comments
![Eclipse editor settings](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_java_editor.png)

## Import Code Formatter
There are two formatter files provided in the [pac-tools](https://github.com/JochenSchnaidt/pac-tools) repository. 

### Source Code Clean Up
Go to "Window / Preferences", select "Java / Code Style / Clean Up" push "Import..." select file "Voting_Clean_Up.xml" from the pac-tools repository. [Link](https://github.com/JochenSchnaidt/pac-tools/blob/master/eclipse/Voting_Clean_Up.xml)  

The result should look like this: 
![Eclipse Code Style, Clean Up](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_formatter_clean_up.png)

### Source Code Formatter
Go to "Window / Preferences", select "Java / Code Style / Formatter" push "Import..." select file "Voting_Formatter.xml" from the pac-tools repository. [Link](https://github.com/JochenSchnaidt/pac-tools/blob/master/eclipse/Voting_Formatter.xml)  

The result should look like this:   
![Eclipse Code Style, Clean Up](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_formatter.png)

## Set Java Runtime Environment
To enable Eclipse to show the native Java code, it is useful to use a JDK in Eclipse instaed of an JRE only. Therefore go to "Window / Preferences", select "Java / Installed JREs" push "Add..." and select the base folder of your JDK installation. Tick the JDK as default. 
  
The result should look like this:   
![Eclipse JRE from JDK](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_jre.png)


## Import of Project
The application is a multi module maven project and can be imported via Eclipse Maven Import.
* Therefore click right on the Project Explorer and choose "Import" navigate to "Maven / Existing Maven Projects"  
   ![Import server project 1](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/server_import_1.png)
* Navigate to the git repository folder and add it as "Root Directory". Push "Finish"  
   ![Import server project 2](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/server_import_2.png)
* The imported project is shown as followed in Eclipse  
   ![Imported server project](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/server_imported.png)

## Known Issues
The following issues are known to the current version.

### Known issues with Spring Profiles, Eclipse and JRE configuration
For some not yet identified reasons, when the application profile is set via Eclipse Run Configurations, it is possible that the "temp" folder of Windows systems directs to a protected system folder. If the error occurs on your machine, add the temp directory as JRE parameter in Eclipse.

![Eclipse Run Configurations](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_run_configurations.png)
**Note:**  
When a new profile is introduced the "logback-spring.xml" file must be adapted. Otherwise no log output is shown in IDE or printed to log file.
