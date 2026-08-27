#                    ***Entrega Final***

# 🚀 Ecosistema de Automatización de Triage Técnico y RAG con IA

**Proyecto:** Automatización de Soporte Técnico B2B – Asther Media  
**Orquestador:** n8n  
**Modelo de IA:** Cohere `command-a-03-2025`  
**Bases de Datos:** Airtable & Notion  

---

## 📌 Enlaces Obligatorios del Sistema
* 📊 **Dashboard de Control / Shared View (Airtable):** [[Ver Dashboard en Airtable](TU_LINK_PUBLICO_DE_AIRTABLE_AQUI](https://airtable.com/invite/l?inviteId=invhMgtPJuSjqdGgg&inviteToken=197f31b8850c0f6650ad2a430b2616e2380c125e4f3dfdc0e54713e9ca72b29e&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts))
* 📚 **Base de Conocimiento SOP (Notion):** [Ver Base SOP en Notion](TU_LINK_PUBLICO_DE_NOTION_AQUI)
* 📄 **Diagrama de Arquitectura (PDF):** `DiagramaVisualdeArquitectura.pdf`
* ⚙️ **Workflow de n8n (JSON):** `workflow.json`

---

## 📐 1. Mapa de Arquitectura
El flujo ejecuta en lote los tickets pendientes de Airtable, los clasifica con Cohere (`command-a-03-2025`), consulta el protocolo SOP correspondiente en Notion, redacta una solución técnica RAG, actualiza Airtable a `Procesando IA` y dispara alertas en Slack/Gmail congelando la respuesta final a la espera de aprobación humana (HITL).

---

## 📘 2. Manual Operativo de Datos
* **Tabla `Tickets` (Airtable):** Entidad principal con historial de consultas y propuestas.
* **Tabla `Logs` (Airtable):** Entidad relacional (1:N) que audita ejecuciones exitosas, fallos y tokens.
* **Notion DB:** Repositorio de reglas operativas y protocolos SOP.

---

## 💰 3. Matriz de Costos y Optimización de LLM
* **Modelo Utilizado:** Cohere `command-a-03-2025`
* **Consumo Promedio por Ticket:** ~1,600 tokens
* **Costo por Lote (36 Tickets):** ~$0.05 USD

---

## 🛡️ 4. Seguridad, Resiliencia y Human-in-the-Loop (HITL)
* **HITL:** Notificación previa a Slack y Gmail para revisión humana antes del envío.
* **Resiliencia:** Directiva `On Error: Continue (using error output)` conectada a un puerto `Merge` que registra logs explícitos de falla con la expresión:
  `={{ $json.error?.message || $json.message || JSON.stringify($json) }}`
