# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** UML 2.5 State Machine Diagrams, Harel Statecharts, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (`stateDiagram-v2` nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Diagrama de Máquina de Estados Principal: Versión de Atributo](#4-diagrama-de-máquina-de-estados-principal-versión-de-atributo)
- [5. Diagrama de Máquina de Estados: Alerta (Anomalía/Tendencia)](#5-diagrama-de-máquina-de-estados-alerta-anomalíatendencia)
- [6. Diagrama de Máquina de Estados: Sincronización Externa](#6-diagrama-de-máquina-de-estados-sincronización-externa)
- [7. Descripción Detallada de Estados y Transiciones](#7-descripción-detallada-de-estados-y-transiciones)
- [8. Matriz de Estados vs. Requisitos](#8-matriz-de-estados-vs-requisitos)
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

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-10: Actualizar Atributos con Versionado**, utilizando el estándar **UML 2.5** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas (guards)**, **acciones (actions)** y **actividades internas (entry/do/exit)** que gobiernan el ciclo de vida de las versiones de atributos, las alertas clínicas y las sincronizaciones externas, con énfasis en las particularidades únicas de este UC:

- **Versionado temporal explícito** con estados `Borrador`, `Vigente`, `Cerrada`, `Restaurada` e `Invalidada`.
- **Ciclo de vida de alertas clínicas** gestionado por ML (`Detectada`, `Notificada`, `EnRevision`, `Resuelta`, `Descartada`).
- **Sincronización eventual asíncrona** con UMA-15, UMA-17 y SENASA (`Pendiente`, `Enviando`, `Completada`, `Fallida`, `Bufferizada`, `Reintentando`).
- **Firma digital y justificación** como guardas obligatorias para transiciones críticas.
- **Registro histórico inmutable** con firmas PQC + LTV en cada transición de estado.
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Visualizar el ciclo de vida** de las versiones, alertas y sincronizaciones de forma ejecutable y precisa.
2. **Documentar estados y transiciones** con guardas y acciones explícitas.
3. **Modelar comportamientos internos** (entry, do, exit) para cada estado.
4. **Servir como contrato** entre negocio, desarrollo, legal y compliance.
5. **Facilitar la trazabilidad** desde requisitos hasta implementación de lógica de estado.
6. **Servir de base** para los diagramas de robustez y secuencia.
7. **Identificar puntos de concurrencia** y estrategias de manejo de race conditions.
8. **Validar performance** con tiempos estimados por transición.
9. **Documentar compliance regulatorio** en cada transición de estado.

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Máquinas de Estados** | 3 (Nombre, Solicitud, Alias) | **3 (Versión, Alerta, Sincronización)** |
| **Estados Principales** | 3 (Activo, Pendiente, Desactivado) | **5 (Borrador, Vigente, Cerrada, Restaurada, Invalidada)** |
| **Temporalidad** | Historial simple | **Gestión explícita de `valid_from` / `valid_to`** |
| **Inteligencia** | No | **Sí (Estados de Alerta ML)** |
| **Sincronización** | Sí (Stud Book) | **Sí (UMA-15, UMA-17, SENASA con estados complejos)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **3 diagramas de máquina de estados** (Versión de Atributo, Alerta, Sincronización Externa).
- ✅ **Descripción detallada** de cada estado (entry, do, exit) y transición (evento, guarda, acción).
- ✅ **Matriz de estados vs. requisitos** (RFs, RNFs, reglas).
- ✅ **Consideraciones de concurrencia** y sincronización.
- ✅ **Consideraciones de performance** con tiempos estimados por transición.
- ✅ **Consideraciones regulatorias, de compliance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.

### 1.5. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`).
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`).
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machine Diagrams

Se utiliza el estándar UML 2.5 para la modelación de máquinas de estados, incluyendo:

| Elemento | Notación UML | Sintaxis Mermaid (`stateDiagram-v2`) |
|----------|--------------|--------------------------------------|
| **Estado Inicial** | Círculo negro sólido | `[*]` |
| **Estado Final** | Círculo negro con borde | `[*]` (como destino) |
| **Estado Simple** | Rectángulo redondeado | `state "Nombre" as Nombre` |
| **Estado Compuesto** | Rectángulo con sub-estados | `state Nombre { ... }` |
| **Transición** | Línea con flecha | `Origen --> Destino : evento` |
| **Guarda** | Corchetes en transición | `[condición]` |
| **Acción** | Barra inclinada en transición | `/ acción` |
| **Actividad de Entrada** | `entry /` dentro del estado | `entry / iniciar_validacion` |
| **Actividad Interna** | `do /` dentro del estado | `do / sincronizar_externo` |
| **Actividad de Salida** | `exit /` dentro del estado | `exit / registrar_historial` |
| **Nota** | Rectángulo con esquina doblada | `note right of Estado : descripción` |

### 2.2. Principios de Diseño de la Máquina de Estados

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM1** | **Explicit States** | Todos los estados posibles están definidos explícitamente. |
| **SM2** | **Guarded Transitions** | Todas las transiciones tienen guardas explícitas cuando aplican. |
| **SM3** | **No Dead Ends** | Todos los estados tienen al menos una transición de salida (excepto estados finales). |
| **SM4** | **No Orphan States** | Todos los estados son alcanzables desde el estado inicial. |
| **SM5** | **Deterministic** | No hay dos transiciones con el mismo evento y guarda desde el mismo estado. |
| **SM6** | **Auditability** | Cada transición crítica genera un evento de dominio y registro en KIZUSHI. |
| **SM7** | **Concurrency Safe** | Las transiciones manejan race conditions con optimistic locking. |
| **SM8** | **Regulatory Compliance** | Las transiciones críticas validan firma digital y justificación. |
| **SM9** | **Temporal-Awareness** | Las transiciones respetan la temporalidad (`valid_from`, `valid_to`). |
| **SM10** | **History Preservation** | Las transiciones de cambio de estado registran el estado anterior en el historial. |

---

## 3. Principios de Diseño de la Máquina de Estados

*(Ver sección 2.2 para la lista completa de principios SM1-SM10)*

---

## 4. Diagrama de Máquina de Estados Principal: Versión de Atributo

### 4.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
stateDiagram-v2
    [*] --> Borrador : crear_version [datos_validos] / inicializar_snapshot_o_delta
    
    state "Version de Atributo" as Version {
        state "Borrador" as Borrador {
            entry / validar_permisos
            do / completar_justificacion
            exit / firmar_digitalmente
        }
        
        state "Vigente" as Vigente {
            entry / establecer_valid_from
            do / sincronizar_con_sistemas_externos
            exit / establecer_valid_to
        }
        
        state "Cerrada" as Cerrada {
            entry / archivar_historial
            exit / --
        }
        
        state "Restaurada" as Restaurada {
            entry / crear_nueva_version_con_datos_historicos
            do / auditar_restauracion
            exit / --
        }
        
        state "Invalidada" as Invalidada {
            entry / bloquear_modificaciones
            do / notificar_a_seguridad
            exit / --
        }
    }
    
    Borrador --> Vigente : activar_version [firma_digital_valida AND justificacion_longitud >= 30] / sellar_con_pqc_ltv
    Vigente --> Cerrada : crear_nueva_version [nueva_version_creada] / cerrar_temporalmente
    Vigente --> Restaurada : solicitar_restauracion [veterinario_autorizado AND firma_valida] / crear_version_historica
    Vigente --> Invalidada : detectar_fraude [anomalia_criptografica] / bloquear_version
    Restaurada --> Vigente : activar_version_restaurada [validacion_exitosa] / establecer_como_vigente
    Invalidada --> [*] : --
    Cerrada --> [*] : --
    
    note right of Vigente
        **Estado Vigente:**
        - valid_to IS NULL
        - Sincronizado con UMA-15/17
        - Visible en perfiles clínicos
    end note
    
    note right of Restaurada
        **Estado Restaurada:**
        - Nueva versión con datos históricos
        - Justificación de restauración obligatoria
        - Audit trail específico
    end note
    
    note right of Invalidada
        **Estado Invalidada:**
        - Bloqueada por seguridad
        - No visible en perfiles
        - Requiere intervención de Security Lead
    end note
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

La máquina de estados de **Versión de Atributo** gestiona el ciclo de vida completo de una versión. Comienza en `Borrador` tras la creación inicial. Requiere firma digital y justificación para transitar a `Vigente`. Una versión `Vigente` se cierra (`Cerrada`) cuando se crea una nueva versión, o puede ser `Restaurada` si se detecta un error histórico (creando una nueva versión con los datos antiguos). En caso de detectar anomalías criptográficas o fraude, la versión transita a `Invalidada`, bloqueándose permanentemente.

**Métricas de la Máquina:**

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 5 (Borrador, Vigente, Cerrada, Restaurada, Invalidada) |
| **Total de transiciones** | 6 |
| **Estados compuestos** | 1 (Version) |
| **Transiciones con guarda** | 4 |
| **Transiciones con acción** | 6 |
| **Tiempo promedio de transición** | < 500ms (p95) |

---

## 5. Diagrama de Máquina de Estados: Alerta (Anomalía/Tendencia)

### 5.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Detectada : detectar_cambio_anomalo_o_tendencia [umbral_excedido] / generar_alerta
    
    state "Alerta Clinica" as Alerta {
        state "Detectada" as Detectada {
            entry / registrar_en_audit_trail
            do / notificar_a_veterinario_y_propietario
        }
        
        state "EnRevision" as EnRevision {
            entry / asignar_a_veterinario
            do / evaluar_contexto_clinico
        }
        
        state "Resuelta" as Resuelta {
            entry / registrar_accion_correctiva
            exit / archivar_alerta
        }
        
        state "Descartada" as Descartada {
            entry / registrar_justificacion_descarte
            exit / archivar_alerta
        }
    }
    
    Detectada --> EnRevision : iniciar_revision [veterinario_asignado] / --
    EnRevision --> Resuelta : resolver_alerta [accion_correctiva_tomada] / --
    EnRevision --> Descartada : descartar_alerta [falso_positivo_confirmado] / --
    Resuelta --> [*] : --
    Descartada --> [*] : --
    
    note right of Detectada
        **Alerta Detectada:**
        - ML detectó anomalía o tendencia
        - Notificación automática enviada
        - Pendiente de revisión clínica
    end note
    
    note right of Resuelta
        **Alerta Resuelta:**
        - Acción correctiva documentada
        - Puede generar nueva versión de atributo
        - Cierre de ciclo de alerta
    end note
```

### 5.2. Descripción del Flujo de Alerta

**Resumen Ejecutivo:**

La máquina de estados de **Alerta Clínica** gestiona el ciclo de vida de las alertas generadas por el detector de anomalías y tendencias (ML). Comienza en `Detectada` cuando se excede un umbral configurable. Se notifica automáticamente al Veterinario y Propietario. El Veterinario la revisa (`EnRevision`) y la resuelve (`Resuelta`) con una acción correctiva, o la descarta (`Descartada`) si es un falso positivo. Cada transición queda registrada en el audit trail inmutable.

---

## 6. Diagrama de Máquina de Estados: Sincronización Externa

### 6.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Pendiente : crear_sincronizacion [atributo_actualizado] / agregar_a_cola
    
    state "Sincronizacion Externa" as Sync {
        state "Pendiente" as Pendiente {
            entry / establecer_prioridad
            do / esperar_turno_en_cola
        }
        
        state "Enviando" as Enviando {
            entry / iniciar_timeout
            do / enviar_payload_a_api_externa
        }
        
        state "Completada" as Completada {
            entry / registrar_confirmacion
            exit / actualizar_estado_en_bd
        }
        
        state "Fallida" as Fallida {
            entry / incrementar_contador_reintentos
            do / evaluar_backoff_exponencial
        }
        
        state "Bufferizada" as Bufferizada {
            entry / guardar_en_cola_local
            do / programar_reintento_automatico
        }
    }
    
    Pendiente --> Enviando : procesar_cola [api_externa_disponible] / --
    Enviando --> Completada : recibir_confirmacion [respuesta_200_ok] / --
    Enviando --> Fallida : recibir_error [respuesta_4xx_5xx_o_timeout] / --
    Fallida --> Bufferizada : activar_fallback [reintentos_agotados_o_circuit_breaker_abierto] / --
    Bufferizada --> Pendiente : reintentar_sincronizacion [tiempo_backoff_transcurrido] / --
    Completada --> [*] : --
    
    note right of Enviando
        **Enviando:**
        - Timeout configurable (500ms-2000ms)
        - Circuit breaker activo
        - Payload firmado y cifrado
    end note
    
    note right of Bufferizada
        **Bufferizada:**
        - Fallback asíncrono activado
        - Reintento con backoff exponencial
        - Garantía de entrega eventual
    end note
```

### 6.2. Descripción del Flujo de Sincronización

**Resumen Ejecutivo:**

La máquina de estados de **Sincronización Externa** gestiona el ciclo de vida de la sincronización con UMA-15, UMA-17 y SENASA. Comienza en `Pendiente` cuando se actualiza un atributo. Transita a `Enviando` cuando la API externa está disponible. Si recibe confirmación, pasa a `Completada`. Si falla, pasa a `Fallida` y evalúa reintentos. Si los reintentos se agotan o el circuit breaker se abre, pasa a `Bufferizada`, donde se guarda en cola local para reintento automático con backoff exponencial, garantizando la entrega eventual.

---

## 7. Descripción Detallada de Estados y Transiciones

### 7.1. Estados de la Máquina Principal (Versión de Atributo)

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Borrador** | `validar_permisos` | `completar_justificacion` | `firmar_digitalmente` | Datos incompletos, no visible |
| **Vigente** | `establecer_valid_from` | `sincronizar_con_sistemas_externos` | `establecer_valid_to` | `valid_to IS NULL`, visible, sincronizado |
| **Cerrada** | `archivar_historial` | Ninguna | Ninguna | `valid_to != NULL`, preservada |
| **Restaurada** | `crear_nueva_version_con_datos_historicos` | `auditar_restauracion` | Ninguna | Nueva versión creada, audit trail específico |
| **Invalidada** | `bloquear_modificaciones` | `notificar_a_seguridad` | Ninguna | Bloqueada permanentemente, no visible |

### 7.2. Transiciones de la Máquina Principal (Versión de Atributo)

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Borrador` | `crear_version` | `[datos_validos]` | `inicializar_snapshot_o_delta` | < 100ms |
| `Borrador` | `Vigente` | `activar_version` | `[firma_digital_valida AND justificacion_longitud >= 30]` | `sellar_con_pqc_ltv` | < 500ms |
| `Vigente` | `Cerrada` | `crear_nueva_version` | `[nueva_version_creada]` | `cerrar_temporalmente` | < 50ms |
| `Vigente` | `Restaurada` | `solicitar_restauracion` | `[veterinario_autorizado AND firma_valida]` | `crear_version_historica` | < 500ms |
| `Vigente` | `Invalidada` | `detectar_fraude` | `[anomalia_criptografica]` | `bloquear_version` | < 100ms |
| `Restaurada` | `Vigente` | `activar_version_restaurada` | `[validacion_exitosa]` | `establecer_como_vigente` | < 200ms |

### 7.3. Estados de la Máquina de Alerta

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Detectada** | `registrar_en_audit_trail` | `notificar_a_veterinario_y_propietario` | Ninguna | Umbral excedido, notificación enviada |
| **EnRevision** | `asignar_a_veterinario` | `evaluar_contexto_clinico` | Ninguna | Veterinario asignado, en evaluación |
| **Resuelta** | `registrar_accion_correctiva` | Ninguna | `archivar_alerta` | Acción documentada, ciclo cerrado |
| **Descartada** | `registrar_justificacion_descarte` | Ninguna | `archivar_alerta` | Falso positivo confirmado, justificada |

### 7.4. Transiciones de la Máquina de Alerta

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Detectada` | `detectar_cambio_anomalo_o_tendencia` | `[umbral_excedido]` | `generar_alerta` | < 200ms |
| `Detectada` | `EnRevision` | `iniciar_revision` | `[veterinario_asignado]` | Ninguna | < 50ms |
| `EnRevision` | `Resuelta` | `resolver_alerta` | `[accion_correctiva_tomada]` | Ninguna | < 100ms |
| `EnRevision` | `Descartada` | `descartar_alerta` | `[falso_positivo_confirmado]` | Ninguna | < 100ms |

### 7.5. Estados de la Máquina de Sincronización

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Pendiente** | `establecer_prioridad` | `esperar_turno_en_cola` | Ninguna | En cola, prioridad asignada |
| **Enviando** | `iniciar_timeout` | `enviar_payload_a_api_externa` | Ninguna | Timeout activo, payload firmado |
| **Completada** | `registrar_confirmacion` | Ninguna | `actualizar_estado_en_bd` | Confirmación recibida, actualizado |
| **Fallida** | `incrementar_contador_reintentos` | `evaluar_backoff_exponencial` | Ninguna | Error recibido, reintentos < max |
| **Bufferizada** | `guardar_en_cola_local` | `programar_reintento_automatico` | Ninguna | Fallback activado, reintento programado |

### 7.6. Transiciones de la Máquina de Sincronización

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Pendiente` | `crear_sincronizacion` | `[atributo_actualizado]` | `agregar_a_cola` | < 50ms |
| `Pendiente` | `Enviando` | `procesar_cola` | `[api_externa_disponible]` | Ninguna | < 100ms |
| `Enviando` | `Completada` | `recibir_confirmacion` | `[respuesta_200_ok]` | Ninguna | < 2000ms |
| `Enviando` | `Fallida` | `recibir_error` | `[respuesta_4xx_5xx_o_timeout]` | Ninguna | < 2000ms |
| `Fallida` | `Bufferizada` | `activar_fallback` | `[reintentos_agotados_o_circuit_breaker_abierto]` | Ninguna | < 100ms |
| `Bufferizada` | `Pendiente` | `reintentar_sincronizacion` | `[tiempo_backoff_transcurrido]` | Ninguna | < 50ms |

---

## 8. Matriz de Estados vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Estado / Transición | RFs Cubiertos | % Cobertura |
|---------------------|---------------|-------------|
| **Borrador (Estado)** | RF-001 | 3.8% |
| **Vigente (Estado)** | RF-001, RF-002, RF-023, RF-024 | 15.4% |
| **Cerrada (Estado)** | RF-001, RF-003 | 7.7% |
| **Restaurada (Estado)** | RF-006 | 3.8% |
| **Invalidada (Estado)** | RF-015 | 3.8% |
| **Detectada (Alerta)** | RF-019, RF-020 | 7.7% |
| **Resuelta (Alerta)** | RF-019, RF-020 | 7.7% |
| **Completada (Sync)** | RF-023, RF-024, RF-021 | 11.5% |
| **Bufferizada (Sync)** | RF-026 | 3.8% |
| **crear_version (Transición)** | RF-001, RF-014, RF-016, RF-018 | 15.4% |
| **activar_version (Transición)** | RF-015 | 3.8% |
| **TOTAL** | **26 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001, RNF-004 | 100% |
| **Seguridad** | RNF-005, RNF-007, RNF-008, RNF-010 | 100% |
| **Usabilidad** | RNF-009, RNF-011 | 100% |
| **Escalabilidad** | RNF-014, RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Manejo de Race Conditions

| Escenario | Mitigación en Máquina de Estados |
|-----------|----------------------------------|
| **Doble creación de versión simultánea** | Optimistic locking (`version` field) en la entidad `AtributoVersionado`. La segunda creación fallará con `OptimisticLockingError`. |
| **Cierre de versión concurrente** | Distributed lock en Redis por `atributo_id` durante la transición `Vigente --> Cerrada`. |
| **Resolución de alerta concurrente** | Estado `EnRevision` bloquea otras resoluciones hasta que se complete la transición. |
| **Reintentos de sincronización duplicados** | Job scheduler con distributed lock por `sincronizacion_id` para evitar reintentos duplicados. |

### 9.2. Sincronización Asíncrona

La transición `Borrador --> Vigente` inicia procesos asíncronos (sincronización con UMA-15/17, notificación a SENASA, detección ML). La máquina de estados de **Sincronización Externa** maneja estos procesos de forma independiente, permitiendo reintentos y fallbacks sin bloquear la operación del usuario, cumpliendo con el principio de **Graceful Degradation** (SM9).

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Transición

| Transición | p50 | p95 | p99 | SLA | Timeout |
|------------|-----|-----|-----|-----|---------|
| `crear_version` | 50ms | 90ms | 100ms | < 100ms | 500ms |
| `activar_version` | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| `cerrar_version` | 25ms | 45ms | 50ms | < 50ms | 200ms |
| `restaurar_version` | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| `invalidar_version` | 50ms | 90ms | 100ms | < 100ms | 500ms |
| `generar_alerta` | 100ms | 180ms | 200ms | < 200ms | 500ms |
| `resolver_alerta` | 50ms | 90ms | 100ms | < 100ms | 500ms |
| `iniciar_sincronizacion` | 25ms | 45ms | 50ms | < 50ms | 200ms |
| `enviar_sincronizacion` | 500ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| `bufferizar_sincronizacion` | 50ms | 90ms | 100ms | < 100ms | 500ms |

### 10.2. Optimizaciones de Performance en Transiciones

| Optimización | Transición Afectada | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Validación en caché** | `crear_version` | -50% latencia | Cache de rangos y unidades |
| **Sellado asíncrono** | `activar_version` | No bloquea | Buffer + retry para PQC |
| **Batch alerts** | `generar_alerta` | -40% latencia | Agrupar detecciones ML |
| **Optimistic locking** | Todas | -70% contención | Campo `version` con check atómico |
| **Circuit breakers** | `enviar_sincronizacion` | Previene cascading failures | Resilience4j |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares en Transiciones

| Estándar | Requisito | Transición que lo cumple | Verificación |
|----------|-----------|--------------------------|--------------|
| **GDPR Art. 16** | Derecho de rectificación | `Vigente --> Restaurada` | Legal audit |
| **GDPR Art. 20** | Derecho a la portabilidad | `Completada (Sync)` con HL7 FHIR | Legal audit |
| **SENASA Res. 211/2019** | Notificación de atributos críticos | `Enviando --> Completada` (SENASA) | Integration test |
| **Ley 14.346** | Trazabilidad histórica | `exit / archivar_historial` en todos los estados | Legal audit |
| **ISO 27001 A.12** | Audit trail inmutable | Todas las transiciones con `entry` y `exit` | Internal audit |
| **SOC 2 Type II** | Controles de acceso | `Borrador --> Vigente [firma_digital_valida]` | External audit |
| **HL7 FHIR R4** | Interoperabilidad clínica | `Completada (Sync)` con FHIR Bundle | Integration test |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación en Máquina de Estados | Verificación |
|-----------------|--------------------------------------|--------------|
| **Transparency** | Historial visible en `exit` de cada estado | UX test |
| **Accountability** | Firma PQC + LTV en cada transición | Crypto audit |
| **Data Minimization** | Solo se almacena lo necesario en `Borrador` | Privacy audit |
| **No Repudio** | Firma digital obligatoria en `activar_version` | Security audit |
| **Right to Rectification** | Transición `Restaurada` con justificación | Legal audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Estados (Borrador, Vigente, etc.)** | `04_Initial_Domain_Model.md` (Entidades) |
| **Transiciones** | `03_Activity_Diagram.md` (Flujos) |
| **Guardas** | `01_Requirements_Specification.md` (Reglas de negocio) |
| **Acciones** | `08_Final_Class_Design.md` (Métodos de clase) |

### 12.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (Enum de estados) |
| **Transiciones** | `07_Sequence_Diagram.md` (Mensajes entre objetos) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (Criterios BDD) |
| **Acciones** | `08_Final_Class_Design.md` (Implementación de métodos) |

### 12.3. Matriz de Trazabilidad de Estados

| Estado / Transición | Estados (05) | RFs (01) | RNFs (01) | Reglas (BR) | Clases (08) | Tests (13) |
|---------------------|--------------|----------|-----------|-------------|-------------|------------|
| **Borrador** | Borrador | RF-001 | RNF-001 | BR-10-001 | Version | UMA-10-T-S-01 |
| **Vigente** | Vigente | RF-001, RF-002 | RNF-001, RNF-005 | BR-10-002, BR-10-003 | Version | UMA-10-T-S-02 |
| **Cerrada** | Cerrada | RF-001 | RNF-005 | BR-10-001 | Version | UMA-10-T-S-03 |
| **Restaurada** | Restaurada | RF-006 | RNF-005, RNF-009 | BR-10-013 | Version | UMA-10-T-S-04 |
| **Invalidada** | Invalidada | RF-015 | RNF-010 | BR-10-008 | Version | UMA-10-T-S-05 |
| **Detectada** | Detectada | RF-019, RF-020 | RNF-009 | BR-10-011 | AlertaAnomalia | UMA-10-T-S-06 |
| **Resuelta** | Resuelta | RF-019, RF-020 | RNF-009 | BR-10-011 | AlertaAnomalia | UMA-10-T-S-07 |
| **Completada (Sync)** | Completada | RF-023, RF-024, RF-021 | RNF-001 | BR-10-010 | Sincronizador | UMA-10-T-S-08 |
| **Bufferizada (Sync)** | Bufferizada | RF-026 | RNF-001 | BR-10-015 | FallbackManager | UMA-10-T-S-09 |
| **crear_version** | [*] --> Borrador | RF-001, RF-014, RF-016, RF-018 | RNF-001, RNF-007, RNF-009 | BR-10-001, BR-10-006, BR-10-007 | AtributoVersionadoFactory | UMA-10-T-T-01 |
| **activar_version** | Borrador --> Vigente | RF-015 | RNF-008, RNF-010 | BR-10-008 | Version | UMA-10-T-T-02 |
| **cerrar_version** | Vigente --> Cerrada | RF-001 | RNF-001 | BR-10-001 | Version | UMA-10-T-T-03 |
| **restaurar_version** | Vigente --> Restaurada | RF-006 | RNF-005, RNF-009 | BR-10-013 | Version | UMA-10-T-T-04 |
| **invalidar_version** | Vigente --> Invalidada | RF-015 | RNF-010 | BR-10-008 | Version | UMA-10-T-T-05 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SM-10-001: Estados Explícitos para el Ciclo de Vida de la Versión

- **Estado**: ✅ Accepted
- **Contexto:** Las versiones de atributos tienen un ciclo de vida complejo que va más allá de simple "activo/inactivo". Requieren estados para borrador, vigencia, cierre, restauración e invalidación.
- **Decisión:** Modelar 5 estados explícitos (`Borrador`, `Vigente`, `Cerrada`, `Restaurada`, `Invalidada`) con transiciones bien definidas y guardas estrictas.
- **Consecuencias**:
  - ✅ Claridad en el ciclo de vida de la versión.
  - ✅ Prevención de estados inválidos (ej: versión vigente sin firma digital).
  - ✅ Soporte nativo para GDPR Art. 16 (rectificación mediante `Restaurada`).
  - ⚠️ Mayor complejidad en la máquina de estados.
  - ⚠️ Requiere manejo de estados intermedios en la UI.

### 13.2. ADR-SM-10-002: Guardas Estrictas con Firma Digital y Justificación

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en atributos clínicos críticos son sensibles y propensos a fraude o error médico.
- **Decisión:** La transición `Borrador --> Vigente` debe tener guardas estrictas: `[firma_digital_valida AND justificacion_longitud >= 30]`.
- **Consecuencias**:
  - ✅ Máxima seguridad y prevención de fraude.
  - ✅ Cumplimiento de SOC 2 y normativas clínicas.
  - ⚠️ Fricción adicional para el veterinario.
  - ⚠️ Requiere validación robusta de certificados digitales.

### 13.3. ADR-SM-10-003: Máquina de Estados Separada para Sincronización Asíncrona

- **Estado**: ✅ Accepted
- **Contexto:** La sincronización con UMA-15, UMA-17 y SENASA es asíncrona y propensa a fallos de red o timeouts.
- **Decisión:** Modelar una máquina de estados separada (`Pendiente`, `Enviando`, `Completada`, `Fallida`, `Bufferizada`) para gestionar la sincronización de forma independiente al ciclo de vida de la versión.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de APIs externas.
  - ✅ Soporte nativo para fallback con backoff exponencial.
  - ✅ Visibilidad clara del estado de sincronización.
  - ⚠️ Dos máquinas de estados que mantener.
  - ⚠️ Requiere coordinación entre la máquina de Versión y la de Sincronización.

### 13.4. ADR-SM-10-004: Estado `Invalidada` para Bloqueo de Seguridad

- **Estado**: ✅ Accepted
- **Contexto:** En caso de detectar anomalías criptográficas, fraude o manipulación de datos, se requiere un estado terminal que bloquee la versión permanentemente.
- **Decisión:** Introducir el estado `Invalidada` como estado final (sink state) que bloquea cualquier modificación posterior y notifica al equipo de seguridad.
- **Consecuencias**:
  - ✅ Contención inmediata de incidentes de seguridad.
  - ✅ Prevención de propagación de datos comprometidos.
  - ✅ Audit trail específico para invalidaciones.
  - ⚠️ Requiere proceso manual de revisión por Security Lead para levantar la invalidación (si aplica).

### 13.5. ADR-SM-10-005: Acciones de Salida (Exit) para Cierre Temporal

- **Estado**: ✅ Accepted
- **Contexto:** La integridad temporal es crítica. Cuando una versión pierde su vigencia, debe registrarse explícitamente el momento exacto.
- **Decisión:** Cada transición que sale del estado `Vigente` debe ejecutar una acción de salida `exit / establecer_valid_to` que registre el timestamp de cierre.
- **Consecuencias**:
  - ✅ Integridad temporal garantizada.
  - ✅ Consultas "as of date" precisas.
  - ⚠️ Overhead de escritura adicional en cada transición de salida.
  - ⚠️ Requiere transacción ACID para asegurar consistencia entre el cambio de estado y el registro temporal.

### 13.6. ADR-SM-10-006: Máquina de Estados para Alertas Clínicas con ML

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas generadas por el detector de anomalías y tendencias requieren un flujo de revisión clínica estructurado.
- **Decisión:** Modelar una máquina de estados específica para alertas (`Detectada`, `EnRevision`, `Resuelta`, `Descartada`) con notificaciones automáticas y asignación de responsables.
- **Consecuencias**:
  - ✅ Gestión estructurada de alertas clínicas.
  - ✅ Trazabilidad de la revisión veterinaria.
  - ✅ Prevención de alertas ignoradas.
  - ⚠️ Requiere integración con sistema de notificaciones.
  - ⚠️ Necesita UI específica para gestión de alertas.

### 13.7. ADR-SM-10-007: Fallback con Estado `Bufferizada` y Backoff Exponencial

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos prolongados de APIs externas no deben perder datos de sincronización.
- **Decisión:** Implementar el estado `Bufferizada` con reintentos automáticos usando backoff exponencial (1min, 5min, 15min, 1h, 6h) y reconciliación periódica.
- **Consecuencias**:
  - ✅ Garantía de entrega eventual (eventual consistency).
  - ✅ No saturación de APIs externas durante caídas.
  - ✅ Visibilidad de sincronizaciones pendientes.
  - ⚠️ Requiere storage persistente para la cola de buffer.
  - ⚠️ Complejidad de manejo de reintentos y reconciliación.

### 13.8. ADR-SM-10-008: Transición `Restaurada` como Nueva Versión (No Modificación)

- **Estado**: ✅ Accepted
- **Contexto:** La restauración de una versión anterior no debe modificar el historial existente, sino crear una nueva versión con los datos históricos.
- **Decisión:** La transición `Vigente --> Restaurada` no modifica la versión histórica, sino que crea una nueva versión en estado `Borrador` con los datos de la versión seleccionada, que luego pasa a `Vigente`.
- **Consecuencias**:
  - ✅ Integridad del historial preservada (inmutabilidad).
  - ✅ Trazabilidad completa de la restauración.
  - ✅ Cumplimiento de GDPR Art. 16 con audit trail.
  - ⚠️ El historial puede crecer más rápido.
  - ⚠️ Requiere validación de rangos actuales al restaurar.

### 13.9. ADR-SM-10-009: Optimistic Locking en Transiciones Críticas

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar el mismo atributo simultáneamente (ej: veterinario y coordinador).
- **Decisión:** Implementar optimistic locking con campo `version` en la entidad `AtributoVersionado` como guarda implícita en todas las transiciones de escritura.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones.
  - ✅ Mejor performance que pessimistic locking.
  - ✅ Detección temprana de conflictos.
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 13.10. ADR-SM-10-010: Estados Finales Explícitos para Cierre de Ciclo

- **Estado**: ✅ Accepted
- **Contexto:** Las máquinas de estados deben tener estados finales claros para evitar "zombie states" (estados huérfanos sin salida).
- **Decisión:** Definir `[*]` como estado final para `Cerrada`, `Invalidada`, `Resuelta`, `Descartada` y `Completada`, indicando el fin del ciclo de vida activo.
- **Consecuencias**:
  - ✅ Claridad en el ciclo de vida.
  - ✅ Prevención de estados huérfanos.
  - ✅ Facilita el archiving y purga de datos antiguos.
  - ⚠️ Requiere políticas de retención claras para datos en estados finales.

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación en Máquina de Estados | Owner |
|----|--------|------|--------|-------|----------------------------------|-------|
| **RISK-SM-10-001** | Versión atascada en estado `Borrador` | 3 | 3 | 9 | Timeout automático + notificación al veterinario para completar justificación. | Architect |
| **RISK-SM-10-002** | Sincronización atascada en estado `Enviando` | 2 | 4 | 8 | Timeout estricto (2000ms) + transición a `Fallida` + retry. | Integration Lead |
| **RISK-SM-10-003** | Pérdida de historial por fallo en transición `Vigente --> Cerrada` | 1 | 5 | 5 | Acción `exit` dentro de la misma transacción ACID que el cambio de estado. | DBA Lead |
| **RISK-SM-10-004** | Alerta ignorada en estado `Detectada` | 3 | 4 | 12 | Escalado automático a `EnRevision` tras 24h sin acción + notificación a supervisor. | Product Owner |
| **RISK-SM-10-005** | Race condition en restauración de versión | 2 | 4 | 8 | Optimistic locking (`version`) + distributed lock en `atributo_id` durante la transición. | Architect |
| **RISK-SM-10-006** | Falso positivo en alerta ML atascado en `EnRevision` | 3 | 3 | 9 | Opción de `Descartada` con justificación obligatoria + feedback al modelo ML. | Data Scientist |
| **RISK-SM-10-007** | Buffer de sincronización crece indefinidamente | 2 | 4 | 8 | Límite de cola + alertas de SRE + purga de bufferizados > 30 días. | SRE Lead |
| **RISK-SM-10-008** | Transición a `Invalidada` por error de sistema | 1 | 5 | 5 | Requiere confirmación manual de Security Lead + audit trail específico. | Security Lead |
| **RISK-SM-10-009** | Inconsistencia temporal entre `valid_from` y `valid_to` | 2 | 4 | 8 | Guarda estricta `[valid_from < valid_to]` + trigger de BD de no superposición. | DBA Lead |
| **RISK-SM-10-010** | Firma digital expirada durante transición | 2 | 3 | 6 | Validación de vigencia de certificado en la guarda + alerta de renovación. | Security Lead |
| **RISK-SM-10-011** | Sincronización completada pero no confirmada por API externa | 2 | 3 | 6 | Idempotency keys + reconciliación periódica para verificar estado real. | Integration Lead |
| **RISK-SM-10-012** | ML detector genera demasiadas alertas (alert fatigue) | 3 | 3 | 9 | Ajuste dinámico de umbrales + agrupación de alertas similares. | Data Scientist |
| **RISK-SM-10-013** | Versión `Restaurada` fuera de rango actual | 2 | 4 | 8 | Guarda `[valor_en_rango_actual]` en la transición + advertencia al veterinario. | QA Lead |
| **RISK-SM-10-014** | Fallo en sellado PQC durante transición a `Vigente` | 1 | 5 | 5 | La transacción ACID falla completamente si KIZUSHI falla (consistencia fuerte). | SRE Lead |
| **RISK-SM-10-015** | Usuario sin permisos intenta transición crítica | 2 | 4 | 8 | Guarda `[actor_tiene_permiso]` validada en backend antes de cualquier transición. | Security Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Fuente de reglas de negocio y requisitos |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso que disparan transiciones |
| `03_Activity_Diagram.md` (UMA-10) | Flujos de actividad que mapean a transiciones |
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades y VOs que contienen los estados |
| `07_Sequence_Diagram.md` (UMA-10) | Interacciones que ocurren durante las transiciones |
| `08_Final_Class_Design.md` (UMA-10) | Implementación de la lógica de estados y guardas |
| `14_Acceptance_Criteria_BDD.md` (UMA-10) | Criterios de aceptación basados en transiciones |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en acciones de salida (KIZUSHI) |
| `10_Privacy_Framework.md` | Privacidad en justificaciones y alertas |
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados y transiciones |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Estados compuestos y jerarquía |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Estados de recursos clínicos |
| **GDPR Art. 16** | Unión Europea | https://gdpr.eu/article-16/ | Derecho de rectificación en transiciones |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica en acciones de salida |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | Mermaid (`stateDiagram-v2`), PlantUML | Diagramas de máquina de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de máquinas de estados en código |
| **Testing** | XState Test, Jest | Tests de cobertura de estados y transiciones |
| **Documentation** | Markdown, Git | Versionado |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del diagrama de máquina de estados con 3 máquinas (Versión, Alerta, Sincronización), descripción detallada de estados/transiciones, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama de Máquina de Estados Principal en Mermaid (source code)
- **Anexo B:** Diagrama de Máquina de Estados: Alerta en Mermaid (source code)
- **Anexo C:** Diagrama de Máquina de Estados: Sincronización en Mermaid (source code)
- **Anexo D:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo E:** Reglas de Negocio Aplicadas a Guardas (mapeo completo)
- **Anexo F:** UML 2.5 State Machine Specification
- **Anexo G:** Harel Statecharts Paper
- **Anexo H:** HL7 FHIR R4 State Specifications
- **Anexo I:** UCUM Specification
- **Anexo J:** SENASA Resolución 211/2019
- **Anexo K:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo L:** GDPR Art. 5, 7, 16, 20
- **Anexo M:** Procedimiento de Restauración de Versiones
- **Anexo N:** Procedimiento de Invalidación de Versiones por Seguridad
- **Anexo O:** Procedimiento de Fallback y Reconciliación de Sincronización
- **Anexo P:** Procedimiento de Gestión de Alertas Clínicas
- **Anexo Q:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo R:** Umbrales Configurables para Alertas de Cambio Anómalo
- **Anexo S:** Matriz de Coherencia entre Atributos Relacionados

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico, la trazabilidad clínica y la sincronización regulatoria en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de máquina de estados del UC UMA-10. Acceso obligatorio para Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Legal Counsel, Compliance Officers y auditores.</i>
</div>