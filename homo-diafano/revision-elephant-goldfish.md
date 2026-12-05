# Revisión Elephant–Goldfish: *El homo diáfano*, propuesta de libro

**Documentos revisados:**
- `homo-diafano/prologo.md` (prólogo, unas 2.300 palabras, líneas 1-89)
- `homo-diafano/estructura.md` (estructura de 9 capítulos en 4 partes, líneas 1-49)

**Modo:** REVISIÓN de manuscrito de no ficción (memoria + ensayo). Las lentes de código se adaptaron al libro. *Detalles del código* pasó a ser exactitud de datos y fuentes. *Diseño* pasó a ser el arco argumental. *Preparación para implementar* pasó a ser si el autor puede empezar a redactar.

## Estado de los revisores

Este entorno no ofrecía la herramienta para lanzar subagentes, así que no se generó ningún Goldfish independiente. El sintetizador revisó las ocho lentes una por una, en pasadas separadas, y después deduplicó los resultados. Esto no equivale a revisores independientes: hay menos diversidad de criterio. Si se quiere una segunda opinión, conviene repetir la revisión en un entorno que sí tenga subagentes.

| Lente | Estado |
| --- | --- |
| `codebase-details`: exactitud factual y de fuentes | ejecutada por el sintetizador (sin subagente) |
| `design-critic`: arco argumental y orden | ejecutada por el sintetizador (sin subagente) |
| `implementation-readiness`: preparación para redactar | ejecutada por el sintetizador (sin subagente) |
| `zoom-out`: alcance y qué cortar | ejecutada por el sintetizador (sin subagente) |
| `comprehension`: lector general que llega sin contexto | ejecutada por el sintetizador (sin subagente) |
| `style`: prosa del prólogo | ejecutada por el sintetizador (sin subagente) |
| `structural`: lo que promete el prólogo frente al plan de capítulos | ejecutada por el sintetizador (sin subagente) |
| `inventive-catalyst`: tensiones y contradicciones | ejecutada por el sintetizador (sin subagente) |
| Elephant: coherencia interna entre los dos documentos | ejecutada por el sintetizador (sin subagente) |

**Hallazgos:** 6 críticos, 12 importantes y 17 menores (tras deduplicar).

---

## 1. Veredicto general

**Nota: 7/10 para la idea del libro. La propuesta, en su estado actual, está en 6/10.**

**Por qué la idea vale la pena.** El libro tiene algo que pocos títulos del género pueden ofrecer: una genealogía verificable. Un nieto del arqueólogo Carlos Aguilar Piedra, entrenador de resistencia, cuenta su propia crisis con la cultura del rendimiento. El país es Costa Rica y el puente vivo con la cosmología bribri/cabécar viene de la familia. Ese material distingue el libro de los muchos ensayos jungianos y de los que siguen a Kingsley. La tesis central se entiende y conecta con el momento actual: Han da el diagnóstico, Gebser el mapa y la katábasis el camino, y todo se valida en lo cotidiano. Además el formato está bien pensado. Cada capítulo tiene un ancla biográfica, un eje conceptual y una nota sobre los límites de la lectura. Esa estructura protege al libro de la vaguedad.

**Por qué todavía no está lista.**
1. Hay contradicciones de fondo con las propias fuentes. El Übermensch choca con Gebser. Y el texto dice «no a la nostalgia» mientras afirma que los antepasados vivían integrados.
2. Falta la escena concreta de la caída. Una memoria construida sobre Job necesita saber qué perdió el autor, y el prólogo no lo cuenta.
3. El autor sigue trabajando como entrenador de alto rendimiento y eso no se discute. Hoy es la objeción más obvia que hará cualquier lector.
4. Hay demasiadas tradiciones, más de 20 marcos, y algunas atribuciones son inexactas: la Flor de Oro «milenaria», el kykeon como «té enteógeno», la respiración holotrópica con «respaldo clínico sólido».
5. Hay un riesgo ético real con los saberes awápa.

Todo esto se puede corregir antes de redactar. Nada obliga a abandonar la idea.

---

## 2. Fortalezas

1. **Una plantilla de capítulo que funciona.** Cada capítulo combina un ancla biográfica, un eje conceptual y sus límites, y eso da un ritmo que se puede sostener. La sección «Límites de esta lectura» (cap. 4-7) es honesta con el lector y protege frente a la crítica académica.
2. **Escenas fundacionales potentes.** La fogata en Playas del Coco, la piedra de Frank, el almuerzo en casa de los abuelos y el dibujo de la sombra con el corazón son imágenes concretas que el lector recuerda. Se reparten bien por el libro: la fogata en el cap. 4, el taller en el 5, la abuela y la madre en el 6 y la esposa en el 9.
3. **Un arco que se cierra.** El libro abre con el fuego del abuelo y termina en la mesa compartida (Parte IV, «El retorno a la fogata»). Validar la katábasis «en la superficie» (cap. 9) evita el escapismo espiritual.
4. **Un uso correcto de Gebser en lo esencial.** Las estructuras no se presentan como peldaños, se distingue entre modo eficiente y modo deficiente, y se habla de polaridad que se degrada en dualismo (cap. 2). Esa es la lectura correcta de *Origen y presente*.
5. **Filología bíblica bien elegida.** Los términos *aporrhoia* y *apaugasma* (Sab 7,25-26) y *episkiazō* (Lc 1,35) son correctos y dan al cap. 6 un apoyo textual serio.
6. **Un riesgo que ya se reconoce.** El cap. 8 promete hablar de riesgos, contraindicaciones e inflación del ego. Es un buen instinto: solo falta cumplirlo con rigor (ver C4).
7. **Una diferencia de mercado clara.** No hay un libro equivalente en español que una a Gebser y Kingsley con la cosmología de Talamanca y una voz latinoamericana en primera persona.

---

## 3. Hallazgos priorizados

### Críticos

