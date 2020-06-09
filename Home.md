### How to run oasis-ssvm-runtime `make test-e2e`

Use second-state/oasis-ssvm-runtime (official example-runtime will build fail because Cargo.lock outdated).

```bash
> git clone --single-branch --branch migrate-deoxysii-rust git@github.com:second-state/oasis-ssvm-runtime.git
```

Folder struct
```bash
./
└── oasis-ssvm-runtime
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

We need prepare the `oasis-core-tools` before run oasis-ssvm-runtime

```bash
(docker) cd /code/oasis-ssvm-runtime && make download-artifacts
```

Build osaia-ssvm-runtime

```bash
(docker) cd /code/oasis-ssvm-runtime && make
```

Run `test-e2e`
```bash
(docker) cd /code/oasis-ssvm-runtime && make test-e2e
```
