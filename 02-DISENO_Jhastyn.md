# Fase 2 — Diseño

**Responsable:** Jhastyn
**Caso:** Agente IA conversacional "SaludPlus Perú" (25 clínicas)

---

## 2.1 Diseño de la arquitectura

La arquitectura sigue el modelo de agente inteligente de la guía (Percepción → Procesamiento → Memoria → Acción), implementado con un LLM como motor de razonamiento.

### Diagrama de arquitectura (texto / para replicar en Draw.io)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        AGENTE IA - SaludPlus Perú                          │
│                                                                            │
│   PERCEPCIÓN            PROCESAMIENTO           MEMORIA          ACCIÓN     │
│  ┌──────────┐         ┌───────────────┐     ┌────────────┐   ┌──────────┐  │
│  │ Interfaz │  texto  │   Motor LLM   │     │ Memoria de │   │ Generador│  │
│  │  de chat │ ──────► │ (OpenAI /     │ ◄──►│ conversación│  │   de     │  │
│  │ (web/app)│         │  Gemini/Groq) │     │ (contexto) │   │ respuesta│  │
│  └──────────┘         └───────┬───────┘     └────────────┘   └────┬─────┘  │
│       ▲                       │                                   │        │
│       │                       ▼                                   │        │
│       │              ┌─────────────────┐                          │        │
│       │              │ BASE DE         │                          │        │
│       │              │ CONOCIMIENTO    │  (horarios, seguros,     │        │
│       │              │ (Document Store)│   especialidades, sedes) │        │
│       │              └─────────────────┘                          │        │
│       │                       │                                   │        │
│       │              ┌─────────────────┐                          │        │
│       │              │ REGLA DE        │── caso complejo ─────────┘        │
│       │              │ DERIVACIÓN      │                                   │
│       │              └────────┬────────┘                                   │
└───────┼───────────────────────┼───────────────────────────────────────────┘
        │                       │
   ┌────┴─────┐          ┌───────▼────────┐
   │ PACIENTE │          │   PERSONAL     │
   │          │ ◄────────│   HUMANO       │
   └──────────┘          └────────────────┘
```

### Componentes de la arquitectura

| Componente | Función | Tecnología sugerida |
|------------|---------|---------------------|
| **Interfaz de chat (Percepción)** | Captura el mensaje del paciente. | Widget web de Flowise / ChatGPT |
| **Motor LLM (Procesamiento/Razonamiento)** | Interpreta la intención y genera la respuesta. | OpenAI GPT / Gemini / Groq |
| **Base de conocimiento** | Almacena datos de las 25 sedes. | Flowise Document Store (PDF/CSV) |
| **Memoria de conversación** | Mantiene el contexto del diálogo. | Buffer Memory de Flowise |
| **Regla de derivación** | Decide cuándo escalar a humano. | Lógica en el prompt de sistema |
| **Salida (Acción)** | Entrega la respuesta o la transferencia. | Mensaje de chat / handoff |

### Flujo en Flowise (nodos)

```
[Chat Trigger] → [Buffer Memory] ┐
                                 ├→ [Conversational Retrieval QA Chain] → [Respuesta]
[Document Store] → [Embeddings] →┘
        ▲
