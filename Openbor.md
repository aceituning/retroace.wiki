***

![](http://i.imgur.com/QSPlNYP.png)

***
_OpenBOR is the open source continuation of Beats of Rage - a 2D sidescrolling beat em up game engine._
***
| Emulator | Rom Folder | Extension | BIOS |  Controller Config |
| :---: | :---: | :---: | :---: | :---: |
| Openbor-6xxx | Openbor  | .pak | none | /opt/retropie/configs/openbor/ |

## ROMS:

Extensiones aceptadas : **.pak**

Colocar las roms de openbor en:
```
/home/pi/RetroPie/roms/openbor
```
## Instalación de la versión beta Openbor-6xxx
La versión que se utiliza en RetroACE es la versión beta de Openbor. Para la instalación de esta versión debemos realizar los siguientes pasos:
1. Desde terminal (putty) lanzar el siguiente comando: 
```shell 
get http://raw.githubusercontent.com/crcerror/OpenBOR-63xx-RetroPie-openbeta/master/scriptmodules/openbor-6xxx.sh -O- | tr -d '\r' > /home/pi/RetroPie-Setup/scriptmodules/ports/openbor-6xxx.sh
```
2. Ejecutar el menu de Retropie Setup desde Emulationstation
3. Debemos ir a paquetes experimentales e instalar el paquete Openbor-6xxx (posición alrededor de +300)
4. Reiniciar.

Una vez realizados estos pasos, tendremos Openbor instalado. Ahora debemos añadir el emulador al listado de sistemas que muestra EmulationStation y crear el fichero de ejecución de runcommand para que reconozca tanto el emulador como el directorio de ROMS. También es necesario añadir el emulador al fichero de configuración de BGM para que pare la música al acceder (Ver apartado Extras->BGM)

## Añadir Openbor como un emulador en la raiz de EmulationStation.
1. Se debe editar el fichero: **/opt/retropie/configs/all/emulationstation/es_systems.cfg**
2. Incluir el siguiente código:
```shell   
    <name>openbor</name>
    <fullname>OpenBOR</fullname>
    <path>/home/pi/RetroPie/roms/ports/openbor</path>
    <extension>.bor .BOR</extension>
    <command>/opt/retropie/supplementary/runcommand/runcommand.sh 0 _PORT_ openbor %ROM%</command>
    <platform>pc</platform>
    <theme>openbor</theme> 
```

## Controles:
Cuando se iniciar por primera vez una de las ROMS, se requiere teclado. Una vez dentro del ROM, se puede configurar los diferentes controladores.

El convenio establecido para usar mando en juegos Openbor, dentro de Retropie, es el siguiente:
![](https://up.picr.de/33500666xo.png)

## Ayuda:

* [How to create OpenBOR system in ES](https://retropie.org.uk/forum/topic/13784)
* [OpenBOR - the complete guide](https://retropie.org.uk/forum/topic/18565)