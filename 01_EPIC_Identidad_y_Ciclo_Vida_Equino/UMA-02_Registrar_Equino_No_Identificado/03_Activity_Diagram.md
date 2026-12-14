# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, QA Leads y auditores de procesos  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148  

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
- [11. Consideraciones Offline-First (KIDŌ)](#11-consideraciones-offline-first-kidō)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante el registro de un equino NN, con énfasis en las particularidades de este UC: **foto obligatoria con EXIF sanitization**, **ubicación generalizada**, **DID provisional**, **código de caso NN**, **deadline de regularización con alertas escalonadas**, **offline-first con KIDŌ**, y **vinculación opcional con denuncias**.

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC02 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, UX, desarrollo y QA
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar flujos offline-first** con KIDŌ

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 10+ swimlanes (~55 pasos)
- ✅ **8 diagramas de flujos alternativos** (offline, denuncia, condición crítica, idempotency, dry-run, múltiples fotos, fallback cámara, fallback GPS)
- ✅ **22 diagramas de flujos de excepción**
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones offline-first** con KIDŌ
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
| `01_Requirements_Specification.md` | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` | **Complementa**: actores y casos de uso |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` | **Complementa**: estado NN |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC02 |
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
| **AD9** | **Offline-First Awareness** | Flujos offline modelados explícitamente |
| **AD10** | **Traceability** | Cada actividad referenciada a requisitos |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Capturar foto de reseña` |
| **Decisión** | Pregunta con ¿? | `¿Foto válida?` |
| **Swimlane Actor** | Nombre del rol | `Rescatista` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `KIDŌ` |
| **Objeto** | Sustantivo con tipo | `Foto : ImageFile` |
| **Excepción** | Nombre del error | `FOTO_INVALIDA` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Rescatista, Coordinador, Veterinario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | KIDŌ, KIZUSHI, SHUGO, HITO, NOTIFY |
| **🟣 Morado** | Sistemas externos/hardware | Cámara, GPS, HOUSHI, RESCUE |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Offline/async | Actividades KIDŌ, sync diferido |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <500ms] [p50: 200ms] [p95: 400ms] [p99: 500ms]
```

### 3.4. Anotaciones de Modo Offline

Cada actividad que soporta offline incluye:

```
[OFFLINE: yes/no] [SYNC: immediate/deferred]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC02_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal — UMA-02: Registrar Equino NN (疾風)

|🔵 Rescatista / Coordinador / Veterinario|

start

:Iniciar registro NN\n(modo online u offline);
note right
  **Trigger:**
  - Botón "Registro NN Rápido"
  - O desde app móvil offline
end note

|🟠 KIDŌ (si offline)|

if (¿Modo offline?) then (Sí)
    :Verificar conectividad;
    :Activar modo offline KIDŌ;
    :Validar token cache local;
    note right
      **KIDŌ Offline:**
      - SQLCipher local
      - CRDTs para sync
      - Device certificate
    end note
else (No)
    :Conectado a servidor;
endif

|🟠 SHUGO IAM|

:Validar autenticación\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-02-056**
  **RNF-UMA-02-031**
  SLA: < 50ms
end note

if (¿Token válido?) then (No)
    |🟢 UMA Engine|
    :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
    note right
      **RF-UMA-02-072**
      **Excepción 2a**
    end note
    stop
else (Sí)
    :Validar permisos\n(RBAC + scope rescue);
    note right
      **RF-UMA-02-057**
      **RNF-UMA-02-032**
      SLA: < 50ms
    end note
endif

if (¿Permisos OK?) then (No)
    |🟢 UMA Engine|
    :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
    note right
      **RF-UMA-02-073**
      **Excepción 3a**
    end note
    stop
else (Sí)
endif

|🔵 Rescatista / Coordinador / Veterinario|

:Capturar foto de reseña\n(obligatoria);
note right
  **RF-UMA-02-001**
  **RNF-UMA-02-040**
  JPG/PNG, < 10MB
end note

|🟢 UMA Engine|

:Validar formato de foto\n(JPG/PNG, < 10MB);
note right
  **RF-UMA-02-002, RF-003**
  SLA: < 50ms
end note

if (¿Foto válida?) then (No)
    :Retornar HTTP 400\nVALIDATION_ERROR;
    note right
      **RF-UMA-02-071**
      **Excepción 5a, 5b**
    end note
    stop
else (Sí)
endif

:Sanitizar metadatos EXIF\nde la foto;
note right
  **RF-UMA-02-004**
  **RP-UMA-02-016**
  SLA: < 100ms
end note

|🔵 Rescatista / Coordinador / Veterinario|

:Ingresar descripción física\n(sexo, edad aprox., capa, señas);
note right
  **RF-UMA-02-009 a RF-015**
  Sexo: Macho/Hembra/Desconocido
  Edad: rangos predefinidos
end note

|🟢 UMA Engine|

:Validar descripción física;
note right
  **RF-UMA-02-009 a RF-015**
  SLA: < 10ms
end note

if (¿Descripción válida?) then (No)
    :Retornar HTTP 400\nVALIDATION_ERROR;
    note right
      **RF-UMA-02-071**
      **Excepción 7a**
    end note
    stop
else (Sí)
endif

|🔵 Rescatista / Coordinador / Veterinario|

:Ingresar ubicación del hallazgo\n(ciudad/región o GPS);
note right
  **RF-UMA-02-016, RF-017**
  **RP-UMA-02-017**
  Nunca coordenadas exactas
end note

|🟢 UMA Engine|

if (¿Coordenadas exactas detectadas?) then (Sí)
    :Generalizar automáticamente\na ciudad/región;
    note right
      **RF-UMA-02-017**
      **RP-UMA-02-017**
      Algoritmo de generalización
    end note
else (No)
    :Usar ubicación ingresada;
endif

:Validar formato de ubicación;
note right
  **RF-UMA-02-016**
  SLA: < 10ms
end note

|🔵 Rescatista / Coordinador / Veterinario|

:Ingresar fecha y hora\ndel hallazgo;

:Seleccionar equipo de rescate\nasignado;

:Indicar condición del equino\n(Buena/Regular/Mala/Crítica);
note right
  **RF-UMA-02-013**
  Si "Crítica" → alerta emergencia
end note

:Indicar si hay denuncia\nasociada (opcional);
note right
  **RF-UMA-02-076 a RF-080**
  Opcional con Legal Hold
end note

|🟢 UMA Engine|

:Validar equipo de rescate\n(con HITO);
note right
  **RF-UMA-02-021, RF-022**
  SLA: < 100ms
end note

if (¿Equipo válido?) then (No)
    :Retornar HTTP 400\nVALIDATION_ERROR;
    note right
      **RF-UMA-02-071**
      **Excepción 16a**
    end note
    stop
else (Sí)
endif

:Validar fecha de hallazgo\n(no futura);
note right
  **RF-UMA-02-019**
  SLA: < 5ms
end note

if (¿Fecha válida?) then (No)
    :Retornar HTTP 400\nVALIDATION_ERROR;
    note right
      **RF-UMA-02-071**
      **Excepción 14a**
    end note
    stop
else (Sí)
endif

|🔵 Rescatista / Coordinador / Veterinario|

:Revisar resumen de datos;

:Confirmar registro;

|🟢 UMA Engine|

fork
    :Generar UUID v4 interno;
    note right
      **RF-UMA-02-025**
      SLA: < 1ms
    end note
fork again
    :Generar DID provisional\ndid:hayate:nn:{uuid};
    note right
      **RF-UMA-02-025**
      **ADR-UMA-02-001**
      SLA: < 50ms
    end note
fork again
    :Generar código de caso NN\nNN-YYYY-NNNNN;
    note right
      **RF-UMA-02-026, RF-027**
      **ADR-UMA-02-006**
      SLA: < 10ms
    end note
fork again
    :Crear DID Document W3C\nprovisional;
    note right
      **RF-UMA-02-028**
      Con claves Ed25519 + ML-DSA-65
    end note
end fork

:Asignar estado vital NN;
note right
  **RF-UMA-02-031**
  **BR-UMA-012**
end note

:Calcular deadline de regularización\n(+90 días);
note right
  **RF-UMA-02-032**
  **ADR-UMA-02-004**
end note

:Inicializar versionado\n(version = 1);
note right
  **RF-UMA-02-033**
end note

fork
    :Persistir equino NN en BD;
    note right
      **RF-UMA-02-034**
      **RNF-UMA-02-041**
      Transacción ACID
      SLA: < 50ms
    end note
fork again
    :Almacenar foto en S3 WORM\ncon hash SHA-512;
    note right
      **RF-UMA-02-006, RF-007**
      **RNF-UMA-02-040**
      SLA: < 200ms
    end note
fork again
    :Persistir ubicación generalizada;
    note right
      **RF-UMA-02-036**
    end note
fork again
    :Asignar equipo de rescate;
    note right
      **RF-UMA-02-037**
    end note
end fork

:Aplicar constraints de BD;
note right
  **RF-UMA-02-038**
end note

:Cifrar datos sensibles\n(AES-256-GCM);
note right
  **RF-UMA-02-039**
  **RNF-UMA-02-030**
end note

|🟢 UMA Engine + Kafka|

:Emitir evento EquinoNNCreado\n(CloudEvents 1.0);
note right
  **RF-UMA-02-042 a RF-049**
  Topic: uma.equinos.nn
  SLA: < 20ms (asíncrono)
end note

|🟠 KIZUSHI|

fork
    :Calcular hash SHA-512\ndel evento;
    note right
      **RF-UMA-02-050**
      SLA: < 10ms
    end note
fork again
    :Firmar con Ed25519;
    note right
      **RF-UMA-02-051**
      SLA: < 5ms
    end note
fork again
    :Firmar con ML-DSA-65 (PQC);
    note right
      **RF-UMA-02-052**
      SLA: < 100ms
    end note
fork again
    :Obtener timestamp RFC 3161\nde TSA;
    note right
      **RF-UMA-02-053**
      SLA: < 50ms
    end note
end fork

:Crear LTV Archive\n(RFC 3126);
note right
  **RF-UMA-02-054**
  SLA: < 100ms
end note

:Almacenar en KIZUSHI WORM\n(S3 Object Lock);
note right
  **RF-UMA-02-055**
  SLA: < 200ms
end note

if (¿KIZUSHI disponible?) then (No)
    :Buffer local del evento\n(máx 1000 eventos);
    :Retry con exponential backoff\n(3 intentos);
    note right
      **RF-UMA-02-049**
      **Excepción 43a**
    end note
    
    if (¿Éxito tras retries?) then (No)
        :Enviar a Dead Letter Queue;
        :Alertar a SRE team;
        :Retornar HTTP 202\nEVENT_PENDING;
        note right
          **RF-UMA-02-049**
          **Excepción 43b**
        end note
        stop
    else (Sí)
        :Continuar con respuesta 201;
    endif
else (Sí)
    :Continuar con respuesta 201;
endif

|🟠 NOTIFY|

fork
    :Programar alerta a 30 días;
fork again
    :Programar alerta a 7 días;
fork again
    :Programar alerta en deadline;
fork again
    :Programar alerta post-deadline\n(+7 días);
end fork

:Enviar notificación de éxito\nal actor;
note right
  **RF-UMA-02-057 a RF-063**
  **ADR-UMA-02-004**
  SLA: < 500ms (asíncrono)
end note

|🟢 UMA Engine|

:Construir EquinoNNResponse;
note right
  **RF-UMA-02-066**
end note

:Agregar header Location\n/v1/equinos/nn/{id};
note right
  **RF-UMA-02-065**
end note

:Agregar headers\nX-Hayate-Signature\nX-Hayate-PQC-Signature;
note right
  **RF-UMA-02-070**
end note

:Agregar X-Request-Id;
note right
  **RF-UMA-02-075**
end note

:Retornar HTTP 201 Created;
note right
  **RF-UMA-02-064**
  **RNF-UMA-02-001 a RNF-003**
end note

|🟠 NOTIFY|

:Enviar notificación de éxito\n(email + push);
note right
  **POST-10**
  **RNF-UMA-02-020**
end note

|🟢 UMA Engine|

:Incrementar métrica\nequinos_nn_registrados_total;
note right
  **POST-12**
  **RNF-UMA-02-058**
end note

:Loguear operación en\nKIZUSHI audit trail;
note right
  **POST-06**
  **RNF-UMA-02-036**
end note

|🟠 KIDŌ (si offline)|

if (¿Registro fue offline?) then (Sí)
    :Encolar para sync\n(cuando haya conexión);
    :Sync automático cuando\nconectividad disponible;
    note right
      **RF-UMA-02-011, RF-012**
      **ADR-UMA-02-005**
      CRDTs para resolución
    end note
else (No)
endif

|🔵 Rescatista / Coordinador / Veterinario|

:Ver confirmación con\nDID provisional + código NN;

:Opción de descargar\nQR del DID provisional;

:Recibir alertas de\nregularización programadas;

stop

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-02 consta de **~55 pasos** distribuidos en **10+ swimlanes** (Rescatista/Coordinador/Veterinario, KIDŌ, SHUGO IAM, UMA Engine, Cámara/GPS, HITO, KIZUSHI, NOTIFY, HOUSHI, RESCUE) con **8 forks de concurrencia** y **12 decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~55 |
| **Total de decisiones** | 12 |
| **Total de forks** | 8 |
| **Total de joins** | 8 |
| **Swimlanes** | 10+ |
| **Tiempo total estimado (p50)** | < 800ms (online) |
| **Tiempo total estimado (p95)** | < 1500ms (online) |
| **Tiempo total estimado (p99)** | < 2500ms (online) |
| **Tiempo offline (local)** | < 300ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Rescatista/Coordinador/Veterinario** | 10 | 18% |
| **KIDŌ (offline)** | 6 | 11% |
| **SHUGO IAM** | 2 | 4% |
| **UMA Engine** | 20 | 36% |
| **Cámara/GPS** | 2 | 4% |
| **HITO** | 1 | 2% |
| **KIZUSHI** | 7 | 13% |
| **NOTIFY** | 2 | 4% |
| **HOUSHI/RESCUE** | 2 | 4% |
| **Kafka** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Registro Offline (KIDŌ)

**Condición de activación:** El rescatista está en zona sin conectividad.

```plantuml
@startuml UC02_Alt_Offline
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Registro Offline con KIDŌ (疾風)

start

:Rescatista abre app HAYATE;

:Detectar sin conectividad;

:KIDŌ activa modo offline;

:Validar token cache local\n(device certificate);

:Rescatista completa todos\nlos campos del registro;

:KIDŌ guarda datos localmente\n(SQLCipher encryption);

:KIDŌ genera DID provisional\noffline (UUID v4 local);

:KIDŌ genera código de caso\nlocal (secuencia local);

:KIDŌ confirma registro local;

:Rescatista recibe confirmación\noffline;

:Cuando hay conectividad,\nKIDŌ sincroniza con servidor;

:UMA valida unicidad\ny completa registro;

:UMA emite evento\nEquinoNNCreado;

:UMA sella en KIZUSHI;

:KIDŌ notifica sync exitoso\nal rescatista;

stop

note right
  **RF-UMA-02-011, RF-012**
  **ADR-UMA-02-005**
  CRDTs para resolución
  de conflictos
end note

@enduml
```

---

### 5.2. Alternativa 2: Con Denuncia Asociada

**Condición de activación:** El rescatista indica que hay denuncia de maltrato asociada.

```plantuml
@startuml UC02_Alt_Denuncia
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Con Denuncia Asociada (疾風)

start

:Rescatista marca checkbox\n"Hay denuncia asociada";

if (¿Denuncia existente?) then (Sí)
    :Rescatista ingresa número\nde denuncia HOUSHI;
    :Sistema valida denuncia\ncon HOUSHI API;
else (No)
    :Sistema crea nueva denuncia\nen HOUSHI;
endif

if (¿Denuncia válida?) then (Sí)
    :Sistema vincula denuncia\nal equino NN;
    :Sistema activa Legal Hold\nautomático;
    :Sistema notifica a HOUSHI\ndel nuevo equino vinculado;
    :Sistema protege identidad\ndel denunciante con ZKP;
    note right
      **RF-UMA-02-076 a RF-080**
      **RP-UMA-02-018**
      **ADR-UMA-02-007**
    end note
else (No)
    :Sistema retorna error\n400 DENUNCIA_INVALIDA;
    stop
endif

:Continuar con flujo principal\ndesde paso de confirmación;

stop

@enduml
```

---

### 5.3. Alternativa 3: Condición Crítica del Equino

**Condición de activación:** El rescatista indica condición "crítica".

```plantuml
@startuml UC02_Alt_CondicionCritica
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Condición Crítica (疾風)

start

:Rescatista selecciona\ncondición "Crítica";

:Sistema dispara alerta\nprioritaria a veterinario;

:Sistema crea ticket de\nemergencia en RESCUE;

:Sistema notifica inmediatamente\na coordinador y veterinario;

:Sistema prioriza registro\n(bypass validaciones no críticas);

:Sistema omite validaciones\nno esenciales (raza, capa);

:Continuar con flujo principal\ndesde paso de confirmación;

note right
  **RF-UMA-02-013**
  Condición: Buena/Regular/Mala/Crítica
  Si crítica → alerta emergencia
end note

stop

@enduml
```

---

### 5.4. Alternativa 4: Idempotency Key (Reintento)

**Condición de activación:** El rescatista reenvía el mismo request con el mismo `Idempotency-Key`.

```plantuml
@startuml UC02_Alt_Idempotency
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Idempotency Key (疾風)

start

:Rescatista reenvía request\ncon mismo Idempotency-Key;

:UMA detecta key en\ncache Redis (TTL 24h);

if (¿Key existe en cache?) then (Sí)
    :UMA retorna respuesta\noriginal almacenada (HTTP 201);
    note right
      **RF-UMA-02-076**
      **ADR-API-006**
      Sin duplicación
    end note
    stop
else (No)
    :Continuar con flujo principal\n(nuevo registro);
    stop
endif

@enduml
```

---

### 5.5. Alternativa 5: Modo Dry-Run

**Condición de activación:** El actor incluye header `X-Dry-Run: true`.

```plantuml
@startuml UC02_Alt_DryRun
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Modo Dry-Run (疾風)

start

:Actor incluye header\nX-Dry-Run: true;

:UMA ejecuta validaciones\ncompletas (pasos 1-20);

:UMA NO persiste datos\n(salta pasos 30-40);

:UMA NO emite eventos\n(salta pasos 41-50);

:UMA NO programa alertas;

:UMA retorna HTTP 200\ncon resultado de validación;

note right
  **RF-UMA-02-077**
  Útil para testing y preview
end note

stop

@enduml
```

---

### 5.6. Alternativa 6: Múltiples Fotos

**Condición de activación:** El rescatista desea subir más de una foto de reseña.

```plantuml
@startuml UC02_Alt_MultiplesFotos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Múltiples Fotos (疾風)

start

:Rescatista sube foto\nprincipal + fotos adicionales\n(máx 5);

:UMA valida formato y tamaño\nde cada foto;

fork
    :Calcular hash SHA-512\nde cada foto;
fork again
    :Sanitizar EXIF de\ncada foto;
fork again
    :Almacenar en S3 WORM;
fork again
    :Crear registros en\numa.fotos_reseña;
end fork

:Continuar con flujo principal;

note right
  **RF-UMA-02-005**
  Hasta 5 fotos adicionales
end note

stop

@enduml
```

---

### 5.7. Alternativa 7: Fallback Cámara No Disponible

**Condición de activación:** El dispositivo no tiene cámara o está dañada.

```plantuml
@startuml UC02_Alt_FallbackCamara
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 7 — Fallback Cámara (疾風)

start

:Rescatista intenta capturar foto;

if (¿Cámara disponible?) then (No)
    :Sistema permite registro\ncon descripción textual detallada;
    :Sistema flaggea equino como\n"pendiente de foto";
    :Sistema programa recordatorio\npara agregar foto en 24h;
    :Sistema notifica a coordinador;
    note right
      **RISK-UMA02-008**
      Fallback para no bloquear
      registros urgentes
    end note
else (Sí)
    :Continuar con flujo principal;
endif

stop

@enduml
```

---

### 5.8. Alternativa 8: Fallback GPS No Disponible

**Condición de activación:** El dispositivo no tiene GPS o está desactivado.

```plantuml
@startuml UC02_Alt_FallbackGPS
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 8 — Fallback GPS (疾風)

start

:Sistema intenta obtener\nubicación GPS;

if (¿GPS disponible?) then (No)
    :Sistema solicita ingreso\nmanual de ciudad/región;
    :Rescatista ingresa ubicación\ntextual;
    :Sistema valida formato;
    note right
      **RNF-UMA-02-050**
      Fallback para zonas
      sin GPS
    end note
else (Sí)
    :Sistema obtiene coordenadas;
    :Sistema generaliza automáticamente;
endif

:Continuar con flujo principal;

stop

@enduml
```

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC02_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:Actor envía request\nsin token o token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)
    :UMA retorna HTTP 401\nAUTHENTICATION_REQUIRED;
    :KIZUSHI loguea intento fallido;
    note right
      **RF-UMA-02-072**
      **RNF-UMA-02-031**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Rescate

```plantuml
@startuml UC02_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Rescate (疾風)

start

:Actor autenticado pero\nsin scope "rescue";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)
    :UMA retorna HTTP 403\nINSUFFICIENT_PERMISSIONS;
    :KIZUSHI loguea intento;
    note right
      **RF-UMA-02-073**
      **RNF-UMA-02-032**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.3. Excepción 3: Foto No Proporcionada