[ChatModel: OpenAI/Gemini] (con System Prompt + regla de derivación)
```

---

## 2.2 Diseño de la base de conocimiento

La base de conocimiento centraliza la información de las 25 clínicas. Se organiza en cuatro dominios alineados a las consultas del caso.

### Estructura de datos

**a) Horarios médicos** (`horarios.csv`)

| sede | ciudad | especialidad | dia | hora_inicio | hora_fin |
|------|--------|--------------|-----|-------------|----------|
| SaludPlus Centro | Arequipa | Cardiología | Lun-Vie | 08:00 | 14:00 |
| SaludPlus Norte | Lima | Pediatría | Lun-Sáb | 09:00 | 18:00 |

**b) Coberturas de seguros** (`seguros.csv`)

| seguro | tipo | cubre_consulta | cubre_emergencia | copago |
|--------|------|----------------|------------------|--------|
| Pacífico EPS | Privado | Sí | Sí | S/ 20 |
| Rímac | Privado | Sí | Parcial | S/ 30 |
| SIS | Estatal | Sí | Sí | S/ 0 |

**c) Disponibilidad de especialidades** (`especialidades.csv`)

| especialidad | sedes_disponibles | requiere_referencia |
|--------------|-------------------|---------------------|
| Cardiología | Arequipa, Lima, Cusco | No |
| Neurología | Lima, Trujillo | Sí |

**d) Programación de citas** (`citas.md`)
- Canales: web, app móvil, teléfono, presencial.
- Requisitos: DNI, seguro vigente, especialidad deseada.
- Pasos: elegir sede → elegir especialidad → elegir fecha/hora disponible → confirmar.

> En Flowise estos archivos se cargan en un **Document Store**, se generan **embeddings** y el agente los consulta por **recuperación (RAG)** para responder con datos reales.

---

## 2.3 Diseño del flujo conversacional

### Diagrama de flujo (texto / para replicar en Draw.io)

```
                        ┌─────────────────────┐
                        │  INICIO: saludo +   │
                        │  presentación del   │
                        │  agente             │
                        └──────────┬──────────┘
                                   ▼
                        ┌─────────────────────┐
                        │ ¿Cuál es tu         │
                        │ consulta?           │
                        └──────────┬──────────┘
                                   ▼
                ┌──────────────────┴──────────────────┐
                │     Clasificar intención (LLM)        │
                └──┬──────┬──────────┬──────────┬───────┘
                   ▼      ▼          ▼          ▼
            ┌────────┐┌────────┐┌──────────┐┌──────────┐
            │Horarios││Seguros ││Especiali-││  Citas   │
            │        ││        ││  dades   ││          │
            └───┬────┘└───┬────┘└────┬─────┘└────┬─────┘
                │         │          │           │
                ▼         ▼          ▼           ▼
            ┌───────────────────────────────────────┐
            │ ¿La info está en la base de conocimiento│
            │   y la consulta es simple?              │
            └───────────┬───────────────┬─────────────┘
                    SÍ  │               │  NO / caso complejo
                        ▼               ▼
              ┌──────────────┐   ┌─────────────────────┐
              │ Responder con│   │ DERIVAR A HUMANO     │
              │ datos de KB  │   │ (mensaje + handoff)  │
              └──────┬───────┘   └──────────┬──────────┘
                     ▼                      ▼
              ┌──────────────┐      ┌─────────────────┐
              │ ¿Algo más?   │      │ Personal admin. │
              └──┬────────┬──┘      │ continúa atención│
              SÍ │        │ NO      └─────────────────┘
                 │        ▼
                 │   ┌──────────┐
                 └──►│ Despedida│
                     └──────────┘
```

### Reglas de derivación a humano (escalamiento)

El agente deriva a personal humano cuando:
1. La consulta es **médica/clínica** (síntomas, diagnósticos, tratamientos).
2. Es un **reclamo, queja o tema sensible** (facturación, mala atención).
3. La información **no está en la base de conocimiento**.
4. El paciente lo **solicita explícitamente** ("quiero hablar con una persona").
5. Una **emergencia** (en ese caso indica número de emergencia + deriva).
6. El agente detecta que **no entiende** tras 2 intentos.

### Ejemplo de diálogo modelo

```
Agente:  ¡Hola! Soy el asistente virtual de SaludPlus Perú 🤖.
         Puedo ayudarte con horarios, seguros, especialidades y citas.
         ¿En qué te ayudo hoy?
Paciente: ¿Atienden cardiología en Arequipa?
Agente:  Sí 😊. En la sede SaludPlus Centro (Arequipa) tenemos Cardiología
         de lunes a viernes, de 08:00 a 14:00. ¿Deseas agendar una cita?
Paciente: Sí, pero tengo un dolor fuerte en el pecho ahora mismo.
Agente:  Eso requiere atención inmediata. Si es una emergencia, llama al
         (054) 123-456 o acude a urgencias. Te comunico además con un
         agente humano para apoyarte. ⏳ [DERIVACIÓN A HUMANO]
```
