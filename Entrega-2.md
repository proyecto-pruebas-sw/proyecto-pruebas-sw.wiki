# Video
En el siguiente video se presenta información complementaria a cada punto presentado en este documento: [https://youtu.be/vSeGkw8lUzY](https://youtu.be/vSeGkw8lUzY)
# Alcances de la herramienta
Para esta entrega se usó principalmente la herramienta Jenkins en conjunto con las demás herramientas ya utilizadas en la entrega anterior, como lo son Github, Slack, Docker, Jira y RobotFramework.

Jenkins es una herramienta de automatización de código abierto, que se utiliza principalmente para la integración continua (CI) y la entrega continua (CD) de software. Jenkins ayuda a los desarrolladores a construir, probar y desplegar aplicaciones de manera eficiente y automática.
Jenkis es una herramienta que permite

# Descripción del trabajo realizado
## Proyecto
## Dependencias entre la herramienta y la aplicación
El proceso de despliegue a producción de nuestra aplicación requiere de distintas etapas las cuales inicialmente se realizaban de manera manual: Ingresar a la VM de Azure, actualizar el repositorio, preparar entorno de pruebas, ejecutar las pruebas, bajar entorno de prueba, desplegar contenedores de producción. Jenkins nos permite realizar todos estos pasos de manera automática cuando se actualiza el repositorio de github o con sólo apretar un botón. Además Jenkins posee plugins que nos permiten integrarlo con nuestra herramienta de pruebas Robot Framework y también con Slack para poder visualizar notificaciones.

# Uso de Jenkins
## Instalación de Jenkins
Instalamos Jenkins en la nube, especificamente en una máquina virtual de Azure. Lo que nos permitió fácilmente ejecutar las pruebas en esta VM y también desplegar la aplicación en esta misma máquina.
## Jenkins y Github
Se creó un workspace en Jenkins el cual está conectado con nuestro repositorio de github. También se configuraron webhooks para permitir que Jenkins ejecute una build automáticamente cuando se agregan cambios a la rama main.
## Jenkins y Robot Framework
Al workspace se le agregó un plugin de Robot Framework, el cual le permite a Jenkins detectar los archivos de resultados de los test que genera Robot para luego mostrarlos al momento de terminar la build y también para llevar un registro de estos. También pusimos la condición de que si no se pasan un 90% de los test la build se considera errónea.
## Jenkins y Slack
Se integró el workspace de Jenkins con Slack, de manera que cada vez que comienza una build o termina se manda una notificación a un canal de nuestro servidor de Slack, indicando si fue exitosa o no y también los resultados de los test.
## Jenkins y automatización de despliegue
A nuestro workspace le agregamos todos los pasos necesarios para ejecutar un build, los pasos automatizados fueron: Actualizar el repositorio, preparar entorno de pruebas, ejecutar las pruebas, bajar entorno de prueba, desplegar contenedores de producción. 

# Problemas encontrados y soluciones
## 1. ¿Event listener o  integración de primereact/calendar y formik?
Uno de los problemas que encontramos a la hora de probar los requerimientos, fue que el input de fecha de nacimiento en la funcionalidad de crear y editar experiencia o educación, presenta un problema pequeño. Al momento de desplegar el calendario flotante para que la persona pueda ingresar una fecha, si uno intenta cambiar el año, mes o simplemente seleccionando un día, dicho calendario flotante se cierra y no deja seleccionar la primera vez. Estuvimos probando diversas maneras de intentar solucionar ese pequeño bug y no encontramos como. También probamos creando un componente básico solamente con el calendario, y aun así ocurría que se cerraba el calendario flotante.
## 2. Desarrollo frontend depende de los endpoints de la api del backend
Otro problema encontrado fue que el desarrollo del frontend tenia que esperar a que los endpoints del backend estuvieran funcionando para proceder a crear las nuevas vistas. Se soluciono agilizando el desarrollo de los endpoints.
## 3. Visualizador de base de datos PgAdmin4
Para visualizar los datos en la base de datos se utilizo la aplicación PgAdmin4. Esta aplicación presentaba problemas de conexión con el contenedor de la base de datos debido a que el antivirus estaba bloqueando las conexiones. El antivirus Kaspersky entraba en conflicto con la conexión del contenedor de postgres y PgAdmin. La forma de solucionar esto fue deshabilitando el antivirus.
## 4. Herramientas CI/CD
Fue un desafío para el equipo aprender a utilizar la herramienta Jenkins de CI/CD, ya que es primera vez que estamos trabajando con este tipo de herramientas. Tuvimos que aprender a modo general el funcionamiento de la herramienta Jenkins, las configuraciones que se deben tener y como integrar Jenkins con las demás herramientas utilizadas.

