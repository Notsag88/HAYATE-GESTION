# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, QA Leads, Legal Counsel y auditores de procesos regulatorios  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019  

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

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-03: Regularizar Identidad Provisional** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la regularización de un equino NN a identificado, con énfasis en las particularidades únicas de este UC:

- **Migración atómica de DID** provisional (`did:hayate:nn:{uuid}`) a definitivo (`did:hayate:{uuid}`)
- **Validación regulatoria obligatoria** con SENASA (microchip) y Stud Book (UELN)
- **Resolución de Legal Hold** con validación de HOUSHI
- **Cancelación de alertas escalonadas** de regularización
- **Transición de estado vital** de `NN` a `Activo`
- **Notificaciones a múltiples stakeholders** regulatorios
- **Preservación de historial** de identidad provisional

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC03 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, UX, desarrollo, legal y QA
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (Ley 14.346, SENASA Res. 211/2019)
11. **Modelar transacciones atómicas** complejas (DID + estado + identificadores + alertas + Legal Hold)
12. **Documentar migración de identidad** con preservación de historial

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 12+ swimlanes (~45 pasos)
- ✅ **6 diagramas de flujos alternativos** (solo microchip, solo UELN, con genealogía, con documentos, idempotency, dry-run)
- ✅ **20 diagramas de flujos de excepción**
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
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-03) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe existir |
| `04_Initial_Domain_Model.md` (UMA-03) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-03) | **Complementa**: transición NN → Activo |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC03 |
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
| **AD10** | **Atomic Transaction** | Transacciones atómicas modeladas como critical regions |
| **AD11** | **Identity Migration** | Migración de DID con preservación de historial |
| **AD12** | **Traceability** | Cada actividad referenciada a requisitos |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Validar deadline de regularización` |
| **Decisión** | Pregunta con ¿? | `¿Deadline vigente?` |
| **Swimlane Actor** | Nombre del rol | `Coordinador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `KIZUSHI` |
| **Objeto** | Sustantivo con tipo | `DID_Definitivo : DID` |
| **Excepción** | Nombre del error | `DEADLINE_EXCEEDED` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, NOTIFY, HOUSHI, OMOTE |
| **🟣 Morado** | Sistemas externos regulatorios | SENASA, Stud Books |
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
[SLA: <300ms] [p50: 150ms] [p95: 280ms] [p99: 300ms]
```

### 3.4. Anotaciones Regulatorias

Cada actividad regulatoria incluye:

```
[REG: Ley/Resolución] [Compliance: Sí/No]
```

**Ejemplo:**

```
[REG: Ley 14.346 Art. 3] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC03_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal — UMA-03: Regularizar Identidad Provisional (疾風)

|🔵 Coordinador / Veterinario / Propietario|

start

:Seleccionar equino NN a regularizar;
note right
  **Trigger:**
  - Desde lista de equinos NN
  - O desde notificación de deadline
end note

|🟠 SHUGO IAM|

:Validar autenticación\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-03-041**
  **RNF-UMA-03-032**
  SLA: < 50ms
end note

