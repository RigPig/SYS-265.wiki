### Simple Network Management Protocol 
and a functional network monitoring system are the things I am going to learn about and study today. On my firewall device, web server device, and active directory device, I am going to install SNMP services, as well as configure a new device that will act as my network monitoring system.

1. Configuring fw01's SNMP service 
- On my workstation I logged into my pfSense firewall, SNMP is in the services section 
- I enabled the SNMP daemon, which will allow for an interface for monitoring and managing. I also specified SNMP to use my LAN address for communication. 
![image](https://github.com/RigPig/SYS-265/assets/90580134/ec5d3cea-e9a3-4d0b-97ab-0f34000bffdb)
2. Configuring my network monitoring device, nmon01 
![image](https://github.com/RigPig/SYS-265/assets/90580134/1d0094cb-ad43-4653-bed9-ba0df1de5924)
>  It is a CentOS VM, I am going to remind myself the setup process for repetitions sake
*  Give it the correct network adapter, my LAN
* Assign IP, DNS
* Join it to my administrative domain
* change the hostname
* Add a sudo user
* Disable root SSH
All of these steps have been completed with ease, I added nmon01 to my DNS server
3. Install SNMPD (a SNMP Server) on web01
`sudo yum install net-snmp-utils net-snmp`
>  I am creating a new snmpd.conf file to suit the purposes I am going for
![image](https://github.com/RigPig/SYS-265/assets/90580134/e550daeb-d7f3-4b73-baa7-04d3e7788b7e)

* enable and start the snmpd service

* check the status of the snmpd service and debug any errors
* allow port 161/udp or the snmp service through the firewall permanently
![image](https://github.com/RigPig/SYS-265/assets/90580134/233056d5-c5e6-4bbb-b232-69586b53cbd5)

* From nmon01, query web01



