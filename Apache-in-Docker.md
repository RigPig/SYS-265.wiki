### 1. Install docker and docker compose
I have already configured both in a previous [session](https://github.com/RigPig/SYS-265/wiki/Docker)
### Directory and Dockerfile
I have docker-compose installed in /usr/local/bin, here I will make another directory called 'apacheDocker' for its specific docker file, docker compose file, and any resources (html, xml, etc) the containerized web server will access. 
### Create dockerfile
![image](https://github.com/RigPig/SYS-265/assets/90580134/41bc7a07-c44b-4fa3-b494-1ff90c1eb39d)

`From httpd:latest` is calling the official apache image from docker hub 
With the copy command, I am attempting to copy a modified httpd.conf file that includes changes for SSL/TLS encryption to the location of the httpd.conf file in the docker container. I have been troubleshooting for sometime, but I can not get whats inside the container to connect with what is outside, so HTTPS is not working as I want it to. 
### Docker compose file
'docker-compose.yml' in the same directory, specifying what ports I can access the server on and what version of docker compose I am using.
![image](https://github.com/RigPig/SYS-265/assets/90580134/ca175428-d7dd-4ec5-91f5-dd5c5a1302d5)
### Create web content to access
I made a subdirectory called 'html' where I am putting content files the server will access
![image](https://github.com/RigPig/SYS-265/assets/90580134/00df755f-c056-4c37-b7a3-f1cb8cb568c0)
I put a simple index.html file in the directory for the sake of browsing.
### Run the docker container, browse
![image](https://github.com/RigPig/SYS-265/assets/90580134/4c7dcde8-4ebb-4e00-a17d-0dc484047192)
![image](https://github.com/RigPig/SYS-265/assets/90580134/075852b4-64d1-48da-b50c-cd4bbf47624d)

