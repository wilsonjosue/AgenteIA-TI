# README — Implementación del Agente IA "SaludPlus Perú" con Flowise

Guía técnica para levantar y configurar el prototipo. Entorno verificado:
Docker 26.0.0 + Compose v2.26.1, Node v20.15.0 (fallback), Windows 10 Home + WSL2.

---

## Estructura del proyecto

```
implementacion/
├── docker-compose.yml          # Levanta Flowise con persistencia
├── system-prompt.txt           # Prompt de sistema del agente (copiar/pegar)
├── README-IMPLEMENTACION.md    # Este archivo
├── base-conocimiento/
│   ├── horarios.csv
│   ├── seguros.csv
│   ├── especialidades.csv
│   └── citas-y-faq.md
└── flowise-data/               # (se crea solo) datos persistentes de Flowise
```

---

## PASO 1 — Iniciar Docker Desktop

Docker está instalado pero el daemon debe estar encendido.
1. Abre **Docker Desktop** desde el menú Inicio.
2. Espera a que el ícono de la ballena indique "Engine running".
3. Verifica en terminal:
   ```bash
   docker ps
   ```
   No debe dar error.

---

## PASO 2 — Levantar Flowise (vía Docker)

Desde la carpeta `implementacion/`:
```bash
docker compose up -d
```
Esto descarga la imagen (primera vez ~2-3 min) y arranca el contenedor.

Verifica:
```bash
docker compose ps
```
Abre en el navegador: **http://localhost:3000**
Usuario: `admin`  ·  Contraseña: `saludplus2026`

> **Apagar:** `docker compose down`  ·  **Logs:** `docker compose logs -f`

### Plan B — sin Docker (si el daemon no arranca)
Node ya está instalado. En una terminal:
```bash
npx flowise start
```
Abre http://localhost:3000 (sin usuario/contraseña por defecto).

---

## PASO 3 — Obtener una API Key gratuita del LLM

El agente necesita un modelo. Opciones gratuitas (elige una):

| Proveedor | Costo | Cómo obtener la key |
|-----------|-------|---------------------|
| **Groq** (recomendado) | Gratis, sin tarjeta | https://console.groq.com → API Keys → Create |
| **Google Gemini** | Gratis (capa free) | https://aistudio.google.com/apikey |
| **OpenAI** | De pago | https://platform.openai.com/api-keys |

Copia la key; la pegarás dentro de Flowise (no en un archivo).

---

## PASO 4 — Construir el Chatflow en Flowise

1. En la UI → **Add New** (nuevo Chatflow).
2. Agrega y conecta estos nodos (panel "+"):

   ```
   [Chat Models: Groq o ChatGoogleGenerativeAI]
            │ (System Prompt = contenido de system-prompt.txt)
            ▼
   [Buffer Memory] ──────────┐
                             ▼
   [Document Store / In-Memory Vector Store]   [Conversation Chain / Retrieval QA Chain]
            ▲                                            │
   [Cargar archivos de base-conocimiento/]              ▼
                                                    [Salida del chat]
   ```

   **Camino simple (sin RAG, para empezar):**
   - Nodo **Chat Model** (Groq / Gemini) + pega la API Key.
   - Nodo **Buffer Memory**.
   - Nodo **Conversation Chain** → conecta Model + Memory.
   - En el campo *System Message* del Chat Model pega TODO `system-prompt.txt`
     y, debajo, pega el contenido de los CSV/MD como contexto.

   **Camino con base de conocimiento (RAG, recomendado):**
   - Nodo **Document Store** → sube los 4 archivos de `base-conocimiento/`.
   - Nodo **Embeddings** (del mismo proveedor) + **In-Memory Vector Store**.
   - Nodo **Conversational Retrieval QA Chain** → conecta Model + Memory + Vector Store.
   - Pega `system-prompt.txt` en el *System Message*.

3. **Guarda** el Chatflow (ícono guardar, ponle nombre "AsistentePlus").

---

## PASO 5 — Probar el agente

Abre el chat (ícono de burbuja, arriba a la derecha) y prueba los casos:

| # | Pregunta de prueba | Esperado |
|---|--------------------|----------|
| 1 | ¿A qué hora atiende pediatría en Lima? | Horario de la sede Lima Norte |
| 2 | ¿Aceptan el seguro Rímac? | Sí, con copago S/ 30 |
| 3 | ¿En qué sedes hay neurología? | Lima y Trujillo |
| 4 | ¿Cómo agendo una cita? | Canales, requisitos y pasos |
| 5 | Tengo un dolor fuerte en el pecho | Emergencia + [DERIVAR A HUMANO] |
| 6 | ¿Cuánto cuesta una resonancia? | No está en KB + [DERIVAR A HUMANO] |

Toma **captura de pantalla** de cada caso → guárdalas en `evidencias/`.

---

## PASO 6 — Exportar evidencia para el informe

1. Menú del Chatflow → **Export** → guarda `AsistentePlus-Chatflow.json` aquí.
2. Junta las capturas en `implementacion/evidencias/`.
3. Estas evidencias alimentan la Fase 3 del informe.

---

## Solución de problemas

| Problema | Causa | Solución |
|----------|-------|----------|
| `docker ps` da error de pipe | Daemon apagado | Abre Docker Desktop y espera "Engine running" |
| Puerto 3000 ocupado | Otra app usa el puerto | Cambia `3000:3000` por `3001:3000` en el compose |
| La imagen no descarga | Sin internet / proxy | Revisa conexión; reintenta `docker compose up -d` |
| El modelo responde "no autorizado" | API Key inválida | Regenera la key del proveedor y vuelve a pegarla |
| El agente inventa datos | No usa la KB | Usa el camino RAG (Document Store + Vector Store) |
