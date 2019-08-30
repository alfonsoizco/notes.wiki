**Para liberar espacio en algunos dir críticos:**

* /usr/obj/ -> make clean en /usr/src/ Es donde se guardan los ficheros compilados despues de Make buildworld. Con este comando los limpia.
* /usr/ports/ -> portsclean -CD
* /usr/src/
* /usr/local/
