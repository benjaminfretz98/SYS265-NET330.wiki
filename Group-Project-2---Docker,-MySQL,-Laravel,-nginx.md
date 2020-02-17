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

After doing all of this, your docker-compose.yml should look similar to the one shown directly above step 4 on the Digital Ocean website. \
https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose

----------------------------------------------

Step 4)
Create the Dockerfile (The file which instructs docker what to do with all this information in the .yml)
`nano ~/laravel-app/Dockerfile`
This is another lengthy config file which is written out clearly underneath **Step 4** on the digitalocean tutorial

----------------------------------------------

Step 5)
Configure the PHP service to act as a PHP processor for requests that nginx receives. \
`mkdir ~/laravel-app/php` \
`nano ~/laravel-app/php/local.ini`

Within this .ini file \
`upload_max_filesize=40m` \
`post_max_size=40m`

Save the file

----------------------------------------------

Step 6)
Configure Nginx \
`mkdir -p ~/laravel-app/nginx/conf.d` \
`nano ~/laravel-app/nginx/conf.d/app.conf` \
Within this app.conf file, you will specify the port among other web server things that nginx will use \
The whole config file is viewable at the digitalocean link underneath **Step 6**

----------------------------------------------

Step 7)
Configure MySQL \
`mkdir ~/laravel-app/mysql` \
`nano ~/laravel-app/mysql/my.cnf` \
Within the file add these lines \
`[mysqld]` \
`skip-grant-tables` \
`general_log = 1` \
`general_log_file = /var/lib/mysql/general.log`

----------------------------------------------

Step 8) Copy the .env file that is used by Laravel to define it's environment \
`cp .env.example .env` \
With this done, you should be able to start it all!
`docker-compose up -d`
`docker-compose ps`

----------------------------------------------

Step 9) use the command `docker-compose exec` to edit the .env file in your mysql db container \
`docker-compose exec app vi .env` **The DigitalOcean guide says to use nano and this causes errors** \
Change the following fields; \
`DB_HOST=db` \
`DB_DATABASE=laravel` \
`DB_USERNAME=laraveluser` \
`DB_PASSWORD=password` \

Now you generate an application key for the Laravel application \
`docker-compose exec app php artisan key:generate` \
Cache these newly configured settings \
`docker-compose exec app php artisan config:cache`

**To test that all of this works, navigate to `http://your_server_ip` in a browser, and you should be greeted with the Laravel homepage

----------------------------------------------

Step 10) Create a user for MySQL database (essentially make a named sudo user)
`docker-compose exec db bash` \
This will place you inside your container that has mysql running
`mysql -u root -p`
Type in the password you set in your docker-compose.yml for MySQL

Once inside, type
`show databases;`

You should see the Laravel database. Type the following commands \
`GRANT ALL PRIVILEGES ON laravel.* TO 'laraveluser'@'%' IDENTIFIED BY 'password'; \
`FLUSH PRIVILEGES;` \
`EXIT;` \
`exit`

----------------------------------------------

Ensure the link between Laravel and MySQL is working properly \
`docker-compose exec app php artisan migrate` \
You should be greeted with `Migration table created successfully` \

Test to see that what you just ran was successfully saved in the database \
`docker-compose exec app php artisan tinker` \
`>>> \DB::table('migrations')->get();` 

You should get an output that starts with the text \ 
`Illuminate\support\Collection {#2345` 

If this occurrs, your database and laravel are connected properly.