#### C1. «Nuevo Übermensch» frente a lo integral de Gebser: una contradicción interna y con la fuente
- **Lentes:** inventive-catalyst, Elephant (coherencia), codebase-details
- **Dónde:** prólogo §4, línea 81 («formar un nuevo Übermensch nietzscheano, un HOMO DIÁFANO»), frente a la estructura, cap. 9, línea 49 («el paso *del* Übermensch nietzscheano *al* Homo Diáfano»)
- **Problema:** El prólogo presenta al homo diáfano como un Übermensch. El cap. 9 lo presenta como lo que viene después del Übermensch, es decir, su superación. Además, la conciencia integral de Gebser no se conquista con la voluntad: es una «mutación» que no produce el yo heroico. Leído desde Gebser, el Übermensch se parece más a una expresión del yo mental-racional en su modo deficiente (PLAUSIBLE: conviene revisar los pasajes de Gebser sobre Nietzsche). Hay un problema más: un libro contra el rendimiento que promete «formar un superhombre» repite justo la lógica que critica.
- **Recomendación:** Quedarse con la versión del cap. 9, la del paso del Übermensch al homo diáfano, y reescribir la línea 81 del prólogo. Una opción: «no un nuevo superhombre que se impone, sino un ser humano diáfano, que deja pasar la luz». Esto podría convertirse en una idea central del cap. 9: el Übermensch como el último atleta del rendimiento.

#### C2. «No es nostalgia», pero el texto idealiza un pasado integrado
- **Lentes:** inventive-catalyst, codebase-details (Gebser), Elephant
- **Dónde:** prólogo líneas 17 («como a lo mejor lo vivieron nuestros antepasados precolombinos»), 73 («eran capaces de integrar diferentes niveles de su conciencia»), 89 («tradiciones que nunca antes de la conquista de América habían sufrido esa escisión»). Choca con las líneas 79-81 («un mapa que me ayudó a no caer en la nostalgia») y con el cap. 2.
- **Problema:** Según Gebser, las culturas arcaicas, mágicas y míticas no *integraban* estructuras. Vivían plenamente en una estructura y no tenían la mental. Lo integral es nuevo, no algo recuperado. Decir que los pueblos precolombinos no conocían la escisión es una tesis romántica que el propio Gebser desmiente. Además, la conquista se convierte en la causa de la fractura, cuando el libro la atribuye a la razón moderna y a la sociedad del rendimiento: son dos diagnósticos distintos. La salvedad de la línea 81 («también tuvieron miedo, violencia y dogma») queda anulada por la línea 89.
- **Recomendación:** Reescribir las líneas 73 y 89 con el vocabulario de Gebser: «vivían con plenitud en lo mágico y lo mítico, estructuras que nosotros hemos reprimido». Elegir un solo diagnóstico causal, la hipertrofia mental-racional, y tratar la conquista como una escisión *añadida* en América. Ese tema puede ir al cap. 5. Añadir al cap. 2 un apartado «Límites» que nombre la tentación romántica.

#### C3. Falta la caída concreta y el autor sigue siendo entrenador
- **Lentes:** inventive-catalyst, implementation-readiness, comprehension
- **Dónde:** prólogo §2 (líneas 15-23) y líneas 53-55; estructura, cap. 1, línea 6
- **Problema:**
  1. El libro se apoya en Job, un hombre que «lo pierde todo», pero el prólogo no cuenta ninguna pérdida. Solo habla de «una vida dedicada al rendimiento» y de «el vacío después de los cuarenta». En una memoria, un vacío abstracto no sostiene una comparación con Job, y el lector lo sentirá como un arquetipo prestado.
  2. El autor dice: «Hoy intento vivir de otra forma… donde el rendimiento ya no es ni el fin ni el camino». Pero sigue trabajando como entrenador de deportes de resistencia. Si el libro no lo dice, un crítico lo hará: «predica contra el rendimiento quien vive de él».
- **Recomendación:**
  - Escribir en el cap. 1 la escena de la caída con detalle: una lesión, una crisis, una pérdida, una noche concreta. Si no hubo una caída dramática, decirlo y medir el alcance de la comparación con Job: «mi ceniza fue más pequeña que la de Job, y por eso más peligrosa».
  - Hacer de la paradoja del entrenador un hilo explícito, que no se esconda. El entrenamiento de resistencia puede leerse como ritual, ritmo y cuerpo, es decir, la estructura mágica de Gebser que sigue viva. Se puede distinguir entre *rendimiento* y *práctica*, o entre la zona suave y la épica. Cómo entrena hoy a sus atletas puede ser la prueba de vida del cap. 9. Es probablemente el material más original del libro y ahora mismo no aparece en la estructura.

#### C4. Cap. 8: la evidencia científica está sobrevalorada y falta un marco médico y legal
- **Lentes:** codebase-details, implementation-readiness
- **Dónde:** estructura, cap. 8, línea 43 («respaldo clínico sólido, como la respiración holotrópica o… la psilocibina»); prólogo, línea 19 («técnicas y métodos ancestrales, recientemente validados por la ciencia»)
- **Problema:**
  - **La respiración holotrópica no tiene respaldo clínico sólido.** La evidencia publicada es escasa: estudios pequeños, casi siempre sin grupo de control aleatorizado, y revisiones que piden cautela. Tampoco es «ancestral»: la crearon Stanislav y Christina Grof en los años 70. Sus contraindicaciones conocidas incluyen enfermedad cardiovascular, epilepsia, embarazo, glaucoma, antecedentes psicóticos y aneurismas.
  - **La psilocibina para la depresión sí tiene ensayos controlados.** Hay ensayos de fase 2 publicados en NEJM y JAMA Psychiatry entre 2021 y 2023, y estudios de fase 3 en curso o comunicados recientemente. Aun así no es un tratamiento aprobado de forma general, y su estatus legal cambia según el país (PLAUSIBLE: revisar la situación vigente en Costa Rica y en los mercados de distribución).
  - Poner los dos ejemplos al mismo nivel le resta credibilidad a todo el capítulo. Decir que los métodos están «validados por la ciencia» en general (prólogo) promete más de lo que se puede demostrar.
