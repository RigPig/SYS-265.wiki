### Setting up new VM, docker01
- using netplan to configure IP

![image](https://github.com/RigPig/SYS-265/assets/90580134/df0d2346-b786-42c3-b9e1-8056419d0c0d)

-Set hostname through cloud.cfg, manually, and hosts file

cloud.cfg file - false -> true
![image](https://github.com/RigPig/SYS-265/assets/90580134/c2d7dc32-2dcb-4ecc-91c7-1999e0ac63f5)

`sudo hostnamectl set-hostname docker01-kevin`

-edit /etc/hosts to add new hostname 
![image](https://github.com/RigPig/SYS-265/assets/90580134/75e9e605-2e78-44c9-91f3-0492f33688dd)
