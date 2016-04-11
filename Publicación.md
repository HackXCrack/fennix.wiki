Una vez ya este el documento acabado, se deberá indexar en este repositorio.

El proceso será el siguiente. 
Crear un tag con la versión actual del documento, compilar el documento con el comando ``xelatex documento.tex``, colocar el PDF resultante en el directorio raíz, hacer un fork de esta repo (fennix), añadir en el directorio raíz como un submodulo con el comando ``git submodule add URL-a-tu-repo`` y especificar el tag de este submodulo con el comando ``git checkout tags/tag-name`` al repositorio del libro que se quiera añadir y hacer la pull request a esta repo (fennix).

Una vez el documento sea revisado se aceptara o rechazado la pull request.