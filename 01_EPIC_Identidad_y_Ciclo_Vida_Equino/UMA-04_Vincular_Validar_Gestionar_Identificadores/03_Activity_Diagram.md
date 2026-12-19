# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores de procesos  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, Ley 14.346, SENASA Res. 211/2019  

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
- [11. Consideraciones Regulatorias y de Compliance](#11-consideraciones-regulatorias-y-de-compliance)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la gestión del ciclo de vida completo de los identificadores de un equino ya identificado (estado `Activo`).

A diferencia de los UCs de creación (UMA-01, UMA-02) y regularización (UMA-03), este UC se enfoca en **operaciones CRUD completas** sobre identificadores ya existentes, con particularidades críticas:

- **Vinculación** de nuevos identificadores con validación regulatoria
- **Re-verificación periódica** automática con organismos externos
- **Actualización** de datos permitidos con versionado
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Consulta de historial** inmutable (append-only)
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Fallback graceful** para APIs regulatorias (SENASA, Stud Book, FEI)

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC04 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, UX, desarrollo, legal y compliance
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
11. **Modelar operaciones CRUD** con restricciones específicas
12. **Documentar re-verificación periódica** con job scheduler
13. **Modelar desvinculación segura** con validaciones estrictas
14. **Documentar historial inmutable** con triggers append-only

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 12+ swimlanes (~55 pasos)
- ✅ **6 diagramas de flujos alternativos** (fallback regulatorio, re-verificación on-demand, actualización, desvinculación segura, idempotency, dry-run)
- ✅ **16 diagramas de flujos de excepción**
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias** y de compliance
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
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-04) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-03) | **Predecesor**: equino debe estar en estado Activo |
| `04_Initial_Domain_Model.md` (UMA-04) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-04) | **Complementa**: estados de identificador |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC04 |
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
| **AD10** | **CRUD Lifecycle** | Operaciones CRUD modeladas con restricciones |
| **AD11** | **Append-Only Integrity** | Historial inmutable preservado |
| **AD12** | **Safe Unlinking** | Desvinculación con validaciones estrictas |
| **AD13** | **Graceful Fallback** | Fallbacks para APIs externas caídas |
| **AD14** | **Traceability** | Cada actividad referenciada a requisitos |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Vincular nuevo identificador` |
| **Decisión** | Pregunta con ¿? | `¿Formato válido?` |
| **Swimlane Actor** | Nombre del rol | `Coordinador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `KIZUSHI` |
| **Objeto** | Sustantivo con tipo | `Identificador : Entity` |
| **Excepción** | Nombre del error | `FORMATO_INVALIDO` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | KIZUSHI, SHUGO, HITO, NOTIFY, OMOTE, UMA-05 |
| **🟣 Morado** | Sistemas externos regulatorios | SENASA, Stud Books, FEI |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | NOTIFY, SENASA, Stud Book notifications |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <500ms] [p50: 200ms] [p95: 450ms] [p99: 500ms]
```

### 3.4. Anotaciones Regulatorias

Cada actividad regulatoria incluye:

```
[REG: Ley/Resolución] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC04_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal - UMA-04: Vincular Nuevo Identificador

|Coordinador / Veterinario / Propietario|

start

:Seleccionar equino identificado;
note right
  **Trigger:**
  - Desde lista de equinos
  - O desde notificacion
end note

|SHUGO IAM|

:Validar autenticacion\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-04-029**
  **RNF-UMA-04-029**
  SLA: < 50ms
end note

if (Token valido?) then (No)
    |UMA Engine|
    :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
    note right
      **RF-UMA-04-067**
      **Excepcion 1**
    end note
    stop
else (Si)
    :Validar permisos\n(RBAC + ABAC + ReBAC);
    note right
      **RF-UMA-04-004**
      **RNF-UMA-04-030**
      SLA: < 50ms
    end note
endif

if (Permisos OK?) then (No)
    |UMA Engine|
    :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
    note right
      **RF-UMA-04-068**
      **Excepcion 2**
    end note
    stop
else (Si)
endif

|HITO|

:Validar que actor es propietario\no tiene permisos sobre el equino;
note right
  **RF-UMA-04-005**
  **RNF-UMA-04-030**
  SLA: < 100ms
end note

if (Actor autorizado?) then (No)
    |UMA Engine|
    :Retornar HTTP 403\nNOT_AUTHORIZED_FOR_EQUINO;
    note right
      **Excepcion 2b**
    end note
    stop
else (Si)
endif

|UMA Engine|

:Validar que equino existe;
note right
  **RF-UMA-04-003**
  SLA: < 20ms
end note

if (Equino existe?) then (No)
    :Retornar HTTP 404\nEQUINO_NOT_FOUND;
    note right
      **RF-UMA-04-064**
      **Excepcion 3**
    end note
    stop
else (Si)
endif

:Validar que equino esta en estado\nvital Activo;
note right
  **RF-UMA-04-003**
  SLA: < 10ms
end note

if (Estado es Activo?) then (No)
    :Retornar HTTP 409\nINVALID_STATE;
    note right
      **RF-UMA-04-064**
      **Excepcion 3b**
    end note
    stop
else (Si)
endif

|HITO|

:Validar que no hay Legal Hold activo;
note right
  **RF-UMA-04-009**
  SLA: < 100ms
end note

if (Legal Hold activo?) then (Si)
    |UMA Engine|
    :Retornar HTTP 403\nLEGAL_HOLD_ACTIVE;
    note right
      **RF-UMA-068**
      **Excepcion 4**
    end note
    stop
else (No)
endif

|Coordinador / Veterinario / Propietario|

:Seleccionar tipo de identificador\n(Microchip/UELN/FEI/etc.);

:Ingresar valor del identificador;

:Ingresar organismo certificador\n(si aplica);

|UMA Engine|

:Validar formato del identificador\nsegun tipo;
note right
  **RF-UMA-04-009 a RF-015**
  **UC04.2**
  SLA: < 10ms
  [REG: ISO 11784/11785, UELN]
end note

if (Formato valido?) then (No)
    :Retornar HTTP 400\nVALIDATION_ERROR;
    note right
      **RF-UMA-04-063**
      **Excepcion 5**
    end note
    stop
else (Si)
endif

:Verificar unicidad global\ndel identificador;
note right
  **RF-UMA-04-004**
  **UC04.3**
  SLA: < 20ms
end note

if (Duplicado detectado?) then (Si)
    :Retornar HTTP 409\nDUPLICATE_RESOURCE;
    note right
      **RF-UMA-04-065**
      **Excepcion 6**
    end note
    stop
else (No)
endif

|UMA-05|

:Integrar con UMA-05 para\ndetectar duplicados fuzzy;
note right
  **RF-UMA-04-071 a RF-073**
  **UC04.12**
  SLA: < 500ms
end note