```plantuml
@startuml UC02_Exc_SinFoto
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Foto No Proporcionada (疾風)

start

:Actor envía request\nsin foto adjunta;

:UMA valida presencia de foto;

if (¿Foto presente?) then (No)
    :UMA retorna HTTP 400\nVALIDATION_ERROR;
    :Mensaje: "La foto de reseña\ngráfica es obligatoria para\nequinos NN";
    note right
      **RF-UMA-02-001**
      **Excepción 5a**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.4. Excepción 4: Foto con Formato Inválido

```plantuml
@startuml UC02_Exc_FotoInvalida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Foto con Formato Inválido (疾風)

start

:Actor envía foto\n(no JPG/PNG o > 10MB);

:UMA valida formato y tamaño;

if (¿Formato válido?) then (No)
    :UMA retorna HTTP 400\nVALIDATION_ERROR;
    :Mensaje: "Foto debe ser\nJPG/PNG y menor a 10MB";
    note right
      **RF-UMA-02-002, RF-003**
      **Excepción 5b**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.5. Excepción 5: Foto con EXIF Malicioso

```plantuml
@startuml UC02_Exc_EXIFMalicioso
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Foto con EXIF Malicioso (疾風)

start

:Actor envía foto con\nmetadatos EXIF sensibles;

:UMA detecta EXIF con\nubicación exacta o PII;

:UMA sanitiza EXIF\nautomáticamente;

:UMA loguea sanitización\nen KIZUSHI;

:Continuar con flujo principal\n(foto sanitizada);

note right
  **RF-UMA-02-004**
  **RP-UMA-02-016**
  **RNF-UMA-02-040**
end note

stop

@enduml
```

