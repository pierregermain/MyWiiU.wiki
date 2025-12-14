Welcome to the MyWiiU wiki!

# Install Aroma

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
  2. Ruta final debe ser: sd:/install/title/<super-hash>/ (o usb:/install/0005000010101A00/)
  3. Ejecuta WUP Installer GX2 desde el Homebrew Launcher
  4. Selecciona el juego e instala
```

## Opcion B) Para ejecutarlo desde la SD sin instalar

TODO: INVESTIGARLO MAS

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
