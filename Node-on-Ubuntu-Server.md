# Welcome to dirty Wiki!



**#### Update your Ubuntu machine.**

`sudo apt-get update`

`sudo apt-get upgrade`



**### Install the required dependencies.**

`sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev libboost-all-dev libboost-program-options-dev`

`sudo apt-get install libminiupnpc-dev libzmq3-dev libprotobuf-dev protobuf-compiler unzip software-properties-common`



**### Install Berkeley DB.**

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`



**### Download the daemon and Dirtydeeds tools**

`wget "http://95.179.233.165/downloads/dirtydeeds-daemon-linux.tar.gz" -O dirtydeeds-daemon-linux.tar.gz`

`wget "http://95.179.233.165/downloads/dirtydeeds-qt-linux.tar.gz" -O dirtydeeds-qt-linux.tar.gz`



**### Extract the tar files.**

`tar -xzvf dirtydeeds-daemon-linux.tar.gz`

`tar -xzvf dirtydeeds-qt-linux.tar.gz`



**### Install the daemon and tools.**

`sudo mv dirtydeedsd dirtydeeds-cli dirtydeeds-tx /usr/bin/`


**### Create the config file.**

`mkdir $HOME/.dirtydeeds`

`nano $HOME/.dirtydeeds/dirtydeeds.conf`



**### Paste the following lines in dirtydeeds.conf.**

`rpcuser=rpc_dirtydeeds`

`rpcpassword=7ed711d21cc8ba4f7898df4`

`rpcallowip=127.0.0.1`

`listen=1`

`server=1`

`txindex=1`

`daemon=1`



**### Start your node with the following command.**

`examplecoind`