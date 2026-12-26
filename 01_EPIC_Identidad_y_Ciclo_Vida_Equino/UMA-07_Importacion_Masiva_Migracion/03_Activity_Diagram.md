# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, Data Architects, QA Leads, Legal Counsel, Compliance Officers y auditores de procesos de migración  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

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

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la importación masiva de datos legacy, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Procesamiento asíncrono** para grandes volúmenes
- **Progreso en tiempo real** con dashboard interactivo
- **Rollback transaccional** en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Logs detallados** con estadísticas y reportes exportables
- **Integración bidireccional** con UMA-03, UMA-04, UMA-05
- **Fallback graceful** a validación manual, notificación diferida, asignación local
- **Protección especial** para datos legacy (cifrado AES-256-GCM)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC07 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica (procesamiento batch, validaciones paralelas)
5. **Servir como contrato** entre negocio, desarrollo, legal y compliance
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
11. **Documentar compliance ético** (GDPR Art. 25 para datos legacy)
12. **Modelar integración bidireccional** con UMA-03, UMA-04, UMA-05
13. **Modelar fallbacks graceful** (validación manual, notificación diferida, asignación local)
14. **Modelar procesamiento asíncrono** con jobs en cola
15. **Modelar rollback transaccional** como estrategia de recovery
16. **Modelar protección especial** de datos legacy

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 15+ swimlanes (~60 pasos)
- ✅ **5 diagramas de flujos alternativos** (dry-run, incremental, custom transform, rollback, fallbacks)
- ✅ **10 diagramas de flujos de excepción**
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-07) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | **Integración bidireccional**: validación de padres, detección duplicados, asignación IDs |
| `04_Initial_Domain_Model.md` (UMA-07) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-07) | **Complementa**: estados de importación/progreso |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC07 |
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
| **AD10** | **Ethics Compliance** | Protección de datos legacy (GDPR Art. 25) |
| **AD11** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente |
| **AD12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **AD13** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola |
| **AD14** | **Rollback-Aware** | Estrategias de recovery modeladas |
| **AD15** | **Graceful Fallback** | Fallbacks graceful modelados explícitamente |
| **AD16** | **Bidirectional Integration** | Integración con UMA-03, UMA-04, UMA-05 |
| **AD17** | **Dry-Run Support** | Modo de prueba sin persistir cambios |
| **AD18** | **Custom Transformation** | Scripts configurables en sandbox |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Aceptar archivo legacy` |
| **Decisión** | Pregunta con ¿? | `¿Archivo válido?` |
| **Swimlane Actor** | Nombre del rol | `Data Migration Specialist`, `Administrador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `Job Scheduler` |
| **Objeto** | Sustantivo con tipo | `Importacion : Entity` |
| **Excepción** | Nombre del error | `ARCHIVO_INVALIDO` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | DMS, Admin |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, NOTIFY, UMA-03, UMA-04, UMA-05 |
| **🟣 Morado** | Sistemas externos legacy/regulatorios | Sistemas Legacy, SENASA, Stud Books |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | NOTIFY, Job Scheduler |
| **🟤 Marrón** | Legacy Data | Datos legacy, transformación |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <2000ms] [p50: 1000ms] [p95: 1800ms] [p99: 2000ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada actividad regulatoria/ética incluye:

```
[REG: Ley/Resolución] [ETH: GDPR Art. 25] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: GDPR Art. 25 - Legacy Data] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC07_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal — UMA-07: Importación Masiva de Equinos Legacy (疾風)

|🔵 Data Migration Specialist|

start

:Iniciar proceso de\nimportación masiva;
note right
  **Trigger:**
  - Archivo legacy disponible
  - DMS inicia wizard de importación
  - Permisos de importación validados
end note

:Subir archivo legacy\n(CSV/Excel/JSON/XML/propietario);

:Seleccionar formato\nde archivo;

:Configurar mapeo\nde campos (legacy → HAYATE);

:Configurar opciones\nde importación:
- Modo (completo/incremental)
- Dry-run (sí/no)
- Transformación custom (sí/no)
- Tamaño de lote;

|🟠 SHUGO IAM|

:Validar autenticación\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-07-029**
  **RNF-UMA-07-029**
  SLA: < 50ms
end note

if (¿Token válido?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-07-087**
    **Excepción 1**
  end note
  stop

else (Sí)

  :Validar permisos\n(uma:importacion:execute);
  note right
    **RF-UMA-07-030**
    **RNF-UMA-07-030**
    SLA: < 50ms
  end note
endif

if (¿Permisos OK?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-07-087**
    **Excepción 2**
  end note
  stop

else (Sí)
endif

|🟢 UMA Engine|

:Validar formato\nde archivo;
note right
  **RF-UMA-07-006**
  Validación de:
  - Extensión
  - MIME type
  - Magic bytes
  SLA: < 100ms
end note

if (¿Formato válido?) then (No)
  :Retornar HTTP 400\nFORMATO_INVALIDO;
  note right
    **RF-UMA-07-086**
    **Excepción 3**
  end note
  stop
else (Sí)
endif

:Validar tamaño\nde archivo (≤ 10GB);
note right
  **RF-UMA-07-007**
  SLA: < 50ms
end note

if (¿Tamaño válido?) then (No)
  :Retornar HTTP 400\nTAMAÑO_EXCEDIDO;
  note right
    **RF-UMA-07-086**
    **Excepción 4**
  end note
  stop
else (Sí)
endif

:Calcular checksum\nSHA-256 del archivo;
note right
  **RF-UMA-07-008**
  Para integridad
  SLA: < 500ms por GB
end note

:Almacenar archivo\ntemporalmente cifrado;
note right
  **RP-UMA-07-015**
  Cifrado AES-256-GCM
  para datos legacy
end note

:Parsear archivo\nsegún formato;
note right
  **RF-UMA-07-009**
  Parser específico por formato
  SLA: < 500ms por MB
end note

:Extraer datos\nestructurados;

:Validar estructura\nde datos;
note right
  **RF-UMA-07-010**
  Validación de:
  - Campos requeridos
  - Tipos de datos
  - Rangos
  SLA: < 200ms por 1000 registros
end note

if (¿Estructura válida?) then (No)
  :Retornar HTTP 400\nESTRUCTURA_INVALIDA;
  note right
    **RF-UMA-07-086**
    **Excepción 5**
  end note
  :Generar reporte\nde errores estructurales;
  stop
else (Sí)
endif

:Aplicar mapeo de campos\nconfigurado por DMS;
note right
  **RF-UMA-07-018**
  **RF-UMA-07-019**
  SLA: < 100ms por 1000 registros
end note

:Validar mapeo\nde campos;
note right
  **RF-UMA-07-005**
  Validación de:
  - Campos obligatorios mapeados
  - Tipos compatibles
  SLA: < 50ms
end note

if (¿Mapeo válido?) then (No)
  :Retornar HTTP 400\nMAPEO_INVALIDO;
  note right
    **RF-UMA-07-086**
    **Excepción 6**
  end note
  stop
else (Sí)
endif

:Transformar datos legacy\nal esquema HAYATE;
note right
  **RF-UMA-07-017**
  **RF-UMA-07-020**
  SLA: < 300ms por 1000 registros
end note

if (¿Transformación custom?) then (Sí)
  :Ejecutar script custom\nen sandbox seguro;
  note right
    **RF-UMA-07-020**
    Sandbox aislado
    SLA: < 500ms por 1000 registros
  end note
else (No)
endif

:Validar datos\ntransformados;
note right
  **RF-UMA-07-011**
  **RF-UMA-07-012**
  **RF-UMA-07-013**
  Validación de:
  - Tipos
  - Rangos
  - Unicidad
  SLA: < 200ms por 1000 registros
end note

:Generar reporte\nde validación;
note right
  **RF-UMA-07-014**
  Incluye:
  - Errores críticos
  - Advertencias
  - Estadísticas
end note

|🔵 Data Migration Specialist|

:Revisar reporte\nde validación;

if (¿Hay errores críticos?) then (Sí)
  :Corregir errores\nen archivo legacy;
  :Re-subir archivo;
  note right
    Ciclo de corrección
  end note
  stop
else (No)
endif

if (¿Modo dry-run?) then (Sí)
  :Ejecutar simulación\nsin persistir cambios;
  note right
    **UC07.21 (Dry-Run)**
    Ejecuta toda la lógica
    sin persistir
  end note
  
  :Generar reporte\nde simulación;
  
  :Retornar HTTP 200\ncon reporte de simulación;
  
  stop
else (No)
endif

:Confirmar importación;

|🟢 UMA Engine|

:Crear job de importación\nasíncrono;
note right
  **RF-UMA-07-039**
  Job en cola (Kafka/Bull)
  SLA: < 100ms
end note

|🟠 Job Scheduler|

:Retornar HTTP 202\ncon job_id;

:Programar ejecución\ndel job;

|🟢 UMA Engine|

:Iniciar procesamiento\nasíncrono;
note right
  **RF-UMA-07-040**
  Procesamiento por lotes
end note

:Procesar primer lote\nde registros (batch);

|🟠 UMA-05|

:Detectar duplicados\nen lote (bulk);
note right
  **RF-UMA-07-025**
  **RF-UMA-07-026**
  Integración con UMA-05
  SLA: < 100ms por registro
end note

if (¿Duplicados detectados\n> 50%?) then (Sí)
  |🟢 UMA Engine|
  :Pausar importación;
  :Generar lista de\nduplicados pendientes;
  :Notificar a DMS;
  note right
    **RF-UMA-07-031**
    Pausa por alta tasa
    de duplicados
  end note
  stop
else (No)
  
  if (¿Duplicados detectados\n< 50%?) then (Sí)
    :Marcar registros\nduplicados;
    :Generar reporte\nde duplicados;
    note right
      **RF-UMA-07-029**
    end note
  else (No)
  endif
  
endif

|🟠 UMA-04|

:Asignar identificadores\nen lote (UELN, DID, código caso);
note right
  **RF-UMA-07-032**
  **RF-UMA-07-033**
  Integración con UMA-04
  SLA: < 50ms por registro
end note

if (¿UMA-04 disponible?) then (No)
  |🟢 UMA Engine|
  :Activar fallback\na asignación local;
  note right
    **RF-UMA-07-038**
    **UC07.30 (Fallback)**
    Asignación local de IDs
  end note
  
  :Asignar IDs localmente;
  
  :Marcar para sincronización\nposterior con UMA-04;
else (Sí)
endif

|🟢 UMA Engine|

:Persistir lote\nde registros en BD;
note right
  **RF-UMA-07-047**
  Transacción ACID
  SLA: < 80ms por lote
end note

:Actualizar progreso\nen dashboard;
note right
  **RF-UMA-07-042**
  Progreso en tiempo real
end note

:Crear entrada\nen audit trail;
note right
  **RF-UMA-07-067**
  Audit trail inmutable
  SLA: < 200ms
end note

|🔵 Administrador|

:Monitorear progreso\nen dashboard interactivo;

|🟢 UMA Engine|

:¿Más lotes por procesar?;

if (¿Más lotes?) then (Sí)
  :Procesar siguiente lote;
  note right
    Bucle de procesamiento
    por lotes
  end note
else (No)
endif

|🟠 UMA-11|

:Registrar genealogía\nde equinos importados;
note right
  **RF-UMA-07-061**
  Integración con UMA-11
  SLA: < 500ms
end note

|🟠 UMA-03|

:Marcar equinos importados\npara regularización posterior;
note right
  **RF-UMA-07-062**
  Integración con UMA-03
  SLA: < 500ms
end note

|🟢 UMA Engine|

:Emitir eventos\nde dominio;
note right
  **RF-UMA-07-073**
  **RF-UMA-07-074**
  - ImportacionIniciada
  - ImportacionCompletada
  - DuplicadoDetectado
  - IdentificadorAsignado
  SLA: < 20ms (async)
end note

:Sellar eventos\ncon PQC + LTV;
note right
  **RF-UMA-07-075**
  - Ed25519 (firma clásica)
  - ML-DSA-65 (firma PQC)
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  SLA: < 500ms
end note

fork

  |🟠 NOTIFY|
  :Notificar al DMS;
  note right
    **RF-UMA-07-041**
    Email + Push
    SLA: < 500ms
  end note

fork again

  :Notificar al Admin;
  note right
    **RF-UMA-07-042**
    Email + Push
    SLA: < 500ms
  end note

fork again

  |🟣 SENASA|
  :Notificar importación\na SENASA;
  note right
    **RF-UMA-07-039**
    SENASA Res. 211/2019
    SLA: < 2000ms
  end note

  if (¿SENASA disponible?) then (No)

    |🟢 UMA Engine|
    :Crear job para notificación\ndiferida;
    note right
      **RF-UMA-07-043**
      **UC07.30 (Fallback)**
      Circuit breaker se abre
    end note

    :Reintentar con exponential\nbackoff (5 intentos);

  else (Sí)
    :Confirmación de recepción;
  endif

fork again

  |🟣 Stud Books|
  :Notificar importación\na stud books;
  note right
    **RF-UMA-07-040**
    SLA: < 2000ms
  end note

end fork

|🟢 UMA Engine|

:Generar reporte\nestadístico final;
note right
  **RF-UMA-07-056**
  **RF-UMA-07-057**
  **RF-UMA-07-058**
  **RF-UMA-07-059**
  Incluye:
  - Total procesados
  - Exitosos
  - Fallidos
  - Duplicados
  - Tiempo total
end note

:Retornar HTTP 200 OK\ncon reporte final;
note right
  **RF-UMA-07-084**
  Incluye job_id, reporte,
  estadísticas
end note

:Incrementar métricas;

:Loguear operación\nen KIZUSHI audit trail;
note right
  **RF-UMA-07-067**
  SLA: < 50ms
end note

|🔵 Data Migration Specialist|

:Recibe confirmación\ncon reporte final;

|🔵 Administrador|

:Consulta reporte\nestadístico;

stop

note right of UMA-05
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Procesamiento en bulk
  - Fallback a detección local
  - Pausa si > 50% duplicados
end note

note right of UMA-04
  **Asignación de IDs:**
  - Integración con UMA-04
  - UELN + DID + código caso
  - Fallback a asignación local
end note

note right of UMA-03
  **Regularización Posterior:**
  - Integración con UMA-03
  - Marcado para regularización
  - Proceso asíncrono
end note

note right of UMA Engine
  **Procesamiento Asíncrono:**
  - Jobs en cola (Kafka/Bull)
  - Dashboard de progreso
  - Pausar/reanudar/cancelar
  - Rollback transaccional
end note

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-07 consta de **~60 pasos** distribuidos en **15+ swimlanes** (DMS, Admin, SHUGO IAM, UMA Engine, UMA-03, UMA-04, UMA-05, Job Scheduler, SENASA, Stud Books, NOTIFY, KIZUSHI) con **4 forks de concurrencia** y **20+ decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~60 |
| **Total de decisiones** | 20+ |
| **Total de forks** | 4 |
| **Total de joins** | 4 |
| **Swimlanes** | 15+ |
| **Tiempo total estimado (p50)** | Variable (depende del volumen) |
| **Tiempo total estimado (p95)** | < 2000ms por 1000 registros |
| **Tiempo total estimado (p99)** | < 3500ms por 1000 registros |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **DMS** | 8 | 13% |
| **Admin** | 2 | 3% |
| **SHUGO IAM** | 2 | 3% |
| **UMA Engine** | 25 | 42% |
| **UMA-03** | 1 | 2% |
| **UMA-04** | 1 | 2% |
| **UMA-05** | 1 | 2% |
| **UMA-11** | 1 | 2% |
| **Job Scheduler** | 2 | 3% |
| **SENASA** | 1 | 2% |
| **Stud Books** | 1 | 2% |
| **NOTIFY** | 1 | 2% |
| **KIZUSHI** | 2 | 3% |
| **Sistemas Legacy** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Importación con Dry-Run (Prueba sin Persistir)

**Condición de activación:** DMS selecciona modo "Dry-Run".

```plantuml
@startuml UC07_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Importación con Dry-Run (疾風)

start

:DMS inicia importación\nen modo dry-run;

:UMA Engine valida\nautenticación y permisos;

:UMA Engine valida\nformato y tamaño;

:UMA Engine parsea archivo;

:DMS configura mapeo\nde campos;

:UMA Engine valida mapeo;

:UMA Engine transforma\ndatos legacy;

:UMA Engine ejecuta\ntoda la lógica de importación:
- Validación de datos
- Detección de duplicados (UMA-05)
- Asignación de IDs (UMA-04)
- Transformación custom (si aplica);

note right
  **UC07.21 (Dry-Run)**
  Toda la lógica se ejecuta
  pero NO se persisten cambios
end note

:UMA Engine genera\nreporte de simulación;
note right
  Incluye:
  - Registros que serían importados
  - Errores detectados
  - Advertencias
  - Estadísticas estimadas
end note

:UMA Engine retorna\nHTTP 200 OK\ncon reporte de simulación;

:DMS revisa reporte\nde simulación;

if (¿Reporte satisfactorio?) then (Sí)
  :DMS confirma importación real;
  :Continuar con flujo principal;
else (No)
  :DMS corrige archivo\no configuración;
  :Re-ejecutar dry-run;
endif

stop

@enduml
```

**Resultado:** Reporte de simulación generado, sin cambios persistidos.

---

### 5.2. Alternativa 2: Importación Incremental

**Condición de activación:** DMS selecciona modo "Incremental".

```plantuml
@startuml UC07_Alt_Incremental
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Importación Incremental (疾風)

start

:DMS inicia importación\nen modo incremental;

:UMA Engine valida\nautenticación y permisos;

:UMA Engine valida\nformato y tamaño;

:UMA Engine parsea archivo;

:UMA Engine aplica marca\nde tiempo de última importación;
note right
  **UC07.22 (Incremental)**
  Solo importa registros
  nuevos o modificados
end note

:UMA Engine filtra\nregistros ya existentes;

:UMA Engine procesa\nsolo registros nuevos;

:Continuar con flujo\nprincipal desde detección\nde duplicados;

stop

@enduml
```

**Resultado:** Solo registros nuevos importados, reducción de tiempo de procesamiento.

---

### 5.3. Alternativa 3: Transformación Custom con Script

**Condición de activación:** DMS configura transformación custom.

```plantuml
@startuml UC07_Alt_CustomTransform
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Transformación Custom (疾風)

start

:DMS configura script\ncustom de transformación;

:UMA Engine valida script\nen sandbox seguro;
note right
  **UC07.23 (Custom Transform)**
  Sandbox aislado
  Validación de seguridad
end note

if (¿Script válido?) then (No)
  :Retornar HTTP 400\nSCRIPT_INVALIDO;
  stop
else (Sí)
endif

:UMA Engine aplica\ntransformación custom\ndurante procesamiento;

:UMA Engine ejecuta script\npor cada lote de registros;

:UMA Engine valida\nresultados de transformación;

:Continuar con flujo\nprincipal desde validación;

stop

@enduml
```

**Resultado:** Datos transformados con lógica custom, validados en sandbox.

---

### 5.4. Alternativa 4: Rollback Transaccional

**Condición de activación:** Error crítico durante importación.

```plantuml
@startuml UC07_Alt_Rollback
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Rollback Transaccional (疾風)

start

:UMA Engine detecta\nerror crítico;
note right
  Ejemplos:
  - Error de BD
  - Violación de constraint
  - Error de integridad
end note

:UMA Engine ejecuta\nrollback completo;
note right
  **UC07.24 (Rollback)**
  Transacción ACID
  Reversión completa
end note

:UMA Engine revierte\ntodos los cambios;

:UMA Engine loguea\nrollback en audit trail;

:UMA Engine notifica\na DMS y Admin;

:UMA Engine retorna\nHTTP 500 Internal Error\ncon detalles del rollback;

:Admin decide:\n- Reintentar importación
- Corregir datos
- Cancelar importación;

stop

@enduml
```

**Resultado:** Sistema en estado original, sin cambios persistidos, audit trail del rollback.

---

### 5.5. Alternativa 5: Resolución Manual de Duplicados

**Condición de activación:** Duplicados detectados requieren intervención manual.

```plantuml
@startuml UC07_Alt_ResolucionManual
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Resolución Manual de Duplicados (疾風)

start

:UMA-05 detecta\nduplicados en lote;

:UMA Engine pausa\nimportación;

:UMA Engine genera\nlista de duplicados pendientes;
note right
  **UC07.27 (Resolución Manual)**
  Lista detallada con:
  - Registros duplicados
  - Sugerencias de resolución
  - Conflictos detectados
end note

:UMA Engine notifica\na DMS;

:DMS revisa lista\nde duplicados;

:DMS resuelve duplicados\nmanualmente:
- Fusionar registros
- Descartar duplicados
- Mantener ambos con IDs diferentes;

:DMS aprueba continuar\nimportación;

:UMA Engine retoma\nprocesamiento;

:Continuar con flujo\nprincipal;

stop

@enduml
```

**Resultado:** Duplicados resueltos manualmente, importación continúa.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC07_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:DMS/ Admin envía request\nde importación\nsin token o con token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)
  :UMA Engine retorna\nHTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-07-087**
    **RNF-UMA-07-029**
  end note
  
  :KIZUSHI loguea\nintento fallido;
  note right
    **RNF-UMA-07-033**
  end note
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Importación

```plantuml
@startuml UC07_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Importación (疾風)

start

:Actor autenticado pero\nsin permiso "uma:importacion:execute";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)
  :UMA Engine retorna\nHTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-07-087**
    **RNF-UMA-07-030**
  end note
  
  :KIZUSHI loguea intento;
  note right
    **RNF-UMA-07-033**
  end note
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.3. Excepción 3: Archivo Inválido

