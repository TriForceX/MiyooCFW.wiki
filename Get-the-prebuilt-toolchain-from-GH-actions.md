
## Download prebuilt toolchain from GH actions artifacts

### Precondition
You have to be logged on github

1. Go to https://github.com/MiyooCFW/buildroot/actions select the latest action
2. From the artifacts download SDKs

[![image](https://github.com/user-attachments/assets/88002eb8-cac3-499e-a7f1-624d2c816437)](https://github.com/user-attachments/assets/88002eb8-cac3-499e-a7f1-624d2c816437)

3. Once you downloaded, extract it
```
gzip -d arm-miyoo-linux-uclibcgnueabi_sdk-buildroot.tar.gz
tar xvf arm-miyoo-linux-uclibcgnueabi_sdk-buildroot.tar
mv arm-miyoo-linux-uclibcgnueabi_sdk-buildroot miyoo
sudo cp -a miyoo /opt/
/opt/miyoo/relocate-sdk.sh
```

Your SDK is ready to use
