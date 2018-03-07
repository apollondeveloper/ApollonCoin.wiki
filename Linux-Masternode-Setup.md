# Linux Masternode setup
If you don't have a running wallet yet, please follow the steps at [Linux VPS wallet build](https://github.com/apollondeveloper/ApollonCoin/wiki/Linux-VPS-wallet-build) and [Running the wallet on Linux Ubuntu](https://github.com/apollondeveloper/ApollonCoin/wiki/Running-the-wallet-on-Linux-Ubuntu). You can continue with this guide when you have a running Apollon daemon on your VPS. Verify this by running
```
cd ApollonCoin/src
./Apollond getinfo
```
The output should contain information about your current installation (version, balance, blocks, etc.). 
Execute the **getinfo** command a few times until the **blocks** value stops increasing by much. At this point you successfully downloaded the blockchain for Apollon. 

## Generate the Masternode privatekey
Run the following command to create your masternode private key:
```
./Apollond masternode genkey
```
Save the generated private key because we will need it in a moment.

## Transfer the required funds
To start an Apollon Masternode, you need 25.000 XAP in your wallet. To get a wallet address, execute the following command:
```
./Apollond getaccountaddress masternodewallet
```

You need to send **exactly** 25 000 XAP to the address that was printed by
the last command.

**ATTENTION:** when sending the required amount, be careful that the transaction fees are not substracted from the amount sent.

After sending the funds to your new masternode wallet, check the available funds. This requires **16 confirmations** from the network:
```
./Apollond getreceivedbyaddress <your_masternode_address>
```
## Encrypt your wallet
It is recommended to encrypt your wallet. Do this by issuing the following command:
```
./Apollond encryptwallet <your_wallet_password>
```
The Apollon daemon will be stopped at this point. 

## Start your new Masternode
Before you start your node, add your masternode details to the Apollon.config file. You will need the generated private key from the genkey step at this point:
```
Nano /<path>/.Apollon/Apollon.conf
```

Add the following rows to the end of the file:
> listen=1  
> staking=0  
> port=12117  
> masternode=1  
> masternodeaddr=<your_ip_address>:12117  
> masternodeprivkey=<masternode_private_key>  

Now restart the Apollon daemon again:
```
./Apollond -daemon
```
To make sure you have the required funds with the required amount of confirmations, execute the following command:
```
./Apollond masternode outputs
```
The output should contain the transaction hash of your transfered funds.

You are now able to start your masternode by executing the following command:
```
./Apollond masternode start <your_wallet_password>
```
Congratulations! Your new Apollon Masternode is now up and running. You can check it by listing all Masternodes currently online. The list should contain the public IP-Address of your machine:
```
./Apollond masternode list
```