- **Recomendación:**
  - Ordenar los métodos por **nivel de evidencia** con una tabla: método, origen (ancestral o moderno), evidencia (sólida, preliminar o anecdótica), riesgos y contraindicaciones.
  - Cambiar en el prólogo «validados por la ciencia» por «algunos de ellos hoy estudiados por la ciencia».
  - Añadir al cap. 8 la sección «Límites de esta lectura» que falta, un aviso médico y legal, y la revisión de un psiquiatra o psicólogo clínico.
  - Separar con claridad la experiencia personal del autor de cualquier recomendación. Pensar en la exposición legal antes de narrar el consumo propio de sustancias controladas.
  - Mencionar la cuestión de la apropiación también en este capítulo: las ceremonias mazatecas (María Sabina) y la ayahuasca no son de Talamanca.

#### C5. Riesgo ético y de apropiación con los saberes bribri y cabécar
- **Lentes:** inventive-catalyst, codebase-details
- **Dónde:** estructura, cap. 5, líneas 25-27 («redescubrimiento adulto de las raíces indígenas propias»; Úsuré, Sulár, Siã); prólogo, líneas 85 y 89
- **Problema:**
  - Parte del saber de los awápa se transmite dentro de clanes y es de acceso restringido.
  - Publicar nombres y funciones de objetos sagrados como las piedras siã, o interpretar la casa cónica como un mandala jungiano, puede incomodar o dañar a las comunidades.
  - Presentar «raíces indígenas propias» sin documentarlas puede leerse como una apropiación de identidad.
  - La autoridad principal del capítulo es el abuelo, un académico no indígena. Faltan voces bribris.
  - La ortografía del bribri es tonal y nasal, con convenciones que varían entre fuentes. «Úsuré», «Sulár» y «Siã» deben normalizarse.
- **Recomendación:**
  - Consultar a personas bribris y cabécares, y a especialistas como lingüistas bribris o investigadores de la UCR, antes de redactar el capítulo.
  - Citar fuentes etnográficas sólidas: Bozzoli, Jara y García Segura, Guevara Berger y la obra del propio Carlos Aguilar Piedra.
  - Pedir permiso explícito si se reproduce información de ceremonias.
  - Precisar qué significa «raíces indígenas propias» (mestizaje documentado o afinidad espiritual) o quitar la frase.
  - Fijar una ortografía y citar el diccionario que se use.
  - Llevar el apartado «Límites» de este capítulo más allá de la simplificación: incluir quién tiene derecho a contar qué.

#### C6. Demasiadas tradiciones y una columna vertebral poco definida
- **Lentes:** zoom-out, design-critic
- **Dónde:** toda la estructura y el prólogo §5
- **Problema:** Entre los dos documentos hay más de 20 marcos:
  - Han, Platón, Gebser, Jung (*Aion*, imaginación activa, Ánima, sombra), Empédocles, Parménides, Kingsley, Egipto (Ra-Osiris, Isis), Eleusis, el hermetismo y Delfos.
  - Job, la Flor de Oro, Tezcatlipoca, Mictlán, Uku Pacha, los awápa, Sofía, Campbell y la filología del griego bíblico.
  - La alquimia, Blake, el gnosticismo y Abraxas, Nietzsche y la ciencia de los psicodélicos.

  Con 9 capítulos, cada tradición recibe poco espacio y el lector general se pierde. El riesgo es que el libro parezca un catálogo de referencias cultas en vez de un camino. Además, el prólogo promete «Occidente y Oriente» (línea 89), pero Oriente se reduce a un único texto, la Flor de Oro.
- **Recomendación:** Decidir cuál es la columna vertebral y declararla. Se propone esta: **Han → Gebser → Jung → Empédocles y Kingsley → Talamanca → alquimia y Job → retorno**. Sobre lo demás:
  - **Cortar o dejar en una nota:** Uku Pacha, gnosticismo y Abraxas, la lectura de Campbell sobre el nacimiento virginal.
  - **Reducir a un párrafo:** Egipto, Mictlán y Delfos.
  - Quitar la promesa de «Oriente» o definirla con precisión: solo la Flor de Oro, como contraste.

  Ver la sección 5.

### Importantes

#### I1. Job 28 dice lo contrario de la tesis del descenso y el prólogo no lo resuelve
- **Lentes:** codebase-details, comprehension
- **Dónde:** prólogo §3, líneas 67-69; cap. 1
- **Problema:** En Job 28 la sabiduría *no* está en el abismo ni en el mar (v. 14). Solo Dios conoce su camino (v. 23), y la respuesta del capítulo es «el temor del Señor es la sabiduría» (v. 28). El texto bíblico niega justamente que haya que bajar para encontrarla, y esa es la tesis del libro. La pregunta del prólogo, «Si la luz no está afuera, ¿por qué el abismo lo niega?», es confusa: mezcla «afuera» con «abajo». Además, la cita no coincide exactamente con la Reina-Valera 1960, que dice «y el mar dijo: Ni conmigo».
- **Recomendación:** Convertir la objeción en una fortaleza. El abismo dice la verdad: la sabiduría no está *en* el abismo como un objeto, sino en la relación que se establece al bajar. Esto encaja con la *huiguang* de la Flor de Oro, «hacer girar la luz» hacia adentro. Citar el v. 28 de forma honesta, indicar la traducción usada y corregir la cita literal.

#### I2. La Flor de Oro: fecha, alcance y vocabulario
- **Lente:** codebase-details
- **Dónde:** prólogo, líneas 65 y 69; estructura, caps. 1 y 7
- **Problema:**
  - *El secreto de la Flor de Oro* (*Taiyi jinhua zongzhi*) es un texto del siglo XVII. Se atribuye por tradición a Lü Dongbin, de la época Tang, pero no es «milenario».
  - La alquimia interna china (*neidan*) no usó la fórmula latina *in stercore invenitur*. La línea 65 da a entender que lo hacía, «desde la Flor de Oro en China hasta el siglo XVII en Europa».
  - *Shishen* (識神) es el «espíritu consciente» o la mente discursiva, opuesto a *yuanshen* (元神), el «espíritu original». Traducirlo como «afuera» es una glosa libre.
  - La obra llegó a Occidente en la edición de Richard Wilhelm con comentario de Jung (1929). Conviene decirlo, porque es la vía real por la que el autor la conoce.
