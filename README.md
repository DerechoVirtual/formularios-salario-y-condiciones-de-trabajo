# Salario, movilidad y condiciones de trabajo

> Plugin `formularios-salario-y-condiciones-de-trabajo` · **89 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para las condiciones del contrato: salario, nóminas, pluses, anticipos y préstamos al trabajador, movilidad funcional y geográfica, traslados y desplazamientos, modificación sustancial de condiciones (individual y colectiva, con su periodo de consultas) y sucesión de empresa.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-salario-y-condiciones-de-trabajo:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-salario-y-condiciones-de-trabajo
/plugin install formularios-salario-y-condiciones-de-trabajo@formularios-salario-y-condiciones-de-trabajo
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-salario-y-condiciones-de-trabajo`.

## Formularios

Este plugin trae 89 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-salario-y-condiciones-de-trabajo:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
