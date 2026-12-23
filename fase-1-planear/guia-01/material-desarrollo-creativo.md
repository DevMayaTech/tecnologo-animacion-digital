# Material de formación — Desarrollo creativo (CF1)

Resumen de estudio de los 5 temas del material de formación de la Fase 1, aplicado al corto «Iara y el río que canta».

**Fuente:** OVA *Desarrollo creativo*, SENA, programa 513601 ([tema 1](https://zajuna.sena.edu.co/Repositorio/Titulada/institution/SENA/Arte/513601/Contenido/OVA/AP1/CF1/index.html#/curso/tema1) · [tema 2](https://zajuna.sena.edu.co/Repositorio/Titulada/institution/SENA/Arte/513601/Contenido/OVA/AP1/CF1/index.html#/curso/tema2) · [tema 3](https://zajuna.sena.edu.co/Repositorio/Titulada/institution/SENA/Arte/513601/Contenido/OVA/AP1/CF1/index.html#/curso/tema3) · [tema 4](https://zajuna.sena.edu.co/Repositorio/Titulada/institution/SENA/Arte/513601/Contenido/OVA/AP1/CF1/index.html#/curso/tema4) · [tema 5](https://zajuna.sena.edu.co/Repositorio/Titulada/institution/SENA/Arte/513601/Contenido/OVA/AP1/CF1/index.html#/curso/tema5)). Este documento es un resumen propio; consulta el OVA para el contenido completo, los videos y las actividades interactivas.

---

## 1. Historia de la animación

La necesidad de representar el movimiento es anterior al cine: el arte rupestre (hace unos 30.000 años), las vasijas griegas y las 110 columnas del templo de Isis en Egipto, con la diosa en posiciones progresivas, ya sugerían acción en imágenes fijas (Williams, 2009).

### Precine: la ilusión del movimiento (siglo XIX)

| Año | Hito |
|---|---|
| 1824 | Peter Mark Roget plantea la «persistencia de la visión» (hoy refutada, pero origen de los instrumentos ópticos) |
| — | Taumatropo: disco con una imagen en cada cara que se combinan al girarlo |
| 1832 | Fenaquistiscopio: disco con rendijas y otro con dibujos en secuencia |
| — | Zoótropo: tambor con rendijas y una tira de dibujos en su interior |
| 1868 | Flipbook: bloc de dibujos que se hojea rápidamente |
| 1872 | Eadweard Muybridge fotografía el galope de un caballo por encargo de Leland Stanford |
| 1879 | Émile Reynaud inventa el praxinoscopio y crea secuencias en tiras transparentes |

### Hitos de la animación (1896 – 2016)

```mermaid
timeline
    title Hitos de la historia de la animación (según el OVA)
    section Pioneros
        1906 : Humorous Phases of Funny Faces (Blackton y Edison)
        1908 : Fantasmagorie (Émile Cohl), primera película totalmente animada
        1910 : La bella Lukanida (Starevich), primera animación con marionetas
        1911 : Little Nemo in Slumberland (Winsor McCay)
        1914 : Gertie el dinosaurio, primer protagonista con personalidad
        1916 : Patente del rotoscopio (Max Fleischer)
        1926 : Las aventuras del príncipe Achmed (Lotte Reiniger), siluetas
    section Edad de oro
        1928 : Steamboat Willie, sonido sincronizado
        1932 : Flowers and Trees, primer corto en Technicolor
        1937 : Blancanieves, primer largometraje en Technicolor con sonido
        1952 : Neighbours (Norman McLaren), pixilación
    section Televisión y nuevas escuelas
        1960 : Los Picapiedra
        1963 : Astro Boy abre el camino al anime
        1974 : Heidi (Miyazaki y Takahata)
    section Era digital
        1986 : Luxo Jr. (John Lasseter)
        1989 : The Abyss, primer personaje totalmente 3D
        1995 : Toy Story, primer largometraje totalmente digital
        2001 : El viaje de Chihiro
        2002 : Gollum, captura de movimiento
        2006 : Disney adquiere Pixar
        2016 : Historia de un oso (Chile), primer Oscar latinoamericano
```

### Preguntas de repaso

1. ¿Qué principio óptico, hoy refutado, dio origen a los juguetes ópticos del siglo XIX?
2. ¿Qué diferencia a *Humorous Phases of Funny Faces* (1906) de *Fantasmagorie* (1908)?
3. ¿Por qué *Gertie el dinosaurio* es un hito para la animación de personajes?
4. ¿Qué técnicas aportaron Fleischer (rotoscopio) y McLaren (pixilación)?
5. ¿Qué cambió en la industria con *Toy Story* (1995)?

**Aplicación:** el corto de Iara retoma la tradición del 2D de recortes (cut-out) y la animación de siluetas, pero digitalizada.

---

## 2. Técnicas de animación

| Familia | Técnica | Característica | Ejemplo citado en el OVA |
|---|---|---|---|
| Tradicional o clásica | Animación cuadro a cuadro | Cada fotograma se dibuja a mano; 1 s = 24 fotogramas | Disney y la cámara multiplano |
| | Rotoscopia | Se calca un video real y se estiliza | *Take On Me* (A-ha) |
| Stop motion | Marionetas (*puppet*) | Muñecos articulados en escenografía | *Kubo and the Two Strings*, *ParaNorman* |
| | Plastimación (*claymation*) | Figuras de arcilla o plastilina | *Fresh Guacamole* (PES) |
| | Recortes (*cut-out*) y siluetas | Piezas planas de papel o tela, a veces articuladas | |
| | Arena y pintura | Material sobre vidrio o mesa de luz | |
| | Pixilación | Personas y lugares reales fotografiados cuadro a cuadro | |
| Por computadora (CGI) | 2D digital | Poses clave + intercalado automático con marionetas 2D | *Tangled: la serie* |
| | Motion graphics | Animación de tipografía y gráficos | Créditos de *Psycho* |
| | 3D | Modelado, texturizado, rigging, animación, iluminación y render | |
| | Captura de movimiento | Datos de actores reales aplicados a personajes | |
| | Simulación | Física: gravedad, fluidos, tela, partículas | |

**Aplicación:** Iara usa **2D digital con rig** (guía 06) más **simulación de partículas** (guía 08).

---

## 3. Esquema de producción audiovisual

El OVA divide la producción en 5 etapas que pueden solaparse:

```mermaid
flowchart LR
    D[1. Desarrollo] --> P[2. Preproducción] --> PR[3. Producción] --> PO[4. Posproducción] --> DI[5. Distribución]
```

| Etapa | Actividades | Dónde está en este repo |
|---|---|---|
| 1. Desarrollo | Idea, investigación, premisa, storyline, argumento, sinopsis, tratamiento, desarrollo de personajes y escenarios, escaleta, guion literario y técnico, storyboard, maqueta de sonido, animática, referencias, plan de producción, presupuesto, pipeline, financiación, mercadeo, distribución, aspectos legales | Guías 01 – 04, 10 |
| 2. Preproducción | Desarrollo visual, diseño de personajes, escenarios y props, dibujos estructurales, rigging, grabación de diálogos | Guías 05 – 06 |
| 3. Producción | Layout, blocking, spline, pulido, efectos, animática 2 (playblast), clean-up, sonido ambiente y música | Guías 07 – 08 |
| 4. Posproducción | Composición, foley, edición, mezcla de sonido, corrección de color, gráficos, render | Guías 08 – 09 |
| 5. Distribución | Mercadeo, festivales, mercados, preestrenos, eventos, exhibición | Guías 09 – 10 |

---

## 4. Esquemas de narración

### Elementos básicos de una historia

**Trama** (cómo se relatan los hechos) · **Conflicto** (obstáculos del protagonista) · **Personajes** (quienes actúan) · **Escenario** (el mundo de la historia).

### Modelo aristotélico y paradigma de tres actos

| Acto | Función | En «Iara y el río que canta» |
|---|---|---|
| I. Planteamiento | Quién, dónde, circunstancias; termina con el primer punto de giro | Iara y Nayra cantan en el lago → la red atrapa a Nayra y Iara pierde la voz |
| II. Confrontación | Obstáculos crecientes; termina con el segundo punto de giro | Iara pide ayuda a Tomás y Rosa; Tomás rema pero no encuentran a Nayra → al atardecer Iara recuerda a su madre cantándole |
| III. Resolución | Clímax y desenlace | Iara canta, guía a la comunidad y Nayra es liberada |

El OVA analiza *Tierra de osos* (Disney) como ejemplo de esta estructura.

### El viaje del héroe (Campbell / Vogler)

| Etapa | En el corto (secuencia del guion) |
|---|---|
| 1. Mundo ordinario | Iara y Nayra cantan en el lago al amanecer (1) |
| 2. Llamada a la aventura | Nayra queda atrapada en la red (3) |
| 3. Rechazo de la llamada | Iara intenta cantar pero el miedo le quita la voz (3) |
| 4. Encuentro con el mentor | La abuela Rosa entiende las burbujas y le da el remo a Tomás (4) |
| 5. Cruce del umbral | Tomás rema hacia el lago siguiendo a Iara (5) |
| 6. Pruebas, aliados y enemigos | Tomás es su aliado; las raíces inundadas y el sol que baja son obstáculos (5) |
| 7. Acercamiento a la caverna | No encuentran a Nayra y llega el atardecer (5 – 6) |
| 8. La gran prueba | Iara recuerda a su madre cantándole y enfrenta su miedo (6) |
| 9. Recompensa | Iara recupera la voz (6) |
| 10. Camino de regreso | El canto guía a la comunidad en canoas (6) |
| 11. Resurrección | Liberación de Nayra, que vuelve a cantar con Iara (7) |
| 12. Retorno con el elixir | Días después: río limpio y la red convertida en canasta (8) |

---

## 5. Creación y diseño de personajes

### Recomendaciones del OVA

- Darle **conflictos**: un personaje sin dificultades es plano.
- Darle una **motivación** u objetivo, aunque no la tenga clara.
- **Evitar estereotipos** salvo que la historia los necesite.
- **Empezar de nuevo** si el personaje no funciona.
- Construir **paso a paso**, de lo básico a lo complejo.
- Usar los **12 arquetipos de Jung** como apoyo, sin limitarse a uno.

### Arquetipos en el corto

| Personaje | Arquetipo principal | Arquetipo secundario |
|---|---|---|
| Iara | Inocente → Héroe | Creador (el canto) |
| Nayra | Cuidador | Sabio |
| Tomás | Explorador | Amigo (hombre común) |
| Abuela Rosa | Sabio | Cuidador |
| La Red | Sombra (antagonista simbólico) | — |

### Ficha de personaje (física, psicológica y sociológica)

| Aspecto | Iara |
|---|---|
| Físico | Delfín rosado joven (*Inia geoffrensis*), cuerpo rosa pálido que se intensifica con la emoción, ojos grandes, hocico largo y curvo |
| Psicológico | Alegre, curiosa, impulsiva; teme quedarse sola; sueña con cantar como su madre; fortaleza: perseverancia; debilidad: se bloquea ante el miedo |
| Sociológico | Vive en el lago Tarapoto, cerca de Puerto Nariño (Amazonas); hija de Nayra; la comunidad la conoce por su canto |

Usa esta misma ficha para Nayra, Tomás y Rosa. Los diseños visuales se desarrollan en la [guía 05](../../fase-3-ejecucion/guia-05/README.md).

---

## Referencias citadas en el OVA

- Thomas, F., & Johnston, O. (1981). *The Illusion of Life: Disney Animation*. Abbeville Press.
- Williams, R. (2009). *The Animator's Survival Kit* (ed. ampliada). Faber & Faber.
