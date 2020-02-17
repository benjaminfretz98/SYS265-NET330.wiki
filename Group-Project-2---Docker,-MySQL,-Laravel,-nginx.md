Step by step documentation on configuring MySQL, Laravel, and Nginx with Docker

Prerequisites:
- Set up Ubuntu 18.04 machine with named sudo user and static ip address, install docker and docker-compose

----------------------------------------------

Step 1)
Install the necessary dependencies for this project \
`cd ~` \
`git clone https://github.com/laravel/laravel.git laravel-app` \
`cd ~/laravel-app` \
`docker run --rm -v $(pwd):/app composer install` \
`sudo chown -R $USER:$USER ~/laravel-app`

----------------------------------------------

Step 2)
Create the Docker-Compose.yml \
`nano ~/laravel-app/docker-compose.yml` \
Refer to Step 2 at this link for the exact configuration syntax of this .yml file \
https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose 

----------------------------------------------

Step 3) In your docker-compose.yml, within your #MySQL Service container, directly above "networks:", put in "volumes:" and an indented " - dbdata:/var/lib/mysql". For an exact image of syntax, refer to Step 3 at the digital ocean link above.

Additionally, at the bottom of the file add `volumes:` with an indented `dbdata:` below it, and below that a `driver: local` \
Add A bind mount to the `db` service for the MySQL config files which will be created later \
Underneath "volumes" where you previously added dbdata:/var/lib/mysql, add another line which reads \
`- ./mysql/my.cnf:/etc/mysql/my.cnf`

Do a similar thing adding the `volumes:` section under the `#Nginx Service` section of the `docker-compose.yml` directly above the `networks:` header \
Add the lines `- ./:/var/www` and below that `- ./nginx/conf.d/:/etc/nginx/conf.d`

Finally, do a similar thing by adding a `volumes:` section in the `#PHP Service` section of the .yml \
Add the volumes `- ./:/var/www` and `- ./php/local.ini:/usr/local/etc/php/conf.d/local.ini` 

After doing all of this, your docker-compose.yml should look similar to the one shown directly above step 4 on the Digital Ocean website.

----------------------------------------------