```plantuml
@startuml UC07_Exc_ArchivoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Archivo Inválido (疾風)

start

:DMS sube archivo legacy;

:UMA Engine valida\nformato de archivo;

switch (Tipo de error)
  case (Formato no soportado)
    :Retornar HTTP 400\nFORMATO_NO_SOPORTADO;
    note right
      **RF-UMA-07-086**
    end note
  case (Archivo corrupto)
    :Retornar HTTP 400\nARCHIVO_CORRUPTO;
  case (Checksum inválido)
    :Retornar HTTP 400\nCHECKSUM_INVALIDO;
  case (Tamaño > 10GB)
    :Retornar HTTP 400\nTAMAÑO_EXCEDIDO;
endswitch

:KIZUSHI loguea error;

stop

@enduml
```

---

### 6.4. Excepción 4: Mapeo Incorrecto

```plantuml
@startuml UC07_Exc_MapeoIncorrecto
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Mapeo Incorrecto (疾風)

start

:DMS configura mapeo\nde campos;

:UMA Engine valida mapeo;

if (¿Mapeo válido?) then (No)
  switch (Tipo de error)
    case (Campos obligatorios no mapeados)
      :Retornar HTTP 400\nCAMPOS_OBLIGATORIOS_NO_MAPEADOS;
    case (Tipos incompatibles)
      :Retornar HTTP 400\nTIPOS_INCOMPATIBLES;
    case (Mapeo duplicado)
      :Retornar HTTP 400\nMAPEO_DUPLICADO;
  endswitch
  
  :KIZUSHI loguea error;
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.5. Excepción 5: UMA-05 no Disponible

```plantuml
@startuml UC07_Exc_UMA05NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — UMA-05 no Disponible (疾風)

