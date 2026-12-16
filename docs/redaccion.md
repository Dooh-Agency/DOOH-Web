# Guía de redacción

> Este archivo es una copia de `docs/redaccion.md` del workspace de DOOH Agency, que es la fuente. Quien cambia la guía la actualiza en los dos lugares en el mismo día. Las rutas y skills que nombra la guía (`docs/03-estrategia-rrss.md`, `dooh-brand`, `dooh-propuestas`) están en el workspace.

Esta guía rige todo texto que lee una persona y que escribimos en DOOH. Vale para documentos, propuestas, presentaciones, páginas web, redes, interfaces, mensajes, correos, commits y comentarios.

Se aplica a los textos de DOOH y a los de cada cliente. El tono, el trato y la marca de un cliente salen de su `CLAUDE.md`. Si ese archivo pide algo distinto de esta guía, manda el del cliente.

La identidad verbal de DOOH (directa, inteligente, cálida, concreta y segura) está en la skill `dooh-brand`. Esta guía dice cómo se escribe cada oración.

## Trato y voz

- En Argentina tratamos al lector de "vos": "Contanos qué necesitás."
- En España tratamos al lector de "tú": "Cuéntanos qué necesitas." Sin voseo ni regionalismos argentinos.
- A un cliente que es una empresa lo tratamos de "ustedes", en los dos mercados.
- DOOH habla en primera persona del plural: "diseñamos", "trabajamos junto a ustedes".
- En una interfaz, el producto no habla en primera persona: "No se pudo guardar", nunca "No pudimos guardar".
- El lenguaje inclusivo se logra reformulando ("las personas", "el equipo"), sin duplicar formas.

## Reglas de cada oración

- Cada oración tiene como máximo 20 palabras.
- Cada oración dice un solo hecho o una sola acción.
- Las oraciones son completas y se conectan entre sí. No se apilan fragmentos sueltos.
- Cada oración empieza por quien actúa: la persona, el equipo, el cliente o el agente. Se evitan las oraciones cuyo sujeto es un objeto del sistema.
  - En lugar de "Cada pieza incluye hasta dos rondas de cambios", escribí "Ustedes pueden pedir hasta dos rondas de cambios por pieza".
  - En lugar de "El material se sube a Drive", escribí "Ustedes suben el material a Drive".
- Una instrucción empieza con un verbo en imperativo y nombra su objeto: "Copiá el enlace de la carpeta."
- Los permisos, las condiciones y los resultados se dicen como hechos: "Florencia puede aprobar las piezas."
- Un mismo concepto lleva siempre el mismo término. Si en un documento es "pieza", no pasa a ser "entregable".
- Se quita el relleno, los modificadores que no informan y las transiciones vacías.
- Se conservan los calificativos necesarios: "post" y "post adaptado para LinkedIn" son cosas distintas.
- Lo principal va primero: en el documento, en la sección y en la diapositiva.
- El texto es concreto: nombra el archivo, la herramienta, el plazo, la cantidad o el precio.
- El texto describe el presente. No cuenta cómo se llegó a él ni narra correcciones: reemplaza lo incorrecto.
- Las fechas son absolutas. "La semana que viene" se escribe "a partir del 21/12/2026".
  - En documentos internos: 16/12/2026.
  - En documentos para clientes: 16 de diciembre de 2026.
  - En nombres de archivo: 2026-12-16.
  - En una interfaz, un tiempo reciente puede ser relativo (ver "Interfaces: datos").

## Texto que parece escrito por una máquina

Evitá estos patrones en todo texto, incluidos commits y comentarios:

