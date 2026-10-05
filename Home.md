Welcome to the MyWiiU wiki!

# Install Aroma

https://wiiu.hacks.guide/

# Install Homebrew Appstore

 - What you will see: https://hb-app.store/wiiu
 - What you need to install: https://github.com/fortheusers/hb-appstore/releases/

Steps:
1. Install the appstore
2. With the appstore install [WUP Installer GX2](https://hb-app.store/wiiu/wup_installer_gx2_wuhb)

# 1. Creating WUP from WUX

## Common Key


USA common key (cambia la primera X por D)
```
echo -n "X7B00402659BA2ABD2CB0DB27FA2B656" | xxd -r -p > common.key 
```

Otros paises (Cambia primera X por 3) (Cambia primera Z por A)

```
echo -n "X6262B5F49C69164E3BE2BB87C9922A7" | xxd -r -p > common.key
echo -n "Z851D78AB8F0A6FE1E93CFCEAF99Z179" | xxd -r -p > common.key
```

## Instalarlo en la Wii U Internal memory (O USB) desde SD

### Generar WUD

Get 16 bytes (not 32 bytes) `game.key`

En tu computadora (linux):

```
java -jar JWUDTool.jar -in game.wux -decompress
```

### Generar carpetas:


En tu computadora (linux):

```
java -jar JWUDTool.jar -in game.wud -out extracted -extract all
```

### Meter al SD

```
Copia la carpeta completa extracted/title/<super-hash>/ a tu SD/USB
  2. Ruta final debe ser: sd:/install/<super-hash>/ (o usb:/install/0005000010101A00/)(lego undercover)
  3. Ejecuta WUP Installer GX2 desde el Homebrew Launcher
  4. Selecciona el juego e instala
```

# 2. Ejecutar programas de Wii desde Wii U

0. En la SD de la WII U:
 - -> En `SD:/wiiu/environments/aroma/modules/setup/` meter [01_sigpatches.rpx](https://github.com/marco-calautti/SigpatchesModuleWiiU/releases/download/1.2/01_sigpatches.rpx) del proyecto https://github.com/marco-calautti/SigpatchesModuleWiiU/releases
1. Copiar a windows el wbfs
2. Con https://github.com/piratesephiroth/TeconmoonWiiVCInjector en windows convertir el wbfs a algo que entienda la Wii U
- -> Para common key usa el que ya tienes
- -> El otro key es Rythm Heaven Fever USA 04eaXef7657422e61606fa7fX7dXd73d (Cambia X por c)
3. Meter al SD en `/install/` la carpeta generada *(formato NFS)* del paso anterior
- -> Tener signature patches enabled (es el paso 0)

``` 
Si el paso 0 no te ha ayudado ... 
try the [plugin Sigpatches](https://github.com/V10lator/SigPlugin/releases) 
(should be inside the plugins folder).
```
4. Ejecutar WUP Installer GX2

5. Disfrutar


# 3. Ejecutar programas de GC desde Wii U

Casi idem Wii. 
1. Tomar formato nkit.iso.
2. Usar Tecnomoon. Ademas Click Nintendont SD Card Menu > download latest Nintendont > Generate Config File. 

Mandos por USB. 

# 4. Install Retroarch y usarlo desde vWii

1. Install Tiramisu
https://wiiu.hacks.guide/aroma/finalizing-setup.html#booting-tiramisu-optional
(Install all files that are missing)
2. Open Homebrew: With the App Store install Retroarch
3. Open Retroarch. Should work. Close Retroarch. BACKUP SD card.

 - 3.1. Settings > Scale Factor > 1.33
 - 3.2. Settings > Input > Menu Controls > Menu Swap OK and Cancel Buttons: OFF
 - 3.2. Settings > Input > Hotkeys > Slow-Motion (Toggle)
 - 3.2. Settings > Core > Update Settings > Backup Cores when updating
 - 3.3. Backup Core > (El core que vayas a usar e.g. Nestopia)
 - 3.4. Load Core: e.g. Nestopia
 - 3.5. Scan the nes directorio
 - 3.6. Run nes game e.g. Zelda

 - TODO: Import saves

---- OLD INFO: -----

5. Open Retroarch: Download from the UI some sample games
3. In Retroarch: Enable Core needed. 
4. In Retroarch: From Settings: Update Database, Assets and other settings.
4. Close Retroarch
5. Open Retroarch
5. Test the sample games
6. Roms can go inside SD:/roms/platform/game.extension 

## Howto use contollers in retroarch

Use Bloopair : Install from Hombebrew / App Store.

## Scumm vm in retroarch

NO RECOMIENDO SCUMM EN WII U. MEJOR usar el Ordenador.

1. bajarse el core
2. luego Online Updater → Core System Files: Bajarse ScummVM.zip
3. https://docs.libretro.com/library/scummvm/
4. cada juego necesita un fichero id.scummvm donde id viene de https://www.scummvm.org/compatibility/



# 5. Use pretendo

```
Update Aroma: Open the Aroma Updater icon on the Wii U Menu, press A to check for updates, then press R to go to Page 2. 
Install Inkay: Use the D-Pad to highlight Inkay, press A to select it, then press + to begin installation and A to confirm.  Restart your console when prompted.
```

# 6. Installing Wii Homebrews 

Follow:
https://wii.hacks.guide/vwii-homebrew-channel

# 7. Install Priiloader

https://wii.hacks.guide/priiloader

# 8. Loading Wii Games from vWii

https://wii.hacks.guide/wii-loaders

Some notes:
 - First https://wii.hacks.guide/cios?tab=vwii-(wii-u)
 - Use NUSGet from Mac.
 - Game in SD CARD.
 - For installing games use in linux TinyWiiBackupManager.
 - To execute games use USB Loaded GX in Aroma > Homebrew App

# Advanced / Misc

## Use partitions

**DON'T USE PARTITIONS**

https://gbatemp.net/threads/usb-partition-use-partitioned-usb-hdds-with-the-wii-u.656209/

## No Scaling Pixels  

There is actually an easy to use Aroma plugin for Wii U called EVwii which fixes the scaling issue Jon mentioned. So you can play on the Wii U with the crisp pixels as well as the 1080p/HDMI support if your Wii U is modded. I can’t personally see any imperfections in the image myself with the mod. https://hb-app.store/wiiu/evWii

# Hidden Settings

https://neogaf.com/threads/guys-please-take-two-minutes-to-disable-sleep-spindown-on-your-wii-us-external-hdd.1029967/
