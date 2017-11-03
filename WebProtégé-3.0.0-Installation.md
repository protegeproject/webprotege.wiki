This page describes how to install a brand new version of WebProtege 3.0.0.  Please note that these instructions are for system administrators/managers that want to configure a local installation of WebProtege.  We prefer that you use the Stanford hosted version of WebProtege at http://webprotege.stanford.edu, however, we realize that this is not possible in all cases.

## Prerequisites 

WebProtege requires the following software components to be installed:

- [Tomcat](https://tomcat.apache.org), or some other servlet container.
- [MongoDB](https://www.mongodb.com).  Installation instructions can be found [here](https://docs.mongodb.com/manual/installation/).

You can find installation and setup instructions for these components at their respective websites by following the links above.

## Set up the necessary directories for WebProtege

### Create the WebProtege data directory (required)

WebProtege requires a directory to store its data in.  You can create this anywhere on your system that is readable by the user that tomcat runs under, however we recommend that you use a system standard such as ```/srv/webprotege```.  It is important that the data directory has the appropriate permissions so that tomcat can write to it.

If you have an existing WebProtege 2.x installation *you will need to migrate the data that is stored by WebProtege to the new backend format*.  To do this you should follow the [migration instructions here](https://github.com/protegeproject/webprotege/wiki/Migrate-an-existing-WebProtégé-2.x-installation-to-a-WebProtégé-3.x-installation).

### Create the WebProtege config directory (recommended)

WebProtege has two configuration files: 

- **webprotege.properties**.  This file contains critical settings such as the path to the data directory and database connection information.
- **mail.properties**.  This file contains mail server settings that WebProtege will use for sending out email notifications to users.

By default, both of these configuration files are embedded in the WebProtege war file (in the ```WEB-INF/classes``` directory) and will be read from there.  However, we _strongly_ recommend that you make copies of these files, adjust the settings as necessary for your installation, and place them in the ```/etc/webprotege``` directory on your system.  WebProtege will check for these configuration files in this location before using the embedded default configuration files.

1. Create the directory ```/etc/webprotege```
2. Ensure that the directory has the appropriate permissions so that it can be read by Tomcat (or your particular servlet container).
3. Create a copy of the ```webprotege.properties``` file inside ```/etc/webprotege```.  You can copy the contents of the default ```webprotege.properties``` file from [here]() and modify the various properties as appropriate for your installation.
4. In ```web protege.properties``` you should set the ```data.directory``` property to point to the WebProtege data directory on you installation (the directory that you created in the steps above).  The default value for this property is ```/srv/webprotege```.
4. Ensure that the ```webprotege.properties``` file can be read by Tomcat (or your particular servlet container). 
5. Create a copy of the ```mail.properties``` file inside ```/etc/webprotege```.  You can copy the contents of the default ```mail.properties``` file from [here]() and modify the various properties as appropriate for your installation.
6. Ensure that the ```mail.properties``` file can be read Tomcat.


### Create the WebProtege logs directory (recommended)

1. Create the directory ```/var/logs/webprotege``` 
2. Ensure that the directory has the appropriate permissions so that it can be written to by the user that tomcat runs under.

## Install WebProtege

### Install the WebProtege 3.0.0 application files

1.  Make sure that tomcat is stopped.
2.  Delete the ```webprotege``` directory and the ```webprotege.war``` file, both of which are contained in the tomcat webapps directory.
3. Ensure that tomcat is stopped and that the tomcat webapps directory does not contain any webprotege files.
4. Download the WebProtege 3.0.0 war file.
5. Rename the downloaded war file to ```web protege.war```
6. Copy the ```webprotege.war``` file to the tomcat webapps directory.  You must ensure that the ```webprotege.war``` file is readable by the user that tomcat runs under.  
7. Start tomcat.
8. Ensure that WebProtege is running by opening a Web browser and navigating to ```https://localhost:8080/webprotege```.

### Bootstrap WebProtege with an Admin Account

1.  Download the WebProtege setup tool from [here]().

### Configure the WebProtege Application