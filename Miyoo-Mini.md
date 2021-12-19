<div align="center">
<img src="https://user-images.githubusercontent.com/16083854/146627768-4fc5cb75-90d6-4b52-b490-50500cd72256.png" width="400">
</div>

<table align="center"><tr><th>
Support for Miyoo is planned, but is still a Work in progress. Be patient!
</th></tr></table>

## Specs
- Sigmastar SSD202D Dual Core Cortex-A7 1.2GHz [(Details)](https://github.com/linux-chenxing/linux-chenxing.org/blob/master/infinity2/SSD202D_pb_S_v01.pdf)
- 128MB DDR3 RAM
- 32GB TF Card storage (up to 128GB)
- 2.8 inch IPS screen 640x480
- Weight 110g
- 3.7V 1900mAh 5V/1A Battery
- USB-C Charge only

## Stock Firmware
- Miyoo Firmware Backup v1.1 [(Download)](https://drive.google.com/file/d/1ahCj1O5kQyEzvcs1xKO74J4UX4WK8uU0/view?usp=sharing)
- Miyoo Update v1.2 11-12-2021 [(Download)](https://drive.google.com/file/d/1DbrNMntWxS2FxSAVx165K59fpvrjJkRm/view?usp=sharing)

## Custom SD Package
- Pending...

## Developer resources
- Miyoo Mini SDK (Pending...)
- 2048 Demo APP (Pending...)
- SDLPal Demo APP (Pending...)
- GPIO Log ↓
```
/ # cat /sys/kernel/debug/gpio                                                  
gpiochip0: GPIOs 0-90, gpio:                                                    
 gpio-1   (                    |GPIO Key Up         ) in  hi                    
 gpio-5   (                    |GPIO Key Right      ) in  hi                    
 gpio-6   (                    |GPIO Key B          ) in  hi                    
 gpio-7   (                    |GPIO Key Y          ) in  hi                    
 gpio-8   (                    |GPIO Key A          ) in  hi                    
 gpio-9   (                    |GPIO Key X          ) in  hi                    
 gpio-10  (                    |GPIO Key START      ) in  hi                    
 gpio-11  (                    |GPIO Key SELECT     ) in  hi                    
 gpio-12  (                    |GPIO Key MENU       ) in  hi                    
 gpio-13  (                    |GPIO Key L          ) in  hi                    
 gpio-14  (                    |GPIO Key L2         ) in  hi                    
 gpio-47  (                    |GPIO Key R2         ) in  hi                    
 gpio-59  (                    |sysfs               ) in  hi                    
 gpio-69  (                    |GPIO Key Down       ) in  hi                    
 gpio-70  (                    |GPIO Key Left       ) in  hi                    
 gpio-72  (                    |                    ) out lo                    
 gpio-86  (                    |GPIO Key POWER      ) in  lo                    
 gpio-90  (                    |GPIO Key R          ) in  hi                    
/ #
```