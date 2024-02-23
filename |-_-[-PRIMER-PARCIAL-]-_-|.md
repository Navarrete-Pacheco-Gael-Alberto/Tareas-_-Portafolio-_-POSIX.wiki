# TAREA #999

![Screenshot 2024-02-21 174840](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/cc71d6ba-cb2e-4d03-85d4-c68777090d5b)

# TAREA #998

![Screenshot 2024-01-21 225309](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/ad8ab900-d91e-461b-9101-12c2e8132d57)

# TAREA #997

![Screenshot 2024-01-22 201902](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/030683ed-59ff-4d8c-998e-b11eef87b692)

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

# TAREA #991

**Realizar una investigación de la unidad 1**

>POSIX (acrónimo de Portable Operating System Interface, donde la "X" proviene de UNIX como distintivo de la API) representa una norma formulada por la >IEEE, que establece una interfaz estándar para sistemas operativos y entornos, incluyendo un intérprete de comandos o "shell". Este estándar fue >concebido por Richard Stallman en la década de 1980, en respuesta a la solicitud de la IEEE de buscar un nombre fácil de recordar. La traducción del >acrónimo es "Interfaz de Sistema Operativo Portable".
>
>Se llevaron a cabo pruebas complementarias que acompañan al estándar POSIX, conocidas como "PCTS" en referencia al acrónimo "Posix Conformance Test >Suite". Debido a las tarifas elevadas impuestas por la IEEE por la documentación de POSIX y la negativa a publicar los estándares, se ha observado un >aumento en la adopción del modelo Single Unix Specification, un modelo abierto que acepta contribuciones a nivel global y se encuentra libremente >disponible en Internet. Este modelo fue desarrollado por The Open Group, y en 1997, el Grupo Austin introdujo modificaciones a POSIX, denominándolo >Single Unix Specification (Especificación Única de Unix).

>**UTILIZACIÓN DE POSIX**
>
>POSIX especifica interfaces de usuario y software al sistema operativo en 15 documentos distintos. Las interfaces estándar de línea de comandos y >scripting están basadas en Korn Shell. Además de otros programas a nivel de usuario, servicios y utilidades como AWK, echo, ed y muchos más, se incluyen >servicios a nivel de programa que definen estándares básicos de I/O (entrada/salida de archivos, terminal y servicios de red). También se especifica una >API para bibliotecas de threading, ampliamente utilizada en diversos sistemas operativos.
>
>Desde que la IEEE comenzó a cobrar precios elevados por la documentación de POSIX y se negó a publicar los estándares, ha aumentado la preferencia por el modelo Single Unix Specification. Este modelo, de acceso libre en Internet, fue creado por The Open Group.

>**FUNCIONALIDADES DE POSIX**
>
> + Sincronización de procesos: Define funciones para permitir la sincronización de procesos mediante semáforos contadores.
> + Memoria compartida: Proporciona espacios de direccionamiento independientes, aunque muchas aplicaciones, incluyendo las de tiempo real, requieren compartir grandes cantidades de datos de manera eficiente.
> + Señales de tiempo real: Facilita la notificación de eventos en el sistema, aunque no es completamente satisfactorio para aplicaciones de tiempo real debido a la falta de almacenamiento en colas y la falta de priorización.
> + Comunicación de procesos: Especifica un mecanismo simple de colas de mensajes para la comunicación entre procesos, identificadas por un nombre en un espacio de nombres dependiente de la implementación.
> + Entrada/Salida Asíncrona: Define funciones que permiten la superposición del procesamiento de aplicaciones con operaciones de entrada/salida iniciadas por la aplicación, lo que permite que el proceso continúe ejecutando instrucciones mientras se lleva a cabo la operación de entrada/salida.
> + Extensión de threads: Define interfaces para admitir múltiples actividades concurrentes (threads) dentro de cada proceso POSIX, diseñadas para sistemas multiprocesadores de memoria compartida con tiempos de cambio de contexto y de creación y destrucción más eficientes que los de los procesos.

