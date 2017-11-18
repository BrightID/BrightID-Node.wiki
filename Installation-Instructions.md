## Instructions for installing/configuring ArangoDB, Foxx and our Foxx Application.

https://docs.arangodb.com/3.2/Manual/Deployment/Single.html
https://docs.arangodb.com/3.2/Manual/Administration/Configuration/OperatingSystem.html
https://docs.arangodb.com/3.2/Manual/Administration/Configuration/

https://docs.arangodb.com/3.2/HTTP/Foxx/Management.html#install-new-service
https://docs.arangodb.com/3.2/HTTP/Foxx/Configuration.html#update-configuration-options

## Docker install/setup:
Official arangodb image: https://hub.docker.com/_/arangodb/  
`docker pull arangodb`  
`docker run -p 8529:8529 -e ARANGO_NO_AUTH=1 -d --name arangodb-instance arangodb`  
open http://localhost:8529 in your browser

## Foxx Example Services
https://github.com/arangodb-foxx  
After accessing the web client, go to the services tab on the side panel.  
Click `Add Service`.  
In the examples tab there are pre-built services to install.  

## Graph Examples
After accessing the web client, go to the graphs tab on the side panel.  
Click `Add Graph`.  
In the examples tab there are a few interesting examples that generate collections for you.  

