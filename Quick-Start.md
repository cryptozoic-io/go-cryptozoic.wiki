### Download and run
* Up to now, we have already released a verion for linux, you can download it by clicking this link : [gvc-stable-0.2.1](https://github.com/cryptozoic-io/support/blob/master/downloads/gvc/gvc-stable-0.2.1.tar?raw=true).
* Before you running the gvc, please install the latest distribution of Go if you don't have it already.
* Now,you can launch the gvc by using this command 

`./gvc`

or attach it by using

`./gvc attach`

If you want to open the rpc service,you can also use the commands what the ethereum support.
For example:

`nohup ./gvc  --rpc  --ws --rpcapi "db,eth,net,personal,web3,txpool"  --rpccorsdomain "*" --wsorigins="*" &`

Graceful exit:if your want to stop it,please use the following command in order to close it safely.

`killall -q --signal SIGINT gvc`

#### Addtional:

account is default forbidden in rpc api. if you want to use accout api.read the options

ACCOUNT OPTIONS:
>
  --unlock value           Comma separated list of accounts to unlock
>
  --password value         Password file to use for non-interactive password 
> 
  --signer value           External signer (url or path to ipc file)
>
  --allow-insecure-unlock  Allow insecure account unlocking when account-related 

For example:
you can use the account api by add the option "--allow-insecure-unlock".like this:
`nohup ./gvc  --rpc  --ws --rpcapi "db,eth,net,personal,web3,txpool"  --rpccorsdomain "*" --wsorigins="*" --allow-insecure-unlock &`


### Usage:
Beacause our project supports all the features what the ethereum supports ,you  can use all the  features just like using ethereum, excepting for the following two points:
* The feature of mining  is Not Support in the version of 0.2.1 yet.
* Its anonymous characteristics,make we can’t find out the “From Address” in a transaction.
Once you use the api,such as eth_getTransactionByHash,  to find out the "From Address",you can just get “0x0000000000000000000000000000000000000000”.
* For the usage of jsonrpc,please refer to the following link:
https://github.com/ethereum/wiki/wiki/JSON-RPC#json-rpc-api


Good Luck.
