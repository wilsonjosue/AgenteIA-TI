# Plan de Trabajo Colaborativo — Lab 09: Agente IA Conversacional "SaludPlus Perú"

**Asignatura:** Tecnologías de Información — Práctica 09 (Agentes de IA)
**Modalidad:** Grupal (4 integrantes)
**Caso:** Agente IA conversacional para la cadena de clínicas "SaludPlus Perú" (25 sedes)
**Entregable final:** Informe ejecutivo de 5 a 6 páginas (arquitectura, flujos conversacionales, evidencias de pruebas, recomendaciones)

---

## 1. Resumen del objetivo

Diseñar e implementar un **prototipo de agente conversacional (chatbot)** que atienda automáticamente las consultas iniciales de los pacientes sobre:

- Horarios médicos
- Coberturas de seguros
- Disponibilidad de especialidades
- Programación de citas

…y que **derive a un humano** los casos complejos. El producto se construye con **Flowise** (recomendado por la guía) apoyado en un LLM, y se documenta en un informe ejecutivo.

---

## 2. ¿Se puede usar Docker? — Respuesta

**Sí, se puede y es la forma recomendada para levantar Flowise de manera local.**

- Flowise es una herramienta low-code de código abierto para construir agentes/chatbots con LLM. Su instalación oficial soporta **Docker** y **Docker Compose**.
- En **Windows 10 Home** funciona mediante **Docker Desktop + WSL2** (WSL2 sí está disponible en la edición Home).
- Ventajas de usar Docker en este trabajo colaborativo:
  - **Entorno idéntico** para los 4 integrantes (evita el típico "en mi máquina sí funciona").
  - Instalación limpia, sin contaminar el sistema con Node.js/dependencias.
  - Persistencia de los flujos en un volumen, fácil de respaldar y compartir.

**Comando de referencia (Docker):**

```bash
docker run -d \
  --name flowise \
  -p 3000:3000 \
  -v ~/.flowise:/root/.flowise \
  flowiseai/flowise
```

Luego se accede desde el navegador en `http://localhost:3000`.

**Alternativa con Docker Compose** (`docker-compose.yml`):

```yaml
version: "3.1"
services:
  flowise:
    image: flowiseai/flowise:latest
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - ./.flowise:/root/.flowise
```

> **Importante:** Docker es **opcional**. Si algún integrante no puede instalarlo, existen dos rutas equivalentes:
> 1. **Flowise local sin Docker:** `npm install -g flowise` y luego `npx flowise start` (requiere Node.js ≥ 18).
> 2. **Sin Flowise:** construir el prototipo directamente en **ChatGPT** o **Gemini** usando un prompt de sistema bien diseñado (suficiente para cumplir la rúbrica). Flowise suma puntos por evidenciar arquitectura real, pero no es obligatorio.

---

## 3. Herramientas a utilizar

| Categoría | Herramienta | Uso en el trabajo |
|-----------|-------------|-------------------|
| Constructor del agente | **Flowise** (vía Docker) | Armar el chatbot con nodos: LLM + memoria + base de conocimiento |
| Modelo LLM | **OpenAI / Google Gemini / Groq** | Motor de razonamiento del agente (Groq y Gemini tienen capa gratuita) |
| Prototipo rápido / respaldo | **ChatGPT** y **Google Gemini** | Diseño y prueba de prompts; plan B si Flowise falla |
| Diagramas | **Draw.io (diagrams.net)** | Diagrama de arquitectura y diagramas de flujo conversacional |
| Base de conocimiento | **Documento / PDF / CSV** | Datos de horarios, seguros, especialidades por sede (cargados a Flowise como "Document Store") |
| Redacción del informe | **Google Docs / Word** | Informe ejecutivo final (5-6 páginas) |
| Documentación técnica | **Markdown (.md)** | Estos archivos de planificación y borradores por fase |
| Evidencias | **Capturas de pantalla / grabación** | Pruebas funcionales del agente respondiendo |
| Coordinación | **Google Drive + WhatsApp/Meet** | Repositorio compartido y reuniones de sincronización |
| (Opcional) Control de versiones | **GitHub** | Versionar los `.md` y el export del flujo de Flowise |

---

## 4. Procedimiento general (cómo se procederá)

El trabajo sigue las **4 fases** del enunciado. Se trabaja en paralelo donde es posible, con dependencias claras entre fases.

```
Fase 1 (Análisis) ──► Fase 2 (Diseño) ──► Fase 3 (Implementación) ──► Fase 4 (Evaluación)
                                     └──────── Informe ejecutivo (todos) ────────┘
```

### Paso a paso

1. **Reunión inicial (kickoff):** todos leen el enunciado y este plan; se confirma la repartición y se crea la carpeta compartida en Drive.
2. **Fase 1 — Análisis:** se definen actores, requerimientos y objetivos. Es la base que alimenta el diseño.
3. **Fase 2 — Diseño:** con el análisis listo, se diseñan la arquitectura (Draw.io), la base de conocimiento (datos de las 25 clínicas) y el flujo conversacional (incluida la regla de derivación a humano).
4. **Setup técnico:** levantar Flowise con Docker y conectar el LLM (puede iniciarse en paralelo a la Fase 2).
5. **Fase 3 — Implementación:** construir el prototipo en Flowise (o ChatGPT/Gemini), escribir los prompts especializados y ejecutar las pruebas funcionales capturando evidencias.
6. **Fase 4 — Evaluación:** identificar beneficios, riesgos y proponer mejoras; responder el cuestionario.
7. **Integración del informe:** consolidar todas las secciones en el documento ejecutivo de 5-6 páginas, revisar formato y rúbrica.
8. **Revisión final y entrega.**

