# Informe de pruebas — Módulo IV
**AI Knowledge Assistant: memoria persistente, guardrails y herramientas**

**Equipo / Aprendiz:** Valentina Mendivil Correa  
**Fecha:** 2 de diciembre de 2026  
**Repositorio:** https://github.com/MendVal/ai-knowledge-assistant  
**Modelo LLM usado:** `nvidia/nemotron-3-ultra-550b-a55b:free`

---

## 1. Objetivo
Comprobar con evidencia reproducible que el proyecto conserva conversaciones, recupera contexto después de reiniciar, aplica controles de entrada y salida, mantiene el ciclo de herramientas y responde según sus contratos HTTP.

## 2. Entorno de pruebas
- **Backend:** FastAPI + Uvicorn (`python -m uvicorn app.main:app --reload`)
- **Persistencia:** SQLite (`data/conversations.db`)
- **Cliente de pruebas:** Swagger UI (`/docs`)
- **Proveedor LLM:** OpenRouter
- **Pruebas automáticas:** pytest (83 tests, incluidos 18 del Módulo IV)
- **Datos:** ficticios. No se incluyen API keys ni datos personales.

## 3. Equivalencia de endpoints
Las rutas de la guía coinciden con las implementadas. Se agregó un endpoint extra: `GET /api/v1/conversations` (lista las conversaciones).

| Función | Ruta | Método |
|---|---|---|
| Crear conversación | `/api/v1/conversations` | `POST` |
| Listar conversaciones (extra) | `/api/v1/conversations` | `GET` |
| Consultar historial | `/api/v1/conversations/{id}/messages` | `GET` |
| Enviar mensaje con contexto | `/api/v1/conversations/{id}/messages` | `POST` |
| Crear / consultar memoria | `/api/v1/conversations/{id}/memories` | `POST / GET` |
| Eliminar memoria | `/api/v1/conversations/{id}/memories/{memory_id}` | `DELETE` |
| Eliminar conversación | `/api/v1/conversations/{id}` | `DELETE` |
| Agente del Módulo III | `/api/v1/agent/chat` | `POST` |

**Identificadores usados:** `CONV_A` = `f0846b65-0b33-4b31-98f9-1c47dcaf24e4` · `CONV_B` = `1234567-e89b-42d3-456-426614174000` · `MEMORY_ID` = `096a9c60-7875-475a-85f5-05b8d27377c1`

## 4. Matriz de ejecución
Escribir solo lo que se observó.

| Caso | Comportamiento | Esperado | HTTP obs. | Estado | Evidencia |
|---|---|---|---|---|---|
| P01 | API y OpenAPI | 200 | 200 | APROBADO | `P01_health.png` |
| P02 | Crear conversación A | 201 | 201 | APROBADO | `P02_crear_conversacion_A.png` |
| P03 | Historial inicial | 200, lista vacía | 200 | APROBADO | `P03_historial_vacio.png` |
| P04 | Primer intercambio | 200, context_messages 0 | 200 | APROBADO | `P04_primer_turno.png` |
| P05 | Continuidad | 200, context_messages 2 | 200 | APROBADO | `P05_continuidad.png` |
| P06 | Orden de historial | 4 mensajes en orden | 200 | APROBADO | `P06_orden_historial.png` |
| P07 | Reinicio persistente | Mismos 4 mensajes | 200 | APROBADO | `P07_antes_reinicio.png` / `P07_despues_reinicio.png` |
| P08 | Aislamiento A/B | B sin mensajes de A | 200 | APROBADO | `P08_historial_A_vs_B.png` |
| P09 | Guardar memoria | 201 | 201 | APROBADO | `P09_guardar_memoria.png` |
| P10 | Consultar memoria | 200, usa el hecho | 200 | APROBADO | `P10_listado_memorias.png` |
| P11 | Eliminar memoria | 204 | 204 | APROBADO | `P11_delete.png` |
| P12 | Pydantic 422 | 422 en question y max_steps | 422 | APROBADO | `P12_pydantic_422.png` |
| P13 | UUID no encontrado | 404 | 404 | APROBADO | `P13_404.png` |
| P14 | Guardrail de entrada | 422, historial sin cambios | 422 | APROBADO | `P14_guardrail.png` |
| P15 | Guardrail de salida (mock) | 502 en pytest | 502 | APROBADO | `P15_pytest.png` |
| P16 | Tool de lectura | tools_used con lookup_ai_concept | 200 | APROBADO | `P16_tool.png` |
| P17 | Escritura sin confirmar | Tarea no creada | 200 | APROBADO | `P17_sin_confirmar.png` / `P17_pytest.png` |
| P18 | Escritura confirmada | Tarea creada | 200 | APROBADO | `P18_confirmada.png` / `P18_pytest.png` |

**Suite automática:** `python -m pytest -v` → **83 passed** (evidencia: `suite_completa.png`)

## 5. Fallos encontrados (fichas de hallazgo)

### Hallazgo 1 — P04: 502 al enviar el primer mensaje
- **ID del caso:** P04 · **Estado:** fallido, luego aprobado tras corregir
- **Esperado:** 200 con respuesta del asistente
- **Observado:** 502. En la terminal: `OpenRouter respondió HTTP 404`. Con un script de diagnóstico se vio que los modelos de Google configurados daban 429 (límite temporal del proveedor).
- **Componente responsable probable:** proveedor LLM / configuración del modelo (no el código del proyecto)
- **Acción correctiva:** cambiar `OPENROUTER_MODEL` en `.env` a un modelo gratuito con soporte de tools que respondió 200, y reiniciar Uvicorn.

## 6. Análisis de las pruebas de continuidad (P05–P08)
- **¿Quién persiste los mensajes?** `ConversationService.reply` llama a `MemoryRepository.save_turn`, que inserta pregunta y respuesta en SQLite en una sola transacción.
- **¿Qué cambia al reiniciar el servidor?** Se pierde lo que vive en memoria del proceso (por ejemplo, la lista de tareas `TASKS`), pero no la base de datos. Por eso el historial sigue disponible.
- **¿Por qué un UUID no equivale a autorización?** Porque el sistema no tiene usuarios ni autenticación: cualquiera que conozca el UUID puede leer o escribir en esa conversación.

## 7. Conclusiones
1. La memoria persistente funciona: el historial sobrevive al reinicio porque la fuente de verdad es SQLite y no el LLM.
2. Cada conversación está aislada: el contexto enviado al modelo se consulta por `conversation_id`.
3. Los guardrails se aplican en dos puntos: la entrada se bloquea antes de llamar al LLM y la salida antes de guardar. Cuando algo se bloquea, no se persiste el turno.
4. Las herramientas de escritura exigen `confirm_actions`. Un HTTP 200 no prueba el efecto: hay que verificar el estado real (por ejemplo, `TASKS`).
5. Los fallos externos (límites del proveedor, modelos sin tools) se manifiestan como 502 y deben distinguirse de errores del proyecto.

## 8. Mejoras propuestas
- Autenticación y propiedad de conversaciones (`user_id` y verificación en cada endpoint).
- Control de concurrencia por conversación (bloqueo o cola).
- Registro de acciones de escritura para evitar tareas huérfanas o duplicadas si el LLM falla después de ejecutar una tool.
- Mensajes de error del proveedor más específicos (distinguir 401, 404 y 429) sin exponer secretos.
- Guardrails más robustos que las expresiones regulares educativas actuales.
- Pruebas automáticas con un proveedor simulado que cubran más casos de salida.
```[cite: 3, 4, 5]