
![NO HAY DOS SIN TRES (1)](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99816807/e7ce3d3b-c698-4e1b-ae47-568605ff4df4)

## Introducción
En este trabajo, desarrollaremos un programa escrito en leguaje C basado en los datos recogidos sobre la generación eléctrica en España durante los años 2021/2022. 

En este programa hemos implementado diferentes funcionalidades como: realizar diferentes cálculos estadísticos, cargar nuevos datos, el almacenamiento de resultados, la búsquedas y ordenación de valores, y otras operaciones que hemos añadido al programa. Estas funciones vendrán dadas por un menú con el que se inicia el programa. 

## Funcionalidades introducidas

En primer lugar, según entras al programa se muestra en pantalla el menú. Este tiene cuatro opciones entre las que podremos a elegir, tecleando el número que aparece en pantalla. 

![1](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/18dc6b5b-9c00-4d16-8aba-1cf6891323fb)
![2](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/5e00a1d0-8325-40b0-ae83-8ed795dce9ba)


En el primero, podremos ver los cálculos estadísticos que están organizados en ocho ficheros distintos cada uno con un solo cálculo. En esta función, tendremos la opción de obtener la media, varianza, desviación típica, mediana, cuartiles, mínimos y máximos . Podremos cambiar el tipo de cálculo, pulsando A y D y se podrá cambiar el año pulsando las teclas S y W. 

![3](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/cbfc8fba-3b02-443c-bec1-d0ede3a186e9)
![12](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/809db16c-2c71-46ab-b848-c1a63b45fc4c)
![13](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/5d8dae8b-32cc-4a13-a33b-438608f635d1)
![14](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/cbd9bbb6-734c-4733-b698-acf996f9eb7f)

La segunda opción del menú, datos actuales, es una función de imprimir tabla que da la opción de mostrar en pantalla la tabla con los valores existentes del fichero y también de buscar los datos que se encuentran almacenados en el programa.

![4](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/502d059e-522d-4552-bbf1-b67308c5ad3d)
![5](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/90e0652e-1403-4120-9747-09402368bd0d)
![6](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/798e74c3-0e40-449b-9bdd-6a8fae80d57d)


En la tercera opción de "Ingresar datos" el programa te pide una fecha con mes y año y te da la opción de editar los datos existentes (en el caso de que ya existan datos para la fecha introducida) o crear nuevos datos (si no hay registro de datos para la fecha introducida). 

![7](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/8aea5393-8bfc-4ef8-9c66-3ac0eb6b60d7)
![8](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/265545fa-2f4d-43d9-b56c-c716dde96108)
![9](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/a1afe0e4-35ed-4731-95de-393e452c431d)
En la opción de editar datos existentes, se puede cambiar el valor de estos mediante operaciones como suma y resta o sustituyéndolo directamente.
![10](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/05e3fe7a-36bd-471f-a847-37e37b521f59)


En la cuarta opción del menú, "Eliminar datos" se podrán restaurar datos eliminados previos a la salida y guardado del programa o eliminar un solo dato.
![15](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/fecfc660-1d07-426f-bb3f-ec58b9a0f900)
![16](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/b2eef1a6-5561-412b-9d79-851325d6e16b)
![17](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99018872/8399f84c-4055-4911-bdd4-336979393c6e)

## Utilización del programa
Para poder ejecutar el programa, primero debes compilarlo. Este programa funciona en Windows. Para ello, necesitarás un compilador. Recomendamos instalar MinGW, que es una instalación ligera del compilador GCC. Si ya tienes un compilador de C instalado, no es necesario instalar nada más.

Sigue estos pasos para instalar MinGW:

1. Visita la página de MinGW en SourceForge y descarga el instalador.
2. Ejecuta el instalador y sigue las instrucciones hasta llegar a la pantalla de selección de opciones de instalación.
3. Marca todas las casillas del "Basic Setup" para instalar todos los paquetes relacionados con C/C++. Esto evitará problemas futuros.
4. Luego, ve a la pestaña de instalación y haz clic en "Aplicar cambios". Ten en cuenta que este proceso puede llevar un tiempo.

![image](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99816807/68110695-0efb-4782-a50e-f9640567625d)

Una vez que hayas completado la instalación, configura las variables de entorno de la siguiente manera:

