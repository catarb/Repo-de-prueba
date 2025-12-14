## Crear un repositorio local de GIT

git init (inicilizamos el respositorio local) ---> crea la carpeta .git. Hay que hacerlo por cada proyecto. Para ver que esto funciono, voy a la carpeta del proyecto, y pongo " ver elementos ocultos (por defecto)" y ahí aparece la carpeta recién creada.

Cuando al lado de un archivo me aparece una U, quiere decir que git no lo tiene en seguimiento. O sea, git no sabe que existe.

Para eso, hay que pasarlo al "staging area" con: git add nomnre
Por ejemplo: git add index.html