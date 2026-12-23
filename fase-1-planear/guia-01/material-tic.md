# Material de formación: Tecnologías de la información y la comunicación (TIC)

Resumen de estudio de la síntesis del componente TIC (competencia 220501046, *Utilizar herramientas informáticas*), aplicado al proyecto «Iara y el río que canta». Apoya las evidencias [GA1-220501046-AA1-EV01](GA1-220501046-AA1-EV01.md), [GA1-220501046-AA2](GA1-220501046-AA2.md) y [GA1-220501046-AA3-EV01](GA1-220501046-AA3-EV01.md).

## Síntesis

Las TIC son herramientas base para tres propósitos: **gestionar**, **evaluar** y **mejorar** la información.

```mermaid
flowchart TD
    TIC[Tecnologías de la información y la comunicación] -->|herramientas base para| G[Gestionar la información]
    TIC -->|herramientas base para| E[Evaluar la información]
    TIC -->|herramientas base para| M[Aplicar mejora continua]

    G -->|incluye| SW[Software]
    G -->|incluye| OF[Ofimática]
    SW -->|se clasifica en| SW1[Sistema]
    SW --> SW2[Aplicación]
    SW --> SW3[Programación]
    OF -->|se categoriza en| OF1[Procesadores de texto]
    OF --> OF2[Hojas de cálculo]
    OF --> OF3[Presentación de diapositivas]
    OF --> OF4[Gestores de bases de datos]
    OF --> OF5[Herramientas de trabajo colaborativo]

    E -->|a través de| AI[Análisis informático]
    AI -->|tales como| AI1[Procesos estadísticos]
    AI --> AI2[Análisis de varianzas]
    AI --> AI3[Análisis de regresión]
    AI --> AI4[Histogramas]

    M -->|para| M1[Optimización de procesos]
    M --> M2[Mejoramiento del producto]
```

## Aplicación al proyecto

| Concepto | Qué es | En «Iara y el río que canta» |
|---|---|---|
| Software de sistema | Controla el equipo: sistema operativo, controladores, utilidades | Windows o Linux, controladores de la tableta gráfica y de la GPU para el render |
| Software de aplicación | Resuelve tareas del usuario | Krita, Blender, OpenToonz, DaVinci Resolve, Audacity |
| Software de programación | Crea otros programas | Scripts de Python en Blender para renombrar capas o lanzar renders por lotes |
| Procesador de texto | Documentos con formato | Guion literario y técnico, informes de las evidencias |
| Hoja de cálculo | Datos y fórmulas en celdas | Presupuesto, cronograma y cálculo de fotogramas y tiempo de render |
| Presentación | Diapositivas para exponer | Exposición del animatic (guía 04) y pitch del proyecto |
| Gestor de bases de datos | Organiza registros relacionados | Inventario de planos, assets y versiones (`IARA_<tipo>_<nombre>_v<NN>`) |
| Trabajo colaborativo | Edición y comunicación en equipo | Google Drive o OneDrive para compartir archivos, GitHub para este repositorio |
| Procesos estadísticos | Resumen de datos: media, mediana, desviación | Tiempo promedio de render por fotograma |
| Análisis de varianzas | Compara medias de varios grupos | ¿Cambia el tiempo de render entre las 8 secuencias? |
| Análisis de regresión | Relación entre variables | Tiempo de render en función del número de partículas o de capas |
| Histograma | Frecuencia de datos por rangos | Distribución de la duración de los 34 planos del storyboard |
| Optimización de procesos | Hacer lo mismo con menos tiempo o recursos | Plantillas de proyecto, nomenclatura de archivos, render en lotes |
| Mejoramiento del producto | Elevar la calidad del resultado | Ajustes tras la revisión del animatic y la prueba con público |

## Preguntas de repaso

1. ¿Qué diferencia hay entre software de sistema, de aplicación y de programación? Da un ejemplo de cada uno usado en el corto.
2. ¿Qué herramienta de ofimática usarías para calcular cuántos fotogramas tiene el corto (3 min a 24 fps)?
3. ¿Qué análisis informático mostraría qué secuencia tarda más en renderizar?
4. Propón una mejora de proceso y una mejora de producto para la producción del corto con apoyo de las TIC.

Fuente: síntesis del componente TIC del programa Tecnólogo en Animación Digital (SENA, Zajuna), redibujada como diagrama Mermaid.
