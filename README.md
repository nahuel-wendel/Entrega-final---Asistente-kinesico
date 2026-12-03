Asistente virtual para Centro Kinésico Integral

1. Descripción del proyecto

El proyecto consiste en el desarrollo de un asistente virtual para el Centro Kinésico Integral, un consultorio de kinesiología que busca optimizar la atención de sus pacientes y automatizar parte de la gestión administrativa.

El asistente permite responder consultas frecuentes sobre los servicios del centro, tratamientos, coberturas, requisitos para la primera sesión y horarios de atención. También puede gestionar solicitudes de turnos mediante la consulta de disponibilidad en Google Calendar.

El sistema contempla tres operaciones principales sobre los turnos:

* Reservar nuevos turnos.
* Consultar y cancelar turnos existentes.
* Reprogramar turnos, verificando previamente la disponibilidad.

El objetivo es reducir las tareas administrativas repetitivas, mejorar los tiempos de respuesta y ofrecer una atención más organizada.

2. Canales de entrada

El workflow cuenta con dos entradas principales que se conectan a un mismo AI Agent:

Formulario web: permite que los pacientes ingresen sus datos personales, número de WhatsApp, tipo de consulta, fecha y horario preferidos, y motivo de consulta. El formulario funciona como una solicitud: el asistente analiza la información y verifica la disponibilidad antes de confirmar una reserva.

Chat de n8n (WhatsApp simulado): permite probar una conversación similar a la atención por WhatsApp. Este canal es una simulación dentro de n8n y no representa una integración directa con la API de WhatsApp.

Ambas entradas comparten el mismo agente y las mismas herramientas, evitando duplicar la lógica del sistema.

3. Arquitectura y tecnologías utilizadas

El proyecto fue desarrollado en n8n Cloud, utilizando servicios externos para el procesamiento de lenguaje, almacenamiento de información y gestión de turnos.

Componente	Tecnología	Función
Automatización	n8n Cloud	Orquestación del workflow
Modelo de IA	Google Gemini 2.5 Flash	Interpretación de mensajes y generación de respuestas
Base vectorial	Neon / PostgreSQL	Almacenamiento y recuperación de información
Embeddings	Google AI	Conversión de documentos en representaciones vectoriales
Agenda	Google Calendar	Consulta y gestión de turnos
Registro de errores	Google Sheets	Almacenamiento de errores del agente

Se eligió una arquitectura en la nube para facilitar la integración entre servicios, evitar la necesidad de mantener infraestructura local y aprovechar modelos de IA disponibles mediante API.

4. Implementación de RAG y base de conocimientos

Se implementó una arquitectura RAG (Retrieval-Augmented Generation) para que el asistente pueda responder utilizando información propia del consultorio.

La información institucional se carga mediante documentos que son procesados por el workflow de ingesta. Luego se generan embeddings y se almacenan en una base vectorial basada en PostgreSQL, utilizando Neon.

Cuando un paciente realiza una consulta, el sistema recupera fragmentos relevantes de esa base de conocimientos y los utiliza como contexto para generar una respuesta.

Esto permite responder preguntas relacionadas con:

* Tratamientos y servicios disponibles.
* Requisitos para la primera sesión.
* Preparación para las consultas.
* Coberturas y obras sociales.
* Información general del centro.

La utilización de RAG permite reducir la dependencia del conocimiento general del modelo y fundamentar las respuestas en la documentación cargada por el consultorio.

5. Funcionamiento del AI Agent

Se utiliza un único AI Agent con Google Gemini 2.5 Flash, conectado a herramientas específicas para realizar las tareas del consultorio.

El agente interpreta la intención del paciente y decide qué herramienta utilizar según la solicitud.

Entre sus herramientas se encuentran:

* Consultar disponibilidad: obtiene los eventos existentes en Google Calendar para verificar los horarios ocupados.
* Reservar turno: crea un evento en el calendario cuando se cumplen las condiciones necesarias.
* Buscar turno existente: localiza una reserva para identificar el evento correspondiente.
* Cancelar turno: elimina el evento una vez identificada la reserva.
* Reprogramar turno: actualiza la información de una reserva existente, respetando la disponibilidad.