# TAREA 990
**Llevar una bitacora de clase en la wiki de su repositorio de tareas**

![Screenshot 2024-02-21 192508](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/360ac1fb-6943-46d7-8674-ad2790ab63cf)

# TAREA #995
**Menu Bash**
 ```
#!/bin/bash

crear_arbol() {
    echo "Creando árbol de directorios..."
    mkdir -p directorio1/subdirectorio1
    touch directorio1/archivo1.txt
    mkdir -p directorio2/subdirectorio2
    touch directorio2/archivo2.txt
    echo "Árbol de directorios creado."
}

hola_mundo() {
    echo "Hola, mundo!"
}

saludo_con_variables() {
    nombre="Usuario"
    echo "¡Hola, $nombre!"
}

# Menú principal
while true; do
    echo "=== Menú ==="
    echo "1. Crear árbol de directorios"
    echo "2. Hola Mundo"
    echo "3. Saludo con variables"
    echo "4. Salir"

    read -p "Seleccione una opción (1-4): " opcion

    case $opcion in
        1)
            crear_arbol
            ;;
        2)
            hola_mundo
            ;;
        3)
            saludo_con_variables
            ;;
        4)
            echo "Saliendo del menú. ¡Hasta luego!"
            exit 0
            ;;
        *)
            echo "Opción inválida. Por favor, seleccione una opción válida (1-4)."
            ;;
    esac
done
 ```

**Asciinema**

![T995](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/203023e9-deb0-4820-9798-fdd8963cf461)