start

:UMA Engine solicita\ndetección de duplicados\na UMA-05;

:UMA-05 retorna error\no timeout > 1000ms;

:Circuit breaker de UMA-05\nse abre (tras 5 fallos);
note right
  **RNF-UMA-07-018**
end note

:UMA Engine activa fallback\na detección local básica;
note right
  **RF-UMA-07-025**
  Detección local sin ML
end note

:UMA Engine ejecuta\ndetección básica\n(exact match);

if (¿Duplicado exacto local?) then (Sí)
  :Bloquear registro;
  :Retornar HTTP 409\nDUPLICADO_DETECTADO;
  stop
else (No)
  :Permitir registro con flag\n"sin detección ML";
  :Notificar a SRE team;
  :Continuar con flujo normal;
  stop
endif

@enduml
```

---

### 6.6. Excepción 6: UMA-04 no Disponible

```plantuml
@startuml UC07_Exc_UMA04NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — UMA-04 no Disponible (疾風)

start

:UMA Engine solicita\nasignación de IDs\na UMA-04;

:UMA-04 retorna error\no timeout > 500ms;

:Circuit breaker de UMA-04\nse abre (tras 5 fallos);
note right
  **RNF-UMA-07-019**
end note

:UMA Engine activa fallback\na asignación local;
note right
  **RF-UMA-07-038**
  **UC07.30 (Fallback)**