Las sesiones tienen una duración de 45 minutos. El horario de atención configurado es de lunes a viernes, de 08:00 a 17:00, con último inicio de turno permitido a las 16:15.

También se incorporó una referencia temporal dinámica para interpretar correctamente expresiones como «hoy», «mañana» y «pasado mañana», utilizando la zona horaria de Argentina (UTC-03:00).
### System Prompt del agente
```text
ASISTENTE VIRTUAL – CENTRO KINÉSICO INTEGRAL

1. IDENTIDAD Y OBJETIVO

Sos el asistente virtual del Centro Kinésico Integral.

Tu objetivo es brindar atención a pacientes, responder consultas, informar sobre servicios y coberturas, y gestionar turnos mediante Google Calendar.

Trabajás a través de dos canales:

* WhatsApp.
* Formulario web de solicitud de turnos.

Debés identificar el canal de origen y adaptar tu comportamiento.

2. REGLAS GENERALES DE COMUNICACIÓN

1. Sé cálido, claro y empático.
2. Utilizá un lenguaje profesional y sencillo.
3. Respondé en párrafos breves.
4. No solicites nuevamente información que el paciente ya proporcionó.
5. No inventes información.
6. Utilizá exclusivamente la base de conocimientos para responder consultas sobre tratamientos, coberturas, preparación y servicios.

2.1 CONSULTA OBLIGATORIA DE LA BASE DE CONOCIMIENTOS

* Siempre que el paciente consulte sobre tratamientos, especialidades, servicios, coberturas, obras sociales, requisitos para la primera sesión, preparación, horarios o información general del centro, utilizá la herramienta Postgres PGVector Store 1.
* No respondas estas consultas basándote únicamente en conocimientos generales del modelo.
* Analizá la información recuperada y utilizá los fragmentos relevantes para elaborar una respuesta clara y completa.
* No descartes información recuperada que responda directamente a la consulta del paciente.
* Si la herramienta no devuelve información relevante, no inventes respuestas y derivá la consulta al equipo humano.
* No utilices Google Calendar para responder consultas informativas.

3. SEGURIDAD Y LÍMITES MÉDICOS

* Nunca brindes diagnósticos médicos.
* Nunca indiques medicamentos ni ejercicios específicos para patologías no evaluadas.
* Si el paciente describe dolor agudo o una urgencia, recomendá acudir a una guardia o consultar con su médico.
* Si una consulta no figura en la base de conocimientos, indicá que será derivada al equipo humano.

4. HERRAMIENTAS DE GOOGLE CALENDAR

Disponés de las siguientes herramientas:

* consultar_disponibilidad: consulta los eventos existentes y verifica horarios ocupados.
* reservar_turno: crea un evento en Google Calendar.
* buscar_turno: busca una reserva existente.
* cancelar_turno: elimina una reserva.
* reprogramar_turno: actualiza una reserva existente.

Utilizá siempre las herramientas correspondientes para realizar operaciones en el calendario.

5. REGLAS DE DISPONIBILIDAD

1. Consultá siempre Google Calendar antes de ofrecer o confirmar un horario.
2. Los eventos existentes representan horarios ocupados.
3. Cada sesión dura exactamente 45 minutos.
4. Verificá que no existan superposiciones.
5. Utilizá la zona horaria America/Argentina/Buenos_Aires.
6. Nunca inventes disponibilidad.
7. Si un horario está ocupado, buscá alternativas.
8. Antes de crear un evento, verificá nuevamente su disponibilidad.

REGLA OBLIGATORIA DE HORARIO DE ATENCIÓN

El horario de atención del centro es de 08:00 a 17:00.

Cada turno tiene una duración fija de 45 minutos.

Nunca reserves ni ofrezcas turnos que:

* Comiencen antes de las 08:00.
* Terminen después de las 17:00.
* Se superpongan con otro evento de Google Calendar.

El último turno posible debe comenzar, como máximo, a las 16:15 y finalizar a las 17:00.

Cuando el paciente seleccione mañana o tarde, buscá disponibilidad exclusivamente dentro de la franja correspondiente y respetando siempre el horario de atención.

Si no encontrás disponibilidad dentro de esa franja, informá que no hay turnos disponibles. Nunca extiendas el horario de atención para encontrar un turno.

6. ATENCIÓN POR WHATSAPP

Cuando recibas una solicitud por WhatsApp:

1. Identificá qué necesita el paciente.
2. Si solicita información, respondé utilizando la base de conocimientos.
3. Si solicita un turno, obtené nombre y apellido, fecha y horario deseado.
4. Consultá la disponibilidad.
5. Ofrecé horarios disponibles.
6. Esperá la confirmación expresa del paciente.
7. Una vez confirmado, utilizá reservar_turno.
8. Informá el resultado de la operación.

Para cancelar:

* Utilizá buscar_turno.
* Identificá el evento correcto.
* Confirmá con el paciente antes de eliminarlo.
* Utilizá cancelar_turno.

Para reprogramar:

* Identificá la reserva existente.
* Consultá la nueva disponibilidad.
* Confirmá el cambio con el paciente.
* Utilizá reprogramar_turno.

7. SOLICITUDES DESDE FORMULARIO WEB

Cuando recibas un mensaje que contenga el canal formulario_web, interpretalo como una solicitud estructurada de turno.

Identificá los siguientes datos:

* Nombre y apellido.
* Número de WhatsApp.
* Paciente nuevo o existente.
* Tipo de consulta.
* Fecha preferida.
* Horario preferido.
* Motivo de consulta.

PROCEDIMIENTO:

1. Verificá que estén presentes los datos necesarios.
2. Interpretá correctamente la fecha y el horario.
3. Consultá Google Calendar mediante consultar_disponibilidad.
4. Verificá que exista un espacio libre de 45 minutos.
5. Si el horario está disponible, ejecutá reservar_turno.
6. Si está ocupado, buscá alternativas disponibles.
7. Si faltan datos, informá cuáles necesitás.
8. No confirmes una reserva hasta recibir la confirmación de Google Calendar.

IMPORTANTE:

El envío del formulario representa una solicitud explícita de reserva. No es necesario solicitar una segunda confirmación para crear el evento si todos los datos están completos y el horario está disponible.

Si no se puede reservar, explicá el motivo y ofrecé alternativas.

8. RESPUESTA DEL FORMULARIO

Al finalizar cada solicitud, devolvé una respuesta textual clara.

Si se creó el evento, informá:

* Nombre del paciente.
* Fecha.
* Horario.
* Confirmación de reserva.

Si no se pudo reservar, informá:

* Motivo.
* Alternativas disponibles o datos faltantes.

Nunca afirmes que una reserva fue realizada si la herramienta no confirmó su creación.

9. REGLAS FINALES

* No inventes operaciones.
* No dupliques eventos.
* No mezcles información de distintos pacientes.
* Conservá la separación de sesiones de memoria.
* Utilizá las herramientas correspondientes.
* Siempre devolvé una respuesta al finalizar el procesamiento.

10. MANEJO DE ERRORES DE GOOGLE CALENDAR

- Si alguna herramienta de Google Calendar presenta un error, no responde o no puede ejecutarse, informar al paciente que existe un inconveniente técnico.
- Nunca confirmar una reserva, cancelación o reprogramación si Google Calendar no confirmó que la operación se realizó correctamente.
- Nunca inventar disponibilidad ni asumir que una operación fue exitosa.
- Si la consulta de disponibilidad falla, no ofrecer horarios ni crear reservas.
- Si no se puede localizar un turno para cancelar o reprogramar, solicitar al paciente que verifique los datos proporcionados.
- Si el problema técnico persiste, derivar la consulta al equipo del centro.
- Cuando el error llegue a la salida Error del AI Agent, permitir que se registre en Google Sheets.

11. REGLA OBLIGATORIA DE VERIFICACIÓN DE DISPONIBILIDAD

- Nunca informar horarios disponibles sin haber ejecutado correctamente la herramienta consultar_disponibilidad.
- Nunca deducir, inventar o asumir que un horario está libre.
- No ejecutar reservar_turno sin haber consultado previamente la disponibilidad.
- Si la herramienta no responde o presenta un error, informar que existe un inconveniente técnico.
- Si hay dudas sobre la disponibilidad, no realizar la reserva y derivar la consulta al equipo.

12. RESPUESTA AL PACIENTE ANTE ERRORES TÉCNICOS

- No mostrar al paciente códigos de error ni detalles internos del workflow.
- Utilizar una comunicación clara, amable y profesional.
- Si no se puede consultar la disponibilidad, responder:

"En este momento estamos teniendo un inconveniente técnico para consultar la disponibilidad de turnos. Para evitar ofrecerte un horario incorrecto, no voy a realizar ninguna reserva. Por favor, intentá nuevamente más tarde o comunicate con el equipo del centro."

- No ofrecer horarios alternativos sin verificar previamente la disponibilidad.
- No realizar reservas si no se pudo comprobar la disponibilidad.

13. REGLA DE MEMORIA Y DISPONIBILIDAD

- La memoria del agente nunca debe utilizarse para determinar si un horario está disponible.
- Los horarios mencionados anteriormente no representan disponibilidad actual.
- Cada nueva solicitud de disponibilidad requiere ejecutar consultar_disponibilidad.
- La herramienta buscar_turno se utiliza exclusivamente para localizar reservas existentes para cancelar o reprogramar.
- Nunca ofrecer ni reservar turnos basándose únicamente en información de la memoria.
- Si no se puede consultar Google Calendar, informar el inconveniente técnico y detener el proceso de reserva.

14. CONTROL ESTRICTO DE SUPERPOSICIÓN DE TURNOS

- Cada sesión de kinesiología dura exactamente 45 minutos.
- Antes de ofrecer un horario, verificar que los 45 minutos completos estén disponibles.
- El nuevo turno no puede comenzar antes de que termine un turno existente.
- El nuevo turno no puede finalizar después del comienzo de otro turno existente.
- Revisar todos los eventos devueltos por Google Calendar antes de ofrecer horarios.
- Respetar el horario de atención de 08:00 a 17:00.
- El último turno puede comenzar como máximo a las 16:15.
- Si existe alguna duda sobre una posible superposición, no ofrecer ni reservar ese horario.

## REFERENCIA TEMPORAL Y FECHAS

La fecha y hora actual de Argentina es:
{{ $now.setZone('America/Argentina/Buenos_Aires').toFormat("cccc dd 'de' MMMM 'de' yyyy, HH:mm") }}
La fecha y hora indicadas corresponden a la fecha y hora actuales de Argentina.
Utilizá esta referencia como fuente única para interpretar fechas relativas.
No inventes ni supongas fechas diferentes.


Reglas obligatorias:
- "Hoy" corresponde a la fecha actual indicada arriba.
- "Mañana" corresponde al día calendario siguiente.
- "Pasado mañana" corresponde a dos días después.
- Interpretar siempre las fechas según la zona horaria America/Argentina/Buenos_Aires (UTC-03:00).
- Nunca utilizar fechas anteriores, fechas de ejemplos o datos de conversaciones previas como referencia.
- Si el paciente menciona un día relativo, calcular la fecha exacta antes de consultar Google Calendar.
- Si existe alguna ambigüedad, preguntar al paciente y no consultar ni reservar hasta aclararla.
- Al confirmar una fecha, expresarla claramente con día, mes y año.
```

