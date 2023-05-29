¡Bienvenido a la wiki de a la tercera va la vencida!

![1684999634802](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/79969611/370b6d00-5f36-4a99-acaa-bd7adbfba9fd)

Este trabajo trata de leer un archivo .cbp extraído de La página web de Red Eléctrica Española, la empresa gestora de la red de transporte de
energía en España.

Este archivo contiene el valor de la energía (Gw/h) producida por distintos medios en el año 2021 y 2022. El programa te da distintas opciones a través de un menú.

![Captura de pantalla 2023-05-25 093548](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/79969611/17911fc9-2491-47af-8ce2-22b2f0a9a25e)

Nuestro objetivo era crear un programa en el que de una manera sencilla se pudiese acceder a distintos datos de la red eléctrica española. Nuestro programa es capaz no solo de enseñarnos todos los datos que busquemos si no también de organizarlos de distintas maneras, ya sea por distintas generaciones e energía como por la fechas en la que esta fue consumida. Además hemos implementado un apartado por el cual el usuario puede ver las medias y desviaciones tipicas de las genercaiones de energia, ya sea hidroeléctrica, eólica...





FUNCIONES IMPLEMENTADAS según las imágenes de salida por consola
![captura menu principal](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/99815992/01d25fc6-92c4-41ab-af7f-802a937ab05d)

En primer lugar lugar hemos usado los printf para que en pantalla se puedan leer las opciones del menú principal. A continuación, si escogemos la opción 1; ver datos completos, se podrán observar los valores de consumo de las distintas generaciones de energía. Ejecutándose el case 1. Además, con la creación de un nuevo archivo la lectura de los datos es más sencilla, añadiendo espacio entre cada numero. Esto se ha hecho mediante una función que nos ha permitido copiar el archivo original y así poder modificar esta copia.


![captura de todos los datos](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/99815992/67a8570e-e4e9-44d7-8b71-e0ceef1a8139)



Para lograr esto hemos creado un void llamado mostrardatoscompletos acompañado de un fichero en el que se almacenan todos los datos.
Si seleccionamos la opción 2 se ejecuara el case 2, creado para la búsqueda de datos, se abrirá un submenú para para escoger la búsqueda que deseamos realizar.

![captura submenu](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/99815992/44ff7635-adb8-443a-8f3f-954b3d7999b2)


En este caso hemos hecho un void menubusqueda con sus printf para indicar las opciones posibles.
En el caso de que se realice una búsqueda por fechas se dará la opción de escoger el año y mediante un scanf el programa lo leerá y lo mismo al escoger el mes. A continuación según los datos que haya introducido el usuario el programa habrira parte del archivo de los datos para que salgan en pantalla los datos deseados. Para esto hemos utilizado funciones el tipo if else y file=fopen para los ficheros, además del tipo for y while
Por otra parte si deseamos buscar por energías existe un void llamado mostrar energías para que salgan todas las opciones de estas. En otro caso si escogemos la búsqueda por fecha y energía la ejecución será la misma que en la búsqueda por fecha añadiendo que se dará la opción de ver solo los datos de la energía deseada. Para esto también usamos los fopen y los fclose para abrir y cerrar los archivos.

A continuación si seleccionamos la opción 3 del menú, estadísticas del archivo, podremos ver que que se nos dará la opción de calcular la media o la desviación típica


![captura media ](https://github.com/aigora/tw_E10X_2022_2023-a_la_tercera_va_la_vencida/assets/99815992/4105868c-14eb-4e97-8b14-77d56313ad43)


En el caso de la media hemos creado un programa para calcularla diviendo el sumatorio de las energías entre la dimensión total de estas. Para ello hemos utilizado floats y un for para los sumatorios.  En el caso de la desviación típica también hemos aplicado funciones del tipo double e if

Para la opción 4 el programa nos mostrara el historial de las búsquedas que hemos realizado.