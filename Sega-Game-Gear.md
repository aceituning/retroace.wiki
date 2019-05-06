***
![gamegear](https://cloud.githubusercontent.com/assets/10035308/12191611/0512b71e-b594-11e5-9d4e-47ed58354ef4.png)
***
_The Sega Game Gear was an 8 bit handheld gaming console released in 1990_

***

| Emulator | Rom Folder | Extension | BIOS |  Controller Config |
| :---: | :---: | :---: | :---: | :---: |
| [lr-genesis-plus-gx](https://github.com/libretro/Genesis-Plus-GX) | gamegear  | .7z .bin .gg .sms .zip | bios.gg (optional)| /opt/retropie/configs/gamegear/retroarch.cfg |

## Emulators: [Osmose](https://github.com/RetroPie/osmose-rpi), [lr-genesis-plus-gx](https://github.com/libretro/Genesis-Plus-GX)
The Osmose is tedious to configure controllers with. The lr-genesis-plus-gx will be the most convenient choice as it utilises RetroArch configurations.
## ROMS
Acceptable File Extensions: **.7z .bin .gg .sms .zip**

Place your Game Gear ROMs in
```
/home/pi/RetroPie/roms/gamegear
```
## BIOS

The file optional is **bios.gg**

Place your bios.gg BIOS file in
```
/home/pi/RetroPie/BIOS
```
## Controls

### lr-genesis-plus-gx

lr-genesis-plus-gx utilises Retroarch configurations

Add custom retroarch controls to the retroarch.cfg file in
```shell
/opt/retropie/configs/gamegear/retroarch.cfg
```
For more information on custom RetroArch controls see: [RetroArch Configuration](RetroArch-Configuration)

![segagamegeardiagram](https://cloud.githubusercontent.com/assets/10035308/8245009/b4c87e72-15e5-11e5-8ee5-691daa4d1dd5.png)