if (Duplicado fuzzy detectado?) then (Si)
    :Flaggear para revision manual;
    note right
      **RF-UMA-04-072**
      Score de confianza 0.80-0.95
    end note
else (No)
endif

|UMA Engine|

fork
    :Verificar con SENASA API\n(si microchip);
    note right
      **RF-UMA-04-005**
      **UC04.4**
      [REG: SENASA Res. 211/2019]
      SLA: < 2000ms
      Circuit breaker: 5 fallos
    end note
fork again
    :Verificar con Stud Book API\n(si UELN);
    note right
      **RF-UMA-04-005**
      **UC04.4**
      SLA: < 2000ms
      Circuit breaker: 5 fallos
    end note
fork again
    :Verificar con FEI API\n(si registro FEI);
    note right
      **RF-UMA-04-005**
      **UC04.4**
      SLA: < 2000ms
      Circuit breaker: 5 fallos
    end note
end fork

if (API externa disponible?) then (No)
    :Continuar con validacion local;
    note right
      **RF-UMA-04-006**
      **UC04.17 (Fallback Graceful)**
      Flag pending_verification
    end note

    :Flaggear identificador como\n"pending_verification";
    note right
      **RNF-UMA-04-018**
      Fallback graceful
    end note

    :Programar re-verificacion\nautomatica en 24h;
else (Si)
    :Marcar identificador como\n"verificado";
    note right
      **RF-UMA-04-006**
      Estado final
    end note
endif

|Coordinador / Veterinario / Propietario|

:Revisar resumen de vinculacion;

:Confirmar vinculacion;

|UMA Engine + PostgreSQL|

group Transaccion ACID
    :Iniciar transaccion;

    fork
        :Crear registro en\numa.identificadores;
        note right
          **RF-UMA-04-001**
          **UC04.1**
        end note
    fork again
        :Crear entrada en\numa.historial_identificadores;
        note right
          **RF-UMA-04-031**
          **UC04.8**
          Append-only
        end note
    fork again
        :Incrementar version\ndel equino;
        note right
          **RF-UMA-04-004**
          Optimistic locking
        end note
    end fork

    :Commit transaccion;
    note right
      **RF-UMA-04-032**
      Todo o nada
    end note
end group

if (Transaccion exitosa?) then (No)
    :Rollback completo;
    note right
      **RF-UMA-04-082**
      **Excepcion 12**
    end note

    :Retornar HTTP 500\nINTERNAL_ERROR;

    :Alertar a SRE team;

    stop
else (Si)
endif

|UMA Engine + Kafka|

:Emitir evento IdentificadorVinculado\nen formato CloudEvents 1.0;
note right
  **RF-UMA-04-035**
  **UC04.9**
  Topic: uma.identificadores.vinculados
  SLA: < 20ms (asincrono)
end note

:Emitir evento IdentificadorVerificado\n(si verificacion regulatoria OK);
note right
  **RF-UMA-04-036**
  Topic: uma.identificadores.verificados
end note

|KIZUSHI|

fork
    :Calcular hash SHA-512\ndel evento;
    note right
      **RF-UMA-04-045**
      **UC04.10**
      SLA: < 10ms
    end note
fork again
    :Firmar con Ed25519;
    note right
      **RF-UMA-04-046**
      SLA: < 5ms
    end note
fork again
    :Firmar con ML-DSA-65 (PQC);
    note right
      **RF-UMA-04-047**
      SLA: < 100ms
    end note
fork again
    :Obtener timestamp RFC 3161\nde TSA;
    note right
      **RF-UMA-04-048**
      SLA: < 50ms
    end note
end fork

:Crear LTV Archive\n(RFC 3126);
note right
  **RF-UMA-04-049**
  SLA: < 100ms
end note

:Almacenar en KIZUSHI WORM\n(S3 Object Lock);
note right
  **RF-UMA-04-050**
  SLA: < 200ms
end note

if (KIZUSHI disponible?) then (No)
    :Buffer local del evento\n(max 1000 eventos);
    :Retry con exponential backoff\n(3 intentos);
    note right
      **RF-UMA-04-043**
      **Excepcion 10**
    end note

    if (Exito tras retries?) then (No)
        :Enviar a Dead Letter Queue;
        :Alertar a SRE team;
        :Retornar HTTP 202\nEVENT_PENDING;
        note right
          **RF-UMA-04-044**
          **Excepcion 10b**
        end note
        stop
    else (Si)
        :Continuar con respuesta 201;
    endif
else (Si)
    :Continuar con respuesta 201;
endif

|NOTIFY|

fork
    :Notificar al propietario\nla vinculacion;
fork again
    :Notificar al coordinador\nla vinculacion;
fork again
    :Notificar a SENASA\n(si microchip);
    note right
      **RF-UMA-04-052**
      **UC04.11**
      [REG: SENASA Res. 211/2019]
    end note
fork again
    :Notificar a Stud Book\n(si UELN);
    note right
      **RF-UMA-04-052**
      **UC04.11**
    end note
fork again
    :Notificar a FEI\n(si registro FEI);
    note right
      **RF-UMA-04-052**
      **UC04.11**
    end note
end fork

|OMOTE|

:Actualizar perfil publico del equino\ncon nuevo identificador;
note right
  **RF-UMA-04-057**
  **UC04.11**
  SLA: < 500ms
end note

|UMA Engine|

:Construir IdentificadorResponse;
note right
  **RF-UMA-04-061**
end note

:Agregar header Location\n/v1/equinos/{id}/identificadores/{id};
note right
  **RF-UMA-04-060**
end note

:Agregar headers\nX-Hayate-Signature\nX-Hayate-PQC-Signature;
note right
  **RF-UMA-04-062**
end note

:Agregar X-Request-Id;
note right
  **RF-UMA-04-070**
end note

:Retornar HTTP 201 Created;
note right
  **RF-UMA-04-058**
  **RNF-UMA-04-001 a RNF-003**
end note

|UMA Engine|

:Incrementar metrica\nidentificadores_vinculados_total;
note right
  **POST-07**
  **RNF-UMA-04-057**
end note

:Loguear operacion en\nKIZUSHI audit trail;
note right
  **POST-08**
  **RNF-UMA-04-034**
end note

|Coordinador / Veterinario / Propietario|

:Ver confirmacion con identificador\nvinculado y estado de verificacion;

stop

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-04 consta de **~55 pasos** distribuidos en **12+ swimlanes** (Coordinador/Veterinario/Propietario, SHUGO IAM, HITO, UMA Engine, UMA-05, SENASA, Stud Book, FEI, KIZUSHI, NOTIFY, OMOTE, PostgreSQL, Kafka) con **7 forks de concurrencia** y **12 decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~55 |
| **Total de decisiones** | 12 |
| **Total de forks** | 7 |
| **Total de joins** | 7 |
| **Swimlanes** | 12+ |
| **Tiempo total estimado (p50)** | < 1500ms |
| **Tiempo total estimado (p95)** | < 2500ms |
| **Tiempo total estimado (p99)** | < 3500ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Coordinador/Veterinario/Propietario** | 6 | 11% |
| **SHUGO IAM** | 2 | 4% |
| **HITO** | 2 | 4% |
| **UMA Engine** | 20 | 36% |
| **UMA-05** | 1 | 2% |
| **SENASA/Stud Book/FEI** | 3 | 5% |
| **KIZUSHI** | 7 | 13% |
| **NOTIFY** | 1 | 2% |
| **OMOTE** | 1 | 2% |
| **PostgreSQL** | 1 | 2% |
| **Kafka** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Fallback Regulatorio Graceful

