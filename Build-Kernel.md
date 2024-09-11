## Setting Up Docker

- Install Docker:

    `sudo apt install docker.io`

- Clone kernel repo:

```
git clone https://github.com/MiyooCFW/kernel.git
```

## build kernel using docker with MiyooCFW Toolchain:
```
cd kernel
docker run --volume ./:/src/ -it miyoocfw/toolchain-shared-uclibc:latest
cd /src
make miyoo_defconfig
make
```