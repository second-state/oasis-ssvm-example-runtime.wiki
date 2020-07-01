# Build Oasis & Run Gateway

```bash
git clone https://github.com/oasisprotocol/oasis-core.git --branch v20.7
git clone https://github.com/oasislabs/oasis-runtime.git

docker run -it --rm \
  --name oasis \
  --security-opt apparmor:unconfined \
  --security-opt seccomp=unconfined \
  -v $(pwd):/root/code \
  -w /root/code \
  -p 8545:8545 \
  -p 8546:8546 \
  -e OASIS_UNSAFE_SKIP_AVR_VERIFY=1 \
  -e OASIS_UNSAFE_SKIP_KM_POLICY=1 \
  oasisprotocol/oasis-core-dev:master \
  bash

cd ~/code/oasis-runtime
rustup target add x86_64-fortanix-unknown-sgx
make -C ../oasis-core
make symlink-artifacts OASIS_CORE_SRC_PATH=../oasis-core
make
make run-gateway
```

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