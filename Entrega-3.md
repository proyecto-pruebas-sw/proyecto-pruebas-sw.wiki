# Video
En el siguiente video se presenta información complementaria a cada punto presentado en este documento: **insertar link**
# Alcances de la herramienta
Para esta entrega, se utilizó Selenium para realizar pruebas de interfaz de usuario. Selenium es una herramienta de automatización de código abierto diseñada específicamente para pruebas de aplicaciones web.

Mediante Selenium, se llevaron a cabo pruebas funcionales que simulan la interacción del usuario con la aplicación web. Estas pruebas incluyen la verificación de formularios, navegación a través de diferentes secciones del sitio, y la validación de respuestas y comportamientos del sistema frente a distintas entradas de datos.

Se realizaron pruebas exhaustivas para garantizar que todos los elementos de la interfaz de usuario funcionen correctamente y que las interacciones del usuario no generen errores. Además, se integraron estas pruebas con el framework de pruebas existente para proporcionar una cobertura de pruebas más completa y asegurar la calidad y fiabilidad del sistema.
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

## XPath

Entre algunos elementos a testear, era necesario localizarlos a través de la página por medio de XPath, obtener la dirección específica se vuelve problemático cuando son múltiples niveles de bloques.

### Solución

Se utilizó la extensión XPath Finder para Chrome, que por medio de hacer click al elemento buscado en la página, muestra el XPath de dicho elemento en la esquina inferior izquierda.

## Otros problemas

Un integrante del grupo tuvo problemas para importar y utilizar el entorno de pruebas, discusiones similares respecto a problemas de instalación de librerías pueden encontrarse en [stack overflow](https://stackoverflow.com/questions/12906351/importerror-no-module-named-psycopg2) y en discusiones de [github](https://github.com/pypa/pipenv/issues/3991). Las alternativas propuestas no lograron resolver el problema, se infiere que es un problema de compatibilidad con Windows. De forma alternativa se requirió la asistencia de otro miembro del grupo para realizar las pruebas mientras que el desarrollador asignado realizaba correcciones.