### Me and my two group mates are going to use Zabbix to monitor the networks of our environments. This wiki page is to document my process of installing and using Zabbix.

1. Installing the Zabbix agent on wks01
The agent will allow me to manage the server on nmon01 from a browser on my windows machine. 

![image](https://github.com/RigPig/SYS-265/assets/90580134/a5c34eeb-b449-4656-a877-b50bb64646bf)

I set the server IP to that of nmon01s IP, since that is where I will be installing the zabbix server.  

2. Installing Zabbix server on nmon01

- I will run Zabbix under an apache web server. First I am going to install apache/httpd, which I have done many times.

- Installing and configuring MariaDB
** I will be using MariaDB as the database for my Zabbix installation**