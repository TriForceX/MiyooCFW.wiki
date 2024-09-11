## Build kernel using docker with MiyooCFW Toolchain:
```
git clone https://github.com/MiyooCFW/kernel.git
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