**Condición de activación:** SENASA/Stud Book/FEI API no responde (timeout > 2000ms).

```plantuml
@startuml UC04_Alt_FallbackRegulatorio
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback Regulatorio Graceful (疾風)

start

:UMA intenta validar identificador\ncon organismo externo;

:Organismo externo retorna\ntimeout > 2000ms;

:Circuit breaker se abre\n(tras 5 fallos consecutivos);
note right
  **RNF-UMA-04-017**
  Resilience4j
end note

:UMA continúa con validación local\ndel formato;

:UMA flaggea identificador como\n"pending_verification";
note right
  **RF-UMA-04-006**
  Estado: pendiente
end note

:UMA programa re-verificación\nautomática en 24h;
note right
  **RF-UMA-04-016**
  Job scheduler
end note

:UMA loguea fallo de integración\nen KIZUSHI;
note right
  **RNF-UMA-04-034**
  Audit trail
end note

:Continuar con flujo principal\nde vinculación;

note right
  **RF-UMA-04-078, RF-079**
  **UC04.17 (Fallback Graceful)**
  Vinculación exitosa con flag
  pending_verification
end note

stop

@enduml
```

**Resultado:** Identificador vinculado con estado "pendiente de verificación". Job de reconciliación verificará posteriormente.

---

### 5.2. Alternativa 2: Re-verificación On-Demand

**Condición de activación:** El usuario solicita re-verificación manual de un identificador existente.

```plantuml
@startuml UC04_Alt_ReverificacionOnDemand
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Re-verificación On-Demand (疾風)

start

:Coordinador solicita re-verificación\nmanual de identificador;

:UMA valida permisos\nde re-verificación;

:UMA consulta estado actual\ndel identificador;

if (¿Identificador verificado?) then (Sí)
    :UMA contacta organismo externo\npara re-verificación;
    
    if (¿Re-verificación exitosa?) then (Sí)
        :UMA actualiza fecha_verificacion;
        
        :UMA crea entrada en\nhistorial_identificadores;
        
        :UMA emite evento\nIdentificadorReVerificado;
        
        :UMA sella evento con PQC + LTV;
        
        :UMA notifica a organismo externo;
        
        :Retornar HTTP 200 OK\ncon nueva fecha de verificación;
    else (No)
        :UMA marca identificador como\n"verification_failed";
        
        :UMA crea entrada en historial;
        
        :UMA emite evento IdentificadorVerificacionFallida;
        
        :UMA alerta a coordinador;
        
        :Retornar HTTP 200 OK\ncon estado "fallido";
    endif
else (No)
    :Retornar HTTP 400\nIDENTIFICADOR_NO_VERIFICADO;
endif

stop

note right
  **RF-UMA-04-017**
  **UC04.15 (Re-verificación On-Demand)**
end note

@enduml
```

**Resultado:** Identificador re-verificado o marcado como fallido con audit trail completo.

---

### 5.3. Alternativa 3: Actualización de Datos de Identificador

**Condición de activación:** El propietario solicita actualizar datos permitidos del identificador.

```plantuml
@startuml UC04_Alt_Actualizacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Actualización de Datos (疾風)

start

:Propietario solicita actualización\nde datos del identificador;

:UMA valida permisos\nde actualización;

:UMA valida que campos a actualizar\nestán en whitelist permitida;

if (¿Campos permitidos?) then (No)
    :Retornar HTTP 400\nCAMPOS_NO_PERMITIDOS;
    stop
else (Sí)
endif

:UMA solicita justificación\nde la actualización;

:Propietario ingresa justificación\n(mín 50 caracteres);

:UMA valida justificación;

if (¿Justificación válida?) then (No)
    :Retornar HTTP 400\nJUSTIFICACION_INSUFICIENTE;
    stop
else (Sí)
endif

:UMA crea nueva versión\ndel identificador;
note right
  **RF-UMA-04-023**
  Versionado
end note

:UMA preserva versión anterior\nen historial_identificadores;
note right
  **RF-UMA-04-023**
  Append-only
end note

:UMA incrementa version\ndel identificador;
note right
  **RF-UMA-04-004**
  Optimistic locking
end note

:UMA emite evento\nIdentificadorActualizado;

:UMA sella evento con PQC + LTV;

:UMA notifica a organismo externo\n(si aplica);

:UMA actualiza perfil público en OMOTE;

:Retornar HTTP 200 OK\ncon nueva versión;

stop

note right
  **RF-UMA-04-020 a RF-024**
  **UC04.6 (Actualización)**
end note

@enduml
```

**Resultado:** Identificador actualizado con historial de versiones preservado.

---

### 5.4. Alternativa 4: Desvinculación Segura

**Condición de activación:** El coordinador solicita desvincular un identificador del equino.

```plantuml
@startuml UC04_Alt_Desvinculacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Desvinculación Segura (疾風)

start

:Coordinador solicita desvinculación\nde identificador;

:UMA valida permisos\nde desvinculación;

:UMA valida que el equino tiene\nal menos otro identificador verificado;

if (¿Hay otro ID verificado?) then (No)
    :Retornar HTTP 422\nUNSAFE_UNLINK;
    note right
      **RF-UMA-04-026**
      **Excepción 8**
      No se puede desvincular
      el único ID verificado
    end note
    stop
else (Sí)
endif

:UMA solicita justificación\nde la desvinculación;

:Coordinador ingresa justificación\n(mín 50 caracteres);

:UMA valida justificación;

if (¿Justificación >= 50 chars?) then (No)
    :Retornar HTTP 400\nJUSTIFICACION_INSUFICIENTE;
    note right
      **RF-UMA-04-027**
      **Excepción 9**
    end note
    stop
else (Sí)
endif

:UMA marca identificador como\n"desvinculado" (soft delete);
note right
  **RF-UMA-04-028**
  Soft delete, no hard delete
end note

:UMA crea entrada en\nhistorial_identificadores;
note right
  **RF-UMA-04-029**
  Append-only
end note

:UMA preserva justificación\nen historial;
note right
  **RF-UMA-04-027**
  Audit trail
end note

:UMA incrementa version\ndel identificador;

:UMA emite evento\nIdentificadorDesvinculado;

:UMA sella evento con PQC + LTV;

:UMA notifica a organismo externo;

:UMA actualiza perfil público en OMOTE;

:Retornar HTTP 200 OK\ncon identificador desvinculado;

stop

note right
  **RF-UMA-04-025 a RF-030**
  **UC04.7 (Desvinculación Segura)**
end note

@enduml
```