---

### 6.6. Excepción 6: Descripción Física Incompleta

```plantuml
@startuml UC02_Exc_DescripcionIncompleta
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Descripción Física Incompleta (疾風)

start

:Actor envía descripción\nfísica con campos faltantes;

:UMA valida campos obligatorios\n(sexo, edad, capa, condición);

if (¿Campos completos?) then (No)
    :UMA retorna HTTP 400\nVALIDATION_ERROR;
    :Lista campos faltantes\nen detalles del error;
    note right
      **RF-UMA-02-009 a RF-013**
      **Excepción 7a**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.7. Excepción 7: Ubicación con Coordenadas Exactas

```plantuml
@startuml UC02_Exc_UbicacionExacta
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Ubicación con Coordenadas Exactas (疾風)

start

:Actor ingresa coordenadas\nGPS exactas (lat/lon);

:UMA detecta coordenadas\ncon > 3 decimales;

:UMA generaliza automáticamente\na ciudad/región;

:UMA loguea generalización\nen KIZUSHI;

:Continuar con flujo principal\n(ubicación generalizada);

note right
  **RF-UMA-02-017**
  **RP-UMA-02-017**
  **ADR-UMA-02-003**
end note

stop

@enduml
```

---

### 6.8. Excepción 8: Fecha de Hallazgo Futura

```plantuml
@startuml UC02_Exc_FechaFutura
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Fecha de Hallazgo Futura (疾風)