- **Recomendación:** Corregir la fecha. Separar la tradición latina de la china («los alquimistas europeos repetían…; en China, la Flor de Oro decía algo emparentado…»). Presentar *shishen* y *yuanshen* como un par.

#### I3. Eleusis y el kykeon: hipótesis presentadas como hechos
- **Lente:** codebase-details
- **Dónde:** prólogo, líneas 39 y 57
- **Problema:**
  - Que el kykeon fuera un «té enteógeno» es una *hipótesis*: Wasson, Hofmann y Ruck (1978) propusieron el cornezuelo y Muraresku (2020) la retomó. No es un consenso. Según el Himno homérico a Deméter, era cebada, agua y poleo, una bebida y no un «té».
  - Los misterios los dirigían familias sacerdotales (Eumólpidas y Kérykes, con un hierofante varón). Llamar a las mujeres «las dueñas de la receta» es una licencia poética que necesita una aclaración.
  - Los Grandes Misterios se celebraban en otoño (mes de Boedromión). Perséfone sube en primavera, pero no «para celebrar sus misterios eleusinos».
  - La fórmula «morir antes de morir» suele asociarse a la tradición sufí y a Angelus Silesius, no a Eleusis (PLAUSIBLE).
- **Recomendación:** Escribir «una bebida ritual que algunos investigadores creen enteógena», corregir la estación y atribuir bien la fórmula o presentarla como paráfrasis.

#### I4. Promesas del prólogo que no aparecen en la estructura
- **Lentes:** structural, Elephant
- **Dónde:** prólogo, líneas 23, 39, 55, 85 y 87, frente a la estructura
- **Problema:**

| Promesa del prólogo | ¿Tiene lugar en la estructura? |
| --- | --- |
| Parménides (línea 85) | **No.** El cap. 4 solo trata a Empédocles. Sin embargo, el libro de Kingsley sobre Parménides, *En los oscuros lugares del saber*, es la fuente principal sobre la incubación, que aparece en el cap. 8. |
| Isis reuniendo a Osiris (línea 39) | **No.** El cap. 4 solo trata a Ra-Osiris. Isis encajaría en el cap. 6, porque fue identificada con Sofía en la época helenística. |
| Hermetismo, «como es arriba, es abajo» (línea 23) | **No.** Su lugar natural es el cap. 7 (la *Tabla Esmeralda*). |
| Delfos, «conócete a ti mismo» (línea 55) | No, pero es menor. Puede ir en el cap. 3 o en el 9. |
| Kykeon (línea 57) | Sí, como telón de fondo en el cap. 4. |
| Übermensch | Sí, en el cap. 9, pero contradice al prólogo (C1). |
| «En cada capítulo señalaré dónde mi lectura no les hace justicia» (línea 87) | **Solo los caps. 4-7** tienen «Límites». Faltan en los caps. 1, 2, 3, 8 y 9. |
| «Oriente» (línea 89) | Apenas, solo con la Flor de Oro (C6). |
| Riesgos y beneficios «explorados más adelante» (línea 19) | Sí, en el cap. 8. |

- **Recomendación:** Añadir «Límites» a todos los capítulos, porque el prólogo lo promete. Ubicar a Parménides, Isis y el hermetismo en las secciones indicadas, o quitarlos del prólogo.

#### I5. Duplicaciones entre capítulos
- **Lentes:** design-critic, Elephant
- **Dónde:** cap. 1 frente al cap. 7 (Job, estercolero, Flor de Oro, *in stercore*); cap. 3 frente al cap. 8 (imaginación activa)
- **Problema:** El sterquilinio de Job (cap. 1) y el *in stercore invenitur* (cap. 7) son el mismo motivo. La Flor de Oro aparece dos veces. La imaginación activa es el eje del cap. 3 y vuelve como método en el cap. 8.
- **Recomendación:**
  - El cap. 1 *plantea* la pregunta de Job y el cap. 7 la *responde* con la alquimia y Blake. Declarar ese juego de pregunta y respuesta de forma explícita y no repetir contenido.
  - Dejar la Flor de Oro en un solo capítulo, el 7.
  - En el cap. 8, hacer que la imaginación activa remita al cap. 3 en lugar de explicarla de nuevo.

#### I6. Anclas biográficas débiles en los caps. 2, 7 y 8
- **Lentes:** implementation-readiness, Elephant
- **Dónde:** estructura, líneas 10, 37 y 42
- **Problema:** Estas tres anclas son abstractas: «el choque cotidiano…», «el reconocimiento personal de que…», «la exploración práctica…». Las de los caps. 3, 4, 5, 6 y 9, en cambio, son escenas. Los caps. 7 y 8 son justo los que más necesitan una experiencia concreta para no parecer manuales.
- **Recomendación:** Para cada uno, escribir en una línea: lugar, fecha aproximada, personas y lo que cambió. El cap. 8 puede apoyarse en una sesión concreta. El cap. 2 puede usar una escena de su trabajo como entrenador, por ejemplo con datos y algoritmos frente a la intuición del cuerpo.

#### I7. El prólogo, leído por alguien que no conoce el tema
- **Lente:** comprehension
- **Dónde:** todo el prólogo
- **Problema:**
  - En unas 2.300 palabras aparecen sin explicar más de 25 términos técnicos: iatromantis, temenos, complexio oppositorum, Ánima, Philia, Pneuma, Ethos, Sofía, kykeon, sterquilinio, Shishen, Übermensch, Mictlán, awápa, katábasis implícita, etc.
  - La tesis llega en la línea 81, ya en el §4.
  - El §1 presenta al autor como «el segundo retoño de doña Isabel» sin explicar que es él ni quién es ella.
  - La sección «2b» parece un borrador.
  - El §3 empieza con «Dicha situación», que no remite a nada claro: el párrafo anterior hablaba del equilibrio, no de la caída.
  - Los saltos de tono son bruscos: de los marshmallows a la piedra filosofal en dos párrafos.
