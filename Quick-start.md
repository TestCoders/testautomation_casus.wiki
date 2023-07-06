# Setup

1. clone this github project:
`git clone git@github.com:TestCoders/testautomation_casus.git`

2. Check you have docker running
`docker --version`
example output:
Docker version 24.0.2, build cb74dfcd85

3. Check you have docker compose
`docker compose version`
example output: 
Docker Compose version v2.18.1

4. cd to the root of the workshop folder
example:
`cd ~/projects/testautomation_casus`
NOTE: for windows this path would be different! For example: C:\Users\TestCoder\PROJECTROOT

5. run the docker-compose command:
`docker compose up -d`

(or `docker compose -f docker-compose.arm64.yml up`: in case you're host machine is running on arm (like apple silicon chips) instead of intel or amd.)

The -d flag is optional for daemon mode so you don't get the output, omit if you want to see what is happening.
NOTE: in windows these commands can not be chained so you have to run docker-compose build and after docker-compose up -d

6. You can find the swagger documentation at:
- proxy -> localhost:8080/swagger
- users -> localhost:4242/swagger
- movies -> localhost:4243/swagger

7. Most endpoints in the proxy need a Bearer token please check the wiki documentation here:
[proxy api](https://github.com/TestCoders/testautomation_casus/wiki/3.-Proxyapi)
 for more info