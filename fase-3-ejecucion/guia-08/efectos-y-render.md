# GA8-220501084-AA1 — Efectos y render (EV01 a EV07)

**Tipo:** Producción · **Software:** Blender (partículas, composición, render EEVEE), DaVinci Resolve / Fusion (tracking y motion graphics), Audacity (sonido)

## EV01 — Video de efectos de partículas

| Efecto | Plano | Configuración en Blender |
|---|---|---|
| Burbujas «sin voz» | P12, P18 | Emisor en la boca de Iara; 40 partículas/s; vida 48 f; gravedad −0,2 (suben); tamaño aleatorio 0,3 – 1 |
| Ondas de canto | P26 | 6 anillos emitidos cada 6 f, escala 1 → 4, opacidad 1 → 0, color `#F5A65B` |
| Luciérnagas | P28 | 150 partículas; movimiento *Brownian* 0,5; material emisivo amarillo |

## EV02 — Efectos ambientales

| Efecto | Uso en el corto | Técnica |
|---|---|---|
| Lluvia | Transición sec. 5 → 6 | Partículas en línea con *motion blur*; salpicaduras al contacto con el agua |
| Fuego | Fogón en casa de Rosa (sec. 4) | Animación tradicional de 8 dibujos en ciclo + brillo (*glow*) |
| Frío / neblina | Amanecer (sec. 1) | Capas de niebla con textura de ruido animada |
| Agua | Todo el corto | Ondas con *Wave modifier*, reflejos con máscara, cáusticas bajo el agua |
| Nieve | No aplica a la Amazonía: se entrega como prueba técnica aparte | Partículas lentas con viento lateral |
| Nubes | Cielos | Planos con ruido y desplazamiento lento |

## EV03 — Cámara tracking

Prueba: grabar con el celular un plano del agua de un río o lago real, hacer el *tracking* en Blender (*Movie Clip Editor → Track → Solve Camera Motion*) o en Fusion (*Planar Tracker*) e integrar a Iara saltando dentro del video. Mínimo 8 puntos de seguimiento con error de solución menor a 0,5 px.

## EV04 — Representación auditiva de efectos ambientales

| Efecto visual | Sonido | Fuente |
|---|---|---|
| Lluvia | Lluvia sobre hojas y agua | Grabación propia o Freesound (CC0) |
| Agua | Salpicaduras, burbujas | Foley: agua en un balde, pitillo en un vaso |
| Viento | Viento entre árboles | Freesound (CC0) |
| Fuego | Crepitar | Foley: arrugar papel celofán |
| Selva | Pájaros, insectos, ranas | Freesound (CC-BY, citar) |

Mezcla en Audacity o Fairlight (DaVinci) con ambientes a −20 dB, efectos a −12 dB y música a −16 dB.

## EV05 — Escenas iluminadas (archivo fuente)

| Secuencia | Luz clave | Luz de relleno | Contraluz | Ambiente |
|---|---|---|---|---|
| 1 Amanecer | Sol bajo, naranja, lateral | Cielo cian, 30 % | Halo cálido en los delfines | Niebla volumétrica |
| 3 La red | Rayos cenitales fríos | Mínima | — | Partículas en suspensión |
| 6 El canto | Atardecer coral | Violeta | Fuerte, rim light en Iara | Ondas emisivas |
| 7 Liberación | Linternas puntuales cálidas | Luna azul | — | Reflejos en el agua |

En Blender EEVEE: activa *Bloom*, *Soft Shadows* y *Volumetrics*; guarda la iluminación de cada secuencia como colección enlazable.

## EV06 — Motion graphics

- Títulos animados de apertura «Iara y el río que canta» con letras que ondulan como agua.
- Ondas de sonido gráficas durante el canto.
- Créditos finales con iconos de reciclaje y el dato «El delfín rosado está En Peligro (UICN)».
- Herramienta: Fusion en DaVinci Resolve (*Text+*, *Follow*, *Shape*).

## EV07 — Render final de una escena

| Parámetro | Valor |
|---|---|
| Escena | Secuencia 6 «El canto» (P24 – P27, 17 s, 408 fotogramas) |
| Motor | Blender EEVEE |
| Resolución | 1920×1080 al 100 % |
| Salida | Secuencia PNG 16 bits RGBA → composición → MP4 H.264 |
| Muestras | 64 |
| Tiempo estimado | 408 f × 45 s ≈ 5,1 horas (ver ecuación de la guía 03) |

Renderiza a secuencia de imágenes (no directo a video) para poder retomar el render si se interrumpe.
