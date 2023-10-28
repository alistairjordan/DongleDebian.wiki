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

```
6c6
< 	model = "Qualcomm Technologies, Inc. MSM 8916 MTP";
---
> 	model = "Qualcomm Technologies, Inc. MSM 8916 512MB MTP";
10c10
< 	qcom,board-id = <0x08 0x00>;
---
> 	qcom,board-id = <0x08 0x100>;
65,72d64
< 		secure_region@0 {
< 			linux,reserve-contiguous-region;
< 			reg = <0x00 0x00 0x00 0x6d00000>;
< 			label = "secure_mem";
< 			linux,phandle = <0x111>;
< 			phandle = <0x111>;
< 		};
< 
76c68
< 			reg = <0x00 0x00 0x00 0x1200000>;
---
> 			reg = <0x00 0x00 0x00 0x600000>;
86,87c78,79
< 			linux,phandle = <0x112>;
< 			phandle = <0x112>;
---
> 			linux,phandle = <0x111>;
> 			phandle = <0x111>;
5200c5192
< 					status = "disabled";
---
> 					status = "okay";
7468,7475d7459
< 			qcom,ion-heap@8 {
< 				compatible = "qcom,msm-ion-reserve";
< 				reg = <0x08>;
< 				qcom,heap-align = <0x1000>;
< 				linux,contiguous-region = <0x111>;
< 				qcom,ion-heap-type = "SECURE_DMA";
< 			};
< 
7486c7470
< 				linux,contiguous-region = <0x112>;
---
> 				linux,contiguous-region = <0x111>;
```

At a guess here I'm stabbing at ```qcom,board-id = <0x08 0x100>;``` being the configured board. 