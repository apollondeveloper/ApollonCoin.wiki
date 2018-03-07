# Masternode setup
When your wallet is started and synchronized, open the console window by navigating to Help -> Debug Window -> “Console” Tab:
![Console Tab](http://apolloncoin.io/images/win_console_tab.png)

Enter the following command into the Textbox at the bottom of this window:
```
getaccountaddress 0
```
This is the deposit address for your initial masternode funds.
  
You need to send exactly 25 000 XAP to the address that was printed by the last command.
  
**ATTENTION:** when sending the required amount, be careful that the transaction fees are not substracted from the amount sent.  
  
After sending the funds to your new masternode wallet, the amount will show up in your wallet dashboard. The masternode cannot be started until the transaction has 16 confirmations. You can check the confirmation count in the “Transactions” view:
![Transaction confirmations](http://apolloncoin.io/images/win_confirmed_mntx.png)

In the meantime, open the debug console again and type in the following command:
```
masternode genkey
```

This is your masternode private key.
Now edit the Apollon.conf file in your Roaming AppData Folder with a text editor of your choice:
> %APPDATA%\Apollon\Apollon.conf

The file should be empty at this point. Enter the following lines:
> rpcuser=<choose_freely>  
> rpcpassword=<choose_freely>  
> allowip=127.0.0.1  
> listen=1  
> staking=0  
> port=12117  
> masternode=1  
> masternodeaddr=<your_ip_address>:12117  
> masternodeprivkey=<masternode_private_key>  

Save and close the file and restart your wallet.

Open the Debug Console again and type in the following Command:
```
masternode start
```

The console output should look like this:
![Successful Masternode start](http://apolloncoin.io/images/win_mn_start.png)

Congratulations! Your new Apollon masternode is now up and running. You can check it opening the Masternodes view of your wallet:
![Active Masternode start](http://apolloncoin.io/images/win_mn_active.png)
