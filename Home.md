Welcome to the MyWiiU wiki!

# Install Aroma

https://wiiu.hacks.guide/

# Install Homebrew Appstore

https://github.com/fortheusers/hb-appstore/releases/

--> Install WUP Installer

# Creating WUP from WUX

## Common Key
common key (cambia la X por D)
```
echo -n "X7B00402659BA2ABX2CB0XB27FA2B656" | xxd -r -p > common.key 
```

Otras (Cambia Y por F) (Cambia Z por A)

```
echo -n "36262B5Y49C69164E3BE2BB87C9922A7" | xxd -r -p > common.key
echo -n "Z851D78ZB8F0A6FE1E93CFCEAF99Z179" | xxd -r -p > common.key
```

## Opcion A) Para instalarlo en la Wii internal memory (O USB)

### Generar WUD
```
java -jar JWUDTool.jar -in game.wux -decompress
```

### Generar carpetas:
```
java -jar JWUDTool.jar -in game.wud -out extracted -extract all
```

### Meter al SD

```
Copia la carpeta completa extracted/title/<super-hash>/ a tu SD/USB
  2. Ruta final debe ser: sd:/install/<super-hash>/ (o usb:/install/0005000010101A00/)
  3. Ejecuta WUP Installer GX2 desde el Homebrew Launcher
  4. Selecciona el juego e instala
```

## Opcion B) Para ejecutarlo desde la SD sin instalar

**TODO: INVESTIGARLO MAS**

```
java -jar JWUDTool.jar -in game.wux -out extracted -decrypt
```

Ahora Copia las supbarpetas del extracted asi:
```
  # Estructura final en SD:
  SD:/wiiu/loads/title-game/
    ├── code/     (del juego base, luego sobrescrito con el update)
    ├── content/  (del juego base)
    └── meta/     (del juego base, luego sobrescrito con el update)
```

--> loadiine_gx2

---

# Ejecutar programas de Wii

0. En la SD de la WII U:
 - -> En `SD:/wiiu/environments/aroma/modules/setup/` meter [01_sigpatches.rpx](https://github.com/marco-calautti/SigpatchesModuleWiiU/releases/download/1.2/01_sigpatches.rpx) del proyecto https://github.com/marco-calautti/SigpatchesModuleWiiU/releases
 - -> Opcional: Bajarse la App `Reboot` del Homebrew Appstore.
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
