### How to run example-runtime `make test-e2e`

Use second-state/example-runtime (official will build fail because Cargo.lock outdated) and
build oasis-core from source (optional).

```bash
> git clone --single-branch --branch migrate-deoxysii-rust git@github.com:second-state/example-runtime.git
> git clone https://github.com/oasisprotocol/oasis-core.git
```

Folder struct
```bash
./
├── example-runtime
└── oasis-core
```

Inside official build environment
> command come from oasis-core/Makefile target `docker-shell`

```bash
> docker run -t -i \
  --name oasis-core \
  --security-opt apparmor:unconfined \
  --security-opt seccomp=unconfined \
  -v $(pwd):/code \
  -w /code \
  oasisprotocol/oasis-core-dev:master \
  bash
```

We need prepare the `oasis-core-tools` before run example-runtime

- option 1

Use github release artifact directly.
```bash
(docker) cd /code/example-runtime && make download-artifacts
```
- option 2

Build from source
```bash
(docker) curl -sfL https://install.goreleaser.com/github.com/goreleaser/goreleaser.sh | sh
(docker) export PATH=`pwd`/'bin':$PATH
(docker) cd /code/oasis-core && make release
(docker) ln /code/oasis-core -s /code/example-runtime/.oasis-core
```

Run `test-e2e`
```bash
(docker) cd /code/example-runtime && make test-e2e
```
