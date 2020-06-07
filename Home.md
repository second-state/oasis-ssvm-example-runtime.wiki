### How to run example-runtime `make test-e2e`

Use second-state/example-runtime (official will build fail because Cargo.lock outdated).

```bash
> git clone --single-branch --branch migrate-deoxysii-rust git@github.com:second-state/example-runtime.git
```

Folder struct
```bash
./
└── example-runtime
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

```bash
(docker) cd /code/example-runtime && make download-artifacts
```

Run `test-e2e`
```bash
(docker) cd /code/example-runtime && make test-e2e
```
