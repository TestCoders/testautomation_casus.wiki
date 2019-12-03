# Setup

1. clone this github project:
`git clone git@github.com:TestCoders/testautomation_casus.git`

2. Check you have docker running
`docker --version`
example output:
Docker version 18.09.0, build 4d60db4

3. Check you have docker-compose
`docker-compose --version`
example output:
docker-compose version 1.23.2, build 1110ad0

4. cd to the root of the workshop folder
example:
`cd ~/projects/testautomation_casus`
NOTE: for windows this path would be different! For example: C:\Users\TestCoder\PROJECTROOT

5. run the docker-compose command:
`docker-compose build && docker-compose up -d`
The -d flag is optional for daemon mode so you don't get the output, omit if you want to see what is happening.
NOTE: in windows these commands can not be chained so you have to run docker-compose build and after docker-compose up -d

6. You can find the swagger documentation at:
- proxy -> localhost:8080/swagger
- users -> localhost:4242/swagger
- movies -> localhost:4243/swagger

7. Most endpoints in the proxy need a Bearer token please check the wiki documentation here:
[proxy api](https://github.com/TestCoders/testautomation_casus/wiki/3.-Proxyapi)
 for more info