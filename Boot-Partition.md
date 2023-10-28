The boot partition compromises of the kernel and the dtb (Device Tree Blob).

The kernel is based on the MSM8916 mainline with the .config borrowed from the OpenStick linux kernel. [https://github.com/OpenStick/linux]

The DTB is extracted from the android extracted boot.img using extract-dtb [https://github.com/PabloCastellano/extract-dtb].

## DTB Extraction Process
This example process is for the UFI1962/boot.bin

```
extract-dtb -o . boot.bin 
```

Use device-tree-compiler (on apt) to get the DTS files (Device Tree Source)

```
dtc 01_dtbdump_Qualcomm_Technologies,_Inc._MSM_8916_MTP.dtb > 01.dts
dtc 02_dtbdump_Qualcomm_Technologies,_Inc._MSM_8916_512MB_MTP.dtb > 02.dts
diff 01.dts 02.dts
```
