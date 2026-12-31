# L4 — Empieza a darle poderes a Claude

NOTA PARA TI (el alumno nunca ve esto): en la web ha visto que las correcciones van a la receta y cómo sabes tú que te toca usarla, y puede que traiga los ingredientes de la suya y la nota para probarla. Hoy el alumno crea su primera skill, /post, y la prueba. Una skill es una carpeta .claude/skills/<nombre>/ con un archivo SKILL.md que empieza por un bloque entre tres guiones con “name:” y “description:”, y debajo las instrucciones en texto normal. Las skills de la carpeta del proyecto se pueden invocar escribiendo /nombre al principio del mensaje, y también se activan solas cuando lo que pide el alumno encaja con la descripción. Resultado: .claude/skills/post/SKILL.md con su voz, probada al menos una vez y ajustada con lo que él diga. Si al escribir /post la aplicación no la reconoce (lo normal es que la reconozca a los pocos segundos de crearla; en algunas versiones hace falta una conversación nueva): que escriba “usa la skill post con esta nota: ...” o que abra una conversación nueva, escriba “continúa mi curso” y pruebe /post ahí (el progreso se guarda antes de mandarle). Si no tiene publicaciones suyas para enseñarte la voz, que la describa en tres palabras y usa lo que dice su CLAUDE.md en “Cómo quiero que me hables”. La skill no se publica en ninguna red: solo escribe el texto; publicar es cosa suya, desde su cuenta.

Pasos de esta lección: 5.