start

:Actor ingresa fecha de\nhallazgo en el futuro;

:UMA valida fecha;

if (¿Fecha <= hoy?) then (No)
    :UMA retorna HTTP 400\nVALIDATION_ERROR;
    :Mensaje: "La fecha de\nhallazgo no puede ser futura";
    note right
      **RF-UMA-02-019**
      **Excepción 14a**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.9. Excepción 9: Equipo de Rescate No Existe

```plantuml
@startuml UC02_Exc_EquipoInvalido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Equipo de Rescate No Existe (疾風)

start

:Actor selecciona equipo\nde rescate;

:UMA valida equipo con HITO;

if (¿Equipo existe y activo?) then (No)
    :UMA retorna HTTP 400\nVALIDATION_ERROR;
    :Mensaje: "El equipo de\nrescate no existe o está\ninactivo";
    note right
      **RF-UMA-02-021, RF-022**
      **Excepción 16a**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.10. Excepción 10: Código de Caso NN Duplicado

```plantuml
@startuml UC02_Exc_CodigoDuplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — Código de Caso NN Duplicado (疾風)

start

:UMA genera código NN-YYYY-NNNNN;

:UMA verifica unicidad;

if (¿Código único?) then (No)
    :UMA genera nuevo código\ncon siguiente número secuencial;
    :UMA re-intenta generación;
    note right
      **RF-UMA-02-027**
      **Excepción 25a**
    end note
else (Sí)
    :Continuar con flujo principal;
endif

stop

@enduml
```

---

### 6.11. Excepción 11: DID Provisional Duplicado

```plantuml
@startuml UC02_Exc_DIDDuplicado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — DID Provisional Duplicado (疾風)

start

:UMA genera DID provisional\ndid:hayate:nn:{uuid};

:UMA verifica unicidad;

if (¿DID único?) then (No)
    :UMA reintenta con nuevo UUID\n(máx 3 veces);
    
    if (¿Éxito tras 3 retries?) then (No)
        :UMA retorna HTTP 500\nDID_GENERATION_FAILED;
        note right
          **RF-UMA-02-025**
          **Excepción 26a**
        end note
        stop
    else (Sí)
        :Continuar con flujo principal;
    endif
else (Sí)
    :Continuar con flujo principal;
endif

stop

@enduml
```

---

### 6.12. Excepción 12: Cuota de Tenant Excedida (NN)

```plantuml
@startuml UC02_Exc_CuotaExcedida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Cuota de Tenant Excedida (疾風)

start

:UMA valida cuota de tenant\n(límite 20% equinos NN);

if (¿Cuota disponible?) then (No)
    :UMA retorna HTTP 403\nQUOTA_EXCEEDED;
    :Mensaje: "Límite de equinos\nNN alcanzado. Regularice\nequinos existentes o upgrade plan";
    note right
      **RF-UMA-02-030**
      **Excepción 30a**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.13. Excepción 13: KIZUSHI no Disponible

```plantuml
@startuml UC02_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — KIZUSHI no Disponible (疾風)

start

:UMA intenta sellar evento\nen KIZUSHI;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA bufferiza evento\nlocalmente (máx 1000);

:UMA retry con exponential\nbackoff (3 intentos);

if (¿Éxito tras retries?) then (No)
    :UMA envía evento a\nDead Letter Queue;
    :UMA alerta a SRE team\n(PagerDuty);
    :UMA retorna HTTP 202\nEVENT_PENDING;
    note right
      **RF-UMA-02-049**
      **Excepción 43a, 43b**
    end note
    stop
else (Sí)
    :Continuar con respuesta 201;
    stop
endif

@enduml
```

---

### 6.14. Excepción 14: SHUGO IAM no Disponible

```plantuml
@startuml UC02_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — SHUGO IAM no Disponible (疾風)

start

:UMA intenta validar\nautenticación con SHUGO;

:SHUGO retorna error 5xx\no timeout;

:UMA retorna HTTP 503\nSERVICE_UNAVAILABLE;

:UMA incluye header\nRetry-After: 60;

note right
  **RF-UMA-02-058**
  **Excepción 2a-SH**
end note

stop

@enduml
```

