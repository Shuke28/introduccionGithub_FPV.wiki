# **Introducción a GitHub**

Una plataforma en donde se desarrolla software dando un seguimiento y/o controlando las versiones del mismo, es lo que es GitHub. Aquí los repositorios son los proyectos donde se trabajará de manera publica (Colaborativa), si así lo quiere el creador, o privada.

Entendiendo un poco el concepto principal, se usará dicha plataforma para crear un proyecto de prueba y así usarlo a manera de práctica con las diferentes opciones y comandos que la plataforma ofrece.

Primeramente, creamos un nuevo repositorio en nuestra página de GitHub, para esto debemos tener previamente una cuenta registrada en la página. En la pantalla inicial presionamos `New` (Imagen 1) que nos enviará a una nueva interfaz (Imagen 2) donde ingresaremos el nombre del repositorio (Imagen 2-1), descripción (Imagen 2-2), método público (Imagen 2-3) y agregar el archivo README (Imagen 2-4). Con esto realizado presionamos el botón verde `Create repository`, para crear el repositorio.

![Imagen 1](https://www.google.com/url?sa=i&url=https%3A%2F%2Fculturalenlinea.com%2Fwhy-cats-do-the-slow-blink-at-their-owners%2F&psig=AOvVaw1k6MOqnWZIlik0MxHiLrpR&ust=1618082936268000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCIjWl-zy8e8CFQAAAAAdAAAAABAD)

Una vez creado el repositorio presionamos en botón verde `Code` para copiar el url de nuestro repositorio (Imagen 3). Una vez copiado el url iniciamos nuestra terminal-Linux o cmd-Windows. En mi caso inicié la terminal Linux. Nos posicionamos dentro de una carpeta de preferencia para clonar nuestro repositorio en nuestra máquina local con el siguiente comando `git clone "url"`, dentro de las comillas pegamos el url y eliminamos las comillas (Imagen 4).

Una vez clonado el repositorio verificamos con el comando `ls` en donde se listará el archivo README. Después creamos un archivo con `vim hello.txt` y agregamos unas líneas (Imagen 5), para después subirlo al repositorio en la web.

Ahora debemos subir las modificaciones al repositorio en internet, para esto usaremos los comandos `git` que debemos tenerlos previamente instalados en nuestra terminal. Primero agregamos los cambios con `git add .`, con esto el archivo está subido pero ocupamos comentar los cambios para llevar un control del proceso, ejecutamos el comando `git commit -m "Se agregó el archivo hello.txt"`. Con el procedimiento anterior queda guardado pero no se muestra ya en el repositorio en línea, por lo cual debemos ejecutar el comando `git push` para que los cambios queden en el repositorio en línea con los comentarios agregados anteriormente. Verificamos con `git status` que el repositorio está actualizado. (Imagen 6)

Con el paso anterior tendremos en el repositorio en línea nuestro archivo creado localmente (Imagen 7)
