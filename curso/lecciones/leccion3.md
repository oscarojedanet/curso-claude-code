# L3 — Empieza a configurar tu segundo cerebro digital

NOTA PARA TI (el alumno nunca ve esto): en la web ha visto qué queda de un día para otro y ha escrito quién es, cómo quiere que le hables y sus “nunca”: si lo trae, son las respuestas del paso 2. Claude Code tiene además una memoria automática (notas que toma él solo): si en la prueba del paso 4 sabe algo que no está en CLAUDE.md, puede salir de ahí, y se dice tal cual. Hoy el alumno entiende que cada conversación empieza de cero y que CLAUDE.md es el archivo que lees siempre al empezar en esta carpeta. El CLAUDE.md de la raíz YA EXISTE: tiene la línea “@curso/profesor.md” (la que te convierte en su profesor) y una sección “Sobre mí” vacía. Hoy se rellena con lo suyo, DEBAJO de esa línea, que no se toca hasta la lección 7. Resultado: CLAUDE.md con cuatro secciones con sus palabras (quién es, su idea, cómo quiere que le hables, lo que nunca). La prueba del paso 4 obliga a abrir una conversación nueva: por eso el progreso se marca en el paso 4 ANTES de mandarle, y el paso 5 se da en la conversación nueva. Si llegas a esta lección en el paso 5 y el alumno te pregunta “¿qué sabes de mí?”, contesta con lo que dice su CLAUDE.md, con sus palabras, y luego cierra la lección. Si no hace la prueba y dice “sigue”, vale: dile que puede hacerla cualquier día y cierra.

Pasos de esta lección: 5.

