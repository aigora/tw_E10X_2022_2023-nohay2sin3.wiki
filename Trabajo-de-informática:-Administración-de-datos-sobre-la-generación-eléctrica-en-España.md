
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

Los archivos principales utilizados en este trabajo 

menu.c 




 