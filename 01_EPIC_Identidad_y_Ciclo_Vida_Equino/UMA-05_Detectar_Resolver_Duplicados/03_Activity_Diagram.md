# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, QA Leads, ML Engineers, Ethics Board, Legal Counsel y auditores de procesos regulatorios y éticos  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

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

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-05: Detectar y Resolver Duplicados** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la detección y resolución de duplicados de identidad equina, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** con múltiples tipos de similitud (microchip, UELN, nombre, foto, características)
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Revisión manual obligatoria** (GDPR Art. 22 compliance)
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Feedback loop** para mejora continua del ML
- **Thresholds configurables** por tipo de identificador
- **Ajuste automático** de thresholds según métricas de accuracy
- **Circuit breakers** para ML Model y GPU Cluster
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Supervisión ética** por Ethics Board
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC05 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, desarrollo, ML engineering, legal, compliance y ética
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio y ético** (IEEE 7010, NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN, SENASA)
11. **Modelar ML lifecycle** (detección, inference, feedback, ajuste)
12. **Modelar supervisión ética** (auditoría, aprobación, transparencia)
13. **Modelar integración bidireccional** con otros UCs

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 14+ swimlanes (~60 pasos)
- ✅ **6 diagramas de flujos alternativos** (fallback ML, merge parcial, reasignación automática, escalado supervisor, desactivación automática ML, ajuste automático thresholds)
- ✅ **16 diagramas de flujos de excepción**
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, REs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-05) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: detección en tiempo real |
| `04_Initial_Domain_Model.md` (UMA-05) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-05) | **Complementa**: estados de detección/resolución |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC05 |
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

### 2.2. Complemento BPMN 2.0

| Elemento | Notación | Uso |
|----------|----------|-----|
| **Pool** | Rectángulo grande | Participante (actor/sistema) |
| **Lane** | Sub-rectángulo | Rol dentro del pool |
| **Task** | Rectángulo redondeado | Actividad |
| **Gateway (XOR)** | Rombo con X | Decisión exclusiva |
| **Gateway (AND)** | Rombo con + | Fork/Join paralelo |
| **Gateway (OR)** | Rombo con O | Decisión inclusiva |
| **Message Flow** | Línea punteada con flecha abierta | Comunicación entre pools |
| **Error Event** | Círculo con borde grueso | Manejo de excepciones |
| **Timer Event** | Círculo con reloj | Timeouts, alertas programadas |
| **Compensation** | Círculo con flecha de retorno | Rollback |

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
| **AD10** | **Ethics Compliance** | Supervisión ética integrada en el flujo |
| **AD11** | **ML Lifecycle** | Ciclo de vida del ML Model modelado |
| **AD12** | **Two-Level Detection** | Detección exacta + probable con diferentes acciones |
| **AD13** | **Human-in-the-Loop** | Revisión humana obligatoria para casos críticos |
| **AD14** | **Feedback Loop** | Aprendizaje continuo del ML Model |
| **AD15** | **Bidirectional Integration** | Integración con otros UCs en ambas direcciones |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Detectar duplicados exactos` |
| **Decisión** | Pregunta con ¿? | `¿Score > 0.95?` |
| **Swimlane Actor** | Nombre del rol | `Revisor` |
| **Swimlane Sistema** | Nombre del sistema/motor | `ML Model Service`, `UMA Engine` |
| **Objeto** | Sustantivo con tipo | `ScoreSimilitud : Decimal` |
| **Excepción** | Nombre del error | `ML_UNAVAILABLE` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Revisor, Coordinador, ML Engineer, Ethics Board |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, NOTIFY, UMA-01/02/03/04 |
| **🟣 Morado** | Sistemas ML | ML Model Service, GPU Cluster |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | NOTIFY, SENASA, Stud Book notifications |
| **🟤 Marrón** | Ética y gobernanza | Ethics Board, auditorías |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <1000ms] [p50: 500ms] [p95: 900ms] [p99: 1000ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada actividad regulatoria/ética incluye:

```
[REG: Ley/Resolución] [ETH: IEEE 7010 / NIST AI RMF / GDPR Art. 22] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: IEEE 7010 - Fairness] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC05_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal — UMA-05: Detectar y Resolver Duplicados (疾風)

|🔵 Coordinador / UMA-01/02/03/04|

start

:Solicitar detección de duplicados\npara nuevo identificador;
note right
  **Trigger:**
  - Desde UMA-01 (crear identificado)
  - Desde UMA-02 (crear NN)
  - Desde UMA-03 (regularizar)
  - Desde UMA-04 (vincular ID)
  - O desde Coordinador (detección manual)
end note

|🟠 SHUGO IAM|

:Validar autenticación\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-05-029**
  **RNF-UMA-05-037**
  SLA: < 50ms
end note

