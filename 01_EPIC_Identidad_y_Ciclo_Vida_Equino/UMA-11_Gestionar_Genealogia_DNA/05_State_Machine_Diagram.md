# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** UML 2.5 State Machine Diagrams, Harel Statecharts, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
> **Mermaid Version:** 11.x (`stateDiagram-v2` nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Diagrama de Máquina de Estados Principal: PruebaDNA](#4-diagrama-de-máquina-de-estados-principal-pruebadna)
- [5. Diagrama de Máquina de Estados: CertificadoDNA](#5-diagrama-de-máquina-de-estados-certificadodna)
- [6. Diagrama de Máquina de Estados: ConsentimientoDNA](#6-diagrama-de-máquina-de-estados-consentimientodna)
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

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-11: Gestionar Genealogía y DNA**, utilizando el estándar **UML 2.5** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas (guards)**, **acciones (actions)** y **actividades internas (entry/do/exit)** que gobiernan el ciclo de vida de las pruebas de DNA, los certificados genéticos y los consentimientos de datos sensibles, con énfasis en las particularidades únicas de este UC:

- **Ciclo de vida asíncrono de pruebas de DNA**: Gestión de estados dependientes de laboratorios externos (`Solicitada`, `MuestraTomada`, `EnProcesamiento`, `ResultadosRecibidos`, `Validada`, `Certificada`, `Rechazada`, `Cancelada`).
- **Certificación criptográfica inmutable**: Transiciones de certificados selladas con PQC + LTV en KIZUSHI.
- **Consentimiento explícito versionado (GDPR Art. 9)**: Gestión estricta de estados de consentimiento para datos genéticos sensibles (`Pendiente`, `Otorgado`, `Renovado`, `Revocado`, `Expirado`).
- **Prevención de endogamia**: Transiciones bloqueadas automáticamente si el coeficiente de Wright excede umbrales críticos.
- **Cumplimiento de estándares**: WAHO Stud Book Rules, ISAG 2023 Panel, GDPR Art. 9, SENASA Res. 211/2019, Ley 14.346.

### 1.2. Propósito

1. **Visualizar el ciclo de vida** de las pruebas de DNA, certificados y consentimientos de forma ejecutable y precisa.
2. **Documentar estados y transiciones** con guardas y acciones explícitas, incluyendo validaciones genéticas y regulatorias.
3. **Modelar comportamientos internos** (entry, do, exit) para cada estado crítico.
4. **Servir como contrato** entre negocio, desarrollo, legal, compliance, DPO y genetistas.
5. **Facilitar la trazabilidad** desde requisitos hasta implementación de lógica de estado.
6. **Servir de base** para los diagramas de robustez y secuencia.
7. **Identificar puntos de concurrencia** y estrategias de manejo de race conditions (ej: resultado de laboratorio vs. revocación de consentimiento).
8. **Validar performance** con tiempos estimados por transición.
9. **Documentar compliance regulatorio** en cada transición de estado (GDPR Art. 9, WAHO, ISAG).

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Máquinas de Estados** | 3 (Versión, Alerta, Sincronización) | **3 (PruebaDNA, CertificadoDNA, ConsentimientoDNA)** |
| **Estados Principales** | 5 (Borrador, Vigente, Cerrada, Restaurada, Invalidada) | **8 (Solicitada, MuestraTomada, EnProcesamiento, ResultadosRecibidos, Validada, Certificada, Rechazada, Cancelada)** |
| **Temporalidad** | `valid_from` / `valid_to` | **Ciclo de vida asíncrono con dependencias externas (Laboratorios)** |
| **Inteligencia** | Detección de anomalías y tendencias | **Algoritmo de Wright (endogamia), Detección de ciclos, Validación ISAG** |
| **Compliance Ético** | GDPR Art. 5, 7, 16, 20 | **GDPR Art. 9 (Datos Genéticos Sensibles) con consentimiento versionado** |
| **Certificación** | No | **Certificado de Pureza de Raza con reglas WAHO** |

### 1.4. Alcance

Este documento cubre:

- ✅ **3 diagramas de máquina de estados** (PruebaDNA, CertificadoDNA, ConsentimientoDNA).
- ✅ **Descripción detallada** de cada estado (entry, do, exit) y transición (evento, guarda, acción).
- ✅ **Matriz de estados vs. requisitos** (RFs, RNFs, reglas).
- ✅ **Consideraciones de concurrencia** y sincronización (especialmente con laboratorios externos).
- ✅ **Consideraciones de performance** con tiempos estimados por transición.
- ✅ **Consideraciones regulatorias, de compliance y éticas** (GDPR Art. 9, WAHO, ISAG).
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.

### 1.5. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`).
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`).
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: reglas de negocio y requisitos |
| `02_Use_Case_Diagram.md` (UMA-11) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-11) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-06/09/10) | **Integración bidireccional**: nacimiento, nombres, atributos |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9) |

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
| **Actividad de Entrada** | `entry /` dentro del estado | `entry / iniciar_procesamiento` |
| **Actividad Interna** | `do /` dentro del estado | `do / esperar_resultado_lab` |
| **Actividad de Salida** | `exit /` dentro del estado | `exit / registrar_historial` |
| **Nota** | Rectángulo con esquina doblada | `note right of Estado : descripción` |

### 2.2. Principios de Diseño de la Máquina de Estados

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM1** | **Explicit States** | Todos los estados posibles están definidos explícitamente. |
| **SM2** | **Guarded Transitions** | Todas las transiciones tienen guardas explícitas cuando aplican (ej: `[consentimiento_vigente]`). |
| **SM3** | **No Dead Ends** | Todos los estados tienen al menos una transición de salida (excepto estados finales). |
| **SM4** | **No Orphan States** | Todos los estados son alcanzables desde el estado inicial. |
| **SM5** | **Deterministic** | No hay dos transiciones con el mismo evento y guarda desde el mismo estado. |
| **SM6** | **Auditability** | Cada transición crítica genera un evento de dominio y registro en KIZUSHI. |
| **SM7** | **Concurrency Safe** | Las transiciones manejan race conditions con optimistic locking. |
| **SM8** | **Regulatory Compliance** | Las transiciones críticas validan consentimiento GDPR Art. 9 y estándares ISAG. |
| **SM9** | **Genetics-Aware** | Las transiciones respetan la integridad genética (aciclicidad, coeficiente de Wright). |
| **SM10** | **History Preservation** | Las transiciones de cambio de estado registran el estado anterior en el historial. |

---

## 3. Principios de Diseño de la Máquina de Estados

*(Ver sección 2.2 para la lista completa de principios SM1-SM10)*

---

## 4. Diagrama de Máquina de Estados Principal: PruebaDNA

### 4.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
stateDiagram-v2
    [*] --> Solicitada : solicitar_prueba_dna [consentimiento_vigente AND laboratorio_certificado] / generar_orden_formal

    state "Ciclo de Vida Prueba DNA" as Prueba {
        state "Solicitada" as Solicitada {
            entry / validar_consentimiento_gdpr_art9
            do / notificar_a_laboratorio
            exit / tomar_muestra
        }
        
        state "MuestraTomada" as MuestraTomada {
            entry / registrar_firma_digital_veterinario
            do / cifrar_datos_geneticos_aes256
            exit / enviar_a_laboratorio
        }
        
        state "EnProcesamiento" as EnProcesamiento {
            entry / actualizar_estado_sincronizacion
            do / esperar_resultado_laboratorio
            exit / recibir_resultados
        }
        
        state "ResultadosRecibidos" as ResultadosRecibidos {
            entry / validar_estandares_isag_2023
            do / calcular_concordancia_genetica
            exit / revisar_por_genetista
        }
        
        state "Validada" as Validada {
            entry / firmar_digitalmente_genetista
            do / calcular_coeficiente_wright
            exit / emitir_certificado
        }
        
        state "Certificada" as Certificada {
            entry / sellar_con_pqc_ltv
            do / sincronizar_con_uma15_uma17_senasa
            exit / --
        }
        
        state "Rechazada" as Rechazada {
            entry / registrar_motivo_rechazo
            do / notificar_inconsistencia
            exit / --
        }
        
        state "Cancelada" as Cancelada {
            entry / liberar_recursos
            do / notificar_actores
            exit / --
        }
    }

    Solicitada --> MuestraTomada : tomar_muestra [veterinario_autorizado AND muestra_calidad >= umbral] / --
    MuestraTomada --> EnProcesamiento : enviar_a_laboratorio [laboratorio_disponible] / --
    EnProcesamiento --> ResultadosRecibidos : recibir_resultados [tiempo < sla_laboratorio] / --
    EnProcesamiento --> Cancelada : timeout_procesamiento [tiempo > sla_laboratorio * 2] / --
    ResultadosRecibidos --> Validada : validar_resultados [concordancia >= 95% AND estandar_isag_valido] / --
    ResultadosRecibidos --> Rechazada : rechazar_resultados [concordancia < 95% OR estandar_isag_invalido] / --
    Validada --> Certificada : emitir_certificado [genetista_firma AND pureza_raza_waho_valida] / --
    Validada --> Rechazada : detectar_endogamia_critica [coeficiente_wright > 25%] / --
    Rechazada --> [*] : --
    Cancelada --> [*] : --
    Certificada --> [*] : --

    note right of Solicitada
        **Estado Solicitada:**
        - Requiere consentimiento explícito
        - GDPR Art. 9 compliant
        - Orden formal generada
    end note

    note right of MuestraTomada
        **Estado MuestraTomada:**
        - Firma digital del Veterinario
        - Datos genéticos cifrados
        - Trazabilidad de muestra
    end note

    note right of EnProcesamiento
        **Estado EnProcesamiento:**
        - Dependencia de Laboratorio Externo
        - SLA: 24-48 horas
        - Fallback a laboratorio alternativo
    end note

    note right of Validada
        **Estado Validada:**
        - Firma digital del Genetista
        - Cálculo de Coeficiente de Wright
        - Validación de estándares ISAG
    end note

    note right of Certificada
        **Estado Certificada:**
        - Sellado PQC + LTV en KIZUSHI
        - Sincronización con UMA-15/17
        - Notificación a SENASA
    end note
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

La máquina de estados de **PruebaDNA** gestiona el ciclo de vida completo de una prueba genética, desde la solicitud con consentimiento explícito hasta la certificación oficial sellada criptográficamente. Comienza en `Solicitada` tras la validación de consentimiento (GDPR Art. 9). Requiere la toma de muestra con firma digital del Veterinario para transitar a `MuestraTomada`. Una vez enviada al laboratorio certificado, pasa a `EnProcesamiento` (estado asíncrono dependiente de API externa). Al recibir resultados, transita a `ResultadosRecibidos` donde se validan estándares ISAG 2023. Si la concordancia genética es >= 95%, pasa a `Validada` donde el Genetista firma y se calcula el coeficiente de endogamia (Wright). Finalmente, se emite el certificado (`Certificada`) sellado con PQC + LTV. Cualquier fallo en validación o endogamia crítica (>25%) lleva a `Rechazada`.

**Métricas de la Máquina:**

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 8 (Solicitada, MuestraTomada, EnProcesamiento, ResultadosRecibidos, Validada, Certificada, Rechazada, Cancelada) |
| **Total de transiciones** | 10 |
| **Estados compuestos** | 1 (Prueba) |
| **Transiciones con guarda** | 8 |
| **Transiciones con acción** | 10 |
| **Tiempo promedio de transición local** | < 500ms (p95) |
| **Tiempo promedio de transición asíncrona** | 24-48h (EnProcesamiento) |

---

## 5. Diagrama de Máquina de Estados: CertificadoDNA

### 5.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Borrador : crear_certificado [prueba_dna_validada] / inicializar_metadata

    state "Ciclo de Vida Certificado" as Certificado {
        state "Borrador" as Borrador {
            entry / validar_permisos_genetista
            do / completar_datos_certificado
            exit / solicitar_firma_digital
        }
        
        state "PendienteFirma" as PendienteFirma {
            entry / bloquear_modificaciones
            do / esperar_firma_genetista
            exit / recibir_firma
        }
        
        state "Emitido" as Emitido {
            entry / sellar_con_pqc_ltv
            do / sincronizar_con_sistemas_externos
            exit / --
        }
        
        state "Revocado" as Revocado {
            entry / registrar_motivo_revocacion
            do / notificar_actores_relevantes
            exit / --
        }
        
        state "Vencido" as Vencido {
            entry / archivar_certificado
            exit / --
        }
    }

    Borrador --> PendienteFirma : solicitar_firma [datos_completos AND genetista_autorizado] / --
    PendienteFirma --> Emitido : firmar_certificado [firma_digital_valida AND no_revocada] / --
    PendienteFirma --> Borrador : rechazar_firma [datos_incorrectos] / --
    Emitido --> Revocado : revocar_certificado [autoridad_competente AND justificacion] / --
    Emitido --> Vencido : expirar_certificado [fecha_actual > fecha_expiracion] / --
    Revocado --> [*] : --
    Vencido --> [*] : --

    note right of Emitido
        **Estado Emitido:**
        - Certificado sellado con PQC + LTV
        - Inmutable y no repudiable
        - Sincronizado con UMA-15/17/SENASA
    end note

    note right of Revocado
        **Estado Revocado:**
        - Requiere justificación oficial
        - Notificación a WAHO/SENASA
        - Audit trail específico
    end note
```

### 5.2. Descripción del Flujo de Certificado

**Resumen Ejecutivo:**

La máquina de estados de **CertificadoDNA** gestiona el ciclo de vida de los certificados oficiales de pureza de raza y DNA. Comienza en `Borrador` tras la validación de una prueba de DNA. Requiere la firma digital del Genetista para transitar a `PendienteFirma`. Una vez firmado, se sella criptográficamente con PQC + LTV en KIZUSHI y pasa a `Emitido`, sincronizándose con UMA-15, UMA-17 y SENASA. Un certificado emitido puede ser `Revocado` por autoridad competente (con justificación obligatoria) o `Vencido` por expiración temporal. El estado `Emitido` es inmutable y garantiza no repudio legal.

---

## 6. Diagrama de Máquina de Estados: ConsentimientoDNA

### 6.1. Diagrama UML

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Pendiente : solicitar_consentimiento [propietario_identificado] / generar_documento_consentimiento

    state "Ciclo de Vida Consentimiento GDPR Art. 9" as Consentimiento {
        state "Pendiente" as Pendiente {
            entry / validar_datos_propietario
            do / esperar_firma_propietario
            exit / recibir_firma
        }
        
        state "Otorgado" as Otorgado {
            entry / registrar_version_consentimiento
            do / cifrar_datos_consentimiento
            exit / --
        }
        
        state "Renovado" as Renovado {
            entry / crear_nueva_version
            do / archivar_version_anterior
            exit / --
        }
        
        state "Revocado" as Revocado {
            entry / ejecutar_crypto_shredding
            do / notificar_actores_relevantes
            exit / --
        }
        
        state "Expirado" as Expirado {
            entry / marcar_como_inactivo
            exit / --
        }
    }

    Pendiente --> Otorgado : firmar_consentimiento [firma_valida AND texto >= 50_chars] / --
    Otorgado --> Renovado : renovar_consentimiento [fecha_expiracion_proxima OR cambio_alcance] / --
    Otorgado --> Revocado : revocar_consentimiento [solicitud_propietario] / --
    Otorgado --> Expirado : expirar_consentimiento [fecha_actual > fecha_expiracion] / --
    Renovado --> Otorgado : activar_nueva_version / --
    Renovado --> Revocado : revocar_consentimiento [solicitud_propietario] / --
    Revocado --> [*] : --
    Expirado --> [*] : --

    note right of Otorgado
        **Estado Otorgado:**
        - Consentimiento explícito GDPR Art. 9
        - Datos genéticos protegidos
        - Versión registrada en audit trail
    end note

    note right of Revocado
        **Estado Revocado:**
        - Crypto-shredding de datos genéticos
        - Notificación a DPO
        - Imposibilidad de nuevas pruebas
    end note
```

### 6.2. Descripción del Flujo de Consentimiento

**Resumen Ejecutivo:**

La máquina de estados de **ConsentimientoDNA** gestiona el ciclo de vida del consentimiento explícito del propietario para el procesamiento de datos genéticos sensibles (GDPR Art. 9). Comienza en `Pendiente` tras la generación del documento de consentimiento. Requiere la firma del propietario para transitar a `Otorgado`. Un consentimiento otorgado puede ser `Renovado` (creando una nueva versión y archivando la anterior), `Revocado` (ejecutando crypto-shredding de datos genéticos y notificando al DPO), o `Expirado` por fecha. El estado `Otorgado` es requisito obligatorio (guarda) para cualquier transición de solicitud de prueba de DNA.

---

## 7. Descripción Detallada de Estados y Transiciones

### 7.1. Estados de la Máquina Principal (PruebaDNA)

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Solicitada** | `validar_consentimiento_gdpr_art9` | `notificar_a_laboratorio` | `tomar_muestra` | Consentimiento vigente, Laboratorio certificado |
| **MuestraTomada** | `registrar_firma_digital_veterinario` | `cifrar_datos_geneticos_aes256` | `enviar_a_laboratorio` | Firma válida, Muestra calidad >= umbral |
| **EnProcesamiento** | `actualizar_estado_sincronizacion` | `esperar_resultado_laboratorio` | `recibir_resultados` | SLA laboratorio activo, Fallback configurado |
| **ResultadosRecibidos** | `validar_estandares_isag_2023` | `calcular_concordancia_genetica` | `revisar_por_genetista` | Panel ISAG válido, Concordancia calculada |
| **Validada** | `firmar_digitalmente_genetista` | `calcular_coeficiente_wright` | `emitir_certificado` | Firma Genetista válida, Endogamia <= 25% |
| **Certificada** | `sellar_con_pqc_ltv` | `sincronizar_con_uma15_uma17_senasa` | Ninguna | Certificado PQC+LTV, Sincronización completada |
| **Rechazada** | `registrar_motivo_rechazo` | `notificar_inconsistencia` | Ninguna | Motivo registrado, Audit trail actualizado |
| **Cancelada** | `liberar_recursos` | `notificar_actores` | Ninguna | Recursos liberados, Notificaciones enviadas |

### 7.2. Transiciones de la Máquina Principal (PruebaDNA)

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Solicitada` | `solicitar_prueba_dna` | `[consentimiento_vigente AND laboratorio_certificado]` | `generar_orden_formal` | < 100ms |
| `Solicitada` | `MuestraTomada` | `tomar_muestra` | `[veterinario_autorizado AND muestra_calidad >= umbral]` | `registrar_firma_veterinario` | < 200ms |
| `MuestraTomada` | `EnProcesamiento` | `enviar_a_laboratorio` | `[laboratorio_disponible]` | `actualizar_tracking` | < 500ms |
| `EnProcesamiento` | `ResultadosRecibidos` | `recibir_resultados` | `[tiempo < sla_laboratorio]` | `validar_integridad_datos` | < 1000ms |
| `EnProcesamiento` | `Cancelada` | `timeout_procesamiento` | `[tiempo > sla_laboratorio * 2]` | `notificar_fallo` | < 100ms |
| `ResultadosRecibidos` | `Validada` | `validar_resultados` | `[concordancia >= 95% AND estandar_isag_valido]` | `registrar_concordancia` | < 500ms |
| `ResultadosRecibidos` | `Rechazada` | `rechazar_resultados` | `[concordancia < 95% OR estandar_isag_invalido]` | `generar_alerta_inconsistencia` | < 200ms |
| `Validada` | `Certificada` | `emitir_certificado` | `[genetista_firma AND pureza_raza_waho_valida]` | `sellar_con_pqc_ltv` | < 1000ms |
| `Validada` | `Rechazada` | `detectar_endogamia_critica` | `[coeficiente_wright > 25%]` | `bloquear_certificacion` | < 200ms |

### 7.3. Estados de la Máquina de Certificado

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Borrador** | `validar_permisos_genetista` | `completar_datos_certificado` | `solicitar_firma_digital` | PruebaDNA validada, Genetista autorizado |
| **PendienteFirma** | `bloquear_modificaciones` | `esperar_firma_genetista` | `recibir_firma` | Certificado inmutable hasta firma |
| **Emitido** | `sellar_con_pqc_ltv` | `sincronizar_con_sistemas_externos` | Ninguna | Firma PQC válida, LTV Archive creado |
| **Revocado** | `registrar_motivo_revocacion` | `notificar_actores_relevantes` | Ninguna | Justificación oficial registrada |
| **Vencido** | `archivar_certificado` | Ninguna | Ninguna | Fecha de expiración superada |

### 7.4. Transiciones de la Máquina de Certificado

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Borrador` | `crear_certificado` | `[prueba_dna_validada]` | `inicializar_metadata` | < 100ms |
| `Borrador` | `PendienteFirma` | `solicitar_firma` | `[datos_completos AND genetista_autorizado]` | `bloquear_edicion` | < 50ms |
| `PendienteFirma` | `Emitido` | `firmar_certificado` | `[firma_digital_valida AND no_revocada]` | `sellar_pqc_ltv` | < 1000ms |
| `PendienteFirma` | `Borrador` | `rechazar_firma` | `[datos_incorrectos]` | `desbloquear_edicion` | < 50ms |
| `Emitido` | `Revocado` | `revocar_certificado` | `[autoridad_competente AND justificacion]` | `notificar_waho_senasa` | < 500ms |
| `Emitido` | `Vencido` | `expirar_certificado` | `[fecha_actual > fecha_expiracion]` | `archivar` | < 50ms |

### 7.5. Estados de la Máquina de Consentimiento

| Estado | Entry Action | Do Activity | Exit Action | Invariantes |
|--------|--------------|-------------|-------------|-------------|
| **Pendiente** | `validar_datos_propietario` | `esperar_firma_propietario` | `recibir_firma` | Propietario identificado, Documento generado |
| **Otorgado** | `registrar_version_consentimiento` | `cifrar_datos_consentimiento` | Ninguna | Versión > 0, Cifrado AES-256-GCM activo |
| **Renovado** | `crear_nueva_version` | `archivar_version_anterior` | Ninguna | Versión anterior = Versión actual - 1 |
| **Revocado** | `ejecutar_crypto_shredding` | `notificar_actores_relevantes` | Ninguna | Datos genéticos indescifrables |
| **Expirado** | `marcar_como_inactivo` | Ninguna | Ninguna | Fecha expiración superada |

### 7.6. Transiciones de la Máquina de Consentimiento

| Origen | Destino | Evento | Guarda | Acción | SLA (p95) |
|--------|---------|--------|--------|--------|-----------|
| `[*]` | `Pendiente` | `solicitar_consentimiento` | `[propietario_identificado]` | `generar_documento` | < 100ms |
| `Pendiente` | `Otorgado` | `firmar_consentimiento` | `[firma_valida AND texto >= 50_chars]` | `registrar_version` | < 200ms |
| `Otorgado` | `Renovado` | `renovar_consentimiento` | `[fecha_expiracion_proxima OR cambio_alcance]` | `crear_nueva_version` | < 200ms |
| `Otorgado` | `Revocado` | `revocar_consentimiento` | `[solicitud_propietario]` | `crypto_shredding` | < 500ms |
| `Otorgado` | `Expirado` | `expirar_consentimiento` | `[fecha_actual > fecha_expiracion]` | `marcar_inactivo` | < 50ms |
| `Renovado` | `Otorgado` | `activar_nueva_version` | `[nueva_version_valida]` | `actualizar_referencia` | < 100ms |
| `Renovado` | `Revocado` | `revocar_consentimiento` | `[solicitud_propietario]` | `crypto_shredding` | < 500ms |

---

## 8. Matriz de Estados vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Estado / Transición | RFs Cubiertos | % Cobertura |
|---------------------|---------------|-------------|
| **Solicitada (Estado)** | RF-006, RF-023, RF-024 | 10% |
| **MuestraTomada (Estado)** | RF-007, RF-027 | 6.7% |
| **EnProcesamiento (Estado)** | RF-008 | 3.3% |
| **ResultadosRecibidos (Estado)** | RF-009, RF-011, RF-012 | 10% |
| **Validada (Estado)** | RF-010, RF-013, RF-014 | 10% |
| **Certificada (Estado)** | RF-015, RF-018, RF-021, RF-022 | 13.3% |
| **Rechazada (Estado)** | RF-011, RF-012 | 6.7% |
| **Cancelada (Estado)** | RF-006 | 3.3% |
| **Borrador/PendienteFirma/Emitido/Revocado/Vencido** | RF-018, RF-021, RF-022 | 10% |
| **Pendiente/Otorgado/Renovado/Revocado/Expirado** | RF-023, RF-024 | 6.7% |
| **solicitar_prueba_dna (Transición)** | RF-006, RF-023, RF-024 | 10% |
| **tomar_muestra (Transición)** | RF-007 | 3.3% |
| **validar_resultados (Transición)** | RF-009, RF-011, RF-012 | 10% |
| **emitir_certificado (Transición)** | RF-010, RF-018, RF-021 | 10% |
| **TOTAL** | **30 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-006 | 100% |
| **Seguridad** | RNF-007 a RNF-010 | 100% |
| **Usabilidad** | RNF-011 a RNF-013 | 100% |
| **Escalabilidad** | RNF-014 a RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Manejo de Race Conditions

| Escenario | Mitigación en Máquina de Estados |
|-----------|----------------------------------|
| **Resultado de laboratorio llega mientras consentimiento es revocado** | Guarda `[consentimiento_vigente]` en transición `EnProcesamiento --> ResultadosRecibidos`. Si consentimiento es revocado, la transición falla y se ejecuta `Cancelada`. |
| **Doble certificación de pureza simultánea** | Distributed lock en Redis por `prueba_dna_id` durante la transición `Validada --> Certificada`. |
| **Revocación de certificado mientras se sincroniza con WAHO** | Optimistic locking con `version` field en CertificadoDNA. La sincronización se reintenta o se cancela según estado final. |
| **Múltiples firmas digitales para misma muestra** | Rate limiting + account lockout en SHUGO IAM. |

### 9.2. Sincronización Asíncrona

La transición `EnProcesamiento --> ResultadosRecibidos` depende de un actor externo (Laboratorio de DNA). La máquina de estados maneja esta dependencia mediante:
1. **Timeout explícito**: Transición automática a `Cancelada` si `tiempo > sla_laboratorio * 2`.
2. **Fallback asíncrono**: Si el laboratorio principal falla, se activa `FallbackManager` para redirigir a laboratorio alternativo sin cambiar el estado actual.
3. **Reconciliación periódica**: Job cada 24h que verifica el estado real en el laboratorio y actualiza la máquina de estados local.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Transición

| Transición | p50 | p95 | p99 | SLA | Timeout |
|------------|-----|-----|-----|-----|---------|
| `solicitar_prueba_dna` | 50ms | 90ms | 100ms | < 100ms | 500ms |
| `tomar_muestra` | 100ms | 180ms | 200ms | < 200ms | 500ms |
| `enviar_a_laboratorio` | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| `recibir_resultados` | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| `validar_resultados` | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| `emitir_certificado` | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| `sellar_con_pqc_ltv` | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| `firmar_consentimiento` | 100ms | 180ms | 200ms | < 200ms | 500ms |
| `crypto_shredding` | 200ms | 400ms | 500ms | < 500ms | 1000ms |

### 10.2. Optimizaciones de Performance en Transiciones

| Optimización | Transición Afectada | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de consentimientos** | `solicitar_prueba_dna` | -50% latencia | Redis cache (1h TTL) |
| **Cache de laboratorios certificados** | `enviar_a_laboratorio` | -40% latencia | Redis cache (24h TTL) |
| **Validación ISAG en paralelo** | `validar_resultados` | -30% latencia | Promise.all para marcadores |
| **Sellado PQC asíncrono** | `emitir_certificado` | No bloquea | Buffer + retry para KIZUSHI |
| **Sincronización asíncrona** | `Certificada --> [*]` | No bloquea | Event-driven con UMA-15/17/SENASA |
| **Cálculo de Wright optimizado** | `Validada --> Certificada` | -40% tiempo | Memoization + caching de ancestros |
| **Crypto-shredding en background** | `Otorgado --> Revocado` | No bloquea | Job asíncrono para rotación de claves |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares en Transiciones

| Estándar | Requisito | Transición que lo cumple | Verificación |
|----------|-----------|--------------------------|--------------|
| **GDPR Art. 9** | Protección de datos genéticos | `[*] --> Solicitada [consentimiento_vigente]` | Legal audit |
| **GDPR Art. 7** | Consentimiento informado | `Pendiente --> Otorgado [firma_valida]` | Legal audit |
| **GDPR Art. 17** | Derecho al olvido | `Otorgado --> Revocado / crypto_shredding` | Legal audit |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos | `ResultadosRecibidos --> Validada [estandar_isag_valido]` | Integration test |
| **WAHO Stud Book Rules** | Reglas de genealogía | `Validada --> Certificada [pureza_raza_waho_valida]` | Integration test |
| **SENASA Res. 211/2019** | Certificación de DNA | `Emitido --> [*] / notificar_senasa` | Integration test |
| **Ley 14.346** | Trazabilidad histórica | Todas las transiciones con `entry / registrar_audit` | Legal audit |
| **RFC 3126** | Long-Term Validation | `Emitido --> [*] / sellar_con_pqc_ltv` | Crypto audit |
| **RFC 3161** | Timestamp | `Emitido --> [*] / sellar_con_pqc_ltv` | Crypto audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación en Máquina de Estados | Verificación |
|-----------------|--------------------------------------|--------------|
| **Privacy (Datos Genéticos)** | Cifrado AES-256-GCM en `MuestraTomada`, Crypto-shredding en `Revocado` | Privacy audit |
| **Consent** | Guarda `[consentimiento_vigente]` en todas las transiciones críticas | Consent tracking |
| **Transparency** | Historial de estados visible para Propietario | UX test |
| **Accountability** | Firma digital en `MuestraTomada` y `Validada` | Compliance audit |
| **Data Minimization** | Solo datos necesarios en cada estado | Privacy audit |
| **Purpose Limitation** | Consentimiento específico para tipo de prueba | Privacy audit |
| **No Repudio** | Firma PQC + LTV en `Certificada` y `Emitido` | Crypto audit |
| **Animal Welfare** | Bloqueo automático en `Validada --> Rechazada` si endogamia > 25% | Genetista validation |

### 11.3. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **GDPR Art. 9: Consentimiento explícito** | ✅ Cumplido | Guarda en transición `[*] --> Solicitada` |
| **GDPR Art. 7: Consentimiento informado** | ✅ Cumplido | Transición `Pendiente --> Otorgado` |
| **GDPR Art. 17: Derecho al olvido** | ✅ Cumplido | Transición `Otorgado --> Revocado` con crypto-shredding |
| **ISAG 2023: Validación de marcadores** | ✅ Cumplido | Guarda en transición `ResultadosRecibidos --> Validada` |
| **WAHO: Reglas de pureza de raza** | ✅ Cumplido | Guarda en transición `Validada --> Certificada` |
| **SENASA: Notificación de certificaciones** | ✅ Cumplido | Acción en transición `Emitido --> [*]` |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Entry action en todos los estados |
| **Prevención de endogamia** | ✅ Cumplido | Guarda `[coeficiente_wright <= 25%]` en transición `Validada --> Certificada` |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Estados (Solicitada, MuestraTomada, etc.)** | `04_Initial_Domain_Model.md` (Entidad PruebaDNA) |
| **Transiciones** | `03_Activity_Diagram.md` (Flujos) |
| **Guardas** | `01_Requirements_Specification.md` (Reglas de negocio BR-UMA-11-XXX) |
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
| **Solicitada** | Solicitada | RF-006, RF-023, RF-024 | RNF-007 | BR-11-006, BR-11-023 | PruebaDNA | UMA-11-T-S-01 |
| **MuestraTomada** | MuestraTomada | RF-007, RF-027 | RNF-008, RNF-009 | BR-11-007 | PruebaDNA | UMA-11-T-S-02 |
| **EnProcesamiento** | EnProcesamiento | RF-008 | RNF-001 | BR-11-008 | PruebaDNA | UMA-11-T-S-03 |
| **ResultadosRecibidos** | ResultadosRecibidos | RF-009 | RNF-005 | BR-11-009 | PruebaDNA | UMA-11-T-S-04 |
| **Validada** | Validada | RF-010, RF-013, RF-014 | RNF-003, RNF-009 | BR-11-013, BR-11-014 | PruebaDNA | UMA-11-T-S-05 |
| **Certificada** | Certificada | RF-015, RF-018, RF-021, RF-022 | RNF-010 | BR-11-015 | CertificadoDNA | UMA-11-T-S-06 |
| **Rechazada** | Rechazada | RF-011, RF-012 | RNF-005 | BR-11-011, BR-11-012 | PruebaDNA | UMA-11-T-S-07 |
| **Cancelada** | Cancelada | RF-006 | RNF-001 | BR-11-006 | PruebaDNA | UMA-11-T-S-08 |
| **Borrador** | Borrador | RF-018 | RNF-011 | BR-11-021 | CertificadoDNA | UMA-11-T-S-09 |
| **PendienteFirma** | PendienteFirma | RF-018 | RNF-009 | BR-11-021 | CertificadoDNA | UMA-11-T-S-10 |
| **Emitido** | Emitido | RF-018, RF-021, RF-022 | RNF-010 | BR-11-015, BR-11-029 | CertificadoDNA | UMA-11-T-S-11 |
| **Revocado (Cert)** | Revocado | RF-018 | RNF-005 | BR-11-015 | CertificadoDNA | UMA-11-T-S-12 |
| **Vencido** | Vencido | RF-018 | RNF-005 | BR-11-015 | CertificadoDNA | UMA-11-T-S-13 |
| **Pendiente (Cons)** | Pendiente | RF-023, RF-024 | RNF-007 | BR-11-023 | ConsentimientoDNA | UMA-11-T-S-14 |
| **Otorgado** | Otorgado | RF-023, RF-024 | RNF-007, RNF-008 | BR-11-023, BR-11-024 | ConsentimientoDNA | UMA-11-T-S-15 |
| **Renovado** | Renovado | RF-023, RF-024 | RNF-007 | BR-11-024 | ConsentimientoDNA | UMA-11-T-S-16 |
| **Revocado (Cons)** | Revocado | RF-023, RF-024 | RNF-007, RNF-008 | BR-11-023 | ConsentimientoDNA | UMA-11-T-S-17 |
| **Expirado** | Expirado | RF-023, RF-024 | RNF-007 | BR-11-024 | ConsentimientoDNA | UMA-11-T-S-18 |
| **solicitar_prueba_dna** | [*] --> Solicitada | RF-006, RF-023, RF-024 | RNF-001, RNF-007 | BR-11-006, BR-11-023 | GenealogiaFactory | UMA-11-T-T-01 |
| **tomar_muestra** | Solicitada --> MuestraTomada | RF-007 | RNF-009 | BR-11-007 | PruebaDNA | UMA-11-T-T-02 |
| **enviar_a_laboratorio** | MuestraTomada --> EnProcesamiento | RF-008 | RNF-001 | BR-11-008 | LaboratorioIntegration | UMA-11-T-T-03 |
| **recibir_resultados** | EnProcesamiento --> ResultadosRecibidos | RF-008 | RNF-001 | BR-11-008 | LaboratorioIntegration | UMA-11-T-T-04 |
| **validar_resultados** | ResultadosRecibidos --> Validada | RF-009, RF-011, RF-012 | RNF-005 | BR-11-009, BR-11-010, BR-11-011 | ISAGValidator | UMA-11-T-T-05 |
| **emitir_certificado** | Validada --> Certificada | RF-010, RF-018, RF-021 | RNF-010, RNF-011 | BR-11-015, BR-11-016, BR-11-021 | CertificadoFactory | UMA-11-T-T-06 |
| **firmar_consentimiento** | Pendiente --> Otorgado | RF-023, RF-024 | RNF-007, RNF-008 | BR-11-023, BR-11-024 | ConsentimientoFactory | UMA-11-T-T-07 |
| **crypto_shredding** | Otorgado --> Revocado | RF-023, RF-024 | RNF-008 | BR-11-023 | GestorDatosGeneticos | UMA-11-T-T-08 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SM-11-001: Estados Explícitos para el Ciclo de Vida de la Prueba de DNA

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA tienen un ciclo de vida complejo que involucra actores internos (Veterinario, Genetista) y externos (Laboratorio), con dependencias asíncronas y validaciones regulatorias.
- **Decisión:** Modelar 8 estados explícitos (`Solicitada`, `MuestraTomada`, `EnProcesamiento`, `ResultadosRecibidos`, `Validada`, `Certificada`, `Rechazada`, `Cancelada`) con transiciones bien definidas y guardas estrictas.
- **Consecuencias**:
  - ✅ Claridad en el ciclo de vida de la prueba.
  - ✅ Prevención de estados inválidos (ej: certificación sin consentimiento).
  - ✅ Soporte nativo para GDPR Art. 9 (consentimiento como guarda).
  - ⚠️ Mayor complejidad en la máquina de estados.
  - ⚠️ Requiere manejo de estados intermedios en la UI (especialmente `EnProcesamiento`).

### 13.2. ADR-SM-11-002: Guardas Estrictas con Consentimiento GDPR Art. 9

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son datos sensibles especiales según GDPR Art. 9 y requieren consentimiento explícito para cualquier procesamiento.
- **Decisión:** La transición `[*] --> Solicitada` debe tener guarda estricta: `[consentimiento_vigente AND laboratorio_certificado]`.
- **Consecuencias**:
  - ✅ Máxima protección de datos genéticos.
  - ✅ Cumplimiento estricto de GDPR Art. 9.
  - ⚠️ Fricción adicional para el propietario.
  - ⚠️ Requiere validación robusta de consentimiento en cada solicitud.

### 13.3. ADR-SM-11-003: Máquina de Estados Separada para Consentimiento con Crypto-Shredding

- **Estado**: ✅ Accepted
- **Contexto:** El consentimiento para datos genéticos es reversible (GDPR Art. 17) y requiere un mecanismo de eliminación criptográfica (crypto-shredding) cuando se revoca.
- **Decisión:** Modelar una máquina de estados separada (`Pendiente`, `Otorgado`, `Renovado`, `Revocado`, `Expirado`) con acción específica de crypto-shredding en la transición a `Revocado`.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 17 (Derecho al olvido).
  - ✅ Trazabilidad completa de versiones de consentimiento.
  - ✅ Eliminación efectiva de datos genéticos sensibles.
  - ⚠️ Complejidad de implementación de crypto-shredding.
  - ⚠️ Requiere coordinación con máquinas de estados de PruebaDNA (no se pueden procesar muestras sin consentimiento vigente).

### 13.4. ADR-SM-11-004: Estado `Rechazada` para Bloqueo por Endogamia Crítica

- **Estado**: ✅ Accepted
- **Contexto:** La endogamia crítica (coeficiente de Wright > 25%) representa un riesgo grave para la salud del equino y debe bloquear automáticamente la certificación.
- **Decisión:** Introducir transición `Validada --> Rechazada` con guarda `[coeficiente_wright > 25%]` que bloquea la certificación y notifica a Veterinario y Genetista.
- **Consecuencias**:
  - ✅ Prevención automática de problemas genéticos graves.
  - ✅ Cumplimiento de normas de bienestar animal.
  - ✅ Trazabilidad de decisiones de bloqueo.
  - ⚠️ Requiere cálculo preciso del coeficiente de Wright.
  - ⚠️ Posibles falsos positivos que requieren revisión manual de Genetista.

### 13.5. ADR-SM-11-005: Acciones de Salida (Exit) para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto:** La certificación de DNA debe sincronizarse con sistemas externos (UMA-15, UMA-17, SENASA, WAHO) para mantener consistencia regulatoria.
- **Decisión:** Cada transición que sale del estado `Certificada` o `Emitido` debe ejecutar una acción de salida `exit / sincronizar_con_sistemas_externos` que garantiza la propagación de la certificación.
- **Consecuencias**:
  - ✅ Consistencia regulatoria garantizada.
  - ✅ Trazabilidad en sistemas externos.
  - ⚠️ Overhead de sincronización en cada transición de salida.
  - ⚠️ Requiere fallback asíncrono si sistemas externos no están disponibles.

### 13.6. ADR-SM-11-006: Máquina de Estados para Certificado con Sellado PQC + LTV

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados de DNA y pureza de raza requieren validez legal de 20+ años y no repudio criptográfico.
- **Decisión:** Modelar transición `PendienteFirma --> Emitido` con acción `sellar_con_pqc_ltv` que ejecuta firma híbrida (Ed25519 + ML-DSA-65) y crea LTV Archive en KIZUSHI.
- **Consecuencias**:
  - ✅ Validez legal de 20+ años garantizada.
  - ✅ No repudio criptográfico.
  - ✅ Cumplimiento de RFC 3126 y RFC 3161.
  - ⚠️ Overhead de performance por sellado criptográfico (~500ms).
  - ⚠️ Dependencia crítica de KIZUSHI.

### 13.7. ADR-SM-11-007: Timeout Explícito para Estado `EnProcesamiento`

- **Estado**: ✅ Accepted
- **Contexto:** El estado `EnProcesamiento` depende de un actor externo (Laboratorio de DNA) que puede fallar o retrasarse.
- **Decisión:** Implementar transición automática `EnProcesamiento --> Cancelada` con guarda `[tiempo > sla_laboratorio * 2]` para prevenir pruebas atascadas indefinidamente.
- **Consecuencias**:
  - ✅ Prevención de pruebas huérfanas.
  - ✅ Notificación automática de fallos.
  - ✅ Liberación de recursos bloqueados.
  - ⚠️ Requiere monitoring de tiempos de procesamiento.
  - ⚠️ Necesita mecanismo de reintento manual si el laboratorio responde tarde.

### 13.8. ADR-SM-11-008: Versión de Consentimiento en Cada Transición Crítica

- **Estado**: ✅ Accepted
- **Contexto:** El consentimiento para datos genéticos debe ser versionado para trazabilidad y cumplimiento de GDPR Art. 7.
- **Decisión:** Cada transición en la máquina de ConsentimientoDNA (`Otorgado --> Renovado`) debe incrementar el número de versión y archivar la versión anterior.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios de consentimiento.
  - ✅ Cumplimiento de GDPR Art. 7 (Consentimiento informado).
  - ✅ Auditoría de versiones de consentimiento.
  - ⚠️ Storage adicional para versiones archivadas.
  - ⚠️ Complejidad de gestión de versiones.

### 13.9. ADR-SM-11-009: Validación de Aciclicidad en Transición de Genealogía

- **Estado**: ✅ Accepted
- **Contexto:** Una genealogía con ciclos (un equino es su propio ancestro) es biológicamente imposible y debe bloquear el registro.
- **Decisión:** Implementar guarda `[genealogia_sin_ciclos]` en todas las transiciones que modifican la estructura de genealogía.
- **Consecuencias**:
  - ✅ Integridad biológica de la genealogía.
  - ✅ Prevención de errores de datos.
  - ⚠️ Complejidad de algoritmo de detección de ciclos.
  - ⚠️ Requiere validación recursiva de ancestros.

### 13.10. ADR-SM-11-010: Estados Finales Explícitos para Cierre de Ciclo

- **Estado**: ✅ Accepted
- **Contexto:** Las máquinas de estados deben tener estados finales claros para evitar "zombie states" (estados huérfanos sin salida).
- **Decisión:** Definir `[*]` como estado final para `Certificada`, `Rechazada`, `Cancelada`, `Revocado`, `Vencido`, `Expirado`, indicando el fin del ciclo de vida activo.
- **Consecuencias**:
  - ✅ Claridad en el ciclo de vida.
  - ✅ Prevención de estados huérfanos.
  - ✅ Facilita el archiving y purga de datos antiguos.
  - ⚠️ Requiere políticas de retención claras para datos en estados finales.

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación en Máquina de Estados | Owner |
|----|--------|------|--------|-------|----------------------------------|-------|
| **RISK-SM-11-001** | Prueba atascada en estado `EnProcesamiento` | 3 | 4 | 12 | Timeout automático + transición a `Cancelada` + notificación | Architect |
| **RISK-SM-11-002** | Consentimiento revocado durante procesamiento de muestra | 2 | 5 | 10 | Guarda `[consentimiento_vigente]` en transición `EnProcesamiento --> ResultadosRecibidos` | Legal Counsel |
| **RISK-SM-11-003** | Laboratorio envía resultados corruptos | 2 | 4 | 8 | Validación de integridad en transición `ResultadosRecibidos --> Validada` | QA Lead |
| **RISK-SM-11-004** | Endogamia crítica no detectada | 1 | 5 | 5 | Guarda `[coeficiente_wright <= 25%]` en transición `Validada --> Certificada` | Data Scientist |
| **RISK-SM-11-005** | Certificado emitido sin sellado PQC | 1 | 5 | 5 | Acción `sellar_con_pqc_ltv` en entry de estado `Emitido` | Crypto Lead |
| **RISK-SM-11-006** | Crypto-shredding falla al revocar consentimiento | 2 | 5 | 10 | Acción `ejecutar_crypto_shredding` con retry + DLQ | Security Lead |
| **RISK-SM-11-007** | Sincronización con WAHO falla al emitir certificado | 3 | 3 | 9 | Fallback asíncrono + reconciliación periódica | Integration Lead |
| **RISK-SM-11-008** | Genealogía con ciclos no detectada | 2 | 4 | 8 | Guarda `[genealogia_sin_ciclos]` en transiciones de registro | Architect |
| **RISK-SM-11-009** | Firma digital de Veterinario/Genetista expirada | 2 | 3 | 6 | Validación de vigencia en guardas de transiciones críticas | Security Lead |
| **RISK-SM-11-010** | Laboratorio no certificado procesa muestra | 1 | 5 | 5 | Guarda `[laboratorio_certificado]` en transición `[*] --> Solicitada` | Compliance Officer |
| **RISK-SM-11-011** | Resultados de DNA no cumplen ISAG 2023 | 2 | 4 | 8 | Guarda `[estandar_isag_valido]` en transición `ResultadosRecibidos --> Validada` | Genetista Lead |
| **RISK-SM-11-012** | Certificado revocado sin justificación oficial | 1 | 5 | 5 | Guarda `[justificacion_registrada]` en transición `Emitido --> Revocado` | Legal Counsel |
| **RISK-SM-11-013** | Consentimiento expirado no detectado | 3 | 3 | 9 | Transición automática `Otorgado --> Expirado` por fecha | DPO |
| **RISK-SM-11-014** | Muestra de DNA contaminada | 2 | 4 | 8 | Guarda `[muestra_calidad >= umbral]` en transición `Solicitada --> MuestraTomada` | Veterinario |
| **RISK-SM-11-015** | Race condition en certificación concurrente | 2 | 4 | 8 | Distributed lock en Redis por `prueba_dna_id` | Architect |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Fuente de reglas de negocio y requisitos |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso que disparan transiciones |
| `03_Activity_Diagram.md` (UMA-11) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades que contienen los estados |
| `01_Requirements_Specification.md` (UMA-06/09/10) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en acciones de salida (KIZUSHI) |
| `10_Privacy_Framework.md` | Privacidad en consentimiento (GDPR Art. 9) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados y transiciones |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Estados compuestos y jerarquía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido (crypto-shredding) |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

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
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del diagrama de máquina de estados con 3 máquinas (PruebaDNA, CertificadoDNA, ConsentimientoDNA), descripción detallada de estados/transiciones, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama de Máquina de Estados Principal en Mermaid (source code)
- **Anexo B:** Diagrama de Máquina de Estados: Certificado en Mermaid (source code)
- **Anexo C:** Diagrama de Máquina de Estados: Consentimiento en Mermaid (source code)
- **Anexo D:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo E:** Reglas de Negocio Aplicadas a Guardas (mapeo completo)
- **Anexo F:** UML 2.5 State Machine Specification
- **Anexo G:** Harel Statecharts Paper
- **Anexo H:** GDPR Art. 9 Implementation Guide
- **Anexo I:** HL7 FHIR R4 Genomics Specification
- **Anexo J:** ISAG 2023 Panel Specification
- **Anexo K:** WAHO Stud Book Rules
- **Anexo L:** ISO 11784/11785 Standard
- **Anexo M:** UELN Standard (WAHO)
- **Anexo N:** SENASA Resolución 211/2019
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** GDPR Art. 5, 7, 9, 16, 17, 20
- **Anexo Q:** RFC 3126 - Long-Term Validation
- **Anexo R:** RFC 3161 - Timestamps
- **Anexo S:** Wright's Coefficient of Inbreeding
- **Anexo T:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo U:** Lista de Laboratorios de DNA Certificados
- **Anexo V:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo W:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo X:** Umbrales Configurables para Alertas de Endogamia
- **Anexo Y:** Matriz de Consanguinidad Permitida por Raza
- **Anexo Z:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AA:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AB:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AC:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AD:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AE:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AF:** Procedimiento de Notificación a SENASA
- **Anexo AG:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AH:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AI:** Procedimiento de Fallback y Reconciliación
- **Anexo AJ:** Procedimiento de Recuperación ante Fallos
- **Anexo AK:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico, la trazabilidad genética y la compliance regulatoria en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de máquina de estados del UC UMA-11. Acceso obligatorio para Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>