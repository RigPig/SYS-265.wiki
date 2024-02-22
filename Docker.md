### Setting up new VM, docker01
- using netplan to configure IP

![image](https://github.com/RigPig/SYS-265/assets/90580134/df0d2346-b786-42c3-b9e1-8056419d0c0d)

-Set hostname through cloud.cfg, manually, and hosts file

cloud.cfg file - false -> true
![image](https://github.com/RigPig/SYS-265/assets/90580134/c2d7dc32-2dcb-4ecc-91c7-1999e0ac63f5)

`sudo hostnamectl set-hostname docker01-kevin`

-edit /etc/hosts to add new hostname 

![image](https://github.com/RigPig/SYS-265/assets/90580134/75e9e605-2e78-44c9-91f3-0492f33688dd)
***
### Problem: Docker can not find domain
- after installing the necessary packages, docker can not find my domain
- Docker can not ping any device in my domain by hostname, but other devices can ping it by hostname
- NSlookup of ad01-kevin reveals a foreign ip of 127.0.0.53
- here I found out about the service 'systemd-resolve'. It is  responsible for DNS resolution on linux distros.
- I tried to edit 'resolv.conf' in /etc, but, according to an answer I found [online](https://stackoverflow.com/questions/19432026/how-do-i-edit-resolv-conf) 
"Your system uses resolvconf, so the resolv.conf file is replaced by a symbolic link to /etc/resolvconf/run/resolv.conf and resolvconf dynamically generated the file"

- Now here I got even more confused because my system did not have either of these directory paths and files this poster talked about, but what he said generally made sense. 

- I found [another post](https://askubuntu.com/questions/1012641/dns-set-to-systemds-127-0-0-53-how-to-change-permanently) where someone mentions installing a package that modifies the way in which /etc/resolv.conf is built, and editing /etc/resolvconf/resolv.conf.d/tail with the line 'nameserver 10.0.5.5 (my ad server)', this line will be added to the end of /run/resolvconf/resolv.conf at boot, and /etc/resolv.con will now be a symbolic link to this file from said package I installed.

- After whatever that fix was, I can ping my AD server by hostname and docker01 is the first linux device in my windows domain 😄 

![image](https://github.com/RigPig/SYS-265/assets/90580134/eeb34c29-50e9-4d50-a690-98e3864487db)

- Someone said this fix I implemented was correlated to "trying to cure a migraine with a guillotine" 👿 
***
### Docker commands
Check Docker version:

Command: `docker version`
Purpose: Verifies the installed Docker version.
Check Docker Compose version:

Command: `docker-compose --version`
Purpose: Confirms the installed Docker Compose version.
Add user to Docker group:

Command: `sudo usermod -aG docker USERNAME`
Purpose: Grants the specified user access to Docker commands without requiring sudo.
Test if Docker is working:

Command: `docker run hello-world`
Purpose: Executes a simple test container to ensure Docker functionality.
Run the latest version of a package:

Command: `docker run --rm PACKAGE:latest`
Purpose: Launches the latest version of a package container with automatic removal upon exit.
Run a specific container:

Command: `docker run NAME`
Purpose: Starts a container with the specified name.