# TAREA #993
**Bash con los 18 scripts**
 ```
1.-Hola Mundo:
#!/bin/bash
echo "Hola mundo"

2.-Hola Mundo con Variable:
#!/bin/bash
SALUDO="Hola mundo"
echo "Este script te dice: ${SALUDO}"

3.-Uso de Variables:
#!/bin/bash
una_variable=666
MI_NOMBRE="Richard"
NOMBRES="Iñigo Asier Sten Roberto Pello"
BOOLEANO=true
echo "Echemos un ojo a las variables"
echo "Un número: ${una_variable}"
echo "Un nombre ${MI_NOMBRE}"
echo "Un grupo de nombres: ${NOMBRES}"

4.-Uso de Arrays:
#!/bin/bash
asociaciones[0]="Gruslin"
asociaciones[1]="Hackresi"
asociaciones[2]="NavarradotNET"
asociaciones[3]="Riberlug"
partidos=("UPN" "PSN" "CDN" "IUN" "Nafarroa BAI" "RCN" )
numeros=(15 23 45 42 23 1337 23 666 69)
echo "${asociaciones[0]} es una asociación, ${partidos[1]} un partido"

5.-Uso de Variables y Operaciones Aritméticas:
#!/bin/bash
VALOR1=23
VALOR2=45

RESULTADO=$(expr $VALOR1 + $VALOR2)
echo "Resultado: ${RESULTADO}"

RESULTADO=$((VALOR1 + VALOR2 + 3))
echo "Resultado: ${RESULTADO}"

6.-Operaciones Lógicas:
#!/bin/bash
BOOLEANO=true

$BOOLEANO && echo "OK" || echo "No es true"

7.-Condicionales:
#!/bin/bash
VARIABLE=45
if [ $VARIABLE -gt 0 ]; then
    echo "${VARIABLE} es mayor que 0"
fi

if [ -e /etc/shadow ]; then
    echo "OK, parece que tienes un sistema con shadow pass"
fi

OTRA=-23
if [ $OTRA -lt 0 ]; then
    echo "${OTRA} es menor que 0"
else
    echo "${OTRA} es mayor que 0"
fi

8.-Condicionales con Entrada del Usuario:
#!/bin/bash

echo -n "Mete un valor: "
read VALOR1
echo -n "Mete otro valor: "
read VALOR2

echo "Has introducido los valores ${VALOR1} y ${VALOR2}"

if [ $VALOR1 -gt $VALOR2 ]; then
    echo "${VALOR1} es mayor que ${VALOR2}"
elif [ $VALOR1 -lt $VALOR2 ]; then
    echo "${VALOR1} es menor que ${VALOR2}"
else
    echo "${VALOR1} y ${VALOR2} son iguales"
fi

9.-Condicionales con Test:
#!/bin/bash

test -f './fichero.txt' || touch fichero.txt

10.-Condicionales con Comprobaciones de Ficheros:
#!/bin/bash

if [ -e $1 ] && [ -f $1 ]; then
    echo "OK, el fichero existe"
else
    echo "NO existe"
fi

11.-Condicionales con Comparaciones de Ficheros:
#!/bin/bash

if [ fichero1 -nt fichero2 ]; then
    echo "fichero1 es más reciente que fichero2"
elif [ fichero1 -ot fichero2 ]; then
    echo "fichero1 es más viejo que fichero2"
else
    echo "fichero1 y fichero2 tienen la misma fecha de modificación"
fi

12.-Bucle For Simple:
#!/bin/bash

echo "FOR simple: "
for i in a b c d e f g h i; do
    echo "letra: $i"
done

13.-Bucle For para Recorrer un Array:
#!/bin/bash

NOMBRES="Diego Sten Asier Pello Roberto"
echo "FOR simple para recorrer un array: "
echo "Participantes en la 4party: "
for i in $NOMBRES; do
    echo $i
done

14.-Bucle For con el Resultado de un Comando:
#!/bin/bash

echo "FOR con el resultado de un comando"
for i in $(cat direcciones.txt); do
    echo $i
done

15.-Bucle For con un Grupo de Ficheros:
#!/bin/bash

echo "FOR con ficheros"
for i in *.sh; do
    ls -lh $i
done

16.-Bucle For Clásico con un Índice:
#!/bin/bash

echo "FOR clásico "
for ((cont=0; cont < 10; cont=cont+1)); do
    echo "Ahora valgo> $cont"
done

17.-Estructura While:
#!/bin/bash

echo "WHILE en marcha"
cont=0
while [ $cont -lt 100 ]; do
    cont=$(($cont+10))
    echo "Valor del contador: $cont"
done
echo "Valor final del contador: $cont"

18.-Estructura Until:
#!/bin/bash

echo "Estructura Until"
cont=15
until [ $cont -lt 0 ]; do
    cont=$(($cont-1))
    echo "Valor del contador: $cont"
done
echo "Valor final del contador: $cont"
 ```

# Ejercicio de calificaciones - Terminal Linux

**Se usa mediante de "Pipe"**

 ```
#!/bin/bash

# Definir nombres de alumnos y calificaciones
nombre_alumno1="Arturo"
nombre_alumno2="Jenni"
nombre_alumno3="Luz"
nombre_alumno4="Juan"

nombre_alumno5="Arturo"
nombre_alumno6="Jenni"
nombre_alumno7="Luz"
nombre_alumno8="Juan"

calificacion_alumno1=90
calificacion_alumno2=80
calificacion_alumno3=85
calificacion_alumno4=99

calificacion_alumno5=15
calificacion_alumno6=30
calificacion_alumno7=20
calificacion_alumno8=40

verificar_calificacion() {
    nombre=$1
    calificacion=$2

    if [ "$calificacion" -ge 50 ]; then
        echo "$nombre - Aprobado con calificación: $calificacion"
    else
        echo "$nombre - Reprobado con calificación: $calificacion"
    fi
}

while true; do
    echo "1. Mostrar aprobados"
    echo "2. Mostrar reprobados"
    echo "3. Salir"

    read -p "Seleccione una opción (1-3): " opcion

    case $opcion in
        1)
            echo "Alumnos que aprobaron: $(verificar_calificacion "$nombre_alumno1" "$calificacion_alumno1") $(verificar_calificacion "$nombre_alumno2" "$calificacion_alumno2") $(verificar_calificacion "$nombre_alumno3" "$calificacion_alumno3") $(verificar_calificacion "$nombre_alumno4" "$calificacion_alumno4")"
            ;;
        2)
            echo "Alumnos que reprobaron: $(verificar_calificacion "$nombre_alumno5" "$calificacion_alumno5") $(verificar_calificacion "$nombre_alumno6" "$calificacion_alumno6") $(verificar_calificacion "$nombre_alumno7" "$calificacion_alumno7") $(verificar_calificacion "$nombre_alumno8" "$calificacion_alumno8")"
            ;;
        3)
            echo "Saliendo del programa."
            exit 0
            ;;
        *)
            echo "Opción inválida. Por favor, seleccione una opción válida (1-3)."
            ;;
    esac
done
 ```

