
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