1. Busca "variables del entorno" en la barra de búsqueda de Windows y selecciona la opción "Editar las variables del entorno".
2. En el menú que aparece, debajo de los tres cuadros de texto, encontrarás un botón llamado "Variables de entorno". Haz clic en él para abrir una nueva ventana.
3. En la nueva ventana, verás dos listas: "Variables del usuario" y "Variables del sistema". Nos interesa la lista "Variables del sistema".
4. Busca la variable llamada "Path" en la lista y haz clic en "Editar".
5. En el menú emergente, selecciona la opción para añadir una nueva ruta.
6. Añade la siguiente dirección a la carpeta "bin" de tu instalación de MinGW: "C:\MinGW\bin".

![image](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99816807/0abc5c3f-d3ef-4f99-8f79-2396533949ca)



Después de hacer estos cambios, haz clic en "Aceptar" para guardar los cambios en las variables de entorno. Para verificar si la instalación fue exitosa, abre una nueva terminal y escribe "gcc --version". Debería mostrarte la información del compilador si todo está configurado correctamente.

También es importante comprobar si reconoce el comando "make". Para hacerlo, escribe "make --version" en la terminal. Si muestra información sobre "make", significa que está listo para ser utilizado. Sin embargo, en algunas instalaciones de MinGW, el programa "make" se llama "mingw32-make". Si ese es el caso, puedes utilizar "mingw32-make" en lugar de "make". Para usar "make" en su lugar, puedes renombrar el archivo "mingw32-make" a "make" dentro de la carpeta "bin" de MinGW.

Una vez que hayas verificado que todo funciona correctamente, puedes compilar y ejecutar el programa. Para compilarlo, utiliza el archivo "makefile". Entra en la carpeta de tu proyecto a través de la terminal y simplemente escribe "make". Esto compilará el programa final. Es normal que el compilador muestre advertencias, pero al final debería compilar sin errores críticos.

