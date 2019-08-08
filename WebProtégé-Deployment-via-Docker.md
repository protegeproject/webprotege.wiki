Follow these step-by-step instructions to deploy WebProtégé using the cross-platform Docker container technology.

## Prerequisite
Download and install Docker Desktop which will include the Docker Engine and Docker Compose. Follow the installation instructions at the [Docker Website](https://hub.docker.com/).

## Building the WebProtégé Docker Image 

1. Open the Terminal app and download the WebProtégé project.
   ```bash
   $ git clone https://github.com/protegeproject/webprotege.git
   $ cd webprotege
   ```
2. Open the `webprotege.properties` file and change the `mongodb.host` property to "mongo". This entry host name points to the same MongoDB service label specified in the docker-compose file that we are going to create in the later step.
   ```bash
   $ vi webprotege-server-core/src/main/resources/webprotege.properties
   ```
3. Enter the following command in the Terminal to build the docker image.
   ```bash
   $ docker build -t protegeproject/webprotege . 
   ```

## Running the WebProtégé Docker Image
1. Create a new file called "docker-compose.yml" and copy-and-paste the following text:
   ```yml
   version: '3'

   services:
   mongo:
     image: mongo:4.1-bionic
     ports:
       - 5001:27017
   webprotege:
     image: protegeproject/webprotege
     ports:
       - 5000:8080
     depends_on:
       - mongo
   ```
2. Enter this following command in the Terminal to start the docker container.
   ```bash
   $ docker-compose up
   ```
3. Open Google Chrome (or any other Web browser) and go to [http://localhost:5000](http://localhost:5000). Your deployment is successful if you see the WebProtégé login page.

## WebProtégé Initial Setup
1. Enter this command in the Terminal to access the container in an interactive bash shell.
   ```bash
   $ docker exec -it webprotege_webprotege_1 bash
   ```
2. Set up an administrator account by executing the `webprotege-cli.jar` application from inside the container. Enter your chosen user name, email address and password to complete the setup.
   ```bash
   # java -jar /webprotege-cli.jar create-admin-account
   Please enter a user name for the administrator:
   Please enter an email address for the administrator:
   Please enter a password for the administrator account:
   Please confirm the password:
   ```
3. Login to WebProtégé as an admin using the previously created credential and go to the application setting page by visiting [http://localhost:5000/#application/settings](http://localhost:5000/#application/settings)
4. Fill out all the mandatory fields and select all the option items in the "Permission" section.

### Acknowledgement
Special thanks for [@Azolo](https://github.com/Azolo) for his contribution of writing the initial Dockerfile and his inputs in the forum discussion.