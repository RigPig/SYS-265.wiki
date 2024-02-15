## Zabbix is an open-source monitoring software tool designed to monitor and track the performance and availability of IT resources. I will be configuring a zabbix server to monitor the server VM itself, and two other VMs
### Installing the Zabbix Server

- Install Zabbix repository

 rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm

 yum clean all

- Install Zabbix server, frontend, and agent

 yum install Zabbix-server-mysql zabbix-agent

- Install Zabbix frontend (Enable Red Hat Software Collections)

 yum install centos-release-scl

Edit file /etc/yum.repos.d/zabbix.repo and enable zabbix-frontend repository

![image](https://github.com/RigPig/SYS-265/assets/90580134/5d8ea7db-81c2-4413-8f7c-4e582a80e1dd)

- Install Zabbix frontend packages.

 yum install zabbix-web-mysql-scl zabbix-apache-conf-scl

- Create an initial database (Make sure you have database server up and running, Run the following on your database host)

 mysql -uroot -p

password

`mysql> create database zabbix character set utf8 collate utf8_bin;`

`mysql> create user zabbix@localhost identified by 'password';`

`mysql> grant all privileges on zabbix.* to zabbix@localhost;`

`mysql> set global log_bin_trust_function_creators = 1;`

`mysql> quit`

- On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

 zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix

- Disable log_bin_trust_function_creators option after importing database schema.

 mysql -uroot -p

password

mysql> set global log_bin_trust_function_creators = 0;

mysql> quit;

- Configure the database for Zabbix server (Edit file /etc/zabbix/zabbix_server.conf)

DBPassword=password

Change any configuration you see fit for your machine here

- Configure PHP for Zabbix frontend (Edit file /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf uncomment and set the right timezone for you)

; php_value[date.timezone] = America/New_York

- Start Zabbix server and agent processes (Start Zabbix server and agent processes and make it start at system boot)

systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm

systemctl enable zabbix-server zabbix-agent httpd rh-php72-php-fpm
***
## Installing Zabbix Agents

- The agents need to be downloaded on any device you want to monitor with Zabbix. It is how the device is able to communicate with the Zabbix server.

Install Zabbix repository

rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm

 yum clean all

- Install Zabbix agent

 yum install zabbix-agent

Edit the configuration file /etc/zabbix/zabbix_agentd.conf to suit your needs for that particular machine

Start Zabbix agent process (Start Zabbix agent process and make it start at system boot)

systemctl restart zabbix-agent

systemctl enable zabbix-agent
***
## Reflection and problems faced
- The newest version of Zabbix frontend and main server were not available for our OS version. Unknown to us, we accidentally installed a proxy server, thinking it was the main server. We had to revert to a snapshot after and use an older version of zabbix.

- We Messed with the config file WAY too much to troubleshoot an unknown spelling error in our previous commands. We had to go back through the config file and set the settings to default

- The zabbix server was running, but on the frontend GUI the server status was off.

I first checked the log files and saw a number of errors where certain resources the server was trying to bind to were denied access:

![image](https://github.com/RigPig/SYS-265/assets/90580134/b518470d-547b-4423-b780-a3a00aac78ca)

- To fix this issue, I changed the permissions of /var/run/zabbix, and disabled SELinux, as it might have been blocking the zabbix server from binding to certain resources. After restarting the server, the GUI reports that the server is running. 

- The device I was trying to monitor, windows server, didn't have access to a web browser. My workaround was using PowerShell to download the agent.

![image](https://github.com/RigPig/SYS-265/assets/90580134/7c50195b-50e4-4095-8608-5fc583471fec)







