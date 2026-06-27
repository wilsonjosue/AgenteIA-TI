# Fase 1 — Análisis

**Responsable:** Wilson
**Caso:** Agente IA conversacional "SaludPlus Perú" (25 clínicas)

---

## 1.1 Identificación de actores

Los actores son todas las entidades (personas o sistemas) que interactúan con el agente o se ven afectadas por él.

### Actores primarios

| Actor | Descripción | Interacción con el agente |
|-------|-------------|---------------------------|
| **Paciente / Usuario** | Persona que realiza consultas sobre servicios de la clínica. | Inicia la conversación; pregunta por horarios, seguros, especialidades y citas. |
| **Agente IA conversacional** | Sistema de software (chatbot) basado en LLM. | Percibe la consulta, la procesa, responde o deriva. Es el actor central. |
| **Personal administrativo** | Recepcionistas / call center de cada sede. | Recibe los casos complejos derivados por el agente. |

### Actores secundarios / de soporte

| Actor | Descripción | Interacción |
|-------|-------------|-------------|
| **Médicos / especialistas** | Profesionales cuya disponibilidad y horarios consulta el paciente. | Proveen indirectamente los datos de horarios y especialidades. |
| **Supervisor / coordinador de atención** | Responsable de la atención al cliente. | Monitorea el desempeño del agente y la calidad de las derivaciones. |
| **Área de TI / Administrador del sistema** | Equipo técnico de SaludPlus. | Configura, mantiene y actualiza el agente y la base de conocimiento. |
| **Aseguradoras (EPS/seguros)** | Entidades que definen las coberturas. | Proveen la información de coberturas que consume la base de conocimiento. |
| **Dirección estratégica** | Gerencia que solicitó el proyecto. | Define objetivos de negocio y evalúa resultados. |

### Diagrama de actores (texto)

```
                      ┌─────────────────────────┐
   Paciente  ───────► │   AGENTE IA              │ ──► Respuesta automática
                      │  (chatbot SaludPlus)     │
   Aseguradora ─datos►│                          │ ──► Derivación ──► Personal
   TI ───config/KB───►└─────────────────────────┘                    administrativo
                                  ▲                                        │
                                  │ monitorea                             ▼
                          Supervisor / Dirección                      Médicos
```

---

## 1.2 Identificación de requerimientos

### Requerimientos funcionales (RF)

| ID | Requerimiento |
|----|---------------|
| RF-01 | El agente debe responder consultas sobre **horarios médicos** por sede y especialidad. |
| RF-02 | El agente debe informar sobre **coberturas de seguros** aceptados por la clínica. |
| RF-03 | El agente debe indicar la **disponibilidad de especialidades** en cada una de las 25 sedes. |
| RF-04 | El agente debe orientar sobre la **programación de citas** (requisitos, pasos, canales). |
| RF-05 | El agente debe **derivar automáticamente a un humano** cuando la consulta sea compleja, sensible o esté fuera de su base de conocimiento. |
| RF-06 | El agente debe **identificar la sede/ciudad** del paciente para dar respuestas precisas. |
| RF-07 | El agente debe mantener **memoria del contexto** dentro de una misma conversación. |
| RF-08 | El agente debe **saludar, presentarse** e indicar su alcance al iniciar. |
| RF-09 | El agente debe responder en **lenguaje natural, claro y en español**. |

### Requerimientos no funcionales (RNF)

| ID | Requerimiento |
|----|---------------|
| RNF-01 | **Disponibilidad 24/7**, sin colas telefónicas. |
| RNF-02 | **Tiempo de respuesta** menor a pocos segundos. |
| RNF-03 | **Escalabilidad** para atender las 25 clínicas simultáneamente. |
| RNF-04 | **Privacidad y seguridad** de datos de salud (no solicitar ni exponer datos sensibles innecesarios). |
| RNF-05 | **Usabilidad**: interfaz conversacional simple para cualquier perfil de paciente. |
| RNF-06 | **Mantenibilidad**: base de conocimiento fácil de actualizar por el área de TI. |
| RNF-07 | **Tono empático y profesional**, acorde al sector salud. |
| RNF-08 | **Trazabilidad**: registro de conversaciones y derivaciones para auditoría. |

---

## 1.3 Definición de objetivos

### Objetivo general

Diseñar e implementar un agente de inteligencia artificial conversacional que atienda de forma automática las consultas iniciales más frecuentes de los pacientes de SaludPlus Perú, reduciendo la carga del personal administrativo y derivando los casos complejos a atención humana.

### Objetivos específicos (medibles)

| ID | Objetivo | Indicador / meta |
|----|----------|------------------|
| OE-01 | Reducir las colas telefónicas y la sobrecarga del personal. | Disminuir ≥ 50 % las llamadas por consultas básicas. |
| OE-02 | Brindar atención continua. | Disponibilidad 24/7 (100 % del tiempo). |
| OE-03 | Resolver autónomamente las consultas frecuentes. | ≥ 70 % de consultas resueltas sin intervención humana. |
| OE-04 | Derivar correctamente los casos complejos. | ≥ 90 % de derivaciones acertadas a personal humano. |
| OE-05 | Mejorar la experiencia del paciente. | Respuestas en segundos y tono empático. |
| OE-06 | Estandarizar la información en las 25 sedes. | Una única base de conocimiento centralizada. |

---

## 1.4 Cuestionario — Pregunta 3

**¿Qué criterios deberían utilizarse para determinar si un proceso organizacional es adecuado para ser automatizado mediante agentes IA?**

Un proceso es buen candidato a la automatización con agentes IA cuando cumple varios de estos criterios:

1. **Alto volumen y repetitividad:** tareas que se repiten muchas veces (como responder horarios o seguros), donde la automatización genera mayor ahorro.
2. **Reglas claras y predecibles:** procesos con lógica definida y respuestas estandarizables.
3. **Baja excepcionalidad / criticidad controlada:** el proceso no debe requerir juicio humano profundo ni decisiones médicas; los casos complejos se derivan.
4. **Información estructurada y disponible:** debe existir una base de conocimiento confiable y actualizable (horarios, coberturas, especialidades).
5. **Tolerancia al error gestionable:** un error no debe causar daño grave e irreversible; debe poder corregirse o escalarse.
6. **Beneficio costo/valor:** el ahorro en tiempo y recursos justifica la inversión.
7. **Cumplimiento normativo y ético:** el proceso puede automatizarse respetando la privacidad de datos (especialmente sensibles, como los de salud).

En el caso de SaludPlus, las consultas iniciales cumplen estos criterios (volumen alto, reglas claras, información estructurada), mientras que decisiones clínicas o reclamos sensibles **no** deben automatizarse y se derivan a un humano.
