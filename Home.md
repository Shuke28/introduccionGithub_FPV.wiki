# **Introducción a GitHub**

Una plataforma en donde se desarrolla software dando un seguimiento y/o controlando las versiones del mismo, es lo que es GitHub. Aquí los repositorios son los proyectos donde se trabajará de manera publica (Colaborativa), si así lo quiere el creador, o privada.

Entendiendo un poco el concepto principal, se usará dicha plataforma para crear un proyecto de prueba y así usarlo a manera de práctica con las diferentes opciones y comandos que la plataforma ofrece.

Primeramente, creamos un nuevo repositorio en nuestra página de GitHub, para esto debemos tener previamente una cuenta registrada en la página. En la pantalla inicial presionamos `New` (Imagen 1) que nos enviará a una nueva interfaz (Imagen 2) donde ingresaremos el nombre del repositorio (Imagen 2-1), descripción (Imagen 2-2), método público (Imagen 2-3) y agregar el archivo README (Imagen 2-4). Con esto realizado presionamos el botón verde `Create repository`, para crear el repositorio.

![Imagen 1](https://github.com/Shuke28/imgs/blob/main/1.PNG)
Imagen 1
![Imagen 2](https://github.com/Shuke28/imgs/blob/main/2.PNG)
Imagen 2

Una vez creado el repositorio presionamos en botón verde `Code` para copiar el url de nuestro repositorio (Imagen 3). Una vez copiado el url iniciamos nuestra terminal-Linux o cmd-Windows. En mi caso inicié la terminal Linux. Nos posicionamos dentro de una carpeta de preferencia para clonar nuestro repositorio en nuestra máquina local con el siguiente comando `git clone "url"`, dentro de las comillas pegamos el url y eliminamos las comillas (Imagen 4).

Una vez clonado el repositorio verificamos con el comando `ls` en donde se listará el archivo README. Después creamos un archivo con `vim hello.txt` y agregamos unas líneas (Imagen 5), para después subirlo al repositorio en la web.

Ahora debemos subir las modificaciones al repositorio en línea, para esto usaremos los comandos `git` que debemos tenerlos previamente instalados en nuestra terminal. Primero agregamos los cambios con `git add .`, con esto el archivo está subido pero ocupamos comentar los cambios para llevar un control del proceso, ejecutamos el comando `git commit -m "Se agregó el archivo hello.txt"`. Con el procedimiento anterior queda guardado pero no se muestra ya en el repositorio en línea, por lo cual debemos ejecutar el comando `git push` para que los cambios queden en el repositorio en línea con los comentarios agregados anteriormente. Verificamos con `git status` que el repositorio está actualizado. (Imagen 6)

Con el paso anterior tendremos en el repositorio en línea nuestro archivo creado localmente (Imagen 7)

Para el caso en que alguien que colabore con nosotros haga modificaciones en nuestro repositorio haremos continuamente un `git pull` para actualizar los datos. Para ejemplificar este caso crearemos un archivo en el repositorio desde la página de GitHub. En la página del repositorio nos vamos a `Add file` y luego presionamos `Create new file` (Imagen 8). Agregamos un nombre al archivo y escribimos una línea dentro de él. Scrolleamos hacía abajo y nos encontramos con el commit, en donde escribiremos el comentario de actualización y una descripción que es opcional (Imagen 9). Por último, presionamos el botón verde `Coomit new file` (Imagen 10) y tendremos nuestro archivo terminado.
Ahora debemos actualizar nuestra carpeta local con el comando `git pull`, enseguida hacemos un `ls` y tendremos nuestra carpeta actualizada con el archivo creado en línea.(Imagen 11)

GitHub cuenta con alternativas para llevar un control de las versiones del proyecto, para esto podremos trabajar en diferentes ramas en dado caso que queremos enfocarnos en una sola función sin alterar la rama principal. Para esto crearemos una nueva branch localmente, verificamos las branchs existentes con el comando `git branch`, la única existente es la principal llamada `main`. Para crear una nueva ejecutamos `git checkout -b darioFeature`, enseguida ejecutamos `git branch` en donde aparecerá la nueva creada. Usamos `git checkout main` para cambiarnos al branch main y nos regresamos a branch darioFeature con `git checkout darioFeature`. (Imagen 12)

Ahora editaremos el archivo README dentro de la nueva branch (darioFeature). Una vez realizado lo anterior agregamos las modificaciones, verificamos los cambios pendientes con `git status` y agregamos con `git add .` (Este comando es para agregar todo el contenido en donde estamos situados) o `git add README.md` (Este comando agrega solo la modificación del archivo que queramos), posteriormente agregamos el comentario de la actualización `git commit -m "Se actualizó el archivo README.md"`. Por último, subimos los cambios con el comando `git push --set-upstream origin darioFeature`. (Imagen 13)
Con todo lo anterior tendremos subido y modificado el archivo README.md pero solo en la rama `darioFeature` y no en la rama principal `main`.

Desde la página podemos comparar y hacer un pull request con el botón verde `Compare & pull request` (Imagen 14). Aquí tendremos un apartado para ingresar los comentarios y además los cambios que se hicieron. Si queremos mesclar la rama darioFeature presionamos el botón verde `Create pull request`, después presionamos `Merge pull request` y tendremos la rama principal actualizada con lo que habíen en la rama darioFeature. (Imagen 15)

En mi caso haré el merge desde la terminal, para esto ingreso en la branch principal `main` y ejecuto el comando `git merge darioFeature`, posteriormente comprobamos el cambio ejecutando `cat README.md` y nos percatamos que la línea que se agregó desde la rama darioFeature aparece en la rama principal main. (Imagen 16)

Con lo último hecho se completó la introducción a la plataforma GitHub, importante para conocer los comandos básicos y fundamentales para trabajar colaborativamente, que es su finalidad más que nada.