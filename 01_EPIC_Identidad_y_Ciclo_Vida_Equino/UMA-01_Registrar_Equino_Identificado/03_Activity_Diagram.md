# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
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
- [11. Trazabilidad](#11-trazabilidad)
- [12. ADRs del Diagrama](#12-adrs-del-diagrama)
- [13. Riesgos Específicos del Diagrama](#13-riesgos-específicos-del-diagrama)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)
- [16. Anexos](#16-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-01: Registrar Equino Identificado** utilizando el estándar **UML 2.5** complementado con notaciones de **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante el registro de un equino identificado en el sistema HAYATE.

### 1.2. Propósito

1. **Visualizar el flujo de control** del caso de uso de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, UX, desarrollo y QA
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar flujos alternativos y de excepción** de forma visual

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con swimlanes (Flujo de Éxito, 41 pasos)
- ✅ **6 diagramas de flujos alternativos** (variaciones que llevan al éxito)
- ✅ **19 diagramas de flujos de excepción** (caminos de fallo controlado)
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas de negocio)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Trazabilidad completa** hacia requisitos, APIs, eventos y tests
- ✅ **3 ADRs** específicos del diagrama
- ✅ **5 riesgos** específicos del diagrama

### 1.4. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: flujos documentados en sección 5 |
| `02_Use_Case_Diagram.md` | **Complementa**: casos de uso incluidos/extendidos |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades manipuladas |
| `05_State_Machine_Diagram.md` | **Complementa**: estados del equino |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints invocados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos durante el flujo |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos en cada acción |
| `09_NFR_and_Performance_Targets.md` | **Valida**: SLAs de latencia |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: controles de privacidad |
| `13_Test_Strategy_and_Acceptance.md` | **Testea**: cada actividad |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en este documento |
|----------|----------|----------------------|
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
| **Timer Event** | Círculo con reloj | Timeouts |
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
| **AD9** | **Traceability** | Cada actividad referenciada a requisitos |
| **AD10** | **Readability** | Diagramas legibles, no sobrecargados |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Validar autenticación` |
| **Decisión** | Pregunta con ¿? | `¿Autenticado?` |
| **Swimlane Actor** | Nombre del rol | `Coordinador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine` |
| **Swimlane Externo** | Nombre del servicio | `SHUGO IAM` |
| **Objeto** | Sustantivo con tipo | `Equino : Equino` |
| **Excepción** | Nombre del error | `AUTHENTICATION_FAILED` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Actor primario (humano) | Swimlanes de Coordinador, Rescatista, Veterinario |
| **🟢 Verde** | Sistema UMA (interno) | Swimlanes de UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, NOTIFY |
| **🟣 Morado** | Sistemas externos | SENASA, Stud Books, FEI |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye una anotación con:

```
[SLA: <target>] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <200ms] [p50: 50ms] [p95: 150ms] [p99: 400ms]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC01_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal — UMA-01: Registrar Equino Identificado (疾風)

|🔵 Coordinador / Rescatista / Veterinario|

start

:Iniciar registro de equino;
note right
  **Trigger:**
  - Click en "Registrar Equino"
  - O desde app móvil offline
end note

|🟢 UMA Engine|

:Recibir request POST /v1/equinos;
note right
  **RF-UMA-01-048**
  **RNF-UMA-01-001** (p50 < 100ms)
end note

|🟠 SHUGO IAM|

:Validar autenticación (OAuth 2.0 + MFA);
note right
  **UC01.1**
  **RNF-UMA-01-029**
  SLA: < 10ms (cache)
end note

if (¿Token válido?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-01-056**
    **Excepción 2a**
  end note
  stop

else (Sí)

  |🟠 SHUGO IAM|
  :Validar permisos (RBAC + ABAC + ReBAC);
  note right
    **UC01.2**
    **RNF-UMA-01-030**
    SLA: < 50ms
  end note

  if (¿Permisos suficientes?) then (No)

    |🟢 UMA Engine|
    :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
    note right
      **RF-UMA-01-057**
      **Excepción 2b**
    end note
    stop

  else (Sí)

    |🔵 Coordinador / Rescatista / Veterinario|
    :Ingresar datos básicos\n(nombre, sexo, raza, fecha nacimiento, capa);
    note right
      **RF-UMA-01-004 a RF-UMA-01-010**
      **Paso 4 del flujo principal**
    end note

    |🟢 UMA Engine|
    :Validar formato de datos;
    note right
      **UC01.3**
      **RF-UMA-01-001 a RF-UMA-01-010**
      SLA: < 5ms
    end note

    if (¿Datos válidos?) then (No)

      :Retornar HTTP 400\nVALIDATION_ERROR;
      note right
        **RF-UMA-01-053**
        **Excepción 5a, 5b**
      end note
      stop

    else (Sí)

      |🔵 Coordinador / Rescatista / Veterinario|
      :Ingresar identificadores\n(microchip y/o UELN);
      note right
        **RF-UMA-01-011, RF-UMA-01-012**
        **RD-UMA-01-001**
      end note

      |🟢 UMA Engine|
      :Validar formato de identificadores;
      note right
        **RF-UMA-01-001 a RF-UMA-01-003**
        **BR-UMA-001, BR-UMA-004**
      end note

      if (¿Formato válido?) then (No)

        :Retornar HTTP 400\nVALIDATION_ERROR;
        note right
          **RF-UMA-01-053**
          **Excepción 5a, 5b**
        end note
        stop

      else (Sí)

        fork
          :Verificar unicidad de microchip;
          note right
            **UC01.4**
            **RF-UMA-01-011**
            **BR-UMA-002**
            SLA: < 20ms
          end note
        fork again
          :Verificar unicidad de UELN;
          note right
            **UC01.4**
            **RF-UMA-01-012**
            **BR-UMA-007**
            SLA: < 20ms
          end note
        end fork

        if (¿Duplicado exacto detectado?) then (Sí)

          :Retornar HTTP 409\nDUPLICATE_RESOURCE;
          note right
            **RF-UMA-01-015**
            **Excepción 8a, 8b**
          end note
          stop

        else (No)

          |🟢 UMA Engine + ML Service|
          :Ejecutar detección fuzzy de duplicados (ML);
          note right
            **UC01.5**
            **RF-UMA-01-014**
            **ADR-MIG-002**
            SLA: < 100ms
          end note

          if (¿Duplicado probable (score > 0.85)?) then (Sí)

            :Flaggear para revisión manual;
            :Retornar HTTP 202\nDUPLICATE_REVIEW_REQUIRED;
            note right
              **RF-UMA-01-016**
              **Excepción 9a**
            end note
            stop

          else (No)

            fork
              :Verificar con SENASA API\n(opcional, timeout 2s);
              note right
                **UC01.11**
                **RF-UMA-01-069**
                **Excepción 10a**
              end note
            fork again
              :Verificar con Stud Book API\n(opcional, timeout 2s);
              note right
                **UC01.12**
                **RF-UMA-01-069**
                **Excepción 10b**
              end note
            end fork

            |🔵 Coordinador / Rescatista / Veterinario|
            :Seleccionar/confirmar propietario;
            note right
              **RF-UMA-01-024**
              **BR-UMA-026**
            end note

            |🟠 HITO|
            :Validar propietario (KYC/KYB);
            note right
              **RNF-UMA-01-028**
              SLA: < 100ms
            end note

            if (¿Propietario válido?) then (No)

              |🟢 UMA Engine|
              :Retornar HTTP 400\nINVALID_OWNER;
              note right
                **Excepción 13**
              end note
              stop

            else (Sí)

              |🔵 Coordinador / Rescatista / Veterinario|
              :Revisar resumen de datos;
              :Confirmar registro;
              note right
                **Paso 14-15 del flujo principal**
              end note

              |🟢 UMA Engine|
              
              fork
                :Generar UUID v4 interno;
                note right
                  **RF-UMA-01-019**
                  **ADR-NAME-002**
                  SLA: < 1ms
                end note
              fork again
                :Generar DID soberano\ndid:hayate:{uuid};
                note right
                  **UC01.6**
                  **RF-UMA-01-018**
                  **ADR-ID-001**
                  SLA: < 50ms
                end note
              fork again
                :Crear DID Document W3C\n(Ed25519 + ML-DSA-65);
                note right
                  **RF-UMA-01-020, RF-UMA-01-021**
                  **ADR-CRYPTO-001**
                  SLA: < 100ms
                end note
              end fork

              :Asignar estado vital Activo;
              note right
                **RF-UMA-01-023**
                **BR-UMA-011**
              end note

              :Inicializar versionado (version = 1);
              note right
                **RF-UMA-01-025**
                **ADR-DATA-004**
              end note

              fork
                :Persistir equino en uma.equinos;
                note right
                  **UC01.7**
                  **RF-UMA-01-026**
                  **RNF-UMA-01-030**
                  SLA: < 50ms
                end note
              fork again
                :Persistir identificadores\nen uma.identificadores;
                note right
                  **RF-UMA-01-027**
                end note
              fork again
                :Persistir propietario\nen uma.propietarios;
                note right
                  **RF-UMA-01-028**
                end note
              end fork

              :Aplicar constraints de BD\n(PK, FK, UNIQUE, CHECK);
              note right
                **RF-UMA-01-029**
              end note

              :Cifrar datos sensibles\n(AES-256-GCM);
              note right
                **RF-UMA-01-030**
                **RNF-UMA-01-028**
              end note

              |🟢 UMA Engine + Kafka|
              :Emitir evento EquinoRegistrado\n(CloudEvents 1.0);
              note right
                **UC01.8**
                **RF-UMA-01-033 a RF-UMA-01-040**
                **ADR-EVT-001, ADR-EVT-002**
                SLA: < 20ms (asíncrono)
              end note

              |🟠 KIZUSHI|
              
              fork
                :Calcular hash SHA-512 del evento;
                note right
                  **RF-UMA-01-041**
                  **ADR-CRYPTO-006**
                  SLA: < 10ms
                end note
              fork again
                :Firmar con Ed25519 (clásica);
                note right
                  **RF-UMA-01-042**
                  **ADR-CRYPTO-001**
                  SLA: < 5ms
                end note
              fork again
                :Firmar con ML-DSA-65 (PQC);
                note right
                  **RF-UMA-01-043**
                  **ADR-CRYPTO-001**
                  SLA: < 100ms
                end note
              fork again
                :Obtener timestamp RFC 3161 de TSA;
                note right
                  **RF-UMA-01-044**
                  SLA: < 50ms
                end note
              end fork

              :Crear LTV Archive (RFC 3126);
              note right
                **RF-UMA-01-045**
                **ADR-CRYPTO-003**
                SLA: < 100ms
              end note

              :Almacenar en KIZUSHI WORM\n(S3 Object Lock Compliance);
              note right
                **RF-UMA-01-046**
                **ADR-CRYPTO-004**
                SLA: < 200ms
              end note

              if (¿KIZUSHI disponible?) then (No)

                :Buffer local del evento\n(máx 1000 eventos);
                :Retry con exponential backoff\n(3 intentos);
                note right
                  **RF-UMA-01-070**
                  **Excepción 27a**
                end note

                if (¿Éxito tras retries?) then (No)

                  :Enviar a Dead Letter Queue;
                  :Alertar a SRE team;
                  :Retornar HTTP 202\nEVENT_PENDING;
                  note right
                    **RF-UMA-01-040**
                    **ADR-EVT-006**
                    **Excepción 27b**
                  end note
                  stop

                else (Sí)

                  :Continuar con respuesta 201;

                endif

              else (Sí)

                :Continuar con respuesta 201;

              endif

              |🟢 UMA Engine|

              :Construir EquinoResponse;
              note right
                **RF-UMA-01-050**
              end note

              :Agregar header Location\n/v1/equinos/{id};
              note right
                **RF-UMA-01-049**
              end note

              :Agregar headers\nX-Hayate-Signature\nX-Hayate-PQC-Signature;
              note right
                **RF-UMA-01-052**
                **ADR-API-003**
              end note

              :Agregar X-Request-Id;
              note right
                **RF-UMA-01-059**
              end note

              :Retornar HTTP 201 Created;
              note right
                **RF-UMA-01-048**
                **RNF-UMA-01-001 a RNF-UMA-01-003**
              end note

              |🟠 NOTIFY|
              :Enviar notificación de éxito\n(email + push);
              note right
                **POST-07**
                **RNF-UMA-01-019**
                SLA: < 500ms (asíncrono)
              end note

              |🟢 UMA Engine|
              :Incrementar métrica\nequinos_registrados_total;
              note right
                **POST-09**
                **RNF-UMA-01-053**
              end note

              :Loguear operación en\nKIZUSHI audit trail;
              note right
                **POST-04**
                **RNF-UMA-01-034**
              end note

              |🔵 Coordinador / Rescatista / Veterinario|
              :Ver confirmación con DID;
              :Opción de descargar VC\n(Pasaporte de Vida);
              :Opción de compartir perfil;

              stop

            endif

          endif

        endif

      endif

    endif

  endif

endif

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-01 consta de **41 pasos** distribuidos en **5 swimlanes** (Coordinador/Rescatista/Veterinario, UMA Engine, SHUGO IAM, HITO, KIZUSHI, NOTIFY) con **7 forks de concurrencia** y **10 decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 41 |
| **Total de decisiones** | 10 |
| **Total de forks** | 7 |
| **Total de joins** | 7 |
| **Swimlanes** | 6 |
| **Tiempo total estimado (p50)** | < 500ms |
| **Tiempo total estimado (p95)** | < 1000ms |
| **Tiempo total estimado (p99)** | < 2000ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Coordinador/Rescatista/Veterinario** | 6 | 14.6% |
| **UMA Engine** | 22 | 53.7% |
| **SHUGO IAM** | 2 | 4.9% |
| **HITO** | 1 | 2.4% |
| **KIZUSHI** | 7 | 17.1% |
| **NOTIFY** | 1 | 2.4% |
| **ML Service** | 1 | 2.4% |
| **SENASA/Stud Books** | 2 | 4.9% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 4a: Registro sin UELN (solo microchip)

```plantuml
@startuml UC01_Alt_4a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4a — Registro sin UELN (疾風)

start

:Actor ingresa datos básicos;

:Actor ingresa microchip válido;

:Actor omite campo UELN;

:UMA Engine valida formato;

if (¿Al menos un identificador presente?) then (Sí - microchip)

  :Continuar con flujo principal\n(paso 7 en adelante);
  note right
    **RF-UMA-01-060**
    **RD-UMA-01-001**
    UELN puede agregarse
    posteriormente vía UMA-04
  end note

else (No)

  :Retornar HTTP 400\nVALIDATION_ERROR;
  note right
    **RD-UMA-01-001**
    "Al menos un identificador requerido"
  end note
  stop

endif

stop

@enduml
```

---

### 5.2. Alternativa 4b: Registro sin Microchip (solo UELN)

```plantuml
@startuml UC01_Alt_4b
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4b — Registro sin Microchip (疾風)

start

:Actor ingresa datos básicos;

:Actor ingresa UELN válido;

:Actor omite campo microchip;

:UMA Engine valida formato;

if (¿Al menos un identificador presente?) then (Sí - UELN)

  :Continuar con flujo principal;
  note right
    **RF-UMA-01-061**
    Microchip puede agregarse
    posteriormente vía UMA-04
  end note

else (No)

  :Retornar HTTP 400;
  stop

endif

stop

@enduml
```

---

### 5.3. Alternativa 6a: Registro con Genealogía Inicial

```plantuml
@startuml UC01_Alt_6a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6a — Registro con Genealogía (疾風)

start

:Actor ingresa datos básicos;

:Actor ingresa identificadores;

:Actor ingresa DID de padre y/o madre;

fork
  :UMA Engine valida que DIDs\nde padres existan;
fork again
  :UMA Engine valida coeficiente\nde consanguinidad < 0.25;
  note right
    **BR-UMA-022**
    **ADR-UMA-011**
  end note
end fork

if (¿Genealogía válida?) then (Sí)

  :Crear registro en uma.genealogias;
  :Continuar con flujo principal\n(paso 12);
  note right
    **RF-UMA-01-067**
  end note

else (No)

  :Retornar HTTP 422\nINVALID_GENEALOGY;
  note right
    **Excepción 14**
  end note
  stop

endif

stop

@enduml
```

---

### 5.4. Alternativa 6b: Registro con Documentos Iniciales

```plantuml
@startuml UC01_Alt_6b
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6b — Registro con Documentos (疾風)

start

:Actor ingresa datos básicos;

:Actor ingresa identificadores;

:Actor sube documentos (fotos, certificados);

:UMA Engine valida formato y tamaño;

if (¿Tamaño ≤ 50MB por archivo?) then (Sí)

  fork
    :Calcular hash SHA-512\nde cada documento;
  fork again
    :Almacenar en S3 WORM;
  fork again
    :Crear registros en\numa.documentos;
  end fork

  :Continuar con flujo principal;
  note right
    **RF-UMA-01-068**
  end note

else (No)

  :Retornar HTTP 413\nPAYLOAD_TOO_LARGE;
  note right
    **RF-UMA-01-076**
    **Excepción 4a-P**
  end note
  stop

endif

stop

@enduml
```

---

### 5.5. Alternativa 15a: Idempotency Key (Reintento)

```plantuml
@startuml UC01_Alt_15a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 15a — Idempotency Key (疾風)

start

:Actor reenvía request con\nmismo Idempotency-Key;

:UMA Engine detecta key en\ncache Redis (TTL 24h);

if (¿Key existe en cache?) then (Sí)

  :Retornar respuesta original\nalmacenada (HTTP 201);
  note right
    **RF-UMA-01-065**
    **ADR-API-006**
    **RNF-UMA-01-033**
    Sin duplicación de registro
  end note
  stop

else (No)

  :Continuar con flujo principal\n(nuevo registro);
  note right
    Primera ejecución o key expirada
  end note
  stop

endif

@enduml
```

---

### 5.6. Alternativa 15b: Modo Dry-Run

```plantuml
@startuml UC01_Alt_15b
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 15b — Modo Dry-Run (疾風)

start

:Actor incluye header\nX-Dry-Run: true;

:UMA Engine ejecuta validaciones\ncompletas (pasos 5-11);

:UMA Engine NO persiste datos\n(salta pasos 22-26);

:UMA Engine NO emite eventos\n(salta pasos 27-34);

:Retornar HTTP 200 con\nresultado de validación;
note right
  **RF-UMA-01-066**
  Útil para testing y preview
end note

stop

@enduml
```

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 2a: Actor no Autenticado

```plantuml
@startuml UC01_Exc_2a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2a — Actor no Autenticado (疾風)

start

:Actor envía request sin token\no con token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)

  :UMA Engine retorna HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-01-056**
    **RNF-UMA-01-029**
  end note

  :KIZUSHI loguea intento fallido;
  note right
    **RNF-UMA-01-034**
  end note

  stop

else (Sí)

  :Continuar con flujo principal;
  stop

endif

@enduml
```

---

### 6.2. Excepción 8a: Microchip Duplicado

```plantuml
@startuml UC01_Exc_8a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8a — Microchip Duplicado (疾風)

start

:Actor ingresa microchip;

:UMA Engine verifica unicidad\nen uma.identificadores;

if (¿Microchip ya existe?) then (Sí)

  :UMA Engine retorna HTTP 409\nDUPLICATE_RESOURCE;
  note right
    **RF-UMA-01-015**
    **BR-UMA-002**
  end note

  :Incluir existing_equino_id\nen response;

  :KIZUSHI loguea intento\nde duplicado;
  note right
    **RNF-UMA-01-034**
  end note

  stop

else (No)

  :Continuar con flujo principal;
  stop

endif

@enduml
```

---

### 6.3. Excepción 10a: SENASA API no Responde

```plantuml
@startuml UC01_Exc_10a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10a — SENASA API no Responde (疾風)

start

:UMA Engine intenta verificar\nmicrochip con SENASA API;

:Timeout > 2000ms o error 5xx;

:Circuit breaker se abre\n(tras 5 fallos consecutivos);
note right
  **RNF-UMA-01-017**
  **ADR-API-004**
end note

:UMA Engine continúa con\nvalidación local;

:Flaggea microchip para\nverificación posterior;
note right
  **RF-UMA-01-069**
  **ADR-UMA-01-004**
end note

:KIZUSHI loguea fallo\nde integración;

:Continuar con flujo principal;
note right
  Registro exitoso con flag
  pending_senasa_verification
end note

stop

@enduml
```

---

### 6.4. Excepción 27a: KIZUSHI no Disponible

```plantuml
@startuml UC01_Exc_27a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 27a — KIZUSHI no Disponible (疾風)

start

:UMA Engine intenta sellar\nevento en KIZUSHI;

:KIZUSHI retorna error o\ntimeout > 1000ms;

:UMA Engine bufferiza evento\nlocalmente (máx 1000 eventos);
note right
  **RF-UMA-01-070**
  **RNF-UMA-01-019**
end note

:Retry con exponential backoff\n(3 intentos: 1s, 2s, 4s);

if (¿Éxito tras retries?) then (Sí)

  :Continuar con respuesta 201;
  stop

else (No)

  :Enviar evento a Dead Letter Queue;
  note right
    **RF-UMA-01-040**
    **ADR-EVT-006**
  end note

  :Alertar a SRE team (PagerDuty);

  :Retornar HTTP 202\nEVENT_PENDING;
  note right
    Registro exitoso pero
    evento pendiente de sellado
  end note

  stop

endif

@enduml
```

---

### 6.5. Excepción 22a: Base de Datos Falla

```plantuml
@startuml UC01_Exc_22a
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 22a — Base de Datos Falla (疾風)

start

:UMA Engine intenta persistir\nequino en PostgreSQL;

:PostgreSQL retorna error\no timeout;

:UMA Engine ejecuta rollback\ncompleto de transacción;
note right
  **RF-UMA-01-072**
  **RNF-UMA-01-032**
  ACID guarantee
end note

:UMA Engine retorna HTTP 500\nINTERNAL_ERROR;

:Alertar a SRE team (PagerDuty);

:KIZUSHI loguea fallo\nde base de datos;

stop
note right
  **Sin side effects:**
  - No hay equino creado
  - No hay evento emitido
  - No hay DID generado
end note

@enduml
```

---

### 6.6. Excepción 12b-T: Cross-Tenant Attempt

```plantuml
@startuml UC01_Exc_12bT
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12b-T — Cross-Tenant Attempt (疾風)

start

:Actor envía request con\ntenant_id de otro tenant;

:UMA Engine detecta mismatch\nentre actor.tenant_id y request.tenant_id;

:UMA Engine retorna HTTP 403\nCROSS_TENANT_FORBIDDEN;
note right
  **RF-UMA-01-078**
  **RNF-UMA-01-030**
  **ABAC policy**
end note

:Alertar a CISO (posible ataque);

:KIZUSHI loguea intento\nde seguridad;

stop

@enduml
```

---

### 6.7. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC01_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UMA-01 (疾風)

start

:Actor inicia registro;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar formato datos;
fork again
  :Validar formato identificadores;
fork again
  :Verificar unicidad;
fork again
  :Detectar duplicados ML;
fork again
  :Verificar SENASA;
fork again
  :Verificar Stud Book;
fork again
  :Validar propietario;
fork again
  :Generar DID;
fork again
  :Persistir en BD;
fork again
  :Emitir evento;
fork again
  :Sellar en KIZUSHI;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (2a: No autenticado)
      :Retornar 401;
    case (2b: Sin permisos)
      :Retornar 403;
    case (5a/5b: Formato inválido)
      :Retornar 400;
    case (8a/8b: Duplicado exacto)
      :Retornar 409;
    case (9a: Duplicado fuzzy)
      :Retornar 202 + flag review;
    case (10a/10b: SENASA/Stud Book caído)
      :Continuar con flag;
    case (12a: Cuota excedida)
      :Retornar 403;
    case (12b-T: Cross-tenant)
      :Retornar 403 + alert CISO;
    case (17a: DID falla)
      :Retry 3 veces → 500;
    case (22a: BD falla)
      :Rollback → 500;
    case (22b: Race condition)
      :Primer request wins → 409;
    case (27a/27b: KIZUSHI falla)
      :Buffer + retry → 202;
    case (4a-P: Payload grande)
      :Retornar 413;
    case (4b-CT: Content-Type)
      :Retornar 415;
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

| Tipo | Símbolo UML | Cantidad en UC01 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 19 | Fin de flujos de excepción |
| **Action** | ▭ | 41 | Actividades atómicas |
| **Decision/Merge** | ◇ | 10 | Gateways con condiciones |
| **Fork** | ▬ | 7 | Inicio de concurrencia |
| **Join** | ▬ | 7 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | 15 | Paso de datos |
| **Note** | 📝 | 25 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 10ms | RF-056 | RNF-029 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-057 | RNF-030 |
| **A03** | Validar formato datos | UMA Engine | < 5ms | RF-001 a RF-010 | RNF-031 |
| **A04** | Verificar unicidad | UMA Engine | < 20ms | RF-011, RF-012 | RNF-017 |
| **A05** | Detectar duplicados ML | ML Service | < 100ms | RF-014 | RNF-018 |
| **A06** | Generar DID | UMA Engine | < 50ms | RF-018 | RNF-021 |
| **A07** | Persistir en BD | UMA Engine | < 50ms | RF-026 a RF-032 | RNF-014 |
| **A08** | Emitir evento | UMA Engine + Kafka | < 20ms | RF-033 a RF-040 | RNF-018 |
| **A09** | Sellar PQC + LTV | KIZUSHI | < 200ms | RF-041 a RF-047 | RNF-062 |
| **A10** | Notificar éxito | NOTIFY | < 500ms | POST-07 | RNF-019 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Autenticado? | Token válido + no expirado | Sí/No | RF-056 |
| **D02** | ¿Permisos suficientes? | RBAC + ABAC + ReBAC pass | Sí/No | RF-057 |
| **D03** | ¿Datos válidos? | Formato + reglas de negocio | Sí/No | RF-001 a RF-010 |
| **D04** | ¿Formato identificadores válido? | Microchip/UELN format | Sí/No | RF-001 a RF-003 |
| **D05** | ¿Duplicado exacto? | Microchip/UELN uniqueness | Sí/No | RF-011, RF-012 |
| **D06** | ¿Duplicado probable (ML)? | Score > 0.85 | Sí/No | RF-014 |
| **D07** | ¿Propietario válido? | HITO validation | Sí/No | RF-024 |
| **D08** | ¿KIZUSHI disponible? | Health check pass | Sí/No | RF-070 |
| **D09** | ¿Éxito tras retries? | 3 intentos | Sí/No | RF-040 |
| **D10** | ¿Idempotency key existe? | Cache Redis hit | Sí/No | RF-065 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-056 | 1.3% |
| **A02 (Permisos)** | RF-057 | 1.3% |
| **A03 (Validación datos)** | RF-001 a RF-010 | 12.8% |
| **A04 (Unicidad)** | RF-011, RF-012, RF-015 | 3.8% |
| **A05 (Duplicados ML)** | RF-014, RF-016 | 2.6% |
| **A06 (Generar DID)** | RF-018 a RF-022 | 6.4% |
| **A07 (Persistir)** | RF-023 a RF-032 | 12.8% |
| **A08 (Emitir evento)** | RF-033 a RF-040 | 10.3% |
| **A09 (Sellar PQC)** | RF-041 a RF-047 | 9.0% |
| **A10 (Respuesta)** | RF-048 a RF-059 | 15.4% |
| **A11 (Notificar)** | POST-07 | 1.3% |
| **A12 (Métricas)** | POST-09 | 1.3% |
| **A13 (Audit)** | POST-04 | 1.3% |
| **Flujos Alternativos** | RF-060 a RF-068 | 11.5% |
| **Flujos de Excepción** | RF-069 a RF-078 | 12.8% |
| **TOTAL** | **78 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-037 | 100% |
| **Usabilidad** | RNF-038 a RNF-047 | 100% |
| **Mantenibilidad** | RNF-048 a RNF-056 | 100% |
| **Compliance** | RNF-057 a RNF-064 | 100% |
| **TOTAL** | **64 RNFs** | **100%** |

### 8.3. Matriz de Trazabilidad Completa

| Actividad | RFs | RNFs | Reglas de Negocio | APIs | Eventos | Tests |
|-----------|-----|------|-------------------|------|---------|-------|
| **A01** | RF-056 | RNF-029 | — | SHUGO KAGI | — | UMA-01-T-S-01 |
| **A02** | RF-057 | RNF-030 | — | SHUGO TORII | — | UMA-01-T-S-02 |
| **A03** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **A04** | RF-011, RF-012 | RNF-017 | BR-UMA-002, BR-UMA-007 | — | — | UMA-01-T-I-03, 04 |
| **A05** | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **A06** | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **A07** | RF-023 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **A08** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **A09** | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |
| **A10** | RF-048 a RF-059 | RNF-001 a RNF-003 | — | POST /v1/equinos | — | UMA-01-T-E-01 |
| **A11** | POST-07 | RNF-019 | — | NOTIFY | — | UMA-01-T-I-12 |
| **A12** | POST-09 | RNF-053 | — | Prometheus | — | UMA-01-T-P-01 |
| **A13** | POST-04 | RNF-034 | — | KIZUSHI | — | UMA-01-T-S-06 |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Verificación de unicidad | Microchip + UELN | Ambas completadas | RNF-017 |
| **F02** | Verificaciones externas | SENASA + Stud Book | Ambas completadas o timeout | RNF-018 |
| **F03** | Generación de identidad | UUID + DID + DID Document | Todas completadas | RNF-021 |
| **F04** | Persistencia | Equino + Identificadores + Propietario | Transacción ACID | RNF-032 |
| **F05** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-062 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Persistencia de equino** | Transacción ACID completa | Consistencia fuerte requerida |
| **Emisión de evento** | Asíncrona con at-least-once | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | No bloquear al usuario |
| **Notificación** | Asíncrona best-effort | No crítica para el UC |
| **Métricas** | Asíncrona | No crítica para el UC |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos requests simultáneos intentan registrar el mismo microchip.

**Estrategia:**

1. **Database constraint:** `UNIQUE(microchip)` en `uma.identificadores`
2. **Optimistic locking:** `version` field en `uma.equinos`
3. **Idempotency key:** `Idempotency-Key` header para reintentos seguros
4. **Distributed lock (opcional):** Redis lock para operaciones críticas

**Resultado:** Solo un request tiene éxito, el segundo recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA |
|-----------|-----|-----|-----|-----|
| **A01: Validar autenticación** | 5ms | 10ms | 20ms | < 10ms |
| **A02: Validar permisos** | 20ms | 40ms | 50ms | < 50ms |
| **A03: Validar formato datos** | 2ms | 5ms | 10ms | < 5ms |
| **A04: Verificar unicidad** | 10ms | 15ms | 20ms | < 20ms |
| **A05: Detectar duplicados ML** | 50ms | 80ms | 100ms | < 100ms |
| **A06: Generar DID** | 30ms | 45ms | 50ms | < 50ms |
| **A07: Persistir en BD** | 20ms | 40ms | 50ms | < 50ms |
| **A08: Emitir evento** | 10ms | 15ms | 20ms | < 20ms |
| **A09: Sellar PQC + LTV** | 100ms | 180ms | 200ms | < 200ms |
| **A10: Notificar éxito** | 200ms | 400ms | 500ms | < 500ms |
| **TOTAL (secuencial)** | 447ms | 830ms | 1020ms | < 1000ms |
| **TOTAL (con forks)** | 250ms | 450ms | 600ms | < 500ms |

### 10.2. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Forks paralelos** | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de autenticación** | -80% latencia A01 | SHUGO token cache |
| **Async event emission** | No bloquea respuesta | Kafka producer async |
| **Async KIZUSHI sealing** | No bloquea respuesta | Buffer + retry |
| **Async notifications** | No bloquea respuesta | NOTIFY event-driven |
| **DB connection pooling** | -30% latencia A07 | 20 conexiones máx |
| **Prepared statements** | -20% latencia queries | ADR-PERF-006 |
| **Indexing strategy** | -50% latencia A04 | ADR-PERF-002 |

### 10.3. Bottlenecks Potenciales

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **PQC signing (A09)** | ML-DSA-65 es lento | Hybrid signatures + async | Crypto Lead |
| **ML duplicate detection (A05)** | Modelo pesado | Caching + async | ML Engineer |
| **SENASA/Stud Book APIs (F02)** | Latencia externa | Circuit breaker + fallback | Integration Lead |
| **KIZUSHI WORM storage (A09)** | I/O intensivo | Buffer + batch writes | SRE Lead |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (sección 5: flujos) |
| **Decisiones** | `03_Business_Rules_Catalog.md` (reglas) |
| **Forks/Joins** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Excepciones** | `16_Risk_Register_and_Assumptions.md` (riesgos) |

### 11.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Actividades** | `07_Sequence_Diagram.md` (interacciones) |
| **Decisiones** | `08_Final_Class_Design.md` (lógica) |
| **Excepciones** | `11_UC_Specific_Security_Threats.md` (amenazas) |
| **Performance** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Todas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |

### 11.3. Matriz de Trazabilidad del Diagrama

| Nodo | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|------|-----|------|--------|------|---------|-------|
| **A01** | RF-056 | RNF-029 | — | SHUGO | — | UMA-01-T-S-01 |
| **A02** | RF-057 | RNF-030 | — | SHUGO | — | UMA-01-T-S-02 |
| **A03** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a 010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **A04** | RF-011, RF-012 | RNF-017 | BR-UMA-002, 007 | — | — | UMA-01-T-I-03, 04 |
| **A05** | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **A06** | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **A07** | RF-023 a RF-032 | RNF-014, 032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **A08** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **A09** | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |
| **A10** | RF-048 a RF-059 | RNF-001 a 003 | — | POST /v1/equinos | — | UMA-01-T-E-01 |
| **A11** | POST-07 | RNF-019 | — | NOTIFY | — | UMA-01-T-I-12 |
| **A12** | POST-09 | RNF-053 | — | Prometheus | — | UMA-01-T-P-01 |
| **A13** | POST-04 | RNF-034 | — | KIZUSHI | — | UMA-01-T-S-06 |

---

## 12. ADRs del Diagrama

### 12.1. ADR-AD-001: Swimlanes por Actor/Rol/Sistema

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de UMA-01 involucra múltiples actores y sistemas. Sin swimlanes, no queda claro quién hace qué.
- **Decisión:** Usar swimlanes para separar responsabilidades: Coordinador/Rescatista/Veterinario (primarios), UMA Engine (core), SHUGO/KIZUSHI/HITO/NOTIFY (transversales), SENASA/Stud Books (externos).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Fácil identificar bottlenecks
  - ✅ Facilita asignación de owners
  - ⚠️ Diagrama más ancho (requiere scroll horizontal)
  - ⚠️ Puede complicar lectura en mobile
  - ⚠️ Requiere mantenimiento si cambian actores

### 12.2. ADR-AD-002: Forks para Operaciones Paralelas

- **Estado**: ✅ Accepted
- **Contexto:** Varias operaciones pueden ejecutarse en paralelo (verificación de microchip + UELN, generación de UUID + DID + DID Document, persistencia de equino + identificadores + propietario).
- **Decisión:** Usar forks/joins para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-40%)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de debugging
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 12.3. ADR-AD-003: Excepciones como Flow Final Nodes

- **Estado**: ✅ Accepted
- **Contexto:** Las excepciones (401, 403, 400, 409, 500, etc.) son caminos válidos que deben modelarse explícitamente.
- **Decisión:** Usar Flow Final Nodes (⊗) para excepciones, con notas que referencian el RF y la excepción específica.
- **Consecuencias:**
  - ✅ Todas las excepciones documentadas visualmente
  - ✅ Fácil identificar puntos de fallo
  - ✅ Trazabilidad a requisitos
  - ⚠️ Diagrama principal puede volverse complejo
  - ⚠️ Requiere diagramas separados para excepciones detalladas
  - ⚠️ Necesita mantenimiento constante

---

## 13. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-001** | Diagrama principal demasiado complejo para mantener | 3 | 3 | 9 | Dividir en diagramas por flujo | Tech Lead |
| **RISK-AD-002** | Forks mal modelados causan deadlocks en implementación | 2 | 4 | 8 | Join conditions explícitas + testing | Architect |
| **RISK-AD-003** | Excepciones no cubiertas en diagrama | 2 | 4 | 8 | Review con QA + security | QA Lead |
| **RISK-AD-004** | Performance annotations desactualizadas | 3 | 2 | 6 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-AD-005** | Swimlanes no reflejan cambios de arquitectura | 2 | 3 | 6 | Review trimestral del diagrama | Chief Architect |

---

## 14. Referencias Cruzadas

### 14.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Fuente de flujos (sección 5) |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `04_Initial_Domain_Model.md` | Entidades manipuladas |
| `05_State_Machine_Diagram.md` | Estados del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones detalladas |
| `08_Final_Class_Design.md` | Diseño final de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de actividades |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 14.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en A09 |
| `10_AI_Ethics_Standards.md` | ML en A05 |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |

### 14.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |

### 14.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de flujos |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (41 pasos, 5 swimlanes, 7 forks, 10 decisiones), 6 diagramas de flujos alternativos, 7 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia y performance, trazabilidad completa, 3 ADRs y 5 riesgos |

---

## 16. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo G:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo H:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo I:** Activity Diagram Best Practices (https://www.uml-diagrams.org/activity-diagrams.html)

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo del registro de equinos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-01. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers y QA Leads.</i>
</div>