# Technologies used for HAPIS database

<br>

I utilized MySQL as the foundation for the HAPIS database, and to achieve a centralized database, it became imperative to host it on a server, whether that's a cloud-based server or a remote server. To streamline this process and enhance accessibility for future developers or individuals interested in hosting the database, I leveraged Docker technology, facilitating smoother deployment onto a server.

<br>

<br>

# Setting up the database on any server using Docker

## To set up the database on a server, you have to follow the following steps:

<br>

1. First, you need to make sure you have docker on the server machine you will use to host the database. If you don't, you can follow the [official documentation](https://docs.docker.com/engine/install/)

<br>

2. Then create a folder on your machine that contains 2 files. The first file is init.sql which contains the sql script for creating the database, and the second file is dockerfile

    * You can navigate to the flutter project where you will find a Docker folder in the root directory of the project that contains both of those files. You can copy paste them into your folder on your server.

<br>
<br>

3. After this open the command prompt or your terminal and navigate to the folder that contains your 2 files (init.sql and dockerfile) and write the following commands:

```bash
docker build -t IMAGE_NAME .
```

> This command builds a new image for you with mysql image and the sql db that was specified in the dockerfile. you can change IMAGE_NAME with any name you want for your image. 

<br>

> For example:

```bash
docker build -t my-mysql-image .
```

> Here the image is named my-mysql-image

<br>

```bash
docker run --name CONTAINER_NAME -p PORT_NUMBER:3306 -e MYSQL_ROOT_PASSWORD=YOUR_PASSWORD_HERE -d -v VOLUME_NAME:/var/lib/mysql IMAGE_NAME
```

> This command runs a docker container for you with the mysql image we created and with a (mysqlvol) volume to persist the data in the database, so data gets saved even if the container itself got deleted. 
> You can change the CONTAINER_NAME with the name you want to give to the container, and PORT_NUMBER with the port number you want to connect to, and YOUR_PASSWORD_HERE with the mysql database password which you have to memorize for later use. You can also change VOLUME_NAME with the name you want to give for your volume. In IMAGE_NAME, write the image name you gave when you were building the image in the previous step.

<br>

> Example:

```bash
docker run --name mysql-wvol -p 3306:3306 -e MYSQL_ROOT_PASSWORD=mysqlpass -d -v mysqlvol:/var/lib/mysql my-mysql-image
```

<br>
<br>


4. The last step would be related to the flutter code. After you clone the repo, you can go the project directory where you will find a .env.example file. Fill it out with the necessary environment variables, and don't forget to change the filename to .env

> Example of .env file:

```bash
IP_ADDRESS='YOUR_SERVER_IP_ADDRESS'
PORT='YOUR__PORT_NUMBER'
DB_PASSWORD='DATABASE_PASSWORD'
```

> In the IP_ADDRESS, you should specify the IP address of your server. 
> The PORT is the port number you specified while creating the docker container using the command above
> The DB_PASSWORD is the password you specified while creating the docker container using the command above

