- `index.js`

```
const Web3 = require('web3');
const HDWalletProvider = require('truffle-hdwallet-provider');
// 0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58
const MNEMONIC = 'range drive remove bleak mule satisfy mandate east lion minimum unfold ready';
const URL = 'http://localhost:8545';
const provider = new HDWalletProvider(MNEMONIC, URL);

const web3 = new Web3(provider);
web3.eth.net.isListening()
  .then(() => console.log('Web3 is connected.'))
  .catch(e => console.log('Something went wrong.'));

let accounts = [];
web3.eth.getAccounts()
  .then((r) => {
    accounts = r;
    console.log(`accounts: ${JSON.stringify(accounts)}`);
    return web3.eth.getBalance(accounts[0]);
  })
  .then((balance) => {
    console.log(`web3.eth.getBalance(${accounts[0]}) = ${balance}`);
    let tx = {
      from: accounts[0],
      to: '0x0000000000000000000000000000000000000001',
      value: 1,
    };
    return web3.eth.sendTransaction(tx);
  })
  .then((receipt) => {
    console.log(`web3.eth.sendTransaction(...) = ${JSON.stringify(receipt, null, 2)}`);
    return web3.eth.getBalance(accounts[0]);
  })
  .then((balance) => {
    console.log(`web3.eth.getBalance(${accounts[0]}) = ${balance}`);
  })
  .catch((err) => {
    console.log(`Error:`);
    console.log(err);
  });
```

- Command

```
$ oasis chain
$ npm install web3 truffle-hdwallet-provider
$ node index.js
accounts: ["0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58"]
web3.eth.getBalance(0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58) = 100000000000000000000
Web3 is connected.
web3.eth.sendTransaction(...) = {
  "blockHash": "0xc89efdaa54c0f20c7adf612882df0950f5a951637e0307cdcb4c672f298b8bc6",
  "blockNumber": 1,
  "contractAddress": null,
  "cumulativeGasUsed": 5100,
  "gasUsed": 5100,
  "logs": [],
  "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "root": null,
  "status": true,
  "transactionHash": "0xc93f37cbdcde888c59478b47ecbc8e22dfb8da83f5d31c1218878825a62ad388",
  "transactionIndex": 0
}
web3.eth.getBalance(0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58) = 99999994899999999999
```