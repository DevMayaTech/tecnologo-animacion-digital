# Tecnólogo en Animación Digital — SENA

Este repositorio reúne el programa completo, organizado por fases, guías de aprendizaje y evidencias. Todas las evidencias se desarrollan sobre un único proyecto audiovisual: **«Iara y el río que canta»**, un cortometraje animado 2D sobre el delfín rosado del Amazonas.

## Estructura

```
00-informacion-general/        Programa, proyecto audiovisual y cronograma
fase-1-planear/                Guías 01, 02 y 03
fase-2-analisis/               Guía 04
fase-3-ejecucion/              Guías 05, 06, 07 y 08
fase-4-evaluacion/             Guías 09 y 10
```

Cada guía tiene su carpeta `guia-XX/` con un `README.md` (resumen y estado) y un archivo por evidencia, nombrado con su código oficial (por ejemplo `GA1-220501046-AA1-EV01.md`).

## Tipos de evidencia

| Marca | Significado |
|---|---|
| Documento | Evidencia escrita completa, lista para exportar a PDF o Word |
| Diagrama | Mapa, flujo o infografía en Mermaid o SVG |
| Guion | Video, audio o exposición: incluye guion, storyboard y pasos para grabarlo |
| Producción | Archivo de software (rig, render, animación): incluye especificación y paso a paso |
| Plantilla | Evidencia personal: completar con tus datos |
| Cuestionario | Prueba en plataforma: incluye guía de estudio |

## Software sugerido (libre)

- Dibujo e ilustración: Krita
- Animación 2D y rigging: OpenToonz o Blender (Grease Pencil)
- Composición y efectos: Blender, Natron
- Edición de video y sonido: DaVinci Resolve, Audacity
- Ofimática: LibreOffice o Google Workspace

## Exportar a PDF o Word

```bash
pandoc fase-1-planear/guia-01/GA1-220501046-AA3-EV01.md -o informe.docx
```
