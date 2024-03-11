- [Docker container](#docker-container)
- [Install libraries](#install-libraries)
- [Generate SSL Certificates](#generate-ssl-certificates)
- [Contracts deployment](#contracts-deployment)
- [Set environment](#set-environment)

### Docker container
All these steps are for Linux (Ubuntu) operating system. If you use another OS and have some issues, please do not hesitate to contact `edoardo.marangone@uniroma1.it` for help. 

The easiest and fastest way to run the system starts with the installation of Docker. Run `curl -fsSL https://get.docker.com -o get-docker.sh` and then `sudo sh get-docker.sh`. Then, 
run `sudo chmod 666 /var/run/docker.sock`.
Then, download the corresponding Docker Image for the Ethereum implementation stored 
at [Docker Hub](https://hub.docker.com/repository/docker/apwbs/cake/general) with the command `docker pull apwbs/cake:cake_ethereum`. Finally, run `git clone https://github.com/apwbs/CAKE-Ethereum/` to clone this repository locally.

After that, start one or more containers from that image. To do this, run `docker images` and copy the 'image id' of the cake_ethereum image created at the previous step. Then, 
run `docker run -it --name cake_ethereum_container -v PATH_TO_REPO_FOLDER/CAKE-Ethereum/:/CAKE-Ethereum image_id` 
to create a container starting from that image. To run the first instance of a container, once created, run `docker start cake_ethereum_container`, then run 
`docker attach cake_ethereum_container`. To run other independent instances of the same container run `docker exec -it cake_ethereum_container bash`. 
Running other instances (from the second on) of the same container with `docker start` and `docker attach` will not make them independent. 
Every command in one instance will be applied also in the other instances. Using `docker exec` you can open as many independent containers as you like.

### Generate SSL Certificates
This step consists in generating the SSL certificates necessary for the communication between the different components of the system. 
In the `architecture` folder, create a new directory named `Keys` , open a container with `docker start` or with `docker exec`, navigate to that folder and run the following command:
```python
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout server.key -out server.crt
```

Fill in the requested data on the terminal, keep note of the data entered because it is necessary in the following steps.

Then, run the following command 
```python
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout client.key -out client.crt
```

and fill in the required data like before. Again keep note of the data entered because it is necessary in the following steps.

### Contracts deployment
Then, the smart contracts have to be deployed on the blockchain. 
To do that, create a [Metamask](https://metamask.io/) wallet (tip: if Metamask opens in a small panel on the right hand side of the browser,
click on the three dots in line on the top-right side of the windows and select `expand view`). Then, activate the `Show test networks` button in the `Select a network` 
menu you get when clicking on the name of the network (at first the default is `Ethereum Mainnet`) in the top-left side of the Metamask page. 
You have to add Mumbai testnet. To do this, obtain an API key for the selected testnet from 
[Alchemy](https://www.alchemy.com/) or from another API_KEY provider. (Tip: use Alchemy for Mumbai)

Then, click on the name of the selected network in the same top-left menu. Click on `add network` and then
on `add a network manually`. 

For Mumbai testnet fill in with these data: 
1. Network Name: Mumbai Testnet
2. New RPC URL: https://polygon-mumbai.g.alchemy.com/v2/your-api-key
3. Chain ID: 80001
4. Currency Symbol: MATIC
5. Block Explorer URL: https://mumbai.polygonscan.com/

Then, fund an account with this faucet: [Mumbai faucet](https://mumbaifaucet.com/)

After this, open a container, enter the 'blockchain' folder and create an '.env' file. Put two constants in there:
1. 'MNEMONIC'=the secret words of the Metamask wallet
2. 'PROJECT_ID'=the project ID obtained from the API providers

Then, run `truffle init`. Copy the folders 'contracts' and 'migrations' from the repo and also the 'truffle-config.js' file. 
Then run `truffle migrate --network mumbai` and wait for the deployment of the contract on chain.
It may be necessary to run `npm install dotenv` and `npm i @truffle/hdwallet-provider@1.4.0`.


### Contracts deployment

The first thing to do is to deploy the smart contract on the blockchain. 
To do that, create a [Metamask](https://metamask.io/) wallet and fund an account with some Eth in the Mumbai (Polygon) testnet 
with one of these: [Mumbai faucet1](https://mumbaifaucet.com/), [Mumbai faucet2](https://faucet.polygon.technology/) . Then obtain an API key for the Mumbai testnet on [Alchemy](https://www.alchemy.com/).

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