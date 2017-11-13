This page describes how to migrate an existing WebProtégé 2.x installation (e.g. 2.6.0) to a WebProtégé 3.x installation.  A WebProtégé 3.x .war file cannot simply be "dropped in" as a replacement for previous versions of WebProtégé because the backend storage mechanisms are not compatible.  To preserve existing data (projects, project settings, discussion threads etc.) you need to run the WebProtégé migration tool.

## Before you perform the migration

Before proceeding with the migration we recommend that you back up your existing WebProtégé installation.  The upgrade process will modify both the WebProtégé **data directory** and the contents of the **webprotege** database in MongoDB.  You should therefore back up both of these items.  The data directory can be backed up by copying it to another location (note that you should do this regularly anyway!).  Options for backing up a MongoDB database may be found [here](https://docs.mongodb.com/manual/core/backups/).

## Migration steps

1. **Stop tomcat (the servlet container that you use to run WebProtégé)**.
2. Download the WebProtégé migration tool, **migrate-webprotege.jar**, from here.
3. Open a terminal and change the working directory to the directory containing the `migrate-webprotege.jar` file that you just downloaded.
3. Run the migration tool.  To do this, type the command below, replacing ```<Options>``` with the options documented below.  Depending on the size of projects in your WebProtégé installation you may need to alter the maximum memory (using the ```-Xmx``` flag) that should be made available to Java.

    ```bash
    java -Xmx2000M -jar migrate-webprotege.jar <OPTIONS>
    ```

    The migration tool supports the following options, however only the ```-d``` (WebProtégé database name) and the ```-w``` (data directory path) options are required.
    
    ```bash
     -d,--database <arg>         WebProtégé database name 
     -w,--data-directory <arg>   The WebProtégé data directory path
     -h,--mongo-host <arg>       Mongo DB host name e.g. localhost or
                                 my.server.com
     -p,--mongo-port <arg>       Mongo DB port
    ```
    
    For example, if your current WebProtégé installation uses the _default_ database name (`webprotege`) and the _default_ data directory (`/data/webprotege`) the migration would be run by typing:

    ```bash
    java -jar migrate-webprotege.jar -d "webprotege" -w /data/webprotege
    ```

5. The migration tool should run, printing out its progress as it goes.  Once the tool finishes the migration you are ready to replace the previous webprotege.war file with the war file for WebProtégé 3.0.0.