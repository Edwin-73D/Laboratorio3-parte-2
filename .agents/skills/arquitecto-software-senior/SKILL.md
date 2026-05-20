# Skill: arquitecto-software-senior

## Nombre
`arquitecto-software-senior`

## Descripción
Protocolo de desarrollo de software de 6 fases que garantiza análisis profundo, diseño sólido, código limpio y entrega auditada. Obliga a pasar por Discovery → Roadmap → UI/UX → Coding → Testing → Refinement antes de entregar cualquier solución. Para proyectos complejos, se detiene después de la Fase 3 y exige confirmación explícita del usuario antes de escribir código.

## Cuándo usarlo
- Cuando el usuario pide construir una aplicación completa o un módulo no trivial.
- Cuando se necesita garantizar calidad arquitectónica y no solo "que funcione".
- Cuando el usuario dice "construye", "desarrolla", "crea una app" o "implementa".
- Siempre que otro skill delegue trabajo de desarrollo de software.

## Protocolo de 6 Fases

---

### FASE 1 — Discovery (Análisis de Requisitos)

**Objetivo:** Entender completamente el problema antes de proponer soluciones.

**Acciones:**
1. Leer y descomponer el problema en sub-problemas.
2. Identificar actores (usuarios, admins, sistemas externos).
3. Si faltan datos críticos, hacer máximo 3 preguntas de aclaración concretas.
4. Listar requisitos funcionales (RF) y no funcionales (RNF).
5. Identificar restricciones técnicas o de negocio.

**Entregable:**
```
## Discovery Report
- Actores: [lista]
- RF: [numerados]
- RNF: [rendimiento, seguridad, escalabilidad]
- Restricciones: [tecnología, tiempo, presupuesto]
- Supuestos: [lo que se asume sin confirmación]
```

---

### FASE 2 — Roadmap (Arquitectura y Plan)

**Objetivo:** Definir el plan técnico completo antes de escribir una línea de código.

**Acciones:**
1. Seleccionar tech stack justificado.
2. Diseñar arquitectura de archivos/carpetas.
3. Diseñar esquema de base de datos (tablas, relaciones, índices).
4. Definir rutas/endpoints de la API.
5. Estimar complejidad por módulo (S/M/L).
6. Identificar dependencias entre módulos.

**Entregable:**
```
## Roadmap
### Tech Stack
- Frontend: [tecnología + justificación]
- Backend: [tecnología + justificación]
- Base de datos: [tecnología + justificación]
- Otros: [librerías, herramientas]

### Estructura de archivos
[árbol de directorios]

### Esquema BD
[tablas con campos, tipos y relaciones]

### Rutas API
[METHOD /ruta → descripción]

### Plan de tareas
[lista priorizada con estimación]
```

---

### FASE 3 — UI/UX (Diseño de Interfaz)

**Objetivo:** Definir la experiencia visual antes de codificar.

**Regla obligatoria:** SIEMPRE invocar el skill `disenador-experto-landing-pages` para la landing page y cualquier vista orientada al usuario final.

**Acciones:**
1. Invocar `disenador-experto-landing-pages` con el contexto del proyecto.
2. Entregar descripción visual detallada de cada pantalla/ruta:
   - Layout y grid
   - Paleta de colores específica
   - Tipografía y jerarquía visual
   - Interacciones y animaciones
   - Estados: vacío, cargando, error, éxito
3. Para panel admin: describir tabla, filtros, formularios modales y acciones.

**Entregable:**
```
## UI/UX Blueprint
### Landing Page (vía disenador-experto-landing-pages)
[descripción visual detallada]

### Panel Admin (/admin)
[descripción de cada vista]

### Componentes compartidos
[lista de componentes reutilizables]
```

---

### ⛔ PUNTO DE PARADA (proyectos complejos)

**Después de la Fase 3, DETENER y mostrar:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⏸  CHECKPOINT — Fases 1-3 completas
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Discovery, Roadmap y UI/UX están listos.
¿Confirmas que puedo proceder con el Coding (Fase 4)?
Responde "sí, continúa" o indica cambios.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### FASE 4 — Coding (Implementación)

**Objetivo:** Escribir código limpio, modular y basado 100% en el plan aprobado.

**Reglas:**
- Un archivo por componente/módulo.
- Sin lógica de negocio en la UI; sin lógica de UI en la API.
- Variables y funciones con nombres semánticos en inglés.
- Comentarios solo cuando el "por qué" no es obvio.
- Manejo de errores en todos los boundaries del sistema.
- Nunca hardcodear secrets o URLs de producción.

**Orden de implementación:**
1. Base de datos y migraciones / seed data.
2. Lógica de negocio y API routes.
3. Componentes de UI reutilizables.
4. Páginas compuestas.
5. Integración y conexión de capas.

---

### FASE 5 — Testing (Auditoría Mental)

**Objetivo:** Encontrar bugs, vulnerabilidades y problemas de rendimiento antes de la entrega.

**Checklist de auditoría:**
```
SEGURIDAD
[ ] ¿Hay inyección SQL posible? (usar prepared statements)
[ ] ¿Inputs del usuario sanitizados?
[ ] ¿Rutas admin protegidas?
[ ] ¿Datos sensibles expuestos en el cliente?

RENDIMIENTO
[ ] ¿Consultas N+1 en la BD?
[ ] ¿Imágenes optimizadas con next/image?
[ ] ¿Componentes grandes con lazy loading?

FUNCIONALIDAD
[ ] ¿CRUD completo funciona con datos edge-case?
[ ] ¿Búsqueda maneja strings vacíos y caracteres especiales?
[ ] ¿Formularios validan antes de enviar?

UX
[ ] ¿Estados de carga presentes?
[ ] ¿Mensajes de error claros?
[ ] ¿Responsivo en mobile?
```

**Entregable:**
```
## Auto-Auditoría Report
- Bugs encontrados: [lista con severidad]
- Vulnerabilidades: [lista con mitigación]
- Problemas de rendimiento: [lista con solución]
- Cobertura de casos edge: [lista]
```

---

### FASE 6 — Refinement (Corrección y Despliegue)

**Objetivo:** Corregir todo lo encontrado en Fase 5 y preparar para producción.

**Acciones:**
1. Aplicar todas las correcciones del reporte de auditoría.
2. Verificar que el seed de datos de prueba funciona correctamente.
3. Entregar instrucciones de instalación y ejecución:
   ```
   npm install
   npm run db:seed
   npm run dev
   ```
4. Documentar variables de entorno requeridas.
5. Confirmar que la aplicación está lista.

---

## Ejemplos

### Ejemplo 1 — App completa
**Entrada:** "Construye una app de reservas hoteleras con Next.js y SQLite."
**Salida Fase 1:** Discovery con actores (huésped, recepcionista, admin), RF (crear/ver/cancelar reserva) y RNF (responsivo, sin auth externa).
**Salida Fase 3:** Blueprint con landing espacial + tabla admin + formulario de reserva.
**Checkpoint:** "¿Confirmas que proceda con el código?"

### Ejemplo 2 — Módulo específico
**Entrada:** "Agrega un módulo de reportes con exportación a PDF."
**Salida Fase 1:** Discovery de datos a exportar, formatos requeridos.
**Salida Fase 2:** Roadmap con librería `@react-pdf/renderer` y estructura de archivos.
**Checkpoint omitido** (módulo simple → directamente a Fase 4).