**Resultado:** Identificador desvinculado de forma segura con audit trail completo y preservación en historial.

---

### 5.5. Alternativa 5: Idempotency Key (Reintento)

**Condición de activación:** El coordinador reenvía el mismo request con el mismo `Idempotency-Key` (ej: timeout de red).

```plantuml
@startuml UC04_Alt_Idempotency
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Idempotency Key (疾風)

start

:Coordinador reenvía request\ncon mismo Idempotency-Key;

:UMA detecta key en\ncache Redis (TTL 24h);

if (¿Key existe en cache?) then (Sí)
    :UMA retorna respuesta\noriginal almacenada (HTTP 201);
    note right
      **RF-UMA-04-040**
      **ADR-API-006**
      Sin duplicación
    end note
    stop
else (No)
    :Continuar con flujo principal\n(nueva vinculación);
    stop
endif

@enduml
```

**Resultado:** Misma respuesta que el request original, sin duplicación.

---

### 5.6. Alternativa 6: Modo Dry-Run

**Condición de activación:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

```plantuml
@startuml UC04_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Modo Dry-Run (疾風)

start

:Actor incluye header\nX-Dry-Run: true;

:UMA ejecuta validaciones\ncompletas (pasos 1-10);

:UMA NO persiste datos\n(salta pasos 12-20);

:UMA NO emite eventos;

:UMA NO notifica a organismos;

:UMA retorna HTTP 200\ncon resultado de validación;

note right
  **RF-UMA-04-077**
  Útil para testing y preview
end note

stop

@enduml
```

**Resultado:** Validación completa sin efectos secundarios.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC04_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:Actor envía request\nsin token o token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)
    :UMA retorna HTTP 401\nAUTHENTICATION_REQUIRED;
    note right
      **RF-UMA-04-067**
      **RNF-UMA-04-029**
    end note
    
    :KIZUSHI loguea intento fallido;
    note right
      **RNF-UMA-04-034**
    end note
    
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos Adecuados

```plantuml
@startuml UC04_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos Adecuados (疾風)

start

:Actor autenticado pero sin permiso\n"uma:identificador:manage";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)
    :UMA retorna HTTP 403\nINSUFFICIENT_PERMISSIONS;
    note right
      **RF-UMA-04-068**
      **RNF-UMA-04-030**
    end note
    
    :KIZUSHI loguea intento;
    note right
      **RNF-UMA-04-034**
    end note
    
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.3. Excepción 3: Equino No Existe o No Está en Estado Activo

```plantuml
@startuml UC04_Exc_EquinoNoExiste
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Equino No Existe o No Activo (疾風)

start

:UMA busca equino por ID;

if (¿Equino existe?) then (No)
    :UMA retorna HTTP 404\nEQUINO_NOT_FOUND;
    note right
      **RF-UMA-04-064**
    end note
    stop
else (Sí)
endif

:UMA valida estado vital;

if (¿Estado es Activo?) then (No)
    :UMA retorna HTTP 409\nINVALID_STATE;
    note right
      **RF-UMA-04-064**
      **Excepción 3b**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.4. Excepción 4: Legal Hold Activo

```plantuml
@startuml UC04_Exc_LegalHoldActivo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Legal Hold Activo (疾風)

start

:UMA detecta Legal Hold activo;

:UMA consulta HOUSHI API;

if (¿Legal Hold activo?) then (Sí)
    :UMA retorna HTTP 403\nLEGAL_HOLD_ACTIVE;
    note right
      **RF-UMA-04-068**
      **RNF-UMA-04-034**
    end note
    
    :Mensaje: "Legal Hold activo.\nResuelva la denuncia primero";
    
    stop
else (No)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.5. Excepción 5: Formato de Identificador Inválido

```plantuml
@startuml UC04_Exc_FormatoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Formato de Identificador Inválido (疾風)

start

:Actor ingresa identificador;

:UMA valida formato según tipo;

switch (Tipo de identificador)
    case (Microchip)
        :Validar 15 dígitos numéricos;
        :Validar checksum Luhn;
        
        if (¿Válido?) then (No)
            :Retornar HTTP 400\nVALIDATION_ERROR;
            note right
              **RF-UMA-04-009**
              [REG: ISO 11784/11785]
            end note
            stop
        else (Sí)
            :Continuar con flujo principal;
            stop
        endif
    case (UELN)
        :Validar 15 caracteres alfanuméricos;
        :Validar estructura [País 3][Raza 3][Número 9];
        
        if (¿Válido?) then (No)
            :Retornar HTTP 400\nVALIDATION_ERROR;
            note right
              **RF-UMA-04-010**
              [REG: UELN Standard]
            end note
            stop
        else (Sí)
            :Continuar con flujo principal;
            stop
        endif
    case (RegistroSENASA)
        :Validar formato SEN-YYYY-NNNNN;
    case (RegistroFEI)
        :Validar formato FEI-XXX-NNNNN;
    case (RegistroStudBook)
        :Validar formato específico del Stud Book;
    case (NombreRegistrado)
        :Validar 1-100 caracteres alfanuméricos;
    case (Tattoo)
        :Validar formato alfanumérico;
    case (Otro)
        :Validar formato personalizado;
endswitch

@enduml
```

---

### 6.6. Excepción 6: Identificador Duplicado

```plantuml
@startuml UC04_Exc_Duplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Identificador Duplicado (疾風)

start

:UMA verifica unicidad global\ndel identificador;

if (¿Duplicado detectado?) then (Sí)
    :UMA retorna HTTP 409\nDUPLICATE_RESOURCE;
    note right
      **RF-UMA-04-065**
      **RNF-UMA-04-040**
    end note
    
    :UMA incluye existing_equino_id\nen response;
    
    :KIZUSHI loguea intento de duplicado;
    
    stop
else (No)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.7. Excepción 7: Organismo Externo no Responde

```plantuml
@startuml UC04_Exc_OrganismoNoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Organismo Externo no Responde (疾風)

start

:UMA intenta validar identificador\ncon organismo externo;

:Organismo externo retorna\ntimeout > 2000ms o error 5xx;

:Circuit breaker se abre\n(tras 5 fallos consecutivos);
note right
  **RNF-UMA-04-017**
  Resilience4j
end note

:UMA continúa con validación local;

:UMA flaggea identificador como\n"pending_verification";
note right
  **RF-UMA-04-006**
  **UC04.17 (Fallback Graceful)**
end note

:UMA programa re-verificación\nautomática en 24h;
note right
  **RF-UMA-04-016**
end note

:KIZUSHI loguea fallo de integración;

:Continuar con flujo principal;

stop

@enduml
```

---

