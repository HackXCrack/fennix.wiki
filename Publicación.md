Una vez ya este el documento acabado, se deberá indexar en este repositorio.

El proceso será el siguiente. 

1. Crear un tag con la versión actual del documento
2. Compilar el documento con el comando ``xelatex documento.tex``
3. Colocar el PDF resultante en el directorio raíz
4. Hacer un fork de esta repo (https://github.com/HackXCrack/fennix)
5. Añadir en el directorio raíz de *fennix* un submodulo de tu repo (documento) con el comando ``git submodule add URL-a-tu-repo`` 
6. Especificar el tag (versión actual) de este submodulo con el comando ``cd nombre-doc && git checkout tags/tag-name`` 
7. Hacer el pull request a esta repo (https://github.com/HackXCrack/fennix).

Una vez el documento sea revisado se aceptara o rechazado la pull request.