### Me and my two group mates are going to use Zabbix to monitor the networks of our environments. This wiki page is to document my process of installing and using Zabbix.

 ### Installing the Zabbix agent on wks01
The agent will allow me to manage the server on nmon01 from a browser on my windows machine. 

![image](https://github.com/RigPig/SYS-265/assets/90580134/a5c34eeb-b449-4656-a877-b50bb64646bf)

I set the server IP to that of nmon01s IP, since that is where I will be installing the zabbix server.  

 ### Installing Zabbix server on nmon01

- I will run Zabbix under an apache web server. First I am going to install apache/httpd, which I have done many times.

**Step 1.** Install and configure PHP 7.2 

Run commands below.

`yum -y install epel-release`
`sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm`

Now install PHP 7.2 packages from the webtatic repository using yum.

`yum -y install mod_php72w php72w-cli php72w-common php72w-devel php72w-pear php72w-gd php72w-mbstring php72w-mysql php72w-xml php72w-bcmath`

After this installation completes, we need to edit the default 'php.ini' file and change some values

` max_execution_time = 600`
 `max_input_time = 600`
 `memory_limit = 256M`
 `post_max_size = 32M`
 `upload_max_filesize = 16M`

Now restart the httpd service.

**Step 2.** Install and Configure MariaDB

MariaDB will be the database I use for Zabbix installation

Install mariadb-server using yum command below.

`sudo yum -y install mariadb-server`

Start the service and enable it so it launches at system boot

`systemctl start mariadb`
`systemctl enable mariadb`

Run this command to configure MariaDB root password 

`mysql_secure_installation`

Type in your root password and press enter. Now we need to create a database for our zabbix install. 

Login to MySQL shell

`mysql -u root -p`

run the  following MySQL queries

`create database zabbix; `

`grant all privileges on zabbix.* to <insertUsername>@'localhost' identified by '<insertPassword>'; `

`grant all privileges on zabbix.* to <insertUsername>@'%' identified by '<insertPassword>'; `

`flush privileges;`
![image](https://github.com/RigPig/SYS-265/assets/90580134/3c42374e-b42e-4d52-a65b-c65c6698c85d)
You should now have a database for Zabbix installation.

**Step 3** Install and configure Zabbix 6.4