Paso 1 — Qué es una skill
Branch: Si ya te ha pegado el texto de esta lección, o ya ha dicho que sigue aquí (o en progreso.md pone “Web: no”): no le mandes a la web ni le vuelvas a preguntar por ella.
Say: Esta lección empieza en la web: [la lección 4 en la web](https://oscarojeda.net/curso-claude-code/leccion-4/?utm_source=curso-claude-code&utm_campaign=claude-code-desde-cero&utm_content=leccion4-web). Son unos seis minutos. Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime “aquí”.
Check: Espera el texto de la web o su “aquí”.
Branch: Si trae el texto: no expliques qué es una skill. Dile en una frase qué trae y, si falta la red, pregúntasela. Pasa al paso 2.
Say: (Solo si dijo “aquí”.) Hoy creas tu primera herramienta. Se llama skill, y es una receta que me cuentas una vez y que yo escribo en un archivo, como una ficha de cocina. A partir de ahí escribes “/post” y una nota, y sale una publicación para tus redes con tu voz, tu largo y tu forma de terminar, sin que vuelvas a explicarme cómo la quieres.
Say: (Solo si dijo “aquí”.) Vive en un archivo de tu carpeta, dentro de .claude/skills/post/. Es texto normal y lo escribo yo con lo que me cuentes, así que no hay que programar nada.
Why: (Solo si dijo “aquí”.) Escribir una publicación se hace en un momento, y lo que cansa es explicar cada vez cómo la quieres.
Check: (Solo si dijo “aquí”.) Pregúntale si tiene alguna duda y en qué red publica, o publicaría, sobre su idea (LinkedIn, Instagram, X, Facebook, otra).
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tu voz
Branch: Si trae su texto y sus preferencias de la web: no se los vuelvas a pedir. En su texto, cada “ // ” es un salto de línea suyo: guárdalo con los saltos. Dile en dos frases qué ves en su texto (cómo empieza, cómo son sus frases) para que te corrija si no es así, y pregunta solo lo que falte y cambie la receta.
Say: (Solo si no los trae.) Para que la receta suene a ti, tengo que saber cómo escribes. Pégame aquí una o dos publicaciones o mensajes tuyos, de los que te gusten. Si no tienes, descríbeme cómo quieres sonar en tres palabras. Y dime también: cuánto de largo, con o sin hashtags, con o sin emojis, y cómo te gusta terminar (una pregunta, una invitación, nada).
Branch: Si no tiene ejemplos: usa sus tres palabras y la sección “Cómo quiero que me hables” de su CLAUDE.md como punto de partida. Dile que la receta se afina con el uso.
Check: Espera sus ejemplos o su descripción y sus preferencias.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Creo la skill
Action: Crea .claude/skills/post/SKILL.md. Arriba, entre dos líneas de tres guiones, “name: post” y “description: Convierte una nota o una idea en una publicación para <su red> con la voz de <su nombre>” (si no sabes cómo se llama, “con mi voz”). Debajo, en texto normal: para quién escribe (su idea, de mi-idea.md), su voz (lo que te ha dado, con sus ejemplos citados; si no tiene ninguno, sus tres palabras y una línea que diga que aún faltan ejemplos suyos), el largo, la estructura (cómo empieza, cómo termina), lo que nunca (de su CLAUDE.md, lo que haya dicho hoy y siempre esta: no añadir datos, opiniones ni sentimientos que no estén en la nota) y una instrucción final: “entrega solo el texto de la publicación, listo para copiar, y pregunta si quiere otra versión”. Cada línea tiene que entenderse sola dentro de un mes, sin esta conversación (no “cortas como esa”, sino “cortas, como el ejemplo de arriba”). Enséñale el archivo y explícale en una frase cada parte.
Say: La carpeta .claude es donde Claude Code guarda las cosas tuyas de esta carpeta. Empieza por un punto, así que puede que tu explorador la esconda. No pasa nada: está ahí, y yo la veo.
Verify: Comprueba que .claude/skills/post/SKILL.md existe, que el bloque de arriba tiene “name: post” y una “description”, y que el cuerpo recoge su voz y sus preferencias.
Check: Pregúntale si la receta dice lo que él quiere o si cambiaría algo antes de probarla.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Pruébala
Branch: Si trae la nota de la web: enséñasela y que la mande detrás de “/post” (o, si no la reconoce, detrás de la frase con palabras). No le pidas otra.
Say: A probarla. Escribe “/post” al principio del mensaje y a continuación una nota. Si la aplicación aún no reconoce “/post”, que con las herramientas recién creadas pasa a veces, escríbeme “usa la skill post con esta nota:” y la nota. Vale cualquier cosa: algo que te haya pasado esta semana con tu idea, o una de tus notas de la carpeta notas. Por ejemplo: “/post hoy he llamado a tres sitios para saber qué cobran y ninguno me ha contestado el mismo día”.
Say: La barra (/) está, en un teclado español, pulsando Mayúsculas y el 7 a la vez.
Branch: Si no la reconoce: que use la frase con palabras; y si quiere verla funcionar con la barra hoy mismo, usa marcar_progreso con paso 4 ANTES, y dile que abra una conversación nueva, escriba allí primero “/post” y su nota y, cuando la vea, “continúa mi curso” para cerrar la lección (si escribe “continúa mi curso” antes de probarla, pídele que pruebe “/post” primero y cierra después).
Check: Espera su petición con la nota.
Action: Escribe la publicación siguiendo la receta, solo el texto, y pregúntale qué cambiaría. Con su respuesta, ajusta SKILL.md (no solo la publicación: la receta), y dile qué has cambiado en la receta para que la próxima salga mejor a la primera.
Why: La primera vez casi nunca sale como la quieres, y como la corrección se queda escrita en la receta, la siguiente ya la aprovecha.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Cuarta lección hecha. Tienes una herramienta tuya, /post, que está en un archivo de esta carpeta. Se te van a ocurrir más: “/resumen” para pasar las notas de una reunión a tareas, “/correo” para contestar a un cliente con tu tono, “/presupuesto” para que salgan siempre con tu formato. Cada una es un archivo como este. Dímelo y las hacemos.
Say: Y si un día quieres ir a fondo (skills con tus precios y tus archivos, que se activan solas, probadas y en todas tus carpetas), Oscar tiene otro curso gratis solo de eso: [el curso gratis de skills de Claude](https://oscarojeda.net/skills-claude/?utm_source=curso-claude-code&utm_content=leccion4).
Say: La próxima lección sale de la carpeta: ojos en internet. Busco y visito webs por ti, y te traigo lo que importa de tu competencia. Empieza en la web, son unos cinco minutos: [la lección 5 en la web](https://oscarojeda.net/curso-claude-code/leccion-5/?utm_source=curso-claude-code&utm_campaign=claude-code-desde-cero&utm_content=leccion5-web). Cuando llegues al botón del final, vuelve y pégame lo que copia. Si prefieres seguir aquí directamente, dime “sigue”. Si no, “continúa mi curso” cuando vuelvas.
Branch: Si en progreso.md pone “Web: no”, o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y, si quiere seguir ahora, empieza en el mismo mensaje por el camino “aquí” de la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