**asciinema**

![PIPE](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/d67e37a1-bb7c-4fb7-ad29-2f44991ebccd)

# TAREA #983
**Convertir en un script los comandos del ejercicio de la prueba diagnostico que se resolvio en clase**
 ```
#!/bin/bash

# 1. Cambiarse al directorio raíz
cd /

# 2. Cambiarse al directorio $HOME del usuario actual
cd ~

# 3. Mostrar el directorio actual
pwd

# 4. Listar el directorio actual
ls

# 5. Crear el archivo test.txt
touch test.txt

# 6. Copiar test.txt a test2.txt
cp test.txt test2.txt

# 7. Mover test2.txt a test3.txt
mv test2.txt test3.txt

# 8. Eliminar el archivo test2.txt
rm test2.txt

# 9. Crear el directorio prueba
mkdir prueba

# 10. Mover el archivo test3.txt al directorio prueba
mv test3.txt prueba/

# 11. Copiar el directorio prueba a prueba2
cp -r prueba prueba2

# 12. Eliminar el directorio prueba
rm -r prueba

# 13. Mover test.txt al directorio prueba2
mv test.txt prueba2/

# 14. Cambiarse al directorio prueba2
cd prueba2

# 15. Editar el archivo test3.txt, usando el editor vi y agregarle: “Hola”
echo "Hola " > test3.txt

# 16. Editar el archivo test4.txt, usando el editor vi y agregarle: “Mundo”
echo "Mundo" > test4.txt

# 17. Concatenar test3.txt y test4.txt en el archivo test5.txt
cat test3.txt test4.txt > test5.txt

# 18. Limpiar la pantalla
clear

# 19. Verificar quién es el usuario actual
whoami

# 20. Mostrar el contenido del archivo test3.txt
cat test3.txt

# 21. Mostrar la ayuda del comando netstat
netstat --help

# 22. Mostrar el historial de comandos
history
 ```
**asciinema**

![Tarea983](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/b7e7a2bc-fd36-44d1-81b5-f170c93f09c8)

# GIF de lo aprendido en el Primer Parcial

![Tarea del GIF _ PERMISOS](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/8033ad0d-a52c-45a2-8eff-c879cd996395)

# TAREA #980
**Script en bash**

 ```
#!/bin/bash

export PATH=$HOME/.cargo/bin:$PATH

if [ $# -eq 0 ]; then
  echo "Uso: $0 <nombre_del_archivo>"
  exit 1
fi

archivo=$1

if [ ! -e "$archivo" ]; then
  echo "El archivo $archivo no existe."
  exit 1
fi

permisos=$(ls -l "$archivo" | cut -d ' ' -f 1)
usuario=$(ls -l "$archivo" | awk '{print $3}')
grupo=$(ls -l "$archivo" | awk '{print $4}')
tamanio=$(ls -l "$archivo" | awk '{print $5}')
fecha=$(ls -l --time=full "$archivo" | awk '{print $6, $7}')

echo "Nombre: $archivo"
echo "Tipo: $(file -b "$archivo" | cut -d ' ' -f 1)"
echo "Fecha de creacion: $fecha"
echo "Tamaño en bytes: $tamanio bytes"
echo "Permisos:"

echo "User($usuario):" $(echo $permisos | cut -c 2-4 | sed 's/\([-r]\)/ Lectura, /g' | sed 's/\([-w]\)/ Escritura, /g' | sed 's/\([-x]\)/ Ejecucion, /g' | sed 's/,$//')
echo "Group($grupo):" $(echo $permisos | cut -c 5-7 | sed 's/\([-r]\)/ Lectura, /g' | sed 's/\([-w]\)/ Escritura, /g' | sed 's/\([-x]\)/ Ejecucion, /g' | sed 's/,$//')
echo "Others:" $(echo $permisos | cut -c 8-10 | sed 's/\([-r]\)/ Lectura, /g' | sed 's/\([-w]\)/ Escritura, /g' | sed 's/\([-x]\)/ Ejecucion, /g' | sed 's/,$//')
 ```

