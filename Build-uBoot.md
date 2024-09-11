## Setting Up Docker

- Install Docker:

    `sudo apt install docker.io`

- Clone kernel repo:

```
git clone https://github.com/MiyooCFW/uboot.git
```

## build uBoot using docker with MiyooCFW Toolchain:
```
cd uboot
docker run --volume ./:/src/ -it miyoocfw/toolchain-shared-uclibc:latest
cd /src
make miyoo_defconfig
make
```

## install uboot on SD card
```
dd if=./u-boot-sunxi-with-spl.bin of=/dev/mmcblk0 bs=1024 seek=8
```