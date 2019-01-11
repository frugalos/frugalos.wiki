## Overview

You can setup a VM from `Vagrantfile.example` to develop frugalos. The created VM contains a stable Rust compiler and some required tools(for example `make`). You can easily build a frugalos binary which runs on Linux using this environment.


## Initial operation

Run:

```console
cp Vagrantfile.example Vagrantfile
```

Edit `Vagrantfile` if you want to customize your VM. Normally you don't have to edit `Vagrantfile`.


## Launch a new VM

Run:

```console
vagrant up
```