---

### 6.15. Excepción 15: Base de Datos Falla

```plantuml
@startuml UC02_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Base de Datos Falla (疾風)

start

:UMA intenta persistir\nequino NN en PostgreSQL;

:PostgreSQL retorna error\no timeout;

:UMA ejecuta rollback\ncompleto de transacción;

:UMA retorna HTTP 500\nINTERNAL_ERROR;

:UMA alerta a SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  **RF-UMA-02-041**
  **Excepción 30a-DB**
  Sin side effects
end note

stop

@enduml
```

---

### 6.16. Excepción 16: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC02_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Conflicto Concurrente (疾風)

start

:Dos rescatistas intentan\nregistrar mismo equino NN\nsimultáneamente;

:UMA detecta colisión\nen código de caso;

:Database constraint UNIQUE\npreviene duplicado;

:Primer request tiene éxito\n(HTTP 201);

:Segundo request retorna\nHTTP 409 CONFLICT;

note right
  **RF-UMA-02-027**
  **Excepción 22b**
end note

stop

@enduml
```

---

### 6.17. Excepción 17: Payload Demasiado Grande

```plantuml
@startuml UC02_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 17 — Payload Demasiado Grande (疾風)

start

:Actor envía request\ncon body > 15MB;

:API Gateway detecta\npayload excesivo;

:API Gateway retorna HTTP 413\nPAYLOAD_TOO_LARGE;

note right
  **RF-UMA-02-060**
  **Excepción 4a-P**
end note

stop

@enduml
```

---

### 6.18. Excepción 18: Content-Type Incorrecto

```plantuml
@startuml UC02_Exc_ContentType
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial

skinparam defaultFontSize 9

title Excepción 18 — Content-Type Incorrecto (疾風)

start

:Actor envía request\ncon Content-Type incorrecto;

:API Gateway valida\nContent-Type;

if (¿Content-Type válido?) then (No)
    :API Gateway retorna HTTP 415\nUNSUPPORTED_MEDIA_TYPE;
    note right
      **RF-UMA-02-061**
      **Excepción 4b-CT**
    end note
    stop
else (Sí)
    :Continuar con flujo principal;
    stop
endif

@enduml
```

---

### 6.19. Excepción 19: Cross-Tenant Attempt

```plantuml
@startuml UC02_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 19 — Cross-Tenant Attempt (疾風)

start

:Actor intenta crear equino NN\nen tenant ajeno;

:UMA detecta mismatch\nentre actor.tenant_id y\nrequest.tenant_id;

:UMA retorna HTTP 403\nCROSS_TENANT_FORBIDDEN;

:UMA alerta a CISO\n(posible ataque);

:KIZUSHI loguea intento\nde seguridad;

note right
  **RF-UMA-02-062**
  **Excepción 30a-T**
end note

stop

@enduml
```

---

### 6.20. Excepción 20: Sync Offline Falla

```plantuml
@startuml UC02_Exc_SyncOfflineFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 20 — Sync Offline Falla (疾風)

start

:KIDŌ intenta sincronizar\ndatos offline con servidor;

:Sync falla (conflicto\no error de red);

:KIDŌ reintentar con\nexponential backoff;

if (¿Éxito tras retries?) then (No)
    :KIDŌ mantiene datos\nen cola local;
    :KIDŌ notifica al rescatista\n"Sync pendiente";
    :KIDŌ reintentará\nautomáticamente;
    note right
      **RISK-UMA02-005**
      **RNF-UMA-02-022**
    end note
else (Sí)
    :Sync exitoso;
    :Notificar al rescatista;
endif

stop

@enduml
```

---

### 6.21. Excepción 21: Cámara No Disponible

```plantuml
@startuml UC02_Exc_CamaraNoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 21 — Cámara No Disponible (疾風)

start

:Rescatista intenta\ncapturar foto;

:Dispositivo reporta\ncámara no disponible;

if (¿Fallback habilitado?) then (Sí)
    :Sistema permite registro\ncon descripción textual;
    :Sistema flaggea equino\n"pendiente de foto";
    :Sistema programa recordatorio\n24h para agregar foto;
    :Sistema notifica a coordinador;
    note right
      **RISK-UMA02-008**
      Fallback para no bloquear
    end note
else (No)
    :Sistema retorna error\n400 CAMERA_REQUIRED;
    :Mensaje: "La cámara es\nobligatoria para registro NN";
endif

stop

@enduml
```

---

### 6.22. Excepción 22: GPS No Disponible

```plantuml
@startuml UC02_Exc_GPSNoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 22 — GPS No Disponible (疾風)

start

:Sistema intenta obtener\nubicación GPS;

:Dispositivo reporta GPS\nno disponible;

:Sistema solicita ingreso\nmanual de ciudad/región;

:Rescatista ingresa ubicación\ntextual;

:Sistema valida formato;

:Continuar con flujo principal;

note right
  **RNF-UMA-02-050**
  Fallback para zonas sin GPS
end note

stop