- **Recomendación:**
  - Anunciar la tesis y la promesa al lector en la primera página, después de la fogata.
  - Explicar cada término en una línea la primera vez que aparece, o dejarlo para su capítulo.
  - Numerar del 1 al 6 sin «2b».
  - Usar una transición de verdad en el §3 («Ese vacío tiene un antecedente antiguo…»).
  - Llamar al texto «Introducción» si sigue teniendo unas 2.300 palabras y una función programática.

#### I8. Kingsley como autoridad: una lectura minoritaria
- **Lente:** codebase-details
- **Dónde:** prólogo, línea 85; caps. 4 y 9
- **Problema:** La tesis de Kingsley (Parménides y Empédocles como *iatromantis*; Hades como fuego y Nestis como Perséfone en *Ancient Philosophy, Mystery and Magic*, 1995) es seria y está documentada, pero es minoritaria y discutida entre los especialistas en filosofía antigua. El prólogo la matiza bien («según él»), pero el cap. 4 lo llama «protagonista absoluto a través de Peter Kingsley». Además, *Catafalque* (2018) es un libro apocalíptico y muy crítico con el uso del pensamiento de Jung como autoayuda o «integración». Usarlo en el cap. 9 para validar «rituales cotidianos» crea una tensión que habrá que nombrar.
- **Recomendación:** En el cap. 4, explicar la lectura estándar de los cuatro elementos (Zeus, Hera, Aidoneo, Nestis) y luego la de Kingsley. En el cap. 9, enfrentarse a Kingsley en lugar de usarlo como garante: «Kingsley desconfiaría de este capítulo; esto es lo que respondo».

#### I9. «Postmodernidad» y «La Razón»: etiquetas que confunden
- **Lentes:** codebase-details, style
- **Dónde:** prólogo, línea 75
- **Problema:** Lo que el texto describe, una razón científica que gobierna como única explicación, es la *modernidad*, o la estructura mental-racional deficiente de Gebser. La posmodernidad es, justamente, una crítica de la Razón con mayúscula. La frase además ocupa unas 110 palabras sin pausa.
- **Recomendación:** Escribir «la modernidad tardía» o «la estructura mental en su modo deficiente (Gebser)» y dividir la frase en tres.

#### I10. Un binario de género que contradice la tesis contra el dualismo
- **Lentes:** inventive-catalyst, Elephant
- **Dónde:** prólogo, líneas 39-57; cap. 6
- **Problema:**
  - El abuelo representa los libros, el taller y el *logos*. La abuela representa el amor «que no venía de los libros». El reparto refuerza el dualismo masculino-femenino que el libro critica en el cap. 2. La línea 47 lo matiza en parte.
  - Usar el Ánima (en Jung, la imagen interior de lo femenino en el hombre) para describir a mujeres reales de la familia es un salto que el cap. 6 debe justificar.
  - Hay una incoherencia interna: la línea 39 llama a la sabiduría femenina «ese logos», mientras que el cap. 6 cuenta cómo Sofía fue desplazada «por el Logos masculino».
  - La idea de que el Logos desplazó a Sofía es una lectura teológica feminista discutible. Filón de Alejandría, por ejemplo, casi los identifica.
- **Recomendación:** En la línea 39, usar «sabiduría» o «sophia», no «logos». En el cap. 6, distinguir explícitamente tres niveles: la mujer real, la proyección del ánima y Sofía como figura teológica. Presentar el desplazamiento de Sofía como una lectura con autores identificados.

#### I11. El abuelo como iniciador: una interpretación que se presenta como un hecho
- **Lentes:** codebase-details, inventive-catalyst
- **Dónde:** prólogo, líneas 11-13
- **Problema:** La frase «Lo que no sabíamos era que el viejo maestro… estaba ejecutando una puesta en escena, una especie de ritual» atribuye una intención a Carlos Aguilar. Si no hay pruebas, como una carta o un testimonio familiar, es una proyección retrospectiva, y en una memoria eso hay que indicarlo. Tampoco conviene decir que un arqueólogo del siglo XX encarnaba a un *iatromantis* «con el fuego que enciende la piedra filosofal», porque mezcla Empédocles con la alquimia, una tradición muy posterior. El título del libro citado es probablemente *Religión y magia entre los indios de Costa Rica de origen sureño* (1965) (PLAUSIBLE). «Otros libros sobre el chamanismo en Costa Rica» necesita títulos.
- **Recomendación:** Escribir «Hoy creo que…» o «Quiero pensar que…». Preguntar a la familia y buscar en el archivo del abuelo. Citar los títulos completos y verificar que su perfil fue de arqueólogo antes que de antropólogo.

#### I12. A la propuesta le faltan elementos básicos
- **Lente:** implementation-readiness
- **Dónde:** estructura (no aparecen)
- **Problema:** No se definen:
  - el **lector**: ¿buscador espiritual, lector de psicología o deportista agotado?
  - la **extensión** del libro y de cada capítulo
  - los **títulos comparables**
  - el **tratamiento del lector**: el prólogo alterna «te hará este libro», en tú, con «eso, amigos», en plural
  - las **fuentes por capítulo**
  - la **edición de referencia** de cada obra
  - una **hoja de estilo**
- **Recomendación:** Ver la sección 6.

### Menores

