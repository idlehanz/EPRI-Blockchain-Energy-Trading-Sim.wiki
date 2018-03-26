//All Pis
-raspian on pi
-inet 192.168.0.11
-402minerpi = host
-402rasppass = password
-change keyboard settings
-install node.js https://www.w3schools.com/nodejs/nodejs_raspberrypi.asp.0.11
-install truffle http://truffleframework.com/
-install vim https://www.youtube.com/watch?v=zF9EcpYb1KE

//Miner Pi 
-install geth
    go to https://geth.ethereum.org/downloads/
    find newest version for ARMv7
    Back to your RPi, retrieve the bundle and extract the archive:
    pi$ wget https://gethstore.blob.core.windows.net/builds/geth-linux-arm7-(current version).tar.gz
    pi$ tar zxvf geth-linux-arm7-(current version).tar.gz 
    Copy the Geth application to the /usr/local/bin folder:
    pi$ cd geth-linux-arm7-(current verion)
    pi$ sudo cp geth /usr/local/bin