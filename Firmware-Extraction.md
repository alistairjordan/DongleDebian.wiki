The firmware appears to held within the device modem.bin and system.bin partitions.

```
mkdir firmware-extract
cp UFI1962/modem.bin firmware-extract/
cp UFI1962/system.bin firmware-extract/
cd firmware-extract
mkdir modem
mkdir system
sudo mount modem.bin modem
sudo mount system.bin system
# Copy to create device firmware directory
cp modem/image/* ../DongleDebian/devices/UFI1962/firmware/
cp -r system/etc/firmware/* ../DongleDebian/devices/UFI1962/firmware/
```