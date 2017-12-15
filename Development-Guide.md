# Development guide
The purpose of this guide is to help developers establish a brightside-node workflow.

## Docker install/setup:
### ArangoDB-Docker Image
To pull the official arangodb image from https://hub.docker.com/_/arangodb/ , execute
```sh
docker pull arangodb
```  
### Local Foxx Directory
Select a local directory as a bind mount for the foxx application directory. This directory must exist on your local filesystem. For example:
`FOXX_APPS=/home/docker/brightside/arangodb-apps`
### `docker run`
The following command will create a volume named "arangodb" to hold the DB files, so they persist even if the container is removed or updated. It creates a bind mount for the foxx application directory to the [local foxx directory](#local-foxx-directory), so you can work on the foxx apps outside of docker.
```sh
docker run -d -e ARANGO_NO_AUTH=1 -e ARANGO_STORAGE_ENGINE=rocksdb -p 8529:8529 -v arangodb:/var/lib/arangodb3 -v $FOXX_APPS:/var/lib/arangodb3-apps --name arango arangodb
```

## ArangoDB web interface
open http://localhost:8529 in your browser

### Foxx initial deployment
Go to "Services" / "Add Service" / "Upload" and upload the zip file from your local clone of https://github.com/Brightside-Social/brightside-node/tree/master/foxx

### Foxx app development
Under "Settings" in the Brightside App, turn on development mode using "Set Development."

In the [locally bound foxx directory](#local-foxx-directory), navigate to the `_db\_system\brightside\APP` sub-directory.  Make changes to the javascript files, including tests.  To run tests, go to "Settings" and click the beaker icon.  To test the API, go to "API".

#### Testing changes in development mode

It's helpful to have three tabs open:
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#logs
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#service/%2Fbrightside  open to the API tab for testing the API or the Settings tab for running tests
1. http://localhost:8529/_db/_system/_admin/aardvark/index.html#service/%2Fbrightside

Whenever you make a change, refresh the third tab so it will be picked up.  Then go to the second tab to test your change.  If something doesn't seem right, go to the first tab and check the log for errors.

### Pushing Foxx changes to Github
Under "Settings" in the Brightside App, click "download" to download a .zip file. Unzip it into your local clone of the https://github.com/Brightside-Social/brightside-node/tree/master/foxx directory, overwriting any files already there. Commit and push to Github.

## Examples to Play With
### Foxx Example Services
https://github.com/arangodb-foxx  
After accessing the web client, go to the services tab on the side panel.  
Click `Add Service`.  
In the examples tab there are pre-built services to install.  

### Graph Examples
After accessing the web client, go to the graphs tab on the side panel.  
Click `Add Graph`.  
In the examples tab there are a few interesting examples that generate collections for you.  

