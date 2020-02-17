Step by step documentation on configuring MySQL, Laravel, and Nginx with Docker

Prerequisites:
- Set up Ubuntu 18.04 machine with named sudo user and static ip address, install docker and docker-compose

Step 1)
Install the necessary dependencies for this project
`cd ~` 
`git clone https://github.com/laravel/laravel.git laravel-app`
`cd ~/laravel-app`
`docker run --rm -v $(pwd):/app composer install`
`sudo chown -R $USER:$USER ~/laravel-app`