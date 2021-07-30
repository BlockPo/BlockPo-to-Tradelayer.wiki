One of the principal features that TradeLayer brings to Litecoin blockchain are the tokens. Tokens can represent economic instruments like stocks, options, bonds or maybe concert tickets,  almost every asset that you can imagine in the real or virtual world (do you know cryptokitties?). Tokens can be emitted by an issuer, the only responsible for the amounts created. Also can be sended, even traded. In this example we only going to create a new token.

On this example we are going to create tickets for Daft Punk Concert and send it to a custumer, the show manager's  is going to create 100000 tickets using the address: "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9", and then sent 1 of those to the customer's  address: "mmX6Rkdv1q274deRo1KCHiLztScHom4LKA" , with a transaction fee of 0.0006 LTC.

### 1) List unspent outputs

Firt of all, we need LTCs in the issuer's address.

List unspent outputs for n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9 .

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
  },
  {
    "txid": "06ceea989047a2f62352908134139e8bdf753eed5b31fe9356fc564ae8bfccc0",
    "vout": 0,
    "address": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
    "account": "",
    "scriptPubKey": "76a914f45798128869af153016cb8a11aa495d9bfbf08c88ac",
    "amount": 0.10000000,
    "confirmations": 9,
    "spendable": true,
    "solvable": true,
    "safe": true
  }
]


```

### 2) Creating Tokens (with an amount fixed)

Create the tickets using command tl_sendissuancefixed, saying it is a indivisible token (indivisible=1, divisible=2),the previous id equal 0 (zero for new tokens), category (Event), subcategory (Concert), the name of the concert, url, data, and amount of tickets to create and the KYC id (in this case it's zero).

```
./litecoin-cli tl_sendissuancefixed "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 1 0 "Event" "Concert" "Daft Punk 2019 Munich" "www.daftpunk.com" "first Show using BTG for payment and tickets" 100000 [0]

```
The output is:
```
5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853
```
### 3) Checking the TradeLayer transaction details:

Using the tx id is possible have more details about the transaction:

```
./litecoin-cli tl_gettransaction "5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853"
```
the output is:
```
{
  "txid": "5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853",
  "fee": "0.00006500",
  "sendingaddress": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
  "ismine": true,
  "version": 0,
  "type_int": 50,
  "type": "Create Property - Fixed",
  "propertytype": "indivisible",
  "category": "Event",
  "subcategory": "Concert",
  "propertyname": "Daft Punk 2019 Munich",
  "data": "first Show using BTG for payment and tickets",
  "url": "www.daftpunk.com",
  "amount": "100000",
  "confirmations": 0
}

```

### 4) Checking the list of properties

After confirmation of the transaction we can look for our property (with id=4):

```
./litecoin-cli "tl_listproperties"
```

the output is:

```
[
 {
    "propertyid": 1,
    "name": "ALL",
    "data": "",
    "url": "",
    "divisible": 1,
    "category": "N/A",
    "subcategory": "N/A",
    "kyc_ids allowed": "[0]"
  },
  {
    "propertyid": 2,
    "name": "sLTC",
    "data": "",
    "url": "",
    "divisible": 1,
    "category": "N/A",
    "subcategory": "N/A",
    "kyc_ids allowed": "[0]"
  },
  {
    "propertyid": 3,
    "name": "Vesting Tokens",
    "data": "Divisible Tokens",
    "url": "www.tradelayer.org",
    "divisible": 1,
    "category": "N/A",
    "subcategory": "N/A",
    "kyc_ids allowed": "[]"
  },

  {
    "propertyid": 4,
    "name": "Daft Punk 2019 Munich",
    "data": "first Show using BTG for payment and tickets",
    "url": "www.daftpunk.com",
    "divisible": 0
    "category": "Event",
    "subcategory": "Concert",
    "kyc_ids allowed": "[0]"
   
  }
]
```

### 5) Checking token balance in issuer's address.

After check the creation of the new property, we can see in the issuer's address 100000 tickets:

```
./litecoin-cli tl_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 4
```
the output is:

```
{
  "balance": "100000",
  "reserved": "0"
}

```