**asciinema**

![Tarea980](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/f0142569-4a52-40d3-9ccc-7411129f5231)

# TAREA #981
**Menú con los 18 scripts**

 ```
#!/bin/bash
# Menú en Bash para ejecutar los 18 scripts

while true; do
    clear
    echo "Menú de Scripts"
    echo "----------------"
    echo "1. Hola Mundo"
    echo "2. Variables"
    echo "3. Operaciones Aritméticas y Lógicas"
    echo "4. Condicionales"
    echo "5. Iteración For Simple"
    echo "6. Iteración For con Array"
    echo "7. Iteración For con Resultado de Comando"
    echo "8. Iteración For con Grupo de Ficheros"
    echo "9. Iteración For Clásico con Índice"
    echo "10. Estructura While"
    echo "11. Estructura Until"
    echo "12. Bucle For Simple"
    echo "13. Bucle For para Recorrer un Array"
    echo "14. Bucle For con Resultado de Comando"
    echo "15. Bucle For con Grupo de Ficheros"
    echo "16. Bucle For Clásico con Índice"
    echo "17. Estructura While"
    echo "18. Estructura Until"
    echo "0. Salir"
    
    read -p "Seleccione un script para ejecutar (0 para salir): " opcion

    case $opcion in
        1) 
            echo "Ejecutando Script 1: Hola Mundo"
            # Contenido del Script 1
            echo "Hola Mundo"
            ;;
        2) 
            echo "Ejecutando Script 2: Variables"
            # Contenido del Script 2
            MI_NOMBRE="John"
            echo "Mi nombre es $MI_NOMBRE"
            ;;
        3) 
            echo "Ejecutando Script 3: Operaciones Aritméticas y Lógicas"
            # Contenido del Script 3
            NUM1=10
            NUM2=5
            SUMA=$((NUM1 + NUM2))
            RESTA=$((NUM1 - NUM2))
            MULTIPLICACION=$((NUM1 * NUM2))
            DIVISION=$((NUM1 / NUM2))
            echo "Suma: $SUMA"
            echo "Resta: $RESTA"
            echo "Multiplicación: $MULTIPLICACION"
            echo "División: $DIVISION"
            ;;
        4) 
            echo "Ejecutando Script 4: Condicionales"
            # Contenido del Script 4
            VARIABLE=45
            if [ ${VARIABLE} -gt 0 ]; then
                echo "${VARIABLE} es mayor que 0"
            fi
            ;;
        5) 
            echo "Ejecutando Script 5: Iteración For Simple"
            # Contenido del Script 5
            echo "FOR simple: "
            for i in a b c d e f g h i
            do
                echo "letra: $i"
            done
            ;;
        6) 
            echo "Ejecutando Script 6: Iteración For con Array"
            # Contenido del Script 6
            NOMBRES="Iñigo Sten Asier Pello Roberto"
            echo "FOR simple para recorrer un array: "
            echo "Participantes en la 4party: "
            for i in ${NOMBRES}
            do
                echo ${i}
            done
            ;;
        7) 
            echo "Ejecutando Script 7: Iteración For con Resultado de Comando"
            # Contenido del Script 7
            echo "FOR con el resultado de un comando"
            for i in `ls`
            do
                echo ${i}
            done
            ;;
        8) 
            echo "Ejecutando Script 8: Iteración For con Grupo de Ficheros"
            # Contenido del Script 8
            echo "FOR con ficheros"
            for i in *.sh
            do
                ls -lh ${i}
            done
            ;;
        9) 
            echo "Ejecutando Script 9: Iteración For Clásico con Índice"
            # Contenido del Script 9
            echo "FOR clásico "
            for (( cont=0 ; ${cont} < 10 ; cont=`expr $cont + 1` ))
            do
                echo "Ahora valgo> ${cont}"
            done
            ;;
        10) 
            echo "Ejecutando Script 10: Estructura While"
            # Contenido del Script 10
            echo "WHILE en marcha"
            cont=0
            while (test ${cont} -lt 100)
            do
                cont=`expr $cont + 10`
                echo "Valor del contador: ${cont}"
            done
            echo "Valor final del contador: ${cont}"
            ;;
        11) 
            echo "Ejecutando Script 11: Estructura Until"
            # Contenido del Script 11
            echo "Estructura until"
            cont=15
            until (test ${cont} -lt 0)
            do
                cont=`expr $cont - 1`
                echo "Valor del contador: ${cont}"
            done
            echo "Valor final del contador: ${cont}"
            ;;
        12) 
            echo "Ejecutando Script 12: Bucle For Simple"
            # Contenido del Script 12
            echo "FOR simple: "
            for i in a b c d e f g h i
            do
                echo "letra: $i"
            done
            ;;
        13) 
            echo "Ejecutando Script 13: Bucle For para Recorrer un Array"
            # Contenido del Script 13
            NOMBRES="Iñigo Sten Asier Pello Roberto"
            echo "FOR simple para recorrer un array: "
            echo "Participantes en la 4party: "
            for i in ${NOMBRES}
            do
                echo ${i}
            done
            ;;
        14) 
            echo "Ejecutando Script 14: Bucle For con Resultado de Comando"
            # Contenido del Script 14
            echo "FOR con el resultado de un comando"
            for i in `ls`
            do
                echo ${i}
            done
            ;;
        15) 
            echo "Ejecutando Script 15: Bucle For con Grupo de Ficheros"
            # Contenido del Script 15
            echo "FOR con ficheros"
            for i in *.sh
            do
                ls -lh ${i}
            done
            ;;
        16) 
            echo "Ejecutando Script 16: Bucle For Clásico con Índice"
            # Contenido del Script 16
            echo "FOR clásico "
            for (( cont=0 ; ${cont} < 10 ; cont=`expr $cont + 1` ))
            do
                echo "Ahora valgo> ${cont}"
            done
            ;;
        17) 
            echo "Ejecutando Script 17: Estructura While"
            # Contenido del Script 17
            echo "WHILE en marcha"
            cont=0
            while (test ${cont} -lt 100)
            do
                cont=`expr $cont + 10`
                echo "Valor del contador: ${cont}"
            done
            echo "Valor final del contador: ${cont}"
            ;;
        18) 
            echo "Ejecutando Script 18: Estructura Until"
            # Contenido del Script 18
            echo "Estructura until"
            cont=15
            until (test ${cont} -lt 0)
            do
                cont=`expr $cont - 1`
                echo "Valor del contador: ${cont}"
            done
            echo "Valor final del contador: ${cont}"
            ;;
        0) 
            echo "Saliendo del Menú"
            exit
            ;;
        *) 
            echo "Opción no válida. Intente de nuevo."
            ;;
    esac

    read -p "Presione Enter para continuar..."
done
 ```

**asciinema**

![Tarea981Menu](https://github.com/Navarrete-Pacheco-Gael-Alberto/Tareas-_-Portafolio-_-POSIX/assets/156935952/fbb6090f-69fc-4b5d-8d8d-00bdfb837f69)

# Compilar Linux