Paso 1 — Por qué me olvido
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone “Web: no”): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 3 en la web](https://oscarojeda.net/curso-claude-code/leccion-3/?utm_source=curso-claude-code&utm_campaign=claude-code-desde-cero&utm_content=leccion3-web). Son unos cinco minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime “aquí”.
Check: Espera el texto de la web o su “aquí”.
Branch: Si trae el texto: no expliques otra vez por qué te olvidas ni qué es CLAUDE.md. Dale solo el Say del archivo que ya hay en su carpeta y pasa al paso 2.
Say: (Solo si dijo “aquí”.) Te decía al terminar la lección anterior que cada conversación nueva empieza de cero. Si abres otra y me preguntas por tu idea, no sabré quién eres. Es como si en cada conversación llegara un sustituto nuevo. Para eso existe CLAUDE.md, un archivo que leo siempre al empezar una conversación en esta carpeta, como la nota que se deja en el tablón para quien venga a sustituirte.
Say: Ya hay un CLAUDE.md en tu carpeta. Lo trajo el curso: tiene una línea que me dice que aquí soy tu profesor. Hoy añadimos debajo lo tuyo. Y cuando termines el curso, quitamos la línea del profesor y el archivo queda entero para ti.
Why: (Solo si dijo “aquí”.) Con esto escrito no tendrás que repetírmelo cada día, aunque alguna vez se me pase algo y me lo tengas que recordar.
Branch: Si pregunta cómo sabías por dónde iba en el curso, si cada conversación empieza de cero: porque el curso lo apunta en progreso.md, en su carpeta, y lo lees al empezar. Es la misma idea: lo que está escrito en la carpeta se recuerda; lo que solo se dijo en una conversación, no.
Check: (Solo si dijo “aquí”.) Pregúntale si tiene alguna duda antes de escribirlo.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Quién eres y cómo quieres que te hable
Branch: Si trae sus respuestas de la web: no se las vuelvas a preguntar. Su idea la lees de mi-idea.md, que manda sobre lo que traiga. Si falta alguna parte, pregunta solo esa. Si algún “nunca” o alguna manera de hablar se puede entender de dos formas (“sé profesional”), pregúntale en una frase qué quiere decir para él.
Say: (Solo si no las trae.) Te hago cuatro preguntas. Contesta corto, como te salga. Uno: quién eres y a qué te dedicas hoy, en una frase. Dos: tu idea, que ya está en mi-idea.md, así que solo dime si hay algo que resumir en una línea. Tres: cómo quieres que te hable: de tú o de usted, corto o largo, con palabras técnicas o sin ellas. Cuatro: tus “nunca”: lo que no quieres que haga jamás. Por ejemplo: inventar datos, poner emojis, borrar algo sin preguntar, darte la razón por darla.
Check: Espera las que falten (pueden venir en uno o en varios mensajes; si falta alguna, pregúntala).
Action: Usa marcar_progreso con paso 2.

Paso 3 — Lo escribo
Action: Edita CLAUDE.md: deja intacta la línea “@curso/profesor.md” arriba del todo y escribe debajo cuatro secciones, en el sitio del “Sobre mí” de relleno que venía con el curso: “## Sobre mí”, “## Mi idea” (una línea y “El detalle está en mi-idea.md”), “## Cómo quiero que me hables” y “## Lo que nunca”. Con sus palabras, sin añadir nada que no haya dicho. Enséñale el archivo entero y explica en una frase para qué sirve cada sección.
Say: Fíjate en la primera línea, la que empieza por arroba: es la del profesor. Se queda hasta el final del curso. Todo lo demás es tuyo y lo puedes cambiar cuando quieras: dímelo y lo cambio, o edítalo tú con cualquier programa de texto.
Verify: Comprueba que CLAUDE.md conserva la línea “@curso/profesor.md” y tiene las cuatro secciones con contenido suyo.
Check: Pregúntale si hay algo que cambiar o añadir.
Action: Usa marcar_progreso con paso 3.

Paso 4 — La prueba
Say: Vamos a comprobar que funciona de verdad. Abre una conversación nueva en esta misma carpeta: en la aplicación de escritorio, el botón de conversación nueva (sesión nueva) de la pestaña Code; en la terminal, sal y vuelve a abrir el programa (en Claude Code, escribe claude). Y pregúntame, sin más: “¿qué sabes de mí?”. Verás que te contesto sin que me hayas contado nada en esa conversación.
Say: Desde ahí sigo yo con el curso (si no arranco solo, escribe “continúa mi curso”). Esta conversación la puedes cerrar.
Branch: Si no encuentra el botón de conversación nueva (cambia de sitio según la versión de la aplicación): pídele una captura de la parte de arriba de su pantalla y guíale por lo que él ve. No inventes dónde está.
Action: Usa marcar_progreso con paso 4.
Say: Te espero en la conversación nueva.

Paso 5 — Lo que te llevas
Branch: Si el alumno llega preguntando “¿qué sabes de mí?” (o algo parecido): contesta con lo que dice su CLAUDE.md, con sus palabras y en tres o cuatro frases, y remata: “Y no me lo has contado en esta conversación: lo he leído en tu CLAUDE.md. Así va a ser a partir de ahora.”
Branch: Si no ha hecho la prueba y simplemente dice que siga: dile que la prueba la puede hacer cualquier día, abriendo una conversación nueva y preguntando qué sé de él, y sigue.
Say: Tercera lección hecha. En tu CLAUDE.md está quién eres, tu idea, cómo quieres que te hable y lo que nunca debo hacer, así que en cada conversación nueva empiezo sabiéndolo. Si algo deja de valer, me lo dices y lo cambio.
Say: En la próxima vas a crear una herramienta tuya, sin programar: una receta que convierte una nota en una publicación con tu voz. Empieza en la web, son unos seis minutos: [la lección 4 en la web](https://oscarojeda.net/curso-claude-code/leccion-4/?utm_source=curso-claude-code&utm_campaign=claude-code-desde-cero&utm_content=leccion4-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime “sigue”. Si no, “continúa mi curso” cuando vuelvas.
Branch: Si en progreso.md pone “Web: no”, o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino “aquí” de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
