# TAREA #996

**Ejecuta las siguientes instrucciones utilizando los commandos básicos, en la consola de Linux.**
```

1.- Cambiarse al directorio raiz R= cd /
2.- Cambiarse al directorio $HOME del usuario actual R= cd ~
3.- Mostrar el directorio actual R= pwd
4.- Listar el directorio actual R= ls
5.- Crear el archivo test.txt R= touch test.txt
6.- Copiar test.txt a test2.txt R= cp test.txt test2.txt
7.- Mover test2.txt a test3.txt R= mv test2.txt test3.txt
8.- Eliminar el archivo test2.txt R= rm test2.txt
9.- Crear el directorio prueba R= mkdir prueba
10.- Mover el archivo test3.txt al directorio prueba R= mv test3.txt prueba/
11.- Copiar el directorio prueba a prueba2 R= cp -r prueba prueba2
12.- Eliminar el directorio prueba R= rm -r prueba
13.- Mover test.txt al directorio prueba2 R= mv test.txt prueba2/
14.- Cambiarse al directorio prueba2 R= cd prueba2
15.- Editar el archivo test3.txt, usando el editor vi y agregarle lo siguiente: “Hola” R= vi test3.txt
16.- Editar el archivo test4.txt, usando el editor vi y agregarle lo siguiente: “Mundo” R= vi test4.txt
17.- Concatenar test3.txt y test4.txt en el archivo test5.txt R= cat test3.txt test4.txt > test5.txt
18.- Limpiar la pantalla R= clear
19.- Verificar quien es el usuario actual R= whoami
20.- Mostrar el contenido del archivo test3.txt R= cat test3.txt
21.- Mostrar la ayuda del comando netstat R= netstat --help
22.- Mostrar el historial de comandos R= history
23.- Llamar al profesor al llegar a este punto
```

# Virtual Box [Ubuntu - Linux]

**Guía básica para instalar VirtualBox y Ubuntu:**

Paso 1: Descargar e instalar VirtualBox.
>- Visita el sitio web de Oracle VirtualBox: [Descargar VirtualBox](https://www.virtualbox.org/).
>- Selecciona la versión adecuada para tu sistema operativo y sigue las instrucciones de instalación.

Paso 2: Descargar la imagen ISO de Ubuntu.
>- Visita el sitio web de Ubuntu: Descargar Ubuntu.
>- Elige la versión de Ubuntu que deseas instalar y descarga el archivo ISO.

Paso 3: Crear una nueva máquina virtual en VirtualBox.
>- Abre VirtualBox y haz clic en "Nuevo" en la barra de menú.
>- Proporciona un nombre para tu máquina virtual y selecciona el tipo y la versión del sistema operativo (en este caso, Linux y Ubuntu).
>- Asigna la cantidad de memoria RAM que deseas dedicar a la máquina virtual.
>- En la siguiente pantalla, elige "Crear un disco duro virtual ahora" y haz clic en "Crear".
>- Selecciona el tipo de archivo de disco duro (generalmente VDI) y elige si deseas que el disco sea dinámico o de tamaño fijo.
>- Asigna el tamaño del disco duro y haz clic en "Crear".

Paso 4: Montar la imagen ISO de Ubuntu
>- Con la máquina virtual seleccionada, haz clic en "Configuración".
>- Ve a la pestaña "Almacenamiento" y en "Controlador: IDE", haz clic en el icono del disco vacío.
>- En "Atributos del disco óptico", haz clic en el icono del disco y selecciona "Elegir un archivo de disco óptico".
>- Selecciona la imagen ISO de Ubuntu que descargaste.

Paso 5: Instalar Ubuntu en la máquina virtual
>- Inicia la máquina virtual haciendo clic en "Iniciar".
>- Sigue las instrucciones para instalar Ubuntu en la máquina virtual.
>- Durante la instalación, elige la opción de instalar Ubuntu junto con otras opciones que se adapten a tus necesidades.

¡Eso es básicamente todo! Después de completar estos pasos, tendrás Ubuntu instalado y funcionando en tu máquina virtual dentro de VirtualBox. Recuerda que puedes ajustar la configuración de la máquina virtual según tus necesidades, como la cantidad de procesadores asignados, la memoria, etc.