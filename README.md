# Jardín de Rosas

Jardín de rosas en primera persona hecho en three.js, en un solo archivo HTML.
Se camina por un sendero de grava que serpentea sobre una colina con un árbol
en la cima, bajo un sol bajo de hora dorada.

## Cómo correrlo

Necesita un servidor HTTP — `file://` bloquea la carga del audio.

```bash
python3 -m http.server 8137
```

Luego abre `http://localhost:8137/index.html`.

## Controles

| Acción | Teclado | Mando | Táctil |
|---|---|---|---|
| Moverse | WASD o flechas | Stick izquierdo o D-pad | Joystick izquierdo |
| Mirar | Mouse | Stick derecho | Arrastrar a la derecha |
| Correr | Shift | L3 | Empujar el joystick al tope |
| Respiración guiada | B | X | Botón "Respirar" |
| Relajación progresiva | R | Y | Botón "Relajar" |
| Calmar la ira | C | LB | Botón "Calmar la ira" |
| Silenciar música | M | B | — |

Las teclas 1 a 5 encienden y apagan niebla, bloom, rayos de luz, polvo y cielo,
para aislar capas de atmósfera al ajustar el aspecto.

## Ejercicios

Tres prácticas guiadas, cada una con un disco que marca el ritmo frente a la cámara.

- **Respiración diafragmática** en ritmo 4-4-6: inhalar 4s, sostener 4s, exhalar 6s.
- **Relajación muscular progresiva**, la abreviación de siete grupos de Bernstein
  y Borkovec del protocolo de Jacobson, con 5s de tensión y 10s de distensión por
  grupo. El orden es fijo: brazo dominante, brazo no dominante, cara, cuello,
  tronco, pierna dominante, pierna no dominante.
- **Calma para un momento de ira**: tres ciclos de respiración con exhalación
  prolongada (4s dentro, 8s fuera — lo que baja la activación es que la
  exhalación dure el doble, no respirar más hondo), seguidos de anclaje sensorial
  5-4-3-2-1.

Son prácticas comunes de regulación emocional. No sustituyen tratamiento.

## Cómo está hecho

Un solo `index.html` sin build ni dependencias instaladas — three.js entra por
importmap desde unpkg. Todas las texturas se pintan en canvas al cargar, así que
no hay assets de imagen: pasto, grava, corteza, follaje y pétalos.

- Terreno: montículo gaussiano; sendero, rosas, pétalos y cámara muestrean la
  misma función `heightAt`.
- Rosas: 7500 plantas instanciadas, cada flor con tres verticilos de pétalos
  curvados sobre un capullo. El viento se calcula en el vertex shader con la
  amplitud tomada de la altura sobre el terreno, para que tallo, hoja y flor de
  una misma planta se doblen igual y no se separen.
- Árbol: ramificación recursiva de cuatro niveles fusionada en una geometría,
  con copa de blobs deformados por ruido.
- Atmósfera: bloom, grado cálido con viñeta, rayos de luz aditivos y polvo en
  suspensión.

## Créditos

Modelo de rosa, árbol, terreno y shaders: propios.
three.js bajo licencia MIT.