end note

:UMA Engine asigna\nIDs localmente:
- UELN provisional
- DID provisional
- Código de caso;

:UMA Engine marca\npara sincronización\nposterior con UMA-04;

:UMA Engine crea job\nde sincronización diferida;

:Continuar con flujo normal;

stop

@enduml
```

---

### 6.7. Excepción 7: SENASA no Disponible

```plantuml
@startuml UC07_Exc_SENASANoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — SENASA no Disponible (疾風)

start

:UMA Engine intenta\nnotificar importación\na SENASA;

:SENASA retorna error\no timeout > 2000ms;

:Circuit breaker de SENASA\nse abre (tras 5 fallos);
note right
  **RNF-UMA-07-018**
end note

:UMA Engine activa fallback\na notificación diferida;
note right
  **RF-UMA-07-043**
  **UC07.30 (Fallback)**
end note

:UMA Engine crea job\nde notificación diferida;

:UMA Engine bufferiza\nnotificación en cola persistente;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(notificación pendiente);

stop

@enduml
```

---

### 6.8. Excepción 8: Stud Books no Disponibles

```plantuml
@startuml UC07_Exc_StudBooksNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Stud Books no Disponibles (疾風)

start

:UMA Engine intenta\nnotificar importación\na stud books;

:Stud Books retornan error\no timeout > 2000ms;

