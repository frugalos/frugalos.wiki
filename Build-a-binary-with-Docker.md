Run in the project root:

```console
$ docker build -t frugalos-build --build-arg git_ref=GIT_BRANCH_NAME docker/frugalos-build
```

Then,

```console
$ docker run --name=frugalos-build --rm frugalos-build cat /frugalos/target/release/frugalos > /tmp/frugalos
```