Esta wiki está en construcción. Para un tutorial de Git, se puede usar [esta página](https://www.atlassian.com/git/tutorials/setting-up-a-repository).

## Inicialización

Crear un directorio y ejecutar `$ git clone https://github.com/EmilianoJan/InformeFinalCircuitos2.git`

## Commit

Luego de haber hecho modificaciones, es necesario indicar qué archivos son los que se van a agregar al área de staging para el próximo commit, para eso hay que ejecutar el comando `$ git add <archivo>` para un archivo, `$ git add <directorio>` para un directorio, o `$ git add .` para todos los archivos y subdirectorios del directorio actual.

Con el comando `$ git status` es posible comprobar cuáles son los archivos que se agregarán al próximo commit (en verde), y cuáles son los archivos que fueron modificados pero no están en el área de staging (en rojo). También figuran aquellos archivos que no fueron agregados al repositorio ("_untracked files_").

Finalmente, con el comando `$ git commit` se guarda el estado de los archivos en el área de staging en una nueva versión. Al ejecutar el comando se abrirá un editor de texto en el que debemos explicar en pocos caracteres los cambios de este commit; luego de un renglón en blanco, podemos agregar una descripción más detallada. El historial de commits puede ser visto con el comando `$ git log`.

## Branches

Un repositorio puede tener distintas líneas de trabajo o _branches_ en paralelo. Por ejemplo para crear cambios que no queremos que afecten a la versión principal (el branch `master`), podemos crear un nuevo branch llamado `new-feature` (el nombre es un ejemplo, tratar de que represente el cambio que se va a implementar) con el comando `$ git checkout -b new-feature`, que crea el branch y nos lleva hacia el (podemos volver al branch `master` con el comando `$ git checkout master`). Allí podemos trabajar en la nueva feature para la aplicación y commitear normalmente (para switchear branches es necesario commitear primero, o hacer un `stash`). Más adelante, si queremos que los cambios sean aplicados a `master` podemos hacer un merge. Sin embargo, para este repo conviene hacer un Pull Request (PR) en GitHub (más sobre esto en la siguiente sección).


## Remotes, PR y merge

Hasta ahora sólo trabajamos en nuestro repo local, pero no hemos afectado a la copia que se encuentra en GitHub. Para eso, es necesario hacer `$ git pull origin <branch>` para traer los cambios de master, y despues se puede hacer `$ git push origin <branch>`. Se recomienda sólo hacer push al branch en el que se está trabajando y luego hacer un PR. Nunca pushear directamente a `master`.


Siguiendo con el ejemplo anterior, una vez que terminamos de trabajar en nuestra nueva feature, hay que hacer commit de los cambios (conviene hacer commit regularmente, con cada cmabio medianamente relevante que introduzcamos, para poder tener un control de versiones más atómico y poder deshacer los cambios). Una vez hecho esto, es necesario hacer pull desde `origin` (en este caso es GitHub) del branch en el que estamos trabajando: `$ git pull origin new-feature`, y luego hacer un push de nuestros commits: `$ git push origin new-feature`. Una vez hecho esto, podemos ir a la página de GitHub y crear un PR con el branch base `master` y el branch compare `new-feature`. Una vez hecho esto podremos ver que Travis triggerea las pruebas de integración continua. Si las pruebas pasan (obviamente que conviene probarlo en nuestra PC localmente antes de pushear) y los demás revisaron el PR y nos dieron el OK, podemos hacer un `merge` con el botón correspondiente en la página de GitHub.

Puede ocurrir que existan conflictos de merge, en el caso de que 2 commits distintos en los distintos branches hayan modificado el mismo archivo. En este caso, debemos hacer lo siguiente en nuestro repo local: `$ git checkout master` para ir al branch `master`, luego hacer `$ git pull origin master` para actualizar, después volver a nuestro branch `new-feature` con `$ git checkout new-feature` y hacer un merge de `master` en nuestro branch con `$ git merge master`. Esto aplicará los cambios de master a nuestro branch, pero nos avisará que existen conflictos que debemos resolver manualmente. Para eso abrimos cualquier editor, y dejamos los archivos de la forma que corresponda, hacemos `$ git add` para los archivos modificados, y `$ git commit`. Finalmente volvemos a pushear a origin con `$ git push origin new-feature`, y veremos que ahora no existen conflictos, y podremos mergear el PR una vez que pasen todas las pruebas.


**TUTORIAL ROBADO DE Julián Mateu** [https://github.com/julianmateu](https://github.com/julianmateu)
