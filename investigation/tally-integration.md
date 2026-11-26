---
type: spike
topic: tally-api-mcp-webhooks
status: researched
date: 2026-11-26
target_product: tally.so
---

# Spike: Integración de Tally (`tally.so`) vía API, MCP y Webhooks

## Objetivo
Evaluar cómo crear/actualizar encuestas programáticamente (desde JSON o transformando Excel/CSV), operar mediante agentes IA y extraer/recibir respuestas de `tally.so`, incluyendo límites de uso.

## 1. Capacidades de Integración
- **API REST (`https://api.tally.so`):**
  - Autenticación mediante `Bearer` token generado en la cuenta.
  - **Crear formularios (`POST /forms`):** Recibe `status` (`"PUBLISHED"` o `"DRAFT"`) y `blocks` (`FORM_TITLE`, preguntas, opciones). El título sale del bloque `FORM_TITLE` (`payload.title`).
  - **Leer y actualizar (`GET /forms/{formId}`, `PATCH /forms/{formId}`):** `PATCH` requiere enviar el array `blocks` completo; omitir bloques implica borrarlos. En desplegables (`DROPDOWN_OPTION`), las opciones comparten `groupUuid`.
  - **Excel / CSV:** No hay endpoint nativo para `.xlsx`; requiere un script intermedio que mapee filas/columnas al esquema JSON de `blocks`.
  - **Respuestas bajo demanda (`GET /forms/{formId}/submissions`, `DELETE /forms/{formId}/submissions/{submissionId}`):** Consulta o elimina envíos por formulario.
- **Servidor MCP Oficial (`https://api.tally.so/mcp`):**
  - Soporta OAuth o API Key para clientes MCP (Claude Desktop, Claude Code CLI, Cursor, etc.).
  - Permite crear, listar, editar y borrar formularios y respuestas desde un agente.
- **Webhooks (`FORM_RESPONSE`):**
  - Se configuran en *Integrations > Webhooks* del formulario.
  - Envían `POST` con payload JSON en tiempo real al recibir envíos, con firma HMAC SHA256 en el header `Tally-Signature` y reintentos automáticos ante fallos/timeouts.

## 2. Límites y Consideraciones Operativas
- **Rate limit API:** **100 peticiones/minuto**; superar el límite devuelve `429 Too Many Requests`.
- **Mitigaciones recomendadas:**
  - Preferir Webhooks (`FORM_RESPONSE`) sobre *polling* a `/submissions`.
  - Espaciar escrituras en lote y aplicar reintentos con *backoff* ante `429`.
  - Enviar header `tally-version` para fijar versión de API.
- **Fair use / Plan gratuito:**
  - Umbrales de referencia de uso extensivo: **50.000 envíos/mes**, **100 GB/mes de subidas** (**10 MB** máx. por archivo en free), **500 GB de almacenamiento** y **50.000 emails/mes**.
  - En plan gratuito: conserva *branding* de Tally y sin dominio propio.
- **Nota:** Distinguir `tally.so` (encuestas/formularios) de `tally.xyz` (gobernanza DAO/on-chain).

## 3. Siguiente Paso Técnico sugerido
1. Generar API Key y probar `POST /forms` con un JSON mínimo de prueba (`FORM_TITLE` + 1 pregunta).
2. Exponer un endpoint `POST` en el backend para validar `Tally-Signature` y persistir respuestas.