![image](https://github.com/aigora/tw_E10X_2022_2023-nohay2sin3/assets/99816807/d4cfd0b0-4618-4edc-b007-47768b5b33ab)




## Funciones implementadas y acerca de los ficheros
Para mantener un orden dentro del programa,hemos creado diferentes archivos de códigos con nombres que describen su función dentro del programa, en total se han usado 4 archivos, cada uno con su librería correspondiente.

Los archivos principales utilizados en este trabajo son: “main.c”, “estadistica.c”, “leerFichero.c” y “menu.c”.

“menu.c”, lo utilizaremos para almacenar pantallas que se usan como menús.
La libreria  “leerFichero.c”, se utiliza para todo lo que sea sacar, introducir, editar o eliminar datos de los distintos ficheros usados. 
La librería “estadistica.c” es la encargada de hacer los distintos cálculos estadísticos y meterlos en sus correspondientes ficheros. 
Por último, está “main.c”, el cual contiene el código principal del programa y junta todas las funciones de las librerías mencionadas anteriormente.

Ahora se va a describir y mencionar lo que contiene leerFichero.h y estadistica.h, puesto que menu.h solo contiene varios “printf()” con lo que se muestre en pantalla: 

*leerFichero.h:

-Estructuras para lectura del fichero de energías:
typedef struct {
     int month;
     int year;
} fechas;
·Esta estructura se encarga de almacenar años y meses en un mismo tipo de dato “fecha”.
*********************************************************************************************************
typedef struct {
     char nombre_fuente[50];	
     double valor_mes[12];
     int eliminado[12];
     int calculable[12];
} energia;

·En esta estructura se guardan los distintos datos de las fuentes, cabe destacar que tanto “eliminado” como “calculable” son vectores que marcan distintos datos provisionalmente hasta guardar cambios, si “eliminado” tiene valor de 1 para el mes correspondiente, este se eliminará al guardar cambios al salir del programa, de lo contrario tendrá valor de 0 (por defecto), lo mismo ocurre con “calculable”, si tiene un valor de 1 se usará para hacer cálculos estadísticos, en caso contrario tendrá un valor 0 y no se usará.
*********************************************************************************************************
typedef struct {
     fecha date[12];
     energia data[18];
} datos;

·Un vector de esta estructura se encarga de almacenar los datos de todas las fuentes, de esta forma, la primera posición del vector se corresponde al año, la siguiente sería del tipo de fuente, y por último el mes (en caso de no querer el nombre de la fuente).
*********************************************************************************************************
-Estructuras para lectura de los ficheros de cálculos:
typedef struct {
     char dato_calculo[18][100];
     char nombre_calculo[50];
} tipo_calculo;

·Estructura que se encarga de almacenar todo lo referido a un fichero de un solo cálculo.
*********************************************************************************************************
typedef struct {
     tipo_calculo dato[8];
} resultado;

·Estructura que se encarga de almacenar todo lo referido a todos los ficheros de cálculos usando la estructura anterior.
*********************************************************************************************************
-Funciones:

void numeroColumnas(char filas[ ], int *numDatos);
·Función que cuenta el número de datos que hay en el fichero de energías.
*********************************************************************************************************
void compilarFechas(char filas[ ], datos memoria[ ]);
·Función que lee la fila de fechas del fichero y las almacena en un vector de estructura “datos”.
*********************************************************************************************************
void numeroYears(datos GWh[ ], int *numYear);
·Función que cuenta los años viendo si hay años distintos de 0.
*********************************************************************************************************
void leerTitulo(char fila[ ], datos memoria[ ], int numYear, int numFuente);
·Función que asigna el nombre de cada fuente a una posición de año y fuente dadas.
*********************************************************************************************************
void compilarDatos(char fila[ ], datos memoria[ ], int numYear, int numFuentes, int meses[ ]);
·Función que lee los datos del fichero y los almacena en la estructura de datos teniendo en cuenta la fuente, año y mes al que pertenecen.
*********************************************************************************************************
void Imprimir_tabla(datos GWh[ ], int numYear, int num_mes_por_year[ ]);
·Función que imprime en pantalla los datos de las fuentes junto a sus fechas, hay dos formas de verlos, con un buscador avanzado o mediante tablas que te enseñan año por año.
*********************************************************************************************************
void hacer_copia_seguridad(char filas[ ][10000], int numYear, int num_mes_por_year[ ], datos GWh[ ]);
·Función que se encarga de crear una copia de seguridad del fichero antes de poder ser editado, se hace para tener una copia en caso de no querer guardar los cambios.
*********************************************************************************************************
void guardar_datos(char filas[ ][10000], int numYear, int num_mes_por_year[ ], datos GWh[ ]);
·Función que guarda los cambios realizados con el programa, alterando el fichero original, luego se preguntará si se quiere quedarse con la versión alterada o con la copia de seguridad.
*********************************************************************************************************
void escoger_fichero_salida(char filas[ ][10000], int numYear, int num_mes_por_year[ ], datos GWh[ ]);
·Función que te pregunta si quieres guardar cambios creados en el fichero mediante el programa de forma definitiva, en caso de no querer hacerlo se guardará el fichero creado mediante “hacer_copia_seguridad”.
*********************************************************************************************************
void eliminar_dato(datos GWh [ ], int numYear, int num_mes_por_year[ ]);
·Función que se encarga de eliminar o restaurar datos de forma provisional en el programa, esto solo se hará permanente en caso de guardar cambios al salir del programa.
*********************************************************************************************************
void ingresar_editar_dato(datos GWh [ ], int numYear, int num_mes_por_year[ ]);
·Función que se encarga de editar datos existentes mediante la comprobación si la fecha existe, en caso de que no exista creará un año entero nuevo, y te pedirá que des valores a la fecha que le hayas dado, el resto de meses tendrán asignados valores de 0 en “calculable” para no tenerlos en cuenta para los cálculos hasta ser editados de nuevo.

Cabe decir que en el uso de esta función se confía en el usuario de introducir fechas con sentido, de lo contrario el programa puede dejar de funcionar.
*********************************************************************************************************

*estadistica.h:

-Funciones:

void calculos(int year, datos GWh[ ], int numYear);
·Función que se encarga de hacer los cálculos estadísticos (y ordenar de mayor a menor datos en caso de ser necesario), y almacenarlos en 8 ficheros distintos, cada uno de ellos para un solo cálculo concreto.
*********************************************************************************************************
void compilar_resultados(int numYear, resultado estadistica[ ]);
·Función que se encarga de leer los 8 ficheros distintos y meterlos en la estructura “resultado”, para poder mostrarlos en pantalla.
*********************************************************************************************************
void imprimir_resultados(int numYear, resultado estadistica[ ]);
·Función que se encarga de mostrar en pantalla lo almacenado dentro de la estructura “resultado”.
*********************************************************************************************************






 