@enduml
```

---

### 6.23. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC02_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UMA-02 (疾風)

start

:Actor inicia registro NN;

fork
    :Validar autenticación;
fork again
    :Validar permisos;
fork again
    :Validar foto;
fork again
    :Sanitizar EXIF;
fork again
    :Validar descripción;
fork again
    :Generalizar ubicación;
fork again
    :Validar equipo rescate;
fork again
    :Validar fecha hallazgo;
fork again
    :Generar DID provisional;
fork again
    :Generar código caso NN;
fork again
    :Persistir en BD;
fork again
    :Emitir evento;
fork again
    :Sellar en KIZUSHI;
fork again
    :Sincronizar offline;
end fork

if (¿Alguna excepción?) then (Sí)

    switch (Tipo de excepción)
        case (1: No autenticado)
            :Retornar 401;
        case (2: Sin permisos)
            :Retornar 403;
        case (3: Sin foto)
            :Retornar 400;
        case (4: Foto inválida)
            :Retornar 400;
        case (5: EXIF malicioso)
            :Sanitizar y continuar;
        case (6: Descripción incompleta)
            :Retornar 400;
        case (7: Ubicación exacta)
            :Generalizar y continuar;
        case (8: Fecha futura)
            :Retornar 400;
        case (9: Equipo inválido)
            :Retornar 400;
        case (10: Código duplicado)
            :Reintentar con nuevo código;
        case (11: DID duplicado)
            :Reintentar (máx 3);
        case (12: Cuota excedida)
            :Retornar 403;
        case (13: KIZUSHI caído)
            :Buffer + retry → 202;
        case (14: SHUGO caído)
            :Retornar 503;
        case (15: BD falla)
            :Rollback → 500;
        case (16: Race condition)
            :Primer request wins → 409;
        case (17: Payload grande)
            :Retornar 413;
        case (18: Content-Type)
            :Retornar 415;
        case (19: Cross-tenant)
            :Retornar 403 + alert CISO;
        case (20: Sync offline falla)
            :Reintentar automáticamente;
        case (21: Cámara no disponible)
            :Fallback textual o error;
        case (22: GPS no disponible)
            :Ingreso manual ubicación;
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

| Tipo | Símbolo UML | Cantidad en UC02 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 22 | Fin de flujos de excepción |
| **Action** | ▭ | ~55 | Actividades atómicas |
| **Decision/Merge** | ◇ | 15 | Gateways con condiciones |
| **Fork** | ▬ | 8 | Inicio de concurrencia |
| **Join** | ▬ | 8 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~20 | Paso de datos |
| **Note** | 📝 | ~30 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-056 | RNF-031 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-057 | RNF-032 |
| **A03** | Capturar foto | Cámara | < 500ms | RF-001 | RNF-040 |
| **A04** | Validar formato foto | UMA Engine | < 50ms | RF-002, RF-003 | RNF-031 |
| **A05** | Sanitizar EXIF | UMA Engine | < 100ms | RF-004 | RNF-040 |
| **A06** | Validar descripción | UMA Engine | < 10ms | RF-009 a RF-013 | RNF-031 |
| **A07** | Generalizar ubicación | UMA Engine | < 50ms | RF-017 | RNF-041 |
| **A08** | Validar equipo rescate | HITO | < 100ms | RF-021, RF-022 | RNF-028 |
| **A09** | Generar DID provisional | UMA Engine | < 50ms | RF-025 | RNF-021 |
| **A10** | Generar código caso NN | UMA Engine | < 10ms | RF-026, RF-027 | RNF-021 |
| **A11** | Calcular deadline | UMA Engine | < 1ms | RF-032 | RNF-021 |
| **A12** | Persistir en BD | UMA Engine | < 50ms | RF-034 a RF-041 | RNF-014, RNF-041 |
| **A13** | Almacenar foto S3 | UMA Engine | < 200ms | RF-006, RF-007 | RNF-040 |
| **A14** | Emitir evento | UMA Engine + Kafka | < 20ms | RF-042 a RF-049 | RNF-018 |
| **A15** | Sellar PQC + LTV | KIZUSHI | < 500ms | RF-050 a RF-056 | RNF-068 |
| **A16** | Programar alertas | NOTIFY | < 500ms | RF-057 a RF-063 | RNF-020 |
| **A17** | Sync offline | KIDŌ | Variable | RF-011, RF-012 | RNF-021, RNF-022 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Modo offline? | Conectividad disponible | Sí/No | RF-011, RF-012 |
| **D02** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-056 |
| **D03** | ¿Permisos OK? | RBAC + scope rescue | Sí/No | RF-057 |
| **D04** | ¿Foto válida? | Formato + tamaño | Sí/No | RF-002, RF-003 |
| **D05** | ¿Descripción válida? | Campos obligatorios | Sí/No | RF-009 a RF-013 |
| **D06** | ¿Coordenadas exactas? | lat/lon con > 3 decimales | Sí/No | RF-017 |
| **D07** | ¿Equipo válido? | HITO validation | Sí/No | RF-021, RF-022 |
| **D08** | ¿Fecha válida? | No futura | Sí/No | RF-019 |
| **D09** | ¿Código único? | Database constraint | Sí/No | RF-027 |
| **D10** | ¿DID único? | Database constraint | Sí/No | RF-025 |
| **D11** | ¿Cuota disponible? | Límite 20% NN | Sí/No | RF-030 |
| **D12** | ¿KIZUSHI disponible? | Health check | Sí/No | RF-049 |
| **D13** | ¿Éxito tras retries? | 3 intentos | Sí/No | RF-049 |
| **D14** | ¿Registro fue offline? | KIDŌ mode flag | Sí/No | RF-011, RF-012 |
| **D15** | ¿Hay denuncia? | Checkbox flag | Sí/No | RF-076 a RF-080 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-056 | 1.25% |
| **A02 (Permisos)** | RF-057 | 1.25% |
| **A03 (Foto)** | RF-001 | 1.25% |
| **A04 (Validar foto)** | RF-002, RF-003 | 2.5% |
| **A05 (EXIF)** | RF-004 | 1.25% |
| **A06 (Descripción)** | RF-009 a RF-015 | 8.75% |
| **A07 (Ubicación)** | RF-016, RF-017 | 2.5% |
| **A08 (Equipo)** | RF-021, RF-022 | 2.5% |
| **A09 (DID)** | RF-025, RF-028, RF-029 | 3.75% |
| **A10 (Código)** | RF-026, RF-027 | 2.5% |
| **A11 (Deadline)** | RF-032 | 1.25% |
| **A12 (Persistir)** | RF-034 a RF-041 | 10% |
| **A13 (Foto S3)** | RF-006, RF-007, RF-008 | 3.75% |
| **A14 (Evento)** | RF-042 a RF-049 | 10% |
| **A15 (Sellado)** | RF-050 a RF-056 | 8.75% |
| **A16 (Alertas)** | RF-057 a RF-063 | 8.75% |
| **A17 (Sync)** | RF-011, RF-012 | 2.5% |
| **Flujos Alternativos** | RF-073 a RF-080 | 10% |
| **Flujos de Excepción** | RF-071 a RF-075, RF-058 a RF-062 | 12.5% |
| **TOTAL** | **80 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-022 | 100% |
| **Escalabilidad** | RNF-023 a RNF-028 | 100% |
| **Seguridad** | RNF-029 a RNF-041 | 100% |
| **Usabilidad** | RNF-042 a RNF-052 | 100% |
| **Mantenibilidad** | RNF-053 a RNF-061 | 100% |
| **Compliance** | RNF-062 a RNF-071 | 100% |
| **TOTAL** | **71 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Generación de identidad | UUID + DID + Código + DID Document | Todas completadas | RNF-021 |
| **F02** | Persistencia | Equino + Foto S3 + Ubicación + Equipo | Transacción ACID | RNF-041 |
| **F03** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-068 |
| **F04** | Programación de alertas | Alerta 30d + 7d + 0d + +7d | Todas programadas | RNF-020 |
| **F05** | Verificación de excepciones | 14 validaciones en paralelo | Todas pasan | RNF-031 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Persistencia de equino NN** | Transacción ACID completa | Consistencia fuerte requerida |
| **Emisión de evento** | Asíncrona con at-least-once | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | No bloquear al usuario |
| **Programación de alertas** | Asíncrona best-effort | No crítica para el UC |
| **Sync offline** | Asíncrona con CRDTs | Offline-first requirement |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos rescatistas registran el mismo equino NN simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(codigo_caso)` en tabla de equinos NN
2. **Optimistic locking:** `version` field en Equino
3. **Idempotency key:** `Idempotency-Key` header para reintentos seguros
4. **Distributed lock (opcional):** Redis lock para operaciones críticas

