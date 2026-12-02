# Backlog, decisiones y bloqueos del proyecto Alma Estética (Estética Esmeralda)

**Autora:** María Ivonne Ortiz Maldonado (Project Manager / Documentación)
**Asignatura:** Lenguaje de Procesamiento Natural, S9 matutino, 2026-B
**Periodo cubierto:** 1 de septiembre al 10 de noviembre de 2026 (nueve sesiones de seguimiento)
**Fuente:** seguimiento de las sesiones y reporte final de la Fase 4 .

Este documento resume el seguimiento que hice como Project Manager: qué se propuso en cada sesión, qué se decidió, qué quedó bloqueado y qué sigue pendiente. No contiene código; respalda mi aportación de coordinación y consolidación del backlog.

---

## 1. Evolución por sesión

| Sesión | Fecha | Qué se propuso | Qué se hizo | Qué cambió |
|---|---|---|---|---|
| 1 | 1 sep | Plataforma para consultas y citas; chatbot, FAQ, registro, historial y panel | Se identificaron las necesidades | Faltaba delimitar el alcance |
| 2 | 8 sep | Chatbot como componente central; calendario y WhatsApp | Se definió la web como interfaz principal | WhatsApp quedó como escalamiento propuesto |
| 3 | 22 sep | Arquitectura y uso de PLN | Avances de backend y prototipo; Gemini con reglas | Se pidió evidencia de cada módulo |
| 4 | 29 sep | Prototipo navegable | Catálogo, reservaciones, chatbot, registro y secciones administrativas | Fallas de acceso y pendientes de seguridad |
| 5 | 6 oct | Autenticación y servicios externos | Validaciones de correo y edad; OAuth; diccionario de datos y scripts MySQL | Errores de autorización con Google |
| 6 | 13 oct | Reservaciones, pagos y notificaciones | Calendario, correos, dashboard provisional y redirección de pago | Servicios no encontrados; Calendar y pago sin completar |
| 7 | 20 oct | Modelo relacional y plataforma configurable | Tabla Personas y propuesta de relaciones | Alcance ampliado a varios negocios |
| 8 | 27 oct | Mejorar chatbot, panel y versión móvil | Panel administrativo alternativo | Se pidió Laplace, base de datos y diseño responsivo |
| 9 | 10 nov | Preparar integración y pruebas | Revisión de pendientes y del plan para compartir una versión | Pago simulado; Laplace, base y panel pendientes |

## 2. Decisiones y cambios de alcance

| Cambio | Motivo | Sesión |
|---|---|---|
| El chatbot pasó a ser el componente central | Orientación de la profesora | 2 |
| La web es la interfaz principal; WhatsApp queda como escalamiento propuesto (no implementado) | Decisión del equipo tras la orientación de la profesora | 2 |
| Se agregó la tabla Personas para clientes y empleados | Reducir duplicación de datos en el modelo relacional | 7 |
| El alcance pasó de una sola estética a una plataforma configurable | Recomendación de la profesora, explicada por Joshua | 7 |
| Se solicitó investigar Laplace, adaptar la web a teléfono y tableta y conectar la base de datos | Revisión del prototipo por la profesora | 8 |
| Se planteó sustituir el dashboard por el panel administrativo de Héctor | El panel de Héctor incluye servicios, categorías, sucursales, citas, pagos y empleados | 8 y 9 |
| Mercado Pago se mantiene en modo simulado | El pago no se completaba; se espera la indicación de la profesora | 9 |

## 3. Estado de las tareas al cierre (corte del 10 de noviembre)

| Tarea | Responsable mencionado | Estado al 10/11 |
|---|---|---|
| Incorporar Laplace al chatbot | Lesly | Pendiente |
| Conectar la base de datos | Lesly y Héctor | Pendiente |
| Sustituir el dashboard por el panel de Héctor | Lesly y Héctor | Pendiente |
| Compartir una versión para pruebas | Lesly | Pendiente |
| Coordinar las pruebas funcionales | Julio | Planeado |
| Mantener pagos simulados | Equipo, hasta indicación de la profesora | Acordado |
| Consolidar la documentación | Equipo de documentación | En preparación |

Actualización posterior: integración de MySQL y panel PHP (11 de noviembre) y conexión Node.js-TiDB, endpoints administrativos, chatbot dinámico y Gemini 3.8-flash (25 de noviembre).

## 4. Bloqueos, responsable y acción



| Bloqueo | Responsable | Acción necesaria |
|---|---|---|---|
| Google OAuth: error `redirect_uri_mismatch` al vincular la cuenta | Lesly | Registrar la URL de la versión desplegada en las URIs autorizadas de Google Cloud
| Google Calendar: no se verificó la creación del evento | Lesly | Probar el flujo completo y guardar captura del evento creado 
| Preguntas: Faltaban preguntas por contestar que hicimos al principio del proyecto | Confirmar con la profesora
| Mercado Pago: error al completar la operación; sigue simulado | Equipo + PM | Confirmar con la profesora si se pasa a pagos reales y probar con cuenta de pruebas 
| Chatbot: ante "otro tratamiento" repitió Botox en vez de pedir aclaración | Lesly | Agregar regla de aclaración cuando no se detecta servicio y repetir la prueba 
| Algunos horarios dejaban de aparecer tras registrar una cita | Lesly y frontend | Confirmar si es comportamiento esperado o error
| Adaptación a teléfono y tableta | Frontend (Abril, Aranza) | Revisar diseño responsivo y capturar la versión desplegada 
| Laplace no implementado | Lesly | Documentar la decisión (motor de reglas + Gemini + respaldo) o implementarlo 

## 5. Pendientes finales

- Ejecutar y registrar las pruebas de las secciones 3.1, 3.3 y 3.4 del reporte.
- Conservar evidencia de ejecución de pago y calendario.
- Adaptar la web a teléfono y tableta.
- Decidir con la profesora si Mercado Pago pasa a pagos reales.

## 6. Mi aportación como Project Manager

- Coordinar al equipo durante las nueve sesiones de seguimiento.
- Consolidar el backlog, las decisiones, los bloqueos y los pendientes (tablas de este documento).
- Consolidar el reporte final de la Fase 4 junto con el equipo de documentación.
