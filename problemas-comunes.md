
## ROMS Controles Jugador 2 no funcionan en emuladores MAME/FBA
Cuando las funciones del mando del jugador 2 no funcionen de manera correcta, debemos ir a la carpeta roms del correspondiente emulador y borrar los ficheros .cfg del directorio config.

## ROMS lentas en MAME
Editar `/opt/retropie/configs/all/retroarch.cfg` y poner

```
# Use threaded video driver
video_threaded = true

# Smoothens picture with bilinear filtering
video_smooth = false

# Audio driver backend.
audio_driver = alsathread

# Enable rewinding
rewind_enable = false
```
## Deshabilitar Rayo protección Rendimiento
Cuando aparece un rayo en la esquina superior derecha, la raspberry nos esta indicando que no recibe suficiente voltaje, por lo que entra en estado de "protección" disminuyendo el rendimiento. Esto provoca ralentizaciones en algunos juegos. Para deshabilitarlo, debemos hacer lo siguiente:

```
sudo nano /boot/config.txt
```

Al final del archivo editar:
```
avoid_warnings=1
```