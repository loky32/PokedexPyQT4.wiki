Bienvenidos al proyecto PokedexGUI en Python 3, la cual está basada en la librería PyQt4, este proyecto lo desarrollé en MacOS X por lo cual quisiera hacer un pequeño tutorial de como instalar esta librería.

En primer lugar es necesario tener Xcode instalado en nuestro equipo, para ello solo basta bajarlo por medio de la App Store. También es necesario claramente tener instalado previamente Python, en lo personal ocupo la versión 3 de Python, este lo puedes encontrar en la pagina del proyecto [Python](http://python.org/)

###Instalando requerimientos previos:
Una de las librerías claves para ejecutar PyQt4 es SIP, esta la podremos conseguir directamente por medio del comando ***pip*** de la siguiente forma:

```sh
pip3 install sip
```
Finalizando esto ya estaremos listos para instalar PyQt4 (wujuu!)

### Descarga e instalación:
Para descargar la librería lo pueden buscar en la sección de descarga de los proovedores del software [PyQt4](https://www.riverbankcomputing.com/software/pyqt/download) seleccinando la versión para OS X. Una vez descargado procedemos a descomprimir el archivo, dentro de este encontraremos varios scripts de python, de estos el que nos interesa en particular es configure-ng.py el que se encargará de la configuración para la correcta instalación en nuestro sistema.
Nos dirigimos al terminal, luego iremos a la ruta de nuestra carpeta, pueden hacerlo mediante el siguiente comando:

```sh
cd (arrastra la carpeta aquí luego del espacio)
```
Con eso ya estaremos en la ruta correcta. Ahora correremos el script de Python.
```sh
# Corremos el configure
python3 configure-ng.py
```
Esto puede tardar un momento pues generará algunos archivos, una vez finalizado tendremos más datos en nuestra carpeta. Posterior a esto crearemos el make y lo instalaremos con los siguientes comandos linea por linea:
```sh
make
make install
```
Eso sería todo! ahora podemos probar si quedó bien instalado, para ello correremos lo siguiente linea por linea:
```sh
python3
import PyQt4
```
Si se muestran los caracteres ">>" y ningún error entonces salió todo super!

###Errores clásicos:
Aquí pondré errores que han tenido algunas personas al momento de instalar la librería.
Al momento de ejecutar el comando make se obtiene un error relacionado al archivo sip.h, eso se puede solucionar de la siguiente forma. Vamos a la siguiente ruta: Macintosh>Librería>Frameworks>Python.framework>Versions>3.5>include>python3.5m
Aqui deberemos poner el archivo faltante el cual lo puedes descargar [aquí](https://mega.nz/#!PNgFWBYJ!bUh2MmCoATAr9Jquk1VVlwpZTUbCZv3SJH9bpzBdorg)
Con eso debería bastar, solo queda correr nuevamente desde la instrucción make. salu2!