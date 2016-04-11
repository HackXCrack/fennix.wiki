Antes que nada se debe mirar en la [lista de documentos en proceso](https://github.com/HackXCrack/fennix/wiki/Lista-documentos) por si hubiera alguno del mismo tema. 

En caso positivo se debe hacer un fork de ese repositorio, escribir o mejorar el documento y mandar un pull request al repositorio para que el autor lo revise. Una vez el autor lo revise este podrá mandar otro pull request a este repositorio para indexarlo, este tema se ve en el punto sobre la indexación de los documentos. 

En caso negativo se deberá crear un repositorio para el documento, editar la [lista de documentos en proceso](https://github.com/HackXCrack/fennix/wiki/Lista-documentos) y añadir este nuevo repositorio junto al tema del que trata. Luego se deberá crear la portada y el índice. Este índice debe hacerse antes que nada para que el trabajo sea más fácil de distribuir, por ejemplo cada persona podría escribir un capítulo distinto.
Estos documentos tex deberán estar dentro de una carpeta llamada *src*, en *src/ejemplos/* deberán estar todos los ejemplos para que el usuario pueda reproducirlos. En la raíz del repositorio debe estar el PDF (compilado con xelatex). En *src* también se debería añadir como submodulo el repositorio de la plantilla (https://github.com/HackXCrack/fennix_plantilla ). 

Para cada incremento de X se deberá poner un tag.

Las versiones serán X.Y:  
Y incrementara cuando haya alguna corrección (por ejemplo ortográficas, de formato, etc).
X incrementara cuando haya un cambio en los ejemplos y/o se añada o borre contenido.

Los documentos no serán indexados hasta que no alcancen la versión 1.0. Antes de la 1.0 será *alpha*. Cuando se alcance la 1.0 se entiende que el libro ya tiene todos los capítulos completos.
La versión estará especificada en el archivo latex junto a la fecha, por ejemplo ``\date{2015-09-03 -- v1.5}``