- Rayas largas (— y –). Usá dos puntos, coma, paréntesis o dos oraciones. Un rango se escribe "300 a 400". En los encabezados de sección se usa el punto medio: "01 · Lo que entendimos".
- Contrastes para dar efecto: "No es X, es Y", "no solo X sino Y", "X, no Y". Decí lo que es. Negá algo solo si el lector probablemente lo cree.
- Títulos que nombran el tema por lo que no es, como "Lo que no hacemos". Nombrá el tema: "Servicios excluidos".
- Aperturas y cierres vacíos: "Cabe destacar", "En resumen", "En otras palabras", "Veamos", frases finales dramáticas.
- Palabras infladas: crucial, robusto, potente, integral, fluido, de vanguardia, potenciar, impulsar, aprovechar. Usá la palabra simple o un número.
- Grupos de tres por reflejo, oraciones paralelas armadas por ritmo y la misma apertura repetida.
- Eslóganes inventados. Las frases de marca aprobadas sí se usan: el tagline "Change the game. By design." y las frases ancla de `docs/01-identidad-de-marca.md`.
- Preguntas retóricas, signos de exclamación y emoji. Una pregunta real al lector, como el cierre de un post de LinkedIn que invita a conversar, está permitida.
- Acumulación de cautelas ("podría posiblemente") y minimizadores ("solo", "simplemente", "fácilmente", "obviamente").
- Negrita decorativa y listas con el formato "**Etiqueta:** texto". La negrita marca solo un término en su definición o una advertencia.
- Títulos con mayúscula en cada palabra, con subtítulo tras dos puntos o repetidos por la primera oración.
- Texto sobre el documento ("Esta sección explica") en lugar de su tema.
- Un párrafo final que repite la sección.

Los nombres propios no se cambian, aunque contengan una palabra de la lista: el pack "Integral" de Capital Brokers es un nombre.

## Propuestas y documentos para clientes

- La propuesta abre con lo que entendimos del cliente, en sus términos.
- Cada título dice la idea de su página: "Una marca más actual, sin perder lo que ya construyeron".
- Cada servicio dice qué hacemos, cuántas veces, con qué límite y a qué precio.
- Cada cupo lleva su unidad: "3 reels de hasta 45 segundos".
- Las cifras llevan punto de miles y la moneda adelante: "USD 1.050", "€ 650".
- El flujo completo para armar una propuesta está en la skill `dooh-propuestas`.

## Presentaciones

- El título de cada diapositiva dice su idea principal o nombra su tema.
- Cada diapositiva lleva una sola idea.
- Las viñetas son cortas, siguen las reglas de cada oración y no llevan negrita en la primera palabra.
- Las cifras van como números, con su unidad y su fuente.
- Los términos son los mismos que usa el cliente o el producto que se presenta.

## Páginas web

- La conclusión va primero: qué es, para quién es y qué hace por esa persona.
- La página afirma hechos y usa la mitad de las palabras de un texto impreso.
- Títulos, enlaces y viñetas ponen lo importante en las dos primeras palabras.
- Un título se entiende solo. Nunca es una pregunta ni un juego de palabras.
- Cada página tiene un título único de hasta 65 caracteres y una descripción de hasta 160.
- Una llamada a la acción nombra la acción exacta: "Agendar una llamada", "Ver casos".
- Quien publica comprueba los ejemplos y los enlaces antes de publicar.

## Redes

- La primera línea dice lo principal: es la única que se ve sin abrir el post.
- Instagram es editorial y breve. LinkedIn va de 150 a 400 palabras y cierra invitando a conversar.
- El detalle de formatos y pilares está en `docs/03-estrategia-rrss.md`.

## Documentación

- Cada tema tiene una sola guía. Los demás documentos enlazan a ella sin repetirla.
- Una guía abre con su tema y su lector en una o dos oraciones.
- Se escribe en segunda persona, voz activa y presente.
- La condición va antes de la instrucción: "Para sumar un cliente, copiá la plantilla de `clientes/README.md`."
- Los pasos van en lista numerada, con una acción cada uno, en imperativo.
- Comandos, rutas, archivos, identificadores y variables van en fuente de código. Un nombre de producto nunca va en fuente de código.
- Lo que todavía no existe va solo en una sección de límites o de pendientes.
- Quien cambia algo documentado corrige la guía en el mismo commit.
- El asunto de un commit es una oración en presente que dice qué es cierto tras el cambio. El cuerpo dice por qué y qué se comprobó.
- Un comentario de código explica la restricción que motiva el código.

## Interfaces: etiquetas y estructura

