\# Mi Proyecto Web



Proyecto web sencillo hecho solo con HTML para la Tarea 1 del módulo profesional optativo de ASIR. Sirve para practicar el control de versiones con Git y GitHub: repositorio local y remoto, trabajo con ramas, Pull Requests y documentación en Markdown.



\## Índice



\- \[Instalación](#instalación)

\- \[Estructura](#estructura)

\- \[Mejoras](#mejoras)

\- \[Control de versiones](#control-de-versiones)



\## Instalación



1\. Clona el repositorio:



&#x20;  ```bash

&#x20;  git clone https://github.com/cesarsantin/repositorio-asir.git

&#x20;  ```



2\. Entra en la carpeta del proyecto:



&#x20;  ```bash

&#x20;  cd repositorio-asir

&#x20;  ```



3\. Abre `index.html` en el navegador, haciendo doble clic sobre él o con:



&#x20;  ```bash

&#x20;  start index.html

&#x20;  ```





\## Estructura



\- `index.html`: página principal del sitio web.

\- `.gitignore`: indica a Git qué archivos y carpetas no debe registrar. En este proyecto excluye la carpeta `.vscode/`, que guarda la configuración del editor.

\- `README.md`: documentación del proyecto.





\## Mejoras





\- \*\*Menú de navegación\*\* (rama `feature/menu`): menú con dos enlaces internos, "Inicio" e "Información", que llevan a sus apartados dentro de la página.

\- \*\*Tabla de información\*\* (rama `feature/tabla`): tabla con cabecera y tres filas que recogen las herramientas usadas en el proyecto (Git, GitHub y HTML) y para qué sirve cada una.



\## Control de versiones



\*\*Utilidad de Git:\*\* Git guarda el historial de cambios de un proyecto. Cada commit es una "foto" del proyecto en un momento dado, así que puedo ver qué cambió, cuándo y por qué, y volver a una versión anterior si algo falla.



\*\*Diferencia entre Git y GitHub:\*\* Git es el programa que gestiona las versiones en mi ordenador. GitHub es un servicio web que guarda una copia del repositorio en internet para tenerlo a salvo, compartirlo y colaborar con otras personas mediante herramientas como los Pull Requests.



\*\*Ventajas de trabajar con ramas:\*\* las ramas permiten desarrollar cada mejora por separado sin tocar la rama `main`, que siempre tiene una versión que funciona. Cuando la mejora está terminada y revisada, se fusiona con `main`. Así se pueden probar cambios sin riesgo y organizar mejor el trabajo.