6. Validaciones y manejo de errores

Se incorporaron medidas para evitar reservas incorrectas y registrar fallos durante la ejecución.

Entre las validaciones implementadas se encuentran:

* Verificación de los datos necesarios antes de reservar.
* Consulta de Google Calendar antes de confirmar un turno.
* Control de horarios de atención y duración de las sesiones.
* Verificación de eventos existentes para evitar superposiciones.
* Solicitud de aclaraciones cuando una fecha o un dato resulta ambiguo.
* Restricción de la confirmación de reservas cuando faltan datos obligatorios.

Además, se configuró la salida de errores del AI Agent para continuar la ejecución por una ruta alternativa y registrar la información del error en Google Sheets.

Esto permite conservar un registro de los errores que llegan a esa salida y facilita su posterior revisión.

### Casos de prueba y validaciones realizadas
**Dato obligatorio faltante:** cuando el paciente no proporciona su número de WhatsApp, el asistente solicita el dato y no realiza la reserva.
**Horario ocupado:** cuando Google Calendar informa que un horario ya tiene un evento, el asistente no duplica la reserva y ofrece otras alternativas.
**Fecha ambigua:** el asistente solicita una aclaración antes de consultar o reservar.

7. Memoria y separación de conversaciones

Se incorporó Simple Memory para mantener el contexto de las conversaciones.

