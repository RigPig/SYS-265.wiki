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

From nmon01 I can query web01
![image](https://github.com/RigPig/SYS-265/assets/90580134/e987087a-4396-4e47-9c12-738ead2c10df)

4. Installing SNMP service on ad01, SNMP tools on mgmt01
- I installed both using windows server manager 
![image](https://github.com/RigPig/SYS-265/assets/90580134/ee11bac6-423b-4eb2-9c55-18a3cc2e1fe6)
![image](https://github.com/RigPig/SYS-265/assets/90580134/aec87891-d578-4fb8-8076-930a4c1892c2)

5. Enabling remote management on ad01
- I invoked a remote PowerShell session to ad01 to mgmt01:
![image](https://github.com/RigPig/SYS-265/assets/90580134/555b6158-e5e0-4c18-8ead-a4e3781ef291)
and enabled the remote event log management firewall rule
![image](https://github.com/RigPig/SYS-265/assets/90580134/0b157bc1-7ea1-4f3f-a333-4641cfff4a2d)

6. SNMP Service Security Properites on ad01
Now that I can manage ad01 from mgmt01, I adjusted the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01
![image](https://github.com/RigPig/SYS-265/assets/90580134/8c62b8aa-9507-4f8d-bf7c-f93e4daf97d2)






