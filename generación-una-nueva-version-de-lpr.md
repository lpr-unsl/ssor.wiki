
# pasos para generar una nueva version de lpr:

0. Verificar si existe en Virtualbox la maquina oprigenlp, if (True) arrancarla y goto 4 , else 1

1. Crear maquina virtual para modificar lpr llamada **origenlpr**
   * Tipo Ubuntu (64-bits)
   * Al menos 2Gb de memoria RAM
   * que bootee de livecd
   * 2 discos de 6G c/u 
		* lpr.vdi
		* lpr-var-lib-docker.vdi
   * 1 disco de 6G para almacenar la generacion de la nueva imagen
		* lpr-systemback.vdi
   * DVD con la imagen anterior de lpr[version_inicial]

2. Arrancar la maquina virtual: en el arranque seleccionar "boot system installer"
   * new user name : cualquiera , clave cualquiera, clave de root "lpr", nombre de la maquina "origenlpr"
   * crear particion  /dev/sda1 de 200 Mb con filesystem /boot
   * crear particion  /dev/sda2 con el resto del disco con filesystem /

3. Reiniciar, sacando el dvd y generar las imagenes de docker en el segundo disco /dev/sdb ejecutando:
   * /root/Documents/inicializar.sh

4. Actualizar los scritps de practicos
   * cd
   * rm -rf Documents
   * git clone https://github.com/carlostaffe/lpr.git 
   * mv lpr Documents
   * mkdir Documents/images

5. modificar imagenes existentes en funcion del cambio que se necesite (ejemplo para el nuevo servidor:1.6):
   * en lpr ejecutar "docker run --hostname ser -it --name ser --cap-add NET_ADMIN servidor:1.5 bash"
   * en el contenedor instalar/modificar/borrar lo que se necesite

6. Antes de generar las nuevas imagenes, borrar historial
    * cd ; vim .bash_history
    * unset HISTFILE && exit
    * ya, nuevamente en lpr, ejecutar "docker commit -a "Carlost" ser servidor:1.6"

7. exportar la nueva imagen en lpr:
   * docker save -o /root/Documents/images/servidor-1.6.tar servidor:1.6
   * mkdir /root/documents/images
   * cd /root/Documents/images/ 
   * gzip servidor-1.6.tar 

8. borrar las dos imagenes y el container:
   * docker rm ser 
   * docker rmi servidor:1.5
   * docker rmi servidor:1.6

9. generar la imagen desde el tar 
   * docker load < /root/Documents/images/servidor-1.6.tar.gz

10. Ultimos ajustes (ejemplo de cambio de version 1.5 a 1.6)
    * ### no va mas ### modificar el script /root/Documents/inicializar.sh (:1,$ s/1.5/1.6/g)
    * ### no va mas ### modificar todos los ./iniciar.sh de tooooodos los practicos (:1,$ s/1.5/1.6/g)
    * cambiar la version del archivo /root/documents/version.txt

    * revisar que funcione todo

11. Generar la nueva imagen
    * parar docker
    * service docker stop
    * desmontar disco de docker
    * borrar historial de lpr antes de generar systemback
    * montar disco de systemback

12. generar ISO
    * Verificar el tema de logo de arranque 
    * Reemplazar /usr/share/systemback/splash.png
    * correr Systemback
    * seleccionar live system create
    * name lpr-1.6 ... por ejemplo
    * SELECCIONAR "include the user data files"
    * Create new 
    * picar con el mouse en "Created Live Images" y ahi se habilita "convert to ISO" 
    * convert to ISO 

