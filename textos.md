He reescrito los cuatro juegos como repasos para el examen de nivel. Ahora son unas 10 veces más largos y usan el formato del examen: «Escribe la palabra que falta. Si hay una palabra entre paréntesis, úsala en la forma correcta.». Pasan todos los tests, y en el navegador he jugado A Weekend in London fallando a propósito para ver la pantalla final. Los otros tres solo los ha comprobado la validación y nadie los ha jugado en pantalla.

Los juegos

┌───────────────────────────────┬────────────────────────────┬───────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────┐
│             Juego             │           Antes            │         Ahora         │                                           Temas del examen                                            │
├───────────────────────────────┼────────────────────────────┼───────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ A1 · Priya's Long Day         │ 4 párrafos, 18 huecos      │ 6 párrafos, 38 huecos │ 11: present simple, frecuencia, there is/some/any, preguntas, in/on/at, a/an/those, 's, conectores…   │
├───────────────────────────────┼────────────────────────────┼───────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ A2 · Sam's Terrible Saturday  │ 4 párrafos, 16 huecos      │ 7 párrafos, 42 huecos │ 8: past simple y continuous, used to, cantidades, adverbios de modo, present simple/continuous…       │
├───────────────────────────────┼────────────────────────────┼───────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ A2 · Shopping at Cabot Circus │ 4 párrafos, 12 huecos      │ 7 párrafos, 32 huecos │ 6: phrasal verbs, cantidades (too, enough, both, a little), past simple, used to, posesivos…          │
├───────────────────────────────┼────────────────────────────┼───────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Lab · A Weekend in London     │ 3 frases largas, 11 huecos │ 6 párrafos, 31 huecos │ 13: casi todo A2 hasta «A Day in London» (present perfect, will, might, question tags, superlativos…) │
└───────────────────────────────┴────────────────────────────┴───────────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────┘

Lo que garantiza el backend (si un juego no cumple, no arranca)
- Longitud mínima: 5 párrafos y 24 huecos en A1, 6 párrafos y 30 huecos en A2, y 32 huecos de B1 a C1.
- Un tema por hueco: cada hueco lleva el tema del temario del examen que practica.
- Solo lo ya estudiado: cada juego va atado a una unidad, y todos sus temas tienen que enseñarse en esa unidad o antes.

Lo que ve el alumno
- Al terminar aparece «Qué repasar para el examen»: los temas en los que ha fallado, con su puntuación y enlaces a las unidades, como en el resultado del examen.
- Para eso he sacado esa lista de la pantalla del examen a un componente compartido.

Un cambio en el desbloqueo: he aplicado la opción D de docs/club.md, que no me habías confirmado. Una actividad atada a una unidad ya no sale antes de ella. La necesitaban los juegos: antes Priya's Long Day podía salir en la unidad 5, antes de que se enseñaran los adverbios de frecuencia. Ahora sale con «Priya's Shifts», y Happy con su checkpoint. Si prefieres el comportamiento anterior, se quita en una línea.

Para cuando añadas los juegos de los libros
- Cada hueco necesita en tags uno de los temas del syllabus de backend/data/exams/<nivel>.json, y el juego necesita after_unit. Si falta algo, el arranque dice qué.
- El README (sección del Club) y docs/club.md ya lo explican.
- De B1 a C1 todavía no hay ningún juego.

Los textos los he escrito yo siguiendo la biblia de la historia. Conviene que les eches un ojo, sobre todo a las respuestas alternativas que acepta cada hueco.

No he hecho commit, porque en README.md y docs/levels/README.md hay cambios tuyos sin subir. ¿Lo subo todo junto o solo lo mío?