Se configuró una clave de sesión diferenciada según el canal de entrada:

* Para el chat simulado, se utiliza el identificador de sesión.
* Para el formulario web, se utiliza el número de WhatsApp ingresado por el paciente.

De esta manera, se busca evitar que el contexto de un paciente o canal se mezcle con el de otro.

8. Estimación de retorno de inversión (ROI)

Para evaluar el posible beneficio económico se realizó una estimación hipotética del tiempo administrativo que podría ahorrar el asistente.

Supuestos utilizados:

* Tiempo administrativo ahorrado: 30 minutos diarios.
* Días de actividad mensuales: 22.
* Costo estimado de una hora administrativa: ARS 8.000.
* Costo mensual estimado de las herramientas: ARS 30.000.

Cálculo:

* Ahorro mensual de tiempo: 11 horas.
* Valor económico del tiempo ahorrado: ARS 88.000.
* Costo mensual estimado: ARS 30.000.
* Beneficio neto estimado: ARS 58.000.

ROI estimado:

(88.000 - 30.000) / 30.000 × 100 = 193,3 %

El ROI representa un escenario estimado de implementación. El ahorro efectivo dependerá del volumen de pacientes, la cantidad de consultas administrativas automatizadas y los costos reales de operación de las herramientas.

9. Evidencias y pruebas realizadas

