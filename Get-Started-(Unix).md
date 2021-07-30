### 1) Installation

You will need appropriate libraries to run TradeLayer on Unix, please see [doc/build-unix.md](../tree/master/doc/build-unix.md).
You will need to install git & pkg-config:

```bash
sudo apt-get install git 
sudo apt-get install pkg-config
```

Clone the TradeLayer repository:

```bash
git clone https://github.com/BlockPo/BlockPo-to-Tradelayer.git
cd BlockPo-to-Tradelayer/
```

Then, run:

```bash
./autogen.sh
./configure
make
```

### 2) Configuration

TradeLayer utilizes the same configuration setup as Litecoin Core:
The default configuration directory defaults to ~/.litecoin/ directory.
The default configuration file defaults to litecoin.conf .
It's important to utilize the txindex=1 and server=1 options

A sample config shown below:

```
rpcthreads=64 #adjust based on your system resources/need
server=1
txindex=1
rpcuser=<unique username>
rpcpassword=<unique password>
rpcallowip=127.0.0.1
testnet=1  #if you want to play in testnet
```


### 3) Initial Launch

Start TradeLayer using ./litecoind (inside folder BlockPo-to-Tradelayer/src). The inital parse step for a first time run will take up severa hours, during this time your client will scan the blockchain for TradeLayer transactions. You can view the output of the parsing at any time by viewing the log located in your datadir, by default: ~/.litecoin/tradelayer.log (if you are using testnet: ~/.litecoin/testnet4/tradelayer.log).

If a message is returned asking you to reindex, pass the -reindex flag as startup option. The reindexing process can take serveral hours.

After this step completes, check that the installation went smoothly by issuing the following command:

```bash
/litecoin-cli tl_getinfo 
```

which should return some protocol information as well as some additional info related to the client.

### 4) Using rpc calls:

Finally you can make some calls to server. You can see all available calls using command: 

```bash
./litecoin-cli help.
```

### 5) Current feature set:

-Broadcasting of simple send (tx 0) , and send to owners (tx 3)

-Obtaining all balances (including smart property) for an address

-Obtaining all balances associated with a specific smart property

-Retrieving information about any TradeLayer transaction

-Retreiving detailed information about a smart property

-Retreiving detailed information about a trade channels

-Retreiving detailed information about a futures contracts

-Creating and broadcasting transactions based on raw TradeLayer transactions with tl_sendrawtx

-Creating any supported transaction type via RPC interface

-Meta-DEx features

-DEx features

-Creation of raw transactions with non-wallet inputs
