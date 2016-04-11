Para poder trabajar se necesitan dos requisitos básicos, **git** y **XeLaTeX** (no LaTeX ni pdfLaTeX).

Adicionalmente podemos usar **texstudio** como IDE.

### Debian/Ubuntu
En debian debería bastar con hacer 

 ``sudo apt-get install git texlive-full``

si se quiere instalar el IDE recomendado se puede hacer

  ``sudo apt-get install texstudio``

### Funtoo/Gentoo
En funtoo o gentoo se puede hacer, aunque en funtoo, git debería venir instalado por defecto y no sería necesario reinstalarlo. 

 ``sudo emerge -av texlive git``

hay que tener el USE flag *xetex* activado par texlive. Si se quiere instalar el IDE recomendado se puede hacer

  ``sudo emerge -av texstudio``

