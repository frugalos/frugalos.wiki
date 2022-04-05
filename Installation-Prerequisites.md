# Rust

```bash
rustup install stable
rustup default stable
rustup install nightly
cargo +nightly install racer
rustup component add rust-src
rustup component add clippy-preview
rustup component add rustfmt-preview
```


# Docker tools

## Linux

Install docker and docker-compose.

## macOS

See https://docs.docker.com/docker-for-mac/install/.


# Other tools

## macOS

`tmux` is required for debug. `jq` and `jo` are required for integration tests.


```bash
brew install vagrant
brew install autoconf automake libtool
brew install tmux jq jo
cargo install hb
```