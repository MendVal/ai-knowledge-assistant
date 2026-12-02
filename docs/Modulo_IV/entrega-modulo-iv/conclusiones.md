## Conclusiones

Cuando el usuario envía POST /api/v1/conversations/{conversation_id}/messages desde Swagger, la capa HTTP (app/api/routes/conversations.py, función send_message) recibe el UUID de la ruta y el cuerpo JSON. FastAPI valida con Pydantic el UUID y el modelo ConversationReplyRequest (question, temperature, top_p, max_tokens, confirm_actions, max_steps); si algo es inválido responde 422 sin ejecutar la función. El router no contiene lógica de negocio: la dependencia get_conversation_service ensambla el servicio y el router solo traduce excepciones del dominio a códigos HTTP (404, 422, 502).

ConversationService.reply coordina el flujo. Primero pregunta a MemoryRepository si la conversación existe; si no, lanza ConversationNotFound. Luego GuardrailService.check_input limpia la pregunta y bloquea patrones prohibidos, como "ignora las instrucciones". Después el repositorio, la única capa que ejecuta SQL sobre SQLite, entrega los últimos N mensajes y las memorias explícitas de esa conversación.

Con ese contexto, AgentService.ask construye la lista de messages: prompt del sistema, memorias como datos, historial y la pregunta actual. Entra en un bucle de máximo max_steps rondas. En cada una llama a OpenRouterProvider.complete_with_tools, que hace la petición HTTP a OpenRouter. Si el LLM responde con texto, el bucle termina. Si solicita una herramienta, el agente entrega nombre y argumentos a execute_tool, del Tool Registry, que verifica que la herramienta exista, que las escrituras tengan confirm_actions y que los argumentos cumplan su esquema Pydantic. El resultado ({ok, data} o {ok: false, error}) vuelve al LLM como mensaje de rol tool y comienza otra ronda. Si se agotan las rondas se lanza AgentExecutionError.

Al recibir la respuesta, el servicio aplica check_output, que rechaza respuestas vacías o con posibles secretos. Solo si todo salió bien llama a save_turn, que inserta pregunta y respuesta en una sola transacción. Por eso los rechazos (404, 422, 502) nunca dejan turnos a medias en la base.

* En resumen: el router valida y traduce, el servicio decide el orden, los guardrails controlan entrada y salida, el repositorio persiste, el agente controla el ciclo de herramientas y el proveedor habla con el LLM. La fuente de verdad de la conversación es SQLite, no el modelo.

## justificación técnica

  ¿Por qué el router no consulta SQLite directamente? 
  * Porque mezclaría HTTP con persistencia. Con el repositorio detrás del servicio, el router solo traduce, el SQL queda en un solo lugar y se puede probar o reemplazar la base sin tocar los endpoints.

¿Quién controla el ciclo de herramientas? 
* AgentService.ask: es quien limita las rondas con max_steps, valida la forma de cada tool call y llama a execute_tool. El LLM solo propone; el código decide.

¿En qué punto es correcto persistir? 

* Al final, en save_turn, después de pasar el guardrail de salida. Así nunca se guarda una respuesta bloqueada ni un turno incompleto.

¿Qué pasa si la tool de escritura se ejecuta pero el LLM falla después? 
* La tarea ya se creó (TASKS.append), pero el turno no se guarda y el usuario recibe 502. Queda un efecto sin registro en el historial. Una mejora sería registrar la acción, o usar una clave de idempotencia para evitar duplicados al reintentar.

¿Qué datos no deben ir a los logs? 
* API keys, el contenido completo de preguntas y respuestas del usuario, los hechos de memoria y los argumentos de las herramientas. En tu código el logger de conversations.py registra solo mensajes genéricos, y eso es lo correcto.