1. Repaso tiene ahora una portada
- Muestra cuántas tarjetas te tocan hoy, cuántas son de cada tipo (vocabulario, phrasal verbs, idioms) y el tiempo aproximado. La acción principal es "Empezar repaso mixto".
- Al lado están los mazos por tipo, por si quieres practicar solo uno. Si un mazo está vacío, lleva a Expresiones para llenarlo.
- Dentro de un mazo, la flecha te devuelve a la portada. Cada mazo tiene su propia dirección (/review?mazo=phrasal), así que el botón "atrás" del navegador funciona.

2. Ejercicios que se vuelven más difíciles según lo bien que conoces la tarjeta

┌───────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────┬─────────────────────────────────────────────────┐
│ Aciertos seguidos │                                           Phrasal verbs                                           │                     Idioms                      │
├───────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┤
│ 0–1               │ Elige la partícula que falta en la frase (entre partículas del mismo verbo, con pista en español) │ Elige el significado entre 3 definiciones       │
├───────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┤
│ 2–3               │ Elige el phrasal verb que corresponde a una definición                                            │ Elige el idiom que corresponde a una definición │
├───────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┤
│ 4 o más           │ Recordarlo sin opciones, como el vocabulario                                                      │ Igual                                           │
└───────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────┴─────────────────────────────────────────────────┘

- Se responde con el ratón o con las teclas 1 a 4, y se califica con los botones de siempre.
- Si fallas, la tarjeta vuelve al primer nivel.
- El vocabulario funciona exactamente igual que antes.

3. El explorador muestra tu progreso por familia
Cada partícula tiene un color: sin añadir, aprendiendo (ámbar) o dominado (verde, a partir de 4 aciertos seguidos). Debajo aparece un resumen, por ejemplo "give: 0 de 5 dominados · 1 aprendiendo".

4. Enlace desde las unidades
Cuando una palabra del vocabulario de una unidad es un phrasal verb que existe en Expresiones (por ejemplo, "turn off" o "pick up"), aparece un enlace a su familia, con esa partícula ya seleccionada. Lo he puesto en dos sitios:
- En el paso de vocabulario de la lección, abre en una pestaña nueva para no perder la lección a medias.
- En la ficha de estudio de la unidad, abre en la misma pestaña.

Lo que corregí al probarlo
- "spill the beans" y "let the cat out of the bag" significan casi lo mismo y podían salir juntos como opciones, con dos respuestas válidas. He añadido el campo similar en el JSON de idioms para que esos pares nunca salgan juntos.
- Las definiciones largas salían centradas; ahora van alineadas a la izquierda.

Cómo lo he comprobado
- Tests nuevos en Go para los ejercicios: que la partícula se puede quitar de todos los ejemplos, que hay 3 o 4 opciones sin repetir, que las opciones no cambian al recargar y lo de los idioms parecidos. Todos pasan, y el frontend compila.
- En el navegador probé con un usuario de prueba: la portada, las tarjetas de elegir partícula, elegir phrasal verb y elegir significado, los colores del explorador y los dos enlaces desde la unidad.
- Para iniciar sesión usé la API directamente, porque el formulario tenía tu email recordado y el autocompletado del navegador se metió en medio. No envié nada con tus datos. Después cerré la sesión y borré el usuario de prueba.

Para la revisión del contenido con tu PDF
- Ejemplos de phrasal verbs: cada ejemplo tiene que contener la partícula literalmente; un test lo comprueba.
- Idioms de significado parecido: hay que marcarlos en similar.
- Situaciones: el ejercicio de "situación" de la propuesta necesita una situación escrita para cada idiom; si el PDF las trae, lo añadimos entonces.

Ha aparecido una carpeta assets/ sin seguimiento en git que no es mía (¿quizá el PDF?); no la he tocado. Cuando quieras, pásame el PDF