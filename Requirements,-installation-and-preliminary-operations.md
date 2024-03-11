- [Docker container](#docker-container)
- [Install libraries](#install-libraries)
- [Generate SSL Certificates](#generate-ssl-certificates)
- [Contracts deployment](#contracts-deployment)
- [Set environment](#set-environment)

### Docker container
There are two ways to run the system. The first one is to download the corresponding Docker Image for the Ethereum implementation stored at the [Docker Hub](https://hub.docker.com/repository/docker/apwbs/martsia/general) with the command `docker pull apwbs/martsia:martsia_ethereum`.

Otherwise, it is (strongly) recommended to install Docker and create a new image running Ubuntu 18.04 and then start one
or more containers from that image. To do this, firstly use the DockerFile running `docker build -t image_name PATH_TO_THE_DOCKERFILE/DockerFiles/`
to create a docker image. Then run `docker run -it -v PATH_TO_CAKE_FOLDER/CAKE-Ethereum/:/CAKE-Ethereum image_name`
to create a container starting from the image created in the previous step. To run the first instance of a container run
`docker start container_name`, then run `docker attach container_name`. To run other independent instances of the same container run
`docker exec -it container_name bin/bash`. Running other instances (from the second on) of the same container with 
`docker start` and `docker attach` will not make them independent. Every command in one instance will be applied also in the
other instances. Using `docker exec` you can open as many independent containers as you like.

### Install libraries
The following libraries must be installed inside the container: python3.6, [charm](https://github.com/JHUISI/charm), 
[rsa](https://pypi.org/project/rsa/), [web3](https://web3py.readthedocs.io/en/stable/quickstart.html) (python-version), 
[python-decouple](https://pypi.org/project/python-decouple/), [truffle](https://trufflesuite.com/docs/truffle/how-to/install/),
[nodejs and npm](https://nodejs.dev/en/) (recommended node version 16.19.0, npm version 8.19.3), 
sqlite3 (`python3 -m pip install sqlite3`), ipfs (for local node) run:
1. `python3.6 -m pip install ipfshttpclient`
2. `wget https://dist.ipfs.io/go-ipfs/v0.7.0/go-ipfs_v0.7.0_linux-amd64.tar.gz`
3. `tar -xvzf go-ipfs_v0.7.0_linux-amd64.tar.gz`
4. `cd go-ipfs`
5. `sudo bash install.sh`
6. `ipfs init`
7. `ipfs daemon` (in another terminal window).

If the installation of 'charm' fails, try running these commands: 
1. `sudo apt-get install libgmp3-dev libssl-dev`
2. `wget https://crypto.stanford.edu/pbc/files/pbc-0.5.14.tar.gz`
3. `tar xvf pbc-0.5.14.tar.gz`
4. `cd pbc-0.5.14`
5. (`sudo apt-get install flex bison` may be necessary, depending on what you already have on your system)
6. `./configure`
7. `make`
8. `sudo make install`
9. `pip install sovrin`

If the installation fails again, try these commands too:
1. `sudo apt-get git`
2. `sudo apt-get install m4`
3. `git clone https://github.com/JHUISI/charm.git`
4. `cd charm`
5. `sudo ./configure.sh`
6. `sudo make`
7. `sudo make install`
8. `sudo ldconfig`
9. `sudo -H pip install sovrin`

In order to check if 'charm' is successfully installed, try run `python3` (inside the container) and then `import charm`. 
If there are no errors displayed, the package is correctly installed.


### Contracts deployment

The first thing to do is to deploy the smart contract on the blockchain. 
To do that, create a [Metamask](https://metamask.io/) wallet and fund an account with some Eth in the Mumbai (Polygon) testnet 
with one of these: [Mumbai faucet1](https://faucet.polygon.technology/) [Mumbai faucet2](https://mumbaifaucet.com/). Then obtain an API key for the Mumbai testnet on [Alchemy](https://www.alchemy.com/).

Enter the 'blockchain' folder and create a '.env' file. Put two constants in there:
1. 'MNEMONIC'=the secret words of the Metamask wallet
2. 'PROJECT_ID'=the project ID obtained from Infura

After doing this, open a terminal and run `truffle init`. Copy the folders 'contracts' and 'migrations' from the repo
and also the 'truffle-config.js' file. Modify line 93 with the right API Key and then run `truffle migrate --network mumbai` and wait for the deployment of the 
contract on chain.

### Set environment
After deploying the contract create a file named `.env` in the folder '\CAKE-Ethereum'.
Open the file with an editor and compile it saving the blockchain address of the smart contract deployed in the previous step like in the example:   
```python
SMART_CONTRACT_CAKE_ETH="0x00000000219ab540356cBB839Cbe05303d7705Fa"
```

After that, using Metamask or another provider, generate the necessary Ethereum addresses and save their public and private keys in the file. Pay attention to the formatting, the constants associated with the process actors will be in the form 'PRIVATEKEY_NAME' and 'ADDRESS_NAME'.

At the end of this phase the file .env should contain these entries

```python

SMART_CONTRACT_CAKE_ETH="0x00000000219ab540356cBB839Cbe05303d7705Fa"

PRIVATEKEY_MANUFACTURER="d468027850adf72a50cacf1275991383c75d6631c33f9ea045cb86ad91f587fa"
ADDRESS_MANUFACTURER="0x189B9cBd4AfF470aF2C0152f365FC1823d857965"
PRIVATEKEY_SUPPLIER1="04e9e8efc95ba51d5ab4dd6b4baf160d1dfb8993209718d879c994b8759c148f"
ADDRESS_SUPPLIER1="0x0a4c79cE84202b03e95B7a692E5D728d83C44c76"
PRIVATEKEY_SUPPLIER2="978b95db486406a7ebb6c6d14aa49eae3eff9ee6f67a1c76090847e5077e2cc2"
ADDRESS_SUPPLIER2="0x2B6eD29A95753C3Ad948348e3e7b1A251080Ffb9"
PRIVATEKEY_CERTIFIER="b52dcaf6c9d81debe964d4e2f0e8d35348b5a990dd8f9ec5c39f4ddb014ce218"
ADDRESS_CERTIFIER="0x868daB0b8E21EC0a48b726A1ccf25826c78C6d7F"
```

At the end of this operation it will be necessary to give each address some ETH through the faucet used previously or with the help of transactions.