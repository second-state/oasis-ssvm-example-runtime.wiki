# Web3
How to use web3.js as the [demo in oasis-runtime](https://github.com/oasislabs/oasis-runtime#running-the-web3-gateway)

1. Install Nodejs and Web3
2. Into Nodejs REPL
3. Command
```javascript
Web3 = require("web3");
web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));
web3.eth.getBalance('0x1cca28600d7491365520b31b466f88647b9839ec').then(console.log)
```
Should give a result like
```bash
Promise { <pending> }
> 100000000000000000000
```