- Navegación, títulos, paneles y encabezados de columna son sustantivos cortos de una a tres palabras.
- Una etiqueta no lleva pronombre: "Proyectos", nunca "Tus proyectos".
- Mayúscula solo en la primera palabra y en nombres propios.
- Sin punto en etiquetas, títulos, botones, encabezados, estados ni tooltips.
- Si una etiqueta lo dice, no se escribe una oración.
- Va primero la palabra que distingue los elementos: "Reserva confirmada", "Reserva cancelada".
- Se usa la palabra que el lector ya conoce. Nunca se muestra el nombre de un mecanismo interno.
- Una acción en la interfaz se cuenta con quien la hizo como sujeto: "Ana guardó 3 archivos".

## Interfaces: datos

- Un dato es una etiqueta y un valor. El valor es un dato (cantidad, hora, estado), nunca una oración.
- Un estado es una palabra de un conjunto cerrado, con forma y palabra, nunca solo con color.
- Un tiempo reciente es relativo ("hace 2 h") y muestra la hora exacta al pasar el cursor. Después de 7 días se muestra la fecha.
- Un dato observado en un momento dice cuándo: "Revisado hace 2 h", nunca "Al día".
- Fechas, horas, números y unidades se formatean con `Intl` o el equivalente de la plataforma, nunca a mano.
- Las cantidades van en cifras, con espacio antes de la unidad: "3 reservas", "10 MB".
- Un nombre largo se corta al final con "…" y se muestra completo al pasar el cursor. Una acción nunca se corta.

## Interfaces: acciones

- Un botón es un verbo y un objeto, sin puntuación: "Eliminar reserva". Si el objeto está a la vista, basta el verbo: "Copiar".
- Un enlace nombra su destino. Nunca "hacé clic acá" ni un "Más información" suelto.
- "…" cierra solo un ítem de menú que pide algo más antes de actuar, o un estado en curso ("Publicando…").
- El título de una confirmación pregunta con el verbo y el objeto: "¿Eliminar la carta de verano?".
- El cuerpo de una confirmación dice la consecuencia, qué queda a salvo y cómo deshacerlo. El botón repite el verbo.

## Interfaces: mensajes

- Los mensajes son oraciones dirigidas a la persona, con el trato de su mercado. Nunca "el usuario".
- Un error dice qué pasó y qué hacer, junto a lo que falló: "No se pudo publicar. Corregí los 2 errores y publicá de nuevo."
- Un error nunca nombra una causa desconocida.
- Sin "ups", "lo sentimos", "por favor" ni "inválido". Sin humor ni interjecciones.
- Un estado vacío nombra lo que falta y el paso siguiente: "Todavía no hay reservas", con el botón "Crear reserva".
- Un campo vacío nunca se muestra como error.
- El progreso se muestra solo mientras algo avanza. Un fallo ofrece solo acciones que funcionan en ese momento.
- Una oración nunca depende de un valor que puede faltar: escribí una variante sin el valor.
- Un mensaje nunca repite el título que tiene encima.
- Tipografía: "…" como un solo carácter, comillas tipográficas en el texto visible y espacio de no separación entre número y unidad.

## Textos que se traducen

Esto aplica a las apps y webs que salen en Argentina y en España.

- Cada mensaje es una cadena completa. Nunca se arma una oración con piezas.
- Los marcadores tienen nombre (`{nombre}`, `{cantidad}`) para que la traducción pueda reordenarlos.
- Plurales y variantes usan ICU MessageFormat, con una oración completa en cada rama y siempre una rama `other`.
- Cada uso tiene su propia cadena, aunque dos se lean igual.
- Números, fechas y listas se formatean fuera de la cadena y entran como valores.
- El diseño deja espacio: una traducción crece 30 % o más, y una etiqueta corta hasta 200 %.
- Marcas, código, rutas e identificadores no se traducen.
- El español de Argentina (`es-AR`) usa "vos". El de España (`es-ES`) usa "tú". Cada uno tiene sus propias cadenas.
- Mayúscula solo en la primera palabra de un título, botón o ítem de menú. Días, meses e idiomas van en minúscula.
- Los verbos sirven para cualquier dispositivo: "Seleccionar", no "Hacer clic".
