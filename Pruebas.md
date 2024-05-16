# 1. Estrategia de pruebas utilizadas
## Técnica de pruebas
Se realizan pruebas dinámicas usando la técnica de caja negra para verificar las funcionalidades. También se realizan pruebas estáticas, las cuales consisten en una revisión del código cada vez que se hace un PR a la rama develop, requerida para la aceptación de éste.
## Tipos de pruebas
Se realizan dos tipos de prueba:
- Pruebas de integración: Se realizan pruebas de integración para verificar el funcionamiento en conjunto de los módulos del backend de la aplicación.
- Pruebas de sistema: Se realizan pruebas de sistema, las cuales ponen a prueba la aplicación completa, verificando la interfaz visual, el backend y la base de datos.
## Herramienta de pruebas
La herramienta a utilizar es RobotFramework y sus librerias: SeleniumLibrary, DatabaseLibrary, RESTinstance y requests. Esta herramienta nos permite ejecutar casos de pruebas de manera automatizada.
## Ciclos de prueba
Se realizan 2 ciclos de prueba. Luego de la realización del primer ciclo de prueba se solucionan los defectos encontrados y se procede a ejecutar el segundo ciclo de pruebas.
## Pruebas realizadas
Las pruebas se pueden encontrar en el siguiente link: [Click aqui](https://docs.google.com/spreadsheets/d/e/2PACX-1vSZg6uICEUomkLwfYpkvW0aLZ9vmHswBwfWsN-lneJy51otUc5zQqyaBBMh5JZ-jhHzao-39vQXLJnr/pubhtml).
# 2. Procedimiento ejecución de pruebas
**Las instrucciones específicas para ejecutar las pruebas, se encuentran en el repositorio -> directorio tests -> README.md**.
## Ambiente local de la aplicación
El sistema bajo prueba se ejecuta en un ambiente local usando Docker. Este consiste en 3 contenedores: frontend, backend y bd. Esto permite una fácil y rápida ejecución de la aplicación con el comando docker compose. 
## Datos para pruebas
Antes de ejecutar cada suite de tests, se deben eliminar los datos en la BD existente, y cargar los datos de prueba a la BD. Lo anterior se hace mediante 2 scripts de python respectivamente, lo cual agiliza el proceso.
## Herramienta de tests (RobotFramework)
Con RobotFramework esta herramienta se realizan 2 ejecuciones, una para ejecutar el suite de pruebas de integración del backend y otra para ejecutar el suite de pruebas de sistema.
# 3. Reporte de resultados