Welcome to the MyWiiU wiki!

# Install Aroma

# Install Homebrew Appstore

https://github.com/fortheusers/hb-appstore/releases/

--> Install WUP Installer

# Creating WUP from WUX

common key (cambia la X por D)
```
echo -n "X7B00402659BA2ABX2CB0XB27FA2B656" | xxd -r -p > common.key 
```

Otras (Cambia Y por F) (Cambia Z por A)

```
echo -n "36262B5Y49C69164E3BE2BB87C9922A7" | xxd -r -p > common.key
echo -n "Z851D78ZB8F0A6FE1E93CFCEAF99Z179" | xxd -r -p > common.key
```

```
java -jar JWUDTool.jar -in "game.wux" -decompress //WUX
```

TODO: Ir probando esto https://gbatemp.net/threads/jwudtool-a-java-wiiu-disc-image-tool.453078/ ... hay que ir generando las carpetas.

# TODO FTP

# TODO INSTALL WUP