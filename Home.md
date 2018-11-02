Steps to Execute:

Here we have config server its pulling the git file and servering the content to client.

We need not to update client or server we just call a curl command /actuator/refresh. autometically the updated values fetched on the client

We have 3 applications and one config file in the Git.

1. Build a config service application 
https://github.com/pradeeprkotha/spring-microservice

2. Zull proxy
https://github.com/pradeeprkotha/proxy-gateway

3. Config client
https://github.com/pradeeprkotha/spring-config-client

Config file
https://github.com/pradeeprkotha/config-client


Client application is running on the 8989 port 

Zull API gateway running on the port number 9090


Curl command to refresh the client
curl localhost:8989/actuator/refresh -d {} -H "Content-Type: application/json"
