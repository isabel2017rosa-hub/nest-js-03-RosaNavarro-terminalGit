# Resolución de Conflictos en Git

Durante la práctica se simuló un conflicto entre las ramas `master` y `feature/conflictos` al modificar el archivo `README.md`.

## Pasos seguidos para resolver el conflicto

1. Intenté hacer `git merge feature/conflictos` desde la rama `master`.
2. Git detectó un conflicto en el archivo `README.md` y marcó las diferencias con:
    <<<<<<<
    =======
    >>>>>>>
3. Abrí el archivo `README.md` y eliminé manualmente esas marcas.
4. Unifiqué el contenido de ambas ramas, dejando la siguiente versión final:
    Descripción: Se resuelve conPráctica de backend con Node.js - rama feature/conflicto
    Autor: Rosa Isabel Navarro - isabel2017.rosa@gmail.com 

5. Guarde los cambios `git add .` `git commit -m`