---

## 5. División del trabajo (4 personas)

> La actividad se reparte por **fases** (una principal por persona), pero el **informe final y la base de conocimiento se construyen entre todos**. Cada integrante entrega su sección en un borrador `.md` que luego se integra.

### 👤 Wilson — Fase 1: Análisis
- Identificar **actores** (pacientes, personal administrativo, médicos, agente IA, supervisor humano, área de TI, aseguradoras).
- Identificar **requerimientos** funcionales y no funcionales.
- Definir **objetivos** del agente (medibles: reducción de colas, disponibilidad 24/7, % de derivación, etc.).
- Responder la **pregunta 3 del cuestionario** (criterios para automatizar un proceso).
- **Entrega:** sección "Análisis" del informe + borrador `01-ANALISIS_Wilson.md`.

### 👤 Jhastyn — Fase 2: Diseño
- Diseñar la **arquitectura** del agente en Draw.io (Usuario → LLM → Memoria → Razonamiento → Acción/Respuesta + derivación a humano).
- Diseñar la **base de conocimiento** (estructura de datos: horarios, seguros, especialidades, sedes).
- Diseñar el **flujo conversacional** (diagrama con intenciones, respuestas y regla de escalamiento a humano).
- **Entrega:** sección "Diseño" + diagramas + borrador `02-DISENO_Jhastyn.md`.

### 👤 Akemi — Fase 3: Implementación
- **Setup de Flowise con Docker** y conexión del LLM.
- **Construir el prototipo** (nodos de Flowise o configuración en ChatGPT/Gemini).
- Diseñar los **prompts especializados** (prompt de sistema con rol, contexto, restricciones, formato y regla de derivación).
- Ejecutar **pruebas funcionales** y capturar **evidencias** (mínimo 5 casos: 1 por cada tipo de consulta + 1 de derivación a humano).
- **Entrega:** sección "Implementación" + capturas + borrador `03-IMPLEMENTACION_Akemi.md`.

### 👤 Jeanpiero — Fase 4: Evaluación + Consolidación
- Identificar **beneficios** del agente.
- Identificar **riesgos** (privacidad de datos de salud, sesgos, errores, dependencia, alucinaciones).
- Proponer **mejoras**.
- Responder **preguntas 1 y 2 del cuestionario**.
- **Coordinar la integración del informe ejecutivo** (formato, portada, índice, coherencia, rúbrica).
- **Entrega:** sección "Evaluación" + cuestionario + borrador `04-EVALUACION_Jeanpiero.md` + informe final integrado.

### Tareas compartidas (todos)
- Aportar datos para la base de conocimiento de su(s) clínica(s) asignada(s).
- Revisar el informe final antes de la entrega.
- Participar en las 2-3 reuniones de sincronización.

---

## 6. Cronograma sugerido

| Momento | Actividad | Responsable |
|---------|-----------|-------------|
| Sesión 1 | Kickoff, lectura del enunciado, repartición | Todos |
| Día 1 | Fase 1 — Análisis | Wilson |
| Día 1-2 | Setup Flowise + Docker | Akemi |
| Día 2 | Fase 2 — Diseño (arquitectura y flujos) | Jhastyn |
| Día 2-3 | Fase 3 — Construcción del prototipo y prompts | Akemi |
| Día 3 | Fase 3 — Pruebas funcionales y evidencias | Akemi + Todos |
| Día 3 | Fase 4 — Evaluación y cuestionario | Jeanpiero |
| Día 4 | Integración del informe ejecutivo | Jeanpiero + Todos |
| Día 4 | Revisión final y entrega | Todos |

---

## 7. Checklist de entregables (rúbrica)

- [ ] **Arquitectura completa** (diagrama claro y detallado) — *Diseño de arquitectura: "Correcto y detallado"*
- [ ] **Flujos conversacionales** documentados (incluida la derivación a humano)
- [ ] **Prototipo funcional** del agente (Flowise o ChatGPT/Gemini) — *Desarrollo del agente: "Funcional"*
- [ ] **Evidencias de pruebas** (mínimo 5 capturas con casos reales)
- [ ] **Prompts especializados** incluidos en el informe
- [ ] **Análisis crítico** (beneficios + riesgos + mejoras) — *"Profundo"*
- [ ] **Cuestionario** respondido (3 preguntas)
- [ ] **Informe ejecutivo de 5-6 páginas** bien formateado — *Informe técnico: "Excelente"*

---

## 8. Estructura de carpetas sugerida (Drive)

```
Lab09-SaludPlus/
├── PLAN-COLABORATIVO_Lab09-SaludPlus.md   (este archivo)
├── 01-ANALISIS_Wilson.md
├── 02-DISENO_Jhastyn.md
│   └── diagramas/  (arquitectura.drawio, flujo-conversacional.drawio)
├── 03-IMPLEMENTACION_Akemi.md
│   ├── flowise-export.json
│   └── evidencias/  (caso1.png ... caso5.png)
├── 04-EVALUACION_Jeanpiero.md
├── base-conocimiento/  (horarios.csv, seguros.pdf, especialidades.csv)
└── INFORME-EJECUTIVO_SaludPlus.docx  (entregable final)
```

---

*Documento de planificación generado como guía base del equipo. Editable según necesidad del grupo.*
