# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, Data Architects, QA Leads, Legal Counsel, Compliance Officers y auditores de procesos de gestión de identidad  
> **Estándar de Referencia:** UML 2.5 Activity Diagrams, BPMN 2.0, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (flowchart con subgraphs para swimlanes)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama](#3-principios-de-diseño-del-diagrama)
- [4. Diagrama de Actividad Principal (Flujo de Éxito)](#4-diagrama-de-actividad-principal-flujo-de-éxito)
- [5. Diagramas de Flujos Alternativos](#5-diagramas-de-flujos-alternativos)
- [6. Diagramas de Flujos de Excepción](#6-diagramas-de-flujos-de-excepción)
- [7. Descripción Detallada de Nodos](#7-descripción-detallada-de-nodos)
- [8. Matriz de Actividades vs. Requisitos](#8-matriz-de-actividades-vs-requisitos)
- [9. Consideraciones de Concurrencia y Sincronización](#9-consideraciones-de-concurrencia-y-sincronización)
- [10. Consideraciones de Performance](#10-consideraciones-de-performance)
- [11. Consideraciones Regulatorias, de Compliance y Éticas](#11-consideraciones-regulatorias-de-compliance-y-éticas)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-09: Gestionar Nombres y Alias** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la gestión de nombres y alias de equinos, con énfasis en las particularidades únicas de este UC:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC09 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica (validaciones paralelas, notificaciones)
5. **Servir como contrato** entre negocio, desarrollo, legal y compliance
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
11. **Documentar compliance ético** (GDPR Art. 5 y 16)
12. **Modelar integración bidireccional** con Stud Books
13. **Modelar fallbacks graceful** (síncrono cuando API responde, asíncrono cuando no)
14. **Modelar auditoría inmutable** con KIZUSHI

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Operación principal** | Crear ID | Crear NN | Actualizar + Migrar | CRUD completo | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | Upload + Validate + Encrypt + Associate | **Gestionar Nombres y Alias** |
| **Volumen** | 1 | 1 | 1 | 1 | 1 | 1 | Miles/millones | Miles de fotos | **1-5 cambios por equino** |
| **Validación externa** | No | No | Sí (UMA-05) | No | No | Sí (Stud Book) | Sí (SENASA, Stud Books) | Sí (CDN, S3, UMA-15/16) | **Sí (Stud Book API)** |
| **Fallback asíncrono** | No | No | No | No | No | No | Sí | Sí | **Sí (Stud Book)** |
| **MFA obligatorio** | No | No | No | No | No | No | No | No | **Sí (cambios oficiales)** |
| **Justificación obligatoria** | No | No | No | No | No | No | No | No | **Sí (mín. 50 caracteres)** |
| **Lista negra de palabras** | No | No | No | No | No | No | No | No | **Sí (WAHO)** |
| **Validación de unicidad** | Sí (DID) | Sí (DID) | Sí (DID) | Sí (UELN) | Sí (ML) | Sí (UELN) | Sí (checksum) | Sí (hash perceptual) | **Sí (nombre en año)** |
| **Historial inmutable** | No | No | Sí | Sí | Sí | Sí | Sí | Sí | **Sí (KIZUSHI)** |
| **Estados de máquina** | 3 | 3 | 5 | 6 | 12 | 8 | 7 | 4 | **3 (Pendiente, Aprobado, Rechazado)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con ~30 nodos de actividad (~45 pasos)
- ✅ **4 diagramas de flujos alternativos** (registro alias, consulta historial, desactivación, establecimiento principal)
- ✅ **6 diagramas de flujos de excepción** (validación fallida, timeout Stud Book, KIZUSHI no disponible, MFA fallido, justificación insuficiente, lista negra)
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos

### 1.5. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-09) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | **Integración bidireccional**: validación de equinos, Stud Books |
| `04_Initial_Domain_Model.md` (UMA-09) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-09) | **Complementa**: estados de nombre |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5 y 16) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC09 |
|----------|----------|-------------|
| **Initial Node** | Círculo negro con borde | Punto de inicio del flujo |
| **Final Node** | Círculo negro con círculo alrededor | Punto de fin exitoso |
| **Flow Final Node** | Círculo con X | Fin de flujo alternativo/excepción |
| **Action** | Rectángulo redondeado | Actividad atómica |
| **Decision/Merge** | Rombo | Gateway con condiciones mutuamente excluyentes |
| **Fork/Join** | Barra gruesa horizontal/vertical | Concurrencia y sincronización |
| **Swimlane** | Partición vertical/horizontal | Responsabilidad por actor/rol/sistema |
| **Object Flow** | Línea con objeto | Paso de datos entre acciones |
| **Interruptible Region** | Rectángulo con borde punteado | Región cancelable |
| **Expansion Region** | Rectángulo con borde punteado | Iteración sobre colección |

### 2.2. Representación en Mermaid

Dado que Mermaid no tiene un tipo de diagrama `activityDiagram` nativo con swimlanes tradicionales, utilizamos `flowchart TB` con `subgraph` para simular carriles por actor/sistema:

| Elemento UML | Sintaxis Mermaid | Forma Visual |
|--------------|------------------|--------------|
| **Initial Node** | `start` | Círculo negro |
| **Final Node** | `stop` | Círculo con borde |
| **Flow Final Node** | `stop` dentro de excepción | Círculo con X |
| **Action** | `:acción;` o `id["acción"]` | Rectángulo redondeado |
| **Decision** | `if {condición} then ... else ... endif` | Rombo |
| **Fork/Join** | `par ... end` | Barras paralelas |
| **Swimlane** | `subgraph Actor { ... }` | Partición con título |
| **Object Flow** | `A -->\|"objeto"\| B` | Línea con etiqueta |
| **Note** | `note right of X` | Nota lateral |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **AD1** | **Single Entry, Single Exit** | Cada actividad tiene un punto de entrada y uno de salida |
| **AD2** | **No Dead Ends** | Todos los caminos llevan a un nodo final o de excepción |
| **AD3** | **Explicit Conditions** | Todas las decisiones tienen condiciones documentadas |
| **AD4** | **Named Activities** | Cada acción tiene un nombre claro y accionable |
| **AD5** | **Swimlane Clarity** | Cada swimlane representa un actor/rol/sistema claro |
| **AD6** | **Concurrency Explicit** | Forks/joins explícitos donde hay paralelismo |
| **AD7** | **Exception Handling** | Excepciones modeladas, no ignoradas |
| **AD8** | **Performance Annotations** | Tiempos estimados en actividades críticas |
| **AD9** | **Regulatory Compliance** | Validaciones regulatorias explícitas |
| **AD10** | **Ethics Compliance** | Protección de datos y consentimiento |
| **AD11** | **Identity-Aware** | Procesos de identidad modelados explícitamente |
| **AD12** | **Validation-Aware** | Validaciones multi-nivel (local, externa, histórica) |
| **AD13** | **Async-Processing-Aware** | Fallback asíncrono con jobs de reintento |
| **AD14** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **AD15** | **MFA-Aware** | Autenticación fuerte para cambios críticos |
| **AD16** | **Justification-Aware** | Justificación obligatoria para cambios oficiales |
| **AD17** | **Blacklist-Aware** | Lista negra de palabras prohibidas |
| **AD18** | **Graceful Fallback** | Fallbacks graceful modelados |
| **AD19** | **Bidirectional Integration** | Integración con Stud Books |
| **AD20** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Validar nombre`, `Solicitar cambio` |
| **Decisión** | Pregunta con ¿? | `¿Nombre válido?`, `¿API disponible?` |
| **Swimlane Actor** | Nombre del rol | `Propietario`, `Coordinador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `KIZUSHI` |
| **Objeto** | Sustantivo con tipo | `Nombre : Entity`, `Justificacion : ValueObject` |
| **Excepción** | Nombre del error | `NOMBRE_INVALIDO`, `API_TIMEOUT` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Propietario, Coordinador |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO |
| **🟣 Morado** | Sistemas externos | Stud Book API |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | Jobs de reintento, notificaciones |
| **🟤 Marrón** | Identity Data | Nombres, alias, historial |
| **🔷 Cian** | Storage/Audit | KIZUSHI, BD |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <200ms] [p50: 100ms] [p95: 180ms] [p99: 200ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada actividad regulatoria/ética incluye:

```
[REG: WAHO/ISO/SENASA] [ETH: GDPR Art. X] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: WAHO Naming Rules] [ETH: GDPR Art. 16] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Actor Primario: Propietario / Coordinador"]
        A1["Iniciar proceso de\nsolicitud de cambio\nde nombre oficial"]
        A2["Seleccionar equino\ny tipo de cambio"]
        A3["Ingresar nuevo nombre\ny justificacion\n(min 50 caracteres)"]
        A4["Confirmar solicitud\ncon MFA"]
        A20["Recibir confirmacion\nde solicitud"]
    end

    subgraph SHUGO["SHUGO IAM (Autenticacion)"]
        A5["Validar autenticacion\n(OAuth 2.0 + MFA)"]
    end

    subgraph UMA["UMA Engine (Orquestador)"]
        A6["Validar permisos\n(uma:nombre:update)"]
        A7["Validar formato del nombre\n(longitud 2-50, caracteres)"]
        A8["Validar contra lista negra\n(WAHO + ofensivas)"]
        A9["Validar prefijo de criadero\n(si aplica)"]
        A10["Validar justificacion\n(min 50 caracteres)"]
        A11["Crear solicitud de cambio\n(estado: Pendiente)"]
        A12["Emitir evento\nSolicitudCambioNombre"]
        A13["Retornar HTTP 202 Accepted\ncon solicitud_id"]
        A14["Incrementar metricas"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit Inmutable)"]
        A15["Registrar solicitud en\naudit trail con PQC + LTV"]
    end

    subgraph StudBook["API de Stud Book (Externo)"]
        A16["Verificar disponibilidad\ndel nombre en ano de nacimiento"]
    end

    subgraph Jobs["Job Services (Async)"]
        A17["Programar job de\nsincronizacion con Stud Book"]
        A18["Ejecutar job de\nsincronizacion"]
        A19["Actualizar estado de solicitud\n(Aprobado/Rechazado)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4

    A4 --> A5
    A5 --> A6

    A6 --> A7
    A7 --> A8
    A8 --> A9
    A9 --> A10

    A10 --> A11
    A11 --> A15
    A15 --> A12
    A12 --> A16
    A16 --> A17
    A17 --> A13
    A13 --> A20
    A20 --> stop(("Fin"))

    A18 -. "Job asincrono" .-> A19
    A19 -. "Actualiza estado" .-> A15

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff
    classDef jobNode fill:#f1c40f,stroke:#f39c12,stroke-width:2px,color:#000

    class A1,A2,A3,A4,A20 actorNode
    class A5,A6,A7,A8,A9,A10,A11,A12,A13,A14 systemNode
    class A15 auditNode
    class A16 externalNode
    class A17,A18,A19 jobNode
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-09 (solicitud de cambio de nombre oficial) consta de **~20 pasos** distribuidos en **6 swimlanes** (Actor, SHUGO, UMA Engine, KIZUSHI, Stud Book API, Job Services) con **1 fork asíncrono** para la sincronización con Stud Book.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~20 |
| **Total de decisiones** | 5 (validaciones) |
| **Total de forks asíncronos** | 1 (sincronización Stud Book) |
| **Swimlanes** | 6 |
| **Tiempo total estimado (p50)** | ~1500ms |
| **Tiempo total estimado (p95)** | ~2500ms |
| **Tiempo total estimado (p99)** | ~3000ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Actor (Propietario/Coordinador)** | 5 | 25% |
| **SHUGO IAM** | 1 | 5% |
| **UMA Engine** | 9 | 45% |
| **KIZUSHI** | 1 | 5% |
| **API de Stud Book** | 1 | 5% |
| **Job Services** | 3 | 15% |

### 4.3. Detalles Paso a Paso

| Paso | Actor | Sistema | Descripción | SLA |
|------|-------|---------|-------------|-----|
| 1 | Propietario | — | Inicia proceso de solicitud | — |
| 2 | Propietario | — | Selecciona equino y tipo de cambio | — |
| 3 | Propietario | — | Ingresa nuevo nombre y justificación | — |
| 4 | Propietario | — | Confirma con MFA | — |
| 5 | — | SHUGO | Valida autenticación OAuth 2.0 + MFA | < 50ms |
| 6 | — | UMA | Valida permisos RBAC | < 50ms |
| 7 | — | UMA | Valida formato (longitud, caracteres) | < 100ms |
| 8 | — | UMA | Valida contra lista negra | < 50ms |
| 9 | — | UMA | Valida prefijo de criadero | < 50ms |
| 10 | — | UMA | Valida justificación (mín 50 chars) | < 50ms |
| 11 | — | UMA | Crea solicitud en estado Pendiente | < 80ms |
| 12 | — | UMA | Emite evento SolicitudCambioNombre | < 20ms |
| 13 | — | UMA | Retorna HTTP 202 Accepted | < 50ms |
| 14 | — | UMA | Incrementa métricas | < 10ms |
| 15 | — | KIZUSHI | Registra en audit trail con PQC + LTV | < 500ms |
| 16 | — | Stud Book | Verifica disponibilidad del nombre | < 2000ms |
| 17 | — | Jobs | Programa job de sincronización | < 100ms |
| 18 | — | Jobs | Ejecuta job de sincronización (async) | Variable |
| 19 | — | Jobs | Actualiza estado de solicitud | < 200ms |
| 20 | Propietario | — | Recibe confirmación | — |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Registro de Alias Interno

**Condición de activación:** El Coordinador registra un alias interno (no oficial) para un equino.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Coordinador de Santuario"]
        A1["Seleccionar equino\ny solicitar Agregar Alias"]
        A2["Ingresar nuevo alias"]
        A3["Confirmar registro"]
        A10["Recibir confirmacion\nde alias registrado"]
    end

    subgraph UMA["UMA Engine"]
        A4["Validar formato del alias\n(longitud 2-50, caracteres)"]
        A5["Validar contra lista negra"]
        A6["Validar unicidad en tenant"]
        A7["Validar limite de 5 alias activos"]
        A8["Registrar alias como activo"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit)"]
        A9["Registrar en audit trail\ncon PQC + LTV"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> A8
    A8 --> A9
    A9 --> A10
    A10 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A10 actorNode
    class A4,A5,A6,A7,A8 systemNode
    class A9 auditNode
```

**Resultado:** Alias interno registrado sin intervención de Stud Book externo.

**Diferencias con flujo principal:**
- No requiere MFA (es operación interna)
- No requiere justificación
- No requiere validación externa con Stud Book
- No requiere sincronización asíncrona
- Validación de unicidad es local (dentro del tenant)

**Tiempo estimado:** ~500ms (p95)

---

### 5.2. Alternativa 2: Consulta de Historial de Nombres

**Condición de activación:** Usuario (Propietario o Coordinador) consulta el historial completo de nombres.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Usuario (Propietario/Coordinador)"]
        A1["Seleccionar equino"]
        A2["Solicitar Ver Historial\nde Nombres"]
        A5["Visualizar historial\ncompleto con timeline"]
    end

    subgraph UMA["UMA Engine"]
        A3["Validar permisos de lectura\n(uma:nombre:read)"]
        A4["Recuperar historial desde BD\n(ordenado cronologicamente)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff

    class A1,A2,A5 actorNode
    class A3,A4 systemNode
```

**Resultado:** Historial completo mostrado con:
- Nombre actual (marcado como "Actual")
- Todos los nombres/alias anteriores
- Fechas de inicio y fin de cada nombre
- DID del actor que realizó cada cambio
- LTV Archive Reference para cada cambio

**Tiempo estimado:** ~300ms (p95)

---

### 5.3. Alternativa 3: Desactivación de Alias

**Condición de activación:** Coordinador desactiva un alias interno que ya no se utiliza.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Coordinador de Santuario"]
        A1["Seleccionar alias activo"]
        A2["Solicitar Desactivar"]
        A3["Confirmar desactivacion"]
        A7["Recibir confirmacion\nde alias desactivado"]
    end

    subgraph UMA["UMA Engine"]
        A4["Validar permisos\n(uma:alias:deactivate)"]
        A5["Marcar alias como inactivo\ncon fecha de fin"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit)"]
        A6["Registrar desactivacion\nen audit trail"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A7 actorNode
    class A4,A5 systemNode
    class A6 auditNode
```

**Resultado:** Alias marcado como inactivo, preservado en historial para trazabilidad.

**Tiempo estimado:** ~400ms (p95)

---

### 5.4. Alternativa 4: Establecer Nombre Principal

**Condición de activación:** Usuario designa uno de los nombres/alias como "nombre principal" visible.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Usuario (Propietario/Coordinador)"]
        A1["Seleccionar nombre/alias"]
        A2["Solicitar Establecer\ncomo Principal"]
        A3["Confirmar cambio"]
        A7["Recibir confirmacion\nde nombre principal actualizado"]
    end

    subgraph UMA["UMA Engine"]
        A4["Validar permisos\n(uma:nombre:setPrincipal)"]
        A5["Validar que nombre sea elegible"]
        A6["Actualizar flag es_principal\n(actualizar otros a false)"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit)"]
        A8["Registrar cambio en\naudit trail con PQC + LTV"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A8
    A8 --> A7
    A7 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A7 actorNode
    class A4,A5,A6 systemNode
    class A8 auditNode
```

**Resultado:** Nombre principal actualizado, cambio registrado en audit trail inmutable.

**Tiempo estimado:** ~600ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Validación de Nombre Fallida

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Propietario"]
        A1["Ingresar nuevo nombre"]
        A5["Recibir mensaje de error\ncon regla violada"]
        A6["Corregir nombre\ne intentar nuevamente"]
    end

    subgraph UMA["UMA Engine"]
        A2["Validar formato del nombre"]
        A3{"¿Nombre valido?"}
        A4["Retornar error especifico\n(NOMBRE_INVALIDO)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2
    A3 -->|Sí| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A4 systemNode
    class A3 decisionNode
```

**Resultado:** Usuario recibe mensaje de error específico y puede corregir.

**Errores posibles:**
- `LONGITUD_INVALIDA`: Nombre fuera de rango 2-50 caracteres
- `CARACTERES_INVALIDOS`: Contiene caracteres no permitidos
- `NUMEROS_PUROS`: Consiste solo en números
- `PALABRA_PROHIBIDA`: Contiene palabra de lista negra
- `PALABRA_OFENSIVA`: Contiene palabra ofensiva
- `PREFIJO_CRIADERO_INVALIDO`: No cumple prefijo requerido

---

### 6.2. Excepción 2: Timeout de API de Stud Book

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph UMA["UMA Engine"]
        A1["Intentar verificar\ndisponibilidad en Stud Book"]
        A2{"¿API responde\nen < 2000ms?"}
        A3["Marcar solicitud como\nPendiente de Validacion Externa"]
        A4["Programar job de reintento\ncon exponential backoff"]
    end

    subgraph Jobs["Job Services"]
        A5["Ejecutar job de reintento\n(1er intento: 1 min)"]
        A6{"¿API responde?"}
        A7["Ejecutar job de reintento\n(2do intento: 5 min)"]
        A8["Ejecutar job de reintento\n(3er intento: 15 min)"]
        A9["Marcar como fallido\ny alertar a SRE"]
    end

    subgraph StudBook["API de Stud Book"]
        A10["Timeout o error"]
    end

    start --> A1
    A1 --> A2
    A2 -->|Sí| stop(("Continuar\ncon flujo normal"))
    A2 -->|No| A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 -->|Sí| stop(("Sincronizacion\nexitosa"))
    A6 -->|No| A7
    A7 --> A6
    A6 -->|No| A8
    A8 --> A6
    A6 -->|No| A9
    A9 --> stop(("Intervencion\nmanual requerida"))

    A1 -. "Timeout" .-> A10

    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef jobNode fill:#f1c40f,stroke:#f39c12,stroke-width:2px,color:#000
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A4 systemNode
    class A5,A6,A7,A8,A9 jobNode
    class A10 externalNode
```

**Resultado:** Solicitud marcada como "Pendiente" con reintentos automáticos.

**Estrategia de Reintento:**
| Intento | Delay | Total acumulado |
|---------|-------|-----------------|
| 1 | 1 minuto | 1 minuto |
| 2 | 5 minutos | 6 minutos |
| 3 | 15 minutos | 21 minutos |
| 4 | 1 hora | 1h 21min |
| 5 | 6 horas | 7h 21min |
| 6+ | 24 horas | 31h 21min |

**Tiempo total estimado (p95):** ~2500ms (timeout + fallback)

---

### 6.3. Excepción 3: KIZUSHI no Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph UMA["UMA Engine"]
        A1["Intentar registrar cambio\nen KIZUSHI"]
        A2{"¿KIZUSHI disponible?"}
        A3["Bufferizar evento\nlocalmente"]
        A4["Reintentar con\nexponential backoff"]
        A5{"¿Todos los reintentos\nfallan?"}
        A6["Enviar a Dead Letter Queue"]
        A7["Alertar a SRE team\nvia PagerDuty"]
    end

    subgraph KIZUSHI["KIZUSHI"]
        A8["Timeout o error"]
    end

    start --> A1
    A1 --> A2
    A2 -->|Sí| stop(("Registro\nexitoso"))
    A2 -->|No| A3
    A3 --> A4
    A4 --> A5
    A5 -->|No| stop(("Reintento\nexitoso"))
    A5 -->|Sí| A6
    A6 --> A7
    A7 --> stop(("Intervencion\nmanual requerida"))

    A1 -. "Timeout" .-> A8

    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A4,A5,A6,A7 systemNode
    class A8 externalNode
```

**Resultado:** Evento bufferizado localmente con reintentos automáticos.

**Estrategia de Reintento:**
- 3 reintentos con backoff exponencial
- Si todos fallan → Dead Letter Queue (DLQ)
- Alerta automática a SRE team

---

### 6.4. Excepción 4: MFA Fallido

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Propietario"]
        A1["Intentar confirmar\nsolicitud con MFA"]
        A2["Ingresar codigo MFA"]
        A6["Recibir mensaje de\nerror de autenticacion"]
        A7["Reintentar o contactar\nsoporte"]
    end

    subgraph SHUGO["SHUGO IAM"]
        A3["Validar codigo MFA"]
        A4{"¿Codigo valido?"}
        A5["Retornar 401 Unauthorized\nAUTHENTICATION_FAILED"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 -->|No| A5
    A5 --> A6
    A6 --> A7
    A7 --> A1
    A4 -->|Sí| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A6,A7 actorNode
    class A3,A4,A5 systemNode
```

**Resultado:** Solicitud rechazada, usuario debe reintentar o contactar soporte.

**Medidas de seguridad adicionales:**
- Bloqueo de cuenta tras 5 intentos fallidos
- Notificación al propietario por email
- Registro en audit trail de intento fallido

---

### 6.5. Excepción 5: Justificación Insuficiente

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Propietario"]
        A1["Ingresar justificacion\nde cambio de nombre"]
        A5["Recibir mensaje de error\n(JUSTIFICACION_INSUFICIENTE)"]
        A6["Completar justificacion\n(min 50 caracteres)"]
    end

    subgraph UMA["UMA Engine"]
        A2["Validar longitud de\njustificacion"]
        A3{"¿Longitud >= 50 caracteres?"}
        A4["Retornar error especifico"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2
    A3 -->|Sí| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A3,A4 systemNode
```

**Resultado:** Usuario recibe mensaje de error y debe completar la justificación.

**Validaciones de justificación:**
- Longitud mínima: 50 caracteres
- Longitud máxima: 1000 caracteres
- No puede estar vacía o solo espacios
- No puede contener solo caracteres especiales

---

### 6.6. Excepción 6: Nombre en Lista Negra

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Propietario"]
        A1["Ingresar nuevo nombre"]
        A5["Recibir mensaje de error\n(PALABRA_PROHIBIDA)"]
        A6["Seleccionar nombre\ndiferente"]
    end

    subgraph UMA["UMA Engine"]
        A2["Consultar lista negra\n(WAHO + ofensivas)"]
        A3{"¿Nombre contiene\npalabra prohibida?"}
        A4["Retornar error con\npalabra específica"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| A4
    A4 --> A5
    A5 --> A6
    A6 --> A1
    A3 -->|No| stop(("Continuar\ncon validaciones"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A3,A4 systemNode
```

**Resultado:** Usuario recibe mensaje específico y debe elegir otro nombre.

**Categorías de lista negra:**
- Palabras reservadas por Stud Books (SOLD, TEST, UNKNOWN)
- Palabras ofensivas o discriminatorias
- Nombres de personas famosas sin autorización
- Marcas registradas
- Términos políticos o religiosos sensibles

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC09 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 6 | Fin de flujos de excepción |
| **Action** | ▭ | ~30 | Actividades atómicas |
| **Decision/Merge** | ◇ | 10+ | Gateways con condiciones |
| **Fork/Join** | ▬ | 1 | Concurrencia (async) |
| **Object Flow** | → con objeto | ~20 | Paso de datos |
| **Note** | 📝 | ~25 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Iniciar proceso de solicitud | Actor | — | RF-001, RF-004 | — |
| **A02** | Seleccionar equino y tipo | Actor | — | RF-001 | — |
| **A03** | Ingresar nombre y justificación | Actor | — | RF-001, RF-014 | — |
| **A04** | Confirmar con MFA | Actor | — | RF-004 | RNF-006 |
| **A05** | Validar autenticación | SHUGO | < 50ms | RF-004 | RNF-006 |
| **A06** | Validar permisos RBAC | UMA | < 50ms | RF-004 | RNF-006 |
| **A07** | Validar formato | UMA | < 100ms | RF-007, RF-008 | RNF-001 |
| **A08** | Validar lista negra | UMA | < 50ms | RF-009 | RNF-005 |
| **A09** | Validar prefijo criadero | UMA | < 50ms | RF-012 | RNF-001 |
| **A10** | Validar justificación | UMA | < 50ms | RF-014 | RNF-001 |
| **A11** | Crear solicitud | UMA | < 80ms | RF-001, RF-004 | RNF-004 |
| **A12** | Emitir evento | UMA | < 20ms | RF-013 | RNF-004 |
| **A13** | Retornar HTTP 202 | UMA | < 50ms | RF-004 | RNF-001 |
| **A14** | Incrementar métricas | UMA | < 10ms | — | RNF-055 |
| **A15** | Registrar en audit trail | KIZUSHI | < 500ms | RF-013 | RNF-065 |
| **A16** | Verificar disponibilidad | Stud Book | < 2000ms | RF-010 | RNF-002 |
| **A17** | Programar job | Jobs | < 100ms | RF-016 | RNF-019 |
| **A18** | Ejecutar job | Jobs | Variable | RF-016 | RNF-019 |
| **A19** | Actualizar estado | Jobs | < 200ms | RF-016 | RNF-004 |
| **A20** | Recibir confirmación | Actor | — | RF-017 | — |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Nombre válido? | Longitud + caracteres + números puros | Sí/No | RF-007, RF-008 |
| **D02** | ¿En lista negra? | Palabras prohibidas | Sí/No | RF-009 |
| **D03** | ¿Prefijo correcto? | Prefijo de criadero | Sí/No | RF-012 |
| **D04** | ¿Justificación válida? | Longitud >= 50 chars | Sí/No | RF-014 |
| **D05** | ¿API Stud Book disponible? | Timeout < 2000ms | Sí/No | RF-010, RF-018 |
| **D06** | ¿Nombre disponible? | Unicidad en año | Sí/No | RF-010 |
| **D07** | ¿MFA válido? | Código correcto | Sí/No | RF-004 |
| **D08** | ¿Alias único en tenant? | Unicidad local | Sí/No | RF-011 |
| **D09** | ¿Límite de alias? | < 5 alias activos | Sí/No | RF-002 |
| **D10** | ¿KIZUSHI disponible? | Timeout < 1000ms | Sí/No | RF-013 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01-A04 (Actor)** | RF-001, RF-004 | 11.1% |
| **A05-A06 (Auth)** | RF-004 | 5.6% |
| **A07-A10 (Validaciones)** | RF-007 a RF-012 | 33.3% |
| **A11-A14 (UMA Engine)** | RF-001, RF-004, RF-013 | 16.7% |
| **A15 (Audit)** | RF-013, RF-014 | 11.1% |
| **A16 (Stud Book)** | RF-010 | 5.6% |
| **A17-A19 (Jobs)** | RF-016, RF-017, RF-018 | 16.7% |
| **A20 (Confirmación)** | RF-017 | 5.6% |
| **Flujos Alternativos** | RF-002, RF-003, RF-005, RF-006 | 22.2% |
| **Flujos de Excepción** | RF-007 a RF-018 | 66.7% |
| **TOTAL** | **18 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001, RNF-002, RNF-003 | 100% |
| **Seguridad** | RNF-004, RNF-005, RNF-006 | 100% |
| **Usabilidad** | RNF-007, RNF-008 | 100% |
| **Compliance** | RNF-009, RNF-010 | 100% |
| **TOTAL** | **10 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Sincronización asíncrona con Stud Book | Job de sincronización + Respuesta al usuario | Job completado | RNF-002, RNF-019 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Solicitud de cambio** | Transacción ACID completa | Consistencia fuerte requerida |
| **Registro en audit trail** | Síncrono con rollback si falla | Inmutabilidad garantizada |
| **Sincronización con Stud Book** | Asíncrona con fallback | Performance + resiliencia |
| **Validaciones locales** | Síncronas | Feedback inmediato al usuario |
| **Notificaciones** | Asíncronas best-effort | Performance + resiliencia |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación |
|-----------|------------|
| **Doble solicitud de cambio** | Database constraint `UNIQUE(equino_id, estado: Pendiente)` + transaction isolation |
| **Doble registro de alias** | Database constraint `UNIQUE(tenant_id, alias_texto, activo)` |
| **Cambio de nombre mientras se valida** | Optimistic locking con `version` field |
| **Sincronización concurrente con Stud Book** | Distributed lock en Redis |
| **Múltiples intentos de MFA** | Rate limiting + account lockout |

### 9.4. Manejo de Concurrencia en Estados

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Pendiente : Solicitud creada
    
    state "Solicitud de Cambio" as Solicitud {
        state "Validaciones Locales" as ValLocales
        state "Audit en KIZUSHI" as Audit
        state "Verificacion Stud Book" as VerifSB
        
        ValLocales --> Audit : [secuencial]
        Audit --> VerifSB : [secuencial]
    }
    
    Pendiente --> Solicitud
    Solicitud --> Aprobado : "Stud Book confirma"
    Solicitud --> Rechazado : "Stud Book rechaza"
    Solicitud --> PendienteValidacion : "Timeout Stud Book"
    
    PendienteValidacion --> Aprobado : "Job reintento exitoso"
    PendienteValidacion --> Rechazado : "Job reintento falla"
    
    Aprobado --> [*]
    Rechazado --> [*]
    
    note right of Solicitud
        **Regiones ortogonales:**
        - Validaciones locales (sync)
        - Audit en KIZUSHI (sync)
        - Verificacion Stud Book (async)
    end note
```

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01-A04: Interacción actor** | Variable | Variable | Variable | Variable | 60000ms |
| **A05: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **A06: Validar permisos** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **A07: Validar formato** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A08: Validar lista negra** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A09: Validar prefijo** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A10: Validar justificación** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A11: Crear solicitud** | 40ms | 70ms | 80ms | < 80ms | 500ms |
| **A12: Emitir evento** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A13: Retornar response** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A14: Incrementar métricas** | 5ms | 9ms | 10ms | < 10ms | 50ms |
| **A15: Audit en KIZUSHI** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A16: Verificar Stud Book** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A17: Programar job** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A18: Ejecutar job (async)** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **A19: Actualizar estado** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A20: Confirmación al actor** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **TOTAL (p50)** | ~1500ms | — | — | < 2000ms | — |
| **TOTAL (p95)** | — | ~2500ms | — | < 3000ms | — |
| **TOTAL (p99)** | — | — | ~3000ms | < 3500ms | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | A05 | -80% latencia | SHUGO token cache |
| **Cache de permisos** | A06 | -80% latencia | SHUGO policies cache |
| **Cache de lista negra** | A08 | -50% latencia | Redis cache (1h TTL) |
| **Validaciones en paralelo** | A07-A10 | -40% latencia | Promise.all |
| **Audit asíncrono** | A15 | No bloquea | Background job |
| **Sincronización asíncrona** | A16-A19 | No bloquea | Job scheduler |
| **Circuit breakers** | A16 | Previene cascading failures | Resilience4j |
| **Batch validaciones** | A07-A10 | -30% latencia | Validación en lote |
| **Lazy loading de historial** | Consulta | -60% latencia inicial | Cargar bajo demanda |
| **Indexación de BD** | A11, A19 | -50% query time | Índices B-Tree |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Validación Stud Book** | A16 | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Sellado PQC** | A15 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Validación lista negra** | A08 | Búsqueda en lista grande | Indexación + cache | Data Architect |
| **Audit trail** | A15 | Múltiples escrituras | Batch writes | DBA Lead |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC09 | Verificación |
|----------|-----------|------------------------|--------------|
| **WAHO Naming Rules** | Reglas de nomenclatura | A07, A08, A09 | Unit test |
| **ISO 11784/11785** | Vinculación nombre-microchip | A11 | Integration test |
| **UELN Standard** | Formato de UELN | A07 | Unit test |
| **SENASA Res. 211/2019** | Documentación oficial | A16 | Integration test |
| **GDPR Art. 5** | Minimización de datos | A03, A10 | Privacy audit |
| **GDPR Art. 16** | Derecho de rectificación | Flujos alternativos | Legal audit |
| **Ley 14.346** | Trazabilidad histórica | A15 | Legal audit |
| **ISO 27001 A.12** | Audit trail inmutable | A15 | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | A05, A06 | External audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Transparencia** | Historial completo visible | UX test |
| **Accountability** | Audit trail inmutable con DID | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para identificación equina | Privacy audit |
| **No Repudio** | Firma PQC + LTV en KIZUSHI | Crypto audit |
| **Right to Rectification** | Flujos de corrección con audit | Legal audit |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Solicitud de cambio** | ✅ Sí | Permanente | Auditores |
| **Validaciones locales** | ✅ Sí | Permanente | Auditores |
| **Verificación Stud Book** | ✅ Sí | Permanente | Auditores |
| **Aprobación de cambio** | ✅ Sí | Permanente | Auditores |
| **Rechazo de cambio** | ✅ Sí | Permanente | Auditores |
| **Fallback activado** | ✅ Sí | Permanente | Auditores + SRE |
| **Reintentos de job** | ✅ Sí | Permanente | Auditores |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **WAHO: Reglas de nomenclatura** | ✅ Cumplido | A07, A08, A09 |
| **ISO 11784/11785: Vinculación nombre-microchip** | ✅ Cumplido | A11 |
| **UELN Standard: Formato** | ✅ Cumplido | A07 |
| **SENASA Res. 211/2019: Documentación** | ✅ Cumplido | A16 |
| **GDPR Art. 5: Minimización** | ✅ Cumplido | A03, A10 |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | Flujos alternativos |
| **Ley 14.346: Trazabilidad** | ✅ Cumplido | A15 |
| **ISO 27001: Audit trail** | ✅ Cumplido | A15 |
| **SOC 2: Seguridad** | ✅ Cumplido | A05, A06 |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (flujos) |
| **Decisiones** | `08_Reglas_de_Negocio.md` (reglas BR-UMA-09-001 a BR-UMA-09-010) |
| **Forks/Joins** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Excepciones** | `16_Risk_Register_and_Assumptions.md` (riesgos) |

### 12.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Actividades** | `07_Sequence_Diagram.md` (interacciones) |
| **Decisiones** | `08_Final_Class_Design.md` (lógica) |
| **Excepciones** | `11_UC_Specific_Security_Threats.md` (amenazas) |
| **Performance** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Todas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |

### 12.3. Matriz de Trazabilidad de Actividades

| Actividad | Actividades (03) | RFs (01) | RNFs (01) | Reglas (BR) | APIs (06) | Eventos (07) | Tests (13) |
|-----------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **A01** | Iniciar proceso | RF-001, RF-004 | — | — | — | — | UMA-09-T-U-01 |
| **A02** | Seleccionar equino | RF-001 | — | — | — | — | UMA-09-T-U-02 |
| **A03** | Ingresar nombre y justificación | RF-001, RF-014 | — | BR-09-007 | — | — | UMA-09-T-U-03 |
| **A04** | Confirmar con MFA | RF-004 | RNF-006 | — | SHUGO | — | UMA-09-T-S-01 |
| **A05** | Validar autenticación | RF-004 | RNF-006 | — | SHUGO KAGI | — | UMA-09-T-S-01 |
| **A06** | Validar permisos | RF-004 | RNF-006 | — | SHUGO TORII | — | UMA-09-T-S-02 |
| **A07** | Validar formato | RF-007, RF-008 | RNF-001 | BR-09-001, BR-09-002 | POST /v1/nombres | — | UMA-09-T-U-04 |
| **A08** | Validar lista negra | RF-009 | RNF-005 | BR-09-004 | POST /v1/nombres | — | UMA-09-T-U-05 |
| **A09** | Validar prefijo | RF-012 | RNF-001 | BR-09-006 | POST /v1/nombres | — | UMA-09-T-U-06 |
| **A10** | Validar justificación | RF-014 | RNF-001 | BR-09-007 | POST /v1/nombres | — | UMA-09-T-U-07 |
| **A11** | Crear solicitud | RF-001, RF-004 | RNF-004 | — | POST /v1/nombres | SolicitudCambioNombre | UMA-09-T-I-01 |
| **A12** | Emitir evento | RF-013 | RNF-004 | — | Kafka | SolicitudCambioNombre | UMA-09-T-I-02 |
| **A13** | Retornar HTTP 202 | RF-004 | RNF-001 | — | POST /v1/nombres | — | UMA-09-T-E-01 |
| **A14** | Incrementar métricas | — | RNF-055 | — | — | — | UMA-09-T-P-01 |
| **A15** | Audit en KIZUSHI | RF-013 | RNF-065 | — | KIZUSHI | — | UMA-09-T-I-03 |
| **A16** | Verificar Stud Book | RF-010 | RNF-002 | BR-09-005, BR-09-006 | Stud Book API | — | UMA-09-T-I-04 |
| **A17** | Programar job | RF-016 | RNF-019 | BR-09-010 | Jobs API | — | UMA-09-T-I-05 |
| **A18** | Ejecutar job | RF-016 | RNF-019 | BR-09-010 | Jobs API | SincronizacionStudBook | UMA-09-T-I-06 |
| **A19** | Actualizar estado | RF-016 | RNF-004 | — | PATCH /v1/solicitudes | EstadoActualizado | UMA-09-T-I-07 |
| **A20** | Recibir confirmación | RF-017 | — | — | — | — | UMA-09-T-E-02 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC09-001: Validaciones Secuenciales en Lugar de Paralelas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de formato, lista negra, prefijo y justificación podrían ejecutarse en paralelo para reducir latencia.
- **Decisión:** Ejecutar validaciones de forma secuencial para proporcionar feedback específico al usuario sobre la primera regla violada.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ⚠️ Latencia ligeramente mayor (~350ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones

### 13.2. ADR-AD-UC09-002: Sincronización Asíncrona con Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La API de Stud Book puede ser lenta o no estar disponible, bloqueando el flujo síncrono.
- **Decisión:** Crear la solicitud localmente en estado "Pendiente" y delegar la sincronización a un job asíncrono con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de Stud Book
  - ⚠️ Estado intermedio "Pendiente" que debe gestionarse
  - ⚠️ Requiere monitoring de jobs

### 13.3. ADR-AD-UC09-003: Audit Inmediato en KIZUSHI

- **Estado**: ✅ Accepted
- **Contexto:** El registro en audit trail es crítico para compliance y no repudio.
- **Decisión:** Ejecutar el sellado en KIZUSHI de forma síncrona como parte del flujo principal, con fallback a buffer local si KIZUSHI falla.
- **Consecuencias**:
  - ✅ Garantía de audit trail completo
  - ✅ Cumplimiento de no repudio
  - ⚠️ Latencia adicional (~500ms)
  - ⚠️ Requiere fallback robusto

### 13.4. ADR-AD-UC09-004: MFA Obligatorio para Cambios Oficiales

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre oficial son críticos y deben protegerse contra suplantación.
- **Decisión:** Requerir re-autenticación con MFA antes de procesar UC09.2.
- **Consecuencias**:
  - ✅ Máxima seguridad para cambios críticos
  - ✅ Prevención de fraude y suplantación
  - ⚠️ Fricción adicional para el usuario
  - ⚠️ Requiere UX clara para el flujo MFA

### 13.5. ADR-AD-UC09-005: Justificación Obligatoria con Longitud Mínima

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre oficial requieren trazabilidad del motivo para auditoría.
- **Decisión:** Requerir justificación escrita con mínimo 50 caracteres.
- **Consecuencias**:
  - ✅ Trazabilidad completa de motivos
  - ✅ Prevención de cambios frívolos
  - ⚠️ Fricción adicional para el usuario
  - ⚠️ Requiere UX con contador de caracteres

### 13.6. ADR-AD-UC09-006: Lista Negra Mantenida Externamente

- **Estado**: ✅ Accepted
- **Contexto:** La lista de palabras prohibidas cambia con el tiempo y varía por Stud Book.
- **Decisión:** Mantener la lista negra en configuración externa actualizable sin redeploy.
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar lista sin cambios de código
  - ✅ Soporte para múltiples listas por Stud Book
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posible latencia en carga de lista

### 13.7. ADR-AD-UC09-007: Fallback con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de sincronización con Stud Book pueden saturar la API externa.
- **Decisión:** Implementar exponential backoff (1min, 5min, 15min, 1h, 6h, 24h).
- **Consecuencias**:
  - ✅ Evita saturación de API externa
  - ✅ Mayor probabilidad de éxito en reintentos
  - ⚠️ Latencia total alta en caso de fallos persistentes
  - ⚠️ Requiere monitoring de cola de reintentos

### 13.8. ADR-AD-UC09-008: Validación de Unicidad Local + Externa

- **Estado**: ✅ Accepted
- **Contexto:** La unicidad debe garantizarse tanto localmente (tenant) como externamente (Stud Book).
- **Decisión:** Ejecutar validación local rápida primero, luego validación externa con Stud Book.
- **Consecuencias**:
  - ✅ Feedback rápido para errores locales
  - ✅ Reducción de llamadas a Stud Book
  - ⚠️ Dos puntos de fallo que manejar
  - ⚠️ Requiere consistencia eventual entre local y externo

### 13.9. ADR-AD-UC09-009: Separación entre Alias Interno y Nombre Oficial

- **Estado**: ✅ Accepted
- **Contexto:** Los alias internos y nombres oficiales tienen requisitos de validación distintos.
- **Decisión:** Modelar flujos separados con validaciones específicas para cada tipo.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades
  - ✅ Validaciones específicas por tipo
  - ⚠️ Dos flujos que mantener
  - ⚠️ Requiere UI clara para diferenciar

### 13.10. ADR-AD-UC09-010: Preservación de Historial con Soft Delete

- **Estado**: ✅ Accepted
- **Contexto:** Los nombres y alias no deben eliminarse físicamente para mantener trazabilidad.
- **Decisión:** Implementar soft delete con fecha de fin, preservando historial completo.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios
  - ✅ Cumplimiento de auditoría
  - ⚠️ Storage adicional
  - ⚠️ Queries deben filtrar por fecha

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC09-001** | Stud Book API cae durante verificación | 3 | 4 | 12 | Circuit breaker + fallback asíncrono + job de reintento | Integration Lead |
| **RISK-AD-UC09-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer local + retry + DLQ | SRE Lead |
| **RISK-AD-UC09-003** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral + alertas | Legal Counsel |
| **RISK-AD-UC09-004** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-AD-UC09-005** | Race condition en solicitudes concurrentes | 3 | 3 | 9 | Database constraints + optimistic locking | Architect |
| **RISK-AD-UC09-006** | Timeout de validación Stud Book | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-AD-UC09-007** | Pérdida de justificación en audit trail | 1 | 5 | 5 | Validación de integridad + backups | DBA Lead |
| **RISK-AD-UC09-008** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + fallback manual | SRE Lead |
| **RISK-AD-UC09-009** | Inconsistencia entre nombre local y Stud Book | 3 | 4 | 12 | Job de reconciliación periódica | Integration Lead |
| **RISK-AD-UC09-010** | Bypass de MFA | 1 | 5 | 5 | Validación estricta en backend + audit | Security Lead |
| **RISK-AD-UC09-011** | Justificación insuficiente aceptada | 2 | 3 | 6 | Validación estricta de longitud | QA Lead |
| **RISK-AD-UC09-012** | Alias duplicado en tenant | 3 | 3 | 9 | Database constraint UNIQUE | DBA Lead |
| **RISK-AD-UC09-013** | Exceso de alias activos (>5) | 3 | 2 | 6 | Validación estricta en backend | QA Lead |
| **RISK-AD-UC09-014** | Cambio de nombre principal no autorizado | 2 | 4 | 8 | RBAC estricto + audit trail | Security Lead |
| **RISK-AD-UC09-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Control de acceso + sanitización | DPO |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-09) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-09) | Estados gestionados |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI |
| `10_Privacy_Framework.md` | Privacidad en justificaciones |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 Activity Diagrams** | OMG | https://www.omg.org/spec/UML/ | Notación de actividades |
| **BPMN 2.0** | OMG | https://www.bpmn.org/ | Modelado de procesos |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN Standard** | WAHO | https://www.waho.org/ | Formato de UELN |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | Mermaid, PlantUML, Lucidchart, draw.io | Diagramas de actividades |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del diagrama de actividad con 1 diagrama principal (~20 pasos, 6 swimlanes, 1 fork), 4 diagramas de flujos alternativos, 6 diagramas de flujos de excepción, descripción detallada de nodos, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 5 y 16)
- **Anexo H:** Audit Trail Specification
- **Anexo I:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo J:** Reglas de Nomenclatura de Stud Books
- **Anexo K:** Configuración de MFA
- **Anexo L:** Procedimiento de Justificación de Cambio
- **Anexo M:** Procedimiento de Fallback Asíncrono
- **Anexo N:** Procedimiento de Reconciliación con Stud Book
- **Anexo O:** Procedimiento de Recuperación ante Fallos
- **Anexo P:** Procedimiento de Auditoría de Cambios
- **Anexo Q:** UML 2.5 Activity Diagram Specification
- **Anexo R:** BPMN 2.0 Specification
- **Anexo S:** WAHO Naming Rules
- **Anexo T:** ISO 11784/11785 - Microchips de Animales
- **Anexo U:** UELN Standard (WAHO)
- **Anexo V:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo W:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo X:** GDPR Art. 5 - Principios de Tratamiento
- **Anexo Y:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo Z:** RFC 3126 - Long-Term Validation
- **Anexo AA:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la gestión de nombres y alias en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-09. Acceso obligatorio para Tech Leads, Business Analysts, Data Architects, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores.</i>
</div>