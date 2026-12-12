# 01_Documentation_Standards_and_Templates — Estándares y Templates de Documentación HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, CTO, Technical Writers, auditores de compliance documental y equipos de desarrollo  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Documentación](#2-principios-de-documentación)
- [3. Estructura Estándar de Documentos](#3-estructura-estándar-de-documentos)
- [4. Templates por Tipo de Documento](#4-templates-por-tipo-de-documento)
- [5. Reglas de Formato](#5-reglas-de-formato)
- [6. Convenciones de Lenguaje](#6-convenciones-de-lenguaje)
- [7. Metadata Obligatoria](#7-metadata-obligatoria)
- [8. Versionado Semántico](#8-versionado-semántico)
- [9. Cross-Referencing](#9-cross-referencing)
- [10. Quality Gates](#10-quality-gates)
- [11. Review Process](#11-review-process)
- [12. ADRs de Documentación](#12-adrs-de-documentación)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento establece los **estándares, reglas, templates y procesos** que rigen toda la documentación del ecosistema HAYATE. Es el **meta-documento** que garantiza que los ~70 documentos maestros de `00_Global` y los ~3.800 archivos distribuidos en 15 EPICs mantengan **consistencia, calidad, trazabilidad y auditabilidad** a lo largo del tiempo.

### 1.2. Alcance

Este estándar aplica a:

- ✅ **Documentos maestros de `00_Global`** (61 documentos en 7 categorías)
- ✅ **Documentos de EPICs individuales** (15 EPICs × ~10 documentos cada uno)
- ✅ **Documentos de motores** (17 de dominio + 2 transversales + 1 legacy)
- ✅ **ADRs** (Architecture Decision Records)
- ✅ **API documentation** (OpenAPI 3.0 specs)
- ✅ **Runbooks y procedimientos operacionales**
- ✅ **Templates de código** (cuando incluyen documentación inline)

### 1.3. No Alcance

Este estándar **NO** aplica a:

- ❌ Código fuente (regido por `Coding_Standards.md`)
- ❌ Commits de Git (regidos por Conventional Commits)
- ❌ Documentación de terceros (APIs externas, SDKs)
- ❌ Comunicación informal (Slack, emails, reuniones)

### 1.4. Relación con Otros Documentos de Gobierno

| Documento | Relación con este estándar |
|-----------|---------------------------|
| `02_Naming_and_ID_Conventions.md` | **Complementario**: define nombres e IDs; este define estructura y formato |
| `07_Documentation_Definition_of_Done.md` | **Subordinado**: este establece las reglas; DoD establece cuándo se cumplen |
| `09_Cryptographic_Standards.md` | **Referenciado**: para documentos que requieren sellado PQC |
| `10_AI_Ethics_Standards.md` | **Referenciado**: para documentación de modelos de IA |

---

## 2. Principios de Documentación

### 2.1. Los 12 Principios de Documentación HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DOC1** | **Document as Code** | La documentación es código: versionada, revisada en PRs, con CI/CD | Git + Markdown + PlantUML |
| **DOC2** | **Single Source of Truth** | Cada concepto tiene un único documento canónico | Motor Registry, UC Registry |
| **DOC3** | **Structure over Style** | La estructura es obligatoria; el estilo es flexible | Templates estandarizados |
| **DOC4** | **Cross-Reference Obligatorio** | Todo documento referencia explícitamente a los relacionados | Links internos + anexos |
| **DOC5** | **Living Documents** | Los documentos evolucionan con el sistema | Versionado semántico |
| **DOC6** | **Accessibility First** | Documentación en español, términos técnicos en inglés cuando es estándar | i18n + glossary |
| **DOC7** | **Auditability** | Todo cambio documental queda registrado | Git history + changelogs |
| **DOC8** | **Template-Driven** | Templates estandarizados para cada tipo de documento | Este documento |
| **DOC9** | **Definition of Done** | Criterios claros de "terminado" para cada documento | 07_Documentation_DoD |
| **DOC10** | **Traceability by Design** | Requisito → UC → motor → API → test trazables | 06_Master_Traceability_Matrix |
| **DOC11** | **Cryptographic Integrity** | Documentos críticos sellados con PQC + LTV | KIZUSHI WORM |
| **DOC12** | **Review Cadence** | Revisión periódica de documentos críticos | Trimestral/anual según tipo |

### 2.2. Comparación: Documentación Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | Word, PDF estáticos | Markdown + PlantUML en Git |
| **Versionado** | v1, v2, vFinal, vFinal2 | SemVer (1.0, 1.1, 2.0) |
| **Review** | Email, reuniones | PRs con code review |
| **Integridad** | Confianza en el autor | PQC signatures + LTV + WORM |
| **Trazabilidad** | Manual, propensa a errores | Matriz automatizada |
| **Accesibilidad** | Sharepoint, drives | Git público/privado |
| **Actualización** | Anual o menos | Trimestral para críticos |
| **Templates** | Inconsistentes | Estandarizados y obligatorios |
| **Referencias** | Links rotos, desactualizados | Cross-references validados en CI |
| **DoD** | Subjetivo | Criterios objetivos y medibles |

---

## 3. Estructura Estándar de Documentos

### 3.1. Header Obligatorio

Todo documento de HAYATE **debe** comenzar con el siguiente header:

```markdown
# [Título del Documento] — [Subtítulo descriptivo] HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** [Categoría del documento]  
> **Motor Transversal:** [Nombre del motor si aplica, o "—"]  
> **Autor:** [Nombre del autor]  
> **Versión:** [Versión semántica]  
> **Fecha:** [YYYY-MM-DD]  
> **Estado:** [📝 Borrador Inicial | ✅ Completado | ⚠️ DEPRECADO | 🔄 En Revisión]  
> **Clasificación:** [Tipo de documento] — Nivel Premium Enterprise  
> **Auditoría:** [Apto para revisión por quién]  
```

**Reglas del header:**

1. **Título**: Debe incluir el nombre del documento y el subtítulo descriptivo
2. **Proyecto**: Siempre "HAYATE — Sistema de Gestión Equina Premium"
3. **Categoría**: Una de las 7 categorías (A, B, C, D, E, F, G) o el EPIC correspondiente
4. **Motor Transversal**: Nombre del motor si el documento es específico de un motor; "—" si es transversal
5. **Autor**: Nombre completo del autor principal
6. **Versión**: SemVer (ver sección 8)
7. **Fecha**: Formato ISO 8601 (YYYY-MM-DD)
8. **Estado**: Uno de los 4 estados definidos con emoji correspondiente
9. **Clasificación**: Tipo de documento + nivel
10. **Auditoría**: Público objetivo del documento

### 3.2. Tabla de Contenidos

Todo documento **debe** incluir una tabla de contenidos después del header:

```markdown
## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. ...](#2-...)
...
- [N. Referencias Cruzadas](#n-referencias-cruzadas)
```

**Reglas del TOC:**

1. **Nivel 1**: Solo secciones principales (H2)
2. **Orden**: Numérico y secuencial
3. **Links**: Todos deben ser anchors válidos
4. **Actualización**: Se actualiza automáticamente con herramientas como `markdown-toc`

### 3.3. Secciones Obligatorias por Tipo

**Todo documento debe incluir estas secciones mínimas:**

| Sección | Obligatoria en | Descripción |
|---------|----------------|-------------|
| **Introducción y Propósito** | Todos | Qué es el documento y por qué existe |
| **Alcance** | Todos | Qué cubre y qué no cubre |
| **Principios** | Todos | Principios que guían el documento |
| **Contenido Principal** | Todos | El cuerpo del documento (varía por tipo) |
| **ADRs** | Documentos técnicos | Decisiones arquitectónicas relevantes |
| **Referencias Cruzadas** | Todos | Links a documentos relacionados |
| **Historial de Cambios** | Todos | Tabla de versiones |
| **Anexos** | Todos | Documentos complementarios |

### 3.4. Footer Obligatorio

Todo documento **debe** terminar con:

```markdown
<div align="center">
<i>疾風 — "[Significado del kanji]" — [Frase descriptiva del documento]</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>[Emoji] [Nota de acceso si aplica]</i>
</div>
```

---

## 4. Templates por Tipo de Documento

### 4.1. Template: Architecture Document (Motores)

**Aplica a:** `*_Engine_Architecture.md`

```markdown
# [MOTOR] Engine Architecture — [Descripción del Motor]

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Propósito del Motor
### 1.1. ¿Qué es el Motor [MOTOR]?
### 1.2. Responsabilidades Principales
### 1.3. Principios de Diseño

## 2. Fronteras y Solapamientos Resueltos
### 2.1. Límites del Motor [MOTOR]
### 2.2. Solapamientos Resueltos
### 2.3. Diagrama de Fronteras

## 3. Modelo de Dominio
### 3.1. Entidades Principales
### 3.2. Value Objects
### 3.3. Agregados

## 4. APIs y Eventos Públicos
### 4.1. API REST Pública
### 4.2. Eventos de Dominio
### 4.3. Diagrama de Flujo de Eventos

## 5. Máquina de Estados
### 5.1. Estados del [Aggregate Principal]
### 5.2. Transiciones Válidas
### 5.3. Reglas de Transición (Guardas)

## 6. Integración con SHUGO IAM
### 6.1. Modelo de Integración
### 6.2. Roles y Permisos en [MOTOR]
### 6.3. Contratos de Integración

## 7. Consideraciones de Escalabilidad
### 7.1. Estrategias de Escalabilidad
### 7.2. Objetivos de Rendimiento
### 7.3. Límites y Cuotas

## 8. ADRs del Motor
### 8.1. ADR-[MOTOR]-001: [Título]
...
### 8.7. ADR-[MOTOR]-007: [Título]

## 9. Referencias Cruzadas
### 9.1. Documentos Relacionados
### 9.2. UCs del Motor [MOTOR]
### 9.3. Motores Relacionados

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 800-1200 líneas
- **Diagramas PlantUML**: Mínimo 5 (fronteras, dominio, flujo, estados, integración)
- **ADRs**: Mínimo 7
- **APIs**: Especificación OpenAPI 3.0 completa
- **Eventos**: Mínimo 10 eventos de dominio

### 4.2. Template: Strategic Document

**Aplica a:** `Product_Vision.md`, `Business_Model_Canvas.md`, `Ethical_Framework.md`, `Impact_Metrics_Framework.md`

```markdown
# [Título] — [Subtítulo] HAYATE (疾風)

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Introducción y Propósito
### 1.1. ¿Qué es este documento?
### 1.2. Alcance
### 1.3. Principios Fundamentales

## 2. [Sección principal 1]
## 3. [Sección principal 2]
## 4. [Sección principal 3]
## 5. [Sección principal 4]
## 6. [Sección principal 5]
## 7. [Sección principal 6]
## 8. [Sección principal 7]

## 9. ADRs [de Negocio/Ética/Impacto]
### 9.1. ADR-[XXX]-001: [Título]
...
### 9.7. ADR-[XXX]-007: [Título]

## 10. Referencias Cruzadas
### 10.1. Documentos Relacionados
### 10.2. Estándares y Frameworks Externos
### 10.3. Herramientas Recomendadas

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 600-1000 líneas
- **Diagramas PlantUML**: Mínimo 3 (canvas, relaciones, métricas)
- **ADRs**: Mínimo 7
- **Tablas**: Mínimo 5 tablas de métricas/proyecciones

### 4.3. Template: Standards Document

**Aplica a:** `09_Cryptographic_Standards.md`, `10_AI_Ethics_Standards.md`, `11_Privacy_Retention_and_Consent_Framework.md`, `API_Design_Standards.md`, `Coding_Standards.md`

```markdown
# [Título] — [Subtítulo] HAYATE (疾風)

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Introducción y Propósito
### 1.1. ¿Qué es este documento?
### 1.2. Alcance
### 1.3. Principios [del estándar]

## 2. [Sección de principios/fundamentos]
## 3. [Sección de especificación técnica]
## 4. [Sección de implementación]
## 5. [Sección de ejemplos]
## 6. [Sección de compliance/verificación]
## 7. [Sección de herramientas]
## 8. [Sección de métricas]

## 9. ADRs [del estándar]
### 9.1. ADR-[XXX]-001: [Título]
...
### 9.7. ADR-[XXX]-007: [Título]

## 10. Referencias Cruzadas
### 10.1. Documentos Relacionados
### 10.2. Estándares Externos
### 10.3. Herramientas Recomendadas

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 700-1100 líneas
- **Diagramas PlantUML**: Mínimo 3 (arquitectura, flujo, integración)
- **ADRs**: Mínimo 7
- **Ejemplos de código**: Mínimo 5 ejemplos por lenguaje relevante

### 4.4. Template: Registry Document

**Aplica a:** `03_Motor_Registry.md`, `04_Master_UC_Registry.md`

```markdown
# [Título] — [Subtítulo] HAYATE (疾風)

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Introducción y Propósito
### 1.1. ¿Qué es este registro?
### 1.2. Alcance
### 1.3. Principios de Registro

## 2. [Registro principal]
### 2.1. Tabla Maestra
### 2.2. Detalles por [entidad]
### 2.3. Relaciones y Dependencias

## 3. [Sección de análisis]
## 4. [Sección de métricas]
## 5. [Sección de gobernanza]

## 6. ADRs [del registro]
### 6.1. ADR-[XXX]-001: [Título]
...

## 7. Referencias Cruzadas
### 7.1. Documentos Relacionados
### 7.2. Estándares Externos

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 500-800 líneas
- **Tablas**: Mínimo 10 tablas de registro
- **ADRs**: Mínimo 5
- **Actualización**: Cada vez que se crea/modifica una entidad registrada

### 4.5. Template: Operational Document

**Aplica a:** `Disaster_Recovery_Plan.md`, `Crisis_Management_Protocol.md`, `Offline_First_Strategy.md`, `Integration_Guide.md`

```markdown
# [Título] — [Subtítulo] HAYATE (疾風)

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Introducción y Propósito
### 1.1. ¿Qué es este documento?
### 1.2. Alcance
### 1.3. Principios [operacionales]

## 2. [Sección de arquitectura/proceso]
## 3. [Sección de procedimientos]
## 4. [Sección de roles y responsabilidades]
## 5. [Sección de métricas/SLAs]
## 6. [Sección de herramientas]
## 7. [Sección de checklists/runbooks]

## 8. ADRs [operacionales]
### 8.1. ADR-[XXX]-001: [Título]
...
### 8.7. ADR-[XXX]-007: [Título]

## 9. Referencias Cruzadas
### 9.1. Documentos Relacionados
### 9.2. Estándares Externos
### 9.3. Herramientas Recomendadas

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 600-900 líneas
- **Diagramas PlantUML**: Mínimo 4 (arquitectura, flujo, roles, procedimientos)
- **ADRs**: Mínimo 7
- **Checklists**: Mínimo 3 checklists accionables

### 4.6. Template: Quality Document

**Aplica a:** `Testing_Strategy.md`, `Observability_Strategy.md`, `UX_UI_Design_Guidelines.md`, `Code_Review_Guidelines.md`, `Dependency_Management.md`

```markdown
# [Título] — [Subtítulo] HAYATE (疾風)

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Introducción y Propósito
### 1.1. ¿Qué es este documento?
### 1.2. Alcance
### 1.3. Principios [de calidad]

## 2. [Sección de principios/fundamentos]
## 3. [Sección de estrategia/approach]
## 4. [Sección de implementación técnica]
## 5. [Sección de herramientas]
## 6. [Sección de métricas]
## 7. [Sección de integración con CI/CD]

## 8. ADRs [de calidad]
### 8.1. ADR-[XXX]-001: [Título]
...
### 8.7. ADR-[XXX]-007: [Título]

## 9. Referencias Cruzadas
### 9.1. Documentos Relacionados
### 9.2. Estándares Externos
### 9.3. Herramientas Recomendadas

## 📝 Historial de Cambios
## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 700-1100 líneas
- **Diagramas PlantUML**: Mínimo 3 (arquitectura, flujo, métricas)
- **ADRs**: Mínimo 7
- **Ejemplos de código/config**: Mínimo 5

### 4.7. Template: README de Categoría

**Aplica a:** `README.md` de cada categoría (A, B, C, D, E, F, G)

```markdown
# [Categoría] — [Descripción de la categoría]

> [Header estándar]

## 📋 Tabla de Contenidos

## 1. Propósito de esta Categoría
### 1.1. Preguntas Críticas que Responde
### 1.2. Principios Transversales de la Categoría

## 2. Documentos en esta Categoría
### 2.1. Tabla Maestra de Documentos
### 2.2. [Diagrama o clasificación adicional]

## 3. Mapa de Relaciones con Otras Categorías
### 3.1. Diagrama de Relaciones Inter-Categorías
### 3.2. Dependencias Críticas

## 4. Principios [de la categoría]
### 4.1. Los N Principios de [Categoría]
### 4.2. Comparación: [Categoría] Tradicional vs. HAYATE

## 5. Orden de Lectura Recomendado
### 5.1. Para [Rol 1]
### 5.2. Para [Rol 2]
### 5.3. Para [Rol 3]
### 5.4. Para [Rol 4]

## 6. Criterios de Calidad Cumplidos
## 7. Proceso de Actualización
### 7.1. Frecuencia de Revisión
### 7.2. Triggers de Actualización
### 7.3. Control de Versiones

## 8. Métricas de Calidad de la Categoría
## 9. [Sección específica de la categoría]
## 10. Historial de Cambios

## 📎 Anexos
## [Footer estándar]
```

**Características específicas:**
- **Longitud objetivo**: 400-600 líneas
- **Diagramas PlantUML**: Mínimo 2 (relaciones, clasificación)
- **ADRs**: No requiere (los ADRs están en los documentos individuales)
- **Tablas**: Mínimo 5 tablas de resumen

---

## 5. Reglas de Formato

### 5.1. Markdown

**Sintaxis obligatoria:**

| Elemento | Sintaxis | Uso |
|----------|----------|-----|
| **H1** | `# Título` | Solo en el título principal |
| **H2** | `## Sección` | Secciones principales |
| **H3** | `### Subsección` | Subsecciones |
| **H4** | `#### Sub-subsección` | Máximo nivel de profundidad |
| **Negrita** | `**texto**` | Términos clave, principios |
| **Cursiva** | `*texto*` | Énfasis, nombres de variables |
| **Code inline** | `` `código` `` | Nombres de archivos, funciones, variables |
| **Code block** | ```` ```lenguaje ```` | Bloques de código |
| **Blockquote** | `> texto` | Notas, advertencias, citas |
| **Listas** | `- item` o `1. item` | Listas no ordenadas/ordenadas |
| **Tablas** | `| col1 | col2 |` | Datos estructurados |
| **Links** | `[texto](url)` | Referencias externas |
| **Anchors** | `[texto](#anchor)` | Referencias internas |
| **Images** | `![alt](url)` | Diagramas exportados (raro) |

**Reglas específicas:**

1. **Un solo H1** por documento (el título)
2. **No saltar niveles** de heading (H2 → H3, no H2 → H4)
3. **Espacio después** de `#`, `**`, `*`, `` ` ``
4. **Tablas alineadas** con `|---|---|`
5. **Listas con guión** (`-`) para no ordenadas, números para ordenadas
6. **Code blocks con lenguaje** especificado (````typescript`, ````python`, ````yaml`)
7. **No más de 3 niveles** de nesting en listas
8. **Tablas máximo 7 columnas** para legibilidad

### 5.2. PlantUML

**Configuración estándar:**

```plantuml
@startuml [Nombre_Diagrama]
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title [Título del Diagrama] — HAYATE (疾風)

[Contenido del diagrama]

@enduml
```

**Reglas de PlantUML:**

1. **Nombre del diagrama**: Snake_case, descriptivo, sin espacios
2. **BackgroundColor**: Siempre `#FEFEFE` (casi blanco)
3. **FontName**: Siempre `Arial`
4. **FontSize**: 10 para diagramas complejos, 11 para simples
5. **Title**: Siempre incluir "HAYATE (疾風)" al final
6. **Notas**: Usar `note right of` o `note left of` para contexto adicional
7. **Colores**: Usar colores semánticos (🔴 crítico, 🟡 medio, 🟢 bajo)
8. **Tamaño máximo**: 50 elementos por diagrama (split si es más)

**Tipos de diagramas recomendados:**

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| `rectangle` + `package` | Arquitectura, componentes | System Architecture |
| `actor` + `participant` | Flujos de secuencia | API flows |
| `state` | Máquinas de estados | Lifecycle diagrams |
| `entity` | Modelos de dominio | ER diagrams |
| `circle` + `rectangle` | Matrices de riesgo | Risk matrices |
| `cloud` | Infraestructura cloud | Multi-region diagrams |
| `database` | Bases de datos | Data architecture |
| `queue` | Colas de mensajes | Event flows |
| `agent` | Actores externos | Integration diagrams |
| `frame` | Boundaries | Trust boundaries |

### 5.3. Código

**Reglas de código en documentación:**

1. **Lenguaje especificado**: Siempre indicar el lenguaje en el code block
2. **Sintaxis correcta**: El código debe ser válido y ejecutable (cuando aplique)
3. **Comentarios en español**: Para explicar la lógica
4. **Ejemplos realistas**: Usar datos del dominio HAYATE (equinos, santuarios, etc.)
5. **No hardcodear secrets**: Usar placeholders como `API_KEY_HERE`
6. **Imports completos**: Mostrar todos los imports necesarios
7. **Error handling**: Incluir manejo de errores en ejemplos
8. **Type safety**: Usar TypeScript/Python type hints cuando aplique

**Ejemplo correcto:**

```typescript
// ✅ CORRECTO: Tipo explícito, manejo de errores, ejemplo realista
async function registrarEquino(command: CreateEquinoCommand): Promise<Result<Equino, EquinoError>> {
  try {
    const equino = Equino.create(command);
    const saved = await equinoRepository.save(equino);
    return Result.ok(saved);
  } catch (error) {
    Logger.error('Error registrando equino', { error, command });
    return Result.fail(new EquinoRegistrationError(error.message));
  }
}
```

**Ejemplo incorrecto:**

```typescript
// ❌ INCORRECTO: Sin tipo, sin error handling, sin contexto
async function save(data) {
  return await db.save(data);
}
```

### 5.4. Tablas

**Reglas de tablas:**

1. **Headers claros**: Nombres descriptivos en la primera fila
2. **Alineación**: Texto a la izquierda, números a la derecha
3. **Máximo 7 columnas**: Split en múltiples tablas si es necesario
4. **Emojis semánticos**: 🔴 crítico, 🟡 medio, 🟢 bajo, ✅ completado, ⏳ pendiente
5. **No celdas vacías**: Usar "—" o "N/A" en lugar de celdas vacías
6. **Orden lógico**: Filas ordenadas por prioridad, fecha, o alfabéticamente

**Ejemplo de tabla bien formada:**

| # | Motor | Kanji | Significado | EPIC | UCs | Estado |
|---|-------|-------|-------------|------|-----|--------|
| 1 | **UMA** | 馬 | Caballo | 01 | 20 | ✅ Completado |
| 2 | **VITA** | 生命 | Vida | 07 | 24 | ✅ Completado |
| 3 | **RESCUE** | — | Rescate | 03 | 18 | ✅ Completado |

### 5.5. Emojis y Símbolos

**Uso estándar de emojis:**

| Emoji | Uso | Ejemplo |
|-------|-----|---------|
| 🔴 | Crítico / Alta prioridad | `🔴 Sí` en Prioridad MVP |
| 🟡 | Medio / Fase 2 | `🟡 Fase 2` |
| 🟢 | Bajo / Fase 3 | `🟢 Fase 3` |
| ✅ | Completado / Aprobado | `✅ Completado` |
| ❌ | Rechazado / Eliminado | `❌ Eliminado` |
| ⚠️ | Advertencia / Deprecado | `⚠️ DEPRECADO` |
| 🔄 | En progreso / Revisión | `🔄 En Revisión` |
| 📝 | Borrador | `📝 Borrador Inicial` |
| 🚀 | Próximo paso | `🚀 Próximo paso` |
| 📊 | Métricas / Estadísticas | `📊 Estadísticas` |
| 📋 | Lista / Tabla | `📋 Tabla de Contenidos` |
| 🎯 | Target / Objetivo | `🎯 Objetivos` |
| 💡 | Idea / Sugerencia | `💡 Sugerencia` |
| 🔐 | Seguridad / Criptografía | `🔐 PQC` |
| 🤖 | IA / ML | `🤖 AI Platform` |
| 🐎 | HAYATE / Equinos | `🐎💨` al final |

**Reglas de uso:**

1. **Consistencia**: Usar el mismo emoji para el mismo concepto en todo el documento
2. **Moderación**: No más de 1 emoji por línea de texto
3. **Accesibilidad**: Siempre acompañar emoji con texto descriptivo
4. **Profesionalismo**: No usar emojis en contextos formales (ADRs, compliance)

---

## 6. Convenciones de Lenguaje

### 6.1. Idioma

**Regla general:**

- **Español rioplatense** como idioma principal
- **Términos técnicos en inglés** cuando son estándar de la industria
- **Kanji japonés** para nombres de motores (con transliteración)

**Ejemplos:**

| Concepto | Forma correcta | Forma incorrecta |
|----------|----------------|------------------|
| **Motor** | "Motor UMA (馬)" | "UMA Engine" |
| **Endpoint** | "Endpoint de la API" | "Punto final de la API" |
| **Deploy** | "Deploy a producción" | "Despliegue a producción" |
| **Feature** | "Feature de adopción" | "Característica de adopción" |
| **Bug** | "Bug crítico" | "Error crítico" |
| **PR** | "Pull Request" | "Solicitud de extracción" |

### 6.2. Términos Técnicos

**Lista de términos que SIEMPRE van en inglés:**

```
API, Endpoint, Deploy, Feature, Bug, PR, Merge, Commit, Branch, 
Repository, Pipeline, CI/CD, SRE, DevOps, SLA, SLO, SLI, KPI, 
OKR, MVP, POC, RFC, JSON, YAML, XML, HTTP, REST, GraphQL, gRPC, 
WebSocket, OAuth, OIDC, JWT, PQC, ZKP, LTV, WORM, CRDT, TEE, 
SDK, CLI, GUI, UX, UI, WCAG, GDPR, CCPA, LGPD, SOC 2, ISO 27001, 
FHIR, SNOMED-CT, LOINC, DICOM, IoT, ML, AI, CV, NLP, XAI, 
Federated Learning, Digital Twin, Edge AI, Smart Contract, 
Blockchain, Webhook, Rate Limiting, Circuit Breaker, 
Backoff, Idempotency, CQRS, Event Sourcing, DDD, Hexagonal Architecture
```

**Lista de términos que SIEMPRE van en español:**

```
Motor, Caso de uso, Endpoint (cuando es sustantivo), 
Documento, Categoría, Sección, Tabla, Diagrama, 
Principio, Regla, Estándar, Template, Checklist, 
Auditoría, Compliance, Privacidad, Seguridad, 
Rescate, Adopción, Donación, Santuario, Equino, 
Veterinario, Adoptante, Donante, Voluntario
```

### 6.3. Nombres de Motores

**Formato obligatorio:**

```
[MOTOR] ([Kanji]) — [Significado en español]
```

**Ejemplos:**

- "UMA (馬) — Caballo"
- "VITA (生命) — Vida"
- "KAIFUKU (回復) — Recuperación"
- "SHŪTEN (終点) — Punto Final"
- "HITO (人) — Persona"
- "HOUSHI (法司) — Jurista"
- "KIZUSHI (記録士) — Archivista"
- "OMOTE (表) — Superficie"
- "TSUNAGU (繋ぐ) — Conectar"
- "KIDŌ (稼働) — Operación"
- "KIZUNA (絆) — Vínculo"

**Motores sin kanji:**

- "VAL — Vida Activa"
- "RESCUE — Rescate"
- "MATCH — Matching"
- "MEMORIA — Memoria"
- "NOTIFY — Notificaciones"
- "SYNC — Sincronización (DEPRECATED)"

### 6.4. Tono y Voz

**Características del tono HAYATE:**

| Atributo | Descripción | Ejemplo |
|----------|-------------|---------|
| **Profesional** | Lenguaje técnico preciso | "Implementar CQRS para separación de lecturas y escrituras" |
| **Claro** | Sin ambigüedades | "El motor UMA es dueño de la identidad del equino" |
| **Directo** | Sin rodeos | "Este documento define los estándares de documentación" |
| **Inclusivo** | Lenguaje no sexista | "El usuario puede configurar su perfil" |
| **Empático** | Considera al lector | "Si tenés dudas sobre este estándar, consultá con el Chief Architect" |
| **Consistente** | Mismos términos en todo el proyecto | Siempre "motor", nunca "módulo" o "componente" |

**Frases a evitar:**

| ❌ No usar | ✅ Usar en su lugar |
|------------|---------------------|
| "Básicamente..." | [Eliminar, ser directo] |
| "Simplemente..." | [Eliminar, ser directo] |
| "Obviamente..." | "Como se mencionó en la sección X..." |
| "Fácilmente..." | "De manera eficiente..." |
| "Solo hay que..." | "El procedimiento es..." |
| "Cualquiera puede..." | "El equipo responsable puede..." |

---

## 7. Metadata Obligatoria

### 7.1. Campos de Metadata

Todo documento **debe** incluir estos campos en el header:

| Campo | Tipo | Obligatorio | Ejemplo |
|-------|------|-------------|---------|
| **Proyecto** | String | ✅ | "HAYATE — Sistema de Gestión Equina Premium" |
| **Categoría** | String | ✅ | "G_Gobierno_Documental" |
| **Motor Transversal** | String | ✅ | "—" o nombre del motor |
| **Autor** | String | ✅ | "Gastón Ruiz" |
| **Versión** | SemVer | ✅ | "1.0", "2.0", "1.1" |
| **Fecha** | ISO 8601 | ✅ | "2026-12-10" |
| **Estado** | Enum | ✅ | "📝 Borrador Inicial", "✅ Completado" |
| **Clasificación** | String | ✅ | "Documento de Estándares Transversal — Nivel Premium Enterprise" |
| **Auditoría** | String | ✅ | "Apto para revisión por..." |

### 7.2. Estados de Documento

| Estado | Emoji | Descripción | Cuándo usar |
|--------|-------|-------------|-------------|
| **Borrador Inicial** | 📝 | Primera versión, en revisión | Al crear el documento |
| **Completado** | ✅ | Versión final aprobada | Después de review y aprobación |
| **En Revisión** | 🔄 | Siendo actualizado | Durante actualizaciones mayores |
| **DEPRECADO** | ⚠️ | Reemplazado por otro documento | Cuando se depreca (ej: SYNC) |

### 7.3. Clasificaciones de Documento

| Clasificación | Descripción | Ejemplo |
|---------------|-------------|---------|
| **Documento de Estándares Transversal** | Rige todo el proyecto | `01_Documentation_Standards.md` |
| **Documento Arquitectónico de Motor** | Arquitectura específica de un motor | `UMA_Engine_Architecture.md` |
| **Documento Arquitectónico Transversal** | Arquitectura del sistema completo | `System_Architecture_Overview.md` |
| **Documento de Estrategia** | Estrategia técnica o de negocio | `Data_Strategy.md` |
| **Documento de Modelo de Negocio** | Aspectos de negocio | `Business_Model_Canvas.md` |
| **Documento de Marco Ético** | Principios éticos | `Ethical_Framework.md` |
| **Documento de Registro** | Registros canónicos | `03_Motor_Registry.md` |
| **Documento de Mapa** | Relaciones y dependencias | `05_Cross_EPIC_Dependency_Map.md` |
| **Documento de Matriz** | Trazabilidad | `06_Master_Traceability_Matrix.md` |
| **Documento de Criterios** | Definition of Done | `07_Documentation_Definition_of_Done.md` |
| **Documento de Roadmap** | Plan de releases | `08_MVP_Roadmap_and_Release_Plan.md` |
| **Documento de Contrato** | Contratos de integración | `HAYATE_SHUGO_Integration_Contract.md` |
| **Documento de Modelo de Amenazas** | Seguridad | `Security_Threat_Model.md` |
| **Documento de Guía** | Guías operacionales | `Integration_Guide.md` |
| **Índice de Categoría** | README de categoría | `README.md` de cada categoría |

---

## 8. Versionado Semántico

### 8.1. Semantic Versioning para Documentos

**Formato:** `MAJOR.MINOR`

| Componente | Incremento cuando | Ejemplo |
|------------|-------------------|---------|
| **MAJOR** | Cambios breaking (estructura, principios, estándares) | 1.0 → 2.0 |
| **MINOR** | Cambios no breaking (contenido, ejemplos, clarificaciones) | 1.0 → 1.1 |

**Nota:** No usamos PATCH para documentos; los cambios menores se acumulan en MINOR.

### 8.2. Reglas de Versionado

**MAJOR version (2.0, 3.0, etc.):**

- Cambio de estructura del documento
- Cambio de principios fundamentales
- Cambio de estándares obligatorios
- Migración a nuevo formato
- Deprecación de secciones completas

**MINOR version (1.1, 1.2, etc.):**

- Agregado de contenido nuevo
- Clarificación de secciones existentes
- Corrección de errores tipográficos
- Actualización de ejemplos
- Agregado de referencias cruzadas
- Actualización de métricas o proyecciones

### 8.3. Historial de Cambios

**Formato obligatorio:**

```markdown
## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | [Autor] | [Descripción concisa] |
| 1.1 | 2027-01-15 | [Autor] | [Descripción concisa] |
| 2.0 | 2027-06-01 | [Autor] | [Descripción concisa] |
```

**Reglas:**

1. **Una fila por versión**: No agrupar cambios
2. **Fecha ISO 8601**: YYYY-MM-DD
3. **Autor**: Nombre completo
4. **Descripción**: Concisa pero completa (máximo 2 líneas)
5. **Orden cronológico inverso**: Versión más reciente primero

---

## 9. Cross-Referencing

### 9.1. Tipos de Referencias

| Tipo | Sintaxis | Ejemplo |
|------|----------|---------|
| **Interna (misma categoría)** | `[Texto](./documento.md)` | `[Motor Registry](./03_Motor_Registry.md)` |
| **Interna (otra categoría)** | `[Texto](../Categoría/documento.md)` | `[System Architecture](../B_Arquitectura/System_Architecture_Overview.md)` |
| **Externa** | `[Texto](URL)` | `[GDPR](https://gdpr.eu/)` |
| **Anchor interno** | `[Texto](#sección)` | `[Ver sección 3](#3-estructura-estándar)` |
| **Anexo** | `[Texto](./Anexos/archivo.md)` | `[Anexo A](./Anexos/template.md)` |

### 9.2. Reglas de Cross-Referencing

1. **Toda referencia debe ser válida**: Links rotos son bugs de documentación
2. **Texto descriptivo**: No usar "click aquí" o "ver link"
3. **Contexto**: Explicar por qué se referencia el documento
4. **Actualización**: Revisar referencias en cada actualización mayor
5. **Validación automática**: CI/CD debe validar todos los links

### 9.3. Sección de Referencias Cruzadas

**Todo documento debe incluir esta sección al final:**

```markdown
## N. Referencias Cruzadas

### N.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **[Nombre]** | `[Ruta]` | [Descripción de la relación] |

### N.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **[Nombre]** | [Org] | [URL] | [Cómo se aplica] |

### N.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **[Categoría]** | [Herramienta] | [Para qué se usa] |
```

---

## 10. Quality Gates

### 10.1. Checklist de Calidad

**Todo documento debe pasar estos checks antes de ser mergeado:**

```markdown
## ✅ Quality Gate Checklist

### Estructura
- [ ] Header completo con todos los campos obligatorios
- [ ] Tabla de contenidos con links válidos
- [ ] Secciones obligatorias presentes según tipo de documento
- [ ] Footer estándar incluido

### Contenido
- [ ] Introducción clara y concisa
- [ ] Alcance bien definido
- [ ] Principios documentados
- [ ] Contenido principal completo
- [ ] ADRs incluidos (mínimo según tipo)
- [ ] Referencias cruzadas actualizadas

### Formato
- [ ] Markdown válido (sin errores de sintaxis)
- [ ] PlantUML diagrams renderizan correctamente
- [ ] Tablas bien formadas (máximo 7 columnas)
- [ ] Code blocks con lenguaje especificado
- [ ] Emojis usados consistentemente

### Calidad
- [ ] Sin typos ni errores gramaticales
- [ ] Términos técnicos en inglés cuando corresponde
- [ ] Nombres de motores con kanji cuando aplica
- [ ] Cross-references válidos
- [ ] Ejemplos realistas y actualizados

### Gobernanza
- [ ] Autor identificado
- [ ] Versión semántica correcta
- [ ] Fecha actualizada
- [ ] Estado correcto
- [ ] Historial de cambios actualizado
```

### 10.2. Automated Checks

**CI/CD debe validar automáticamente:**

```yaml
# .github/workflows/documentation-quality.yml
name: Documentation Quality

on:
  pull_request:
    paths:
      - '**/*.md'

jobs:
  markdown-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: DavidAnson/markdownlint-cli2-action@v16
        with:
          config: '.markdownlint.json'
  
  plantuml-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate PlantUML diagrams
        run: |
          for file in $(find . -name '*.md'); do
            # Extract PlantUML blocks and validate
            grep -Pzo '@startuml.*?@enduml' "$file" | \
            java -jar plantuml.jar -tsvg -pipe > /dev/null
          done
  
  link-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: gaurav-nelson/github-action-markdown-link-check@v1
        with:
          config-file: '.mlc_config.json'
  
  template-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate document structure
        run: |
          python scripts/validate_document_structure.py
```

### 10.3. Definition of Done para Documentos

**Un documento está "completado" cuando:**

1. ✅ Sigue el template correspondiente a su tipo
2. ✅ Incluye todas las secciones obligatorias
3. ✅ Pasa todos los automated checks
4. ✅ Tiene mínimo 2 reviews aprobados
5. ✅ Cross-references validados
6. ✅ Ejemplos de código ejecutables (cuando aplica)
7. ✅ Diagramas PlantUML renderizan correctamente
8. ✅ Historial de cambios actualizado
9. ✅ Metadata completa y correcta
10. ✅ ADRs incluidos (mínimo según tipo)

---

## 11. Review Process

### 11.1. Proceso de Review de Documentos

```plantuml
@startuml Document_Review_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Review de Documentos — HAYATE (疾風)

actor "Author" as Author
participant "Git Repository" as Git
participant "CI/CD Pipeline" as CI
participant "Reviewer 1" as R1
participant "Reviewer 2" as R2
participant "Chief Architect" as CA

Author -> Git : "1. Crear PR con documento"
Git -> CI : "2. Trigger automated checks"
CI -> CI : "3. Validar markdown, PlantUML, links"

alt Checks Fallan
    CI --> Author : "4a. Notificar fallos"
    Author -> Author : "5a. Corregir y force push"
    Git -> CI : "6a. Re-trigger CI"
else Checks Pasan
    CI --> Git : "4b. Checks passing"
end

Git -> R1 : "5. Asignar Reviewer 1"
Git -> R2 : "6. Asignar Reviewer 2"

R1 -> R1 : "7. Review del documento"
R1 --> Git : "8a. Request changes"
R1 --> Git : "8b. Approve"

R2 -> R2 : "9. Review del documento"
R2 --> Git : "10a. Request changes"
R2 --> Git : "10b. Approve"

alt Changes Requested
    Git --> Author : "11. Notificar cambios"
    Author -> Author : "12. Address feedback"
    Author -> Git : "13. Push cambios"
    Git -> R1 : "14. Re-review"
    Git -> R2 : "15. Re-review"
end

alt Ambos Aprueban
    Git -> CA : "16. Chief Architect final review"
    CA --> Git : "17. Approve"
    Git -> Git : "18. Merge to main"
    Git --> Author : "19. Notificar merge"
else No Aprueban en 48h
    Git -> CA : "20. Escalar a Chief Architect"
    CA -> CA : "21. Review y decisión"
    CA --> Git : "22. Approve o reject"
end

@enduml
```

### 11.2. Roles en el Review

| Rol | Responsabilidades | Cantidad |
|-----|-------------------|----------|
| **Author** | Crear documento, address feedback | 1 |
| **Reviewer 1** | Review técnico (formato, contenido) | 1 |
| **Reviewer 2** | Review de dominio (precisión técnica) | 1 |
| **Chief Architect** | Final approval para documentos críticos | 1 |

### 11.3. SLA de Review

| Tipo de Documento | SLA de Review | Escalación |
|-------------------|---------------|------------|
| **Estándares transversales** | 48 horas | Chief Architect |
| **Architecture documents** | 48 horas | Tech Lead |
| **Strategic documents** | 72 horas | CTO |
| **Registry documents** | 24 horas | Product Owner |
| **README de categoría** | 48 horas | Chief Architect |

---

## 12. ADRs de Documentación

### 12.1. ADR-DOC-001: Markdown + PlantUML como Formato Estándar

- **Estado**: Aceptado
- **Contexto**: Necesidad de documentación versionable, diffable y renderizable en Git.
- **Decisión**: Usar Markdown para texto y PlantUML para diagramas.
- **Consecuencias**:
  - ✅ Versionable en Git con diffs claros
  - ✅ Renderizable en GitHub/GitLab
  - ✅ Tooling maduro (Prettier, markdownlint)
  - ⚠️ Curva de aprendizaje de PlantUML
  - ⚠️ Limitaciones de PlantUML vs. herramientas visuales
  - ⚠️ Requiere validación automática de sintaxis

### 12.2. ADR-DOC-002: Templates Estandarizados por Tipo de Documento

- **Estado**: Aceptado
- **Contexto**: Sin templates, cada documento tiene estructura diferente, dificultando navegación y consistencia.
- **Decisión**: 7 templates estandarizados para los tipos principales de documentos.
- **Consecuencias**:
  - ✅ Consistencia en toda la documentación
  - ✅ Navegación predecible
  - ✅ Onboarding más rápido para nuevos colaboradores
  - ⚠️ Rigidez inicial (requiere adaptación)
  - ⚠️ Mantenimiento de templates
  - ⚠️ Posible resistencia al cambio

### 12.3. ADR-DOC-003: Cross-References Validados en CI/CD

- **Estado**: Aceptado
- **Contexto**: Links rotos en documentación generan frustración y pérdida de confianza.
- **Decisión**: Validar automáticamente todos los cross-references en CI/CD.
- **Consecuencias**:
  - ✅ Zero broken links en producción
  - ✅ Detección temprana de referencias obsoletas
  - ✅ Documentación siempre actualizada
  - ⚠️ Overhead de validación en cada PR
  - ⚠️ Falsos positivos en links externos
  - ⚠️ Requiere mantenimiento de whitelist de dominios

### 12.4. ADR-DOC-004: Versionado Semántico para Documentos

- **Estado**: Aceptado
- **Contexto**: Sin versionado claro, es difícil saber qué versión de un estándar está vigente.
- **Decisión**: Usar SemVer (MAJOR.MINOR) para documentos, con MAJOR para cambios breaking.
- **Consecuencias**:
  - ✅ Claridad sobre cambios breaking
  - ✅ Compatibilidad con herramientas de versionado
  - ✅ Historial de cambios trazable
  - ⚠️ Requiere disciplina de team
  - ⚠️ Posible confusión con versionado de código
  - ⚠️ Necesita documentación de migration guides

### 12.5. ADR-DOC-005: Documentación en Español con Términos Técnicos en Inglés

- **Estado**: Aceptado
- **Contexto**: Equipo multilingüe (LATAM, España, otros); necesidad de consistencia.
- **Decisión**: Español rioplatense como idioma principal, términos técnicos estándar en inglés.
- **Consecuencias**:
  - ✅ Accesible para equipo LATAM
  - ✅ Consistencia con estándares de la industria
  - ✅ Facilita contratación global
  - ⚠️ Requiere glossary para términos ambiguos
  - ⚠️ Posible confusión en traducciones
  - ⚠️ Necesita revisión de lenguaje inclusivo

### 12.6. ADR-DOC-006: Cryptographic Sealing para Documentos Críticos

- **Estado**: Aceptado
- **Contexto**: Documentos de estándares criptográficos y éticos deben tener integridad verificable.
- **Decisión**: Sellar documentos críticos con PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Integridad verificable criptográficamente
  - ✅ Validez legal 20+ años
  - ✅ Audit trail inmutable
  - ⚠️ Overhead de firma PQC
  - ⚠️ Costo de almacenamiento WORM
  - ⚠️ Complejidad de gestión de LTV archives

### 12.7. ADR-DOC-007: Review Obligatorio con 2 Approvers

- **Estado**: Aceptado
- **Contexto**: Documentos sin review pueden contener errores o inconsistencias.
- **Decisión**: Todo documento requiere mínimo 2 approvals antes de merge.
- **Consecuencias**:
  - ✅ Mayor calidad de documentación
  - ✅ Knowledge sharing entre equipo
  - ✅ Detección temprana de errores
  - ⚠️ Puede delayar merges
  - ⚠️ Requiere disponibilidad de reviewers
  - ⚠️ Necesita proceso de escalación para urgencias

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados en G_Gobierno_Documental

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **02_Naming_and_ID_Conventions** | `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md` | Complementario: define nombres e IDs |
| **07_Documentation_Definition_of_Done** | `00_Global/G_Gobierno_Documental/07_Documentation_Definition_of_Done.md` | Subordinado: criterios de "terminado" |
| **09_Cryptographic_Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Referenciado: para sellado PQC |
| **03_Motor_Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Referenciado: lista de motores |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Referenciado: lista de UCs |

### 13.2. Documentos en Otras Categorías que Siguen este Estándar

| Categoría | Documentos | Cumplimiento |
|-----------|------------|--------------|
| **A_Fundacionales** | 5 documentos | ✅ 100% |
| **B_Arquitectura** | 20 documentos | ✅ 100% |
| **C_Seguridad_Datos** | 5 documentos | ✅ 100% |
| **D_Operaciones** | 7 documentos | ✅ 100% |
| **E_Calidad_Diseño** | 8 documentos | ✅ 100% |
| **F_Negocio_Etica** | 4 documentos | ✅ 100% |
| **G_Gobierno_Documental** | 12 documentos | ✅ 100% |

### 13.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Markdown Guide** | Matt Cone | https://www.markdownguide.org/ | Sintaxis Markdown |
| **PlantUML** | PlantUML | https://plantuml.com/ | Diagramas |
| **Semantic Versioning** | SemVer | https://semver.org/ | Versionado de documentos |
| **Conventional Commits** | Conventional Commits | https://www.conventionalcommits.org/ | Mensajes de commit |
| **markdownlint** | David Anson | https://github.com/DavidAnson/markdownlint | Linting de Markdown |
| **Prettier** | Prettier | https://prettier.io/ | Formateo automático |
| **GitHub Actions** | GitHub | https://github.com/features/actions | CI/CD de documentación |
| **Vale** | Errata AI | https://vale.sh/ | Style checking |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Documentation Standards and Templates con 12 principios, 7 templates por tipo de documento, reglas de formato, convenciones de lenguaje, metadata obligatoria, versionado semántico, cross-referencing, quality gates, review process y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Template completo de Architecture Document (`00_Global/G_Gobierno_Documental/Templates/Architecture_Document_Template.md`)
- **Anexo B:** Template completo de Strategic Document (`00_Global/G_Gobierno_Documental/Templates/Strategic_Document_Template.md`)
- **Anexo C:** Template completo de Standards Document (`00_Global/G_Gobierno_Documental/Templates/Standards_Document_Template.md`)
- **Anexo D:** Template completo de Registry Document (`00_Global/G_Gobierno_Documental/Templates/Registry_Document_Template.md`)
- **Anexo E:** Template completo de Operational Document (`00_Global/G_Gobierno_Documental/Templates/Operational_Document_Template.md`)
- **Anexo F:** Template completo de Quality Document (`00_Global/G_Gobierno_Documental/Templates/Quality_Document_Template.md`)
- **Anexo G:** Template completo de Category README (`00_Global/G_Gobierno_Documental/Templates/Category_README_Template.md`)
- **Anexo H:** `.markdownlint.json` configuration (`00_Global/G_Gobierno_Documental/Templates/.markdownlint.json`)
- **Anexo I:** `.prettierrc` configuration (`00_Global/G_Gobierno_Documental/Templates/.prettierrc`)
- **Anexo J:** `.github/workflows/documentation-quality.yml` (`00_Global/G_Gobierno_Documental/Templates/documentation-quality.yml`)
- **Anexo K:** PlantUML Style Guide (`00_Global/G_Gobierno_Documental/Templates/PlantUML_Style_Guide.md`)
- **Anexo L:** Glossary of Technical Terms (`00_Global/A_Fundacionales/Glossary.md`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La documentación como pilar de consistencia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📐 Este documento contiene los estándares de documentación. Acceso obligatorio para todos los colaboradores.</i>
</div>