# RUBIX 3D

Cubo tipo Rubik NxN en 3D. Un solo archivo HTML, sin build, sin dependencias
más allá de three.js por CDN.

**Jugar:** https://USUARIO.github.io/rubix3d/

## Qué hay dentro

- **Motor lógico real** (`CubeEngine`): cada pieza guarda posición y orientación.
  No se pintan colores. Las mezclas parten del cubo resuelto y aplican solo
  giros legales, así que siempre tienen solución.
- **Render instanciado**: 7 draw calls sin importar el tamaño del cubo.
  Un 7x7 (218 piezas) cuesta lo mismo que un 2x2.
- **Gestos con seguimiento continuo**: la capa gira siguiendo el dedo y ajusta
  a 90 grados al soltar. Bajo 45 grados, vuelve atrás.
- Tamaños 2x2 a 7x7, cronómetro, récords por tamaño, deshacer, 5 ambientes,
  sonido sintetizado, vibración háptica y calidad adaptativa.

## Controles

| Gesto | Acción |
|---|---|
| Deslizar sobre el cubo | Girar esa fila o columna |
| Deslizar sobre el fondo | Orbitar la cámara |
| Dos dedos | Orbitar y zoom |
| Doble toque | Centrar la cámara |

## Estructura del código

Cinco capas, cada una ignora a la de arriba:

1. `CubeEngine` — estado de las piezas. JavaScript puro, sin gráficos.
   Portable a C# casi 1:1 si el proyecto migra a Unity.
2. Escena — three.js instanciado. Lee el estado y lo dibuja.
3. Entrada — traduce gestos a movimientos.
4. Juego — cronómetro, estadísticas, feedback.
5. UI — DOM.

## Pruebas del motor

El motor está validado en tamaños 2x2 a 7x7: conteo de piezas, cuatro giros
iguales devuelven la identidad, una secuencia aleatoria seguida de su inversa
restaura el estado, no hay solapamiento de posiciones y las normales de cada
sticker siguen apuntando hacia afuera tras cualquier mezcla.

## Pendiente

Solver y sistema de pistas, tutorial interactivo, logros y economía.
Van después de confirmar que el juego se siente bien.
