# Mi Proyecto Web

Proyecto web sencillo hecho solo con HTML para la Tarea 1 del módulo profesional optativo de ASIR. Sirve para practicar el control de versiones con Git y GitHub: repositorio local y remoto, trabajo con ramas, Pull Requests y documentación en Markdown.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

1. Clona el repositorio: `git clone https://github.com/cesarsantin/repositorio-asir.git`
2. Entra en la carpeta del proyecto: `cd repositorio-asir`
3. Abre `index.html` en el navegador, haciendo doble clic sobre él o con `start index.html`.

No hace falta instalar nada más.

## Estructura

- `index.html`: página principal del sitio web.
- `.gitignore`: indica a Git qué archivos y carpetas no debe registrar. En este proyecto excluye la carpeta `.vscode/`, que guarda la configuración del editor.
- `README.md`: documentación del proyecto.

No hay subcarpetas publicadas.

## Mejoras

Cada mejora se ha hecho en su propia rama y se ha incorporado a `main` mediante un Pull Request fusionado con *Create a merge commit*.

- **Menú de navegación** (rama `feature/menu`): menú con dos enlaces internos, "Inicio" e "Información", que llevan a sus apartados dentro de la página.
- **Tabla de información** (rama `feature/tabla`): tabla con cabecera y tres filas que recogen las herramientas usadas en el proyecto (Git, GitHub y HTML) y para qué sirve cada una.

## Control de versiones

**Utilidad de Git:** Git guarda el historial de cambios de un proyecto. Cada commit es una "foto" del proyecto en un momento dado, así que puedo ver qué cambió, cuándo y por qué, y volver a una versión anterior si algo falla.

**Diferencia entre Git y GitHub:** Git es el programa que gestiona las versiones en mi ordenador. GitHub es un servicio web que guarda una copia del repositorio en internet para tenerlo a salvo, compartirlo y colaborar con otras personas mediante herramientas como los Pull Requests.

**Ventajas de trabajar con ramas:** las ramas permiten desarrollar cada mejora por separado sin tocar la rama `main`, que siempre tiene una versión que funciona. Cuando la mejora está terminada y revisada, se fusiona con `main`. Así se pueden probar cambios sin riesgo y organizar mejor el trabajo.
