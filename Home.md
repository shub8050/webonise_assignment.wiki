# Welcome to the webonise_assignment wiki!

### Server 1 tasks: 
4. Setup Ansible on Server-1 (i-0522a07d90d1cdbb7) and write a playbook that will install following packages on both servers <br/>
* htop
* curl 
* sysstat 
* postgresql database server  
* create a user 'deploy' with sudo access 
5. Setup Nagios monitoring on another EC2 instance Server-1 (i-0522a07d90d1cdbb7)  
We expect Nagios server to have following checks on Wordpress+Drupal instance (i-0c0dfa9abe95e2316) <br/>
* CPU Utilization
* Memory Utilization	
* Disk space 
* Nginx process

Nagios server should have following checks for itself:<br/>
* CPU Utilization
* Memory Utilization	
* Disk space 
* Nagios process
### Server 2 tasks:
1. Install Wordpress(latest version) on the server and load website over Server-2 and should be accessible over domain wordpress.weboapps.com <br/>
2. Install Drupal(latest version) on the server and load website over Server-2 and should be accessible over domain drupal.weboapps.com <br/>
3. Write a MySQL backup script for both of these websites </br>
* Run this script daily
* Backup retention period will be 7 days
<br/>
Both websites should be working on Port 80. <br/>
Wordpress app and the Drupal app should have separate MySQL users to connect to the database.