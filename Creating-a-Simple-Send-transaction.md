When we want to send some tokens to other person, we need 3 things:

1) We need the client synchronized.
2) Have tokens in balance
3) Have some LTCs

In this example we are going to send 1 token  from address "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" (our address) to   "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" (receiver's address).



### 1) Synch

To see if we are synchronized, just use the command:

```
./litecoin-cli tl_getinfo
```
the output is going to be:

```
{
  "tradelayer_version_int": 20000000,
  "tradelayer_coreversion": "0.2.0",
  "litecoinversion": "0.16.3",
  "commitinfo": "",
  "block": 1904340,
  "blocktime": 1621755746,
  "blocktransactions": 0,
  "totaltransactions": 2752,
  "alerts": [
  ]
}

```
In this case we are using the LTC testnet. You can see here the "block" information. If you have some doubts about it, you can compare this with some LTC testnet explorer.

### 2) Balance available

If our address is "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" and we need to send tokens of the id = 3, we need to see if there's balance available using the command:
```
./litecoin-cli tl_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3

```
the output for this example is:
```
{
  "balance": "99999",
  "reserved": "0"
}

```
this means we have 99 999 tokens availables.


### 3) LTCs available

This is a very important point. We always need a little bit of LTCs in our address to make tradelayer transactions. See this listing the unspent outputs for n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9 .

```
./litecoin-cli "listunspent" 0 999999 '["n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9"]'
```
```
[
  {
    "txid": "dc905f17b42a258e7de9df41b88afaba6bf61aa364f73d9dde6d2539b5f565b9",
    "vout": 0,
    "address": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
    "account": "",
    "scriptPubKey": "76a914f45798128869af153016cb8a11aa495d9bfbf08c88ac",
    "amount": 0.99980500,
    "confirmations": 6,
    "spendable": true,
    "solvable": true,
    "safe": true
  }
]

```
this means we have 0.99980500 LTCs to use. On this transaction (in testnet) we are going to spent 0.0000514 LTCs approximately.


### 4) Sending Tokens

 To send 1 token from our address to another. We use the omni_send command:

```
./litecoin-cli tl_send "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" 1
```
the output is:

```
8da0c9fbd9ca2c46c171bae7e2fcd0f1f1e616e80336f9a2f9b1c06c4e68dc29
```
After this, you should see the transaction in some LTC testnet explorer.


### 5) Checking token balance in receiver's address.

Using tl_getbalance again with the receiver's address and the propertyId equal to 3.

```
./litecoin-cli tl_getbalance "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" 3
```
the output:

```
{
  "balance": "1",
  "reserved": "0"

```


### 6) Checking token balance in our address.

It contains 99998 tokens now:

```
./litecoin-cli tl_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3
```
the output is:

```
{
  "balance": "999998,
  "reserved": "0"
}


```
