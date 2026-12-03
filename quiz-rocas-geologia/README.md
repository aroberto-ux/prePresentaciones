# Quiz de identificación de rocas · Muestra de mano

Quiz interactivo en un solo archivo HTML para practicar la identificación de rocas en **muestra de mano**, pensado para un curso universitario de geología (en español).

## Cómo usarlo

Descarga `quiz-rocas.html` y **ábrelo con doble clic** en cualquier navegador. Funciona **sin conexión**: todo el HTML, CSS y JavaScript está en ese único archivo, sin librerías externas.

## Qué incluye

- 32 rocas (12 ígneas, 10 sedimentarias, 10 metamórficas), una pregunta por roca.
- 4 opciones por pregunta: la correcta y 3 distractores con los que realmente se confunde.
- Pista opcional, explicación con el rasgo diagnóstico y cómo se distingue de cada distractor.
- Puntaje (1 / 0,5 con pista / 0), barra de progreso, orden aleatorio.
- Modos de partida: todas, rápida (10), o por grupo (ígneas / sedimentarias / metamórficas).
- Pantalla final con puntuación, exactitud, lista de falladas y "repetir solo las falladas".
- Teclado: `1`–`4` responden, `P` pista, `Enter` avanza, `Esc` cierra la foto ampliada.

## Estado de las fotos

Las 32 imágenes son **placeholders neutros** (no revelan la respuesta). Para usarlo como evaluación real hay que incorporar fotos de muestra de mano con licencia libre (CC BY, CC BY-SA o dominio público) y registrar su crédito.

- Cómo añadir cada foto: reemplaza el campo `img` de la pregunta en `quiz-rocas.html` por `data:image/jpeg;base64,...` y completa el campo `credito`.
- `fotos-usadas.md` contiene la tabla de inventario y créditos lista para completar.