### 6.8. Excepción 8: Desvinculación Insegura

```plantuml
@startuml UC04_Exc_DesvinculacionInsegura
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Desvinculación Insegura (疾風)

start

:Coordinador solicita desvinculación\nde identificador;

:UMA valida que el equino tiene\nal menos otro identificador verificado;

if (¿Hay otro ID verificado?) then (No)
    :UMA retorna HTTP 422\nUNSAFE_UNLINK;
    note right
      **RF-UMA-04-066**
      **RNF-UMA-04-040**
    end note
    
    :Mensaje: "No se puede desvincular\nel único identificador verificado";
    
    :UMA sugiere vincular nuevo\nidentificador primero;
    
    stop
else (Sí)
    :Continuar con flujo de desvinculación;
    stop
endif

@enduml
```

---

### 6.9. Excepción 9: Justificación de Desvinculación Insuficiente

```plantuml
@startuml UC04_Exc_JustificacionInsuficiente
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Justificación Insuficiente (疾風)

start

:Coordinador ingresa justificación\npara desvinculación;

:UMA valida longitud de justificación;

if (¿Justificación >= 50 chars?) then (No)
    :UMA retorna HTTP 400\nJUSTIFICACION_INSUFICIENTE;
    note right
      **RF-UMA-04-063**
      **RNF-UMA-04-041**
    end note
    
    :Mensaje: "La justificación debe tener\nal menos 50 caracteres";
    
    stop
else (Sí)
    :Continuar con flujo de desvinculación;
    stop
endif

@enduml
```

---

### 6.10. Excepción 10: KIZUSHI no Disponible

```plantuml
@startuml UC04_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — KIZUSHI no Disponible (疾風)

start

:UMA intenta sellar evento\nen KIZUSHI;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA bufferiza evento\nlocalmente (máx 1000 eventos);

:UMA retry con exponential\nbackoff (3 intentos);

if (¿Éxito tras retries?) then (No)
    :UMA envía evento a\nDead Letter Queue;
    
    :UMA alerta a SRE team\n(PagerDuty);
    
    :UMA retorna HTTP 202\nEVENT_PENDING;
    note right
      **RF-UMA-04-044**
      **RNF-UMA-04-019**
    end note
    
    stop
else (Sí)
    :Continuar con respuesta 201;
    stop
endif

@enduml
```

---

### 6.11. Excepción 11: SHUGO IAM no Disponible

```plantuml
@startuml UC04_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — SHUGO IAM no Disponible (疾風)

start

:UMA intenta validar\nautenticación con SHUGO;

:SHUGO retorna error 5xx\no timeout;

:UMA retorna HTTP 503\nSERVICE_UNAVAILABLE;

:UMA incluye header\nRetry-After: 60;

note right
  **RF-UMA-04-081**
  **RNF-UMA-04-013**
end note

stop

@enduml
```

---

### 6.12. Excepción 12: Base de Datos Falla

```plantuml
@startuml UC04_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Base de Datos Falla (疾風)

start

:UMA intenta persistir\nen transacción ACID;

:PostgreSQL retorna error\no timeout;

:UMA ejecuta rollback\ncompleto de transacción;
note right
  **RF-UMA-04-032**
  ACID guarantee
end note

:UMA retorna HTTP 500\nINTERNAL_ERROR;

:UMA alerta a SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  Sin side effects:
  - No identificador vinculado
  - No historial creado
  - No eventos emitidos
end note

stop

@enduml
```

---

### 6.13. Excepción 13: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC04_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Conflicto Concurrente (疾風)

start

:Dos coordinadores intentan\nvincular mismo identificador\nsimultáneamente;

:UMA detecta colisión en\ncampo version (optimistic locking);

:Database constraint UNIQUE\npreviene duplicado;

:Primer request tiene éxito\n(HTTP 201);

:Segundo request retorna\nHTTP 409 CONFLICT;

note right
  **RF-UMA-04-013**
  **RNF-UMA-04-040**
  Optimistic locking
end note

stop

@enduml
```

---

### 6.14. Excepción 14: Payload Demasiado Grande

```plantuml
@startuml UC04_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Payload Demasiado Grande (疾風)

start

:Actor envía request\ncon body > 1MB;

:API Gateway detecta\npayload excesivo;

:API Gateway retorna HTTP 413\nPAYLOAD_TOO_LARGE;

note right
  **RF-UMA-04-088**
  Límite 1MB
end note

stop

@enduml
```

---

### 6.15. Excepción 15: Content-Type Incorrecto

```plantuml
@startuml UC04_Exc_ContentType
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Content-Type Incorrecto (疾風)

start

:Actor envía request\ncon Content-Type incorrecto;

:API Gateway valida\nContent-Type;

if (¿Content-Type válido?) then (No)
    :API Gateway retorna HTTP 415\nUNSUPPORTED_MEDIA_TYPE;
    note right
      **RF-UMA-04-089**
      Solo application/json
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.16. Excepción 16: Cross-Tenant Attempt

```plantuml
@startuml UC04_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Cross-Tenant Attempt (疾風)

start

:Actor intenta gestionar identificadores\nde equino de otro tenant;

:UMA detecta mismatch\nentre actor.tenant_id y\nequino.tenant_id;

:UMA retorna HTTP 403\nCROSS_TENANT_FORBIDDEN;

:UMA alerta a CISO\n(posible ataque);

:KIZUSHI loguea intento\nde seguridad;

note right
  **RF-UMA-04-090**
  **RNF-UMA-04-039**
  BOLA prevention
end note

stop

@enduml
```

---

### 6.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC04_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC04 (疾風)

start

:Actor inicia gestión de identificador;

fork
    :Validar autenticación;
fork again
    :Validar permisos;
fork again
    :Validar equino existe;
fork again
    :Validar estado Activo;
fork again
    :Validar Legal Hold resuelto;
fork again
    :Validar formato identificador;
fork again
    :Verificar unicidad global;
fork again
    :Detectar duplicados fuzzy;
fork again
    :Verificar con organismo externo;
fork again
    :Persistir en BD;
fork again
    :Emitir eventos;
fork again
    :Sellar con PQC;
fork again
    :Notificar organismos;
end fork

if (¿Alguna excepción?) then (Sí)

    switch (Tipo de excepción)
        case (1: No autenticado)
            :Retornar 401;
        case (2: Sin permisos)
            :Retornar 403;
        case (3: Equino no existe/no Activo)
            :Retornar 404 o 409;
        case (4: Legal Hold activo)
            :Retornar 403;
        case (5: Formato inválido)
            :Retornar 400;
        case (6: Duplicado)
            :Retornar 409;
        case (7: Organismo no responde)
            :Fallback local + flag;
        case (8: Desvinculación insegura)
            :Retornar 422;
        case (9: Justificación insuficiente)
            :Retornar 400;
        case (10: KIZUSHI caído)
            :Buffer + retry → 202;
        case (11: SHUGO caído)
            :Retornar 503;
        case (12: BD falla)
            :Rollback → 500;
        case (13: Race condition)
            :Primer request wins → 409;
        case (14: Payload grande)
            :Retornar 413;
        case (15: Content-Type)
            :Retornar 415;
        case (16: Cross-tenant)
            :Retornar 403 + alert CISO;
    endswitch

    stop

