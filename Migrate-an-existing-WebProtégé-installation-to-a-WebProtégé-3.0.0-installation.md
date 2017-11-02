This page describes how to migrate an existing WebProtege installation (e.g. 2.6.0) to a WebProtege 3.0.0 installation.  WebProtege 3.0.0 cannot simply be "dropped in" as a replacement for previous versions because the backend storage mechanisms are not compatible.  To preserve existing data you therefore need to run the WebProtege migration tool.

## Before you perform the migration

Before proceeding with the upgrade process we recommend that you back up your existing WebProtege installation.  The upgrade process will modify both the WebProtege **data directory** and the contents of the **```webprotege```** database in MongoDB.  You should back up both of these items.  The data directory can be backed up by copying it to another location (note that you should do this regularly anyway!).  Options for backing up a MongoDB database may be found [here].(https://docs.mongodb.com/manual/core/backups/)

## Steps to migrate an existing WebProtege installation to a WebProtege 3.0.0 installation

1. Stop tomcat (the servlet container that you use to run WebProtege)
2. Download the WebProtege upgrade tool from here.
3. Run the WebProtege upgrade tool by typing ```java -jar upgrade-wcebprotege.jar```