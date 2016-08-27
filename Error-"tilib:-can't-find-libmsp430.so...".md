Hola! estoy probando una MSP430 y he tenido problemas al subir el código a la placa por lo cual decidí investigar y aprendí como resolverlo, aquí va!

Vamos a descargar en primer lugar el programa Energia para linux [aquí](http://energia.nu/downloads/downloadv3.php?file=energia-0101E0017-linux.tgz) (versión 0101E0017)

Descomprimimos y arrastramos hasta la "Carpeta Personal"(esto es solo para hacer todo mas fácil de encontrar)
luego vamos al terminal y escribimos:
```sh
cd energia-0101E0017/hardware/tools/msp430/bin/
```
Una vez dentro de la carpeta copiaremos el archivo libmsp430.so mediante el comando cp a la librería del sistema con el siguiente comando:
```sh
sudo cp libmsp430.so /usr/lib/
```
Con eso estamos listos y podremos subir ya el código a nuestra placa :)

Basado en el tutorial de [aquí](http://jeffrey.co.in/blog/2014/03/running-msp430f5529-launchpad-on-gnulinux/)