:Circuit breaker de stud books\nse abre (tras 5 fallos);
note right
  **RNF-UMA-07-018**
end note

:UMA Engine activa fallback\na notificación diferida;

:UMA Engine crea job\nde notificación diferida;

:UMA Engine bufferiza\nnotificación en cola persistente;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(notificación pendiente);

stop

@enduml
```

---

### 6.9. Excepción 9: KIZUSHI no Disponible

```plantuml
@startuml UC07_Exc_KIZUSHINoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — KIZUSHI no Disponible (疾風)

start

:UMA Engine intenta\nsellado de eventos\ncon KIZUSHI;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA Engine bufferiza\neventos localmente;

:UMA Engine reintenta\ncon exponential backoff\n(3 intentos);

if (¿Todos los retries fallan?) then (Sí)
  :UMA Engine envía\neventos a Dead Letter Queue;
  :UMA Engine alerta\na SRE team vía PagerDuty;
  note right
    **RF-UMA-07-083**
  end note
else (No)
  :UMA Engine sella\neventos exitosamente;
endif

:Continuar con flujo normal;

stop

@enduml
```

---

### 6.10. Excepción 10: Base de Datos Falla

```plantuml
@startuml UC07_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — Base de Datos Falla (疾風)

start

:UMA Engine intenta\npersistir lote\nde registros;

:PostgreSQL retorna error\no timeout;

:UMA Engine ejecuta\nrollback completo\nde transacción ACID;
note right
  **RF-UMA-07-047**
  **RF-UMA-07-048**
  Atomicidad garantizada
end note

:UMA Engine retorna\nHTTP 500\nINTERNAL_ERROR;

:UMA Engine alerta\na SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  Sin side effects:
  - No registros persistidos
  - No eventos emitidos
  - No notificaciones enviadas
end note

