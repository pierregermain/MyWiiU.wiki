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

1. Pillar el wbfs
2. Con https://github.com/piratesephiroth/TeconmoonWiiVCInjector en windows convertir
-> Para common key usa el que ya tienes
-> El otro key es Rythm Heaven Fever USA 04eaXef7657422e61606fa7fX7dXd73d (Cambia X por c)
3. Meter al SD en `/install/` la carpeta generada
-> Tener signature patches enabled ??? [o;;; rebboot app]]]

_>If you tried the [module Sigpatches](https://github.com/marco-calautti/SigpatchesModuleWiiU/releases) (should be inside the modules folder), try the [plugin Sigpatches](https://github.com/V10lator/SigPlugin/releases) (should be inside the plugins folder) and vice versa.

```
Did you remember, to put the sig-patches into SD://wiiu/environments/aroma/modules/setup, too? Because I forgot to do so in Tiramisu (you need to put them in bot .../aroma/... and .../tiramisu/... if you want to use them in both cwfs).

I just tested NUSspli downloads just fine in Aroma (almost a bit scary, that it's _that_ easy).

Edit: Oops, sorry, didn't see that V10lator already answered that.
```

```
En la SD debe existir algo como:

SD:/wiiu/environments/aroma/plugins/
 └── sigpatches.rpx
```


4. Ejecutar WUP Installer GX2
5. Disfrutar

3. Ejecutar / crear en enlace par pa wii u


```
[Inject the wbfs into the Wii U Menu](https://gbatemp.net/threads/release-wiivc-injector-script-gc-wii-homebrew-support.483577/). This causes the wbfs file to become an icon on the Wii U Menu; this makes the file size slightly larger. It will behave like a Wii U game; it can only be stored on the Wii U's internal memory or an external drive that has been formatted by the Wii U, thus, it can only be read by the Wii U. [Your Wii U needs to be modded.](https://wiiu.hacks.guide/)
```
