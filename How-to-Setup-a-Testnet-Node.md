The following instructions covers the setup of a producer in Ubuntu 14.04 LTS (64-bit). The instructions are specific for the Test 5 release, but should be easily ported to other releases.

You can get latest version with chain id, genesis, and github tag here https://github.com/indieprotocol/indie-core/releases

Note: Nodes might gone down as everyone is testing.

## Installation of dependencies
Extracted from instructions here: https://github.com/indieprotocol/indie-core/wiki/building-on-ubuntu, but limited only for producer / cli build.

If you already have done your installation move to next step

    sudo apt-get update

Installation of development tools

    sudo apt-get install gcc-4.9 g++-4.9 cmake make libbz2-dev libdb++-dev libdb-dev libssl-dev openssl libreadline-dev autoconf libtool git

If you cannot install gcc-4.9, you will need to add this repository before hand and try again.

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test

### Installation of BOOST

    BOOST_ROOT=$HOME/opt/boost_1_57_0
    sudo apt-get update
    sudo apt-get install autotools-dev build-essential g++ libbz2-dev libicu-dev python-dev
    wget -c 'http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.tar.bz2/download' -O boost_1_57_0.tar.bz2
    [ $( sha256sum boost_1_57_0.tar.bz2 | cut -d ' ' -f 1 ) == "910c8c022a33ccec7f088bd65d4f14b466588dda94ba2124e78b8c57db264967" ] || ( echo 'Corrupt download' ; exit 1 )
    tar xjf boost_1_57_0.tar.bz2
    cd boost_1_57_0/
    ./bootstrap.sh "--prefix=$BOOST_ROOT"
    ./b2 install

### Git  checkout and build
Ensure your boost path is correct

    BOOST_ROOT=$HOME/opt/boost_1_57_0

Check out and build

    cd ~
    git clone https://github.com/indieprotocol/indie-core.git
    cd graphene

**Check out test 5 (specific to this chain) / or don't do anything to get latest**

    git checkout test5

Update submodules and build make file
 
    git submodule update --init --recursive
    cmake -DBOOST_ROOT="$BOOST_ROOT" -DCMAKE_BUILD_TYPE=Debug .
    make 


## Setup producer / import balances

_Navigate to the producer directory_

    cd ~/graphene/programs/network_node

_Download genesis_ 
**Path specific for Test 5**

     wget https://github.com/indieprotocol/indie-core/releases/download/test5/oct-02-testnet-genesis.json.zip
     unzip oct-02-testnet-genesis.json.zip

_Start a new terminal screen_

     screen

_Run the producer node_
**Current nodes for test 5 (replace for other tests)**

    ./network_node --rpc-endpoint "127.0.0.1:8090"  --genesis-json oct-02-testnet-genesis.json -d test_net_5 -s  "104.236.51.238:2001"

Note: 
-d parameter is for the directory you want the producer data to be stored
-s is the node you want to connect

If you have problems, you might need to put the whole path for the genesis

    ./network_node --rpc-endpoint "127.0.0.1:8090"  --genesis-json ~/graphene/programs/network_node/oct-02-testnet-genesis.json -d test_net_5 -s "104.236.51.238:2001" 

_Detach from screen_

     Ctrl A Ctrl D

_Extract your wif keys for user and balances_

[How-to-Become-an-Active-Producer](https://github.com/indieprotocol/indie-core/wiki/How%20to%20Become%20an%20Active%20Producer)

_Navigate to cli_wallet_

    cd ~/graphene/programs/cli_wallet

_Run cli_  
**Current chain id for test 5**

     ./cli_wallet -w test_wallet  --chain-id c746b258deb5e476601488d8dbb98cf6dcacc2dec857fda58514907257d461c3

Note:
-w is your directory wallet

_Setup producer node_ 

[How-to-Become-an-Active-Producer](https://github.com/indieprotocol/indie-core/wiki/How%20to%20Become%20an%20Active%20Producer)


Remember to copy your keys, producer id
Note you need to wait for a maintenance period to be voted in

_Exit_

_Go back to your producer screen_

  screen -r 

_Exit your producer node_

    ctrl c

_Restart with parameters to start block producing (block producing needs your producer id and private keys)_ **Current nodes for test 5 (replace for other tests)**

    ./network_node --rpc-endpoint "127.0.0.1:8090"  --genesis-json oct-02-testnet-genesis.json -d test_net_5 -s  "104.236.51.238:2001"  --producer-id '"1.6.5156"' --private-key '["GPH6JhL..your.signing.key..bc5mWyCvERV3coy","5K..your.secret..a"]'

_See your producer producing blocks and 
you can Ctrl A Ctrl D to detach from screen._

## Tips

If you end up in a fork, or your blockchain gets corrupted it takes a long time to replay blockchain.

>When I am synced, I shutdown with C-c (it should shutdown in a clean way) and I copy the blockchain folder as       backup (if it shutdown without errors).
>Everytime my blockchain is corrupted, I remove the blockchain folder and I copy with the backup one and restart    the producer.
>Finally I backup the blockchain folder every day.