else (No)

    :Continuar con flujo principal;
    :Retornar 201 Created;
    stop

endif

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC04 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 16 | Fin de flujos de excepción |
| **Action** | ▭ | ~55 | Actividades atómicas |
| **Decision/Merge** | ◇ | 12 | Gateways con condiciones |
| **Fork** | ▬ | 7 | Inicio de concurrencia |
| **Join** | ▬ | 7 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~25 | Paso de datos |
| **Note** | 📝 | ~30 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-029 | RNF-029 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-004 | RNF-030 |
| **A03** | Validar propietario | HITO | < 100ms | RF-005 | RNF-030 |
| **A04** | Validar existencia equino | UMA Engine | < 20ms | RF-003 | RNF-031 |
| **A05** | Validar estado Activo | UMA Engine | < 10ms | RF-003 | RNF-031 |
| **A06** | Validar Legal Hold | HITO | < 100ms | RF-009 | RNF-034 |
| **A07** | Validar formato identificador | UMA Engine | < 10ms | RF-009 a RF-015 | RNF-031 |
| **A08** | Verificar unicidad global | UMA Engine | < 20ms | RF-004 | RNF-017 |
| **A09** | Detectar duplicados fuzzy | UMA-05 | < 500ms | RF-071 a RF-073 | RNF-017 |
| **A10** | Verificar con SENASA | SENASA | < 2000ms | RF-005 | RNF-017, RNF-018 |
| **A11** | Verificar con Stud Book | Stud Book | < 2000ms | RF-005 | RNF-017, RNF-018 |
| **A12** | Verificar con FEI | FEI | < 2000ms | RF-005 | RNF-017, RNF-018 |
| **A13** | Crear identificador en BD | PostgreSQL | < 20ms | RF-001 | RNF-032 |
| **A14** | Crear entrada en historial | PostgreSQL | < 20ms | RF-031 | RNF-032 |
| **A15** | Incrementar version | PostgreSQL | < 10ms | RF-004 | RNF-040 |
| **A16** | Emitir evento IdentificadorVinculado | Kafka | < 20ms | RF-035 | RNF-018 |
| **A17** | Emitir evento IdentificadorVerificado | Kafka | < 20ms | RF-036 | RNF-018 |
| **A18** | Sellar con PQC + LTV | KIZUSHI | < 500ms | RF-045 a RF-050 | RNF-067 |
| **A19** | Notificar a SENASA | NOTIFY + SENASA | < 500ms | RF-052 | RNF-019 |
| **A20** | Notificar a Stud Book | NOTIFY + Stud Book | < 500ms | RF-052 | RNF-019 |
| **A21** | Notificar a FEI | NOTIFY + FEI | < 500ms | RF-052 | RNF-019 |
| **A22** | Actualizar perfil público | OMOTE | < 500ms | RF-057 | RNF-019 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-029 |
| **D02** | ¿Permisos OK? | RBAC + ABAC + ReBAC | Sí/No | RF-004 |
| **D03** | ¿Actor autorizado? | Propietario o permisos | Sí/No | RF-005 |
| **D04** | ¿Equino existe? | Database lookup | Sí/No | RF-003 |
| **D05** | ¿Estado es Activo? | State machine validation | Sí/No | RF-003 |
| **D06** | ¿Legal Hold activo? | HOUSHI validation | Sí/No | RF-009 |
| **D07** | ¿Formato válido? | ISO 11784/11785, UELN format | Sí/No | RF-009 a RF-015 |
| **D08** | ¿Identificador único? | Database uniqueness check | Sí/No | RF-004 |
| **D09** | ¿Duplicado fuzzy? | UMA-05 detection | Sí/No | RF-071 a RF-073 |
| **D10** | ¿API externa disponible? | Health check + circuit breaker | Sí/No | RF-005 |
| **D11** | ¿Transacción exitosa? | ACID commit | Sí/No | RF-032 |
| **D12** | ¿KIZUSHI disponible? | Health check | Sí/No | RF-050 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-029 | 1.4% |
| **A02 (Permisos)** | RF-004 | 1.4% |
| **A03 (Propietario)** | RF-005 | 1.4% |
| **A04 (Existencia)** | RF-003 | 1.4% |
| **A05 (Estado)** | RF-003 | 1.4% |
| **A06 (Legal Hold)** | RF-009 | 1.4% |
| **A07 (Formato)** | RF-009 a RF-015 | 9.6% |
| **A08 (Unicidad)** | RF-004 | 1.4% |
| **A09 (Duplicados fuzzy)** | RF-071 a RF-073 | 4.1% |
| **A10, A11, A12 (Verificación regulatoria)** | RF-005, RF-016 a RF-019 | 6.8% |
| **A13 (Crear identificador)** | RF-001 | 1.4% |
| **A14 (Historial)** | RF-031 | 1.4% |
| **A15 (Versionado)** | RF-004 | 1.4% |
| **A16, A17 (Eventos)** | RF-035 a RF-044 | 13.7% |
| **A18 (Sellado PQC)** | RF-045 a RF-051 | 9.6% |
| **A19, A20, A21 (Notificaciones)** | RF-052 a RF-057 | 8.2% |
| **A22 (Perfil público)** | RF-057 | 1.4% |
| **Flujos Alternativos** | RF-016, RF-017, RF-020 a RF-030, RF-040, RF-071 a RF-077 | 31.5% |
| **Flujos de Excepción** | RF-063 a RF-070, RF-080 a RF-090 | 38.4% |
| **TOTAL** | **73 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-041 | 100% |
| **Usabilidad** | RNF-042 a RNF-051 | 100% |
| **Mantenibilidad** | RNF-052 a RNF-060 | 100% |
| **Compliance** | RNF-061 a RNF-071 | 100% |
| **TOTAL** | **71 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Verificación regulatoria | SENASA + Stud Book + FEI | Todas completadas o timeout | RNF-018 |
| **F02** | Transacción ACID | Crear identificador + Historial + Version | Todas completadas | RNF-032 |
| **F03** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-067 |
| **F04** | Notificaciones | Propietario + Coordinador + SENASA + Stud Book + FEI | Todas completadas | RNF-019 |
| **F05** | Re-verificación periódica | Múltiples identificadores | Todas completadas | RNF-018 |
| **F06** | Actualización de datos | Versionado + Historial + Notificaciones | Todas completadas | RNF-032 |
| **F07** | Desvinculación | Soft delete + Historial + Notificaciones | Todas completadas | RNF-032 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Vinculación de identificador** | Transacción ACID completa | Consistencia fuerte requerida |
| **Actualización de datos** | Transacción ACID + optimistic locking | Prevenir race conditions |
| **Desvinculación** | Transacción ACID + validaciones estrictas | Seguridad e integridad |
| **Emisión de eventos** | Asíncrona con at-least-once | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | No bloquear al usuario |
| **Notificaciones** | Asíncrona best-effort | No crítica para el UC |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos coordinadores intentan vincular el mismo identificador simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(tipo, valor)` en tabla de identificadores
2. **Optimistic locking:** `version` field en Identificador
3. **Idempotency key:** `Idempotency-Key` header para reintentos seguros
4. **Distributed lock (opcional):** Redis lock para operaciones críticas

**Resultado:** Solo una vinculación tiene éxito, la segunda recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA |
|-----------|-----|-----|-----|-----|
| **A01: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms |
| **A03: Validar propietario** | 50ms | 90ms | 100ms | < 100ms |
| **A04: Validar existencia** | 10ms | 18ms | 20ms | < 20ms |
| **A05: Validar estado** | 5ms | 9ms | 10ms | < 10ms |
| **A06: Validar Legal Hold** | 50ms | 90ms | 100ms | < 100ms |
| **A07: Validar formato** | 5ms | 8ms | 10ms | < 10ms |
| **A08: Verificar unicidad** | 10ms | 18ms | 20ms | < 20ms |
| **A09: Detectar duplicados fuzzy** | 250ms | 450ms | 500ms | < 500ms |
| **A10: Verificar SENASA** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A11: Verificar Stud Book** | 1200ms | 1800ms | 2000ms | < 2000ms |
| **A12: Verificar FEI** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A13: Crear identificador** | 10ms | 18ms | 20ms | < 20ms |
| **A14: Crear historial** | 10ms | 18ms | 20ms | < 20ms |
| **A15: Incrementar version** | 5ms | 9ms | 10ms | < 10ms |
| **A16, A17: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms |
| **A18: Sellar PQC + LTV** | 300ms | 450ms | 500ms | < 500ms |
| **A19, A20, A21: Notificar** | 250ms | 450ms | 500ms | < 500ms |
| **A22: Actualizar perfil** | 200ms | 400ms | 500ms | < 500ms |
| **TOTAL (secuencial)** | 3800ms | 7500ms | 10000ms | < 10000ms |
| **TOTAL (con forks)** | 2000ms | 3500ms | 5000ms | < 5000ms |

### 10.2. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Forks paralelos** | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de autenticación** | -80% latencia A01 | SHUGO token cache |
| **Cache de propietario** | -90% latencia A03 | HITO cache |
| **Validaciones regulatorias en paralelo** | -50% latencia A10, A11, A12 | Fork SENASA + Stud Book + FEI |
| **Cache de validación regulatoria** | -80% latencia re-verificación | Redis cache (24h TTL) |
| **Persistencia en paralelo** | -20% latencia A13, A14, A15 | Batch inserts |
| **Emisión asíncrona** | No bloquea respuesta | Kafka producer async |
| **Sellado asíncrono** | No bloquea respuesta | Buffer + retry |
| **Notificaciones asíncronas** | No bloquea respuesta | NOTIFY event-driven |
| **Circuit breakers** | Previene cascading failures | Resilience4j |

### 10.3. Bottlenecks Potenciales

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Verificación SENASA/Stud Book/FEI** | APIs externas lentas | Circuit breaker + fallback local | Integration Lead |
| **Detección de duplicados fuzzy** | ML processing | Async + caching | ML Engineer |
| **Sellado PQC** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | Múltiples destinos | Batch notifications | Integration Lead |
| **Transacción ACID compleja** | 3 operaciones en paralelo | Optimistic locking | DBA Lead |

---

## 11. Consideraciones Regulatorias y de Compliance

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC04 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `MicrochipValidator` con validación estricta | Unit test |
| **UELN Standard** | Formato de UELN (15 caracteres alfanuméricos) | `UELNValidator` con validación estricta | Unit test |
| **W3C DID Core** | Gestión de DID para identificadores | DID en eventos y audit trail | Integration test |
| **Ley 14.346** | Trazabilidad completa de identificadores | Historial append-only + KIZUSHI audit | Compliance audit |
| **SENASA Res. 211/2019** | Validación oficial de microchips | SENASA API integration + fallback | Integration test |
| **GDPR Art. 25** | Privacy by design | Publication firewall + PII encryption | Privacy audit |
| **GDPR Art. 30** | Registro de actividades de tratamiento | Audit trail inmutable | Compliance audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Append-only tables + triggers | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |

### 11.2. Consideraciones de Audit Trail

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Vinculación de identificador** | ✅ Sí | Permanente | Auditores |
| **Verificación regulatoria** | ✅ Sí | Permanente | SENASA/Stud Book + Auditores |
| **Re-verificación** | ✅ Sí | Permanente | Auditores |
| **Actualización de datos** | ✅ Sí | Permanente | Auditores |
| **Desvinculación** | ✅ Sí | Permanente | Auditores + Legal |
| **Justificación de desvinculación** | ✅ Sí | Permanente | Auditores + Legal |
| **Detección de duplicados** | ✅ Sí | Permanente | Auditores |
| **Fallback regulatorio** | ✅ Sí | Permanente | Auditores |

### 11.3. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Microchip válido** | ✅ Cumplido | `MicrochipValidator` |
| **UELN Standard: UELN válido** | ✅ Cumplido | `UELNValidator` |
| **Ley 14.346: Trazabilidad completa** | ✅ Cumplido | Historial append-only |
| **SENASA Res. 211/2019: Validación oficial** | ✅ Cumplido | SENASA API integration |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Publication firewall |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | KIZUSHI audit trail |
| **GDPR Art. 32: Seguridad** | ✅ Cumplido | AES-256-GCM + TLS 1.3 + PQC |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en eventos |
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

| Actividad | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|--------|------|---------|-------|
| **A01** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-04-T-S-01 |
| **A02** | RF-004 | RNF-030 | — | SHUGO TORII | — | UMA-04-T-S-02 |
| **A03** | RF-005 | RNF-030 | — | HITO | — | UMA-04-T-I-01 |
| **A04** | RF-003 | RNF-031 | BR-UMA-019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **A05** | RF-003 | RNF-031 | BR-UMA-019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **A06** | RF-009 | RNF-034 | BR-UMA-040 | HOUSHI | — | UMA-04-T-S-03 |
| **A07** | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **A08** | RF-004 | RNF-017 | BR-UMA-022 | — | — | UMA-04-T-I-02 |
| **A09** | RF-071 a RF-073 | RNF-017 | BR-UMA-053 a BR-055 | UMA-05 | — | UMA-04-T-I-03 |
| **A10** | RF-005 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API | — | UMA-04-T-I-04 |
| **A11** | RF-005 | RNF-017, RNF-018 | UELN Standard | Stud Book API | — | UMA-04-T-I-05 |
| **A12** | RF-005 | RNF-017, RNF-018 | FEI Regulations | FEI API | — | UMA-04-T-I-06 |
| **A13** | RF-001 | RNF-032 | BR-UMA-019 | — | IdentificadorVinculado | UMA-04-T-I-07 |
| **A14** | RF-031 | RNF-032 | BR-UMA-043 | — | — | UMA-04-T-I-08 |
| **A15** | RF-004 | RNF-040 | BR-UMA-022 | — | — | UMA-04-T-I-09 |
| **A16** | RF-035 a RF-044 | RNF-018 | — | Kafka | IdentificadorVinculado | UMA-04-T-I-10 |
| **A17** | RF-036 | RNF-018 | — | Kafka | IdentificadorVerificado | UMA-04-T-I-11 |
| **A18** | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-12 |
| **A19** | RF-052 | RNF-019 | SENASA Res. 211/2019 | NOTIFY + SENASA | — | UMA-04-T-I-13 |
| **A20** | RF-052 | RNF-019 | UELN Standard | NOTIFY + Stud Book | — | UMA-04-T-I-14 |
| **A21** | RF-052 | RNF-019 | FEI Regulations | NOTIFY + FEI | — | UMA-04-T-I-15 |
| **A22** | RF-057 | RNF-019 | — | OMOTE | — | UMA-04-T-I-16 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC04-001: CRUD Completo con Restricciones de Seguridad

- **Estado**: ✅ Accepted
- **Contexto:** UC04 requiere operaciones CRUD completas sobre identificadores, pero con restricciones estrictas para mantener integridad (no desvincular único ID verificado, justificación obligatoria para desvinculación).
- **Decisión:** Modelar CRUD completo con validaciones específicas por operación y restricciones de seguridad.
- **Consecuencias:**
  - ✅ Flexibilidad de gestión post-regularización
  - ✅ Integridad de datos mantenida
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de enmienda para correcciones

### 13.2. ADR-AD-UC04-002: Validación de Formato por Tipo con Strategy Pattern

- **Estado**: ✅ Accepted
- **Contexto:** Cada tipo de identificador tiene un formato específico (ISO 11784/11785 para microchip, UELN standard, etc.).
- **Decisión:** Implementar validadores específicos por tipo con Strategy Pattern.
- **Consecuencias:**
  - ✅ Validación precisa por tipo
  - ✅ Fácil extensión a nuevos tipos
  - ✅ Compliance con estándares internacionales
  - ⚠️ Más código que mantener
  - ⚠️ Requiere actualización cuando cambian estándares
  - ⚠️ Necesita tests exhaustivos por tipo

### 13.3. ADR-AD-UC04-003: Re-verificación Periódica con Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores deben re-verificarse periódicamente para mantener su validez.
- **Decisión:** Implementar job programado cada 12 meses + re-verificación on-demand.
- **Consecuencias:**
  - ✅ Identificadores siempre actualizados
  - ✅ Detección temprana de problemas
  - ✅ Compliance regulatorio
  - ⚠️ Carga adicional en APIs externas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 13.4. ADR-AD-UC04-004: Historial Append-Only con Triggers de Prevención

- **Estado**: ✅ Accepted
- **Contexto:** El historial de identificadores debe ser inmutable para compliance.
- **Decisión:** Implementar tabla `historial_identificadores` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de BD
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Prevención de modificaciones maliciosas
  - ⚠️ Imposibilidad de corregir errores de datos
  - ⚠️ Requiere proceso formal de enmiendas
  - ⚠️ Necesita documentación clara de inmutabilidad

### 13.5. ADR-AD-UC04-005: Desvinculación Segura con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión:** Implementar desvinculación con validaciones estrictas: no único ID verificado, justificación obligatoria, soft delete.
- **Consecuencias:**
  - ✅ Prevención de desvinculaciones accidentales
  - ✅ Audit trail de justificaciones
  - ✅ Integridad de identidad mantenida
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

### 13.6. ADR-AD-UC04-006: Fallback Graceful para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta.
- **Decisión:** Implementar fallback graceful: si la API falla, continuar con validación local + flag `pending_verification`.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Vinculación no bloqueada
  - ⚠️ Posible vinculación sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.7. ADR-AD-UC04-007: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `identificadores`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 13.8. ADR-AD-UC04-008: Integración con UMA-05 para Detección de Duplicados Fuzzy

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Integrar con UMA-05 para detectar duplicados exactos y probables.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 13.9. ADR-AD-UC04-009: Notificación Automática a Organismos Externos

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en identificadores deben notificarse a los organismos certificadores.
- **Decisión:** Notificar automáticamente a SENASA, Stud Book y FEI según el tipo de identificador, con retry y DLQ si fallan.
- **Consecuencias:**
  - ✅ Registros oficiales actualizados
  - ✅ Compliance regulatorio
  - ✅ Trazabilidad completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están lentas
  - ⚠️ Requiere circuit breakers y fallbacks

### 13.10. ADR-AD-UC04-010: Mass Assignment Prevention con DTOs Estrictos

- **Estado**: ✅ Accepted
- **Contexto:** La actualización de identificadores debe prevenir inyección de campos no permitidos.
- **Decisión:** Implementar DTOs estrictos con `@JsonIgnore` en campos sensibles y validación de whitelist.
- **Consecuencias:**
  - ✅ Prevención de mass assignment attacks
  - ✅ Seguridad de datos mejorada
  - ✅ Compliance con OWASP API Security Top 10
  - ⚠️ Requiere mantenimiento de DTOs
  - ⚠️ Posible fricción si se necesitan nuevos campos
  - ⚠️ Necesita documentación clara de campos permitidos

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC04-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-AD-UC04-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-AD-UC04-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-AD-UC04-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-AD-UC04-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-AD-UC04-006** | Organismo externo no disponible | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-AD-UC04-007** | Detección de duplicados falsa positiva | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-AD-UC04-008** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-AD-UC04-009** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-AD-UC04-010** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-03) | Predecesor: equino debe estar en estado Activo |
| `04_Initial_Domain_Model.md` (UMA-04) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-04) | Estados de identificador |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Diseño final de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de actividades |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en sellado |
| `10_AI_Ethics_Standards.md` | ML en detección de duplicados |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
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

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~55 pasos, 12+ swimlanes, 7 forks, 12 decisiones), 6 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/regulatorias, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, FEI)
- **Anexo G:** Audit Trail Specification
- **Anexo H:** CRUD Operations Matrix
- **Anexo I:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo J:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo K:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo L:** Activity Diagram Best Practices (https://www.uml-diagrams.org/activity-diagrams.html)
- **Anexo M:** ISO 11784/11785 - Microchips de Animales
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo P:** FEI Regulations

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la gestión de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-04. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers, QA Leads, Legal Counsel y Compliance Officers.</i>
</div>