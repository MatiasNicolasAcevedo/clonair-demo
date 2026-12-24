# Demo de Clonair

**[Abrir la demo](https://matiasnicolasacevedo.github.io/clonair-demo/)**

Clonair es un clon de Airbnb hecho para práctica y portfolio, sin fines comerciales ni relación con Airbnb. En la demo se puede buscar un alojamiento, reservarlo y publicar uno propio, entrando en un clic como huésped, anfitrión o administrador.

**Todo es simulado.** La demo es solo la app React: las propiedades, los usuarios y las respuestas de la API viven en tu navegador, no se envían a ningún servidor y no se cobra nada.

## Dónde está el código

En [c15-33-ft-java-react](https://github.com/MatiasNicolasAcevedo/c15-33-ft-java-react): la app, la API real con Spring Boot, los tests y la documentación.

Este repositorio solo tiene [el workflow](.github/workflows/publish.yml) que baja ese código, construye la demo, la prueba y la publica: todos los días, a mano desde Actions o al cambiar la rama `main` de acá. El original del workflow y su explicación están en [`docs/demo-repo/`](https://github.com/MatiasNicolasAcevedo/c15-33-ft-java-react/tree/main/docs/demo-repo).
