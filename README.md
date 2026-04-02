# MY OS

## Setup

docker build buildenv -t myos-buildenv

## Build

The Goat(Linux): sudo docker run --rm -it -v "$PWD":/root/env myos-buildenv

## Iso

make build-x86_64

## Emulate

qemu-system-x86_64 -cdrom dist/x86_64/kernel.iso

## Clean

rm -rf build/ dist/