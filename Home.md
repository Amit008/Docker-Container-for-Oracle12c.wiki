Welcome to the Oracle-12C-Docker-Containers wiki!

Oracle-12C-Docker-Container

-----I'm Documenting Docker Containers for Learning purpose not for Production Use------- 
-----Oracle 12C is property of Oracle and I'm not bundling or sharing Oracle 12c with this 

To build and run this Container Required Oracle 12c to be downloaded from Oracle website

Useful links:
Oracle12 Links: 1.Download Oracle 12c Installers [64bit]
http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html 
2.Documentation for Oracle 12c
http://docs.oracle.com/database/121/index.htm
Docker Links:
3.How to start with Docker:
https://docs.docker.com/docker-for-mac/ 
https://www.docker.com/ 
4.Documentation: 
https://docs.docker.com/ 

Instruction to Build & Run Container 
Here I'm expecting your familiar with Docker and know how to configure it, I'm only mentioning here how to Build the Image and prepare container from Newly created Docker Image.
----Build Oracle 12c Docker Image---- 
Before started building Docker Image you have to setup python http server to host your Installers [refer the URL in Dockerfile]
1.Download Dockerfile from Repository 
2.create Directory and copy Dockerfile in it 
3. open the shell and go to the directory and execute this command: 
docker build -t oracle12c:stable . 
wait for this command to finish and it should finished successfully.

Run Docker 12c Container:
Most of time when I used my playground I have to switch off the container when work was done but I also want to preserve the state if I want to work again with same DB so I created option to Build DB once and can be used many times.

container comes with two option:
1.CreateDBOnly
2.StartDBOnly

These two flag need to be configured while running New Container
1. if there is not exisiting Oracle DB we need to create DB first you can change the existing CreateDB.sql to change Database as per your need. 
2. State of Oracle12c database is stored on docker volumes locally on host Mac so before starting docker container with CreateDBonly we need to create couple of directories. 

3.To Start again the existing Oracle12c database using StartDBonly, make sure you have directories which was created during CreateDB.


  

