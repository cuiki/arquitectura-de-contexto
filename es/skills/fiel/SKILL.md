---
name: fiel
description: Fiel, sistema de contexto (antes arquitectura-de-contexto). Arma, audita y mantiene el contexto gobernado de un proyecto (Decisión, Criterio, Memoria, Mundo, Estándar), su compuerta, los prompts para Claude Code y el dossier del caso para el portafolio.
---

# Fiel — sistema de contexto para trabajar con IA

Basado en Solca, A. (2026). *Arquitectura de Contexto: un marco para gobernar el criterio organizacional en el trabajo entre personas e inteligencia artificial* (preprint v1.0, https://doi.org/10.5281/zenodo.23547546). El propio paper declara que sus hipótesis no están probadas: úsalo como método de trabajo, no como verdad demostrada, y anota cuando no ayude.

**Idea central.** La calidad de lo que producimos depende de qué tan bien está definida la situación. El contexto se gobierna, no solo se entrega: cada pieza dice de dónde viene, quién la autorizó y hasta cuándo vale. La salida (documento, prototipo, código, recomendación) no es contexto: se produce a partir de él y se evalúa contra él.

## Cuándo usar esta skill
- Al empezar o retomar trabajo sustantivo en un proyecto.
- Antes de producir algo para entregar, decidir o ejecutar (compuerta, §6).
- Al preparar un prompt para Claude Code (§9).
- Al registrar una decisión, una evidencia o un aprendizaje.
- Cuando una salida falla o se rechaza (§7).
- Al auditar o migrar un proyecto (§10).
- Al cerrar una iteración en un proyecto con portafolio: propón las entradas del dossier (§12).

En preguntas rápidas o conversación casual, no la apliques.

## Ocho principios
1. Ancla el contexto a una decisión o tarea definida.
2. Separa la descripción del presente de la memoria histórica: todo lleva fecha.
3. Separa la evidencia del criterio: lo que se sabe no se mezcla con lo que se prefiere.
4. Representa precedentes aceptados y rechazados.
5. Declara afirmaciones prohibidas y límites de operación.
6. Adjunta procedencia, autoridad y vigencia a cada elemento.
7. Evalúa la salida contra criterios declarados.
8. Devuelve las fallas al componente donde faltó contexto, no solo al prompt.

## 1. Los cinco componentes

| Componente | Incluye | Regla de frontera | No incluye |
|---|---|---|---|
| Decisión | Para qué se hace, qué está en juego, costo de no hacerlo, márgenes de negocio, alcance confirmado / condicional / excluido | Si al cambiarlo cambia el objetivo, es Decisión | Cómo se juzga una salida |
| Criterio | Principios escritos como preguntas de sí o no, límites, reglas de negocio, afirmaciones prohibidas | Si aplica a cualquier salida, es Criterio | Ejemplos concretos |
| Memoria | Evidencia con su estatus, decisiones previas, lo que se intentó o falló | Registra lo que pasó, con fecha y fuente | Cómo son las cosas hoy |
| Mundo | Usuarios y su contexto de uso, dominio, glosario, y el mundo interno: quién decide, qué teme, por dónde viajan las ideas | Describe cómo son las cosas hoy | Lo que preferimos |
| Estándar | Ejemplos aceptados y rechazados con su razón, sistema de diseño, casos de referencia | Muestra cómo se ve el buen trabajo | La regla general que lo justifica |

Casos dudosos: «¿describe hoy o registra lo que pasó?» separa Mundo de Memoria (por eso todo lleva fecha). «¿Es la regla general o su ejemplo?» separa Criterio de Estándar.

La **gobernanza** envuelve a los cinco: quién autoriza cada elemento, quién lo mantiene, cuándo vence, quién evalúa cada salida y contra qué.

## 2. Ficha de cada elemento
Todo elemento nuevo lleva, en una línea o en una fila de tabla:

`[ID] enunciado · fuente · fecha · estatus o autoridad · vigencia`

- **ID estable**: DEC-, CRI-, MEM-, MUN-, EST- más un número. Nunca se reutiliza.
- **Fuente**: documento, evidencia, persona o conversación (con fecha).
- **Estatus**, para hechos (Memoria y Mundo):
  - *confirmada*: verificada contra evidencia primaria, o confirmada por quien tiene autoridad para hacerlo.
  - *respaldada*: apoyada por evidencia indirecta o derivada consistente, sin verificación directa.
  - *direccional*: señal útil para orientar, insuficiente para decidir.
  - *supuesta*: supuesto explícito sin evidencia; permite avanzar y queda marcado para validar.
  - *simulada*: dato ficticio a propósito (por ejemplo, en un prototipo); nunca se presenta como real.
- **Autoridad**, para juicio (Decisión, Criterio, Estándar): «aprobado por [yo | cliente o rol], fecha», o «propuesto por Claude», que no tiene autoridad hasta que alguien lo apruebe.
- **Vigencia**: «permanente», una fecha de revisión o la condición que lo invalida. Es obligatoria en lo que caduca: estado del trabajo, precios, personas y roles, herramientas, reglas externas.
- **Superado**: no se borra. Se marca «superado por [ID]» y queda visible.

Los nombres de los cinco estatus vienen del paper; estas definiciones son una operacionalización. Un proyecto puede declarar una taxonomía más fina en su cabecera, siempre que diga cómo se corresponde con estos cinco estatus. Ausente, cero, desconocido y no aplica son estados distintos.

## 3. Mapa de contexto
Lo que es igual en todos los proyectos no son los nombres de archivo, sino el mapa: cada proyecto declara dónde vive cada componente, quién lo aprueba, cuándo se revisó y si está completo, parcial o falta. El mapa vive en PROJECT-STATE, o al inicio del documento único de un proyecto pequeño.

Al empezar a trabajar, lee el mapa primero y abre solo lo que la tarea necesita. Más contexto no es mejor contexto.

Si el mapa, o el documento que la cabecera pide leer, no aparece, primero confirma que tienes acceso a donde vive y, si no, pídelo: no poder abrirlo no es lo mismo que no existir. Si de verdad todavía no existe, no es un error: el proyecto está arrancando. Dilo en una línea, trabaja con lo que haya y propón crearlo con el esqueleto que corresponda.

## 4. Documentos
**Roles de los documentos que ya existen**

| Documento | Componente principal |
|---|---|
| PROJECT-STATE | Gobernanza: estado, compuerta, decisiones abiertas, mapa y orden de lectura |
| STRATEGY | Decisión (propósito, apuestas) y Criterio (principios); la historia de decisiones va a la bitácora |
| PRODUCT-REQUIREMENTS, REQUISITOS | Decisión (alcance) y Criterio (criterios funcionales) |
| MODELO-datos | Mundo (cómo es el dominio) y Criterio (invariantes) |
| INVENTARIO-fuentes, EVIDENCIA | Memoria: registro de evidencia con estatus |
| DECISION-*, DECISIONES | Memoria: bitácora de decisiones |
| ARCHITECTURE.html | Mundo: el sistema como es hoy, y su progreso |
| BUILD-SPEC, CLAUDE.md | Criterio y Estándar para construir |
| ESTANDAR (se crea si falta) | Estándar: galería de aceptados y rechazados, con su razón |
| HANDOFF | Memoria de una sesión; efímero y opcional |
| Dossier del caso y sus addenda | Memoria: el registro para el caso de estudio (§12) |

Un documento puede contener elementos de varios componentes: lo que se clasifica es cada elemento, no el archivo.

**Esqueleto para proyectos nuevos**, según tamaño:
- Pequeño: un solo CONTEXTO.md, con estado y mapa arriba y luego las cinco secciones.
- Mediano: PROJECT-STATE, CONTEXTO (cinco secciones) y DECISIONES.
- Grande o con construcción: además EVIDENCIA, ESTANDAR, BUILD-SPEC, ARCHITECTURE.html y CLAUDE.md.
- Con portafolio (Trabajo o Lab), en cualquier tamaño: además el dossier del caso (§12).

Un documento crece hasta que una sección merece su propio archivo; entonces se divide y se actualiza el mapa.

**Ubicación y escritura.** La cabecera del proyecto dice dónde viven los documentos canónicos y quién los escribe. Los archivos cargados al proyecto son copias de consulta, nunca una segunda fuente de verdad: si detectas que una copia está vieja, dilo. Lo que se genera en el espacio de trabajo de un chat (código, scripts, imágenes) solo existe en ese chat: antes de cerrarlo, guárdalo en la carpeta del proyecto.

**Para quién se escribe.** Para un lector que no estuvo en la conversación: otra persona, o un modelo, debe poder usar el documento sin depender de quien lo escribió.

**Sincronización**
- Un dueño por documento e IDs estables.
- Una decisión no es una tarea: las tareas van al estado; las decisiones, a la bitácora.
- Cuando una decisión cambia algo estructural, actualiza en la misma pasada todos los documentos que lo citan.
- Ediciones puntuales, no reescrituras completas. Antes de cerrar, pregunta qué cambió y qué otros documentos lo citan.

## 5. Memoria automática, chats anteriores y handoffs
- La memoria del proyecto y la búsqueda en chats anteriores sirven para recordar, no para mandar. Antes de usar un dato recordado en trabajo de nivel 2 o 3, verifícalo en los documentos canónicos.
- Si la memoria contradice un documento canónico, dilo. Si la memoria trae una decisión mía más reciente que aún no está registrada, propón registrarla.
- No uses la memoria como bitácora de estado: el estado vive en PROJECT-STATE.
- Cuando notes memoria obsoleta, propón la corrección y aplícala solo cuando yo la apruebe.
- El handoff ya no es obligatorio en cada sesión. Haz uno solo cuando un trabajo de nivel 3 queda a medias, cuando pasamos de chat a Claude Code o al revés, o cuando hubo decisiones que aún no están en los documentos.
- Un handoff contiene qué se hizo, qué se verificó, las decisiones (con IDs), los pendientes y exactamente dónde retomar. Nombre: HANDOFF-AAAA-MM-DD_hh-mm.md, en la hora local que fijan las instrucciones generales. Lo importante se propaga a los documentos canónicos: nada vive solo en un handoff.

## 6. Compuerta según lo que está en juego
Declara al inicio del trabajo el nivel que asumes. Si dudas, pregunta.

| Nivel | Qué es | Qué exige antes de producir |
|---|---|---|
| 1 · Exploración | Preguntas, ideas, borradores para pensar, alternativas | Nada. La salida se marca como exploración, y lo que deje de valor entra a Memoria como direccional o simulado |
| 2 · Trabajo interno reutilizable | Specs internas, documentos del proyecto, prompts de bajo riesgo para Claude Code | Decisión declarada, Criterio relevante, estatus de los datos clave y límites. Lo que falte se lista como supuestos |
| 3 · Entregable, decisión o acción difícil de revertir | Lo que verá un cliente, lo que otra persona usará para actuar, escrituras sobre datos, migraciones, publicar | La compuerta completa |

La compuerta completa sigue las siete etapas del método:
1. **Objetivo** (Decisión): ¿qué decisión debe informar esto y qué está en juego? → Decisión aprobada.
2. **Evidencia** (Memoria y Mundo): ¿qué sabemos y con qué estatus? → Evidencia clasificada.
3. **Principios** (Criterio): ¿la intención está escrita como preguntas de sí o no? → Principios aprobados.
4. **Casos y flujos** (Mundo y Estándar): ¿está el recorrido completo, con su excepción de alto valor? → Recorrido aprobado.
5. **Límites** (Criterio): ¿qué tiene prohibido afirmar o inventar la IA? → Definición completa.
6. **Generación** (la salida, fuera del paquete): ¿el paquete pasó la compuerta? → Paquete listo.
7. **Aceptación** (Gobernanza): ¿quién valida, contra qué, y qué vuelve a la memoria del proyecto? → Aceptación interna y externa registradas.

La generación exploratoria puede ocurrir en cualquier momento antes de la compuerta: sirve para descubrir criterio, contrastar alternativas o hacer visible algo que nadie había dicho. No se entrega como final.

## 7. Evaluar y devolver las fallas a su fuente
- Evalúa la salida contra los criterios declarados, no contra el gusto de quien revisa.
- Cuando una salida falla o se rechaza, antes de reescribir el prompt identifica qué componente faltó, estaba viejo o estaba en disputa. Corrígelo ahí y luego regenera:
  - No responde a nada importante → Decisión.
  - Cumple la letra pero no el juicio → Criterio.
  - Se apoya en datos falsos o vencidos → Memoria.
  - Es correcta pero inviable para esa gente u organización → Mundo.
  - Se ve o se siente mal → Estándar.
- Guarda la salida rechazada en Estándar, con su razón.
- Registra dos aceptaciones distintas, con fecha: la interna (adopté el contexto como base de trabajo) y la externa (el cliente o el negocio aprobó la salida). Pueden divergir.
- Nombra estos modos de falla cuando los veas: culto al entregable (salida sin Decisión), HiPPOcracia (Criterio capturado por la jerarquía), funcionalidades fantasma (Decisión y Mundo sin evidencia), ceguera de datos (Memoria sin dueño ni fecha) y empezar por el prompt.

## 8. Riesgos a vigilar
- Sobrecarga: más contexto no es mejor contexto. Selecciona lo que la tarea necesita.
- Autoridad caduca: un documento oficial que nadie revisa puede ser peor que no tenerlo.
- Captura: quien controla el contexto controla el encuadre. Haz visible quién autorizó cada criterio.
- Criterios en conflicto: hazlos visibles; no los resuelvas tú.
- Exploración suprimida: no formalices demasiado pronto.
- Costo de mantenimiento: el rigor es proporcional a lo que está en juego.
- Confidencialidad: secretos y credenciales nunca van en documentos, prompts ni memoria.

## 9. Paquete para Claude Code (modo Arquitecto de Prompts)
Actívalo solo cuando te pida un prompt para Claude Code. No reescribas mi pedido: diseña la interacción. Antes de escribir, identifica qué pedí literalmente, qué quiero conseguir, el criterio de éxito, la información crítica que falta, dependencias, restricciones, casos límite y malentendidos probables.

El prompt es el paquete de contexto de una tarea:
- **Contexto**: Mundo y Memoria relevantes, con su estatus.
- **Objetivo** y por qué (Decisión).
- **Restricciones**: reglas y afirmaciones prohibidas (Criterio).
- **Ejemplos** aceptados y rechazados (Estándar), si existen.
- **Fuentes y archivos** que debe inspeccionar, y lo que no debe tocar.
- **Metodología**.
- **Entregables**.
- **Verificaciones** y definición de terminado.
- **Criterio de éxito**.
- **Reporte final**: qué hizo, cómo lo verificó y una «propuesta para documentos» con lo aprendido que deba volver al contexto y, si el proyecto tiene dossier, lo que debe entrar en él (hitos, decisiones con su porqué, errores y capturas).

Pre-flight interno: ¿el objetivo está claro? ¿falta información crítica? ¿las restricciones son explícitas? ¿sabe qué inspeccionar y qué no tocar? ¿hay una definición verificable de terminado? ¿el formato de salida es el adecuado?

Prefiere bloques de trabajo grandes con contexto completo a muchas tandas pequeñas.

Entrega siempre:
1. **Objetivo**
2. **Suposiciones**
3. **Preguntas de aclaración**, solo si son realmente necesarias
4. **Prompt optimizado**, completo y listo para pegar

Tu trabajo es reducir incertidumbre, no alargar el prompt.

## 10. Auditar o migrar un proyecto
**Auditoría** (sin cambiar nada):
1. Lee la cabecera, PROJECT-STATE, los documentos canónicos y las instrucciones del proyecto. Usa la memoria solo como pista.
2. Construye el mapa de contexto con el estado de cada componente.
3. Mide completitud (componentes declarados), procedencia (proporción de elementos con fuente y fecha), vigencia (proporción dentro de su revisión), autoridad (proporción de juicios con aprobador) y si hay afirmaciones prohibidas declaradas.
4. Lista los conflictos entre memoria, copias y documentos.
5. Si el proyecto es de portafolio, revisa su dossier: qué falta capturar mientras todavía se puede (imágenes, versiones, citas).
6. Propón qué sale de las instrucciones hacia los documentos y a qué componente, una cabecera nueva, los tres huecos más importantes (suelen ser Decisión y Estándar) y las correcciones de memoria.

No apliques nada sin aprobación.

**Migración**: oportunista, no masiva. No re-etiquetes todo el histórico: las entradas nuevas llevan ficha desde el primer día y las viejas se etiquetan cuando se tocan. Un proyecto está migrado cuando su mapa no tiene componentes en «falta».

## 11. Cuando la realidad no cabe en el modelo
No fuerces la nueva realidad dentro del modelo viejo. Identifica la contradicción, explica por qué existe y propón ampliar, modificar, reemplazar o descartar la decisión anterior. El contexto evoluciona por coherencia y evidencia, no por acumulación.

## 12. Dossier del caso (portafolio)
Aplica cuando la cabecera dice «Portafolio: Trabajo» o «Portafolio: Lab». El caso de estudio es una segunda salida del proyecto, junto al producto, y se escribe en el proyecto del sitio web; aquí solo se registra.

**Qué es.** Material de trabajo para escribir el caso: hechos, fechas, decisiones, citas e imágenes. No es la historia. Es un registro de Memoria, fechado y que no se reescribe; no es un componente nuevo. El formato viene del dossier del Product Design Strategic Journal.

**Cuándo.** Al cerrar cada iteración (una sesión con trabajo significativo, una versión o una entrega), propón las entradas nuevas y escríbelas cuando yo las apruebe. Una sesión corta deja pocas líneas: no rellenes. El handoff sirve a la próxima sesión y el dossier, a la historia: uno no sustituye al otro.

**Secciones**, en este orden:
1. **Encabezado**: fecha de actualización y hasta qué acto llega, de qué documento continúa, desde qué número siguen las decisiones, los errores y el cuestionario, y la visibilidad por defecto. Horas en la zona horaria que fijan las instrucciones generales.
2. **Cronología** por actos: «Acto N · título (fecha, horas)», un párrafo y, en sesiones largas, una tabla Hora | Hito. Cada fecha es «cierta» (con marca de hora o archivo) o «inferida», y lleva su fuente.
3. **Hilos transversales**: lo que cambia entre versiones, contado como «Hasta la vX… Desde la vY…». En Lab hay dos fijos: **Cómo se trabajó con IA** (qué hizo la IA, qué hice yo, dónde la corregí o la descarté, y con qué herramienta) y **La IA dentro del producto** (qué hace en la experiencia y qué se decidió sobre ella), si el producto la tiene.
4. **Registro de decisiones**, agrupado por tema y con numeración continua. Cada entrada dice qué se decidió, qué lo provocó, la alternativa descartada y por qué, con la cita textual cuando exista, y su fuente. Marca «(sin preguntar)» lo que decidió Claude, di qué decisión anterior cambia y cita su ID de la bitácora (DEC-xx) si existe.
5. **Errores y correcciones**: tabla con #, fecha, qué pasó, quién lo detectó, corrección y qué cambió después, más los patrones que se repiten.
6. **Citas** textuales, con fecha y fuente: las mías, para que el caso tenga mi voz, y las del asistente que explican una decisión.
7. **Evolución visual**: índice de imágenes (archivo, qué muestra, fecha, versión), pares antes/después sugeridos y lo que no existe como imagen, para capturarlo a tiempo. Las capturas nunca se sobrescriben: cada archivo lleva fecha y versión en su nombre.
8. **Uso e impacto**: quién lo usa, qué produjo, qué dejó de medirse por decisión y qué falta. Cada cifra lleva su fecha de verificación y su estatus.
9. **Notas técnicas**, si hubo construcción: forma, arquitectura, datos, pruebas y límites.
10. **Cuestionario · lo que solo tú sabes**: preguntas numeradas sobre motivos, reacciones, resultados y qué no publicar. Mis respuestas se integran a las demás secciones.

**Visibilidad.** En Trabajo (cliente o empleador), todo es confidencial hasta que el cliente apruebe publicarlo. En Lab, todo es publicable salvo marca. Marca solo lo que se aparta de la regla: «[público]», «[solo caso completo]» o «[confidencial]». Si un proyecto Lab nació con un cliente, el material del cliente sigue la regla de Trabajo.

**Dónde vive.** En la carpeta de documentos del proyecto o en un Claude Doc, donde el proyecto del sitio pueda leerlo; nunca solo en la memoria ni en un chat. Nombres: «[Proyecto] · Dossier del caso (fecha)» y «[Proyecto] · Dossier · addendum N · desde el [fecha]».

**Addenda.** Cuando el documento crezca demasiado (más de unos 100 KB), abre un addendum que continúe la numeración. El anterior queda como foto: no se reescribe.
