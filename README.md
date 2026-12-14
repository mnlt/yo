# yo

Mi forma de trabajar con agentes de IA (Claude Code, Codex, Cursor…), para llevarla a cualquier ordenador.

## Instalar

```bash
npx skills add mnlt/yo -g
```

Necesita Node. Elige el agente que haya en el ordenador. Luego, el primer mensaje: "usa yo" (o `/yo` en Claude Code).

Sin Node: pide al agente "clona github.com/mnlt/yo y copia sus skills a tu carpeta de skills".

## Qué hay

- `skills/yo`: el núcleo. Se invoca al empezar.
- `skills/harness-review`: revisa cómo está construido un producto con IA.
- `learnings.md`: el registro de fallos.

## Rutina

- Al terminar una sesión o una prueba: si algo falló, una línea en `learnings.md`.
- Si una lección se repite dos veces: sube al núcleo como aviso.
- Con cada modelo nuevo: borrar lo que ya no haga falta.
