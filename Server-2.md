# Webonise Lab Assignment <br/>
## SERVER 2 (IP: 54.199.237.168)

### Step 1: Install docker 
```
apt-get update
apt-get install docker.io -y
systemctl start docker
systemctl enable docker
```
### Step 2: Create a docker compose file that will run wordpress and mysql database containers.
Use this command to run the docker-compose file: `docker-compose -f docker-compose.yml up -d`
* docker-compose.yml:
```
version: '2'
services:
   db:
     image: mysql:5.7
     volumes:
       - ./db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: wordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress 
```
### Step 3: Create a docker compose file that will run drupal and mysql database containers.
```
version: '2'
services:
   drupaldb:
     image: mysql:5.7
     volumes:
       - ./drupal_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: drupal
       MYSQL_DATABASE: drupal
       MYSQL_USER: drupal
       MYSQL_PASSWORD: drupal

   drupal:
     depends_on:
       - drupaldb
     image: drupal:latest
     ports:
       - "8080:80"
     restart: always
     volumes:
       - /var/www/html/modules
       - /var/www/html/profiles
       - /var/www/html/themes
       - /var/www/html/sites
     privileged: true
```
### Step 4: Install nginx
`apt-get install nginx -y` 

### Step 5: Remove the default file in etc/nginx/sites-available and create a new file.
(Note: Create a link of this file in sites-enabled directory using: `ln -s /etc/nginx/sites-available/wordpress_drupal /etc/nginx/sites-enabled/wordpress_drupal`) <br/>
* wordpress_drupal:
```
server{
     listen 80;
     server_name wordpress.weboapps.com;
     location / {
      proxy_pass "http://52.197.141.20:8000" ;
     }

}
server{
     listen 80;
     server_name drupal.weboapps.com;
     location / {
      proxy_pass "http://52.197.141.20:8080" ;
     }

}
```
### Step 6: Enter the wordpress mysql db container and create a script that will generate the backup of mysql db. 
Make this script executable : `chmod +x upload.sh` <br/>
This script will also upload the backup to s3 bucket everyday and create a backup retention period of 7 days. <br/>
Also create a crontab record for running the script daily at 1 hr 1 min : 01 01 * * * sh /upload.sh
* upload.sh <br/>
```
#!/bin/bash

name=`date +"%s - %A %d %B %Y @ %H:%M"`

mysqldump -uwordpress -pwordpress wordpress > "/root/mysqlbackup/$name-Wordpress.sql"

s3cmd put "/root/mysqlbackup/$name-Wordpress.sql" s3://mysql-wordpress/
find /root/mysqlbackup/ -type f -name '*.sql' -mtime +7 -exec rm {} \;
```
### Step 7: Repeat the above step for drupal mysql db container.
### Step 8: Add the IP details to the host file in /etc/hosts:
`52.197.141.20 wordpress.weboapps.com drupal.weboapps.com` <br/>
And restart nginx: `service nginx restart`