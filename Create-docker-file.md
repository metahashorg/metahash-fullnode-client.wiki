## Create docker file

This doc will show you how to build container from Dockerfile. Docker will setup all depencies within container, download precompiled libraries and binaries.

### Step 1. Preparation
```shell
mkdir /tmp/mhp
cd /tmp/mhp
```
### Step2. Dockerfile
Then clone the repository by: 
```shell
git clone https://github.com/metahashorg/crypt_example_c
```
See Dockerfile:
```
https://github.com/metahashorg/crypt_example_c/blob/master/pre_compiled/Dockerfile
```
### Step3. Build
```shell
sudo run docker build -t mh_proxy . --no-cache
```
### Step4. Network
To configure network use ```https://github.com/metahashorg/crypt_example_c/blob/master/pre_compiled/start_docker_mhp.sh```
as follows: 
```shell
./start_docker_mhp.sh docker_image_name network
```
Note: default is net-dev.
 
### Step5. Run docker
```shell
sudo docker run -it -p 9999:9999 -d -v ~/wallet:/opt/mhservice/wallet mh_proxy
```
### Step6. Example of using the MHC client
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
Generated keys can be found in the folder: `~/wallet/`

For more information about the MHC client, available methods and capabilities, see [https://github.com/metahashorg/crypt_example_c/wiki/Usage](https://github.com/metahashorg/crypt_example_c/wiki/Usage)
