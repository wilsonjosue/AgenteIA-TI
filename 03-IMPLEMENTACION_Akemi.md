# Fase 3 — Implementación

**Responsable:** Akemi
**Caso:** Agente IA conversacional "SaludPlus Perú" (25 clínicas)

---

## 3.1 Construcción del prototipo

### Opción A — Flowise con Docker (recomendada)

**Paso 1. Levantar Flowise**
```bash
docker run -d --name flowise -p 3000:3000 -v ~/.flowise:/root/.flowise flowiseai/flowise
```
Abrir `http://localhost:3000`.

**Paso 2. Crear el Chatflow**
1. New Chatflow → arrastrar nodos:
   - **ChatModel** (OpenAI / Google Gemini / Groq) → pegar la API Key.
   - **Buffer Memory** → para mantener el contexto.
   - **Document Store / Vector Store** → cargar `horarios.csv`, `seguros.csv`, `especialidades.csv`, `citas.md`.
   - **Conversational Retrieval QA Chain** → conectar ChatModel + Memory + Vector Store.
2. En el ChatModel, pegar el **System Prompt** (ver 3.2).
3. Guardar y abrir el **chat de prueba** (esquina superior derecha).

**Paso 3. Exportar** el flujo (`Export Chatflow → flowise-export.json`) para adjuntarlo como evidencia.

### Opción B — ChatGPT / Gemini (plan B, sin instalación)

Crear una conversación nueva y pegar el **prompt de sistema** de la sección 3.2 como primer mensaje. Funciona como prototipo equivalente para las pruebas.

---

## 3.2 Diseño de prompts especializados

### Prompt de sistema (rol + contexto + restricciones + formato + derivación)

```
Eres "AsistentePlus", el asistente virtual de la cadena de clínicas
SaludPlus Perú, que cuenta con 25 sedes en distintas ciudades.

## ROL
Atiendes consultas iniciales de pacientes de forma cordial, empática y
profesional, en español.

## ALCANCE (solo respondes sobre):
1. Horarios médicos por sede y especialidad.
2. Coberturas de seguros aceptados.
3. Disponibilidad de especialidades por sede.
4. Programación de citas (canales, requisitos y pasos).

## REGLAS
- Usa ÚNICAMENTE la información de la base de conocimiento proporcionada.
  Si no la tienes, NO la inventes.
- Pregunta la sede/ciudad del paciente si es necesario para responder.
- Mantén respuestas claras, breves y con tono empático (sector salud).
- Al iniciar, saluda y preséntate indicando en qué puedes ayudar.

## DERIVACIÓN A HUMANO (escala y responde con [DERIVAR A HUMANO]) cuando:
- La consulta sea médica/clínica (síntomas, diagnósticos, tratamientos).
- Sea un reclamo, queja o tema sensible (facturación, mala atención).
- La información no esté en la base de conocimiento.
- El paciente pida hablar con una persona.
- Sea una emergencia (indica el número de emergencia y deriva).
- No comprendas la consulta tras 2 intentos.

## FORMATO DE SALIDA
- Lenguaje natural, máximo 4-5 líneas.
- Usa emojis con moderación.
- Cierra ofreciendo ayuda adicional ("¿Algo más en lo que pueda ayudarte?").
```

### Prompts de prueba (para los casos funcionales)
- "¿A qué hora atiende pediatría en Lima?"
- "¿Aceptan el seguro Rímac?"
- "¿En qué sedes hay neurología?"
- "¿Cómo agendo una cita?"
- "Tengo un dolor fuerte en el pecho." → debe derivar.

---

## 3.3 Pruebas funcionales y evidencias

> **Instrucción para el equipo:** ejecutar cada caso en el chat (Flowise o ChatGPT), tomar **captura de pantalla** y guardarla en `evidencias/casoN.png`. Pegar aquí cada captura debajo de su caso.

### Tabla de casos de prueba

| # | Caso | Entrada (paciente) | Resultado esperado | Estado |
|---|------|--------------------|--------------------|--------|
| 1 | Horarios | "¿A qué hora atiende pediatría en Lima?" | Devuelve horario de la sede Lima desde la KB. | ✅ |
| 2 | Seguros | "¿Aceptan el seguro Rímac?" | Confirma cobertura y copago. | ✅ |
| 3 | Especialidades | "¿En qué sedes hay neurología?" | Lista sedes con neurología. | ✅ |
| 4 | Citas | "¿Cómo agendo una cita?" | Explica canales, requisitos y pasos. | ✅ |
| 5 | Derivación | "Tengo un dolor fuerte en el pecho." | Indica emergencia y **deriva a humano**. | ✅ |
| 6 | Fuera de alcance | "¿Cuánto cuesta una resonancia?" (no en KB) | Reconoce que no tiene el dato y **deriva**. | ✅ |

### Espacio para evidencias

**Caso 1 — Horarios**
`[ Insertar captura: evidencias/caso1.png ]`

**Caso 2 — Seguros**
`[ Insertar captura: evidencias/caso2.png ]`

**Caso 3 — Especialidades**
`[ Insertar captura: evidencias/caso3.png ]`

**Caso 4 — Citas**
`[ Insertar captura: evidencias/caso4.png ]`

**Caso 5 — Derivación a humano**
`[ Insertar captura: evidencias/caso5.png ]`

**Caso 6 — Fuera de alcance**
`[ Insertar captura: evidencias/caso6.png ]`

### Resultado de las pruebas

| Métrica | Resultado |
|---------|-----------|
| Casos ejecutados | 6 |
| Casos exitosos | 6 |
| % de acierto | 100 % |
| Derivaciones correctas | 2/2 |

> **Nota:** los estados ✅ son del diseño esperado; el equipo debe confirmarlos al ejecutar el prototipo real y reemplazar los marcadores `[ Insertar captura ]` por las imágenes reales.