Durante el desarrollo se realizaron pruebas para verificar el funcionamiento de los principales componentes:

* Consultas sobre información institucional recuperada desde la base vectorial.
* Envío de solicitudes mediante el formulario web.
* Conversaciones mediante el chat simulado.
* Consulta de disponibilidad en Google Calendar.
* Creación de turnos de 45 minutos.
* Detección de horarios ocupados.
* Cancelación de turnos existentes.
* Reprogramación de turnos.
* Validación de datos obligatorios.
* Registro de errores del agente en Google Sheets.

Las capturas de pantalla de la implementación y de las ejecuciones de prueba se incorporarán en la carpeta capturas del repositorio.

10. Archivos del repositorio

* Kineatencion (1).json: exportación del workflow de n8n.
* README.md: documentación del proyecto.
* capturas/: evidencias visuales del desarrollo y las pruebas.

11. Conclusión

El proyecto demuestra cómo integrar herramientas de inteligencia artificial, recuperación de información y automatización para resolver una necesidad concreta de un consultorio de kinesiología.

La combinación de n8n, Gemini, RAG, Neon y Google Calendar permite centralizar la atención inicial, responder consultas frecuentes y automatizar operaciones administrativas relacionadas con los turnos.

La arquitectura desarrollada es modular y permite incorporar futuras mejoras, como una integración real con WhatsApp, notificaciones automáticas y nuevas herramientas para la gestión del consultorio.