**Resultado:** Solo un registro tiene éxito, el segundo recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA |
|-----------|-----|-----|-----|-----|
| **A01: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms |
| **A02: Validar permisos** | 10ms | 40ms | 50ms | < 50ms |
| **A03: Capturar foto** | 200ms | 400ms | 500ms | < 500ms |
| **A04: Validar formato foto** | 20ms | 40ms | 50ms | < 50ms |
| **A05: Sanitizar EXIF** | 50ms | 90ms | 100ms | < 100ms |
| **A06: Validar descripción** | 5ms | 8ms | 10ms | < 10ms |
| **A07: Generalizar ubicación** | 20ms | 40ms | 50ms | < 50ms |
| **A08: Validar equipo rescate** | 50ms | 90ms | 100ms | < 100ms |
| **A09: Generar DID provisional** | 30ms | 45ms | 50ms | < 50ms |
| **A10: Generar código caso NN** | 5ms | 8ms | 10ms | < 10ms |
| **A11: Calcular deadline** | 1ms | 1ms | 1ms | < 1ms |
| **A12: Persistir en BD** | 30ms | 45ms | 50ms | < 50ms |
| **A13: Almacenar foto S3** | 100ms | 180ms | 200ms | < 200ms |
| **A14: Emitir evento** | 10ms | 15ms | 20ms | < 20ms |
| **A15: Sellar PQC + LTV** | 250ms | 450ms | 500ms | < 500ms |
| **A16: Programar alertas** | 200ms | 400ms | 500ms | < 500ms |
| **A17: Sync offline** | Variable | Variable | Variable | — |
| **TOTAL (secuencial)** | 971ms | 1808ms | 2141ms | < 2000ms |
| **TOTAL (con forks)** | 600ms | 1200ms | 1800ms | < 1500ms |

### 10.2. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Forks paralelos** | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de autenticación** | -80% latencia A01 | SHUGO token cache |
| **EXIF sanitization async** | No bloquea respuesta | Background processing |
| **Foto upload async** | No bloquea respuesta | S3 multipart upload |
| **Emisión asíncrona** | No bloquea respuesta | Kafka producer async |
| **Sellado asíncrono** | No bloquea respuesta | Buffer + retry |
| **Alertas asíncronas** | No bloquea respuesta | NOTIFY event-driven |
| **Offline-first** | UX inmediata | KIDŌ local storage |

### 10.3. Bottlenecks Potenciales

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Foto upload** | Tamaño de archivo | Multipart upload + compression | SRE Lead |
| **PQC signing** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **S3 WORM storage** | I/O intensivo | Multipart + CDN | SRE Lead |
| **KIZUSHI availability** | Servicio externo | Buffer + retry + DLQ | SRE Lead |
| **GPS accuracy** | Dispositivo | Fallback manual | UX Lead |

---

## 11. Consideraciones Offline-First (KIDŌ)

### 11.1. Flujo Offline Detallado

```plantuml
@startuml UC02_Offline_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Offline-First con KIDŌ — UMA-02 (疾風)

start

:Rescatista abre app HAYATE;

:KIDŌ detecta sin conectividad;

:KIDŌ activa modo offline;

:KIDŌ valida token cache local\n(device certificate);

:Rescatista completa registro\n(todos los campos);

:KIDŌ genera DID provisional\noffline (UUID v4 local);

:KIDŌ genera código de caso\nlocal (secuencia local);

:KIDŌ almacena datos en\nSQLCipher (encrypted);

:KIDŌ confirma registro local;

:Rescatista recibe confirmación\noffline;

:KIDŌ encola evento para sync;

note right
  **Datos almacenados localmente:**
  - Foto (encrypted)
  - Descripción física
  - Ubicación (generalizada)
  - Equipo de rescate
  - DID provisional
  - Código de caso
end note

:Cuando hay conectividad...;

:KIDŌ detecta conexión;

:KIDŌ inicia sync con servidor;

:UMA valida unicidad\n(código, DID);

if (¿Sin conflictos?) then (Sí)
    :UMA completa registro\nen servidor;
    :UMA emite evento\nEquinoNNCreado;
    :UMA sella en KIZUSHI;
    :KIDŌ marca sync exitoso;
    :Notificar al rescatista;
else (No - conflicto)
    :KIDŌ resuelve conflicto\ncon CRDTs;
    :Si no resolvable,\nflag para revisión manual;
endif

stop

@enduml
```

### 11.2. Estrategia de Sync con CRDTs

| Aspecto | Estrategia | Implementación |
|---------|------------|----------------|
| **Conflictos de datos** | CRDTs (Yjs/Automerge) | Merge automático |
| **Conflictos de DID** | Server wins | DID provisional local reemplazado |
| **Conflictos de código** | Server wins | Código local reemplazado |
| **Conflictos de foto** | Local wins (si no existe) | Upload diferido |
| **Conflictos de ubicación** | Server wins | Ubicación local descartada |
| **Retry strategy** | Exponential backoff | 1s, 2s, 4s, 8s, 16s, 32s |
| **Max retries** | 5 intentos | Luego manual trigger |
| **Queue size** | Máx 1000 eventos | FIFO |
| **Storage limit** | 500MB local | Oldest-first eviction |

### 11.3. Consideraciones de Seguridad Offline

| Control | Implementación | Justificación |
|---------|----------------|---------------|
| **SQLCipher encryption** | AES-256 para datos locales | Protección en dispositivo perdido |
| **Device certificate** | mTLS para sync | Autenticación de dispositivo |
| **Token cache** | JWT con TTL corto (1h) | Minimizar ventana de ataque |
| **Biometric auth** | FaceID/TouchID para app | Protección de acceso local |
| **Remote wipe** | Capacidad de borrar datos remotos | En caso de dispositivo perdido |
| **Jailbreak detection** | Detección de dispositivo comprometido | Prevención de ataques |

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
| **A01** | RF-056 | RNF-031 | — | SHUGO KAGI | — | UMA-02-T-S-01 |
| **A02** | RF-057 | RNF-032 | — | SHUGO TORII | — | UMA-02-T-S-02 |
| **A03** | RF-001 | RNF-040 | BR-UMA-008 | Cámara API | — | UMA-02-T-U-01 |
| **A04** | RF-002, RF-003 | RNF-031 | BR-UMA-008 | POST /v1/equinos/nn | — | UMA-02-T-U-02 |
| **A05** | RF-004 | RNF-040 | BR-UMA-034 | — | — | UMA-02-T-S-03 |
| **A06** | RF-009 a RF-013 | RNF-031 | BR-UMA-008 a BR-UMA-010 | POST /v1/equinos/nn | — | UMA-02-T-U-03 |
| **A07** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-04 |
| **A08** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-01 |
| **A09** | RF-025, RF-028, RF-029 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-04 |
| **A10** | RF-026, RF-027 | RNF-021 | — | — | — | UMA-02-T-U-05 |
| **A11** | RF-032 | RNF-021 | BR-UMA-012 | — | — | UMA-02-T-U-06 |
| **A12** | RF-034 a RF-041 | RNF-014, RNF-041 | — | — | — | UMA-02-T-I-02 |
| **A13** | RF-006, RF-007, RF-008 | RNF-040 | BR-UMA-033, BR-035 | S3 API | — | UMA-02-T-I-03 |
| **A14** | RF-042 a RF-049 | RNF-018 | — | Kafka | EquinoNNCreado | UMA-02-T-I-04 |
| **A15** | RF-050 a RF-056 | RNF-068 | — | KIZUSHI | EventSealed | UMA-02-T-I-05 |
| **A16** | RF-057 a RF-063 | RNF-020 | BR-UMA-012 | NOTIFY API | AlertaProgramada | UMA-02-T-I-06 |
| **A17** | RF-011, RF-012 | RNF-021, RNF-022 | — | KIDŌ API | SyncCompletado | UMA-02-T-I-07 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC02-001: Swimlanes por Actor/Rol/Sistema con KIDŌ Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de UMA-02 involucra múltiples actores y sistemas, incluyendo KIDŌ para offline-first que no estaba en UMA-01.
- **Decisión:** Usar swimlanes separados para Rescatista/Coordinador/Veterinario (primarios), KIDŌ (offline), UMA Engine (core), SHUGO/KIZUSHI/HITO/NOTIFY (transversales), Cámara/GPS (hardware).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades offline vs online
  - ✅ Fácil identificar bottlenecks de sync
  - ✅ Facilita asignación de owners
  - ⚠️ Diagrama más ancho (requiere scroll horizontal)
  - ⚠️ Puede complicar lectura en mobile
  - ⚠️ Requiere mantenimiento si cambian actores

