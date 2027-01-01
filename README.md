# WebSimple

Ejercicio de clase de maquetación web: reproducir en poco tiempo la portada de un centro educativo a partir de capturas de pantalla. Solo usa HTML y CSS, sin JavaScript ni dependencias.

El código está muy comentado porque era un requisito del ejercicio.

## Contenido de la página

- Cabecera con el logotipo y un menú de navegación.
- Mosaico central de seis bloques: matrícula, oferta educativa, proyectos, Erasmus, quiénes somos y proyecto CARMENTA.
- Columna lateral con un buscador y dos imágenes informativas.
- Pie con enlaces a redes sociales.

## Técnicas utilizadas

| Técnica | Dónde se aplica |
| --- | --- |
| CSS Grid | Mosaico central, de 4 columnas y 5 filas |
| Flexbox | Menú, contenedor principal, contenido de los bloques y pie |
| Media query | Por debajo de 1000 px se oculta la columna lateral y el menú pasa a vertical |
| `:hover` y `:focus` | Enlaces, imágenes, botón y campo de búsqueda |

## Uso

Abra `code/index.html` en un navegador. No hay que instalar ni compilar nada.

## Estructura

```text
code/
├── index.html          Página principal
├── pages/page1.html    Destino del formulario de búsqueda
├── CSS/style.css       Estilos
└── img/                Logotipo, fotografías e iconos
```

## Alcance

Es un ejercicio de maquetación, no un sitio funcional. Los enlaces del menú, los bloques y las redes sociales no llevan a ningún destino, y el buscador abre siempre la misma página de ejemplo.
