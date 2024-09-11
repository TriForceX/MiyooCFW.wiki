## Setting Up Docker

- Install Docker:

    `sudo apt install docker.io`

- Clone kernel repo:

```
git clone https://github.com/MiyooCFW/kernel.git
```

## Build kernel using docker with MiyooCFW Toolchain:
```
cd kernel
docker run --volume ./:/src/ -it miyoocfw/toolchain-shared-uclibc:latest
cd /src
make miyoo_defconfig
make
make dir-pkg
```

### Install kernel on SD card

- copy `arch/arm/boot/zImage` to `boot` partition on the SD card

### Install modules on SD card

- copy `tar-install/lib` directory to `rootfs` partition on the SD card