| # | Pasaje | Problema | Corrección |
| --- | --- | --- | --- |
| M1 | línea 13 | «la cuaternidad de elementos se juntaban» no concuerda en número | «se juntaba» |
| M2 | línea 21 | «Las cenizas que el fuego… dejaron» no concuerda: el sujeto de la relativa es *el fuego* | «que el fuego… dejó» |
| M3 | línea 65 | «la piedra filosofal y su materia prima se encontraba» no concuerda; además, *in stercore invenitur* ya significa «se encuentra en el estiércol», así que la frase lo dice dos veces | «se encontraban *in stercore*», o citar la fórmula aparte y traducirla |
| M4 | línea 69 | «proponerte donde explorar» | «dónde» con tilde (interrogativa indirecta) |
| M5 | línea 39 | coma incorrecta: «comprendí que, dicha sabiduría,» | «comprendí que dicha sabiduría…» |
| M6 | línea 17 | el párrafo es una oración sin verbo principal (anacoluto) y repite «sociedad» tres veces | reescribir en 2-3 oraciones |
| M7 | todo el texto | se alternan **conciencia** (73, 79) y **consciencia** (21, 89) | elegir una (en el sentido psicológico, «consciencia») y usarla en los dos documentos |
| M8 | líneas 45 y 41 | repeticiones: «hábito y la disciplina… disciplina»; «una especie de» (×2, líneas 5 y 11); «a lo mejor» (×2); «Este libro pretende» (×2); «explorar… explorarme» | variar el vocabulario |
| M9 | línea 23 | «como es arriba, es abajo» habla de *correspondencia*, no de que la luz esté abajo *en lugar* de arriba | «…no estaba solo arriba: también abajo y adentro» |
| M10 | línea 25 | definición imprecisa de imaginación activa: las imágenes no surgen «aleatoriamente», sino de forma espontánea desde el inconsciente, y el yo dialoga activamente con ellas | corregir la definición |
| M11 | línea 25 | «temenos, o huevo»: el temenos es un recinto sagrado; el huevo filosófico (*vas hermeticum*) es otra imagen | «un temenos, un recinto sagrado con forma de huevo alquímico» |
| M12 | línea 45 | mitocondrias como «Pneuma»: todas las personas heredan las mitocondrias de la madre, y equipararlas con el pneuma puede sonar a seudociencia | marcarlo como metáfora o quitarlo |
| M13 | línea 27 | «sombra obscura» es redundante y usa una grafía arcaica | «la sombra» |
| M14 | cap. 4 | Empédocles habla sobre todo de *Philotēs* (y de Afrodita/Cipris) más que de *Philia* | anotarlo una vez |
| M15 | línea 57 y cap. 6 | «el Antiguo Testamento llamó Sofía»: en hebreo es *Jokmá*; *Sofía* es el término griego de la Septuaginta; y *Sabiduría* 7-10 es un libro deuterocanónico, ausente de la Biblia hebrea y protestante | precisarlo, porque el público latinoamericano es mixto |
| M16 | título y texto | «homo-diáfano», «Homo Diáfano» y «HOMO DIÁFANO» conviven. Es un término híbrido (latín y español) y probablemente acuñado por el autor: Gebser habla de *diafanidad*, no de «homo diaphanus» (PLAUSIBLE) | fijar una sola forma (por ejemplo, *homo diáfano* en cursiva) y decir que la expresión es propia |
| M17 | líneas 9 y 51 | «marshmallows» (en Costa Rica, «malvaviscos»); «en casa de mis abuelas» frente a «abuelos» en la línea 41; «empedocleo» (cap. 4) | revisar el registro local, la coherencia y la forma adjetiva |

---

## 4. Verificación de datos y fuentes

Leyenda: **CORRECTO** = coincide con lo que conozco. **INEXACTO** = hay que corregirlo. **PLAUSIBLE** = es razonable pero hay que comprobarlo en la fuente. **HIPÓTESIS** = es una tesis discutida que no debe presentarse como un hecho.

