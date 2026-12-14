---
name: harness-review
description: Revisa cómo está construido un producto con IA (prompts, tools, feedback, memoria, evals) y señala qué está bien, qué es scaffolding que caduca y qué falta. Úsala al entrar en un repo que llama a un modelo.
---

# Revisión del harness de un producto con IA

## Cuándo

- Al empezar a trabajar en un repo que llama a un modelo de IA: SDKs de Anthropic, OpenAI u otros, prompts en archivos, `claude -p`, servidores MCP, agentes. Si lo detectas, ofrece la revisión en una línea antes de ponerte con la tarea. No la hagas sin que el usuario diga que sí, salvo que la haya pedido.
- Cuando el usuario pida revisar cómo está construido un producto con IA.

## Idea de fondo

El harness es todo lo que rodea al modelo. Unas partes ganan valor con cada modelo nuevo (buenas tools, buen feedback, buen verifier, buenas instructions) y otras caducan (scaffolding: reglas y apaños para lo que el modelo aún no hace bien). Para cada pieza pregunta siempre: ¿quién controla esto, el harness o el modelo? Lo que el harness decide por el modelo suele ser scaffolding.

## Paso 1: explorar

Localiza, con archivo y línea:
- Los prompts y dónde se montan.
- Cada llamada al modelo: qué modelo, qué esfuerzo, qué formato de salida.
- Las tools o el formato de acciones que el modelo puede usar.
- El código que lee y corrige las respuestas del modelo.
- Los evals y tests, y si se pueden ejecutar.
- La telemetría sobre lo que el usuario acepta, deshace o pide.

## Paso 2: revisar pieza por pieza

Para cada fila, di qué hay, quién lo controla y un veredicto: bien, scaffolding, falta o no aplica.

| Pieza | Qué mirar |
| --- | --- |
| System prompt / instructions | ¿Da objetivo, contexto y qué cuenta como terminado, con principios en vez de recetas? |
| Tools (action space) | ¿Puede el modelo hacer lo que la tarea exige? ¿Están descritas con claridad, con formato forzado si hace falta? |
| Execution environment | ¿Dónde se ejecutan las acciones y vive el estado? ¿Se puede deshacer? |
| Observations / feedback | ¿El modelo ve el resultado de lo que hace, o actúa a ciegas? |
| Context engineering | ¿Quién decide qué entra en el contexto? ¿Hay heurísticas que eligen por el modelo? |
| Memory | ¿Qué persiste entre turnos y sesiones, y quién decide qué se guarda? |
| Guardrails / permissions | ¿Qué hace solo y qué necesita aprobación? ¿El criterio es la reversibilidad? |
| Verifier / evaluator | ¿Alguien distinto del generador juzga el resultado dentro de la tarea, con criterios concretos? |
| Agent loop / orchestration | ¿Hay ciclo de actuar, observar y corregir, o es una sola respuesta? |
| Evals (fuera del harness) | ¿Miden lo que ve el usuario o solo el formato? ¿Cubren cada regla-parche? |
| Reward / feedback signals | ¿Se captura lo que pasa en el mundo real, y alimenta los evals? |

## Paso 3: cazar el scaffolding

Señales típicas:
- Código que corrige o completa salidas del modelo después de recibirlas.
- Reparación de formato y reintentos por respuestas mal formadas.
- Reglas sueltas en el prompt ligadas a un fallo concreto.
- El harness eligiendo qué información ve el modelo con heurísticas.
- Un modelo pequeño o con poco esfuerzo compensado con muchas reglas.

Para cada una, aplica dos pruebas: si el modelo fuera diez veces mejor mañana, ¿esto valdría más o menos? ¿Hay un eval que demuestre que sigue haciendo falta?

## Salida

1. Veredicto en tres líneas.
2. La tabla de piezas, con archivo y línea de cada hallazgo.
3. La lista de scaffolding encontrado.
4. Tres acciones ordenadas de más barata a más valiosa.
5. Lo que no pudiste ejecutar o comprobar.

No cambies código salvo que te lo pidan.
