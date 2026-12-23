# Método Speccy81 (edición básica)

Una skill para Claude Code que lleva un proyecto de la idea al lanzamiento en un orden fijo: investigación por partes, una base de conocimiento verificada para tu asistente de IA, auditoría, un diseño que apruebas antes de escribir código, pruebas de campo y publicación. Funciona de dos maneras: desde cero, o para diagnosticar y continuar un proyecto ya empezado. Es la edición básica, pensada para extensiones y proyectos pequeños de uno o dos días en un solo equipo.

## Qué contiene
- `skills/metodo-speccy81/SKILL.md`: la skill. Claude la carga cuando pides «aplicar el Método Speccy81», «diagnosticar un proyecto existente» o «preparar el lanzamiento».
- `skills/metodo-speccy81/GUIA.md`: el método, paso a paso.
- `skills/metodo-speccy81/plantillas/`: plantillas en Markdown (ficha de contexto, checklist de huecos, diseño, hechos canónicos, pruebas de campo, memoria idempotente, incidente, rendición de cuentas).

## Qué ejecuta, envía o descarga
Nada. El plugin es solo Markdown: sin scripts, sin hooks, sin servidores MCP, sin acceso a la red y sin comandos. Claude lee los ficheros y, solo cuando se lo pides, escribe las plantillas rellenadas en la carpeta de tu propio proyecto.

## Instalación
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install metodo-speccy81@speccy81
```

## Idiomas
El mismo método existe en inglés, catalán, francés, italiano, portugués, alemán, neerlandés y polaco como plugins aparte.

## Licencia
Guía, skill y plantillas: Creative Commons Atribución 4.0 (CC BY 4.0). Código, si lo hubiera: MIT. Atribución sugerida: «Método Speccy81 · Shania Webstudio». La edición completa no está cubierta por estas licencias. Ver `LICENSE`.