### 13.2. ADR-AD-UC02-002: Forks para Operaciones Paralelas con Énfasis en Foto

- **Estado**: ✅ Accepted
- **Contexto:** Varias operaciones pueden ejecutarse en paralelo, pero la foto es crítica y tiene procesamiento especial (EXIF sanitization).
- **Decisión:** Usar forks/joins para modelar concurrencia explícita, con tratamiento especial para foto (validación + EXIF + S3 upload en paralelo).
- **Consecuencias:**
  - ✅ Reduce latencia total (-40%)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de debugging
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 13.3. ADR-AD-UC02-003: Excepciones como Flow Final Nodes con Fallbacks

- **Estado**: ✅ Accepted
- **Contexto:** Las excepciones en UMA-02 son más frecuentes que en UMA-01 (foto, GPS, offline, EXIF).
- **Decisión:** Usar Flow Final Nodes (⊗) para excepciones, con fallbacks explícitos donde sea posible (ej: fallback textual si cámara falla).
- **Consecuencias:**
  - ✅ Todas las excepciones documentadas visualmente
  - ✅ Fallbacks claros para resiliencia
  - ✅ Trazabilidad a requisitos
  - ⚠️ Diagrama principal puede volverse complejo
  - ⚠️ Requiere diagramas separados para excepciones detalladas
  - ⚠️ Necesita mantenimiento constante

### 13.4. ADR-AD-UC02-004: Offline-First como Flujo Principal Alternativo

- **Estado**: ✅ Accepted
- **Contexto:** El 40% de los registros NN ocurren en zonas sin conectividad.
- **Decisión:** Modelar el flujo offline como un camino principal alternativo, no como una excepción.
- **Consecuencias:**
  - ✅ UX no bloqueada por conectividad
  - ✅ Resiliencia ante caídas de red
  - ✅ Datos protegidos localmente
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 13.5. ADR-AD-UC02-005: Generalización Automática de Ubicación

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino y al denunciante.
- **Decisión:** Generalizar automáticamente a ciudad/región, con detección de coordenadas exactas y sanitización.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 13.6. ADR-AD-UC02-006: Deadline de Regularización con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos en plazo razonable.
- **Decisión:** Calcular deadline de 90 días y programar 4 alertas escalonadas (30d, 7d, 0d, +7d) con escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

### 13.7. ADR-AD-UC02-007: DID Provisional con Prefijo "nn"

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN necesitan identidad digital desde el registro, pero su DID debe distinguirse de los equinos identificados.
- **Decisión:** Usar formato `did:hayate:nn:{uuid-v4}` para DIDs provisionales, que se convierten en `did:hayate:{uuid}` al regularizar (UMA-03).
- **Consecuencias:**
  - ✅ Identidad digital desde el día 1
  - ✅ Distinción clara entre NN e identificados
  - ✅ Transición suave a DID definitivo
  - ⚠️ Requiere migración de DID en regularización
  - ⚠️ Sistemas externos deben manejar ambos formatos
  - ⚠️ Complejidad de resolución de DIDs

### 13.8. ADR-AD-UC02-008: Código de Caso NN con Formato Secuencial

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN necesitan un código de caso legible para seguimiento manual y regulatorio.
- **Decisión:** Usar formato `NN-YYYY-NNNNN` con número secuencial por año.
- **Consecuencias:**
  - ✅ Legible para humanos
  - ✅ Fácil seguimiento manual
  - ✅ Compatible con sistemas legacy
  - ⚠️ Requiere generador de secuencias
  - ⚠️ Posibles colisiones en multi-region
  - ⚠️ Necesita reset anual

### 13.9. ADR-AD-UC02-009: Foto Obligatoria con Fallback Textual

- **Estado**: ✅ Accepted
- **Contexto:** La foto es crítica para identificación visual, pero puede no estar disponible (cámara dañada).
- **Decisión:** Hacer la foto obligatoria, pero con fallback a descripción textual detallada si la cámara falla.
- **Consecuencias:**
  - ✅ Identificación visual cuando es posible
  - ✅ No bloquear registros urgentes
  - ✅ Flag para seguimiento de foto pendiente
  - ⚠️ Menor calidad de identificación sin foto
  - ⚠️ Requiere recordatorio de agregar foto
  - ⚠️ Complejidad de estado "pendiente de foto"

### 13.10. ADR-AD-UC02-010: Vinculación Opcional con Denuncias HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Hacer la vinculación con denuncias opcional, pero activar Legal Hold automático si se vincula.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC02-001** | Rescatistas no toman foto de calidad | 4 | 3 | 12 | Guía de encuadre + validación de calidad | UX Lead |
| **RISK-AD-UC02-002** | EXIF sanitization falla y filtra ubicación | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-AD-UC02-003** | Generalización de ubicación demasiado agresiva | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-AD-UC02-004** | Deadline de regularización no se respeta | 4 | 4 | 16 | Alertas escalonadas + escalamiento a SENASA | Product Owner |
| **RISK-AD-UC02-005** | Sync offline falla y se pierden datos | 2 | 5 | 10 | CRDTs + local backup + retry logic | KIDŌ Lead |
| **RISK-AD-UC02-006** | Código de caso NN tiene colisiones | 2 | 4 | 8 | Secuencia distribuida + validación | DBA Lead |
| **RISK-AD-UC02-007** | Rescatistas resisten MFA hardware | 3 | 3 | 9 | Fallback a TOTP + training | Security Lead |
| **RISK-AD-UC02-008** | Foto obligatoria bloquea registros en campo | 3 | 4 | 12 | Fallback a descripción textual + foto posterior | Product Owner |
| **RISK-AD-UC02-009** | Legal Hold activa bloquea operaciones legítimas | 2 | 4 | 8 | Review manual + SLA de resolución | Legal Counsel |
| **RISK-AD-UC02-010** | CRDTs no resuelven conflictos correctamente | 3 | 4 | 12 | Testing exhaustivo + fallback a manual | KIDŌ Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `04_Initial_Domain_Model.md` | Entidades y VOs |
| `05_State_Machine_Diagram.md` | Estados del equino NN |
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

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | DID provisional |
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
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~55 pasos, 10+ swimlanes, 8 forks, 15 decisiones), 8 diagramas de flujos alternativos, 22 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/offline-first, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Offline-First Flow Diagram (source code)
- **Anexo G:** CRDTs Conflict Resolution Strategy
- **Anexo H:** EXIF Sanitization Algorithm
- **Anexo I:** Location Generalization Algorithm
- **Anexo J:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo K:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo L:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo M:** Activity Diagram Best Practices (https://www.uml-diagrams.org/activity-diagrams.html)

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo del registro de equinos NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-02. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers y QA Leads.</i>
</div>