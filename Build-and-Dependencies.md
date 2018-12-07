## Get the source code

Clone the repository by:

```shell
git clone https://github.com/metahashorg/crypt_example_c
```

## Dependencies:

```
boost 1.67
rapidjson
```

## Create docker file:

This doc will show you how to build container from Dockerfile. Docker will setup all depencies within container, download precompiled libraries and binaries.
```shell
mkdir /tmp/mhp
cd /tmp/mhp
```
Then copy and paste contents of paste below to Dockerfile, save it
```shell
FROM ubuntu:16.04
MAINTAINER metahash
EXPOSE 9999 9999
WORKDIR /opt/mhservice
RUN apt update
RUN apt install -y software-properties-common wget
RUN wget https://raw.githubusercontent.com/metahashorg/crypt_example_c/master/pre_compiled/settings.json
RUN wget https://raw.githubusercontent.com/metahashorg/crypt_example_c/master/pre_compiled/startup.sh
RUN wget -P /usr/lib/ https://raw.githubusercontent.com/metahashorg/crypt_example_c/master/pre_compiled/libcrypto.so.1.1
RUN wget -P /usr/lib/ https://raw.githubusercontent.com/metahashorg/crypt_example_c/master/pre_compiled/libssl.so.1.1
RUN wget https://raw.githubusercontent.com/metahashorg/crypt_example_c/master/pre_compiled/metahash_proxy_service
RUN chmod a+x startup.sh /usr/lib/libcrypto.so.1.1 /usr/lib/libssl.so.1.1 metahash_proxy_service
RUN add-apt-repository -y ppa:ubuntu-toolchain-r/test
RUN apt update
RUN apt -y install gcc-8 g++-8
RUN update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 60 --slave /usr/bin/g++ g++ /usr/bin/g++-8
ENTRYPOINT "/opt/mhservice/startup.sh"
```
Then RUN:
```shell
sudo run docker build -t mh_proxy . --no-cache
docker run -it -p 9999:9999 -d -v ~/wallet:/opt/mhservice/wallet mh_proxy
```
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

For more information about the MHC client, available methods and capabilities, see [https://github.com/metahashorg/crypt_example_c/wiki/Usage](https://github.com/metahashorg/crypt_example_c/wiki/Usage)
