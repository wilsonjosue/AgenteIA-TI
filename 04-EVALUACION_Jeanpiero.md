# Fase 4 — Evaluación

**Responsable:** Jeanpiero
**Caso:** Agente IA conversacional "SaludPlus Perú" (25 clínicas)

---

## 4.1 Beneficios identificados

| Beneficio | Descripción |
|-----------|-------------|
| **Atención 24/7** | El paciente recibe respuestas a cualquier hora, sin depender del horario del call center. |
| **Reducción de colas telefónicas** | Las consultas frecuentes se resuelven automáticamente, descongestionando las líneas. |
| **Alivio del personal administrativo** | El equipo humano se enfoca en casos complejos y de mayor valor. |
| **Respuestas rápidas y consistentes** | Información estandarizada e idéntica para las 25 sedes. |
| **Escalabilidad** | Atiende a múltiples pacientes en paralelo sin costo marginal alto. |
| **Mejora de la experiencia del paciente** | Inmediatez, disponibilidad y trato empático. |
| **Reducción de costos operativos** | Menos llamadas y menos tiempo de personal por consulta. |
| **Trazabilidad** | Registro de conversaciones útil para auditoría y mejora continua. |

---

## 4.2 Riesgos identificados

| Riesgo | Descripción | Mitigación |
|--------|-------------|------------|
| **Privacidad de datos de salud** | Manejo de información sensible regulada (Ley N° 29733 de Protección de Datos Personales). | No solicitar datos sensibles innecesarios; cifrado; cumplimiento normativo. |
| **Alucinaciones del LLM** | El modelo puede inventar horarios, seguros o coberturas inexistentes. | Anclar respuestas a la base de conocimiento (RAG); prohibir inventar. |
| **Información desactualizada** | Horarios o coberturas que cambian y no se reflejan. | Proceso de actualización periódica de la KB por el área de TI. |
| **Errores en la derivación** | No escalar un caso clínico o de emergencia. | Reglas de derivación estrictas y pruebas exhaustivas. |
| **Dependencia tecnológica** | Caídas del servicio o del proveedor del LLM. | Plan de contingencia y respaldo con atención humana. |
| **Sesgos del modelo** | Respuestas sesgadas o poco inclusivas. | Revisión de prompts y monitoreo de calidad. |
| **Exceso de confianza** | Usar el agente sin supervisión humana en temas médicos. | Mantener siempre el "humano en el bucle" para casos sensibles. |
| **Barreras de accesibilidad** | Pacientes con baja alfabetización digital. | Mantener canales alternativos (teléfono, presencial). |

---

## 4.3 Propuestas de mejora

1. **Integración con el sistema de citas real** (agendamiento directo, no solo orientación).
2. **Canal multiplataforma**: WhatsApp Business, web y app móvil.
3. **Soporte por voz** para pacientes que prefieren hablar.
4. **Panel de analítica**: métricas de consultas, % de resolución y derivaciones.
5. **Autenticación segura** para consultas personalizadas (historial, citas propias).
6. **Mejora continua de la KB** con las preguntas no resueltas (aprendizaje del uso real).
7. **Encuesta de satisfacción** al final de cada conversación.
8. **Soporte multilingüe** (quechua, inglés) para mayor inclusión.
9. **Detección de emergencias reforzada** con protocolo prioritario.

---

## 4.4 Cuestionario

**Pregunta 1. ¿De qué manera un agente IA básico puede transformar la experiencia del cliente en una organización y cuáles serían sus principales limitaciones?**

Un agente IA transforma la experiencia del cliente al brindar **atención inmediata y disponible 24/7**, eliminando esperas y colas, ofreciendo respuestas **consistentes** y liberando al personal para tareas de mayor valor. Esto incrementa la satisfacción y la percepción de modernidad de la organización.

Sus **principales limitaciones** son: no comprende contextos altamente complejos o emocionales; puede **alucinar** o dar información incorrecta si no está bien anclado a datos; carece de empatía genuina; depende de la calidad y actualización de su base de conocimiento; y plantea riesgos de **privacidad** cuando maneja datos sensibles. Por ello debe complementarse siempre con supervisión humana.

---

**Pregunta 2. ¿Cómo afectaría a una empresa confiar excesivamente en agentes IA sin supervisión humana?**

Confiar en exceso en agentes IA sin supervisión puede provocar:
- **Errores no detectados** que se propagan a muchos clientes (especialmente grave en salud).
- **Daño reputacional y legal** por respuestas incorrectas, sesgadas o por filtración de datos.
- **Frustración del cliente** cuando el agente no resuelve y no hay escalamiento humano.
- **Pérdida de control** sobre la calidad y el tono de la atención.
- **Decisiones críticas mal tomadas** en casos que requerían juicio humano.

La buena práctica es el modelo **"humano en el bucle" (human-in-the-loop)**: el agente atiende lo rutinario y deriva siempre lo complejo, sensible o crítico a una persona, manteniendo monitoreo y mejora continua.

---

**Pregunta 3.** *(Desarrollada por Wilson en la Fase 1 — Análisis).*

---

## 4.5 Conclusión

El agente IA conversacional para SaludPlus Perú es **viable y de alto valor**: resuelve un problema real (colas y sobrecarga), cumple criterios sólidos para automatización (consultas repetitivas, reglas claras, información estructurada) y mantiene la seguridad mediante la derivación a humanos en casos sensibles. Su éxito depende de una base de conocimiento actualizada, prompts bien diseñados y supervisión humana continua.