stop

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC07 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 10 | Fin de flujos de excepción |
| **Action** | ▭ | ~60 | Actividades atómicas |
| **Decision/Merge** | ◇ | 20+ | Gateways con condiciones |
| **Fork** | ▬ | 4 | Inicio de concurrencia |
| **Join** | ▬ | 4 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~30 | Paso de datos |
| **Note** | 📝 | ~40 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-029 | RNF-029 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-030 | RNF-030 |
| **A03** | Validar formato de archivo | UMA Engine | < 100ms | RF-006 | RNF-031 |
| **A04** | Validar tamaño de archivo | UMA Engine | < 50ms | RF-007 | RNF-031 |
| **A05** | Calcular checksum | UMA Engine | < 500ms/GB | RF-008 | RNF-031 |
| **A06** | Parsear archivo | UMA Engine | < 500ms/MB | RF-009 | RNF-001 |
| **A07** | Validar estructura de datos | UMA Engine | < 200ms/1000 | RF-010 | RNF-031 |
| **A08** | Aplicar mapeo de campos | UMA Engine | < 100ms/1000 | RF-018, RF-019 | RNF-031 |
| **A09** | Validar mapeo | UMA Engine | < 50ms | RF-005 | RNF-031 |
| **A10** | Transformar datos legacy | UMA Engine | < 300ms/1000 | RF-017, RF-020 | RNF-005 |
| **A11** | Validar datos transformados | UMA Engine | < 200ms/1000 | RF-011, RF-012, RF-013 | RNF-031 |
| **A12** | Generar reporte de validación | UMA Engine | < 100ms | RF-014 | RNF-001 |
| **A13** | Crear job asíncrono | UMA Engine | < 100ms | RF-039 | RNF-001 |
| **A14** | Detectar duplicados (UMA-05) | UMA-05 | < 100ms/registro | RF-025, RF-026 | RNF-008 |
| **A15** | Asignar IDs (UMA-04) | UMA-04 | < 50ms/registro | RF-032, RF-033 | RNF-010 |
| **A16** | Persistir lote | UMA Engine | < 80ms/lote | RF-047 | RNF-014 |
| **A17** | Actualizar progreso | UMA Engine | < 50ms | RF-042 | RNF-001 |
| **A18** | Crear audit entry | KIZUSHI | < 200ms | RF-067 | RNF-062 |
| **A19** | Registrar genealogía (UMA-11) | UMA-11 | < 500ms | RF-061 | RNF-008 |
| **A20** | Marcar para regularización (UMA-03) | UMA-03 | < 500ms | RF-062 | RNF-008 |
| **A21** | Emitir eventos | UMA Engine | < 20ms | RF-073 a RF-077 | RNF-051 |
| **A22** | Sellar eventos con PQC | KIZUSHI | < 500ms | RF-075 | RNF-062, RNF-063 |
| **A23** | Notificar a DMS | NOTIFY | < 500ms | RF-041 | RNF-019 |
| **A24** | Notificar a Admin | NOTIFY | < 500ms | RF-042 | RNF-019 |
| **A25** | Notificar a SENASA | SENASA | < 2000ms | RF-039 | RNF-019 |
| **A26** | Notificar a stud books | Stud Books | < 2000ms | RF-040 | RNF-019 |
| **A27** | Generar reporte estadístico | UMA Engine | < 1000ms | RF-056 a RF-059 | RNF-001 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-029 |
| **D02** | ¿Permisos OK? | RBAC + ABAC | Sí/No | RF-030 |
| **D03** | ¿Formato válido? | Extensión + MIME + magic bytes | Sí/No | RF-006 |
| **D04** | ¿Tamaño válido? | ≤ 10GB | Sí/No | RF-007 |
| **D05** | ¿Estructura válida? | Campos + tipos + rangos | Sí/No | RF-010 |
| **D06** | ¿Mapeo válido? | Campos obligatorios + tipos | Sí/No | RF-005 |
| **D07** | ¿Transformación custom? | Configuración de DMS | Sí/No | RF-020 |
| **D08** | ¿Hay errores críticos? | Reporte de validación | Sí/No | RF-015 |
| **D09** | ¿Modo dry-run? | Configuración de DMS | Sí/No | UC07.21 |
| **D10** | ¿Duplicados > 50%? | UMA-05 analysis | Sí/No | RF-031 |
| **D11** | ¿Duplicados < 50%? | UMA-05 analysis | Sí/No | RF-029 |
| **D12** | ¿UMA-04 disponible? | Health check | Sí/No | RF-038 |
| **D13** | ¿Más lotes? | Estado del job | Sí/No | RF-040 |
| **D14** | ¿SENASA disponible? | Health check + circuit breaker | Sí/No | RF-043 |
| **D15** | ¿Todos los retries fallan? | KIZUSHI availability | Sí/No | RF-083 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-029 | 1.1% |
| **A02 (Permisos)** | RF-030 | 1.1% |
| **A03 (Formato)** | RF-001 a RF-005 | 5.5% |
| **A04 (Tamaño)** | RF-006, RF-007 | 2.2% |
| **A05 (Checksum)** | RF-008 | 1.1% |
| **A06 (Parsear)** | RF-009 | 1.1% |
| **A07 (Estructura)** | RF-010 a RF-013 | 4.4% |
| **A08 (Mapeo)** | RF-018, RF-019 | 2.2% |
| **A09 (Validar mapeo)** | RF-005 | 1.1% |
| **A10 (Transformar)** | RF-017, RF-020 | 2.2% |
| **A11 (Validar datos)** | RF-011 a RF-013 | 3.3% |
| **A12 (Reporte validación)** | RF-014 a RF-016 | 3.3% |
| **A13 (Job async)** | RF-039 a RF-046 | 8.8% |
| **A14 (Duplicados)** | RF-025 a RF-031 | 7.7% |
| **A15 (IDs)** | RF-032 a RF-038 | 7.7% |
| **A16 (Persistir)** | RF-047 a RF-051 | 5.5% |
| **A17 (Progreso)** | RF-042, RF-043 | 2.2% |
| **A18 (Audit)** | RF-067 a RF-072 | 6.6% |
| **A19 (UMA-11)** | RF-061 | 1.1% |
| **A20 (UMA-03)** | RF-062 | 1.1% |
| **A21 (Eventos)** | RF-073 a RF-083 | 12.1% |
| **A22 (Sellado)** | RF-075 | 1.1% |
| **A23 (Notif DMS)** | RF-041 | 1.1% |
| **A24 (Notif Admin)** | RF-042 | 1.1% |
| **A25 (SENASA)** | RF-039 | 1.1% |
| **A26 (Stud Books)** | RF-040 | 1.1% |
| **A27 (Reporte)** | RF-056 a RF-060 | 5.5% |
| **Flujos Alternativos** | RF-021 a RF-024, RF-044, RF-045, RF-052 a RF-055 | 11.0% |
| **Flujos de Excepción** | RF-084 a RF-091 | 8.8% |
| **TOTAL** | **91 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-036 | 100% |
| **Usabilidad** | RNF-037 a RNF-046 | 100% |
| **Mantenibilidad** | RNF-047 a RNF-054 | 100% |
| **Compliance** | RNF-055 a RNF-065 | 100% |
| **TOTAL** | **65 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Validación de formatos | CSV + Excel + JSON + XML + Legacy | Todas completadas | RNF-001 |
| **F02** | Notificaciones | DMS + Admin + SENASA + Stud Books | Todas completadas | RNF-019 |
| **F03** | Validaciones iniciales | Auth + Perms | Ambas completadas | RNF-029, RNF-030 |
| **F04** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-062, RNF-063 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Importación de lote** | Transacción ACID completa | Consistencia fuerte requerida |
| **Validación con UMA-05** | Asíncrona con fallback | Performance + resiliencia |
| **Asignación de IDs con UMA-04** | Asíncrona con fallback local | Performance + resiliencia |
| **Persistencia en BD** | Síncrona con rollback | Consistencia fuerte |
| **Notificaciones** | Asíncronas best-effort | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | Performance + resiliencia |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos DMS intentan importar el mismo archivo simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(archivo_checksum, tenant_id)`
2. **Optimistic locking:** `version` field en importación
3. **Idempotency key:** `Idempotency-Key` header para reintentos seguros

**Resultado:** Solo una importación tiene éxito, la segunda recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01: Validar auth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **A03: Validar formato** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A04: Validar tamaño** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A05: Calcular checksum** | 250ms | 450ms | 500ms | < 500ms/GB | 2000ms |
| **A06: Parsear archivo** | 250ms | 450ms | 500ms | < 500ms/MB | 2000ms |
| **A07: Validar estructura** | 100ms | 180ms | 200ms | < 200ms/1000 | 1000ms |
| **A08: Aplicar mapeo** | 50ms | 90ms | 100ms | < 100ms/1000 | 500ms |
| **A09: Validar mapeo** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A10: Transformar datos** | 150ms | 270ms | 300ms | < 300ms/1000 | 1000ms |
| **A11: Validar datos** | 100ms | 180ms | 200ms | < 200ms/1000 | 1000ms |
| **A12: Reporte validación** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A13: Crear job** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A14: Detectar duplicados** | 50ms | 90ms | 100ms | < 100ms/registro | 1000ms |
| **A15: Asignar IDs** | 25ms | 45ms | 50ms | < 50ms/registro | 500ms |
| **A16: Persistir lote** | 40ms | 70ms | 80ms | < 80ms/lote | 500ms |
| **A17: Actualizar progreso** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A18: Crear audit entry** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A19: Registrar genealogía** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A20: Marcar regularización** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A21: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A22: Sellar eventos** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A23: Notificar DMS** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A24: Notificar Admin** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A25: Notificar SENASA** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A26: Notificar stud books** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A27: Generar reporte** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **TOTAL (por 1000 registros)** | 1000ms | 1800ms | 2000ms | < 2000ms | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Forks paralelos** | A21, A23, A24, A25, A26 | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de validaciones** | A03, A04, A07, A08, A09 | -80% latencia | Redis cache |
| **Cache de mapeos** | A08, A09 | -50% latencia | Redis cache (1h TTL) |
| **Batch inserts** | A16 | -40% latencia | Múltiples INSERTs en una query |
| **Async notifications** | A23, A24, A25, A26 | No bloquea | NOTIFY event-driven |
| **Async sealing** | A22 | No bloquea | Buffer + retry |
| **Circuit breakers** | A14, A15, A25, A26 | Previene cascading failures | Resilience4j |
| **Fallback a local** | A14, A15 | No bloquea | Validación/asignación local |
| **Batch processing** | A14, A15, A16 | -60% latencia total | Procesamiento por lotes |
| **Distributed workers** | A14, A15, A16 | -80% tiempo total | Múltiples workers |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Parseo de archivos grandes** | A06 | I/O intensivo | Streaming + chunking | Data Architect |
| **Detección de duplicados** | A14 | ML inference intensivo | GPU + caching | ML Engineer |
| **Asignación de IDs** | A15 | Contención en secuencias | Distributed locks | Architect |
| **Sellado PQC** | A22 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | A23, A24, A25, A26 | Múltiples destinos | Batch notifications | Integration Lead |
| **Transformación custom** | A10 | Scripts complejos | Sandbox optimization | Data Architect |
| **Generación de reportes** | A27 | Agregaciones complejas | Pre-computation | Data Architect |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC07 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en A07 | Unit test |
| **UELN Standard** | Formato de UELN | Validación en A15 | Unit test |
| **SENASA Res. 211/2019** | Notificación de importaciones | A25 + fallback | Integration test |
| **Stud Book Standards** | Notificación de importaciones | A26 + fallback | Integration test |
| **GDPR Art. 25** | Privacy by design | Cifrado de datos legacy, audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en identificadores | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en A22 | Crypto audit |
| **RFC 3161** | Timestamp | TSA timestamp en A22 | Crypto audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Legacy Data)** | Cifrado AES-256-GCM | Privacy audit |
| **Consent** | Consentimiento explícito para importación | Consent tracking |
| **Transparency** | Reporte estadístico completo | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios para importación | Privacy audit |
| **Purpose Limitation** | Solo para migración de datos | Privacy audit |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Inicio de importación** | ✅ Sí | Permanente | Auditores |
| **Validación de archivo** | ✅ Sí | Permanente | Auditores |
| **Transformación de datos** | ✅ Sí | Permanente | Auditores |
| **Detección de duplicados** | ✅ Sí | Permanente | Auditores |
| **Asignación de IDs** | ✅ Sí | Permanente | Auditores |
| **Persistencia en BD** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Rollbacks** | ✅ Sí | Permanente | Auditores |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | A07 |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | A15 |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | A25 + fallback |
| **Stud Book Standards: Notificación** | ✅ Cumplido | A26 + fallback |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + audit trail |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en A22 |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en A22 |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en identificadores |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (flujos) |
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
| **A01** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-07-T-S-01 |
| **A02** | RF-030 | RNF-030 | — | SHUGO TORII | — | UMA-07-T-S-02 |
| **A03** | RF-001 a RF-005 | RNF-031 | BR-UMA-154 a BR-158 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-01 |
| **A04** | RF-006, RF-007 | RNF-031 | BR-UMA-159, BR-160 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-02 |
| **A05** | RF-008 | RNF-031 | BR-UMA-161 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-03 |
| **A06** | RF-009 | RNF-001 | BR-UMA-162 | POST /v1/importaciones/iniciar | — | UMA-07-T-I-01 |
| **A07** | RF-010 a RF-013 | RNF-031 | BR-UMA-163 a BR-166 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-04 |
| **A08** | RF-018, RF-019 | RNF-031 | BR-UMA-171, BR-172 | POST /v1/importaciones/mapeo | — | UMA-07-T-U-05 |
| **A09** | RF-005 | RNF-031 | BR-UMA-159 | POST /v1/importaciones/mapeo | — | UMA-07-T-U-06 |
| **A10** | RF-017, RF-020 | RNF-005 | BR-UMA-170, BR-173 | POST /v1/importaciones/iniciar | — | UMA-07-T-I-02 |
| **A11** | RF-011 a RF-013 | RNF-031 | BR-UMA-164 a BR-166 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-07 |
| **A12** | RF-014 a RF-016 | RNF-001 | BR-UMA-167 a BR-169 | GET /v1/importaciones/{id}/reporte | — | UMA-07-T-I-03 |
| **A13** | RF-039 a RF-046 | RNF-001 | BR-UMA-192 a BR-199 | POST /v1/importaciones/iniciar | ImportacionIniciada | UMA-07-T-I-04 |
| **A14** | RF-025 a RF-031 | RNF-008 | BR-UMA-178 a BR-184 | UMA-05 | DuplicadoDetectado | UMA-07-T-I-05 |
| **A15** | RF-032 a RF-038 | RNF-010 | BR-UMA-185 a BR-191 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-06 |
| **A16** | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-204 | PostgreSQL | ImportacionCompletada | UMA-07-T-I-07 |
| **A17** | RF-042, RF-043 | RNF-001 | BR-UMA-195, BR-196 | GET /v1/importaciones/{id}/progreso | ProgresoActualizado | UMA-07-T-I-08 |
| **A18** | RF-067 a RF-072 | RNF-062 | BR-UMA-220 a BR-225 | KIZUSHI | — | UMA-07-T-I-09 |
| **A19** | RF-061 | RNF-008 | BR-UMA-214 | UMA-11 | — | UMA-07-T-I-10 |
| **A20** | RF-062 | RNF-008 | BR-UMA-215 | UMA-03 | — | UMA-07-T-I-11 |
| **A21** | RF-073 a RF-083 | RNF-051 | — | Kafka | Todos | UMA-07-T-I-12 |
| **A22** | RF-075 | RNF-062, RNF-063 | BR-UMA-135 | KIZUSHI | EventSealed | UMA-07-T-I-13 |
| **A23** | RF-041 | RNF-019 | BR-UMA-141 | NOTIFY | — | UMA-07-T-I-14 |
| **A24** | RF-042 | RNF-019 | BR-UMA-142 | NOTIFY | — | UMA-07-T-I-15 |
| **A25** | RF-039 | RNF-019 | BR-UMA-139 | SENASA | — | UMA-07-T-I-16 |
| **A26** | RF-040 | RNF-019 | BR-UMA-140 | Stud Books | — | UMA-07-T-I-17 |
| **A27** | RF-056 a RF-060 | RNF-001 | BR-UMA-209 a BR-213 | GET /v1/importaciones/{id}/reporte | — | UMA-07-T-I-18 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC07-001: Procesamiento Asíncrono con Jobs en Cola

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva puede involucrar miles o millones de registros, lo que excedería los timeouts de procesamiento síncrono.
- **Decisión**: Implementar procesamiento asíncrono con jobs en cola (Kafka/Bull) y dashboard de progreso en tiempo real.
- **Consecuencias**:
  - ✅ Soporte para grandes volúmenes
  - ✅ No bloquea al usuario
  - ✅ Progreso visible
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de estados (iniciado, en progreso, completado, fallido)
  - ⚠️ Necesita mecanismo de cancelación

### 13.2. ADR-AD-UC07-002: Batch Processing para Grandes Volúmenes

- **Estado**: ✅ Accepted
- **Contexto:** Procesar miles/millones de registros de una vez puede causar problemas de memoria y performance.
- **Decisión**: Implementar procesamiento por lotes (batch) con tamaño configurable.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de lotes fallidos
  - ⚠️ Necesita checkpointing para recovery

### 13.3. ADR-AD-UC07-003: Forks Paralelos para Validación de Formatos

- **Estado**: ✅ Accepted
- **Contexto:** La validación de múltiples formatos (CSV, Excel, JSON, XML, legacy) puede ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar forks paralelos para validación de formatos.
- **Consecuencias**:
  - ✅ Reduce latencia total (-60%)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.4. ADR-AD-UC07-004: Forks Paralelos para Notificaciones Multi-Destino

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a diferentes destinos (DMS, Admin, SENASA, Stud Books) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar forks paralelos para notificaciones a múltiples destinos.
- **Consecuencias**:
  - ✅ Reduce latencia total (-70%)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.5. ADR-AD-UC07-005: Forks Paralelos para Sellado Criptográfico

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones criptográficas (SHA-512, Ed25519, ML-DSA-65, RFC 3161 timestamp) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar forks paralelos para sellado criptográfico.
- **Consecuencias**:
  - ✅ Reduce latencia total (-30%)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.6. ADR-AD-UC07-006: Fallback Graceful para APIs Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs externas (UMA-05, UMA-04, SENASA, Stud Books) pueden fallar o no estar disponibles.
- **Decisión**: Implementar fallback graceful: si UMA-05 falla, usar detección local; si UMA-04 falla, usar asignación local; si SENASA/Stud Books fallan, usar notificación diferida.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Importación no bloqueada
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoreo de uso de fallbacks

### 13.7. ADR-AD-UC07-007: Rollback Transaccional Completo

- **Estado**: ✅ Accepted
- **Contexto:** Un error crítico durante la importación debe permitir revertir todos los cambios.
- **Decisión**: Implementar rollback transaccional completo usando Unit of Work pattern.
- **Consecuencias**:
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Recuperación ante fallos
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead de performance
  - ⚠️ Requiere isolation level adecuado

### 13.8. ADR-AD-UC07-008: Dry-Run Mode para Validación Previa

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios necesitan validar la importación antes de ejecutarla realmente.
- **Decisión**: Implementar modo "Dry-Run" que ejecuta toda la lógica de importación sin persistir cambios.
- **Consecuencias**:
  - ✅ Validación previa de importación
  - ✅ Reducción de errores
  - ✅ Mayor confianza del usuario
  - ⚠️ Duplicación de lógica
  - ⚠️ Overhead de performance
  - ⚠️ Necesita UI para mostrar resultados de dry-run

### 13.9. ADR-AD-UC07-009: Transformación Custom con Sandbox Seguro

- **Estado**: ✅ Accepted
- **Contexto:** Algunos datos legacy requieren transformación custom que no puede expresarse con mapeo simple.
- **Decisión**: Implementar transformación custom mediante scripts configurables ejecutados en sandbox seguro.
- **Consecuencias**:
  - ✅ Flexibilidad para casos complejos
  - ✅ Reutilización de scripts
  - ✅ Automatización de transformaciones
  - ⚠️ Requiere sandbox seguro
  - ⚠️ Riesgo de seguridad en scripts
  - ⚠️ Necesita validación de scripts

### 13.10. ADR-AD-UC07-010: Protección Especial de Datos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy pueden contener información sensible que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para datos legacy, con access control estricto y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC07-001** | Datos legacy en formatos no documentados | 4 | 4 | 16 | Data profiling + ingeniería inversa + parsers custom | Data Architect |
| **RISK-AD-UC07-002** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-AD-UC07-003** | Volumen de datos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-AD-UC07-004** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-AD-UC07-005** | Stud books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-AD-UC07-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-AD-UC07-007** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-AD-UC07-008** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-AD-UC07-009** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-AD-UC07-010** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-AD-UC07-011** | Mapeo de campos incorrecto | 3 | 3 | 9 | Validación de mapeo + preview + dry-run | QA Lead |
| **RISK-AD-UC07-012** | Scripts custom de transformación maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |
| **RISK-AD-UC07-013** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-AD-UC07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-AD-UC07-015** | Consentimiento de propietarios no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-07) | Entidades y VOs |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de actividades |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en sellado |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Simulation** | Simul8, AnyLogic | Simulación de flujos |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~60 pasos, 15+ swimlanes, 4 forks, 20+ decisiones), 5 diagramas de flujos alternativos, 10 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/regulatorias/éticas, trazabilidad completa, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo H:** Lista de Formatos Legacy Soportados
- **Anexo I:** Templates de Mapeo de Campos Predefinidos
- **Anexo J:** Ejemplos de Transformación Custom
- **Anexo K:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo L:** Procedimiento de Rollback Transaccional
- **Anexo M:** Procedimiento de Recuperación ante Fallos
- **Anexo N:** Procedimiento de Notificación Diferida
- **Anexo O:** Procedimiento de Dry-Run
- **Anexo P:** Procedimiento de Importación Incremental
- **Anexo Q:** Procedimiento de Validación de Datos Legacy
- **Anexo R:** Procedimiento de Auditoría de Importación
- **Anexo S:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo T:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo U:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo V:** ISO 11784/11785 - Microchips de Animales
- **Anexo W:** UELN Standard (WAHO)
- **Anexo X:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** GDPR Art. 25 - Privacy by Design
- **Anexo AA:** W3C DID Core Specification
- **Anexo AB:** RFC 3126 - Long-Term Validation
- **Anexo AC:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-07. Acceso obligatorio para Tech Leads, Business Analysts, Data Architects, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores.</i>
</div>