if (¿Token válido?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-03-068**
    **Excepción 2a**
  end note
  stop

else (Sí)

  :Validar permisos\n(uma:equino:regularize);
  note right
    **RF-UMA-03-042**
    **RNF-UMA-03-033**
    SLA: < 50ms
  end note
endif

if (¿Permisos OK?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-03-069**
    **Excepción 3a**
  end note
  stop

else (Sí)
endif

|🟠 HITO|

:Validar que actor es propietario\no tiene permisos sobre el equino;
note right
  **RF-UMA-03-043**
  **RNF-UMA-03-033**
  SLA: < 100ms
end note

if (¿Actor autorizado?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 403\nNOT_AUTHORIZED_FOR_EQUINO;
  note right
    **Excepción 3b**
  end note
  stop

else (Sí)
endif

|🟢 UMA Engine|

:Validar que equino NN existe;
note right
  **RF-UMA-03-001**
  **UC03.1**
  SLA: < 20ms
end note

if (¿Equino existe?) then (No)

  :Retornar HTTP 404\nEQUINO_NN_NOT_FOUND;
  note right
    **RF-UMA-03-064**
    **Excepción 4a**
  end note
  stop

else (Sí)
endif

:Validar que equino está en estado vital NN;
note right
  **RF-UMA-03-002**
  **UC03.1**
  SLA: < 10ms
end note

if (¿Estado es NN?) then (No)

  :Retornar HTTP 409\nINVALID_STATE_TRANSITION;
  note right
    **RF-UMA-03-065**
    **Excepción 5a**
  end note
  stop

else (Sí)
endif

:Validar que deadline de regularización\nNO ha vencido (90 días);
note right
  **RF-UMA-03-003**
  **UC03.2**
  **REG: Ley 14.346**
  SLA: < 5ms
end note

if (¿Deadline vigente?) then (No)

  :Retornar HTTP 422\nDEADLINE_EXCEEDED;
  note right
    **RF-UMA-03-066**
    **Excepción 5b**
  end note
  
  :Notificar automáticamente a SENASA;
  note right
    **REG: SENASA Res. 211/2019**
    Notificación de incumplimiento
  end note
  
  :Loguear incumplimiento en KIZUSHI;
  note right
    **RNF-UMA-03-066**
    Audit trail regulatorio
  end note
  
  :Actualizar estado a "No Regularizado";
  note right
    **Estado especial para\nconsecuencias legales**
  end note
  
  stop

else (Sí)
endif

|🟠 HOUSHI|

:Validar si hay Legal Hold activo;
note right
  **RF-UMA-03-004**
  **UC03.3**
  SLA: < 2000ms
end note

if (¿Legal Hold activo?) then (Sí)

  :Validar con HOUSHI si denuncia\nfue archivada por autoridad;
  note right
    **RF-UMA-03-049**
    **UC03.11**
    **REG: Ley 14.346 Art. 5**
  end note
  
  if (¿Denuncia archivada?) then (No)
  
    |🟢 UMA Engine|
    :Retornar HTTP 403\nLEGAL_HOLD_ACTIVE;
    note right
      **RF-UMA-03-067**
      **Excepción 6a**
    end note
    stop
    
  else (Sí)
  
    |🟠 HOUSHI|
    :Resolver Legal Hold automáticamente;
    note right
      **RF-UMA-03-049**
      Desactivar Legal Hold
    end note
    
  endif

else (No)
endif

|🔵 Coordinador / Veterinario / Propietario|

:Ingresar identificadores\n(microchip y/o UELN);
note right
  **RF-UMA-03-008**
  Al menos uno obligatorio
end note

|🟢 UMA Engine|

:Validar formato de identificadores;
note right
  **RF-UMA-03-005 a RF-007**
  **UC03.4**
  SLA: < 10ms
end note

if (¿Formato válido?) then (No)

  :Retornar HTTP 400\nVALIDATION_ERROR;
  note right
    **RF-UMA-03-063**
    **Excepciones 8a, 8b**
  end note
  stop

else (Sí)
endif

fork
  :Verificar unicidad de microchip\n(si presente);
  note right
    **RF-UMA-03-010**
    **UC03.5**
    SLA: < 20ms
  end note
fork again
  :Verificar unicidad de UELN\n(si presente);
  note right
    **RF-UMA-03-011**
    **UC03.5**
    SLA: < 20ms
  end note
end fork

if (¿Duplicado detectado?) then (Sí)

  :Retornar HTTP 409\nDUPLICATE_RESOURCE;
  note right
    **RF-UMA-03-014**
    **Excepciones 9a, 9b**
  end note
  stop

else (No)
endif

fork
  :Validar microchip con SENASA API\n(si microchip presente);
  note right
    **RF-UMA-03-078**
    **UC03.6**
    **REG: SENASA Res. 211/2019**
    SLA: < 2000ms
    Circuit breaker: 5 fallos
  end note
fork again
  :Validar UELN con Stud Book API\n(si UELN presente);
  note right
    **RF-UMA-03-079**
    **UC03.7**
    SLA: < 2000ms
    Circuit breaker: 5 fallos
  end note
end fork

if (¿SENASA/Stud Book disponible?) then (No)

  :Continuar con validación local;
  note right
    **Fallback automático**
    Flag para verificación posterior
  end note
  
  :Flaggear identificador como\n"pendiente_verificacion";
  note right
    **RNF-UMA-03-020, RNF-021**
    Fallback graceful
  end note

else (Sí)
endif

|🔵 Coordinador / Veterinario / Propietario|

:Revisar resumen de regularización;

:Confirmar regularización;

|🟢 UMA Engine|

fork
  :Generar UUID v4 para DID definitivo;
  note right
    **RF-UMA-03-017**
    **UC03.8**
    SLA: < 1ms
  end note
fork again
  :Crear DID definitivo\ndid:hayate:{uuid};
  note right
    **RF-UMA-03-018**
    **UC03.8**
    **ADR-UMA-03-001**
    SLA: < 50ms
  end note
fork again
  :Crear DID Document W3C definitivo;
  note right
    **RF-UMA-03-020**
    Con claves Ed25519 + ML-DSA-65
  end note
fork again
  :Publicar DID definitivo en resolver;
  note right
    **RF-UMA-03-022**
    KIZUSHI DID Resolver
  end note
end fork

:Preservar DID provisional en historial;
note right
  **RF-UMA-03-005**
  **ADR-UMA-03-007**
  Trazabilidad completa
end note

fork
  :Vincular identificadores al equino;
  note right
    **RF-UMA-03-024**
    Microchip y/o UELN
  end note
fork again
  :Actualizar estado vital de NN a Activo;
  note right
    **RF-UMA-03-023**
    **UC03.9**
    **Transición atómica**
  end note
fork again
  :Incrementar versionado\n(version += 1);
  note right
    **RF-UMA-03-025**
    Optimistic locking
  end note
end fork

|🟠 KIZUSHI|

:Migrar DID provisional a definitivo\nen KIZUSHI WORM;
note right
  **RF-UMA-03-018**
  **UC03.8**
  Actualizar referencias
end note

|🟢 UMA Engine|

fork
  :Cancelar alertas de regularización\npendientes (30d, 7d, 0d, +7d);
  note right
    **RF-UMA-03-048**
    **UC03.10**
    **ADR-UMA-03-003**
    SLA: < 200ms
  end note
fork again
  :Resolver Legal Hold si aplica;
  note right
    **RF-UMA-03-049**
    **UC03.11**
    **ADR-UMA-03-004**
    Si denuncia archivada
  end note
end fork

|🟢 UMA Engine + PostgreSQL|

critical Transacción ACID Compleja
  :Iniciar transacción ACID;
  
  fork
    :Actualizar equino en uma.equinos\n(DID definitivo, estado Activo);
    note right
      **RF-UMA-03-026**
      **UC03.9**
    end note
  fork again
    :Insertar identificadores en\numa.identificadores;
    note right
      **RF-UMA-03-027**
      Microchip y/o UELN
    end note
  fork again
    :Actualizar propietario en\numa.propietarios;
    note right
      **RF-UMA-03-028**
      Verificación de propiedad
    end note
  fork again
    :Cancelar alertas en\numa.alertas_regularizacion;
    note right
      **RF-UMA-03-048**
      Marcar como canceladas
    end note
  fork again
    :Actualizar Legal Hold en\numa.denuncias_asociadas;
    note right
      **RF-UMA-03-049**
      Si aplica
    end note
  fork again
    :Insertar transición en\numa.historial_estados;
    note right
      **RF-UMA-03-004**
      NN → Activo con DID migration
    end note
  end fork
  
  :Commit transacción;
  note right
    **RF-UMA-03-032**
    Todo o nada
  end note
end critical

if (¿Transacción exitosa?) then (No)

  :Rollback completo;
  note right
    **RF-UMA-03-082**
    **Excepción 17a-DB**
  end note
  
  :Retornar HTTP 500\nINTERNAL_ERROR;
  
  :Alertar a SRE team;
  
  stop

else (Sí)
endif

|🟢 UMA Engine + Kafka|

:Emitir evento EquinoRegularizado\nen formato CloudEvents 1.0;
note right
  **RF-UMA-03-033**
  **UC03.12**
  Topic: uma.equinos.regularizados
  SLA: < 20ms (asíncrono)
end note

:Emitir evento DIDMigrado;
note right
  **RF-UMA-03-018**
  Topic: uma.dids.migrados
end note

if (¿Legal Hold resuelto?) then (Sí)

  :Emitir evento LegalHoldResuelto;
  note right
    **RF-UMA-03-049**
    Topic: uma.legal.resueltos
  end note

endif

:Emitir evento AlertasCanceladas;
note right
  **RF-UMA-03-048**
  Topic: uma.alertas.canceladas
end note

|🟠 KIZUSHI|

fork
  :Calcular hash SHA-512 del evento;
  note right
    **RF-UMA-03-041**
    **UC03.13**
    SLA: < 10ms
  end note
fork again
  :Firmar con Ed25519;
  note right
    **RF-UMA-03-042**
    SLA: < 5ms
  end note
fork again
  :Firmar con ML-DSA-65 (PQC);
  note right
    **RF-UMA-03-043**
    SLA: < 100ms
  end note
fork again
  :Obtener timestamp RFC 3161 de TSA;
  note right
    **RF-UMA-03-044**
    SLA: < 50ms
  end note
end fork

:Crear LTV Archive (RFC 3126);
note right
  **RF-UMA-03-045**
  SLA: < 100ms
end note

:Almacenar en KIZUSHI WORM\n(S3 Object Lock Compliance);
note right
  **RF-UMA-03-046**
  SLA: < 200ms
end note

if (¿KIZUSHI disponible?) then (No)

  :Buffer local del evento\n(máx 1000 eventos);
  :Retry con exponential backoff\n(3 intentos);
  note right
    **RF-UMA-03-080**
    **Excepción 27a**
  end note
  
  if (¿Éxito tras retries?) then (No)
  
    :Enviar a Dead Letter Queue;
    :Alertar a SRE team;
    :Retornar HTTP 202\nEVENT_PENDING;
    note right
      **RF-UMA-03-040**
      **Excepción 27b**
    end note
    stop
    
  else (Sí)
  
    :Continuar con respuesta 200;
    
  endif

else (Sí)

  :Continuar con respuesta 200;

endif

|🟠 NOTIFY|

fork
  :Notificar a propietario la\nregularización exitosa;
fork again
  :Notificar a coordinador la\nregularización exitosa;
fork again
  :Notificar a SENASA si hay microchip;
  note right
    **RF-UMA-03-052**
    **UC03.18**
    **REG: SENASA Res. 211/2019**
  end note
fork again
  :Notificar a Stud Book si hay UELN;
  note right
    **RF-UMA-03-053**
    **UC03.19**
  end note
end fork

|🟠 OMOTE|

:Actualizar perfil público del equino\ncon DID definitivo;
note right
  **RF-UMA-03-056**
  **UC03.15**
  SLA: < 500ms
end note

|🟢 UMA Engine|

:Construir EquinoRegularizadoResponse;
note right
  **RF-UMA-03-059**
  Incluye DID definitivo, historial
end note

:Agregar header Location\n/v1/equinos/{id};
note right
  **RF-UMA-03-058**
end note

:Agregar headers\nX-Hayate-Signature\nX-Hayate-PQC-Signature;
note right
  **RF-UMA-03-062**
end note

:Agregar X-Request-Id;
note right
  **RF-UMA-03-071**
end note

:Retornar HTTP 200 OK;
note right
  **RF-UMA-03-057**
  **RNF-UMA-03-001 a RNF-003**
end note

|🟢 UMA Engine|

:Incrementar métrica\nequinos_regularizados_total;
note right
  **POST-11**
  **RNF-UMA-03-056**
end note

:Loguear operación en\nKIZUSHI audit trail;
note right
  **POST-15**
  **RNF-UMA-03-066**
end note

|🔵 Coordinador / Veterinario / Propietario|

:Ver confirmación con DID definitivo;

:Opción de descargar\nPasaporte de Vida (VC);

:Opción de compartir perfil público;

stop

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-03 consta de **~45 pasos** distribuidos en **12+ swimlanes** (Coordinador/Veterinario/Propietario, SHUGO IAM, HITO, HOUSHI, UMA Engine, KIZUSHI, NOTIFY, OMOTE, SENASA, Stud Book, PostgreSQL, Kafka) con **8 forks de concurrencia** y **15 decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~45 |
| **Total de decisiones** | 15 |
| **Total de forks** | 8 |
| **Total de joins** | 8 |
| **Swimlanes** | 12+ |
| **Tiempo total estimado (p50)** | < 1500ms |
| **Tiempo total estimado (p95)** | < 3000ms |
| **Tiempo total estimado (p99)** | < 5000ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Coordinador/Veterinario/Propietario** | 5 | 11% |
| **SHUGO IAM** | 2 | 4% |
| **HITO** | 1 | 2% |
| **HOUSHI** | 2 | 4% |
| **UMA Engine** | 18 | 40% |
| **KIZUSHI** | 7 | 16% |
| **NOTIFY** | 1 | 2% |
| **OMOTE** | 1 | 2% |
| **SENASA** | 1 | 2% |
| **Stud Book** | 1 | 2% |
| **PostgreSQL** | 1 | 2% |
| **Kafka** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Regularización Solo con Microchip (sin UELN)

**Condición de activación:** El equino tiene microchip válido pero no UELN.

```plantuml
@startuml UC03_Alt_SoloMicrochip
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Regularización Solo con Microchip (疾風)

start

:Coordinador ingresa solo microchip;

:UMA valida formato de microchip;

if (¿Microchip válido?) then (Sí)

  :UMA omite validación con Stud Book;
  note right
    **RF-UMA-03-072**
    UELN es opcional
  end note
  
  :UMA continúa con validación SENASA;
  
  :UMA migra DID provisional a definitivo;
  
  :UMA actualiza estado vital a Activo;
  
  :UMA vincula solo microchip;
  
  :UMA notifica a SENASA;
  
  :UMA omite notificación a Stud Book;
  
  :Continuar con flujo principal;
  
else (No)

  :UMA retorna HTTP 400;
  stop
  
endif

stop

@enduml
```

**Resultado:** Equino regularizado solo con microchip. UELN puede agregarse posteriormente vía UMA-04.

---

### 5.2. Alternativa 2: Regularización Solo con UELN (sin Microchip)

**Condición de activación:** El equino tiene UELN válido pero no microchip.

```plantuml
@startuml UC03_Alt_SoloUELN
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Regularización Solo con UELN (疾風)

start

:Coordinador ingresa solo UELN;

:UMA valida formato de UELN;

if (¿UELN válido?) then (Sí)

  :UMA omite validación con SENASA;
  note right
    **RF-UMA-03-073**
    Microchip es opcional
  end note
  
  :UMA continúa con validación Stud Book;
  
  :UMA migra DID provisional a definitivo;
  
  :UMA actualiza estado vital a Activo;
  
  :UMA vincula solo UELN;
  
  :UMA omite notificación a SENASA;
  
  :UMA notifica a Stud Book;
  
  :Continuar con flujo principal;
  
else (No)

  :UMA retorna HTTP 400;
  stop
  
endif

stop

@enduml
```

**Resultado:** Equino regularizado solo con UELN. Microchip puede agregarse posteriormente vía UMA-04.

---

### 5.3. Alternativa 3: Regularización con Genealogía Completa

**Condición de activación:** El coordinador conoce padre/madre del equino y desea registrar genealogía durante la regularización.

```plantuml
@startuml UC03_Alt_Genealogia
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Regularización con Genealogía (疾風)

start

:Coordinador ingresa DIDs de padre y/o madre;

:UMA valida que DIDs de padres existen;

if (¿Padres existen?) then (Sí)

  :UMA calcula coeficiente de consanguinidad;
  
  if (¿Coeficiente < 0.25?) then (Sí)
  
    :UMA crea registro en uma.genealogias;
    note right
      **RF-UMA-03-074**
      **BR-UMA-022**
    end note
    
    :UMA vincula genealogía al equino;
    
    :Continuar con flujo principal;
    
  else (No)
  
    :UMA retorna HTTP 422;
    :Mensaje: "Coeficiente de consanguinidad\nexcede límite permitido (0.25)";
    stop
    
  endif
  
else (No)

  :UMA retorna HTTP 400;
  :Mensaje: "DIDs de padres no encontrados";
  stop
  
endif

stop

@enduml
```

**Resultado:** Equino regularizado con genealogía completa desde el inicio.

---

### 5.4. Alternativa 4: Regularización con Documentos Adicionales

**Condición de activación:** El coordinador tiene documentos (certificados, fotos adicionales) para adjuntar durante la regularización.

```plantuml
@startuml UC03_Alt_Documentos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Regularización con Documentos (疾風)

start

:Coordinador sube documentos adicionales;

:UMA valida formato y tamaño de cada documento;

if (¿Documentos válidos?) then (Sí)

  fork
    :UMA sanitiza EXIF de fotos adicionales;
  fork again
    :UMA calcula hash SHA-512 de cada documento;
  fork again
    :UMA almacena documentos en S3 WORM;
  fork again
    :UMA crea registros en uma.documentos;
  end fork
  
  :UMA vincula documentos al equino;
  note right
    **RF-UMA-03-075**
  end note
  
  :Continuar con flujo principal;
  
else (No)

  :UMA retorna HTTP 400;
  :Mensaje: "Documentos inválidos";
  stop
  
endif

stop

@enduml
```

**Resultado:** Equino regularizado con documentos adicionales adjuntos.

---

### 5.5. Alternativa 5: Idempotency Key (Reintento)

**Condición de activación:** El coordinador reenvía el mismo request con el mismo `Idempotency-Key` (ej: timeout de red).

```plantuml
@startuml UC03_Alt_Idempotency
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Idempotency Key (疾風)

start

:Coordinador reenvía request con\nmismo Idempotency-Key;

:UMA detecta key en cache Redis (TTL 24h);

if (¿Key existe en cache?) then (Sí)

  :UMA retorna respuesta original\nalmacenada (HTTP 200);
  note right
    **RF-UMA-03-076**
    **ADR-API-006**
    Sin duplicación
  end note
  stop
  
else (No)

  :Continuar con flujo principal\n(nueva regularización);
  stop
  
endif

@enduml
```

**Resultado:** Misma respuesta que el request original, sin duplicación.

---

### 5.6. Alternativa 6: Modo Dry-Run

**Condición de activación:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

```plantuml
@startuml UC03_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Modo Dry-Run (疾風)

start

:Actor incluye header X-Dry-Run: true;

:UMA ejecuta validaciones completas\n(pasos 1-11 del flujo principal);

:UMA NO migra DID (salta paso 12);

:UMA NO actualiza estado vital (salta paso 13);

:UMA NO vincula identificadores (salta paso 14);

:UMA NO cancela alertas (salta paso 15);

:UMA NO resuelve Legal Hold (salta paso 16);

:UMA NO persiste en BD (salta paso 17);

:UMA NO emite eventos (salta paso 18);

:UMA NO sella en KIZUSHI (salta paso 19);

:UMA NO notifica a stakeholders (salta paso 20);

:UMA retorna HTTP 200 con\nresultado de validación;

note right
  **RF-UMA-03-077**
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
@startuml UC03_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:Actor envía request sin token\no con token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)

  :UMA retorna HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-03-068**
    **RNF-UMA-03-032**
  end note
  
  :KIZUSHI loguea intento fallido;
  note right
    **RNF-UMA-03-037**
  end note
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Regularización

```plantuml
@startuml UC03_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Regularización (疾風)

start

:Actor autenticado pero sin permiso\n"uma:equino:regularize";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)

  :UMA retorna HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-03-069**
    **RNF-UMA-03-033**
  end note
  
  :KIZUSHI loguea intento;
  note right
    **RNF-UMA-03-037**
  end note
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.3. Excepción 3: Equino NN No Existe

```plantuml
@startuml UC03_Exc_EquinoNoExiste
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Equino NN No Existe (疾風)

start

:Actor proporciona ID de equino NN;

:UMA busca equino en BD;

if (¿Equino existe?) then (No)

  :UMA retorna HTTP 404\nEQUINO_NN_NOT_FOUND;
  note right
    **RF-UMA-03-064**
    **Excepción 4a**
  end note
  
  :KIZUSHI loguea intento;
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.4. Excepción 4: Equino No Está en Estado NN

```plantuml
@startuml UC03_Exc_EstadoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Equino No Está en Estado NN (疾風)

start

:UMA valida estado vital del equino;

if (¿Estado es NN?) then (No)

  :UMA retorna HTTP 409\nINVALID_STATE_TRANSITION;
  note right
    **RF-UMA-03-065**
    **Excepción 5a**
  end note
  
  :Mensaje: "El equino no está en estado NN";
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.5. Excepción 5: Deadline de Regularización Vencido

```plantuml
@startuml UC03_Exc_DeadlineVencido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Deadline de Regularización Vencido (疾風)

start

:UMA calcula fecha de deadline\n(fecha_registro + 90 días);

:UMA compara con fecha actual;

if (¿Deadline vigente?) then (No)

  :UMA retorna HTTP 422\nDEADLINE_EXCEEDED;
  note right
    **RF-UMA-03-066**
    **Excepción 5b**
    **REG: Ley 14.346**
  end note
  
  :UMA notifica automáticamente a SENASA;
  note right
    **REG: SENASA Res. 211/2019**
    Notificación de incumplimiento
  end note
  
  :UMA loguea incumplimiento en KIZUSHI;
  note right
    **RNF-UMA-03-066**
    Audit trail regulatorio
  end note
  
  :UMA actualiza estado a\n"No Regularizado";
  note right
    **Estado especial para\nconsecuencias legales**
  end note
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.6. Excepción 6: Legal Hold Activo sin Resolver

```plantuml
@startuml UC03_Exc_LegalHoldActivo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Legal Hold Activo sin Resolver (疾風)

start

:UMA detecta Legal Hold activo;

:UMA consulta HOUSHI API;

if (¿Denuncia archivada?) then (No)

  :UMA retorna HTTP 403\nLEGAL_HOLD_ACTIVE;
  note right
    **RF-UMA-03-067**
    **Excepción 6a**
    **REG: Ley 14.346 Art. 5**
  end note
  
  :Mensaje: "Legal Hold activo.\nResuelva la denuncia primero";
  
  stop
  
else (Sí)

  :UMA resuelve Legal Hold;
  
  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.7. Excepción 7: Microchip con Formato Inválido

```plantuml
@startuml UC03_Exc_MicrochipInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Microchip con Formato Inválido (疾風)

start

:Actor ingresa microchip;

:UMA valida formato (15 dígitos numéricos);

:UMA valida checksum Luhn;

if (¿Microchip válido?) then (No)

  :UMA retorna HTTP 400\nVALIDATION_ERROR;
  note right
    **RF-UMA-03-063**
    **Excepción 8a**
  end note
  
  :Mensaje: "El microchip debe tener\n15 dígitos numéricos";
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.8. Excepción 8: UELN con Formato Inválido

```plantuml
@startuml UC03_Exc_UELNInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — UELN con Formato Inválido (疾風)

start

:Actor ingresa UELN;

:UMA valida formato (15 caracteres alfanuméricos);

if (¿UELN válido?) then (No)

  :UMA retorna HTTP 400\nVALIDATION_ERROR;
  note right
    **RF-UMA-03-063**
    **Excepción 8b**
  end note
  
  :Mensaje: "UELN debe tener 15 caracteres:\n3 letras (país) + 3 alfanuméricos (raza)\n+ 9 dígitos (serial)";
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.9. Excepción 9: Microchip Duplicado

```plantuml
@startuml UC03_Exc_MicrochipDuplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Microchip Duplicado (疾風)

start

:UMA verifica unicidad de microchip;

if (¿Microchip único?) then (No)

  :UMA retorna HTTP 409\nDUPLICATE_RESOURCE;
  note right
    **RF-UMA-03-014**
    **Excepción 9a**
  end note
  
  :UMA incluye existing_equino_id\nen response;
  
  :KIZUSHI loguea intento de duplicado;
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.10. Excepción 10: UELN Duplicado

```plantuml
@startuml UC03_Exc_UELNDuplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — UELN Duplicado (疾風)

start

:UMA verifica unicidad de UELN;

if (¿UELN único?) then (No)

  :UMA retorna HTTP 409\nDUPLICATE_RESOURCE;
  note right
    **RF-UMA-03-014**
    **Excepción 9b**
  end note
  
  :UMA incluye existing_equino_id\nen response;
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.11. Excepción 11: SENASA API no Responde

```plantuml
@startuml UC03_Exc_SENASANoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — SENASA API no Responde (疾風)

start

:UMA intenta validar microchip\ncon SENASA API;

:SENASA API timeout > 2000ms\no retorna error 5xx;

:Circuit breaker se abre\n(tras 5 fallos consecutivos);
note right
  **RNF-UMA-03-018**
  **ADR-UMA-03-002**
end note

:UMA continúa con validación local;

:UMA flaggea microchip para\nverificación posterior;
note right
  **RF-UMA-03-078**
  **Excepción 10a**
end note

:KIZUSHI loguea fallo de integración;

:Continuar con flujo principal;
note right
  Regularización exitosa con flag
  pending_senasa_verification
end note

stop

@enduml
```

---

### 6.12. Excepción 12: Stud Book API no Responde

```plantuml
@startuml UC03_Exc_StudBookNoResponde
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Stud Book API no Responde (疾風)

start

:UMA intenta validar UELN\ncon Stud Book API;

:Stud Book API timeout > 2000ms\no retorna error 5xx;

:Circuit breaker se abre;

:UMA continúa con validación local;

:UMA flaggea UELN para\nverificación posterior;
note right
  **RF-UMA-03-079**
  **Excepción 11a**
end note

:Continuar con flujo principal;

stop

@enduml
```

---

### 6.13. Excepción 13: Migración de DID Falla

```plantuml
@startuml UC03_Exc_DIDMigrationFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Migración de DID Falla (疾風)

start

:UMA genera UUID v4 para DID definitivo;

:UMA crea DID definitivo;

:UMA verifica unicidad de DID definitivo;

if (¿DID único?) then (No)

  :UMA reintenta con nuevo UUID\n(máx 3 veces);
  note right
    **RF-UMA-03-083**
    **Excepción 14a**
  end note
  
  if (¿Éxito tras 3 retries?) then (No)
  
    :UMA retorna HTTP 500\nDID_MIGRATION_FAILED;
    
    :UMA alerta a SRE team;
    
    :KIZUSHI loguea incidente;
    
    stop
    
  else (Sí)
  
    :Continuar con flujo principal;
    stop
    
  endif
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.14. Excepción 14: Actualización de Estado Vital Falla

```plantuml
@startuml UC03_Exc_EstadoVitalFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Actualización de Estado Vital Falla (疾風)

start

:UMA intenta actualizar estado vital\nde NN a Activo;

:State machine validation;

if (¿Transición válida?) then (No)

  :UMA retorna HTTP 422\nINVALID_STATE_TRANSITION;
  note right
    **RF-UMA-03-084**
    **Excepción 17a**
  end note
  
  :Mensaje: "Transición de NN a Activo\nno permitida";
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.15. Excepción 15: Cancelación de Alertas Falla

```plantuml
@startuml UC03_Exc_CancelacionAlertasFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Cancelación de Alertas Falla (疾風)

start

:UMA intenta cancelar alertas\nde regularización pendientes;

:Alert Scheduler retorna error;

:UMA loguea error en KIZUSHI;

:UMA continúa con regularización;
note right
  **RF-UMA-03-085**
  **Excepción 18a**
  Alertas se cancelan en background
end note

:Alertas se cancelan asincrónicamente;

:Continuar con flujo principal;

stop

@enduml
```

---

### 6.16. Excepción 16: Resolución de Legal Hold Falla

```plantuml
@startuml UC03_Exc_LegalHoldFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Resolución de Legal Hold Falla (疾風)

start

:UMA intenta resolver Legal Hold;

:HOUSHI API timeout o error;

:Circuit breaker se abre;

:Legal Hold permanece activo;

:UMA retorna HTTP 202\nLEGAL_HOLD_PENDING;
note right
  **RF-UMA-03-086**
  **Excepción 19a**
end note

:UMA notifica a Legal Counsel;

:Continuar con regularización;
note right
  Legal Hold requiere resolución manual
end note

stop

@enduml
```

---

### 6.17. Excepción 17: KIZUSHI no Disponible

```plantuml
@startuml UC03_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 17 — KIZUSHI no Disponible (疾風)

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
    **RF-UMA-03-040**
    **Excepción 27a, 27b**
  end note
  
  stop
  
else (Sí)

  :Continuar con respuesta 200;
  stop
  
endif

@enduml
```

---

### 6.18. Excepción 18: SHUGO IAM no Disponible

```plantuml
@startuml UC03_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 18 — SHUGO IAM no Disponible (疾風)

start

:UMA intenta validar\nautenticación con SHUGO;

:SHUGO retorna error 5xx\no timeout;

:UMA retorna HTTP 503\nSERVICE_UNAVAILABLE;

:UMA incluye header\nRetry-After: 60;

note right
  **RF-UMA-03-081**
  **Excepción 2a-SH**
end note

stop

@enduml
```

---

### 6.19. Excepción 19: Base de Datos Falla

```plantuml
@startuml UC03_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 19 — Base de Datos Falla (疾風)

start

:UMA intenta actualizar equino\nen PostgreSQL;

:PostgreSQL retorna error\no timeout;

:UMA ejecuta rollback\ncompleto de transacción;
note right
  **RF-UMA-03-032**
  **Excepción 17a-DB**
  ACID guarantee
end note

:UMA retorna HTTP 500\nINTERNAL_ERROR;

:UMA alerta a SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  Sin side effects:
  - No DID migrado
  - No estado actualizado
  - No identificadores vinculados
end note

stop

@enduml
```

---

### 6.20. Excepción 20: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC03_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 20 — Conflicto Concurrente (疾風)

start

:Dos coordinadores intentan\nregularizar mismo equino NN\nsimultáneamente;

:UMA detecta colisión en\nactualización de estado;

:Database constraint UNIQUE\npreviene duplicado;

:Primer request tiene éxito\n(HTTP 200);

:Segundo request retorna\nHTTP 409 CONFLICT;

note right
  **RF-UMA-03-087**
  **Excepción 17a-CONC**
end note

stop

@enduml
```

---

### 6.21. Excepción 21: Payload Demasiado Grande

```plantuml
@startuml UC03_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 21 — Payload Demasiado Grande (疾風)

start

:Actor envía request\ncon body > 1MB;

:API Gateway detecta\npayload excesivo;

:API Gateway retorna HTTP 413\nPAYLOAD_TOO_LARGE;

note right
  **RF-UMA-03-088**
  **Excepción 7a-P**
end note

stop

@enduml
```

---

### 6.22. Excepción 22: Content-Type Incorrecto

```plantuml
@startuml UC03_Exc_ContentType
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 22 — Content-Type Incorrecto (疾風)

start

:Actor envía request\ncon Content-Type incorrecto;

:API Gateway valida\nContent-Type;

if (¿Content-Type válido?) then (No)

  :API Gateway retorna HTTP 415\nUNSUPPORTED_MEDIA_TYPE;
  note right
    **RF-UMA-03-089**
    **Excepción 7b-CT**
  end note
  
  stop
  
else (Sí)

  :Continuar con flujo principal;
  stop
  
endif

@enduml
```

---

### 6.23. Excepción 23: Cross-Tenant Attempt

```plantuml
@startuml UC03_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 23 — Cross-Tenant Attempt (疾風)

start

:Actor intenta regularizar equino NN\nde otro tenant;

:UMA detecta mismatch\nentre actor.tenant_id y\nequino.tenant_id;

:UMA retorna HTTP 403\nCROSS_TENANT_FORBIDDEN;

:UMA alerta a CISO\n(posible ataque);

:KIZUSHI loguea intento\nde seguridad;

note right
  **RF-UMA-03-090**
  **Excepción 3a-T**
end note

stop

@enduml
```

---

### 6.24. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC03_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UMA-03 (疾風)

start

:Actor inicia regularización;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar existencia equino NN;
fork again
  :Validar estado NN;
fork again
  :Validar deadline vigente;
fork again
  :Validar Legal Hold resuelto;
fork again
  :Validar formato identificadores;
fork again
  :Verificar unicidad identificadores;
fork again
  :Validar con SENASA/Stud Book;
fork again
  :Migrar DID provisional;
fork again
  :Actualizar estado vital;
fork again
  :Cancelar alertas;
fork again
  :Resolver Legal Hold;
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: Equino no existe)
      :Retornar 404;
    case (4: Estado inválido)
      :Retornar 409;
    case (5: Deadline vencido)
      :Retornar 422 + Notificar SENASA;
    case (6: Legal Hold activo)
      :Retornar 403;
    case (7: Microchip inválido)
      :Retornar 400;
    case (8: UELN inválido)
      :Retornar 400;
    case (9: Microchip duplicado)
      :Retornar 409;
    case (10: UELN duplicado)
      :Retornar 409;
    case (11: SENASA caído)
      :Fallback local + flag;
    case (12: Stud Book caído)
      :Fallback local + flag;
    case (13: DID migration falla)
      :Reintentar (máx 3);
    case (14: Estado vital falla)
      :Retornar 422;
    case (15: Alertas cancelación falla)
      :Continuar + async retry;
    case (16: Legal Hold resolución falla)
      :Retornar 202 + manual review;
    case (17: KIZUSHI caído)
      :Buffer + retry → 202;
    case (18: SHUGO caído)
      :Retornar 503;
    case (19: BD falla)
      :Rollback → 500;
    case (20: Race condition)
      :Primer request wins → 409;
    case (21: Payload grande)
      :Retornar 413;
    case (22: Content-Type)
      :Retornar 415;
    case (23: Cross-tenant)
      :Retornar 403 + alert CISO;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 200 OK;
  stop

endif

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC03 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 20 | Fin de flujos de excepción |
| **Action** | ▭ | ~45 | Actividades atómicas |
| **Decision/Merge** | ◇ | 15 | Gateways con condiciones |
| **Fork** | ▬ | 8 | Inicio de concurrencia |
| **Join** | ▬ | 8 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~25 | Paso de datos |
| **Note** | 📝 | ~35 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-041 | RNF-032 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-042 | RNF-033 |
| **A03** | Validar propietario | HITO | < 100ms | RF-043 | RNF-033 |
| **A04** | Validar existencia equino NN | UMA Engine | < 20ms | RF-001 | RNF-031 |
| **A05** | Validar estado NN | UMA Engine | < 10ms | RF-002 | RNF-031 |
| **A06** | Validar deadline | UMA Engine | < 5ms | RF-003 | RNF-031 |
| **A07** | Validar Legal Hold | HOUSHI | < 2000ms | RF-004 | RNF-034 |
| **A08** | Validar formato identificadores | UMA Engine | < 10ms | RF-005 a RF-007 | RNF-031 |
| **A09** | Verificar unicidad | UMA Engine | < 20ms | RF-010, RF-011 | RNF-017 |
| **A10** | Validar con SENASA | SENASA | < 2000ms | RF-078 | RNF-017, RNF-018 |
| **A11** | Validar con Stud Book | Stud Book | < 2000ms | RF-079 | RNF-017, RNF-018 |
| **A12** | Generar DID definitivo | UMA Engine | < 150ms | RF-017, RF-018 | RNF-021 |
| **A13** | Migrar DID provisional | KIZUSHI | < 200ms | RF-018 | RNF-067 |
| **A14** | Vincular identificadores | UMA Engine | < 50ms | RF-024 | RNF-032 |
| **A15** | Actualizar estado vital | UMA Engine | < 10ms | RF-023 | RNF-032 |
| **A16** | Cancelar alertas | NOTIFY | < 200ms | RF-048 | RNF-020 |
| **A17** | Resolver Legal Hold | HOUSHI | < 2000ms | RF-049 | RNF-034 |
| **A18** | Persistir en BD | PostgreSQL | < 80ms | RF-026 a RF-032 | RNF-014, RNF-032 |
| **A19** | Emitir eventos | UMA Engine + Kafka | < 20ms | RF-033 a RF-040 | RNF-018 |
| **A20** | Sellar con PQC + LTV | KIZUSHI | < 500ms | RF-041 a RF-047 | RNF-067 |
| **A21** | Notificar stakeholders | NOTIFY | < 500ms | RF-052 a RF-056 | RNF-019 |
| **A22** | Actualizar perfil público | OMOTE | < 500ms | RF-056 | RNF-019 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-041 |
| **D02** | ¿Permisos OK? | RBAC + ABAC + ReBAC | Sí/No | RF-042 |
| **D03** | ¿Actor autorizado? | Propietario o permisos | Sí/No | RF-043 |
| **D04** | ¿Equino existe? | Database lookup | Sí/No | RF-001 |
| **D05** | ¿Estado es NN? | State machine validation | Sí/No | RF-002 |
| **D06** | ¿Deadline vigente? | fecha_registro + 90 días > hoy | Sí/No | RF-003 |
| **D07** | ¿Legal Hold activo? | HOUSHI validation | Sí/No | RF-004 |
| **D08** | ¿Denuncia archivada? | HOUSHI API response | Sí/No | RF-049 |
| **D09** | ¿Formato identificadores válido? | ISO 11784/11785, UELN format | Sí/No | RF-005 a RF-007 |
| **D10** | ¿Identificadores únicos? | Database uniqueness check | Sí/No | RF-010, RF-011 |
| **D11** | ¿SENASA/Stud Book disponible? | Health check + circuit breaker | Sí/No | RF-078, RF-079 |
| **D12** | ¿DID único? | Database constraint | Sí/No | RF-017 |
| **D13** | ¿Transición de estado válida? | State machine rules | Sí/No | RF-023 |
| **D14** | ¿Transacción exitosa? | ACID commit | Sí/No | RF-032 |
| **D15** | ¿KIZUSHI disponible? | Health check | Sí/No | RF-046 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-041 | 1.1% |
| **A02 (Permisos)** | RF-042 | 1.1% |
| **A03 (Propietario)** | RF-043 | 1.1% |
| **A04 (Existencia)** | RF-001 | 1.1% |
| **A05 (Estado NN)** | RF-002 | 1.1% |
| **A06 (Deadline)** | RF-003 | 1.1% |
| **A07 (Legal Hold)** | RF-004 | 1.1% |
| **A08 (Formato IDs)** | RF-005 a RF-007 | 3.3% |
| **A09 (Unicidad)** | RF-010, RF-011 | 2.2% |
| **A10 (SENASA)** | RF-078 | 1.1% |
| **A11 (Stud Book)** | RF-079 | 1.1% |
| **A12 (Generar DID)** | RF-017, RF-018 | 2.2% |
| **A13 (Migrar DID)** | RF-018 | 1.1% |
| **A14 (Vincular IDs)** | RF-024 | 1.1% |
| **A15 (Actualizar estado)** | RF-023 | 1.1% |
| **A16 (Cancelar alertas)** | RF-048 | 1.1% |
| **A17 (Resolver Legal Hold)** | RF-049 | 1.1% |
| **A18 (Persistir)** | RF-026 a RF-032 | 7.8% |
| **A19 (Emitir eventos)** | RF-033 a RF-040 | 8.9% |
| **A20 (Sellar PQC)** | RF-041 a RF-047 | 7.8% |
| **A21 (Notificar)** | RF-052 a RF-056 | 5.6% |
| **A22 (Actualizar perfil)** | RF-056 | 1.1% |
| **Flujos Alternativos** | RF-072 a RF-077 | 6.7% |
| **Flujos de Excepción** | RF-063 a RF-090 | 31.1% |
| **TOTAL** | **90 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-013 | 100% |
| **Disponibilidad** | RNF-014 a RNF-023 | 100% |
| **Escalabilidad** | RNF-024 a RNF-029 | 100% |
| **Seguridad** | RNF-030 a RNF-040 | 100% |
| **Usabilidad** | RNF-041 a RNF-050 | 100% |
| **Mantenibilidad** | RNF-051 a RNF-059 | 100% |
| **Compliance** | RNF-060 a RNF-070 | 100% |
| **TOTAL** | **70 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Verificación de unicidad | Microchip + UELN | Ambas completadas | RNF-017 |
| **F02** | Validaciones externas | SENASA + Stud Book | Ambas completadas o timeout | RNF-018 |
| **F03** | Generación de identidad | UUID + DID + DID Document + Publish | Todas completadas | RNF-021 |
| **F04** | Actualización de equino | Vincular IDs + Actualizar estado + Versionado | Todas completadas | RNF-032 |
| **F05** | Cancelación de alertas y Legal Hold | Cancelar alertas + Resolver Legal Hold | Ambas completadas | RNF-020 |
| **F06** | Transacción ACID | 6 operaciones en paralelo | Todas completadas | RNF-032 |
| **F07** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-067 |
| **F08** | Notificaciones a stakeholders | Propietario + Coordinador + SENASA + Stud Book | Todas completadas | RNF-019 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Migración de DID + Estado + Identificadores** | Transacción ACID completa | Consistencia fuerte requerida |
| **Cancelación de alertas** | Asíncrona con at-least-once | Performance + resiliencia |
| **Resolución de Legal Hold** | Asíncrona con fallback manual | No bloquear regularización |
| **Emisión de eventos** | Asíncrona con buffer + retry | No bloquear respuesta |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | No bloquear respuesta |
| **Notificaciones a stakeholders** | Asíncrona best-effort | No crítica para el UC |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos coordinadores intentan regularizar el mismo equino NN simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(did_definitivo)` en tabla de equinos
2. **Optimistic locking:** `version` field en Equino
3. **State machine validation:** Solo permite transición NN → Activo una vez
4. **Idempotency key:** `Idempotency-Key` header para reintentos seguros

**Resultado:** Solo una regularización tiene éxito, la segunda recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA |
|-----------|-----|-----|-----|-----|
| **A01: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms |
| **A03: Validar propietario** | 50ms | 90ms | 100ms | < 100ms |
| **A04: Validar existencia** | 10ms | 18ms | 20ms | < 20ms |
| **A05: Validar estado NN** | 5ms | 9ms | 10ms | < 10ms |
| **A06: Validar deadline** | 2ms | 4ms | 5ms | < 5ms |
| **A07: Validar Legal Hold** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A08: Validar formato IDs** | 5ms | 8ms | 10ms | < 10ms |
| **A09: Verificar unicidad** | 10ms | 18ms | 20ms | < 20ms |
| **A10: Validar SENASA** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A11: Validar Stud Book** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A12: Generar DID** | 100ms | 130ms | 150ms | < 150ms |
| **A13: Migrar DID** | 150ms | 180ms | 200ms | < 200ms |
| **A14: Vincular IDs** | 30ms | 45ms | 50ms | < 50ms |
| **A15: Actualizar estado** | 5ms | 9ms | 10ms | < 10ms |
| **A16: Cancelar alertas** | 150ms | 180ms | 200ms | < 200ms |
| **A17: Resolver Legal Hold** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **A18: Persistir en BD** | 60ms | 75ms | 80ms | < 80ms |
| **A19: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms |
| **A20: Sellar PQC + LTV** | 300ms | 450ms | 500ms | < 500ms |
| **A21: Notificar stakeholders** | 300ms | 450ms | 500ms | < 500ms |
| **A22: Actualizar perfil** | 200ms | 400ms | 500ms | < 500ms |
| **TOTAL (secuencial)** | 4500ms | 8500ms | 10000ms | < 10000ms |
| **TOTAL (con forks)** | 2500ms | 4500ms | 6000ms | < 6000ms |

### 10.2. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Forks paralelos** | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de autenticación** | -80% latencia A01 | SHUGO token cache |
| **Cache de propietario** | -90% latencia A03 | HITO cache |
| **Validaciones en paralelo** | -50% latencia A10, A11 | Fork SENASA + Stud Book |
| **Generación en paralelo** | -30% latencia A12 | UUID + DID + Document en paralelo |
| **Transacción ACID optimizada** | -20% latencia A18 | Batch updates |
| **Emisión asíncrona** | No bloquea respuesta | Kafka producer async |
| **Sellado asíncrono** | No bloquea respuesta | Buffer + retry |
| **Notificaciones asíncronas** | No bloquea respuesta | NOTIFY event-driven |
| **Circuit breakers** | Previene cascading failures | SENASA/Stud Book fallbacks |

### 10.3. Bottlenecks Potenciales

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Validación Legal Hold (HOUSHI)** | API externa lenta | Circuit breaker + fallback manual | Integration Lead |
| **Validación SENASA** | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación Stud Book** | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Migración de DID** | KIZUSHI WORM storage | Async + buffer | SRE Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Transacción ACID compleja** | 6 operaciones en paralelo | Optimistic locking | DBA Lead |
| **Notificaciones a stakeholders** | Múltiples destinos | Batch notifications | Integration Lead |

---

## 11. Consideraciones Regulatorias y de Compliance

### 11.1. Cumplimiento de Ley 14.346 (Bienestar Animal)

| Requisito Legal | Implementación en UC03 | Verificación |
|-----------------|------------------------|--------------|
| **Art. 3: Identificación obligatoria** | Validación de microchip/UELN con SENASA/Stud Book | Integration test |
| **Art. 5: Denuncias de maltrato** | Legal Hold enforcement con HOUSHI | Legal audit |
| **Regularización en 90 días** | Deadline validation + alertas escalonadas | Compliance test |
| **Notificación a SENASA** | Automatic notification post-regularization | Integration test |
| **Trazabilidad completa** | KIZUSHI WORM + PQC + LTV | Audit trail verification |

### 11.2. Cumplimiento de SENASA Res. 211/2019

| Requisito SENASA | Implementación en UC03 | Verificación |
|------------------|------------------------|--------------|
| **Microchip ISO 11784/11785** | Format validation + checksum Luhn | Unit test |
| **Registro oficial** | SENASA API validation | Integration test |
| **Notificación de regularización** | Automatic notification | Integration test |
| **Trazabilidad de identificadores** | KIZUSHI audit trail | Audit verification |

### 11.3. Cumplimiento de GDPR Art. 25 (Privacy by Design)

| Requisito GDPR | Implementación en UC03 | Verificación |
|----------------|------------------------|--------------|
| **Data minimization** | Solo datos necesarios para regularización | Privacy audit |
| **Purpose limitation** | Datos solo para regularización | Consent validation |
| **Right to be forgotten** | Crypto-shredding support | DPO audit |
| **Audit trail** | KIZUSHI WORM + PQC | Compliance test |

### 11.4. Consideraciones de Legal Hold

| Aspecto | Implementación | Justificación |
|---------|----------------|---------------|
| **Activación automática** | Cuando se vincula denuncia | Protección de evidencia |
| **Resolución con HOUSHI** | Validación de denuncia archivada | Cumplimiento legal |
| **Bloqueo de operaciones** | No permite regularización si Legal Hold activo | Integridad legal |
| **Audit trail** | KIZUSHI logging de todas las operaciones con Legal Hold | Trazabilidad legal |
| **Fallback manual** | Si HOUSHI falla, retorna 202 con `LEGAL_HOLD_PENDING` | Resiliencia |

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
| **A01** | RF-041 | RNF-032 | — | SHUGO KAGI | — | UMA-03-T-S-01 |
| **A02** | RF-042 | RNF-033 | — | SHUGO TORII | — | UMA-03-T-S-02 |
| **A03** | RF-043 | RNF-033 | — | HITO | — | UMA-03-T-I-01 |
| **A04** | RF-001 | RNF-031 | BR-UMA-001 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-01 |
| **A05** | RF-002 | RNF-031 | BR-UMA-002 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-02 |
| **A06** | RF-003 | RNF-031 | BR-UMA-012 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-03 |
| **A07** | RF-004 | RNF-034 | BR-UMA-040 | HOUSHI | — | UMA-03-T-S-03 |
| **A08** | RF-005 a RF-007 | RNF-031 | BR-UMA-003, BR-004 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-04, U-05 |
| **A09** | RF-010, RF-011 | RNF-017 | BR-UMA-006, BR-007 | — | — | UMA-03-T-I-03, I-04 |
| **A10** | RF-078 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API | — | UMA-03-T-I-12 |
| **A11** | RF-079 | RNF-017, RNF-018 | — | Stud Book API | — | UMA-03-T-I-13 |
| **A12** | RF-017, RF-018 | RNF-021 | — | DID Resolver | — | UMA-03-T-U-08 |
| **A13** | RF-018 | RNF-067 | — | KIZUSHI | DIDMigrado | UMA-03-T-I-10 |
| **A14** | RF-024 | RNF-032 | BR-UMA-010 | — | — | UMA-03-T-I-01 |
| **A15** | RF-023 | RNF-032 | — | — | — | UMA-03-T-U-09 |
| **A16** | RF-048 | RNF-020 | BR-UMA-012 | NOTIFY | AlertasCanceladas | UMA-03-T-I-14 |
| **A17** | RF-049 | RNF-034 | BR-UMA-040 | HOUSHI | LegalHoldResuelto | UMA-03-T-S-04 |
| **A18** | RF-026 a RF-032 | RNF-014, RNF-032 | — | — | — | UMA-03-T-I-02 |
| **A19** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegularizado | UMA-03-T-I-08 |
| **A20** | RF-041 a RF-047 | RNF-067 | — | KIZUSHI | EventSealed | UMA-03-T-I-10 |
| **A21** | RF-052 a RF-056 | RNF-019 | — | NOTIFY, SENASA, Stud Book | — | UMA-03-T-I-12, I-13 |
| **A22** | RF-056 | RNF-019 | — | OMOTE | — | UMA-03-T-I-15 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC03-001: Transacción ACID Compleja para Migración de Identidad

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere actualizar múltiples entidades (equino, identificadores, propietario, alertas, Legal Hold, historial) de forma atómica.
- **Decisión:** Implementar todas las actualizaciones en una sola transacción ACID con 6 operaciones en paralelo.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático si falla
  - ✅ Sin estados intermedios inválidos
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 13.2. ADR-AD-UC03-002: Validación Regulatoria Obligatoria con Fallback

- **Estado**: ✅ Accepted
- **Contexto:** SENASA y Stud Book son validaciones regulatorias obligatorias, pero pueden fallar.
- **Decisión:** Hacer validaciones obligatorias con fallback a validación local + flag si APIs externas fallan.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.3. ADR-AD-UC03-003: Migración de DID como Operación Atómica

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo debe ser atómica con la actualización de estado vital para mantener consistencia.
- **Decisión:** Implementar migración de DID y actualización de estado vital en la misma transacción ACID.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Requiere KIZUSHI disponible
  - ⚠️ Posible contención en alta concurrencia

### 13.4. ADR-AD-UC03-004: Cancelación Automática de Alertas como Parte de la Transacción

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de regularización deben cancelarse automáticamente cuando el equino se regulariza.
- **Decisión:** Incluir cancelación de alertas como parte de la transacción ACID de regularización.
- **Consecuencias:**
  - ✅ No se envían alertas innecesarias
  - ✅ Limpieza automática del sistema
  - ✅ Consistencia con estado del equino
  - ⚠️ Requiere integración con Alert Scheduler
  - ⚠️ Posible fallo si Alert Scheduler está caído
  - ⚠️ Necesita logging de cancelación

### 13.5. ADR-AD-UC03-005: Resolución de Legal Hold con Validación de HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold solo puede resolverse si la denuncia fue archivada por autoridad competente.
- **Decisión:** Validar con HOUSHI API que la denuncia fue archivada antes de permitir la resolución de Legal Hold.
- **Consecuencias:**
  - ✅ Cumplimiento legal estricto
  - ✅ Protección de evidencia
  - ✅ Trazabilidad de resoluciones
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Posible bloqueo si HOUSHI está caído
  - ⚠️ Requiere coordinación con Legal Counsel

### 13.6. ADR-AD-UC03-006: Notificación Automática a SENASA y Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La regularización de un equino NN debe notificarse a los organismos oficiales para mantener registros actualizados.
- **Decisión:** Notificar automáticamente a SENASA (si hay microchip) y Stud Book (si hay UELN) como parte del flujo de regularización.
- **Consecuencias:**
  - ✅ Registros oficiales actualizados
  - ✅ Cumplimiento regulatorio
  - ✅ Trazabilidad completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están lentas
  - ⚠️ Requiere circuit breakers y fallbacks

### 13.7. ADR-AD-UC03-007: Preservación de DID Provisional en Historial

- **Estado**: ✅ Accepted
- **Contexto:** El DID provisional debe preservarse en el historial de transiciones para trazabilidad completa.
- **Decisión:** Almacenar el DID provisional en el campo `did_provisional_anterior` del historial de transiciones.
- **Consecuencias:**
  - ✅ Trazabilidad completa de identidad
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

### 13.8. ADR-AD-UC03-008: Forks Paralelos para Validaciones Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son independientes y pueden ejecutarse en paralelo.
- **Decisión:** Usar forks para ejecutar validaciones externas en paralelo.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en validaciones externas)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 13.9. ADR-AD-UC03-009: Forks Paralelos para Notificaciones a Stakeholders

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a propietario, coordinador, SENASA y Stud Book son independientes.
- **Decisión:** Usar forks para enviar notificaciones en paralelo.
- **Consecuencias:**
  - ✅ Reduce latencia total (-60% en notificaciones)
  - ✅ Mejor experiencia de usuario
  - ✅ Notificaciones más rápidas
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Requiere idempotency para retries
  - ⚠️ Necesita logging de cada notificación

### 13.10. ADR-AD-UC03-010: Manejo Graceful de Fallbacks Regulatorios

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones regulatorias con SENASA/Stud Book pueden fallar, pero la regularización no debe bloquearse completamente.
- **Decisión:** Implementar fallbacks graceful con flagging para verificación posterior.
- **Consecuencias:**
  - ✅ Regularización no bloqueada por fallos externos
  - ✅ Trazabilidad de validaciones pendientes
  - ✅ Job de reconciliación para verificaciones posteriores
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere monitoring de flags pendientes
  - ⚠️ Necesita SLA de reconciliación

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC03-001** | SENASA API cae durante regularización | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-AD-UC03-002** | Stud Book API cae durante regularización | 3 | 3 | 9 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-AD-UC03-003** | Migración de DID falla y deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-AD-UC03-004** | Legal Hold no se resuelve correctamente | 2 | 5 | 10 | Validación con HOUSHI + fallback manual | Legal Counsel |
| **RISK-AD-UC03-005** | Alertas no se cancelan después de regularización | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-AD-UC03-006** | Deadline vencido no se detecta correctamente | 2 | 4 | 8 | Validación de fecha + testing | QA Lead |
| **RISK-AD-UC03-007** | Identificadores duplicados no se detectan | 2 | 5 | 10 | Uniqueness check + database constraints | DBA Lead |
| **RISK-AD-UC03-008** | Notificación a SENASA/Stud Book falla | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-AD-UC03-009** | Perfil público no se actualiza en OMOTE | 2 | 3 | 6 | Retry + fallback manual | Integration Lead |
| **RISK-AD-UC03-010** | Race condition en regularización concurrente | 2 | 4 | 8 | Database constraints + optimistic locking | Architect |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-02) | Predecesor: equino NN debe existir |
| `04_Initial_Domain_Model.md` (UMA-03) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-03) | Transición NN → Activo |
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
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Migración de DID |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~45 pasos, 12+ swimlanes, 8 forks, 15 decisiones), 6 diagramas de flujos alternativos, 20 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/regulatorias, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (Ley 14.346, SENASA)
- **Anexo G:** Legal Hold Resolution Workflow
- **Anexo H:** DID Migration Algorithm Specification
- **Anexo I:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo J:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo K:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo L:** Activity Diagram Best Practices (https://www.uml-diagrams.org/activity-diagrams.html)
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** SENASA Resolución 211/2019 - Identificación Equina

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la regularización de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-03. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers, QA Leads y Legal Counsel.</i>
</div>