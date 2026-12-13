

Ahora el siguiente punto que estaba abierto:

2. Contenido que la home ya promete
- Idioms, phrasal verbs y English hacks. La home los presenta como disponibles, pero en la app solo hay phrasal verbs dentro de alguna lección (por ejemplo la del hotel en B1). Falta decidir:
  - si van dentro de las lecciones como un paso más o como una sección propia, con ruta y entrada en la barra;
  - cómo se guardan en el contenido JSON y cómo pasan a las tarjetas de repaso.
- Cuando exista ese contenido, conviene que los ejemplos de la home coincidan con él.

me gustaría que los idioms y los phasal vebs se pudieran entrenar en la sección de repaso 

```markdown
> ¿Expresiones es gratis o es parte del plan de pago? 
Es gratuito, de momento no me planteo un plan de pago.
> ¿Los idioms se añaden solos al repaso al verlos en una unidad, o siempre a mano? 
Empecemos a mano.
> ¿El nombre de la sección? 
«Expresiones»
> «English hacks» (el bloque amarillo de la home): ¿tercera pestaña de Expresiones o contenido dentro de las unidades?
Por ahora: tercera pestaña de Expresiones.

En el futuro quizás las tres partes tenga que tener referencia a la sección donde se explicaron o algo así, aun no lo tengo claro.


De momento no estoy planteándome el modo premium, porque no logro que la gente use la web, si funciona tendremos que hacer un repaso a las funcionalidades, quizás todo es gratis 1 mes y a partir de ahí empezamos a cobrar mes a mes o algo así. Puedes anotarlo en tu memoria.

```


3. Pendientes que surgieron antes
- Repaso: en una tarjeta nueva, "Difícil" y "Bien" dan los dos 1 día. Habría que diferenciarlos.
- Micrófono: el ejercicio de hablar con reconocimiento de voz no se ha probado de verdad. -> ya está probado y funciona!
- Vocabulario: te propuse pasar a minúsculas los términos de los JSON y no llegaste a responder. -> hazlo
- Dominio: fluently.bukios.com es provisional. Cuando cambies de dominio, en deploy/README.md está la lista de pasos (Google OAuth, APP_URL, textos legales…).
- Limpieza en local:
  - el contenedor viejo english-dev-db está parado pero sin borrar;
  - queda el usuario de prueba ui-settings@example.com en la base de datos local.

4. Mejoras que podrían tener sentido ahora
- Ajustes: objetivo diario y recordatorio por email del repaso (el envío de emails ya está montado), y elegir el nivel de inicio.
- Inicio: racha de días seguidos y estadísticas de repaso.
- Móvil: probar con calma la app en el teléfono, sobre todo las lecciones y el micrófono.


---
Perfecto, me pongo el sombrero de PM con experiencia en UX/UI. No voy a tocar código; solo te daré ideas, flujos y diseños (mockups en texto o una página visual navegable si te ayuda a verlo).

He revisado el proyecto para situarme. Esto es lo que tienes ahora:

- Fluently: una app para aprender inglés del A1 al C1, con React y Go, y el contenido en JSON por nivel.
- Pantallas: Home con hero jugable, registro y login (incluido con Google), verificación de email, Niveles, Unidad con el flujo de 7 pasos, Study, Review y Ajustes.
- Método: contexto, descubrimiento, gramática, práctica, producción, vocabulario y repaso con SRS.

¿Qué quieres añadir o qué es lo que no tienes claro cómo hacer? Puede ser algo concreto ("quiero que el usuario hable y se le corrija") o algo vago ("quiero que vuelvan cada día"). Las dos sirven.

Por si te ayuda a arrancar, estas son las áreas donde suelo ver más impacto en apps como la tuya:

1. Que vuelvan cada día: rachas, meta diaria de minutos o XP, recordatorios por email o push, y un "repaso de 5 minutos" en el dashboard.
2. Sensación de progreso: un mapa del camino por nivel, un test de nivel inicial para no empezar todos en A1, certificados o insignias al terminar un nivel, y estadísticas de palabras aprendidas.
3. Producción real: pronunciación con reconocimiento de voz y una nota, conversación con IA según el tema de la unidad, y escritura corregida con feedback.
4. Vocabulario personal: un "mi cuaderno" donde guardar palabras desde cualquier ejercicio, que alimente el SRS.
5. Monetización y freemium: qué es gratis y qué de pago, un paywall que no moleste y una prueba gratuita.
6. Social y competición: ligas semanales, retos con amigos y compartir logros.
7. Experiencia móvil: PWA instalable o modo offline, como paso antes de las apps nativas.

Dime qué te interesa o qué tienes en la cabeza. Para cada idea te haré:
- el problema que resuelve y para quién,
- el flujo de usuario paso a paso,
- un diseño de las pantallas clave (mockup en texto o una página visual),
- cómo implementarlo a grandes rasgos en tu stack, sin tocar nada,
- y una propuesta de MVP frente a la versión completa para que puedas ir por fases.