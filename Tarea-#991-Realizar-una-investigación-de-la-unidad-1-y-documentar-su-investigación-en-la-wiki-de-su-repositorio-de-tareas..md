
POSIX (acrónimo de Portable Operating System Interface, donde la "X" proviene de UNIX como distintivo de la API) representa una norma formulada por la IEEE, que establece una interfaz estándar para sistemas operativos y entornos, incluyendo un intérprete de comandos o "shell". Este estándar fue concebido por Richard Stallman en la década de 1980, en respuesta a la solicitud de la IEEE de buscar un nombre fácil de recordar. La traducción del acrónimo es "Interfaz de Sistema Operativo Portable".

Se llevaron a cabo pruebas complementarias que acompañan al estándar POSIX, conocidas como "PCTS" en referencia al acrónimo "Posix Conformance Test Suite". Debido a las tarifas elevadas impuestas por la IEEE por la documentación de POSIX y la negativa a publicar los estándares, se ha observado un aumento en la adopción del modelo Single Unix Specification, un modelo abierto que acepta contribuciones a nivel global y se encuentra libremente disponible en Internet. Este modelo fue desarrollado por The Open Group, y en 1997, el Grupo Austin introdujo modificaciones a POSIX, denominándolo Single Unix Specification (Especificación Única de Unix).

UTILIZACIÓN DE POSIX

POSIX especifica interfaces de usuario y software al sistema operativo en 15 documentos distintos. Las interfaces estándar de línea de comandos y scripting están basadas en Korn Shell. Además de otros programas a nivel de usuario, servicios y utilidades como AWK, echo, ed y muchos más, se incluyen servicios a nivel de programa que definen estándares básicos de I/O (entrada/salida de archivos, terminal y servicios de red). También se especifica una API para bibliotecas de threading, ampliamente utilizada en diversos sistemas operativos.

Desde que la IEEE comenzó a cobrar precios elevados por la documentación de POSIX y se negó a publicar los estándares, ha aumentado la preferencia por el modelo Single Unix Specification. Este modelo, de acceso libre en Internet, fue creado por The Open Group.

FUNCIONALIDADES DE POSIX

Sincronización de procesos: Define funciones para permitir la sincronización de procesos mediante semáforos contadores.

Memoria compartida: Proporciona espacios de direccionamiento independientes, aunque muchas aplicaciones, incluyendo las de tiempo real, requieren compartir grandes cantidades de datos de manera eficiente.

Señales de tiempo real: Facilita la notificación de eventos en el sistema, aunque no es completamente satisfactorio para aplicaciones de tiempo real debido a la falta de almacenamiento en colas y la falta de priorización.

Comunicación de procesos: Especifica un mecanismo simple de colas de mensajes para la comunicación entre procesos, identificadas por un nombre en un espacio de nombres dependiente de la implementación.

Entrada/Salida Asíncrona: Define funciones que permiten la superposición del procesamiento de aplicaciones con operaciones de entrada/salida iniciadas por la aplicación, lo que permite que el proceso continúe ejecutando instrucciones mientras se lleva a cabo la operación de entrada/salida.

Extensión de threads: Define interfaces para admitir múltiples actividades concurrentes (threads) dentro de cada proceso POSIX, diseñadas para sistemas multiprocesadores de memoria compartida con tiempos de cambio de contexto y de creación y destrucción más eficientes que los de los procesos.