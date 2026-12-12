# 07_Documentation_Definition_of_Done — Definición de Terminado para Documentación HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Calidad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, Technical Writers, QA Leads y auditores de calidad documental  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Definition of Done](#2-principios-de-definition-of-done)
- [3. DoD por Tipo de Documento](#3-dod-por-tipo-de-documento)
- [4. Checklists de Validación](#4-checklists-de-validación)
- [5. Proceso de Aprobación](#5-proceso-de-aprobación)
- [6. Métricas de Calidad Documental](#6-métricas-de-calidad-documental)
- [7. Gobernanza y Responsabilidades](#7-gobernanza-y-responsabilidades)
- [8. Automatización en CI/CD](#8-automatización-en-cicd)
- [9. Excepciones y Escalamiento](#9-excepciones-y-escalamiento)
- [10. ADRs de Definition of Done](#10-adrs-de-definition-of-done)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Documentation Definition of Done (DoD)** establece los **criterios objetivos y medibles** que debe cumplir todo documento del ecosistema HAYATE para ser considerado "completado" y aceptado. Es el estándar de calidad que garantiza que los ~70 documentos maestros de `00_Global` y los ~3.800 archivos de los 15 EPICs mantengan **consistencia, exhaustividad, trazabilidad y auditabilidad**.

### 1.2. Alcance

Este DoD aplica a:

- ✅ **Documentos maestros de `00_Global`** (61 documentos en 7 categorías)
- ✅ **Documentos de EPICs individuales** (15 EPICs × ~10 documentos cada uno)
- ✅ **Documentos de motores** (17 de dominio + 2 transversales + 1 legacy)
- ✅ **ADRs** (Architecture Decision Records)
- ✅ **API documentation** (OpenAPI 3.0 specs)
- ✅ **Runbooks y procedimientos operacionales**
- ✅ **Templates de código** (cuando incluyen documentación inline)

### 1.3. No Alcance

Este DoD **NO** aplica a:

- ❌ Código fuente (regido por `Coding_Standards.md` y `Testing_Strategy.md`)
- ❌ Commits de Git (regidos por Conventional Commits)
- ❌ Documentación de terceros (APIs externas, SDKs)
- ❌ Comunicación informal (Slack, emails, reuniones)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | **Regido por**: sigue los estándares de formato y estructura |
| `02_Naming_and_ID_Conventions.md` | **Regido por**: sigue las convenciones de nombres |
| `03_Motor_Registry.md` | **Referenciado**: valida registro de motores |
| `04_Master_UC_Registry.md` | **Referenciado**: valida registro de UCs |
| `06_Master_Traceability_Matrix.md` | **Validado por**: verifica trazabilidad |

---

## 2. Principios de Definition of Done

### 2.1. Los 10 Principios de DoD Documental

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DoD1** | **Objective Criteria** | Criterios medibles, no subjetivos | Checklists con pass/fail |
| **DoD2** | **Complete Coverage** | Todos los aspectos cubiertos | Exhaustividad verificada |
| **DoD3** | **Consistent Format** | Mismo formato en todo el proyecto | Templates estandarizados |
| **DoD4** | **Cross-Referenced** | Referencias a documentos relacionados | Links validados |
| **DoD5** | **Reviewed and Approved** | Revisión por pares y aprobación | 2+ approvers |
| **DoD6** | **Versioned and Tracked** | Versionado semántico y changelog | SemVer + historial |
| **DoD7** | **Accessible and Searchable** | Fácil de encontrar y navegar | TOC + anchors + búsqueda |
| **DoD8** | **Maintainable** | Fácil de actualizar y mantener | Estructura clara, modular |
| **DoD9** | **Auditable** | Trazabilidad de cambios y decisiones | Git history + ADRs |
| **DoD10** | **Living Document** | Se actualiza con el sistema | Review cadence definida |

### 2.2. Comparación: DoD Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Criterios** | Subjetivos ("se ve bien") | Objetivos (checklists medibles) |
| **Validación** | Manual, inconsistente | Automatizada en CI/CD |
| **Aprobación** | 1 reviewer | 2+ reviewers + owner |
| **Versionado** | v1, v2, vFinal | SemVer (1.0, 1.1, 2.0) |
| **Trazabilidad** | Sin trazabilidad | Git history + changelog |
| **Métricas** | No se miden | 10+ métricas de calidad |
| **Excepciones** | Informales | Proceso formal de escalamiento |

---

## 3. DoD por Tipo de Documento

### 3.1. DoD para Architecture Documents (Motores)

**Aplica a:** `[MOTOR]_Engine_Architecture.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Todos los campos de metadata obligatorios presentes | Manual |
| 2 | **Tabla de contenidos** | TOC con links válidos a todas las secciones | Automated |
| 3 | **9 secciones obligatorias** | Propósito, Fronteras, Modelo de Dominio, APIs, Estados, SHUGO, Escalabilidad, ADRs, Referencias | Manual |
| 4 | **Mínimo 5 diagramas PlantUML** | Fronteras, dominio, flujo, estados, integración | Automated |
| 5 | **Mínimo 7 ADRs** | Decisiones arquitectónicas documentadas | Manual |
| 6 | **APIs con OpenAPI 3.0** | Especificación completa de endpoints | Automated |
| 7 | **Mínimo 10 eventos de dominio** | Eventos con payload, consumidores, firma | Manual |
| 8 | **Máquina de estados completa** | Estados, transiciones, guardas | Manual |
| 9 | **Integración con SHUGO** | Roles, permisos, contratos de integración | Manual |
| 10 | **Consideraciones de escalabilidad** | Estrategias, objetivos de rendimiento, límites | Manual |
| 11 | **Referencias cruzadas** | Documentos relacionados, UCs del motor, motores relacionados | Automated |
| 12 | **Historial de cambios** | Tabla de versiones con fechas y autores | Manual |
| 13 | **Anexos completos** | Documentos complementarios referenciados | Manual |
| 14 | **Footer estándar** | Kanji, descripción, nivel de acceso | Manual |
| 15 | **Longitud objetivo** | 800-1200 líneas | Automated |
| 16 | **Sin typos ni errores gramaticales** | Revisión lingüística | Manual + Automated |
| 17 | **Términos técnicos en inglés** | Consistencia con glossary | Manual |
| 18 | **Nombres de motores con kanji** | Cuando aplica | Manual |
| 19 | **Cross-references validados** | Todos los links internos funcionan | Automated |
| 20 | **Aprobación de 2+ reviewers** | Incluye Chief Architect | Manual |

**Checklist de Aprobación:**

```markdown
## ✅ DoD Checklist: Architecture Document

- [ ] Header completo con metadata
- [ ] Tabla de contenidos con links válidos
- [ ] 9 secciones obligatorias presentes
- [ ] 5+ diagramas PlantUML renderizados
- [ ] 7+ ADRs documentados
- [ ] APIs con OpenAPI 3.0 completo
- [ ] 10+ eventos de dominio
- [ ] Máquina de estados completa
- [ ] Integración SHUGO documentada
- [ ] Escalabilidad considerada
- [ ] Referencias cruzadas actualizadas
- [ ] Historial de cambios
- [ ] Anexos completos
- [ ] Footer estándar
- [ ] 800-1200 líneas
- [ ] Sin typos ni errores
- [ ] Términos técnicos en inglés
- [ ] Kanji en nombres de motores
- [ ] Cross-references validados
- [ ] 2+ approvals recibidos
```

### 3.2. DoD para Strategic Documents

**Aplica a:** `Product_Vision.md`, `Business_Model_Canvas.md`, `Ethical_Framework.md`, `Impact_Metrics_Framework.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria presente | Manual |
| 2 | **Tabla de contenidos** | TOC con links válidos | Automated |
| 3 | **Mínimo 6 secciones principales** | Introducción, principios, contenido, ADRs, referencias | Manual |
| 4 | **Mínimo 3 diagramas PlantUML** | Canvas, relaciones, métricas | Automated |
| 5 | **Mínimo 7 ADRs** | Decisiones estratégicas documentadas | Manual |
| 6 | **Tablas de métricas/proyecciones** | Mínimo 5 tablas cuantitativas | Manual |
| 7 | **Referencias a estándares externos** | Frameworks, regulaciones, herramientas | Manual |
| 8 | **Cross-references a otras categorías** | Documentos relacionados | Automated |
| 9 | **Historial de cambios** | Versionado y autores | Manual |
| 10 | **Anexos completos** | Documentos complementarios | Manual |
| 11 | **Footer estándar** | Kanji, descripción, nivel | Manual |
| 12 | **Longitud objetivo** | 600-1000 líneas | Automated |
| 13 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 14 | **Cross-references validados** | Links internos funcionando | Automated |
| 15 | **Aprobación de 2+ reviewers** | Incluye CTO o VP | Manual |

### 3.3. DoD para Standards Documents

**Aplica a:** `09_Cryptographic_Standards.md`, `10_AI_Ethics_Standards.md`, `11_Privacy_Framework.md`, `API_Design_Standards.md`, `Coding_Standards.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria | Manual |
| 2 | **Tabla de contenidos** | TOC válido | Automated |
| 3 | **Mínimo 8 secciones** | Introducción, principios, especificación, implementación, ejemplos, compliance, herramientas, ADRs | Manual |
| 4 | **Mínimo 3 diagramas PlantUML** | Arquitectura, flujo, integración | Automated |
| 5 | **Mínimo 7 ADRs** | Decisiones de estándar | Manual |
| 6 | **Ejemplos de código** | Mínimo 5 ejemplos por lenguaje relevante | Manual |
| 7 | **Tablas de especificaciones** | Algoritmos, parámetros, configuraciones | Manual |
| 8 | **Referencias a estándares externos** | RFCs, ISO, NIST, W3C | Manual |
| 9 | **Herramientas recomendadas** | Implementaciones y librerías | Manual |
| 10 | **Cross-references validados** | Links internos | Automated |
| 11 | **Historial de cambios** | Versionado | Manual |
| 12 | **Anexos completos** | Especificaciones, guías | Manual |
| 13 | **Footer estándar** | Kanji, descripción | Manual |
| 14 | **Longitud objetivo** | 700-1100 líneas | Automated |
| 15 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 16 | **Aprobación de 2+ reviewers** | Incluye CISO o Chief Architect | Manual |

### 3.4. DoD para Registry Documents

**Aplica a:** `03_Motor_Registry.md`, `04_Master_UC_Registry.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria | Manual |
| 2 | **Tabla de contenidos** | TOC válido | Automated |
| 3 | **Tabla maestra completa** | Todos los items registrados | Manual |
| 4 | **Detalle por item** | Información completa de cada entidad | Manual |
| 5 | **Mínimo 5 tablas de registro** | Datos estructurados | Manual |
| 6 | **Mínimo 2 diagramas PlantUML** | Overview, relaciones | Automated |
| 7 | **Mínimo 5 ADRs** | Decisiones de registro | Manual |
| 8 | **Estadísticas y métricas** | Distribución, cobertura | Manual |
| 9 | **Gobernanza definida** | Responsabilidades y proceso | Manual |
| 10 | **Cross-references validados** | Links a documentos relacionados | Automated |
| 11 | **Historial de cambios** | Versionado | Manual |
| 12 | **Anexos completos** | Documentos complementarios | Manual |
| 13 | **Footer estándar** | Kanji, descripción | Manual |
| 14 | **Longitud objetivo** | 500-800 líneas | Automated |
| 15 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 16 | **Aprobación de 2+ reviewers** | Incluye Product Owner | Manual |

### 3.5. DoD para Operational Documents

**Aplica a:** `Disaster_Recovery_Plan.md`, `Crisis_Management_Protocol.md`, `Offline_First_Strategy.md`, `Integration_Guide.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria | Manual |
| 2 | **Tabla de contenidos** | TOC válido | Automated |
| 3 | **Mínimo 7 secciones** | Introducción, principios, arquitectura, procedimientos, roles, métricas, ADRs | Manual |
| 4 | **Mínimo 4 diagramas PlantUML** | Arquitectura, flujo, roles, procedimientos | Automated |
| 5 | **Mínimo 7 ADRs** | Decisiones operacionales | Manual |
| 6 | **Checklists accionables** | Mínimo 3 checklists | Manual |
| 7 | **Procedimientos paso a paso** | Instrucciones claras | Manual |
| 8 | **Roles y responsabilidades** | Matriz RACI | Manual |
| 9 | **Métricas y SLAs** | Targets medibles | Manual |
| 10 | **Herramientas recomendadas** | Implementaciones | Manual |
| 11 | **Cross-references validados** | Links internos | Automated |
| 12 | **Historial de cambios** | Versionado | Manual |
| 13 | **Anexos completos** | Runbooks, templates | Manual |
| 14 | **Footer estándar** | Kanji, descripción | Manual |
| 15 | **Longitud objetivo** | 600-900 líneas | Automated |
| 16 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 17 | **Aprobación de 2+ reviewers** | Incluye SRE Lead o DevOps Lead | Manual |

### 3.6. DoD para Quality Documents

**Aplica a:** `Testing_Strategy.md`, `Observability_Strategy.md`, `UX_UI_Design_Guidelines.md`, `Code_Review_Guidelines.md`, `Dependency_Management.md`

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria | Manual |
| 2 | **Tabla de contenidos** | TOC válido | Automated |
| 3 | **Mínimo 7 secciones** | Introducción, principios, estrategia, implementación, herramientas, métricas, ADRs | Manual |
| 4 | **Mínimo 3 diagramas PlantUML** | Arquitectura, flujo, métricas | Automated |
| 5 | **Mínimo 7 ADRs** | Decisiones de calidad | Manual |
| 6 | **Ejemplos de código/config** | Mínimo 5 ejemplos | Manual |
| 7 | **Tablas de métricas/targets** | KPIs medibles | Manual |
| 8 | **Herramientas recomendadas** | Implementaciones | Manual |
| 9 | **Integración con CI/CD** | Automatización definida | Manual |
| 10 | **Cross-references validados** | Links internos | Automated |
| 11 | **Historial de cambios** | Versionado | Manual |
| 12 | **Anexos completos** | Templates, configs | Manual |
| 13 | **Footer estándar** | Kanji, descripción | Manual |
| 14 | **Longitud objetivo** | 700-1100 líneas | Automated |
| 15 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 16 | **Aprobación de 2+ reviewers** | Incluye QA Lead o Design Lead | Manual |

### 3.7. DoD para Category README

**Aplica a:** `README.md` de cada categoría (A, B, C, D, E, F, G)

| # | Criterio | Descripción | Validación |
|---|----------|-------------|------------|
| 1 | **Header completo** | Metadata obligatoria | Manual |
| 2 | **Tabla de contenidos** | TOC válido | Automated |
| 3 | **Mínimo 6 secciones** | Propósito, documentos, relaciones, principios, orden de lectura, métricas | Manual |
| 4 | **Mínimo 2 diagramas PlantUML** | Relaciones, clasificación | Automated |
| 5 | **Tabla maestra de documentos** | Lista completa con estado y versión | Manual |
| 6 | **Mapa de relaciones** | Con otras categorías | Manual |
| 7 | **Orden de lectura por rol** | 4+ roles definidos | Manual |
| 8 | **Criterios de calidad** | 10+ criterios con estado | Manual |
| 9 | **Métricas de categoría** | 9+ métricas con targets | Manual |
| 10 | **Proceso de actualización** | Frecuencia y triggers | Manual |
| 11 | **Cross-references validados** | Links internos | Automated |
| 12 | **Historial de cambios** | Versionado | Manual |
| 13 | **Anexos completos** | Documentos relacionados | Manual |
| 14 | **Footer estándar** | Kanji, descripción | Manual |
| 15 | **Longitud objetivo** | 400-600 líneas | Automated |
| 16 | **Sin typos ni errores** | Revisión lingüística | Manual + Automated |
| 17 | **Aprobación de 2+ reviewers** | Incluye Chief Architect | Manual |

---

## 4. Checklists de Validación

### 4.1. Checklist General (Todos los Documentos)

```markdown
## ✅ DoD General Checklist

### Estructura
- [ ] Header completo con todos los campos obligatorios
- [ ] Tabla de contenidos con links válidos
- [ ] Secciones obligatorias presentes según tipo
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
- [ ] 2+ approvals recibidos
```

### 4.2. Checklist de Validación Automatizada

```yaml
# .github/workflows/documentation-dod.yml
name: Documentation DoD Validation

on:
  pull_request:
    paths:
      - '**/*.md'

jobs:
  structure-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Validate header metadata
        run: |
          python scripts/validate_header.py ${{ github.event.pull_request.number }}
      
      - name: Validate table of contents
        run: |
          python scripts/validate_toc.py ${{ github.event.pull_request.number }}
      
      - name: Validate required sections
        run: |
          python scripts/validate_sections.py ${{ github.event.pull_request.number }}
  
  plantuml-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Validate PlantUML diagrams
        run: |
          for file in $(find . -name '*.md'); do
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
  
  length-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check document length
        run: |
          for file in $(find . -name '*.md'); do
            lines=$(wc -l < "$file")
            if [ $lines -lt 400 ]; then
              echo "❌ $file has $lines lines (minimum 400)"
              exit 1
            fi
          done
  
  adr-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Count ADRs
        run: |
          for file in $(find . -name '*.md'); do
            adr_count=$(grep -c "###.*ADR-" "$file" || true)
            if [ $adr_count -lt 7 ]; then
              echo "⚠️ $file has $adr_count ADRs (recommended 7+)"
            fi
          done
  
  approval-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check approvals
        uses: actions/github-script@v6
        with:
          script: |
            const reviews = await github.rest.pulls.listReviews({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: context.payload.pull_request.number
            });
            const approvals = reviews.data.filter(r => r.state === 'APPROVED');
            if (approvals.length < 2) {
              core.setFailed(`Need 2 approvals, got ${approvals.length}`);
            }
```

---

## 5. Proceso de Aprobación

### 5.1. Flujo de Aprobación

```plantuml
@startuml Document_Approval_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Aprobación de Documentos — HAYATE (疾風)

actor "Author" as Author
participant "Git Repository" as Git
participant "CI/CD Pipeline" as CI
participant "Reviewer 1" as R1
participant "Reviewer 2" as R2
participant "Chief Architect" as CA

Author -> Git : "1. Crear PR con documento"
Git -> CI : "2. Trigger DoD validation"
CI -> CI : "3. Validar estructura, PlantUML, links, length, ADRs"

alt DoD Validation Fails
    CI --> Author : "4a. Notificar fallos de DoD"
    Author -> Author : "5a. Corregir y force push"
    Git -> CI : "6a. Re-trigger validation"
else DoD Validation Passes
    CI --> Git : "4b. DoD validation passing"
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

### 5.2. Roles en la Aprobación

| Rol | Responsabilidades | Cantidad Mínima | SLA |
|-----|-------------------|-----------------|-----|
| **Author** | Crear documento, address feedback | 1 | 24h para address feedback |
| **Reviewer 1** | Review técnico (formato, contenido) | 1 | 24h para review |
| **Reviewer 2** | Review de dominio (precisión técnica) | 1 | 24h para review |
| **Chief Architect** | Final approval para documentos críticos | 1 | 12h para approval |

### 5.3. SLA de Aprobación

| Tipo de Documento | SLA de Review | Escalación |
|-------------------|---------------|------------|
| **Standards transversales** | 48 horas | Chief Architect |
| **Architecture documents** | 48 horas | Tech Lead |
| **Strategic documents** | 72 horas | CTO |
| **Registry documents** | 24 horas | Product Owner |
| **Operational documents** | 48 horas | SRE Lead |
| **Quality documents** | 48 horas | QA Lead |
| **Category README** | 48 horas | Chief Architect |

---

## 6. Métricas de Calidad Documental

### 6.1. Métricas de Estructura

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Header completeness** | 100% | Automated check | Cada PR |
| **TOC validity** | 100% | Automated check | Cada PR |
| **Required sections** | 100% | Automated check | Cada PR |
| **PlantUML diagrams** | Mínimo según tipo | Manual count | Cada PR |
| **ADRs count** | Mínimo 7 | Automated count | Cada PR |
| **Document length** | Según tipo | Automated count | Cada PR |

### 6.2. Métricas de Contenido

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Cross-references valid** | 100% | Automated check | Cada PR |
| **Examples provided** | Mínimo 5 | Manual count | Cada PR |
| **Tables well-formed** | 100% | Manual check | Cada PR |
| **Code blocks with language** | 100% | Automated check | Cada PR |
| **Emojis consistent** | 100% | Manual check | Cada PR |

### 6.3. Métricas de Calidad

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Typos and grammar errors** | 0 | Manual + Automated | Cada PR |
| **Technical terms in English** | 100% | Manual check | Cada PR |
| **Motor names with kanji** | 100% | Manual check | Cada PR |
| **Approval count** | 2+ | GitHub API | Cada PR |
| **Time to approval** | < 48h | GitHub API | Mensual |

### 6.4. Dashboard de Métricas

```typescript
// documentation-quality-dashboard.ts
interface DocumentationQualityMetrics {
  structure: {
    headerCompleteness: number; // %
    tocValidity: number; // %
    requiredSections: number; // %
    plantUmlDiagrams: number; // count
    adrsCount: number; // count
    documentLength: number; // lines
  };
  content: {
    crossReferencesValid: number; // %
    examplesProvided: number; // count
    tablesWellFormed: number; // %
    codeBlocksWithLanguage: number; // %
    emojisConsistent: number; // %
  };
  quality: {
    typosAndGrammarErrors: number; // count
    technicalTermsInEnglish: number; // %
    motorNamesWithKanji: number; // %
    approvalCount: number; // count
    timeToApproval: number; // hours
  };
  lastUpdated: Date;
}

// Example metrics for a document
const metrics: DocumentationQualityMetrics = {
  structure: {
    headerCompleteness: 100,
    tocValidity: 100,
    requiredSections: 100,
    plantUmlDiagrams: 5,
    adrsCount: 7,
    documentLength: 850
  },
  content: {
    crossReferencesValid: 100,
    examplesProvided: 8,
    tablesWellFormed: 100,
    codeBlocksWithLanguage: 100,
    emojisConsistent: 100
  },
  quality: {
    typosAndGrammarErrors: 0,
    technicalTermsInEnglish: 100,
    motorNamesWithKanji: 100,
    approvalCount: 3,
    timeToApproval: 36
  },
  lastUpdated: new Date()
};

console.log('Documentation Quality Metrics:', metrics);
```

---

## 7. Gobernanza y Responsabilidades

### 7.1. Matriz de Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Author** | Crear documento, cumplir DoD, address feedback | Por documento |
| **Reviewers** | Validar DoD, dar feedback constructivo | Por review |
| **Chief Architect** | Final approval, escalación | Por documento crítico |
| **Technical Writers** | Mantenimiento de templates, validación de estilo | Mensual |
| **QA Leads** | Validación de DoD en CI/CD | Por release |
| **Product Owners** | Aprobación de documentos de producto | Por documento |

### 7.2. Proceso de Excepción

**Cuando un documento no puede cumplir el DoD completo:**

1. **Author identifica excepción**: Documenta qué criterios no puede cumplir y por qué
2. **Solicitud formal**: Crea ticket en Jira con justificación
3. **Review de excepción**: Chief Architect + stakeholders relevantes evalúan
4. **Aprobación condicional**: Si se aprueba, se documenta la excepción y plan de mitigación
5. **Seguimiento**: Excepción se revisa en próximo ciclo de actualización

**Ejemplo de excepción válida:**

```markdown
## Excepción DoD: Document Length

**Documento**: `SYNC_Engine_Architecture.md` (Deprecado)
**Criterio no cumplido**: Longitud objetivo (800-1200 líneas)
**Longitud actual**: 350 líneas
**Justificación**: Documento de deprecación, no requiere detalle completo
**Plan de mitigación**: Referencia a KIDŌ para detalles técnicos
**Aprobado por**: Chief Architect (2026-12-10)
**Revisión**: 2027-06-01 (cuando SYNC sea eliminado)
```

---

## 8. Automatización en CI/CD

### 8.1. Pipeline de Validación DoD

```yaml
# .github/workflows/documentation-dod.yml
name: Documentation DoD Validation

on:
  pull_request:
    paths:
      - '**/*.md'

jobs:
  structure-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Validate header metadata
        run: |
          python scripts/validate_header.py ${{ github.event.pull_request.number }}
      
      - name: Validate table of contents
        run: |
          python scripts/validate_toc.py ${{ github.event.pull_request.number }}
      
      - name: Validate required sections
        run: |
          python scripts/validate_sections.py ${{ github.event.pull_request.number }}
  
  plantuml-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Validate PlantUML diagrams
        run: |
          for file in $(find . -name '*.md'); do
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
  
  length-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check document length
        run: |
          for file in $(find . -name '*.md'); do
            lines=$(wc -l < "$file")
            if [ $lines -lt 400 ]; then
              echo "❌ $file has $lines lines (minimum 400)"
              exit 1
            fi
          done
  
  adr-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Count ADRs
        run: |
          for file in $(find . -name '*.md'); do
            adr_count=$(grep -c "###.*ADR-" "$file" || true)
            if [ $adr_count -lt 7 ]; then
              echo "⚠️ $file has $adr_count ADRs (recommended 7+)"
            fi
          done
  
  approval-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check approvals
        uses: actions/github-script@v6
        with:
          script: |
            const reviews = await github.rest.pulls.listReviews({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: context.payload.pull_request.number
            });
            const approvals = reviews.data.filter(r => r.state === 'APPROVED');
            if (approvals.length < 2) {
              core.setFailed(`Need 2 approvals, got ${approvals.length}`);
            }
```

### 8.2. Scripts de Validación

**validate_header.py:**

```python
#!/usr/bin/env python3
import sys
import re

def validate_header(file_path):
    with open(file_path, 'r') as f:
        content = f.read()
    
    required_fields = [
        r'\*\*Proyecto:\*\* HAYATE',
        r'\*\*Categoría:\*\*',
        r'\*\*Autor:\*\*',
        r'\*\*Versión:\*\*',
        r'\*\*Fecha:\*\*',
        r'\*\*Estado:\*\*',
        r'\*\*Clasificación:\*\*',
        r'\*\*Auditoría:\*\*'
    ]
    
    missing_fields = []
    for field in required_fields:
        if not re.search(field, content):
            missing_fields.append(field)
    
    if missing_fields:
        print(f"❌ Header validation failed for {file_path}")
        print(f"Missing fields: {missing_fields}")
        return False
    
    print(f"✅ Header validation passed for {file_path}")
    return True

if __name__ == '__main__':
    file_path = sys.argv[1]
    if not validate_header(file_path):
        sys.exit(1)
```

**validate_toc.py:**

```python
#!/usr/bin/env python3
import sys
import re

def validate_toc(file_path):
    with open(file_path, 'r') as f:
        content = f.read()
    
    # Check if TOC exists
    if '## 📋 Tabla de Contenidos' not in content:
        print(f"❌ TOC not found in {file_path}")
        return False
    
    # Extract TOC links
    toc_links = re.findall(r'\[.*?\]\(#.*?\)', content)
    
    # Validate each link
    for link in toc_links:
        anchor = re.search(r'\(#(.*?)\)', link).group(1)
        if anchor not in content:
            print(f"❌ Broken TOC link: {link} in {file_path}")
            return False
    
    print(f"✅ TOC validation passed for {file_path}")
    return True

if __name__ == '__main__':
    file_path = sys.argv[1]
    if not validate_toc(file_path):
        sys.exit(1)
```

---

## 9. Excepciones y Escalamiento

### 9.1. Criterios de Excepción

**Se puede solicitar excepción cuando:**

1. **Documento legacy**: Documentos deprecados o históricos (ej: SYNC)
2. **Documento especial**: Tipos no cubiertos por templates estándar
3. **Urgencia crítica**: Documentación de incidentes o hotfixes
4. **Limitación técnica**: Restricciones de herramientas o plataformas
5. **Decisión estratégica**: Excepción aprobada por Chief Architect

### 9.2. Proceso de Escalamiento

```plantuml
@startuml Exception_Escalation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Excepción y Escalamiento — HAYATE (疾風)

start

:Author identifica\nincumplimiento de DoD;

:Author documenta\njustificación y plan de mitigación;

:Author crea ticket\nde excepción en Jira;

if (¿Excepción válida\nsegún criterios?) then (Sí)
    :Chief Architect revisa\nsolicitud;
    
    if (¿Aprobada?) then (Sí)
        :Excepción documentada\nen documento;
        :Plan de mitigación\nactivado;
        :Revisión programada\n(fecha límite);
        stop
    else (No)
        :Author debe cumplir\nDoD completo;
        stop
    endif
else (No)
    :Author debe cumplir\nDoD completo;
    stop
endif

@enduml
```

### 9.3. Registro de Excepciones

**Template de excepción:**

```markdown
## Excepción DoD: [Criterio no cumplido]

**Documento**: [Nombre del documento]
**Criterio no cumplido**: [Descripción del criterio]
**Valor actual**: [Estado actual]
**Valor requerido**: [Estado esperado]
**Justificación**: [Razón de la excepción]
**Plan de mitigación**: [Cómo se compensará]
**Aprobado por**: [Nombre y rol]
**Fecha de aprobación**: [YYYY-MM-DD]
**Fecha de revisión**: [YYYY-MM-DD]
**Estado**: [Activa/Resuelta/Vencida]
```

---

## 10. ADRs de Definition of Done

### 10.1. ADR-DoD-001: Criterios Objetivos y Medibles

- **Estado**: Aceptado
- **Contexto**: Criterios subjetivos ("se ve bien") generan inconsistencia y disputas.
- **Decisión**: Implementar criterios objetivos y medibles (checklists con pass/fail).
- **Consecuencias**:
  - ✅ Consistencia en calidad documental
  - ✅ Reducción de disputas en reviews
  - ✅ Automatización posible
  - ⚠️ Requiere definición cuidadosa de criterios
  - ⚠️ Posible rigidez inicial
  - ⚠️ Necesita mantenimiento de checklists

### 10.2. ADR-DoD-002: DoD Diferenciado por Tipo de Documento

- **Estado**: Aceptado
- **Contexto**: No todos los documentos tienen los mismos requisitos (un README no necesita 7 ADRs).
- **Decisión**: Definir DoD específico para cada tipo de documento (Architecture, Strategic, Standards, Registry, Operational, Quality, README).
- **Consecuencias**:
  - ✅ Criterios apropiados para cada tipo
  - ✅ Flexibilidad sin sacrificar calidad
  - ✅ Claridad de expectativas
  - ⚠️ Complejidad de mantenimiento de múltiples DoDs
  - ⚠️ Requiere clasificación correcta de documentos
  - ⚠️ Posible confusión en documentos híbridos

### 10.3. ADR-DoD-003: Validación Automatizada en CI/CD

- **Estado**: Aceptado
- **Contexto**: Validación manual de DoD es lenta y propensa a errores.
- **Decisión**: Implementar validación automatizada en CI/CD para criterios medibles (header, TOC, PlantUML, links, length, ADRs, approvals).
- **Consecuencias**:
  - ✅ Validación rápida y consistente
  - ✅ Detección temprana de problemas
  - ✅ Reducción de carga en reviewers
  - ⚠️ Complejidad de implementación de scripts
  - ⚠️ Posibles falsos positivos
  - ⚠️ Requiere mantenimiento de scripts

### 10.4. ADR-DoD-004: Aprobación de 2+ Reviewers

- **Estado**: Aceptado
- **Contexto**: Un solo reviewer puede pasar por alto issues o tener sesgos.
- **Decisión**: Requerir mínimo 2 approvals antes de merge, con al menos un reviewer senior.
- **Consecuencias**:
  - ✅ Mayor calidad de documentos
  - ✅ Knowledge sharing entre equipo
  - ✅ Reducción de bus factor
  - ⚠️ Puede delayar merges si reviewers no están disponibles
  - ⚠️ Requiere proceso de escalación para urgencias
  - ⚠️ Necesita rotation de reviewers

### 10.5. ADR-DoD-005: Excepciones Formales con Plan de Mitigación

- **Estado**: Aceptado
- **Contexto**: Algunos documentos no pueden cumplir DoD completo por razones válidas.
- **Decisión**: Implementar proceso formal de excepciones con justificación, mitigación y revisión programada.
- **Consecuencias**:
  - ✅ Flexibilidad para casos especiales
  - ✅ Trazabilidad de excepciones
  - ✅ Prevención de abusos
  - ⚠️ Requiere governance de excepciones
  - ⚠️ Posible acumulación de deuda técnica
  - ⚠️ Necesita seguimiento de revisiones

### 10.6. ADR-DoD-006: Métricas de Calidad Documental

- **Estado**: Aceptado
- **Contexto**: Sin métricas, no se puede mejorar la calidad documental.
- **Decisión**: Implementar métricas de estructura, contenido y calidad con dashboards y reporting.
- **Consecuencias**:
  - ✅ Visibilidad de calidad documental
  - ✅ Identificación de áreas de mejora
  - ✅ Accountability de equipos
  - ⚠️ Requiere recolección y análisis de datos
  - ⚠️ Posible gaming de métricas
  - ⚠️ Necesita balance entre métricas y calidad real

### 10.7. ADR-DoD-007: Review Cadence Trimestral para Documentos Críticos

- **Estado**: Aceptado
- **Contexto**: Documentos críticos (standards, architecture) se desactualizan si no se revisan periódicamente.
- **Decisión**: Implementar review trimestral obligatorio para documentos críticos, con owner asignado.
- **Consecuencias**:
  - ✅ Documentos siempre actualizados
  - ✅ Detección temprana de obsolescencia
  - ✅ Accountability de owners
  - ⚠️ Requiere tiempo de owners
  - ⚠️ Posible fatiga de reviews
  - ⚠️ Necesita priorización de documentos críticos

---

## 11. Referencias Cruzadas

### 11.1. Documentos Relacionados en G_Gobierno_Documental

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **01_Documentation_Standards** | `00_Global/G_Gobierno_Documental/01_Documentation_Standards.md` | Estándares de documentación |
| **02_Naming_Conventions** | `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| **03_Motor_Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Registro de motores |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Registro de UCs |
| **06_Master_Traceability_Matrix** | `00_Global/G_Gobierno_Documental/06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |

### 11.2. Documentos en Otras Categorías

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Coding_Standards** | `00_Global/E_Calidad_Diseño/Coding_Standards.md` | DoD de código |
| **Testing_Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | DoD de testing |
| **API_Design_Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | DoD de APIs |

### 11.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Definition of Done** | Scrum Alliance | https://www.scrumalliance.org/ | Agile DoD |
| **Documentation as Code** | Various | https://docs-as-code.github.io/ | DocOps |
| **Markdown Guide** | Matt Cone | https://www.markdownguide.org/ | Markdown syntax |
| **PlantUML** | PlantUML | https://plantuml.com/ | Diagrams |
| **Semantic Versioning** | SemVer | https://semver.org/ | Versioning |

### 11.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Markdown Linting** | markdownlint, Vale | Style checking |
| **PlantUML Validation** | PlantUML CLI | Diagram validation |
| **Link Checking** | markdown-link-check | Broken link detection |
| **CI/CD** | GitHub Actions, GitLab CI | Automated validation |
| **Documentation Platform** | GitBook, Confluence | Publishing |
| **Version Control** | Git, GitHub | Versioning |
| **Code Review** | GitHub PRs, GitLab MRs | Approval workflow |
| **Metrics Dashboard** | Grafana, Metabase | Quality metrics |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Documentation Definition of Done con 10 principios, DoD por tipo de documento (7 tipos), checklists de validación, proceso de aprobación, métricas de calidad, gobernanza, automatización CI/CD, excepciones y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** DoD Checklist Templates (`00_Global/G_Gobierno_Documental/DoD_Templates/`)
- **Anexo B:** CI/CD Validation Scripts (`00_Global/G_Gobierno_Documental/CI_CD_Scripts/`)
- **Anexo C:** Exception Request Template (`00_Global/G_Gobierno_Documental/Exception_Template.md`)
- **Anexo D:** Documentation Quality Dashboard (`00_Global/G_Gobierno_Documental/Quality_Dashboard.md`)
- **Anexo E:** Reviewer Guidelines (`00_Global/G_Gobierno_Documental/Reviewer_Guidelines.md`)
- **Anexo F:** Documentation as Code Guide (`https://docs-as-code.github.io/`)
- **Anexo G:** Scrum Alliance Definition of Done (`https://www.scrumalliance.org/`)
- **Anexo H:** Markdown Guide (`https://www.markdownguide.org/`)
- **Anexo I:** PlantUML Documentation (`https://plantuml.com/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Calidad documental como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene la Definition of Done para documentación. Acceso obligatorio para todos los colaboradores.</i>
</div>