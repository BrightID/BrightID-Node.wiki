# Development guide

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

