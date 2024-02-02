### Me and my two group mates are going to use Zabbix to monitor the networks of our environments. This wiki page is to document my process of installing and using Zabbix.

1. Installing the Zabbix agent on wks01
The agent will allow me to manage the server on nmon01 from a browser on my windows machine. 

![image](https://github.com/RigPig/SYS-265/assets/90580134/a5c34eeb-b449-4656-a877-b50bb64646bf)

I set the server IP to that of nmon01s IP, since that is where I will be installing the zabbix server.  

2. Installing Zabbix server on nmon01

- I will run Zabbix under an apache web server. First I am going to install apache/httpd, which I have done many times.

Step 1. Install and configure PHP 7.2 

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



