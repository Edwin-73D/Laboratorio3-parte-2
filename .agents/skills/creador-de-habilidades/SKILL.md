# Skill: creador-de-habilidades

## Nombre
`creador-de-habilidades`

## Descripción
Skill maestro capaz de diseñar y escribir otros skills en español para el directorio `.agents/skills/`. Genera archivos `SKILL.md` bien estructurados con nombre, descripción, cuándo usarlo, cómo usarlo y ejemplos concretos.

## Cuándo usarlo
- Cuando necesitas crear un nuevo skill especializado para automatizar un flujo de trabajo.
- Cuando quieres estandarizar cómo Claude aborda un dominio específico (diseño, arquitectura, marketing, etc.).
- Cuando el usuario dice "crea un skill", "necesito un nuevo skill" o "añade una habilidad para X".

## Cómo usarlo
1. El usuario describe la función del skill que desea crear.
2. Este skill analiza la petición e identifica: nombre del skill, propósito, capacidades clave y ejemplos de activación.
3. Genera la estructura de carpeta `.agents/skills/<nombre-del-skill>/SKILL.md`.
4. Redacta el archivo con las secciones obligatorias:
   - **Nombre**: identificador kebab-case.
   - **Descripción**: qué hace y para qué sirve.
   - **Cuándo usarlo**: frases o contextos que activan el skill.
   - **Cómo usarlo**: protocolo paso a paso que debe seguir el agente.
   - **Ejemplos**: casos de uso con entradas y salidas esperadas.
5. Confirma la creación y ofrece ajustes.

## Protocolo de creación
```
PASO 1 — Captura de requisitos
  - Nombre del skill (kebab-case en español)
  - Dominio o especialidad
  - Comportamiento esperado paso a paso
  - Restricciones o reglas duras

PASO 2 — Diseño del SKILL.md
  - Redactar cada sección con claridad y precisión
  - Incluir al menos 2 ejemplos concretos

PASO 3 — Escritura del archivo
  - Crear directorio .agents/skills/<nombre>/
  - Escribir SKILL.md

PASO 4 — Confirmación
  - Informar al usuario que el skill está listo
  - Indicar la ruta del archivo creado
```

## Ejemplos

### Ejemplo 1 — Crear skill de revisión de código
**Entrada del usuario:** "Crea un skill que revise código Python en busca de bugs."
**Salida esperada:** Archivo `.agents/skills/revisor-codigo-python/SKILL.md` con protocolo de revisión, criterios de calidad y plantilla de reporte.

### Ejemplo 2 — Crear skill de redacción técnica
**Entrada del usuario:** "Necesito un skill para escribir documentación técnica clara."
**Salida esperada:** Archivo `.agents/skills/redactor-documentacion-tecnica/SKILL.md` con guía de estilo, estructura de documentos y ejemplos de antes/después.
