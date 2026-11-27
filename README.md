# Aula Virtual 3D

Proyecto experimental de programación asistida por inteligencia artificial para diseñar maquetas digitales de espacios pedagógicos de Educación Inicial desde el navegador, con prioridad en dispositivos móviles.

## Alcance inicial

Una sola aplicación con un motor de edición compartido y dos proyectos independientes:

- Rincón pedagógico intercultural: plantilla de referencia de 5 × 4 m, pendiente de validación.
- Aula completa: dimensiones y distribución pendientes de confirmar.

Funciones previstas: edición de dimensiones, mobiliario y materiales, movimiento y giro de objetos, personalización, visualización tridimensional, guardado independiente y exportación de imágenes.

## Organización prevista

- `index.html`: entrada de la aplicación.
- `src/`: lógica común de edición y visualización cuando corresponda separar módulos.
- `assets/`: recursos gráficos y catálogo de objetos.
- `projects/`: plantillas y datos de los espacios pedagógicos.
- `docs/`: instrucciones y registro de pruebas.

## Publicación

GitHub Pages está configurado desde la rama `main`, en la raíz del repositorio. Dirección: https://ing-josaga.github.io/aula-virtual-3d/. El despliegue de la versión 0.1 debe verificarse.

## Estado

Versión 0.1: prototipo incorporado en `index.html`, con dos plantillas editables, vista ortográfica, catálogo de 12 objetos, guardado local, respaldo JSON y exportación PNG. Pendientes: pruebas de navegador y de dispositivos móviles antes de considerarse listo para su uso. Las dimensiones del aula completa (7 × 6 m) son referenciales. La realidad virtual inmersiva queda fuera del alcance inicial.

Proyecto independiente del observatorio Chira-Piura.
