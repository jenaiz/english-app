TODO:
- login social: apple id y facebook

- Búsqueda de nuevo nombre y ajustar: metatags, imagen generada, descripción, etc. Generar nuevo icono para la web, y favicono


Tareas - Calendario:
- diseñar que lo siguiente a hacer no siempre es una unidad, se debe mezclar unidades con actividades, revisar un idiom, phasal verbs
- todo lo que hay en la web tiene que relacionarse
- las relacioens tienen que tener hooks con las notificaciones


- gamificación - diseñar
- notificaciones - diseñar


1. Search Console:
   - Dar de alta fluently.bukios.com y enviar https://fluently.bukios.com/sitemap.xml.
   - Para verificar que el dominio es tuyo hace falta un registro DNS o subir un fichero, así que necesita tu cuenta.
   - Como el dominio es temporal, cuando cambies al definitivo habrá que hacer el cambio de dirección. Es el paso 9 de deploy/README.md.
2. GA4: marcar today_completed y pack_completed como eventos clave.
   - GA4 solo deja hacerlo cuando ya ha recibido el evento, así que hay que esperar a que alguien complete un "Hoy" y un pack en producción.
   - Basta con que lo hagas tú una vez y esperes unas horas.

Mejoras que salieron en este chat (opcionales)
3. Fichas que no existen devuelven HTTP 200. /expresiones/idioms/no-existe enseña la página de "no encontrado", pero el servidor responde 200, no 404. Google puede tratarlas como "soft 404". Se arregla en nginx.conf para que esas rutas devuelvan un 404 de verdad.
4. Páginas índice para buscadores. /expresiones/idioms y /expresiones/phrasal-verbs con la lista completa, para búsquedas como "idioms en inglés más usados" y para enlazar mejor las 233 fichas.
5. Ilustraciones de los idioms: idea a más largo plazo.


- http://localhost:5173/units/lab_showcase?level=A1&step=5 abre match_pairs


# Actividades
Pendiente
1. Canciones y vídeos de verdad. No he podido sacar subtítulos ni tiempos fiables (yt-dlp no está instalado). Solo hay dos actividades de laboratorio, visibles únicamente en dev: Rick Astley con tiempos aproximados y Ken Robinson con una transcripción inventada. Instala yt-dlp con brew install yt-dlp, dime qué canciones y charlas quieres y las monto con go run ./cmd/subs. Si no tienen subtítulos, uso la página dev /club/dev/timing.
2. Tus libros. El formato de verb_cloze ("She ___ (go) home." con sus respuestas) es provisional. Cuando me pases ejemplos lo ajusto.
3. Licencia de TED. Prohíbe el uso comercial, así que choca con cobrar más adelante.
4. Pocas actividades por ahora. Como cada nivel tiene muy pocas, una unidad normal ya ha llegado a desbloquear una lectura pensada para un checkpoint. Con más contenido deja de pasar.
5. Usuario de prueba. Hay una cuenta club-test-9605@example.com en tu base de datos de desarrollo; bórrala cuando quieras. Al registrarla, el backend dev envió un email de verificación de verdad a esa dirección de example.com.


examtest1@example.com 
examtest2@example.com

examtest123


cuando haces un examen, debería ser posible ver el histório de los intentos y poder entrar en el detalle de lo que hay que repasar, sino es imposible después de hacerlo ver qué te toca repasar