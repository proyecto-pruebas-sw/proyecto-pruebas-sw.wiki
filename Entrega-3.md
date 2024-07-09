# Video
En el siguiente video se presenta información complementaria a cada punto presentado en este documento: **insertar link**
# Alcances de la solución
# Descripción del trabajo realizado
## Organización del equipo
Para esta entrega los 3 integrantes del equipo nos encargamos de realizar pruebas usando scripts de Selenium. Un integrante además de hacer las pruebas, también se encargó de integrar las pruebas de Selenium al pipeline de Jenkins.

La comunicación del equipo fue mediante Slack. 

Se ocupó Jira para crear tareas, asignarlas y llevar un seguimiento de estas.

## Github
Se usó el mismo repositorio que para las entregas anteriores y de igual forma se trabajó usando Gitflow.

## Selenium
Se crearon en total 12 tareas relacionadas a la creación de pruebas, cada una enfocada a una funcionalidad en particular de la aplicación.

## Jenkins
En la entrega 2 se creó un pipeline en Jenkins instalado en la nube (máquina virtual de Azure), el cual nos permitió ejecutar los tests de Robot Framework y luego desplegar la aplicación con sólo apretar un click o cuando se hace lanza una nueva release (PR a main) de forma automática. En esta entrega (3), a este pipeline se le sumó la ejecución de pruebas de selenium en conjunto con las demás pruebas. Los pasos (relacionados a selenium) agregados al pipeline son los siguientes:
- Limpieza de la BD en el entorno dispuesto para pruebas.
- Poblar la BD con los datos de prueba.
- Ejecutar los scripts de selenium.

# Problemas encontrados y soluciones