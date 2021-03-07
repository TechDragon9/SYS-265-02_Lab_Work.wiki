### Initial Setup
I initially setup my project in WKS01 by an ssh session to docker01. Once on docker01, I created a new directory for my project and named it. The name I gave it was StoredScriptsProject. After the directory was created, I then went into the new directory and created a docker-compose.yml file. This would be where I customize and dockerize my webpage and database explained in the next two sections.

### Dockerized Webpage:
This was created around the same time as the Dockerized Database. In the docker-compose.yml file, I created a section for webserver, which uses ngnix. The code is written like this:

services:

   webserver:

     depends_on:

       - db

     image: nginx

     ports:

       - "80:80"

       - "443:443"

     restart: always

     environment:

       NGINX_DB_HOST: db:3306

       NGINX_DB_USER: nginx

       NGINX_DB_PASSWORD: nginx

       NGINX_DB_NAME: nginx

This created the webserver, in which it was successfully installed and functional. At the moment, not much is done yet as it creates an html/webpage, but no additional functionality has been added (nor have new webpages been added for use).
### Dockerized Database:
This was created slightly before the Dockerized Webpage, but was included in the same docker-compose.yml file. Inside the .yml file, I create a section for the database and specified the name of the database. The type of database used was mySQL. The code is as follows:

services:

   db:

     image: mysql:5.7

     volumes:

       - db_data:/var/lib/mysql

     restart: always

     environment:

       MYSQL_ROOT_PASSWORD: mynginx

       MYSQL_DATABASE: nginx

       MYSQL_USER: nginx

       MYSQL_PASSWORD: nginx

volumes:

    db_data: {}

This ultimately creates the database and sets it to work for nginx. It should be fully functional and active.
### Final docker-compose.yml
This is what the full docker-compose.yml file should look like when done (this is how I had it done):

version: '3.3'

services:

   db:

     image: mysql:5.7

     volumes:

       - db_data:/var/lib/mysql

     restart: always

     environment:

       MYSQL_ROOT_PASSWORD: mynginx

       MYSQL_DATABASE: nginx

       MYSQL_USER: nginx

       MYSQL_PASSWORD: nginx

   webserver:

     depends_on:

       - db

     image: nginx

     ports:

       - "80:80"

       - "443:443"

     restart: always

     environment:

       NGINX_DB_HOST: db:3306

       NGINX_DB_USER: nginx

       NGINX_DB_PASSWORD: nginx

       NGINX_DB_NAME: nginx

volumes:

    db_data: {}

Once the file was finished, using the docker-compose up -d command starts the project up.