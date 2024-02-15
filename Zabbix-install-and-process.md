## Zabbix is an open-source monitoring software tool designed to monitor and track the performance and availability of IT resources. I will be configuring a zabbix server to monitor the server VM itself, and two other VMs
### Installing the Zabbix Server:
Install Zabbix repository
# rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm
# yum clean all
Install Zabbix server, frontend, and agent
# yum install Zabbix-server-mysql zabbix-agent
Install Zabbix frontend (Enable Red Hat Software Collections)
# yum install centos-release-scl
Edit file /etc/yum.repos.d/zabbix.repo and enable zabbix-frontend repository
![image](https://github.com/RigPig/SYS-265/assets/90580134/5d8ea7db-81c2-4413-8f7c-4e582a80e1dd)


