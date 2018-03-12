# Linux VPS wallet build
This section describes the build process for the Apollon wallet on a typical Ubuntu 16.x system.

## Prerequisites
- up and running Ubuntu machine or VPS
- console access to said machine (e.g. putty on Windows)
- 25.000 XAP

## Updates and dependencies
Issue the following commands to update your package sources:

```
sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade -y
```

The following commands will install all required dependencies:
```
sudo apt-get install nano htop git software-properties-common build-essential libtool autotools-dev pkg-config libssl-dev libboost-all-dev libevent-dev libminiupnpc-dev libgmp3-dev autoconf automake -y 
```

Add the Bitcoin package repository:
```
sudo add-apt-repository ppa:bitcoin/bitcoin
```

Update sources and install the libdb dependencies:
```
sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev
```

## Building the wallet
Now we are ready to clone the Apollon sources.
```
git clone https://github.com/apollondeveloper/ApollonCoin
```

Navigate to the src directory and start compiling the wallet. This step
will take from a few minutes up to half an hour, based on your
hardware resources:
```
cd ApollonCoin/src
make -f makefile.unix USE_UPNP=-
```

**ATTENTION:** If you get the following error, „virtual memory exhausted: Cannot allocate memory“ your machine lacks physical memory. To resolve this, follow the steps in the [Resolving issues](https://github.com/apollondeveloper/ApollonCoin/wiki/Resolving-issues-(Linux)) chapter of this wiki, then reboot your Linux machine and reenter the previous commands.
