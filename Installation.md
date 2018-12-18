# MHC client installation (from docker container) 

This article provides information on how to install MHC client from docker container on Ubuntu 16.04. All the commands given in this article are executed on the example of a root user.  

## Step 1. Preparation 

First, copy docker container to any folder, so you get the path to the container file, e.g.:
```
/home/Docker/mhp.tgz
```
Update the package database: 
```
sudo apt-get update
```
## Step 2. Docker installation 

If docker has been already installed, you can skip Step 2. 

In order to install docker run the following commands: 
```
sudo apt-get update
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'
sudo apt-get update
sudo apt-get install -y docker-engine
```
After that you should have docker installed, daemon running, and the process should run with startup the operating system. 

For a full set of instructions, check out docker documentation for installation here: [https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

## Step 3. Loading Docker container with the MHC client to your Docker 

Load MHC client into the Docker installed: 
```
sudo gunzip -c /home/Docker/mhp.tgz |sudo docker load
8823818c4748: Loading layer [==================================================>]	119MB/119MB
19d043c86cbc: Loading layer 
…
```
where `/home/Docker/mhp.tgz` is a path to the docker container file containing MHC client (see Step 1).

See the list of images to make sure that the loading has been completed successfully: 
```
# sudo docker images
REPOSITORY           	TAG             	IMAGE ID        	CREATED         	SIZE
mhp                     1               	a7190661627d    	11 days ago     	737MB
hello-world          	latest          	4ab4c602aa5e    	2 months ago    	1.84kB
```
Docker container is on the list and it is available for use. 

## Step 4. Setting up and running the MHC client  

Configure MHC client on localhost and port 9999:
```
# sudo docker run -it -p 9999:9999 -d -v ~/wallet:/opt/mhservice/wallet mhp:1
032392a30a930e29a0619716fd3d437e1bd95fd0e58467501a1769d4f16b2742
```
where **mhp:1** (mhp - REPOSITORY docker images) and (1 - TAG docker images)

Run MHC client
```
# sudo docker run mhp
```
## Step 5. Example of using the MHC client 

Please work in a new terminal.
Once the installation is completed, MHC client is ready to be used, for example, for generating an address: 
```
# curl -s -X POST --data '{"id":1,"version":"1.0.0","method":"generate"}' 0.0.0.0:9999
{
  "jsonrpc":"2.0",
  "id":1,
  "result":  
  {
    "address":"0x007699ec87ccec9d1aea7eb34d0bb9513c0bc19f6d35e638f2",
    "pub_key":"30563010...d8e2375bc812d91f60d0847e58b74358ce82fd8410148bab907f61d4e8b507bf6bc75bb74359a3",
    "prv_key":"3074020101042...e2375bc812d91f60d084...7e58b74358ce82fd8410148bab907f61d4e8b507bf6bc75bb74359a3"
  }
}
```
Generated keys can be found in the folder configured on Step 4: `~/wallet/`

For more information about the MHC client, available methods and capabilities, see [https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage)

