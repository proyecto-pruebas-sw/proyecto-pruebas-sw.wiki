# Video
En el siguiente video se presenta información complementaria a cada punto presentado en este documento: [https://youtu.be/T3Xp2whfJv0](https://youtu.be/T3Xp2whfJv0)
# Alcances de la herramienta
La herramienta utilizada para testing corresponde a [Robot Framework](https://robotframework.org/). Este framework de código abierto está hecho para realizar tests automatizados y procesos tipo [RPA](https://www.uipath.com/rpa/robotic-process-automation), su sintaxis y compatibilidad con múltiples lenguajes lo hace una herramienta muy versátil.

Para la realización de las pruebas, se utilizó la librería [RequestLibrary](https://github.com/MarketSquare/robotframework-requests#readme) para el backend, dado que la misma es compatible con python. Mientras que para la realización de pruebas sobre la aplicación web, se utilizó la librería [SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary/).

Se realizaron pruebas asociadas a la gestión de elementos en la base de datos, tanto a nivel de consultas a la API, como pruebas a través de la aplicación web.

# Descripción del trabajo realizado
## El proyecto
El proyecto desarrollado corresponde a una aplicación de directorio médico, la cual soluciona el problema de búsqueda de los médicos del centro "Salud Integral", teniendo a disposición las especialidades, ubicación, experiencia profesional, entre otros. El proyecto satisface las necesidades de pacientes en localizar y agendar horarios con médicos de su preferencia. Por otra parte, se tiene las funcionalidades administrativas para gestionar a los médicos y sus especialidades.

## Dependencias de la herramienta
La sintaxis de la herramienta de testing requiere conocer ciertos elementos de interacción para permitir su correcto funcionamiento.

Para el caso del backend, se le entrega información del estado de respuesta al request, composición del contenido de la respuesta, mensajes asociados, entre otros.

Para el caso del frontend, es necesario otorgarle alguna referencia al objeto con el cual la herramienta debe interactuar dentro de la aplicación, el caso general contempla utilizar identificadores id de los bloques de entrada de texto y botones, mientras que se admiten otras referencias tales como propiedades de css, o contenido explícito almacenado en un bloque.

# Pruebas
## 1. Estrategia de pruebas utilizadas
### Técnica de pruebas
Se realizan pruebas dinámicas usando la técnica de caja negra para verificar las funcionalidades. También se realizan pruebas estáticas, las cuales consisten en una revisión del código cada vez que se hace un PR a la rama develop, requerida para la aceptación de éste.
### Tipos de pruebas
Se realizan dos tipos de prueba:
- Pruebas de integración: Se realizan pruebas de integración para verificar el funcionamiento en conjunto de los módulos del backend de la aplicación.
- Pruebas de sistema: Se realizan pruebas de sistema, las cuales ponen a prueba la aplicación completa, verificando la interfaz visual, el backend y la base de datos.
### Herramienta de pruebas
La herramienta a utilizar es RobotFramework y sus librerias: SeleniumLibrary, DatabaseLibrary, RESTinstance y requests. Esta herramienta nos permite ejecutar casos de pruebas de manera automatizada.
### Ciclos de prueba
Se realizan 2 ciclos de prueba. Luego de la realización del primer ciclo de prueba se solucionan los defectos encontrados y se procede a ejecutar el segundo ciclo de pruebas.
### Pruebas realizadas
Las pruebas se pueden encontrar en el siguiente link: [Click aqui](https://docs.google.com/spreadsheets/d/e/2PACX-1vSZg6uICEUomkLwfYpkvW0aLZ9vmHswBwfWsN-lneJy51otUc5zQqyaBBMh5JZ-jhHzao-39vQXLJnr/pubhtml).
## 2. Procedimiento ejecución de pruebas
**Las instrucciones específicas para ejecutar las pruebas, se encuentran en el repositorio -> directorio tests -> README.md**.
### Ambiente local de la aplicación
El sistema bajo prueba se ejecuta en un ambiente local usando Docker. Este consiste en 3 contenedores: frontend, backend y bd. Esto permite una fácil y rápida ejecución de la aplicación con el comando docker compose. 
### Datos para pruebas
Antes de ejecutar cada suite de tests, se deben eliminar los datos en la BD existente, y cargar los datos de prueba a la BD. Lo anterior se hace mediante 2 scripts de python respectivamente, lo cual agiliza el proceso.
### Herramienta de tests (RobotFramework)
Con RobotFramework esta herramienta se realizan 2 ejecuciones, una para ejecutar el suite de pruebas de integración del backend y otra para ejecutar el suite de pruebas de sistema.
## 3. Reporte de resultados
### Tests de integración del backend
36 test totales, 33 pasaron y 3 fallaron.
### Tests de sistema
16 test totales, 16 pasaron y 0 fallaron.
# Problemas y Desafíos encontrados
## 1. Herramienta de testing: Testsigma
La primera herramienta seleccionada para realizar los casos de prueba en la aplicación web desarrollada fue Testsigma. El problema de usar Testsigma fue que, al ser una herramienta de pago, desde la página oficial [Testsigma](https://testsigma.com) solamente se podía acceder a una versión de prueba que dura 7 días. Al intentar crear una cuenta para solicitar la prueba desde la página web, nos notificaron que llegaría un correo electrónico para agendar una reunión para crearnos la cuenta y poder usar el software. Dicho correo para asistir a la reunión no llegó nunca. Tres integrantes del equipo solicitaron la prueba gratuita y a ninguno de nosotros nos llegó el correo.
## 2. Robot Framework
Dado que tuvimos que cambiar la herramienta de testing a una que fuera gratuita y que fuera compatible con la arquitectura del proyecto, encontramos Robot Framework. Fue un desafío para el equipo utilizar esta herramienta debido al corto plazo en el que tuvimos que aprender los conceptos básicos de la herramienta, como sintaxis, estructura de los tests, librerías del framework, etc. En corto tiempo logramos realizar varios casos de prueba utilizando la herramienta y logramos verificar parte de los requisitos funcionales del sistema.
## 3. Productivo en Azure
Otro problema fue el despliegue de la aplicación web en Azure. Desplegamos el sistema en Azure y quedó funcionando bien. El problema fue que el día anterior a la entrega se realizó un último despliegue con la versión actualizada del sistema y, al probar el sistema desplegado, ocurrió un conflicto con algunas dependencias y eso generaba un error al entrar al detalle de un médico. Por lo que no se pudo solucionar antes de la entrega.
## 4. Un desarrollador menos
Otro desafío encontrado fue que el equipo de desarrollo sufrió una baja de un miembro, por lo que el trabajo que estaba distribuido en 4 personas tuvo que ser reasignado para que pueda ser realizado por 3. Esto fue un desafío, ya que la baja del compañero fue unos días antes de la entrega, y el trabajo que debía ser realizado por él, hasta ese momento, no había sido completado. Como equipo logramos distribuirnos las tareas para poder cumplir con todo lo solicitado.