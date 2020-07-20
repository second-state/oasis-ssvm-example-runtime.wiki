- 這裡會用 fork 過的 oasis-runtime & oasis-parity
- docker image 是用 [secondstate/oasis-ssvm](https://hub.docker.com/repository/docker/secondstate/oasis-ssvm)

```
git clone https://github.com/oasisprotocol/oasis-core.git --branch v20.7
git clone https://github.com/second-state/oasis-runtime.git --branch dm4/local-parity
git clone https://github.com/second-state/oasis-parity.git --branch dm4/ssvm-poc

docker pull secondstate/oasis-ssvm
docker run -it --rm \
  --name oasis2 \
  --security-opt apparmor:unconfined \
  --security-opt seccomp=unconfined \
  -e OASIS_UNSAFE_SKIP_AVR_VERIFY=1 \
  -e OASIS_UNSAFE_SKIP_KM_POLICY=1 \
  -v $(pwd):/root/code \
  -w /root/code \
  secondstate/oasis-ssvm \
  bash

# 接下來都在 docker 裡面操作
cd ~/code/oasis-runtime
rustup target add x86_64-fortanix-unknown-sgx
make -C ../oasis-core
make symlink-artifacts OASIS_CORE_SRC_PATH=../oasis-core
make
make run-gateway
```