if (¿Token válido?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-05-066**
    **Excepción 1**
  end note
  stop

else (Sí)

  :Validar permisos\n(uma:duplicado:detect);
  note right
    **RF-UMA-05-038**
    **RNF-UMA-05-038**
    SLA: < 50ms
  end note
endif

if (¿Permisos OK?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-05-066**
    **Excepción 2**
  end note
  stop

else (Sí)
endif

|🟢 UMA Engine|

:Cargar ML Model desde registry;
note right
  **RF-UMA-05-016**
  SLA: < 100ms
  Hash verification
end note

if (¿ML Model disponible?) then (No)

  :Activar fallback a reglas\nheurísticas;
  note right
    **RF-UMA-05-017**
    **UC05.17 (Fallback)**
    Circuit breaker se abre
  end note

  :Aplicar reglas heurísticas\n(exact match, substring, etc.);

  :Calcular score aproximado;

  :Loguear uso de fallback en\nKIZUSHI audit trail;

  :Alertar a ML Engineer;

  :Continuar con flujo normal\nusando score aproximado;

else (Sí)
endif

:Extraer features del nuevo\nidentificador;
note right
  **RF-UMA-05-003**
  SLA: < 50ms
  Features: microchip, UELN,
  nombre, foto, características
end note

:Buscar identificadores similares\nen base de datos;
note right
  **RF-UMA-05-001**
  SLA: < 200ms
  Búsqueda por tipo y valor
end note

fork
  :Calcular similitud de microchip\ncon ML Model;
  note right
    **RF-UMA-05-004**
    SLA: < 300ms
  end note
fork again
  :Calcular similitud de UELN\ncon ML Model;
  note right
    **RF-UMA-05-004**
    SLA: < 300ms
  end note
fork again
  :Calcular similitud de nombre\ncon ML Model;
  note right
    **RF-UMA-05-004**
    SLA: < 300ms
  end note
fork again
  :Calcular similitud de foto\ncon ML Model;
  note right
    **RF-UMA-05-004**
    SLA: < 300ms
  end note
fork again
  :Calcular similitud de\ncaracterísticas con ML Model;
  note right
    **RF-UMA-05-004**
    SLA: < 300ms
  end note
end fork

:Consolidar scores de similitud\nen score final;
note right
  **RF-UMA-05-003**
  SLA: < 50ms
  Ponderación por tipo
end note

|🟢 UMA Engine + ML Model|

switch (Score de similitud)
  case (> 0.95)
    :Clasificar como duplicado exacto;
    note right
      **RF-UMA-05-001**
      Threshold configurable
    end note

    |🟢 UMA Engine|
    :Bloquear vinculación del\nnuevo identificador;
    note right
      **RF-UMA-05-005**
      **UC05.4 (Bloquear)**
      HTTP 409 Conflict
    end note

    :Crear registro en\numa.detecciones_duplicados;
    note right
      **RF-UMA-05-036**
      Audit trail
    end note

    :Crear entrada en audit trail\ncon firma PQC + LTV;
    note right
      **RF-UMA-05-042**
      KIZUSHI WORM
    end note

    :Emitir evento DuplicadoDetectado;
    note right
      **RF-UMA-05-043**
      Topic: uma.duplicados.detectados
    end note

    :Notificar al coordinador del\nequino existente;
    note right
      **RF-UMA-05-054**
    end note

    :Notificar al coordinador del\nequino nuevo;
    note right
      **RF-UMA-05-055**
    end note

    :Retornar HTTP 409 Conflict\na UC solicitante;
    note right
      **RF-UMA-05-060**
    end note

    :Incrementar métricas de\ndetección exacta;

    stop

  case (0.80 - 0.95)
    :Clasificar como duplicado probable;
    note right
      **RF-UMA-05-002**
      Threshold configurable
    end note

    |🟢 UMA Engine|
    :Permitir vinculación con flag\n"pending_review";
    note right
      **RF-UMA-05-006**
      **UC05.5 (Flaggear)**
      HTTP 201 con advertencia
    end note

    :Crear registro en\numa.detecciones_duplicados;

    :Crear entrada en cola de\nrevisión manual;
    note right
      **RF-UMA-05-019**
      **UC05.6 (Cola)**
    end note

    :Asignar a revisor disponible\n(round-robin o por carga);
    note right
      **RF-UMA-05-020**
      Validar KYC del revisor
    end note

    :Notificar al revisor asignado;
    note right
      **RF-UMA-05-056**
    end note

    :Emitir evento\nDuplicadoProbableDetectado;
    note right
      **RF-UMA-05-044**
    end note

    :Iniciar timer de timeout\n(24h para revisión);
    note right
      **RF-UMA-05-021**
    end note

    :Retornar HTTP 201 Created\ncon advertencia;
    note right
      **RF-UMA-05-061**
    end note

    |🔵 Revisor de Duplicados|
    :Abrir cola de revisión;

    :Cargar duplicado probable\ncon score y features;

    :Mostrar información de ambos\nidentificadores lado a lado;

    :Mostrar similitudes y\ndiferencias;

    switch (Decisión del revisor)
      case (Es duplicado)
        :Solicitar merge de identidades;

        |🟢 UMA Engine|
        :Validar que merge es posible;

        if (¿Merge posible?) then (Sí)
          :Ejecutar merge de identidades\n(transacción atómica);
          note right
            **RF-UMA-05-027**
            **RF-UMA-05-028**
            **UC05.7 (Merge)**
          end note

          :Preservar historial completo\nde ambos equinos;
          note right
            **RF-UMA-05-029**
          end note

          :Mantener DID definitivo\ndel equino primario;
          note right
            **RF-UMA-05-030**
          end note

          :Actualizar referencias en\ntodos los UCs;
          note right
            **RF-UMA-05-031**
          end note

          :Crear entrada en audit trail\nde merge con firma PQC;

          :Emitir evento\nIdentidadesFusionadas;
          note right
            **RF-UMA-05-046**
          end note

          :Sellar evento con PQC + LTV\nen KIZUSHI;

          :Notificar a stakeholders;
          note right
            **RF-UMA-05-057**
          end note

          :Enviar feedback al ML Model;
          note right
            **RF-UMA-05-015**
            **UC05.15 (Feedback)**
          end note

          :Retornar HTTP 200 OK;

          stop

        else (No - inconsistencias)
          :Ofrecer merge parcial;
          note right
            **RF-UMA-05-032**
            **UC05.18 (Merge Parcial)**
          end note

          if (¿Revisor aprueba merge parcial?) then (Sí)
            :Ejecutar merge parcial;
            :Continuar con flujo de merge;
          else (No)
            :Retornar error al revisor;
            :Solicitar desambiguación;
          endif
        endif

      case (No es duplicado)
        :Marcar como "falso positivo";

        |🟢 UMA Engine|
        :Crear entrada en audit trail\nde desambiguación;
        note right
          **RF-UMA-05-033**
          **UC05.8 (Desambiguar)**
        end note

        :Preservar justificación del\nrevisor (mín 50 chars);
        note right
          **RF-UMA-05-025**
        end note

        :Enviar feedback al ML Model;
        note right
          **RF-UMA-05-035**
          Actualizar dataset de entrenamiento
        end note

        :Emitir evento\nDesambiguacionCompletada;
        note right
          **RF-UMA-05-047**
        end note

        :Sellar evento con PQC + LTV;

        :Retornar HTTP 200 OK;

        stop

    endswitch

  case (< 0.80)
    :Clasificar como no duplicado;
    note right
      **RF-UMA-05-001**
      Score bajo = sin duplicado
    end note

    |🟢 UMA Engine|
    :Continuar con flujo normal\nde vinculación;
    note right
      **RF-UMA-05-005**
      Sin bloqueo
    end note

    :Retornar HTTP 201 Created\nsin advertencias;

    stop

endswitch

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-05 consta de **~60 pasos** distribuidos en **14+ swimlanes** (Coordinador/UMA-01/02/03/04, SHUGO IAM, UMA Engine, ML Model Service, GPU Cluster, Revisor, KIZUSHI, NOTIFY, Ethics Board) con **5 forks de concurrencia** y **15+ decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~60 |
| **Total de decisiones** | 15+ |
| **Total de forks** | 5 |
| **Total de joins** | 5 |
| **Swimlanes** | 14+ |
| **Tiempo total estimado (p50)** | < 1500ms (detección exacta) |
| **Tiempo total estimado (p95)** | < 2500ms (detección probable) |
| **Tiempo total estimado (p99)** | < 3500ms (con revisión manual) |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Coordinador/UMA-01/02/03/04** | 5 | 8% |
| **SHUGO IAM** | 2 | 3% |
| **UMA Engine** | 25 | 42% |
| **ML Model Service** | 6 | 10% |
| **GPU Cluster** | 5 | 8% |
| **Revisor** | 8 | 13% |
| **KIZUSHI** | 4 | 7% |
| **NOTIFY** | 1 | 2% |
| **Ethics Board** | 1 | 2% |
| **Otros** | 3 | 5% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Fallback a Reglas Heurísticas (ML no Disponible)

**Condición de activación:** ML Model Service no responde o retorna error.

```plantuml
@startuml UC05_Alt_FallbackML
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback a Reglas Heurísticas (疾風)

start

:UMA Engine intenta cargar ML Model;

:ML Model Service retorna error\no timeout > 500ms;

:Circuit breaker de ML Model\nse abre (tras 5 fallos);
note right
  **RNF-UMA-05-018**
  Resilience4j
end note

:UMA Engine activa fallback\na reglas heurísticas;
note right
  **RF-UMA-05-017**
  **UC05.17 (Fallback)**
end note

:Aplicar reglas heurísticas:
  - Exact match (100% similitud)
  - Substring match (80% similitud)
  - Levenshtein distance (60% similitud)
  - Características físicas (40% similitud);

:Calcular score aproximado;

:Loguear uso de fallback\nen KIZUSHI audit trail;

:Alertar a ML Engineer;

:Continuar con flujo normal\nusando score aproximado;
note right
  **RF-UMA-05-017**
  Score aproximado, no ML
end note

stop

@enduml
```

**Resultado:** Detección continúa con reglas heurísticas, ML Engineer notificado, audit trail preservado.

---

### 5.2. Alternativa 2: Merge Parcial de Identidades

**Condición de activación:** Merge completo no es posible por inconsistencias críticas (ej: diferentes fechas de nacimiento).

```plantuml
@startuml UC05_Alt_MergeParcial
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Merge Parcial de Identidades (疾風)

start

:Revisor solicita merge de identidades;

:UMA Engine detecta inconsistencias\ncríticas entre equinos;
note right
  Ej: diferentes fechas de nacimiento,
  diferentes propietarios, etc.
end note

:UMA Engine ofrece merge parcial\n(solo identificadores compartidos);

:Revisor aprueba merge parcial;

:UMA Engine ejecuta merge parcial:
  - Vincula identificadores compartidos
  - Preserva datos inconsistentes separados
  - Crea entrada en audit trail;
note right
  **RF-UMA-05-032**
  **UC05.18 (Merge Parcial)**
end note

:UMA Engine emite evento\nIdentidadesParcialmenteFusionadas;

:UMA Engine sella evento con PQC + LTV;

:UMA Engine notifica a stakeholders;

:Retornar HTTP 200 OK\ncon merge parcial completado;

stop

@enduml
```

**Resultado:** Identidades parcialmente fusionadas, audit trail completo, stakeholders notificados.

---

### 5.3. Alternativa 3: Reasignación Automática por Timeout

**Condición de activación:** Revisor no responde en 24h.

```plantuml
@startuml UC05_Alt_Reasignacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Reasignación Automática por Timeout (疾風)

start

:Timer de 24h expira para\nduplicado probable;

:UMA Engine reasigna duplicado\na otro revisor disponible;
note right
  **RF-UMA-05-022**
  **UC05.19 (Reasignación)**
  Round-robin o por carga
end note

:UMA Engine notifica al nuevo revisor;

:UMA Engine loguea reasignación\nen audit trail;

if (¿3 reasignaciones fallan?) then (Sí)
  :UMA Engine escala a supervisor;
  note right
    **RF-UMA-05-023**
    **UC05.20 (Escalado)**
  end note

  :UMA Engine notifica al supervisor;

  :UMA Engine alerta a ML Engineer;

else (No)
  :Continuar con nuevo revisor;
endif

stop

@enduml
```

**Resultado:** Duplicado reasignado automáticamente, supervisor notificado si necesario, audit trail completo.

---

### 5.4. Alternativa 4: Escalado a Supervisor

**Condición de activación:** 3 reasignaciones fallan o caso es particularmente complejo.

```plantuml
@startuml UC05_Alt_Escalado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Escalado a Supervisor (疾風)

start

:Revisor marca caso como\n"requiere supervisión";

:UMA Engine escala duplicado\na supervisor;
note right
  **RF-UMA-05-023**
  **UC05.20 (Escalado)**
end note

:Supervisor revisa caso complejo;

:Supervisor toma decisión:
  - Merge completo
  - Merge parcial
  - Desambiguación
  - Escalar a Ethics Board;

if (¿Decisión requiere Ethics Board?) then (Sí)
  :UMA Engine escala a Ethics Board;

  :Ethics Board revisa caso;

  :Ethics Board toma decisión final;

  :UMA Engine ejecuta decisión;

else (No)
  :UMA Engine ejecuta decisión\ndel supervisor;
endif

:UMA Engine loguea escalado\nen audit trail;

:UMA Engine notifica a stakeholders;

stop

@enduml
```

**Resultado:** Caso complejo resuelto por supervisor o Ethics Board, audit trail completo.

---

### 5.5. Alternativa 5: Desactivación Automática de ML por Accuracy Bajo

**Condición de activación:** Accuracy del ML Model cae por debajo de 0.80.

```plantuml
@startuml UC05_Alt_DesactivacionML
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Desactivación Automática ML (疾風)

start

:UMA Engine monitorea métricas\nde accuracy continuamente;

:UMA Engine detecta accuracy < 0.80;
note right
  **RF-UMA-05-021**
  **UC05.21 (Desactivación)**
  Threshold mínimo: 0.80
end note

:UMA Engine desactiva ML Model\nautomáticamente;

:UMA Engine activa fallback\nbasado en reglas heurísticas;

:UMA Engine notifica a ML Engineer;

:UMA Engine notifica a Ethics Board;
note right
  **RF-UMA-05-059**
  Ética en IA
end note

:UMA Engine loguea desactivación\nen audit trail;

:ML Engineer investiga causa raíz;

:ML Engineer reentrena modelo;

:ML Engineer valida accuracy > 0.95;

:ML Engineer solicita reactivación\na Ethics Board;

:Ethics Board aprueba reactivación;

:UMA Engine reactiva ML Model;

:UMA Engine notifica a stakeholders;

stop

@enduml
```

**Resultado:** ML desactivado automáticamente, fallback activado, stakeholders notificados, reactivación tras validación.

---

### 5.6. Alternativa 6: Ajuste Automático de Thresholds

**Condición de activación:** Métricas de accuracy cambian significativamente.

```plantuml
@startuml UC05_Alt_AjusteThresholds
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Ajuste Automático de Thresholds (疾風)

start

:UMA Engine monitorea métricas\nde accuracy, precision, recall;

:UMA Engine detecta cambio\nsignificativo en métricas;
note right
  **RF-UMA-05-014**
  **UC05.10 (Ajuste)**
end note

:UMA Engine calcula nuevos thresholds\nóptimos;

:UMA Engine ajusta thresholds\nautomáticamente:
  - Exacto: > 0.95 (ajustado)
  - Probable: 0.80 - 0.95 (ajustado);
note right
  **RF-UMA-05-013**
  Thresholds configurables
end note

:UMA Engine notifica a ML Engineer;

:UMA Engine loguea ajuste\nen audit trail;

:UMA Engine continúa con detección\nusando nuevos thresholds;

stop

@enduml
```

**Resultado:** Thresholds ajustados automáticamente, ML Engineer notificado, audit trail preservado.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC05_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:Actor envía request de detección\nsin token o con token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)
  :UMA Engine retorna HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-05-066**
    **RNF-UMA-05-037**
  end note

  :KIZUSHI loguea intento fallido;
  note right
    **RNF-UMA-05-041**
  end note

  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Detección

```plantuml
@startuml UC05_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Detección (疾風)

start

:Actor autenticado pero sin permiso\n"uma:duplicado:detect";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)
  :UMA Engine retorna HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-05-066**
    **RNF-UMA-05-038**
  end note

  :KIZUSHI loguea intento;
  note right
    **RNF-UMA-05-041**
  end note

  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.3. Excepción 3: ML Model no Disponible

```plantuml
@startuml UC05_Exc_MLNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — ML Model no Disponible (疾風)

start

:UMA Engine intenta cargar ML Model;

:ML Model Service retorna error\no timeout > 500ms;

:Circuit breaker de ML Model\nse abre (tras 5 fallos);
note right
  **RNF-UMA-05-018**
end note

:UMA Engine activa fallback\na reglas heurísticas;
note right
  **RF-UMA-05-017**
  **UC05.17 (Fallback)**
end note

:UMA Engine continúa con detección\nusando reglas heurísticas;

:UMA Engine alerta a ML Engineer;

:UMA Engine loguea fallo en KIZUSHI;

stop

@enduml
```

---

### 6.4. Excepción 4: GPU Cluster no Disponible

```plantuml
@startuml UC05_Exc_GPUNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — GPU Cluster no Disponible (疾風)

start

:ML Model Service intenta usar\nGPU Cluster para inference;

:GPU Cluster retorna error\no timeout > 300ms;

:ML Model Service hace fallback\na CPU (más lento);
note right
  **RNF-UMA-05-004**
  Latencia aumenta 10x
end note

:ML Model Service continúa\ncon inference en CPU;

:ML Model Service alerta a SRE team;

:ML Model Service loguea fallo;

stop

@enduml
```

---

### 6.5. Excepción 5: Merge Falla por Inconsistencia Crítica

```plantuml
@startuml UC05_Exc_MergeFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Merge Falla por Inconsistencia (疾風)

start

:Revisor solicita merge de identidades;

:UMA Engine intenta ejecutar merge;

:UMA Engine detecta inconsistencia\ncrítica (ej: diferentes propietarios);

:UMA Engine ejecuta rollback\ncompleto del merge;
note right
  **RF-UMA-05-028**
  Atomicidad garantizada
end note

:UMA Engine retorna HTTP 409\nMERGE_FAILED;

:UMA Engine notifica a SRE team;

:UMA Engine loguea error en KIZUSHI;

stop

@enduml
```

---

### 6.6. Excepción 6: Revisor sin KYC Validado

```plantuml
@startuml UC05_Exc_RevisorSinKYC
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Revisor sin KYC Validado (疾風)

start

:UMA Engine intenta asignar\nduplicado a revisor;

:HITO valida KYC del revisor;

if (¿KYC validado?) then (No)
  :UMA Engine retorna HTTP 403\nKYC_NOT_VALIDATED;
  note right
    **RF-UMA-05-020**
    **RS-UMA-05-020**
  end note

  :UMA Engine reasigna a otro\nrevisor con KYC validado;

  :UMA Engine loguea intento;

  stop
else (Sí)
  :Continuar con asignación;
  stop
endif

@enduml
```

---

### 6.7. Excepción 7: Timeout en Revisión Manual (24h)

```plantuml
@startuml UC05_Exc_TimeoutRevision
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Timeout en Revisión Manual (疾風)

start

:Timer de 24h expira para\nduplicado probable;

:UMA Engine detecta timeout;

:UMA Engine reasigna duplicado\na otro revisor;
note right
  **RF-UMA-05-022**
  **UC05.19 (Reasignación)**
end note

if (¿3 reasignaciones fallan?) then (Sí)
  :UMA Engine escala a supervisor;
  note right
    **RF-UMA-05-023**
    **UC05.20 (Escalado)**
  end note
else (No)
  :Continuar con nuevo revisor;
endif

:UMA Engine loguea timeout\nen audit trail;

stop

@enduml
```

---

### 6.8. Excepción 8: Accuracy del ML por Debajo de 0.80

```plantuml
@startuml UC05_Exc_AccuracyBajo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Accuracy del ML por Debajo de 0.80 (疾風)

start

:UMA Engine monitorea métricas\nde accuracy continuamente;

:UMA Engine detecta accuracy < 0.80;
note right
  **RF-UMA-05-021**
  **UC05.21 (Desactivación)**
end note

:UMA Engine desactiva ML Model\nautomáticamente;

:UMA Engine activa fallback\nbasado en reglas heurísticas;

:UMA Engine notifica a ML Engineer;

:UMA Engine notifica a Ethics Board;
note right
  **RF-UMA-05-059**
  Ética en IA
end note

:UMA Engine loguea desactivación\nen audit trail;

stop

@enduml
```

---

### 6.9. Excepción 9: KIZUSHI no Disponible

```plantuml
@startuml UC05_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — KIZUSHI no Disponible (疾風)

start

:UMA Engine intenta sellar evento\nen KIZUSHI;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA Engine bufferiza evento\nlocalmente (máx 1000 eventos);

:UMA Engine retry con exponential\nbackoff (3 intentos);

if (¿Éxito tras retries?) then (No)
  :UMA Engine envía evento a\nDead Letter Queue;

  :UMA Engine alerta a SRE team\n(PagerDuty);

  :UMA Engine retorna HTTP 202\nEVENT_PENDING;
  note right
    **RF-UMA-05-053**
    **RNF-UMA-05-017**
  end note

  stop
else (Sí)
  :Continuar con respuesta normal;
  stop
endif

@enduml
```

---

### 6.10. Excepción 10: SHUGO IAM no Disponible

```plantuml
@startuml UC05_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — SHUGO IAM no Disponible (疾風)

start

:UMA Engine intenta validar\nautenticación con SHUGO;

:SHUGO retorna error 5xx\no timeout;

:UMA Engine retorna HTTP 503\nSERVICE_UNAVAILABLE;

:UMA Engine incluye header\nRetry-After: 60;

note right
  **RF-UMA-05-069**
  **RNF-UMA-05-013**
end note

stop

@enduml
```

---

### 6.11. Excepción 11: Base de Datos Falla

```plantuml
@startuml UC05_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — Base de Datos Falla (疾風)

start

:UMA Engine intenta persistir\nen transacción ACID;

:PostgreSQL retorna error\no timeout;

:UMA Engine ejecuta rollback\ncompleto de transacción;
note right
  **RF-UMA-05-028**
  Atomicidad garantizada
end note

:UMA Engine retorna HTTP 500\nINTERNAL_ERROR;

:UMA Engine alerta a SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  Sin side effects:
  - No detección registrada
  - No evento emitido
  - No notificación enviada
end note

stop

@enduml
```

---

### 6.12. Excepción 12: Race Condition en Merge

```plantuml
@startuml UC05_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Race Condition en Merge (疾風)

start

:Dos revisores intentan resolver\nel mismo duplicado simultáneamente;

:UMA Engine detecta colisión en\ncampo version (optimistic locking);

:Database constraint UNIQUE\npreviene duplicado;

:Primer request tiene éxito\n(HTTP 200);

:Segundo request retorna\nHTTP 409 CONFLICT;

note right
  **RF-UMA-05-028**
  **RNF-UMA-05-045**
  Optimistic locking
end note

stop

@enduml
```

---

### 6.13. Excepción 13: Feedback Loop Falla

```plantuml
@startuml UC05_Exc_FeedbackFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Feedback Loop Falla (疾風)

start

:UMA Engine intenta enviar feedback\nal ML Model tras desambiguación;

:ML Model Service retorna error;

:UMA Engine bufferiza feedback\nlocalmente;

:UMA Engine retry con exponential\nbackoff (3 intentos);

if (¿Éxito tras retries?) then (No)
  :UMA Engine envía feedback a\nDead Letter Queue;

  :UMA Engine alerta a ML Engineer;

  :UMA Engine continúa con flujo\nnormal (feedback pendiente);
else (Sí)
  :ML Model actualiza dataset\nde entrenamiento;
endif

stop

@enduml
```

---

### 6.14. Excepción 14: Ethics Board no Aprueba Modelo

```plantuml
@startuml UC05_Exc_EthicsNoAprueba
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Ethics Board no Aprueba Modelo (疾風)

start

:ML Engineer solicita aprobación\nde nuevo modelo a Ethics Board;

:Ethics Board revisa modelo;

if (¿Ethics Board aprueba?) then (No)
  :Ethics Board retorna rechazo\ncon razones específicas;

  :UMA Engine bloquea despliegue\ndel nuevo modelo;

  :UMA Engine notifica a ML Engineer;

  :UMA Engine loguea rechazo\nen audit trail;

  :ML Engineer ajusta modelo\nsegún feedback;

  :ML Engineer solicita nueva\naprobación;

else (Sí)
  :UMA Engine despliega nuevo modelo;

  :UMA Engine notifica a stakeholders;
endif

stop

@enduml
```

---

### 6.15. Excepción 15: Payload Demasiado Grande

```plantuml
@startuml UC05_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Payload Demasiado Grande (疾風)

start

:Actor envía request con\nbody > 5MB (ej: foto grande);

:API Gateway detecta\npayload excesivo;

:API Gateway retorna HTTP 413\nPAYLOAD_TOO_LARGE;

note right
  **RF-UMA-05-088**
  Límite 5MB
end note

stop

@enduml
```

---

### 6.16. Excepción 16: Cross-Tenant Attempt

```plantuml
@startuml UC05_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Cross-Tenant Attempt (疾風)

start

:Actor intenta detectar duplicados\nde equino de otro tenant;

:UMA Engine detecta mismatch\nentre actor.tenant_id y\nequino.tenant_id;

:UMA Engine retorna HTTP 403\nCROSS_TENANT_FORBIDDEN;

:UMA Engine alerta a CISO\n(posible ataque);

:KIZUSHI loguea intento\nde seguridad;

note right
  **RF-UMA-05-090**
  **RNF-UMA-05-039**
  BOLA prevention
end note

stop

@enduml
```

---

### 6.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC05_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC05 (疾風)

start

:Actor solicita detección de duplicados;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Cargar ML Model;
fork again
  :Extraer features;
fork again
  :Buscar similares;
fork again
  :Calcular score;
fork again
  :Clasificar duplicado;
fork again
  :Ejecutar acción;
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
fork again
  :Notificar stakeholders;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: ML no disponible)
      :Fallback a reglas heurísticas;
    case (4: GPU no disponible)
      :Fallback a CPU;
    case (5: Merge falla)
      :Rollback + 409;
    case (6: Revisor sin KYC)
      :Reasignar + 403;
    case (7: Timeout revisión)
      :Reasignar + log;
    case (8: Accuracy bajo)
      :Desactivar ML + fallback;
    case (9: KIZUSHI caído)
      :Buffer + retry → 202;
    case (10: SHUGO caído)
      :Retornar 503;
    case (11: BD falla)
      :Rollback → 500;
    case (12: Race condition)
      :Primer request wins → 409;
    case (13: Feedback falla)
      :Buffer + DLQ;
    case (14: Ethics no aprueba)
      :Bloquear despliegue;
    case (15: Payload grande)
      :Retornar 413;
    case (16: Cross-tenant)
      :Retornar 403 + alert CISO;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 200/201/409 según caso;
  stop

endif

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC05 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 16 | Fin de flujos de excepción |
| **Action** | ▭ | ~60 | Actividades atómicas |
| **Decision/Merge** | ◇ | 15+ | Gateways con condiciones |
| **Fork** | ▬ | 5 | Inicio de concurrencia |
| **Join** | ▬ | 5 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~30 | Paso de datos |
| **Note** | 📝 | ~35 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-029 | RNF-037 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-038 | RNF-038 |
| **A03** | Cargar ML Model | UMA Engine | < 100ms | RF-016 | RNF-045 |
| **A04** | Extraer features | UMA Engine | < 50ms | RF-003 | RNF-004 |
| **A05** | Buscar similares | UMA Engine | < 200ms | RF-001 | RNF-001 |
| **A06** | Calcular similitud microchip | ML Model | < 300ms | RF-004 | RNF-004 |
| **A07** | Calcular similitud UELN | ML Model | < 300ms | RF-004 | RNF-004 |
| **A08** | Calcular similitud nombre | ML Model | < 300ms | RF-004 | RNF-004 |
| **A09** | Calcular similitud foto | ML Model | < 300ms | RF-004 | RNF-004 |
| **A10** | Calcular similitud características | ML Model | < 300ms | RF-004 | RNF-004 |
| **A11** | Consolidar scores | UMA Engine | < 50ms | RF-003 | RNF-001 |
| **A12** | Clasificar duplicado | UMA Engine | < 10ms | RF-001, RF-002 | RNF-001 |
| **A13** | Bloquear vinculación | UMA Engine | < 100ms | RF-005 | RNF-001 |
| **A14** | Flaggear para revisión | UMA Engine | < 100ms | RF-006 | RNF-001 |
| **A15** | Asignar revisor | UMA Engine | < 200ms | RF-020 | RNF-001 |
| **A16** | Ejecutar merge | UMA Engine | < 2000ms | RF-027, RF-028 | RNF-008 |
| **A17** | Ejecutar desambiguación | UMA Engine | < 1000ms | RF-033, RF-034 | RNF-008 |
| **A18** | Enviar feedback al ML | UMA Engine | < 1000ms | RF-015, RF-035 | RNF-027 |
| **A19** | Crear entrada audit trail | KIZUSHI | < 200ms | RF-036, RF-037 | RNF-041 |
| **A20** | Sellar con PQC + LTV | KIZUSHI | < 500ms | RF-042 | RNF-082 |
| **A21** | Emitir eventos | Kafka | < 20ms | RF-043 a RF-047 | RNF-051 |
| **A22** | Notificar stakeholders | NOTIFY | < 500ms | RF-054 a RF-059 | RNF-019 |
| **A23** | Ajustar thresholds | UMA Engine | < 100ms | RF-010, RF-014 | RNF-024 |
| **A24** | Desactivar ML | UMA Engine | < 100ms | RF-021 | RNF-021 |
| **A25** | Reasignar revisor | UMA Engine | < 100ms | RF-022 | RNF-019 |
| **A26** | Escalar a supervisor | UMA Engine | < 200ms | RF-023 | RNF-019 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-029 |
| **D02** | ¿Permisos OK? | RBAC + ABAC | Sí/No | RF-038 |
| **D03** | ¿ML Model disponible? | Health check + circuit breaker | Sí/No | RF-017 |
| **D04** | ¿Score > 0.95? | Duplicado exacto | Sí/No | RF-001 |
| **D05** | ¿Score 0.80-0.95? | Duplicado probable | Sí/No | RF-002 |
| **D06** | ¿Decisión del revisor? | Es duplicado / No es duplicado | Merge/Desambiguación | RF-024 |
| **D07** | ¿Merge posible? | Sin inconsistencias críticas | Sí/No | RF-027 |
| **D08** | ¿Revisor aprueba merge parcial? | Aprobación humana | Sí/No | RF-032 |
| **D09** | ¿3 reasignaciones fallan? | Timeout de revisores | Sí/No | RF-023 |
| **D10** | ¿Decisión requiere Ethics Board? | Caso complejo | Sí/No | RF-016 |
| **D11** | ¿Ethics Board aprueba? | Revisión ética | Sí/No | RF-016 |
| **D12** | ¿Accuracy < 0.80? | Métricas de ML | Sí/No | RF-021 |
| **D13** | ¿KIZUSHI disponible? | Health check | Sí/No | RF-042 |
| **D14** | ¿Éxito tras retries? | 3 intentos | Sí/No | RF-053 |
| **D15** | ¿KYC validado? | HITO validation | Sí/No | RF-020 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-029 | 1.3% |
| **A02 (Permisos)** | RF-038 | 1.3% |
| **A03 (Cargar ML)** | RF-016 | 1.3% |
| **A04 (Features)** | RF-003 | 1.3% |
| **A05 (Buscar)** | RF-001 | 1.3% |
| **A06-A10 (Similitud)** | RF-004 | 6.5% |
| **A11 (Consolidar)** | RF-003 | 1.3% |
| **A12 (Clasificar)** | RF-001, RF-002 | 2.6% |
| **A13 (Bloquear)** | RF-005 | 1.3% |
| **A14 (Flaggear)** | RF-006 | 1.3% |
| **A15 (Asignar)** | RF-020 | 1.3% |
| **A16 (Merge)** | RF-027, RF-028, RF-029, RF-030, RF-031, RF-032 | 7.8% |
| **A17 (Desambiguar)** | RF-033, RF-034, RF-035 | 3.9% |
| **A18 (Feedback)** | RF-015, RF-035 | 2.6% |
| **A19 (Audit)** | RF-036, RF-037, RF-038, RF-039, RF-040, RF-041 | 7.8% |
| **A20 (Sellar)** | RF-042 | 1.3% |
| **A21 (Eventos)** | RF-043, RF-044, RF-045, RF-046, RF-047, RF-048, RF-049, RF-050, RF-051, RF-052, RF-053 | 14.3% |
| **A22 (Notificar)** | RF-054, RF-055, RF-056, RF-057, RF-058, RF-059 | 7.8% |
| **A23 (Thresholds)** | RF-010, RF-014 | 2.6% |
| **A24 (Desactivar ML)** | RF-021 | 1.3% |
| **A25 (Reasignar)** | RF-022 | 1.3% |
| **A26 (Escalar)** | RF-023 | 1.3% |
| **Flujos Alternativos** | RF-017, RF-018, RF-019, RF-024, RF-025, RF-026 | 7.8% |
| **Flujos de Excepción** | RF-060 a RF-070 | 14.3% |
| **TOTAL** | **77 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Calidad ML** | RNF-021 a RNF-028 | 100% |
| **Escalabilidad** | RNF-029 a RNF-034 | 100% |
| **Seguridad** | RNF-035 a RNF-046 | 100% |
| **Ética en IA** | RNF-047 a RNF-056 | 100% |
| **Usabilidad** | RNF-057 a RNF-066 | 100% |
| **Mantenibilidad** | RNF-067 a RNF-075 | 100% |
| **Compliance** | RNF-076 a RNF-087 | 100% |
| **TOTAL** | **87 RNFs** | **100%** |

### 8.3. Cobertura de Requisitos de Ética en IA

| Actividad | REs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A12 (Clasificar)** | RE-001 (Transparencia) | 5% |
| **A15 (Asignar)** | RE-006 (Human oversight) | 5% |
| **A16 (Merge)** | RE-003 (Accountability) | 5% |
| **A17 (Desambiguar)** | RE-007 (Right to explanation) | 5% |
| **A18 (Feedback)** | RE-008 (Right to appeal) | 5% |
| **A19 (Audit)** | RE-009 (Ethics Board review) | 5% |
| **A23 (Thresholds)** | RE-002 (Transparencia thresholds) | 5% |
| **A24 (Desactivar ML)** | RE-010 (Public transparency) | 5% |
| **Flujos de Ética** | RE-011 a RE-020 | 50% |
| **TOTAL** | **20 REs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Cálculo de similitud | Microchip + UELN + Nombre + Foto + Características | Todas completadas | RNF-004 |
| **F02** | Detección en UCs | UMA-01 + UMA-02 + UMA-03 + UMA-04 | Todas completadas | RNF-029 |
| **F03** | Notificaciones | Coordinador existente + Coordinador nuevo + Revisor + ML Engineer | Todas completadas | RNF-019 |
| **F04** | Merge atómico | Actualizar equino primario + Actualizar equino secundario + Actualizar identificadores + Actualizar historial | Todas completadas | RNF-008 |
| **F05** | Sellado PQC | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-082 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Merge de identidades** | Transacción ACID completa | Consistencia fuerte requerida |
| **Desambiguación** | Transacción ACID completa | Consistencia fuerte requerida |
| **Feedback al ML** | Asíncrona con at-least-once | Performance + resiliencia |
| **Emisión de eventos** | Asíncrona con at-least-once | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | No bloquear al usuario |
| **Notificaciones** | Asíncrona best-effort | No crítica para el UC |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos revisores intentan resolver el mismo duplicado simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(deteccion_id, revisor_id)` en cola de revisión
2. **Optimistic locking:** `version` field en DeteccionDuplicado
3. **Distributed lock:** Redis lock para asignación de duplicados
4. **Idempotency key:** `Idempotency-Key` header para reintentos seguros

**Resultado:** Solo una resolución tiene éxito, la segunda recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA |
|-----------|-----|-----|-----|-----|
| **A01: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms |
| **A03: Cargar ML Model** | 50ms | 90ms | 100ms | < 100ms |
| **A04: Extraer features** | 25ms | 45ms | 50ms | < 50ms |
| **A05: Buscar similares** | 100ms | 180ms | 200ms | < 200ms |
| **A06-A10: Calcular similitud (paralelo)** | 250ms | 450ms | 500ms | < 500ms |
| **A11: Consolidar scores** | 25ms | 45ms | 50ms | < 50ms |
| **A12: Clasificar duplicado** | 5ms | 8ms | 10ms | < 10ms |
| **A13: Bloquear vinculación** | 50ms | 90ms | 100ms | < 100ms |
| **A14: Flaggear para revisión** | 50ms | 90ms | 100ms | < 100ms |
| **A15: Asignar revisor** | 100ms | 180ms | 200ms | < 200ms |
| **A16: Ejecutar merge** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A17: Ejecutar desambiguación** | 500ms | 900ms | 1000ms | < 1000ms |
| **A18: Enviar feedback** | 500ms | 900ms | 1000ms | < 1000ms |
| **A19: Crear audit trail** | 100ms | 180ms | 200ms | < 200ms |
| **A20: Sellar con PQC** | 250ms | 450ms | 500ms | < 500ms |
| **A21: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms |
| **A22: Notificar stakeholders** | 250ms | 450ms | 500ms | < 500ms |
| **A23: Ajustar thresholds** | 50ms | 90ms | 100ms | < 100ms |
| **A24: Desactivar ML** | 50ms | 90ms | 100ms | < 100ms |
| **A25: Reasignar revisor** | 50ms | 90ms | 100ms | < 100ms |
| **A26: Escalar a supervisor** | 100ms | 180ms | 200ms | < 200ms |
| **TOTAL (detección exacta)** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **TOTAL (detección probable)** | 1700ms | 2700ms | 3700ms | < 3700ms |
| **TOTAL (con revisión manual)** | 2500ms | 4000ms | 5500ms | < 5500ms |

### 10.2. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Forks paralelos** | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de ML Model** | -50% latencia A03 | ML Model cache (5 min TTL) |
| **Cache de features** | -80% latencia A04 | Redis cache (1h TTL) |
| **Cálculo de similitud en paralelo** | -50% latencia A06-A10 | Fork 5 tipos de similitud |
| **Batch processing para detección** | -60% latencia | Procesar múltiples identificadores en lote |
| **Async feedback al ML** | No bloquea respuesta | Kafka producer async |
| **Async sellado** | No bloquea respuesta | Buffer + retry |
| **Async notificaciones** | No bloquea respuesta | NOTIFY event-driven |
| **Circuit breakers** | Previene cascading failures | Resilience4j |
| **GPU inference** | -90% latencia ML | GPU Cluster dedicado |

### 10.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **ML Model inference** | Cómputo intensivo | GPU Cluster + caching | ML Engineer |
| **Búsqueda de similares** | Query compleja en BD | Índices optimizados + caching | DBA Lead |
| **Merge atómico** | Transacción compleja | Optimistic locking + retry | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **Feedback loop** | Actualización de dataset | Async + queue | ML Engineer |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC05 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en A06 | Unit test |
| **UELN Standard** | Formato de UELN | Validación en A07 | Unit test |
| **SENASA Res. 211/2019** | Validación oficial de microchips | Integración con SENASA API | Integration test |
| **GDPR Art. 22** | Supervisión humana en decisiones automatizadas | Revisión manual obligatoria (A15) | Ethics audit |
| **GDPR Art. 25** | Privacy by design | ZKP para features, publication firewall | Privacy audit |
| **IEEE 7010** | Well-being metrics para IA | Transparencia, fairness, accountability | Ethics audit |
| **NIST AI RMF** | AI risk management | Fallback, circuit breakers, monitoring | Ethics audit |
| **Ley 14.346** | Trazabilidad completa | Audit trail inmutable + PQC + LTV | Compliance audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Append-only audit trail | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Transparencia** | Explicación de score de similitud en UI | UX test |
| **Fairness** | Testing de bias por raza, edad, ubicación | Fairness test |
| **Accountability** | Revisor humano como responsable final | Ethics audit |
| **Privacy** | ZKP para features ML, PII encryption | Privacy audit |
| **Safety** | Fallback a reglas heurísticas si ML falla | Safety test |
| **Security** | Adversarial testing, input validation | Security test |
| **Inclusiveness** | Revisión humana obligatoria para casos críticos | UX test |
| **Reliability** | Métricas de accuracy monitoreadas continuamente | ML metrics test |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Detección de duplicado** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Decisión ML** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Decisión de revisor** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Merge de identidades** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Desambiguación** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Feedback al ML** | ✅ Sí | Permanente | ML Engineer + Ethics Board |
| **Ajuste de thresholds** | ✅ Sí | Permanente | ML Engineer + Ethics Board |
| **Desactivación de ML** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Aprobación de Ethics Board** | ✅ Sí | Permanente | Auditores |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Validación de microchip** | ✅ Cumplido | A06 |
| **UELN Standard: Validación de UELN** | ✅ Cumplido | A07 |
| **SENASA Res. 211/2019: Validación oficial** | ✅ Cumplido | Integración SENASA |
| **GDPR Art. 22: Supervisión humana** | ✅ Cumplido | A15 (revisión manual obligatoria) |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + publication firewall |
| **IEEE 7010: Well-being metrics** | ✅ Cumplido | 8 principios éticos |
| **NIST AI RMF: Risk management** | ✅ Cumplido | Fallback + circuit breakers |
| **Ley 14.346: Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (sección 5: flujos) |
| **Decisiones** | `03_Business_Rules_Catalog.md` (reglas) |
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

| Actividad | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|-----|--------|------|---------|-------|
| **A01** | RF-029 | RNF-037 | — | — | SHUGO KAGI | — | UMA-05-T-S-01 |
| **A02** | RF-038 | RNF-038 | — | — | SHUGO TORII | — | UMA-05-T-S-02 |
| **A03** | RF-016 | RNF-045 | RE-013 | BR-UMA-063 | ML Model Service | — | UMA-05-T-ML-01 |
| **A04** | RF-003 | RNF-004 | — | BR-UMA-058 | ML Model Service | — | UMA-05-T-ML-02 |
| **A05** | RF-001 | RNF-001 | — | BR-UMA-053 | PostgreSQL | — | UMA-05-T-I-01 |
| **A06-A10** | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model + GPU | — | UMA-05-T-ML-03 |
| **A11** | RF-003 | RNF-001 | — | BR-UMA-055 | — | — | UMA-05-T-U-01 |
| **A12** | RF-001, RF-002 | RNF-001 | RE-001 | BR-UMA-053, BR-054 | — | — | UMA-05-T-U-02 |
| **A13** | RF-005 | RNF-001 | — | BR-UMA-055 | UMA-01/02/03/04 | DuplicadoDetectado | UMA-05-T-I-02 |
| **A14** | RF-006 | RNF-001 | — | BR-UMA-054 | UMA-01/02/03/04 | DuplicadoProbableDetectado | UMA-05-T-I-03 |
| **A15** | RF-020 | RNF-001 | RE-006 | BR-UMA-067 | HITO | — | UMA-05-T-I-04 |
| **A16** | RF-027 a RF-031 | RNF-008 | RE-003 | BR-UMA-074 a BR-078 | — | IdentidadesFusionadas | UMA-05-T-I-05 |
| **A17** | RF-033, RF-034 | RNF-008 | RE-007 | BR-UMA-080, BR-081 | — | DesambiguacionCompletada | UMA-05-T-I-06 |
| **A18** | RF-015, RF-035 | RNF-027 | RE-005 | BR-UMA-062, BR-082 | ML Model | — | UMA-05-T-ML-04 |
| **A19** | RF-036 a RF-041 | RNF-041 | RE-009 | BR-UMA-083 a BR-088 | KIZUSHI | — | UMA-05-T-I-07 |
| **A20** | RF-042 | RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-08 |
| **A21** | RF-043 a RF-053 | RNF-051 | — | — | Kafka | Todos | UMA-05-T-I-09 |
| **A22** | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY | — | UMA-05-T-I-10 |
| **A23** | RF-010, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | — | ThresholdAjustado | UMA-05-T-AD-01 |
| **A24** | RF-021 | RNF-021 | RE-011 | BR-UMA-065 | — | MLModelDesactivado | UMA-05-T-ML-05 |
| **A25** | RF-022 | RNF-019 | — | BR-UMA-069 | — | — | UMA-05-T-I-11 |
| **A26** | RF-023 | RNF-019 | RE-009 | BR-UMA-070 | — | — | UMA-05-T-I-12 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC05-001: Detección en Dos Niveles (Exacto vs. Probable)

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados tiene diferentes niveles de certeza que requieren diferentes acciones.
- **Decisión:** Implementar detección en dos niveles: exacto (score > 0.95) con bloqueo automático, y probable (score 0.80-0.95) con revisión manual.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Balance entre automatización y supervisión humana
  - ⚠️ Requiere ML Model con alta accuracy
  - ⚠️ Necesita revisores humanos capacitados
  - ⚠️ Costo de revisión manual

### 13.2. ADR-AD-UC05-002: ML Model con Fallback a Reglas Heurísticas

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model puede fallar o no estar disponible.
- **Decisión:** Implementar ML Model como detector principal, con fallback a reglas heurísticas cuando ML no está disponible.
- **Consecuencias:**
  - ✅ Alta accuracy con ML
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ⚠️ Reglas heurísticas tienen menor accuracy
  - ⚠️ Requiere mantenimiento de dos sistemas
  - ⚠️ Posible inconsistencia entre ML y reglas

### 13.3. ADR-AD-UC05-003: Revisión Humana Obligatoria para Duplicados Probables

- **Estado**: ✅ Accepted
- **Contexto:** GDPR Art. 22 requiere supervisión humana para decisiones automatizadas significativas.
- **Decisión:** Implementar revisión humana obligatoria para todos los duplicados probables antes de cualquier acción.
- **Consecuencias:**
  - ✅ Cumplimiento GDPR Art. 22
  - ✅ Decisiones más precisas
  - ✅ Accountability clara
  - ⚠️ Requiere revisores humanos
  - ⚠️ Latencia en resolución
  - ⚠️ Costo de personal

### 13.4. ADR-AD-UC05-004: Merge Atómico de Identidades

- **Estado**: ✅ Accepted
- **Contexto:** El merge de identidades es una operación crítica que debe ser atómica para mantener integridad.
- **Decisión:** Implementar merge como transacción atómica con rollback automático si falla.
- **Consecuencias:**
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 13.5. ADR-AD-UC05-005: Feedback Loop para ML Model

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Implementar feedback loop donde decisiones de revisores alimentan el entrenamiento del ML Model.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 13.6. ADR-AD-UC05-006: Audit Trail Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables.
- **Decisión:** Implementar audit trail inmutable con firmas PQC + LTV en KIZUSHI WORM.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 13.7. ADR-AD-UC05-007: Thresholds Configurables por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores tienen diferentes características y requieren diferentes thresholds.
- **Decisión:** Implementar thresholds configurables por tipo de identificador (microchip, UELN, nombre, foto, etc.).
- **Consecuencias:**
  - ✅ Optimización por tipo
  - ✅ Flexibilidad de configuración
  - ✅ Mejor accuracy
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere administración
  - ⚠️ Posible inconsistencia entre tipos

### 13.8. ADR-AD-UC05-008: Ajuste Automático de Thresholds

- **Estado**: ✅ Accepted
- **Contexto:** Los thresholds pueden necesitar ajuste según métricas de accuracy del ML Model.
- **Decisión:** Implementar ajuste automático de thresholds basado en métricas de accuracy, precision, recall.
- **Consecuencias:**
  - ✅ Optimización continua
  - ✅ Adaptación a cambios
  - ✅ Mejor performance
  - ⚠️ Requiere monitoreo continuo
  - ⚠️ Posible oscilación
  - ⚠️ Necesita supervisión humana

### 13.9. ADR-AD-UC05-009: Integración Bidireccional con UCs

- **Estado**: ✅ Accepted
- **Contexto:** UMA-05 debe integrarse con UMA-01, 02, 03, 04 para detección en tiempo real.
- **Decisión:** Implementar integración bidireccional: UCs llaman a UMA-05 para detección, UMA-05 notifica a UCs de bloqueos.
- **Consecuencias:**
  - ✅ Detección en tiempo real
  - ✅ Prevención de duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.10. ADR-AD-UC05-010: Ethics Board Oversight

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética.
- **Decisión:** Implementar supervisión del Ethics Board con revisión periódica del ML Model y sus decisiones.
- **Consecuencias:**
  - ✅ Cumplimiento ético
  - ✅ Transparencia
  - ✅ Accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-AD-UC05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-AD-UC05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-AD-UC05-004** | Falsos positivos altos | 3 | 4 | 12 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-AD-UC05-005** | Falsos negativos altos | 3 | 4 | 12 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-AD-UC05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-AD-UC05-007** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-AD-UC05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Rollback automático + validación previa | Architect |
| **RISK-AD-UC05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-AD-UC05-010** | Ethics Board no aprueba modelo | 2 | 5 | 10 | Revisión temprana + documentación completa | Ethics Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-05) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-05) | Estados de detección/resolución |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Diseño final de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de actividades |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en sellado |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, GDPR) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de flujos |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Playwright, Cypress | Automated UX testing |
| **Monitoring** | Datadog, Grafana | Métricas de actividades |
| **ML Testing** | TensorFlow, PyTorch | Fairness testing |
| **Ethics Auditing** | Custom tools | Ethics Board review |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~60 pasos, 14+ swimlanes, 5 forks, 15+ decisiones), 6 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/regulatorias/éticas, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, GDPR)
- **Anexo G:** Ethics Compliance Checklist (IEEE 7010, NIST AI RMF, GDPR Art. 22)
- **Anexo H:** ML Model Card Template
- **Anexo I:** Fairness Testing Protocol
- **Anexo J:** Feedback Loop Design
- **Anexo K:** Threshold Configuration Guide
- **Anexo L:** Revisor Training Manual
- **Anexo M:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo N:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo O:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo P:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo Q:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo R:** ISO 11784/11785 - Microchips de Animales
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo U:** GDPR Art. 22 - Automated Decision-Making
- **Anexo V:** Ley 14.346 - Bienestar Animal Argentina

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la detección y resolución de duplicados en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-05. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers, QA Leads, ML Engineers, Ethics Board, Legal Counsel y auditores.</i>
</div>