**Background Music (BGM) permite añadir música de fondo mientras navegas en el menú de Emulationstation.**

El script avanzado de BGM permite añadir un overlay en la pantalla, permitiendo visualizar la canción que está sonando. 

## Instalación
Para la instalación de BGM con overlay es necesario seguir los siguientes pasos:
1.  Descargar el script automático en: https://github.com/madmodder123/retropie_music_overlay/blob/master/BGM_Install.sh
2.  Subir el fichero .sh a la Pi depositandolo en una ruta temporal.
3.  Hacer el fichero .sh ejecutable. Se realiza con el comando: 
```shell
sudo chmod +x BGM_Install.sh
```
4. Ejecutar el fichero de instalación, sin ser root: 
```shell
./BGM_Install.sh
```
5. Una vez instalado, debe configurarse para que arranque a la vez que Emulationstation de manera automática. Este paso se realiza abriendo con el editor el fichero rc.local de la siguiente manera:
```shell
sudo nano /etc/rc.local
```
Tras abrir el editor, se debe añadir la siguiente línea al final, por encima de exit 0: 
```shell
su pi -c 'python ~/BGM.py &'
```

## Configuración
Estas son las configuraciones que se pueden realizar una vez instalado el script:  
###CONFIG SECTION###

startdelay = 0 # Value (in seconds) to delay audio start. If you have a splash screen with audio and the script is playing music over the top of it, increase this value to delay the script from starting.

musicdir = '~/BGM'

maxvolume = 0.75

volumefadespeed = 0.02

restart = True # If true, this will cause the script to fade the music out and -stop- the song rather than pause it.

startsong = "" # if this is not blank, this is the EXACT, CaSeSeNsAtIvE filename of the song you always want to play first on boot.


###Overlay Config###
overlay_enable = True # Enable or disable the overlay

overlay_fade_out = True # Change to "False" to have the overlay remain on the screen until an emulator/application is launched

overlay_fade_out_time = 5 # Hide the overlay after X seconds

overlay_pngview_location = '/usr/local/bin/pngview'

overlay_background_color = 'black'

overlay_text_color = 'white'

overlay_text_font = 'FreeSans'

overlay_tmp_file = '/dev/shm/song_title.png

overlay_rounded_corners = False #Set to "True" round the corners of the overlay

overlay_size = '600x32'

overlay_x_offset = '0'

overlay_y_offset = '0'

* Añadir nuevos emuladores en los que silenciar BGM:
Se debe ir a la línea
```shell
emulatornames = 
["retroarch","ags","uae4all2","uae4arm","capricerpi","linapple","hatari","stella","atari800","xroar","vice","daphne.bin","reicast","pifba","osmose","gpsp","jzintv","basiliskll","mame","advmame","dgen","openmsx","mupen64plus","gngeo","dosbox","ppsspp","simcoupe","scummvm","lr-scummvm","snes9x","pisnes","frotz","fbzx","fuse","gemrb","cgenesis","zdoom","eduke32","lincity","love","kodi","alephone","micropolis","openbor","openttd","opentyrian","cannonball","tyrquake","ioquake3","lr-tyrquake","lr-prboom","residualvm","xrick","sdlpop","uqm","stratagus","wolf4sdl","solarus","drastic","ports","smw","quake","doom","wolf3d","wolf4sdl-sw-v14","coolcv","lr-blueMSX","lr-freeintv","amiberry","pcsx-rearmed"]
```
Dentro de ella añadir el emulador que corresponda.