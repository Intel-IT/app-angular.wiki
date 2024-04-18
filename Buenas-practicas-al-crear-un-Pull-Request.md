## Metodologia ## 

>  1, Copia Local
>   - git pull origin develop --- Pull de la rama develop
  
>  2, Nueva rama
>   - git branch feature/0002-cambios-README develop --- Crear la rama de trabajo 
>   - git checkout feature/0002-cambios-README -- Cambiar a la rama de trabajo
    
>  3, Realizar cambios
>  - git add nombreDelArchivo --- Agrega las modificaciones del archivo a la zona de preparacion
>  - git add . --- Agrega todas las modificaciones a la zona de preparacion
>  - git commit -m "Titulo" -m "Descripcion" --- Confirmar Titulo debe ser un máximo de 15 caracteres y siempre agregar una descripción
 
>  4, Descargar rama develop
>  - git checkout develop
>  - git pull origin develop 
>  - git checkout feature/0002-cambios-README
 
>  5, Fusionar rama develop an feature en local directory (Solucionar posibles Errores)
>   - git merge develop feature/0002-cambios-README -- integra la rama develop a la rama feature
 
>  6, Push remote repository
>   - git push -u origin feature/0002-cambios-README --- sube la rama feature/0001... al repositorio


> Al realizar merge a la rama principal usar No fast forward (--n--ff) 


 ![Diagrama](https://storagecibercont01.sfo2.digitaloceanspaces.com/Intel-IT/GitHub/Captura%20de%20pantalla%202024-04-15%20a%20las%205.18.20%E2%80%AFp.%E2%80%AFm..png##)