| Afirmación | Estado | Nota |
| --- | --- | --- |
| Han: sociedad del rendimiento, autoexplotación, *La sociedad paliativa* | CORRECTO | *La sociedad del cansancio* (2010) y *La sociedad paliativa* (2020). «Anestesia» encaja con la algofobia de Han. Lo de la «realidad virtual generada por algoritmos» es una extrapolación del autor y conviene señalarla. |
| Gebser, *Origen y presente*: cinco estructuras (arcaica, mágica, mítica, mental, integral), que no son etapas, con modo eficiente y deficiente | CORRECTO | Lo integral es *aperspectivo*. La «diafanidad» (*Diaphanität*) es un término de Gebser. |
| Gebser: polaridad (mítica) que se degrada en dualidad (mental) | CORRECTO | |
| Pueblos antiguos que «integraban» niveles de conciencia | INEXACTO frente a Gebser | Ver C2. |
| «Homo diáfano» como término de Gebser | PLAUSIBLE que sea del autor | Ver M16. |
| Gebser en contra del Übermensch | PLAUSIBLE | Comprobar en *Origen y presente* (pasajes sobre Nietzsche y sobre la voluntad). |
| Jung, *Aion*: los dos peces de Piscis | CORRECTO | *Aion*, cap. 6. |
| Imaginación activa como término de Jung | CORRECTO | La definición es imprecisa (M10). |
| Kingsley: Parménides y Empédocles como *iatromantis* | CORRECTO en cuanto a lo que dice Kingsley; HIPÓTESIS en la disciplina | *In the Dark Places of Wisdom* (1999) y *Ancient Philosophy, Mystery and Magic* (1995). |
| Kingsley: Aidoneo/Hades = fuego, Nestis = agua y Perséfone | CORRECTO (lectura de Kingsley) | La lectura estándar asocia Aidoneo con la tierra o el aire. |
| *Rhizomata*, Philia y Neikos | CORRECTO con matiz | Ver M14. |
| Kingsley, *Catafalque* | CORRECTO | 2018. Ver I8. |
| Ra se une con Osiris a medianoche | CORRECTO | Libros del inframundo (*Amduat*): la unión de Ra y Osiris en la hora central de la noche. |
| Isis reúne los pedazos de Osiris | CORRECTO | Versión de Plutarco, *De Iside et Osiride*. |
| Perséfone sube cada primavera «para celebrar sus misterios eleusinos» | INEXACTO | Los Grandes Misterios eran en otoño (Boedromión) y los Menores en primavera. |
| Kykeon como «té enteógeno» | HIPÓTESIS | Wasson, Hofmann y Ruck (1978); Muraresku (2020). |
| «Morir antes de morir para nunca morir» como fórmula eleusina | PLAUSIBLE que esté mal atribuida | Suele vincularse a la tradición sufí y a Angelus Silesius. |
| Delfos: «Conócete a ti mismo» en el templo de Apolo | CORRECTO | |
| Hermetismo: «como es arriba, es abajo» | CORRECTO en el origen, mal aplicado | *Tabla Esmeralda*. Ver M9. |
| Job escrito «hace 25 siglos» | PLAUSIBLE | Se suele fechar entre los siglos VI y IV a. C. |
| Job en el sterquilinio | CORRECTO | En la Vulgata, Job 2,8: «sedens in sterquilinio». En el hebreo y la RV1960: «en medio de la ceniza». |
| Job 28: «El abismo dice: No está en mí; y el mar le dice: Ni conmigo» | CORRECTO en lo esencial, cita inexacta | RV1960, Job 28,14: «…Y el mar dijo: Ni conmigo». Ver I1 (v. 23 y 28). |
| *In stercore invenitur* como fórmula alquímica | PLAUSIBLE / CORRECTO | Jung la cita en sus obras sobre alquimia. Buscar el lugar exacto (*Obra completa*, vols. 12-14) y su fuente original. |
| La Flor de Oro como «libro alquímico milenario chino» | INEXACTO | Es del siglo XVII y se atribuye a Lü Dongbin. Ver I2. |
| La Flor de Oro usando *in stercore* | INEXACTO | Es una fórmula latina europea. |
| *Shishen* como «afuera o mente cognitiva» | Parcial | 識神, espíritu consciente o discursivo, frente a *yuanshen*. |
| Tezcatlipoca como «Espejo Humeante», Necoc Yaotl, tensión con Quetzalcóatl | CORRECTO | |
| Mictlán como origen, no solo como castigo | CORRECTO | En la *Leyenda de los Soles*, Quetzalcóatl baja al Mictlán por los huesos para crear a la humanidad. Buen apoyo para la tesis. |
| Uku Pacha como mundo de abajo y de la fertilidad | CORRECTO | Se propone cortarlo (C6). |
| Awá y awápa (médico tradicional bribri; plural) | CORRECTO | |
| Úsuré, la casa cónica como modelo del cosmos | PLAUSIBLE | La casa cónica bribri como imagen del universo está bien documentada. Normalizar la ortografía. |
| Sulár como «reflejo subterráneo» de la casa | PLAUSIBLE / INCIERTO | La idea de un cono invertido bajo la tierra existe, pero hay que comprobar el término. En bribri, *Sulá* es también el nombre de quien da forma a las personas en el inframundo. No confundir los dos. |
| Siã, las piedras sagradas del awá | PLAUSIBLE | Comprobar la ortografía (*sia'*) y si es apropiado publicarlo (C5). |
| Carlos Aguilar, *Religión y magia* | PLAUSIBLE | Título completo probable: *Religión y magia entre los indios de Costa Rica de origen sureño* (1965). Se le reconoce sobre todo como arqueólogo. |
| Proverbios 8 (Sabiduría presente antes de la creación) | CORRECTO | Prov 8,22-31. |
| *Aporrhoia* y *apaugasma* | CORRECTO | Sab 7,25-26. |
| *Episkiazō* | CORRECTO | Lc 1,35. |
| *Gennaō* | CORRECTO | Mt 1,16 y 1,20. |
| Sofía desplazada por el Logos | HIPÓTESIS | Es una lectura teológica concreta; hay que citar a sus autores. |
| Campbell sobre el nacimiento virginal | PLAUSIBLE | Buscar la obra exacta (*Las máscaras de Dios* o *El héroe de las mil caras*). |
| Blake, *El matrimonio del cielo y el infierno* y los grabados de Job | CORRECTO | c. 1790-93; *Illustrations of the Book of Job* (1826), de dominio público. |
| Respiración holotrópica con «respaldo clínico sólido» | INEXACTO | La evidencia es limitada y su origen es moderno (los Grof, años 70). Ver C4. |
| Psilocibina para la depresión | CORRECTO con matices | Hay ensayos de fase 2 sólidos y la fase 3 está en marcha. No hay aprobación general. Comprobar el estado regulatorio a la fecha de publicación. |
| Mitocondrias heredadas de la madre | CORRECTO | La asociación con el pneuma es una metáfora. |

**Ediciones en español que conviene fijar:**
- Gebser: *Origen y presente* (Atalanta).
- Kingsley: *En los oscuros lugares del saber* (Atalanta).
- Han: Herder.
- Jung: *Obra completa* (Trotta).
- Wilhelm y Jung: *El secreto de la Flor de Oro* (Paidós).
- Biblia: elegir *una* traducción de referencia (RV1960 o Biblia de Jerusalén).

---

## 5. Ajustes propuestos a la estructura

**El principio del cambio:** el prólogo ya sugiere la forma del libro con «la semilla del abuelo» y «la otra mitad de la semilla». La propuesta es que las partes sigan ese mapa: diagnóstico → la mitad del abuelo (fuego y tradiciones) → el descenso en sí → la mitad femenina y el regreso.

| Parte | Capítulo propuesto | Cambio respecto a la versión actual |
| --- | --- | --- |
| **I. La fractura** | 1. Job sobre la ceniza y la sociedad del rendimiento | Añadir la **escena concreta de la caída** (C3) y la **paradoja del entrenador**. Han y Platón se quedan aquí. Job plantea la pregunta (con el v. 28 honesto, I1). **La Flor de Oro sale de aquí** y pasa al cap. 7. Añadir «Límites». |
| | 2. El mapa de Gebser | Mantener, con *Aion* reducido. Añadir **«Límites»: la tentación romántica** (C2). Buscar un ancla concreta en el trabajo de entrenador (I6). |
| | 3. El beso de la sombra | Mantener: es el primer descenso personal y anticipa el método. Añadir Delfos en un párrafo y «Límites» (publicar un material íntimo propio y las limitaciones de interpretarse a uno mismo). |
| **II. La semilla del abuelo** | 4. El fuego de Hades: Empédocles **y Parménides** | **Integrar a Parménides** (incubación, Velia, *iatromantis*), porque el prólogo lo promete. Eleusis y Egipto quedan en una o dos páginas como mucho. Distinguir la lectura estándar de la de Kingsley (I8). |
| | 5. El espejo vivo de América | **Convertirlo en el corazón del libro**, porque es lo que lo diferencia. Que los awápa ocupen la mayor parte y Tezcatlipoca vaya en segundo plano. **Cortar el Uku Pacha** y dejar Mictlán en un párrafo (como origen, según la Leyenda de los Soles). Consultar a las comunidades y fijar la ortografía (C5). |
| **III. El descenso** | 6. In stercore invenitur: alquimia, Job y Blake (antes cap. 7) | Aquí se **responde a la pregunta del cap. 1**. Llevar aquí la Flor de Oro, bien fechada, y el hermetismo (la *Tabla Esmeralda*). **Cortar el gnosticismo y Abraxas**, o dejarlos en una nota. Sugerencia: usar **los 21 grabados de Job de Blake**, de dominio público, como hilo visual del capítulo o de todo el libro, con estaciones de caída y restauración. |
| | 7. Las tecnologías del umbral (antes cap. 8) | Ordenar los métodos por nivel de evidencia, con una tabla (C4). Remitir al cap. 3 para la imaginación activa. Añadir aviso médico y legal, y «Límites». Incluir la cuestión de la apropiación (mazatecos, ayahuasca). |
| **IV. La otra mitad y el regreso** | 8. La otra mitad de la semilla: Sofía, Isis y las dueñas de los rituales (antes cap. 6) | **Moverlo de la Parte II a la IV.** Así continúa de forma natural en el cap. 9: la abuela y la madre son «dueñas de los rituales» y la esposa es su heredera. **Añadir a Isis**, figura que se asoció a Sofía en la época helenística. **Reducir la parte de Campbell y la filología** a una sección. Distinguir mujer real, ánima y Sofía (I10). |
| | 9. El homo diáfano | Escribir **«del Übermensch al homo diáfano»** (C1). Discutir con *Catafalque* en lugar de usarlo como garantía (I8). Como prueba de vida: la mesa familiar **y la forma de entrenar hoy** (C3). Añadir «Límites». |

**Cortes y reducciones:**
- **Cortar:** Uku Pacha, gnosticismo y Abraxas, la promesa general de «Oriente».
- **Reducir a una nota o un párrafo:** Campbell, Egipto, Mictlán y Delfos.
- **Fusionar:** que el motivo del estiércol, la Flor de Oro y el *in stercore* aparezca en un solo lugar (cap. 6 nuevo).
- **Añadir:** un hilo transversal sobre el cuerpo que entrena. Puede ser un apartado breve al final de cada capítulo, «En la pista», donde el entrenador traduce la idea del capítulo a la práctica corporal. El libro ganaría una voz propia y la paradoja quedaría resuelta en el propio texto.

**Alternativa conservadora:** si el autor prefiere mantener el orden actual, los cambios imprescindibles son cuatro: C1, la Flor de Oro solo en el cap. 7, Parménides en el cap. 4 y «Límites» en todos los capítulos.

---

## 6. Próximos pasos para empezar a escribir

1. **Una página de decisiones**, antes de redactar:
   - **Lector:** propuesta de público principal: adultos de 35 a 55 años, profesionales o deportistas agotados por el rendimiento, con interés por la psicología y la espiritualidad pero sin formación académica.
   - **Tesis en una frase** y **promesa al lector**: qué podrá hacer o ver al terminar el libro.
   - **Extensión:** referencia de unas 60.000-75.000 palabras en total, unas 6.500-8.000 por capítulo, con un prólogo o introducción de unas 2.500.
   - **Tratamiento del lector:** elegir *tú*, que funciona en toda Hispanoamérica, y quitar «amigos».
   - **Títulos comparables:** Richard Rohr, *Volar cayendo* (*Falling Upward*); James Hollis, *El paso del medio*; Kingsley, *En los oscuros lugares del saber*; Muraresku, *La llave de la inmortalidad*; Pollan, *Cómo cambiar tu mente*; Clarissa Pinkola Estés.
2. **Hoja de estilo:**
   - conciencia o consciencia
   - la forma de *homo diáfano*
   - la ortografía del bribri y el diccionario de referencia
   - una traducción bíblica única
   - el sistema de citas (notas al final, autor y año)
   - cursiva para términos en griego y latín y criterio de transliteración
3. **Una ficha por capítulo** de una página:
   - la escena (lugar, fecha y personas)
   - la pregunta del capítulo
   - de 3 a 5 fuentes primarias con su edición en español
   - el apartado «Límites»
   - el puente hacia el capítulo siguiente
   - si se adopta el hilo transversal, la nota «En la pista»
4. **Un registro de datos por verificar:** empezar con la tabla de la sección 4 y marcar cada línea como verificada, con la página de la fuente.
5. **Trabajo de campo y archivo antes del cap. 5:**
   - las obras completas de Carlos Aguilar Piedra
   - conversaciones con la familia sobre las noches de la fogata y lo que el abuelo decía de ellas
   - contacto con personas bribris o cabécares y con investigadores de la UCR
   - permisos explícitos si se publican datos de ceremonias
6. **Capítulo de muestra:** escribir primero el **cap. 3 (la sombra)** o el **cap. 5 (Talamanca)**. El 3 tiene el material personal más fuerte y el 5 es la diferencia de mercado. Con el prólogo revisado y la estructura, forma el paquete para enviar a editoriales o agentes.
7. **Revisar el prólogo** con la lista de esta revisión: C1, C2, I1, I2, I3, I7, I9, I10, I11 y las correcciones menores M1-M13. Recortar los términos técnicos y adelantar la tesis.
8. **Lectores externos:**
   - un psiquiatra o psicólogo clínico para el cap. 8
   - un especialista en filosofía antigua para el cap. 4
   - una persona bribri o un especialista en estudios bribris para el cap. 5
   - dos o tres «lectores sin contexto» del público objetivo para el prólogo
9. **Permisos de imágenes:**
   - los dibujos del autor, sin problema
   - la imagen generada con IA, para la que hay que revisar la política de la editorial
   - los grabados de Blake, de dominio público
   - posibles fotografías del archivo familiar

---

*Revisión ejecutada por el sintetizador EGM. No se pudieron lanzar subagentes en este entorno: ver «Estado de los revisores».*
