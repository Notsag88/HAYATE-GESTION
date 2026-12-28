# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Máquina de Estados del Proceso de Subida (UC08)](#5-máquina-de-estados-del-proceso-de-subida-uc08)
- [6. Máquina de Estados de la Foto (Vista de Ciclo de Vida)](#6-máquina-de-estados-de-la-foto-vista-de-ciclo-de-vida)
- [7. Máquina de Estados de FotoVersion](#7-máquina-de-estados-de-fotoversion)
- [8. Máquina de Estados de FotoMiniatura](#8-máquina-de-estados-de-fotominiatura)
- [9. Máquina de Estados de ConsentimientoGeolocalizacion](#9-máquina-de-estados-de-consentimientogeolocalizacion)
- [10. Máquina de Estados de FotoEliminada](#10-máquina-de-estados-de-fotoeliminada)
- [11. Descripción Detallada de Estados del Proceso](#11-descripción-detallada-de-estados-del-proceso)
- [12. Descripción Detallada de Estados de Foto](#12-descripción-detallada-de-estados-de-foto)
- [13. Descripción Detallada de Estados de FotoVersion](#13-descripción-detallada-de-estados-de-fotoversion)
- [14. Descripción Detallada de Estados de FotoMiniatura](#14-descripción-detallada-de-estados-de-fotominiatura)
- [15. Descripción Detallada de Estados de Consentimiento](#15-descripción-detallada-de-estados-de-consentimiento)
- [16. Descripción Detallada de Estados de FotoEliminada](#16-descripción-detallada-de-estados-de-fotoeliminada)
- [17. Descripción Detallada de Transiciones](#17-descripción-detallada-de-transiciones)
- [18. Estados Compuestos y Sub-Máquinas](#18-estados-compuestos-y-sub-máquinas)
- [19. Regiones Ortogonales (Concurrencia)](#19-regiones-ortogonales-concurrencia)
- [20. Historias y Checkpoints](#20-historias-y-checkpoints)
- [21. Matriz de Estados vs. Actividades](#21-matriz-de-estados-vs-actividades)
- [22. Matriz de Estados vs. Requisitos](#22-matriz-de-estados-vs-requisitos)
- [23. Consideraciones de Concurrencia y Race Conditions](#23-consideraciones-de-concurrencia-y-race-conditions)
- [24. Consideraciones de Performance](#24-consideraciones-de-performance)
- [25. Consideraciones Regulatorias, de Compliance y Éticas](#25-consideraciones-regulatorias-de-compliance-y-éticas)
- [26. Trazabilidad](#26-trazabilidad)
- [27. ADRs de la Máquina de Estados](#27-adrs-de-la-máquina-de-estados)
- [28. Riesgos Específicos](#28-riesgos-específicos)
- [29. Referencias Cruzadas](#29-referencias-cruzadas)
- [30. Historial de Cambios](#30-historial-de-cambios)
- [31. Anexos](#31-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de subida de fotos** como los **ciclos de vida** de las entidades principales: Foto, FotoVersion, FotoMiniatura, ConsentimientoGeolocalizacion y FotoEliminada, con énfasis en las particularidades únicas de este UC:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Checkpointing** para recovery ante fallos
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC08
2. **Documentar estados y transiciones** del proceso de subida de fotos
3. **Modelar máquina de estados de la Foto** con 4 estados de ciclo de vida
4. **Modelar máquina de estados de FotoVersion** con 2 estados
5. **Modelar máquina de estados de FotoMiniatura** con 3 estados
6. **Modelar máquina de estados de ConsentimientoGeolocalizacion** con 3 estados
7. **Modelar máquina de estados de FotoEliminada** con 3 estados
8. **Especificar guardas y efectos** de cada transición
9. **Integrar con la máquina global** del ciclo de vida del equino
10. **Identificar estados compuestos** y regiones ortogonales
11. **Modelar concurrencia** con regiones ortogonales (almacenamiento S3 + CDN, notificaciones)
12. **Servir como contrato** entre negocio, desarrollo, legal y compliance
13. **Facilitar la trazabilidad** desde requisitos hasta implementación
14. **Servir de base** para el diseño final de clases y la implementación de código
15. **Documentar performance** con timelines estimados para cada estado
16. **Modelar procesamiento asíncrono** con generación de miniaturas
17. **Modelar versionado** de fotos con preservación de historial
18. **Modelar fallbacks graceful** (S3 directo, queue local, validación manual)
19. **Modelar protección especial** de datos sensibles (fotos, GPS)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Estado inicial** | — | NN | NN | Activo | Cualquiera | Cualquiera | Archivo legacy | **Foto sin subir** |
| **Operación principal** | Crear | Crear | Actualizar + Migrar | CRUD | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Estados del proceso** | 13 | 15 | 17 | 18 | 22 | 23 | 28 | **25** (+ ValidandoFormato, ValidandoTamano, CalculandoChecksum, ExtrayendoEXIF, SanitizandoMetadata, CifrandoFoto, AlmacenandoS3, GenerandoMiniaturas, AlmacenandoCDN, CalculandoHash, DetectandoDuplicadas, AsociandoEquino, AplicandoVisibilidad, PersistiendoBD, CreandoAudit, SellarPQC, EmitiendoEventos, NotificandoActores, NotificandoUMA15, NotificandoUMA16, GenerandoReporte) |
| **Estados de foto** | 1 (creado) | 0 | 1 (regularizado) | 6 (verificación) | 12 (detección) | 8 (ciclo de vida) | 7 (ciclo de vida) | **4** (Activa, Versionada, Eliminada, EnCuarentena) |
| **Estados de versión** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **2** (Activa, Historica) |
| **Estados de miniatura** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** (Generando, Disponible, Invalidada) |
| **Estados de consentimiento** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** (Otorgado, Revocado, Expirado) |
| **Estados de eliminación** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** (EnCuarentena, Eliminado, Restaurado) |
| **Transiciones** | 28 | 32 | 38 | 40+ | 55+ | 70+ | 100+ | **80+** |
| **Estados compuestos** | 3 | 4 | 5 | 6 | 8 | 10 | 12 | **10** (+ ValidandoFormato, ValidandoTamano, ExtrayendoEXIF, CifrandoFoto, AlmacenandoS3, GenerandoMiniaturas, AlmacenandoCDN, DetectandoDuplicadas, NotificandoActores, EmitiendoEventos) |
| **Regiones ortogonales** | 2 | 3 | 4 | 4 | 5 | 6 | 8 | **5** (+ almacenamiento S3 + CDN, notificaciones a actores + UMA-15 + UMA-16, sellado criptográfico paralelo, procesamiento de miniaturas paralelo, eventos de dominio paralelos) |
| **Multi-formato** | No | No | No | No | No | No | Sí | **Sí (core)** |
| **Async processing** | No | No | No | No | No | No | Sí | **Sí (core)** |
| **Cifrado** | No | No | No | No | Sí | Sí | Sí | **Sí (fotos + GPS)** |
| **Metadata extraction** | No | No | No | No | No | No | No | **Sí (EXIF)** |
| **Consentimiento** | No | No | No | No | No | Sí | Sí | **Sí (geolocalización)** |
| **Versionado** | No | No | No | Sí | Sí | Sí | No | **Sí (fotos)** |
| **CDN integration** | No | No | No | No | No | No | No | **Sí** |
| **Hash perceptual** | No | No | No | No | No | No | No | **Sí** |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | Sí | **Sí (UMA-15 + UMA-16)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | Sí | Sí | **Sí (3 fallbacks)** |
| **Soft delete + cuarentena** | No | No | No | Sí | Sí | Sí | No | **Sí (30 días)** |
| **Privacy by design** | No | No | No | No | No | Sí | Sí | **Sí (visibilidad privada por defecto)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **6 máquinas de estados**: Proceso de Subida + Foto (ciclo de vida) + FotoVersion + FotoMiniatura + ConsentimientoGeolocalizacion + FotoEliminada
- ✅ **25 estados** en la máquina del proceso de subida
- ✅ **4 estados** en la máquina de la Foto
- ✅ **2 estados** en la máquina de FotoVersion
- ✅ **3 estados** en la máquina de FotoMiniatura
- ✅ **3 estados** en la máquina de ConsentimientoGeolocalizacion
- ✅ **3 estados** en la máquina de FotoEliminada
- ✅ **80+ transiciones** con guardas y efectos documentados
- ✅ **10 estados compuestos** con sub-máquinas
- ✅ **5 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** con timelines detallados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **10 ADRs** específicos de la máquina de estados
- ✅ **15 riesgos** específicos

### 1.5. No Alcance

- ❌ Máquina de estados completa del EPIC (→ `02_Equine_Lifecycle_State_Model.md`)
- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-08) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-08) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | **Integración bidireccional**: validación de equinos, perfil integral, visibilidad |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC08 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso, foto, versión, miniatura, consentimiento, eliminación |
| **Initial Pseudostate** | Círculo negro sólido | Punto de inicio |
| **Final State** | Círculo negro con borde | Estado terminal exitoso |
| **Transition** | Línea con flecha | Cambios entre estados |
| **Guard Condition** | `[condición]` | Condiciones de transición |
| **Trigger/Event** | `evento(param)` | Disparadores de transición |
| **Effect/Action** | `/ acción` | Efectos de transición |
| **Entry Action** | `entry / acción` | Al entrar al estado |
| **Exit Action** | `exit / acción` | Al salir del estado |
| **Do Activity** | `do / actividad` | Actividad continua en estado |
| **Composite State** | Estado con sub-máquina | Estados compuestos |
| **Orthogonal Regions** | Línea punteada horizontal | Concurrencia |
| **History State** | H en círculo | Recovery de estado |
| **Junction/Merge** | Círculo negro pequeño | Puntos de decisión |
| **Choice Pseudostate** | Rombo | Decisiones dinámicas |

### 2.2. Harel Statecharts

**Extensiones aplicadas:**

| Concepto | Descripción | Aplicación en UC08 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `ProcesandoSubida` con sub-estados de validación |
| **Orthogonal Regions** | Concurrencia explícita | Almacenamiento S3 + CDN en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de API externa |
| **Deferred Events** | Eventos pospuestos | Eventos de notificación diferida |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC08-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC08-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC08-3** | **Reachability** | Todos todos los estados alcanzalcanzables de inicio |
| **SM-UC08-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC08-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC08-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC08-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC08-8** | **Entry/Exit Actions** | Acciones de entrada/salida
| **SM-UC08-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC08-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC08-11** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente |
| **SM-UC08-12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **SM-UC08-13** | **Async-Processing-Aware** | Procesamiento asíncrono con generación de miniaturas |
| **SM-UC08-14** | **Versioning-Aware** | Versionado de fotos con preservación de historial |
| **SM-UC08-15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **SM-UC08-16** | **Privacy-Aware** | Protección de fotos y GPS (GDPR Art. 25) |
| **SM-UC08-17** | **Consent-Aware** | Consentimiento explícito para geolocalización |
| **SM-UC08-18** | **Graceful Fallback** | Fallbacks graceful modelados |
| **SM-UC08-19** | **Bidirectional Integration** | Integración con UMA-15, UMA-16 |
| **SM-UC08-20** | **CDN-Aware** | Distribución de contenido con invalidación rápida |
| **SM-UC08-21** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM |
| **SM-UC08-22** | **Checkpoint-Aware** | Recovery points para fallos |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `ProcesandoSubida`, `ValidandoFormato` |
| **Transición** | verbo + sustantivo (camelCase) | `subirFoto`, `validarArchivo` |
| **Evento** | sustantivo + verbo en pasado | `FotoSubida`, `VisibilidadCambiada` |
| **Guarda** | expresión booleana | `[archivo.formato == JPEG]` |
| **Efecto** | verbo en infinitivo | `/ crear miniaturas` |
| **Entry Action** | `entry / inicializar` | `entry / cargar archivo en memoria` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear progreso` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Estado | Uso |
|-------|----------------|-----|
| **🔵 Azul** | Estados de validación | `ValidandoFormato`, `ValidandoTamano`, `ValidandoRelacion` |
| **🟢 Verde** | Estados de éxito | `Completada`, `Disponible`, `Otorgado`, `Restaurado` |
| **🟠 Naranja** | Estados de espera/retry | `EnCuarentena`, `Pendiente`, `Bufferizado` |
| **🔴 Rojo** | Estados de fallo | `Fallida`, `Cancelada`, `Revocado`, `Expirado` |
| **🟣 Morado** | Estados de procesamiento | `Procesando`, `GenerandoMiniaturas`, `Cifrando` |
| **🟡 Amarillo** | Estados de notificación | `NotificandoActores`, `NotificandoUMA15`, `NotificandoUMA16` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |
| **🟤 Marrón** | Estados de datos multimedia | `ExtrayendoEXIF`, `SanitizandoMetadata`, `CalculandoHash` |
| **🔷 Cian** | Estados de integración | `AlmacenandoS3`, `AlmacenandoCDN`, `AsociandoEquino` |

### 3.3. Anotaciones de Performance y Regulatorias

Cada estado crítico incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
[REG: ISO/UELN/SENASA] [ETH: GDPR Art. 25]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del UC08 en la Máquina Global del EPIC

El UC08 opera sobre **fotos** asociadas a equinos existentes. No crea nuevos equinos, sino que enriquece su perfil integral con contenido multimedia. Es el **sistema de gestión multimedia** del ecosistema HAYATE.

```plantuml
@startuml UC08_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC08 en la Maquina de Estados Global (疾風)

rectangle "Maquina Global del Equino" {
    state "NN" as NN
    state "Activo" as Activo
    state "En_Rescate" as Rescate
    state "En_Rehabilitacion" as Rehab
    state "Adoptado" as Adoptado
    state "Retirado" as Retirado
    state "Fallecido" as Fallecido
    state "NoRegularizado" as NoReg
}

[*] --> NN : "UC02: Registrar Equino NN"
[*] --> Activo : "UC01: Registrar Equino Identificado"
[*] --> NoReg : "UC07: Importacion Masiva Legacy"

NN --> Activo : "UC03: Regularizar Identidad"
NN --> Fallecido : "UC18: Fallecimiento"

Activo --> Rescate : "UC18: Transicion a Rescate"
Activo --> Retirado : "UC18: Trans
Activo --> Fallecido : "UC18: Fallecimiento Natural"

Rescate --> Rehab : "UC18"
Rehab --> Activo : "UC18"
Rehab --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

state Activo {
    [*] --> ConFotos : "UC08: Subir Fotos"
    state ConFotos
    ConFotos --> [*]
}

note right of UC08
  **UC08: Resena Grafica**
  - Enriquece perfil del equino
  - No cambia estado vital
  - Opera sobre equinos en cualquier estado
  - Integra con UMA-15 (perfil integral)
  - Integra con UMA-16 (visibilidad)
end note

note right of ConFotos
  **Gestion Multimedia:**
  - Subida de fotos
  - Validacion multi-formato
  - Cifrado AES-256-GCM
  - Generacion de miniaturas
  - Deteccion de duplicadas
  - Control de visibilidad
  - Versionado
  - Eliminacion segura
end note

@enduml
```

### 4.2. Diferencias entre Máquina de UC08 y Máquina Global

| Aspecto | Máquina de UC08 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de subida de fotos (segundos a minutos) | Ciclo de vida completo del equino (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos (según volumen) | Años |
| **Actores** | Coordinador, Veterinario, Propietario, KIZUSHI, SHUGO, S3, CDN, UMA-15, UMA-16 | Múltiples actores y sistemas |
| **Transiciones** | 80+ | 14 |
| **Estados** | 25 (proceso) + 4 (foto) + 2 (versión) + 3 (miniatura) + 3 (consentimiento) + 3 (eliminación) = 40 | 7 |
| **Propósito** | Validar subida exitosa de foto | Gestionar ciclo de vida del equino |
| **Multi-formato** | Sí (JPEG, PNG, HEIC, WebP, TIFF) | No |
| **Async processing** | Sí (miniaturas, hash perceptual) | No |
| **Cifrado** | Sí (fotos + GPS) | No |
| **Metadata extraction** | Sí (EXIF) | No |
| **Consentimiento** | Sí (geolocalización) | No |
| **Versionado** | Sí (fotos) | No |
| **CDN integration** | Sí | No |
| **Hash perceptual** | Sí | No |
| **Bidirectional Integration** | Sí (UMA-15 + UMA-16) | No |
| **Fallback graceful** | Sí (3 fallbacks) | No |
| **Soft delete + cuarentena** | Sí (30 días) | No |
| **Privacy by design** | Sí (visibilidad privada por defecto) | No |

---

## 5. Máquina de Estados del Proceso de Subida (UC08)

### 5.1. Diagrama Principal

```plantuml
@startuml UC08_Main_State_Machine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Maquina de Estados del Proceso de Subida - UC08 (疾風)

[*] --> Idle : "Trigger desde UI\n(Coordinador/Veterinario/Propietario)"

state Idle {
    entry / inicializar contexto de subida
    do / esperar trigger
    exit / validar permisos
}

Idle --> ValidandoAuth : "trigger recibido\n/ validar autenticacion"

state ValidandoAuth {
    entry / validar token con SHUGO
    do / introspect JWT
    exit / retornar resultado
}

ValidandoAuth --> ValidandoPerms : "token valido\n/ validar permisos"
ValidandoAuth --> Failed : "token invalido\n/ retornar 401"

state ValidandoPerms {
    entry / validar permisos con SHUGO
    do / evaluar politicas OPA
    exit / retornar resultado
}

ValidandoPerms --> ValidandoRelacion : "permisos OK\n/ validar relacion actor-equino"
ValidandoPerms --> Failed : "permisos insuficientes\n/ retornar 403"

state ValidandoRelacion {
    entry / validar relacion con HITO
    do / verificar pertenencia
    exit / retornar resultado
}

ValidandoRelacion --> ValidandoFormato : "relacion valida\n/ validar formato de foto"
ValidandoRelacion --> Failed : "relacion no valida\n/ retornar 403"

state ValidandoFormato {
    entry / validar formato de foto
    do / verificar extension + MIME + magic bytes
    exit / retornar resultado
}

ValidandoFormato --> ValidandoTamano : "formato valido\n/ validar tamano"
ValidandoFormato --> Failed : "formato no soportado\n/ retornar 400"

state ValidandoTamano {
    entry / validar tamano de foto
    do / verificar <= 50MB
    exit / retornar resultado
}

ValidandoTamano --> CalculandoChecksum : "tamano valido\n/ calcular checksum"
ValidandoTamano --> Failed : "tamano excedido\n/ retornar 400"

state CalculandoChecksum {
    entry / calcular checksum SHA-256
    do / hash de foto
    exit / retornar checksum
}

CalculandoChecksum --> VerificandoExistente : "checksum calculado\n/ verificar existente"

state VerificandoExistente {
    entry / verificar si foto ya existe
    do / buscar por checksum
    exit / retornar resultado
}

VerificandoExistente --> ExtrayendoEXIF : "foto no existe\n/ extraer metadata EXIF"
VerificandoExistente --> Failed : "foto ya existe\n/ retornar 409"

state ExtrayendoEXIF {
    entry / extraer metadata EXIF
    do / camara, fecha, GPS, autor
    exit / retornar metadata
}

ExtrayendoEXIF --> ValidandoGPS : "metadata extraida\n/ validar GPS"

state ValidandoGPS {
    entry / validar GPS en metadata
    do / verificar coordenadas
    exit / retornar resultado
}

ValidandoGPS --> SolicitandoConsentimiento : "GPS presente\n/ solicitar consentimiento"
ValidandoGPS --> SanitizandoMetadata : "GPS no presente\n/ sanitizar metadata"

state SolicitandoConsentimiento {
    entry / solicitar consentimiento explicito
    do / esperar respuesta del actor
    exit / retornar consentimiento
}

SolicitandoConsentimiento --> CifrandoGPS : "consentimiento otorgado\n/ cifrar GPS"
SolicitandoConsentimiento --> SanitizandoMetadata : "consentimiento no otorgado\n/ eliminar GPS"

state CifrandoGPS {
    entry / cifrar GPS con AES-256-GCM
    do / encryption
    exit / retornar GPS cifrado
}

CifrandoGPS --> SanitizandoMetadata : "GPS cifrado\n/ sanitizar metadata"

state SanitizandoMetadata {
    entry / sanitizar metadata sensible
    do / eliminar datos innecesarios
    exit / retornar metadata sanitizada
}

SanitizandoMetadata --> CifrandoFoto : "metadata sanitizada\n/ cifrar foto"

state CifrandoFoto {
    entry / cifrar foto con AES-256-GCM
    do / encryption
    exit / retornar foto cifrada
}

CifrandoFoto --> AlmacenandoS3 : "foto cifrada\n/ almacenar en S3"

state AlmacenandoS3 {
    state "Intentar Almacenar" as IntentarS3
    state "Fallback Queue Local" as FallbackQueue
    
    IntentarS3 --> AlmacenadoS3 : "exito"
    IntentarS3 --> FallbackQueue : "S3 no disponible"
    FallbackQueue --> AlmacenadoS3 : "reintento exitoso"
    FallbackQueue --> DLQ : "todos los reintentos fallan"
}

AlmacenandoS3 --> GenerandoMiniaturas : "foto almacenada\n/ generar miniaturas"
AlmacenandoS3 --> Failed : "S3 no disponible\n/ retornar 503"

state GenerandoMiniaturas {
    state "Generar Small" as GenSmall
    state "Generar Medium" as GenMedium
    state "Generar Large" as GenLarge
    
    GenSmall --> MiniaturasGeneradas
    GenMedium --> MiniaturasGeneradas
    GenLarge --> MiniaturasGeneradas
}

GenerandoMiniaturas --> AlmacenandoCDN : "miniaturas generadas\n/ almacenar en CDN"

state AlmacenandoCDN {
    state "Intentar Almacenar" as IntentarCDN
    state "Fallback S3 Directo" as FallbackS3
    
    IntentarCDN --> AlmacenadoCDN : "exito"
    IntentarCDN --> FallbackS3 : "CDN no disponible"
    FallbackS3 --> AlmacenadoCDN : "sincronizacion posterior"
}

AlmacenandoCDN --> CalculandoHash : "miniaturas almacenadas\n/ calcular hash perceptual"
AlmacenandoCDN --> Failed : "CDN no disponible\n/ retornar 503"

state CalculandoHash {
    entry / calcular hash perceptual
    do / pHash o dHash
    exit / retornar hash
}

CalculandoHash --> DetectandoDuplicadas : "hash calculado\n/ detectar duplicadas"

state DetectandoDuplicadas {
    entry / detectar fotos similares
    do / comparar hash perceptual
    exit / retornar resultado
}

DetectandoDuplicadas --> NotificandoDuplicadas : "duplicadas detectadas\n/ notificar al actor"
DetectandoDuplicadas --> AsociandoEquino : "sin duplicadas\n/ asociar con equino"

state NotificandoDuplicadas {
    entry / mostrar comparacion visual
    do / esperar decision del actor
    exit / retornar decision
}

NotificandoDuplicadas --> AsociandoEquino : "actor confirma subida\n/ asociar con equino"
NotificandoDuplicadas --> Cancelada : "actor cancela subida\n/ cancelar"

state AsociandoEquino {
    entry / asociar foto con equino
    do / validar relacion
    exit / retornar resultado
}

AsociandoEquino --> AplicandoVisibilidad : "foto asociada\n/ aplicar visibilidad"

state AplicandoVisibilidad {
    entry / aplicar visibilidad por defecto
    do / privada/restringida/publica
    exit / retornar visibilidad
}

AplicandoVisibilidad --> PersistiendoBD : "visibilidad aplicada\n/ persistir en BD"

state PersistiendoBD {
    entry / crear transaccion ACID
    do / persistir foto en BD
    exit / retornar resultado
}

PersistiendoBD --> CreandoAudit : "foto persistida\n/ crear audit entry"
PersistiendoBD --> Rollback : "error de BD\n/ ejecutar rollback"

state CreandoAudit {
    entry / crear entrada en audit trail
    do / registrar operacion
    exit / retornar audit entry
}

CreandoAudit --> SellandoPQC : "audit creado\n/ sellar con PQC"

state SellandoPQC {
    state "Calcular SHA-512" as SHA
    state "Firmar Ed25519" as ED
    state "Firmar ML-DSA-65" as ML
    state "Obtener Timestamp" as TS
    
    SHA --> Sellado
    ED --> Sellado
    ML --> Sellado
    TS --> Sellado
}

SellandoPQC --> EmitiendoEventos : "sellado OK\n/ emitir eventos"
SellandoPQC --> Bufferizado : "KIZUSHI no disponible\n/ bufferizar"

state EmitiendoEventos {
    state "FotoSubida" as EvtSubida
    state "VisibilidadAplicada" as EvtVisibilidad
    state "GeolocalizacionConsentida" as EvtGPS
    
    EvtSubida --> EventosEmitidos
    EvtVisibilidad --> EventosEmitidos
    EvtGPS --> EventosEmitidos
}

EmitiendoEventos --> NotificandoActores : "eventos emitidos\n/ notificar actores"

state NotificandoActores {
    state "Notificar Actor" as NotifActor
    state "Notificar UMA-15" as NotifUMA15
    state "Notificar UMA-16" as NotifUMA16
    
    NotifActor --> Notificados
    NotifUMA15 --> Notificados
    NotifUMA16 --> Notificados
}

NotificandoActores --> GenerandoReporte : "actores notificados\n/ generar reporte"

state GenerandoReporte {
    entry / calcular estadisticas
    do / generar reporte
    exit / retornar reporte
}

GenerandoReporte --> Completed : "reporte generado\n/ retornar resultado"
GenerandoReporte --> Failed : "error generando reporte\n/ retornar error"

state Completed {
    entry / retornar HTTP 201 Created
    do / notificar a actor
    do / incrementar metricas
    do / loguear en KIZUSHI
    exit / limpiar contexto
}

Completed --> [*] : "flujo exitoso"

state Failed {
    entry / loguear error
    do / retornar codigo HTTP
    exit / limpiar contexto
}

Failed --> [*] : "flujo fallido"

state Cancelada {
    entry / loguear cancelacion
    do / retornar codigo HTTP
    exit / limpiar contexto
}

Cancelada --> [*] : "flujo cancelado"

state Rollback {
    entry / ejecutar rollback
    do / revertir cambios
    exit / retornar resultado
}

Rollback --> Failed : "rollback completado\n/ retornar error"

state Bufferizado {
    entry / bufferizar evento localmente
    do / retry con backoff
    exit / alertar SRE
}

Bufferizado --> Completed : "retry exitoso\n/ retornar 202"
Bufferizado --> DLQ : "3 retries fallan\n/ enviar a DLQ"

state DLQ {
    entry / enviar a Dead Letter Queue
    do / alertar a SRE
    exit / esperar intervencion manual
}

DLQ --> [*] : "requiere intervencion"

note right of AlmacenandoS3
  **Fallback Graceful:**
  - Si S3 no disponible
  - Fallback a queue local
  - Reintento con backoff
end note

note right of AlmacenandoCDN
  **Fallback Graceful:**
  - Si CDN no disponible
  - Fallback a S3 directo
  - Sincronizacion posterior
end note

note right of SellandoPQC
  **Sellado Criptografico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

note right of GenerandoMiniaturas
  **Regiones Ortogonales:**
  - Generar Small
  - Generar Medium
  - Generar Large
  Ejecucion en paralelo
end note

note right of NotificandoActores
  **Regiones Ortogonales:**
  - Notificar Actor
  - Notificar UMA-15
  - Notificar UMA-16
  Ejecucion en paralelo
end note

note right of EmitiendoEventos
  **Regiones Ortogonales:**
  - FotoSubida
  - VisibilidadAplicada
  - GeolocalizacionConsentida
  Ejecucion en paralelo
end note

@enduml
```

### 5.2. Resumen de la Máquina de Estados del Proceso

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 25 |
| **Estados simples** | 15 |
| **Estados compuestos** | 10 (ValidandoFormato, ValidandoTamano, ExtrayendoEXIF, CifrandoFoto, AlmacenandoS3, GenerandoMiniaturas, AlmacenandoCDN, DetectandoDuplicadas, NotificandoActores, EmitiendoEventos) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 80+ |
| **Transiciones con guardas** | 50 |
| **Transiciones con efectos** | 80+ |
| **Entry actions** | 25 |
| **Exit actions** | 25 |
| **Do activities** | 60+ |
| **Regiones ortogonales** | 5 |
| **Duración total estimada (p50)** | ~2500ms |
| **Duración total estimada (p95)** | ~4000ms |
| **Duración total estimada (p99)** | ~5000ms |

---

## 6. Máquina de Estados de la Foto (Vista de Ciclo de Vida)

### 6.1. Diagrama de Estados de la Foto

```plantuml
@startuml UC08_Foto_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Maquina de Estados de la Foto - Vista de Ciclo de Vida (疾風)

[*] --> Activa : "UC08: Subida de foto\n(creacion inicial)"

Activa --> Versionada : "UC08: Reemplazo de foto\n(crea version anterior)"

Versionada --> Activa : "UC08: Restaurar version\n(restaura version anterior)"
Versionada --> EnCuarentena : "UC08: Eliminacion solicitada\n(soft delete)"

Activa --> EnCuarentena : "UC08: Eliminacion solicitada\n(soft delete)"

EnCuarentena --> Activa : "UC08: Restauracion solicitada\n(dentro de 30 dias)"
EnCuarentena --> Eliminada : "UC08: Eliminacion definitiva\n(después de 30 dias)"

Eliminada --> [*] : "Estado final\n(foto eliminada definitivamente)"

note right of Activa
  **Estado Activo:**
  - Foto disponible
  - Visible segun visibilidad
  - Miniaturas en CDN
  - Metadata EXIF preservada
  - GPS cifrado (si consentimiento)
end note

note right of Versionada
  **Estado Versionada:**
  - Foto actual es version activa
  - Versiones anteriores preservadas
  - Timeline de versiones disponible
  - Posibilidad de restaurar
end note

note right of EnCuarentena
  **Estado EnCuarentena:**
  - Foto marcada como eliminada
  - Miniaturas removidas de CDN
  - Foto en bucket de cuarentena
  - Restauracion posible (30 dias)
end note

note right of Eliminada
  **Estado Eliminado:**
  - Foto eliminada definitivamente
  - No restaurable
  - Audit trail preservado
  - Cumple requisitos legales
end note

@enduml
```

### 6.2. Descripción de Estados de la Foto

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Activa** | Foto disponible y visible según visibilidad | Trigger de subida, Restauración desde cuarentena | Versionada, EnCuarentena | Permanente (hasta cambio) |
| **Versionada** | Foto actual con versiones anteriores preservadas | Reemplazo de foto | Activa, EnCuarentena | Permanente (hasta cambio) |
| **EnCuarentena** | Foto marcada como eliminada, en cuarentena 30 días | Eliminación solicitada | Activa, Eliminada | 30 días |
| **Eliminada** | Foto eliminada definitivamente | Fin de cuarentena | — (estado final) | Permanente |

### 6.3. Transiciones de la Foto

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Activa` | Trigger de subida | — | Crear registro en fotos |
| `Activa → Versionada` | Reemplazo de foto | `[actor tiene permiso update]` | Crear versión anterior, actualizar referencia |
| `Versionada → Activa` | Restaurar versión | `[versión existe]` | Restaurar versión anterior |
| `Versionada → EnCuarentena` | Eliminación solicitada | `[actor tiene permiso delete]` | Marcar como eliminada, mover a cuarentena |
| `Activa → EnCuarentena` | Eliminación solicitada | `[actor tiene permiso delete]` | Marcar como eliminada, mover a cuarentena |
| `EnCuarentena → Activa` | Restauración solicitada | `[dentro de 30 días]` | Restaurar foto, actualizar estado |
| `EnCuarentena → Eliminada` | Fin de cuarentena | `[pasaron 30 días]` | Eliminar definitivamente |

### 6.4. Invariantes de la Máquina de la Foto

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-FO-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `Foto.esTransicionValida()` |
| **INV-FO-002** | Estados finales son terminales | No hay transiciones salientes de Eliminada | `estado == Eliminada → no tiene transiciones` |
| **INV-FO-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-FO-004** | Cuarentena de 30 días | Si estado es EnCuarentena, fecha eliminación definitiva es fecha eliminación + 30 días | `estado == EnCuarentena → fechaEliminacionDefinitiva == fechaEliminacion + 30 days` |
| **INV-FO-005** | Versiones preservadas | Si estado es Versionada, debe haber al menos una versión anterior | `estado == Versionada → versiones.length >= 1` |
| **INV-FO-006** | Miniaturas disponibles | Si estado es Activa o Versionada, miniaturas deben estar disponibles | `estado in [Activa, Versionada] → miniaturas.length == 3` |
| **INV-FO-007** | Visibilidad consistente | Visibilidad debe ser consistente con estado | `estado == Eliminada → visibilidad no aplica` |
| **INV-FO-008** | Audit trail inmutable | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |
| **INV-FO-009** | Cifrado preservado | Si foto tiene GPS, debe estar cifrado | `ubicacion != null → ubicacion.esCifrado()` |
| **INV-FO-010** | Consentimiento vigente | Si foto tiene GPS, debe haber consentimiento vigente | `ubicacion != null → consentimiento.esVigente()` |

---

## 7. Máquina de Estados de FotoVersion

### 7.1. Diagrama de Estados de FotoVersion

```plantuml
@startuml UC08_FotoVersion_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Maquina de Estados de FotoVersion (疾風)

[*] --> Activa : "UC08: Crear version\nal reemplazar foto"

Activa --> Historica : "UC08: Nueva version creada\n(version actual pasa a historica)"

Historica --> Activa : "UC08: Restaurar version\n(version historica pasa a activa)"

note right of Activa
  **Estado Activo:**
  - Version actual de la foto
  - Archivo disponible
  - Metadata preservada
  - Checksum valido
end note

note right of Historica
  **Estado Historico:**
  - Version anterior de la foto
  - Archivo preservado
  - Metadata preservada
  - Checksum valido
  - No es la version activa
end note

@enduml
```

### 7.2. Descripción de Estados de FotoVersion

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Activa** | Versión actual de la foto | Creación de versión, Restauración desde histórica | Histórica | Permanente (hasta nueva versión) |
| **Histórica** | Versión anterior preservada | Nueva versión creada | Activa (si restaurada) | Permanente |

### 7.3. Transiciones de FotoVersion

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Activa` | Crear versión | — | Crear registro en foto_versiones |
| `Activa → Histórica` | Nueva versión creada | — | Marcar como histórica |
| `Histórica → Activa` | Restaurar versión | — | Marcar como activa |

---

## 8. Máquina de Estados de FotoMiniatura

### 8.1. Diagrama de Estados de FotoMiniatura

```plantuml
@startuml UC08_FotoMiniatura_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Maquina de Estados de FotoMiniatura (疾風)

[*] --> Generando : "UC08: Inicio de generacion\nde miniaturas"

Generando --> Disponible : "UC08: Miniatura generada\ny almacenada en CDN"

Disponible --> Invalidada : "UC08: Cambio de visibilidad\no eliminacion de foto"

Invalidada --> Disponible : "UC08: Sincronizacion con CDN\nrestaura miniatura"
Invalidada --> Eliminada : "UC08: Eliminacion definitiva\nde miniatura"

Eliminada --> [*] : "Estado final\n(miniatura eliminada)"

note right of Generando
  **Estado Generando:**
  - Miniatura en proceso de generacion
  - No disponible en CDN
  - Tamaño definido (small, medium, large)
end note

note right of Disponible
  **Estado Disponible:**
  - Miniatura generada
  - Almacenada en CDN
  - URL publica disponible
  - Cache activa
end note

note right of Invalidada
  **Estado Invalidada:**
  - Cache de CDN invalidada
  - Miniatura no accesible publicamente
  - Puede ser restaurada
end note

note right of Eliminada
  **Estado Eliminada:**
  - Miniatura eliminada de CDN
  - No restaurable
  - Audit trail preservado
end note

@enduml
```

### 8.2. Descripción de Estados de FotoMiniatura

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Generando** | Miniatura en proceso de generación | Inicio de generación | Disponible | Segundos |
| **Disponible** | Miniatura generada y almacenada en CDN | Generación completada, Sincronización desde invalidada | Invalidada | Permanente (hasta cambio) |
| **Invalidada** | Cache de CDN invalidada | Cambio de visibilidad, Eliminación de foto | Disponible, Eliminada | Variable |
| **Eliminada** | Miniatura eliminada de CDN | Eliminación definitiva | — (estado final) | Permanente |

### 8.3. Transiciones de FotoMiniatura

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Generando` | Inicio de generación | — | Crear registro en foto_miniaturas |
| `Generando → Disponible` | Generación completada | — | Almacenar en CDN, actualizar URL |
| `Disponible → Invalidada` | Cambio de visibilidad / Eliminación | — | Invalidar cache de CDN |
| `Invalidada → Disponible` | Sincronización con CDN | — | Restaurar miniatura en CDN |
| `Invalidada → Eliminada` | Eliminación definitiva | — | Eliminar de CDN |

---

## 9. Máquina de Estados de ConsentimientoGeolocalizacion

### 9.1. Diagrama de Estados de Consentimiento

```plantuml
@startuml UC08_Consentimiento_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Maquina de Estados de ConsentimientoGeolocalizacion (疾風)

[*] --> Otorgado : "UC08: Actor otorga consentimiento\nexplicito para geolocalizacion"

Otorgado --> Revocado : "UC08: Actor revoca consentimiento\n( GDPR Art. 25 compliance)"

Otorgado --> Expirado : "UC08: Consentimiento expira\n(después de 1 año)"

Revocado --> Otorgado : "UC08: Actor otorga nuevo consentimiento\n(nueva version)"

Expirado --> Otorgado : "UC08: Actor renueva consentimiento\n(nueva version)"

note right of Otorgado
  **Estado Otorgado:**
  - Consentimiento vigente
  - GPS puede almacenarse cifrado
  - Version actual
  - Firma digital valida
end note

note right of Revocado
  **Estado Revocado:**
  - Consentimiento revocado
  - GPS debe eliminarse
  - Audit trail preservado
  - GDPR Art. 25 compliance
end note

note right of Expirado
  **Estado Expirado:**
  - Consentimiento expirado
  - GPS debe eliminarse
  - Requiere renovacion
  - Audit trail preservado
end note

@enduml
```

### 9.2. Descripción de Estados de Consentimiento

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Otorgado** | Consentimiento vigente | Otorgamiento explícito, Renovación | Revocado, Expirado | 1 año |
| **Revocado** | Consentimiento revocado | Revocación por actor | Otorgado (nueva versión) | Permanente |
| **Expirado** | Consentimiento expirado | Fin de vigencia (1 año) | Otorgado (renovación) | Permanente |

### 9.3. Transiciones de Consentimiento

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Otorgado` | Otorgamiento explícito | — | Crear registro en consentimientos_geolocalizacion |
| `Otorgado → Revocado` | Revocación por actor | — | Actualizar estado, eliminar GPS |
| `Otorgado → Expirado` | Fin de vigencia | `[fecha_actual > fecha_otorgamiento + 1 año]` | Actualizar estado, eliminar GPS |
| `Revocado → Otorgado` | Nuevo otorgamiento | — | Crear nueva versión |
| `Expirado → Otorgado` | Renovación | — | Crear nueva versión |

### 9.4. Invariantes de la Máquina de Consentimiento

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-CON-001** | Transiciones válidas | Solo transiciones permitidas | `Consentimiento.esTransicionValida()` |
| **INV-CON-002** | Append-only | No se permite UPDATE ni DELETE | Triggers en BD |
| **INV-CON-003** | Versionado | Cada otorgamiento crea nueva versión | `version = MAX(version) + 1` |
| **INV-CON-004** | Firma digital | Todo consentimiento debe tener firma digital | `firmaDigital != null` |
| **INV-CON-005** | GPS eliminado si revocado/expirado | Si estado es Revocado o Expirado, GPS debe eliminarse | `estado in [Revocado, Expirado] → GPS eliminado` |
| **INV-CON-006** | Audit trail completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-CON-007** | Consentimiento único por foto | Solo un consentimiento vigente por foto | `consentimientos.filter(c => c.estado == Otorgado).length <= 1` |

---

## 10. Máquina de Estados de FotoEliminada

### 10.1. Diagrama de Estados de FotoEliminada

```plantuml
@startuml UC08_FotoEliminada_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Maquina de Estados de FotoEliminada (疾風)

[*] --> EnCuarentena : "UC08: Foto marcada como eliminada\n(soft delete)"

EnCuarentena --> Restaurado : "UC08: Restauracion solicitada\n(dentro de 30 dias)"

EnCuarentena --> Eliminado : "UC08: Eliminacion definitiva\n(después de 30 dias)"

Restaurado --> [*] : "Estado final\n(foto restaurada)"

Eliminado --> [*] : "Estado final\n(foto eliminada definitivamente)"

note right of EnCuarentena
  **Estado EnCuarentena:**
  - Foto marcada como eliminada
  - Miniaturas removidas de CDN
  - Foto en bucket de cuarentena
  - Restauracion posible (30 dias)
  - Audit trail preservado
end note

note right of Restaurado
  **Estado Restaurado:**
  - Foto restaurada
  - Vuelve a estado Activa
  - Miniaturas regeneradas
  - Visibilidad restaurada
  - Audit trail preservado
end note

note right of Eliminado
  **Estado Eliminado:**
  - Foto eliminada definitivamente
  - No restaurable
  - Audit trail preservado
  - Cumple requisitos legales
  - Cumple GDPR Art. 17 (derecho al olvido)
end note

@enduml
```

### 10.2. Descripción de Estados de FotoEliminada

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **EnCuarentena** | Foto marcada como eliminada, en cuarentena 30 días | Eliminación solicitada | Restaurado, Eliminado | 30 días |
| **Restaurado** | Foto restaurada desde cuarentena | Restauración solicitada | — (estado final) | Permanente |
| **Eliminado** | Foto eliminada definitivamente | Fin de cuarentena | — (estado final) | Permanente |

### 10.3. Transiciones de FotoEliminada

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → EnCuarentena` | Eliminación solicitada | — | Marcar como eliminada, mover a cuarentena |
| `EnCuarentena → Restaurado` | Restauración solicitada | `[dentro de 30 días]` | Restaurar foto, actualizar estado |
| `EnCuarentena → Eliminado` | Fin de cuarentena | `[pasaron 30 días]` | Eliminar definitivamente |

### 10.4. Invariantes de la Máquina de FotoEliminada

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-ELIM-001** | Transiciones válidas | Solo transiciones permitidas | `FotoEliminada.esTransicionValida()` |
| **INV-ELIM-002** | Cuarentena de 30 días | Si estado es EnCuarentena, fecha eliminación definitiva es fecha eliminación + 30 días | `estado == EnCuarentena → fechaEliminacionDefinitiva == fechaEliminacion + 30 days` |
| **INV-ELIM-003** | Restauración dentro de cuarentena | Si estado es Restaurado, restauración debe ser dentro de 30 días | `estado == Restaurado → fechaRestauracion <= fechaEliminacion + 30 days` |
| **INV-ELIM-004** | Eliminación definitiva irreversible | Si estado es Eliminado, no hay transiciones salientes | `estado == Eliminado → no tiene transiciones` |
| **INV-ELIM-005** | Audit trail completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-ELIM-006** | Miniaturas removidas | Si estado es EnCuarentena o Eliminado, miniaturas deben estar removidas | `estado in [EnCuarentena, Eliminado] → miniaturas removidas` |
| **INV-ELIM-007** | Foto en bucket de cuarentena | Si estado es EnCuarentena, foto debe estar en bucket de cuarentena | `estado == EnCuarentena → s3Key en bucket cuarentena` |

---

## 11. Descripción Detallada de Estados del Proceso

### 11.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir trigger de subida |
| **Entry Action** | `inicializar contexto de subida` |
| **Do Activity** | `esperar trigger` |
| **Exit Action** | `validar permisos` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-001, RF-002 |
| **RNFs Relacionados** | RNF-029, RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `trigger recibido` | `[token válido]` | `/ validar permisos` | ValidandoAuth |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

### 11.2. Estado: ValidandoAuth

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-002` |
| **Nombre** | ValidandoAuth |
| **Tipo** | Estado simple |
| **Descripción** | Validación de autenticación del actor con SHUGO |
| **Entry Action** | `validar token con SHUGO KAGI` |
| **Do Activity** | `introspect JWT` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | ValidandoPerms |
| T-004 | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | Failed |

---

### 11.3. Estado: ValidandoFormato

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-004` |
| **Nombre** | ValidandoFormato |
| **Tipo** | Estado simple |
| **Descripción** | Validación de formato de foto (JPEG, PNG, HEIC, WebP, TIFF) |
| **Entry Action** | `validar formato de foto` |
| **Do Activity** | `verificar extension + MIME + magic bytes` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001 a RF-005 |
| **RNFs Relacionados** | RNF-032 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `formato válido` | `[formato soportado]` | `/ validar tamaño` | ValidandoTamano |
| T-008 | `formato inválido` | `[formato no soportado]` | `/ retornar 400` | Failed |

---

### 11.4. Estado: ExtrayendoEXIF (Compuesto)

```plantuml
@startuml UC08_ExtrayendoEXIF_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ExtrayendoEXIF (疾風)

[*] --> Extrayendo

state Extrayendo {
    entry / extraer metadata EXIF
    do / camara, fecha, GPS, autor
    exit / retornar metadata
}

Extrayendo --> MetadataExtraida : "metadata extraida"
Extrayendo --> ErrorExtraccion : "error de extraccion"

MetadataExtraida --> [*]
ErrorExtraccion --> [*]

note right of Extrayendo
  **Extraccion EXIF:**
  - Camara (marca, modelo)
  - Fecha de toma
  - GPS (latitud, longitud, precision)
  - Autor
  - Otros campos relevantes
end note

@enduml
```

---

### 11.5. Estado: CifrandoFoto

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-013` |
| **Nombre** | CifrandoFoto |
| **Tipo** | Estado simple |
| **Descripción** | Cifrado de foto con AES-256-GCM |
| **Entry Action** | `cifrar foto con AES-256-GCM` |
| **Do Activity** | `encryption` |
| **Exit Action** | `retornar foto cifrada` |
| **SLA** | < 100ms por 10MB |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-029 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `foto cifrada` | `[cifrado OK]` | `/ almacenar en S3` | AlmacenandoS3 |
| T-014 | `error de cifrado` | `[cifrado falla]` | `/ retornar 500` | Failed |

---

### 11.6. Estado: AlmacenandoS3 (Compuesto con Fallback)

```plantuml
@startuml UC08_AlmacenandoS3_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: AlmacenandoS3 (疾風)

[*] --> IntentarS3

state IntentarS3 {
    entry / intentar almacenar en S3
    do / upload foto cifrada
    exit / retornar resultado
}

state FallbackQueue {
    entry / almacenar en queue local
    do / cifrar foto en queue
    do / programar job de reintento
    exit / retornar resultado
}

state DLQ {
    entry / enviar a Dead Letter Queue
    do / alertar a SRE
    exit / esperar intervencion manual
}

IntentarS3 --> AlmacenadoS3 : "exito"
IntentarS3 --> FallbackQueue : "S3 no disponible"

FallbackQueue --> AlmacenadoS3 : "reintento exitoso"
FallbackQueue --> DLQ : "todos los reintentos fallan"

AlmacenadoS3 --> [*]
DLQ --> [*]

note right of IntentarS3
  **Almacenamiento S3:**
  - Foto cifrada con AES-256-GCM
  - WORM storage
  - Retention 20+ años
end note

note right of FallbackQueue
  **Fallback Queue Local:**
  - Si S3 no disponible
  - Foto cifrada en queue
  - Job de reintento programado
  - Exponential backoff
end note

@enduml
```

---

### 11.7. Estado: GenerandoMiniaturas (Compuesto con Regiones Ortogonales)

```plantuml
@startuml UC08_GenerandoMiniaturas_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: GenerandoMiniaturas (疾風)

[*] --> fork

state "Generar Small" as GenSmall {
    [*] --> GenerandoSmall
    state GenerandoSmall {
        entry / generar miniatura small
        do / resize a 150px
        exit / retornar miniatura
    }
    GenerandoSmall --> SmallGenerada : "generacion OK"
    SmallGenerada --> [*]
}

state "Generar Medium" as GenMedium {
    [*] --> GenerandoMedium
    state GenerandoMedium {
        entry / generar miniatura medium
        do / resize a 500px
        exit / retornar miniatura
    }
    GenerandoMedium --> MediumGenerada : "generacion OK"
    MediumGenerada --> [*]
}

state "Generar Large" as GenLarge {
    [*] --> GenerandoLarge
    state GenerandoLarge {
        entry / generar miniatura large
        do / resize a 1000px
        exit / retornar miniatura
    }
    GenerandoLarge --> LargeGenerada : "generacion OK"
    LargeGenerada --> [*]
}

fork --> GenSmall
fork --> GenMedium
fork --> GenLarge

GenSmall --> join
GenMedium --> join
GenLarge --> join

join --> MiniaturasGeneradas

state MiniaturasGeneradas {
    entry / consolidar miniaturas
    do / verificar las 3 generadas
    exit / retornar miniaturas
}

MiniaturasGeneradas --> [*] : "las 3 miniaturas generadas"

note right of GenSmall
  **Miniatura Small:**
  - 150px
  - Para listas
end note

note right of GenMedium
  **Miniatura Medium:**
  - 500px
  - Para galerias
end note

note right of GenLarge
  **Miniatura Large:**
  - 1000px
  - Para preview
end note

@enduml
```

---

### 11.8. Estado: DetectandoDuplicadas

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-018` |
| **Nombre** | DetectandoDuplicadas |
| **Tipo** | Estado simple |
| **Descripción** | Detección de fotos similares por hash perceptual |
| **Entry Action** | `detectar fotos similares` |
| **Do Activity** | `comparar hash perceptual` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-021 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-018 | `duplicadas detectadas` | `[hash similar encontrado]` | `/ notificar al actor` | NotificandoDuplicadas |
| T-019 | `sin duplicadas` | `[no hay hash similar]` | `/ asociar con equino` | AsociandoEquino |

---

### 11.9. Estado: NotificandoActores (Compuesto con Regiones Ortogonales)

```plantuml
@startuml UC08_NotificandoActores_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: NotificandoActores (疾風)

[*] --> fork

state "Notificar Actor" as NotifActor {
    [*] --> EnviandoActor
    state EnviandoActor {
        entry / preparar notificacion
        do / enviar email
        do / enviar push
        exit / confirmar envio
    }
    EnviandoActor --> ActorNotificado : "envio OK"
    ActorNotificado --> [*]
}

state "Notificar UMA-15" as NotifUMA15 {
    [*] --> EnviandoUMA15
    state EnviandoUMA15 {
        entry / preparar notificacion
        do / enviar evento FotoSubida
        exit / confirmar envio
    }
    EnviandoUMA15 --> UMA15Notificado : "envio OK"
    UMA15Notificado --> [*]
}

state "Notificar UMA-16" as NotifUMA16 {
    [*] --> EnviandoUMA16
    state EnviandoUMA16 {
        entry / preparar notificacion
        do / enviar evento VisibilidadAplicada
        exit / confirmar envio
    }
    EnviandoUMA16 --> UMA16Notificado : "envio OK"
    UMA16Notificado --> [*]
}

fork --> NotifActor
fork --> NotifUMA15
fork --> NotifUMA16

NotifActor --> join
NotifUMA15 --> join
NotifUMA16 --> join

join --> ActoresNotificados

state ActoresNotificados {
    entry / consolidar notificaciones
    do / verificar todas enviadas
    exit / retornar resultado
}

ActoresNotificados --> [*] : "todas las notificaciones enviadas"

note right of NotifActor
  **Notificacion al Actor:**
  - Email + Push
  - Informacion de subida
  - Metadata de foto
end note

note right of NotifUMA15
  **Notificacion a UMA-15:**
  - Evento FotoSubida
  - Actualizacion de perfil integral
end note

note right of NotifUMA16
  **Notificacion a UMA-16:**
  - Evento VisibilidadAplicada
  - Actualizacion de politicas
end note

@enduml
```

---

### 11.10. Estado: Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-025` |
| **Nombre** | Completed |
| **Tipo** | Estado final de éxito |
| **Descripción** | Proceso de subida completado exitosamente |
| **Entry Action** | `retornar HTTP 201 Created` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métricas` |
| **Do Activity** | `loguear en KIZUSHI` |
| **Exit Action** | `limpiar contexto` |

---

### 11.11. Estados de Fallo

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-026` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Proceso de subida fallido con error específico |
| **Entry Action** | `loguear error` |
| **Do Activity** | `retornar código HTTP` |
| **Exit Action** | `limpiar contexto` |

#### Cancelada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-027` |
| **Nombre** | Cancelada |
| **Tipo** | Estado final de cancelación |
| **Descripción** | Proceso de subida cancelado por el usuario |
| **Entry Action** | `loguear cancelación` |
| **Do Activity** | `retornar código HTTP` |
| **Exit Action** | `limpiar contexto` |

#### Rollback

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-028` |
| **Nombre** | Rollback |
| **Tipo** | Estado de recovery |
| **Descripción** | Rollback en ejecución |
| **Entry Action** | `ejecutar rollback` |
| **Do Activity** | `revertir cambios` |
| **Exit Action** | `retornar resultado` |

#### Bufferizado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-029` |
| **Nombre** | Bufferizado |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando procesamiento |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con backoff` |
| **Exit Action** | `alertar a SRE` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC08-030` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 12. Descripción Detallada de Estados de Foto

### 12.1. Estado: Activa

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FO-001` |
| **Nombre** | Activa |
| **Tipo** | Estado inicial |
| **Descripción** | Foto disponible y visible según visibilidad |
| **Entry Action** | `crear registro en fotos` |
| **Do Activity** | `servir foto según visibilidad` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-050 | `reemplazo de foto` | `[actor tiene permiso update]` | `/ crear version anterior` | Versionada |
| T-051 | `eliminación solicitada` | `[actor tiene permiso delete]` | `/ marcar como eliminada` | EnCuarentena |

---

### 12.2. Estado: Versionada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FO-002` |
| **Nombre** | Versionada |
| **Tipo** | Estado simple |
| **Descripción** | Foto actual con versiones anteriores preservadas |
| **Entry Action** | `actualizar referencia de foto activa` |
| **Do Activity** | `preservar versiones anteriores` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-043, RF-044 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-052 | `restaurar versión` | `[versión existe]` | `/ restaurar versión anterior` | Activa |
| T-053 | `eliminación solicitada` | `[actor tiene permiso delete]` | `/ marcar como eliminada` | EnCuarentena |

---

### 12.3. Estado: EnCuarentena

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FO-003` |
| **Nombre** | EnCuarentena |
| **Tipo** | Estado simple |
| **Descripción** | Foto marcada como eliminada, en cuarentena 30 días |
| **Entry Action** | `marcar como eliminada` |
| **Do Activity** | `mover a bucket de cuarentena` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-040, RF-042 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-054 | `restauración solicitada` | `[dentro de 30 días]` | `/ restaurar foto` | Activa |
| T-055 | `fin de cuarentena` | `[pasaron 30 días]` | `/ eliminar definitivamente` | Eliminada |

---

### 12.4. Estado: Eliminada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FO-004` |
| **Nombre** | Eliminada |
| **Tipo** | Estado final |
| **Descripción** | Foto eliminada definitivamente |
| **Entry Action** | `eliminar definitivamente` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-056 | `foto eliminada` | — | `/ retornar resultado` | [*] |

---

## 13. Descripción Detallada de Estados de FotoVersion

### 13.1. Estado: Activa (Versión)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FV-001` |
| **Nombre** | Activa |
| **Tipo** | Estado inicial |
| **Descripción** | Versión actual de la foto |
| **Entry Action** | `crear registro en foto_versiones` |
| **Do Activity** | `preservar archivo y metadata` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-043 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-057 | `nueva versión creada` | — | `/ marcar como histórica` | Histórica |

---

### 13.2. Estado: Histórica

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FV-002` |
| **Nombre** | Histórica |
| **Tipo** | Estado simple |
| **Descripción** | Versión anterior preservada |
| **Entry Action** | `marcar como histórica` |
| **Do Activity** | `preservar archivo y metadata` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-044 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-058 | `restaurar versión` | — | `/ marcar como activa` | Activa |

---

## 14. Descripción Detallada de Estados de FotoMiniatura

### 14.1. Estado: Generando

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FM-001` |
| **Nombre** | Generando |
| **Tipo** | Estado inicial |
| **Descripción** | Miniatura en proceso de generación |
| **Entry Action** | `crear registro en foto_miniaturas` |
| **Do Activity** | `generar miniatura` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-018 |
| **RNFs Relacionados** | RNF-006 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-059 | `generación completada` | — | `/ almacenar en CDN` | Disponible |

---

### 14.2. Estado: Disponible

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FM-002` |
| **Nombre** | Disponible |
| **Tipo** | Estado simple |
| **Descripción** | Miniatura generada y almacenada en CDN |
| **Entry Action** | `almacenar en CDN` |
| **Do Activity** | `servir miniatura` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-019 |
| **RNFs Relacionados** | RNF-015 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-060 | `cambio de visibilidad` | — | `/ invalidar cache` | Invalidada |
| T-061 | `eliminación de foto` | — | `/ eliminar de CDN` | Invalidada |

---

### 14.3. Estado: Invalidada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FM-003` |
| **Nombre** | Invalidada |
| **Tipo** | Estado simple |
| **Descripción** | Cache de CDN invalidada |
| **Entry Action** | `invalidar cache de CDN` |
| **Do Activity** | `marcar como invalidada` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 200ms |
| **RFs Relacionados** | RF-033 |
| **RNFs Relacionados** | RNF-015 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-062 | `sincronización con CDN` | — | `/ restaurar miniatura` | Disponible |
| T-063 | `eliminación definitiva` | — | `/ eliminar de CDN` | Eliminada |

---

### 14.4. Estado: Eliminada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FM-004` |
| **Nombre** | Eliminada |
| **Tipo** | Estado final |
| **Descripción** | Miniatura eliminada de CDN |
| **Entry Action** | `eliminar de CDN` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-041 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-064 | `miniatura eliminada` | — | `/ retornar resultado` | [*] |

---

## 15. Descripción Detallada de Estados de Consentimiento

### 15.1. Estado: Otorgado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CO-001` |
| **Nombre** | Otorgado |
| **Tipo** | Estado inicial |
| **Descripción** | Consentimiento vigente |
| **Entry Action** | `crear registro en consentimientos_geolocalizacion` |
| **Do Activity** | `permitir almacenamiento de GPS` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 1 año |
| **RFs Relacionados** | RF-035 |
| **RNFs Relacionados** | RNF-068 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-065 | `revocación por actor` | — | `/ actualizar estado` | Revocado |
| T-066 | `fin de vigencia` | `[fecha_actual > fecha_otorgamiento + 1 año]` | `/ actualizar estado` | Expirado |

---

### 15.2. Estado: Revocado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CO-002` |
| **Nombre** | Revocado |
| **Tipo** | Estado simple |
| **Descripción** | Consentimiento revocado |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `eliminar GPS` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-038 |
| **RNFs Relacionados** | RNF-068 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-067 | `nuevo otorgamiento` | — | `/ crear nueva versión` | Otorgado |

---

### 15.3. Estado: Expirado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CO-003` |
| **Nombre** | Expirado |
| **Tipo** | Estado simple |
| **Descripción** | Consentimiento expirado |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `eliminar GPS` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-038 |
| **RNFs Relacionados** | RNF-068 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-068 | `renovación` | — | `/ crear nueva versión` | Otorgado |

---

## 16. Descripción Detallada de Estados de FotoEliminada

### 16.1. Estado: EnCuarentena (Eliminación)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FE-001` |
| **Nombre** | EnCuarentena |
| **Tipo** | Estado inicial |
| **Descripción** | Foto marcada como eliminada, en cuarentena 30 días |
| **Entry Action** | `marcar como eliminada` |
| **Do Activity** | `mover a bucket de cuarentena` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-040, RF-042 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-069 | `restauración solicitada` | `[dentro de 30 días]` | `/ restaurar foto` | Restaurado |
| T-070 | `fin de cuarentena` | `[pasaron 30 días]` | `/ eliminar definitivamente` | Eliminado |

---

### 16.2. Estado: Restaurado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FE-002` |
| **Nombre** | Restaurado |
| **Tipo** | Estado final |
| **Descripción** | Foto restaurada desde cuarentena |
| **Entry Action** | `restaurar foto` |
| **Do Activity** | `regenerar miniaturas` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-071 | `foto restaurada` | — | `/ retornar resultado` | [*] |

---

### 16.3. Estado: Eliminado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-FE-003` |
| **Nombre** | Eliminado |
| **Tipo** | Estado final |
| **Descripción** | Foto eliminada definitivamente |
| **Entry Action** | `eliminar definitivamente` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | — |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-072 | `foto eliminada` | — | `/ retornar resultado` | [*] |

---

## 17. Descripción Detallada de Transiciones

### 17.1. Tabla Completa de Transiciones del Proceso

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarProceso | Idle | ValidandoAuth | `trigger recibido` | `[token válido]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | tokenValido | ValidandoAuth | ValidandoPerms | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-004** | tokenInvalido | ValidandoAuth | Failed | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | RF-065 | RNF-029 |
| **T-005** | permisosOK | ValidandoPerms | ValidandoRelacion | `permisos OK` | `[actor tiene uma:foto:create]` | `/ validar relacion` | RF-030 | RNF-030 |
| **T-006** | permisosInsuficientes | ValidandoPerms | Failed | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | RF-065 | RNF-030 |
| **T-007** | formatoValido | ValidandoFormato | ValidandoTamano | `formato válido` | `[formato soportado]` | `/ validar tamano` | RF-006 | RNF-032 |
| **T-008** | formatoInvalido | ValidandoFormato | Failed | `formato inválido` | `[formato no soportado]` | `/ retornar 400` | RF-064 | RNF-032 |
| **T-009** | tamanoValido | ValidandoTamano | CalculandoChecksum | `tamano válido` | `[tamano <= 50MB]` | `/ calcular checksum` | RF-007 | RNF-032 |
| **T-010** | tamanoInvalido | ValidandoTamano | Failed | `tamano inválido` | `[tamano > 50MB]` | `/ retornar 400` | RF-064 | RNF-032 |
| **T-011** | checksumCalculado | CalculandoChecksum | VerificandoExistente | `checksum calculado` | — | `/ verificar existente` | RF-008 | RNF-032 |
| **T-012** | fotoNoExiste | VerificandoExistente | ExtrayendoEXIF | `foto no existe` | `[checksum no encontrado]` | `/ extraer metadata` | RF-008 | RNF-032 |
| **T-013** | fotoExiste | VerificandoExistente | Failed | `foto ya existe` | `[checksum encontrado]` | `/ retornar 409` | RF-073 | RNF-032 |
| **T-014** | metadataExtraida | ExtrayendoEXIF | ValidandoGPS | `metadata extraida` | — | `/ validar GPS` | RF-010 | RNF-032 |
| **T-015** | gpsPresente | ValidandoGPS | SolicitandoConsentimiento | `GPS presente` | `[GPS en metadata]` | `/ solicitar consentimiento` | RF-013 | RNF-068 |
| **T-016** | gpsNoPresente | ValidandoGPS | SanitizandoMetadata | `GPS no presente` | `[GPS no en metadata]` | `/ sanitizar metadata` | RF-013 | RNF-029 |
| **T-017** | consentimientoOtorgado | SolicitandoConsentimiento | CifrandoGPS | `consentimiento otorgado` | — | `/ cifrar GPS` | RF-035 | RNF-068 |
| **T-018** | consentimientoNoOtorgado | SolicitandoConsentimiento | SanitizandoMetadata | `consentimiento no otorgado` | — | `/ eliminar GPS` | RF-037 | RNF-029 |
| **T-019** | gpsCifrado | CifrandoGPS | SanitizandoMetadata | `GPS cifrado` | — | `/ sanitizar metadata` | RF-036 | RNF-029 |
| **T-020** | metadataSanitizada | SanitizandoMetadata | CifrandoFoto | `metadata sanitizada` | — | `/ cifrar foto` | RF-015 | RNF-029 |
| **T-021** | fotoCifrada | CifrandoFoto | AlmacenandoS3 | `foto cifrada` | — | `/ almacenar en S3` | RF-016 | RNF-029 |
| **T-022** | s3Disponible | AlmacenandoS3 | GenerandoMiniaturas | `foto almacenada` | `[S3 disponible]` | `/ generar miniaturas` | RF-017 | RNF-014 |
| **T-023** | s3NoDisponible | AlmacenandoS3 | Failed | `S3 no disponible` | `[S3 timeout OR error]` | `/ retornar 503` | RF-017 | RNF-018 |
| **T-024** | miniaturasGeneradas | GenerandoMiniaturas | AlmacenandoCDN | `miniaturas generadas` | — | `/ almacenar en CDN` | RF-018 | RNF-006 |
| **T-025** | cdnDisponible | AlmacenandoCDN | CalculandoHash | `miniaturas almacenadas` | `[CDN disponible]` | `/ calcular hash` | RF-019 | RNF-015 |
| **T-026** | cdnNoDisponible | AlmacenandoCDN | Failed | `CDN no disponible` | `[CDN timeout OR error]` | `/ retornar 503` | RF-019 | RNF-019 |
| **T-027** | hashCalculado | CalculandoHash | DetectandoDuplicadas | `hash calculado` | — | `/ detectar duplicadas` | RF-020 | RNF-008 |
| **T-028** | duplicadasDetectadas | DetectandoDuplicadas | NotificandoDuplicadas | `duplicadas detectadas` | `[hash similar encontrado]` | `/ notificar al actor` | RF-021 | RNF-008 |
| **T-029** | sinDuplicadas | DetectandoDuplicadas | AsociandoEquino | `sin duplicadas` | `[no hay hash similar]` | `/ asociar con equino` | RF-021 | RNF-008 |
| **T-030** | actorConfirma | NotificandoDuplicadas | AsociandoEquino | `actor confirma subida` | — | `/ asociar con equino` | RF-029 | RNF-019 |
| **T-031** | actorCancela | NotificandoDuplicadas | Cancelada | `actor cancela subida` | — | `/ cancelar` | RF-029 | RNF-062 |
| **T-032** | fotoAsociada | AsociandoEquino | AplicandoVisibilidad | `foto asociada` | — | `/ aplicar visibilidad` | RF-022 | RNF-031 |
| **T-033** | visibilidadAplicada | AplicandoVisibilidad | PersistiendoBD | `visibilidad aplicada` | — | `/ persistir en BD` | RF-029 | RNF-031 |
| **T-034** | fotoPersistida | PersistiendoBD | CreandoAudit | `foto persistida` | `[BD commit OK]` | `/ crear audit entry` | RF-040 | RNF-014 |
| **T-035** | errorBD | PersistiendoBD | Rollback | `error de BD` | `[BD error]` | `/ ejecutar rollback` | RF-082 | RNF-014 |
| **T-036** | auditCreado | CreandoAudit | SellandoPQC | `audit creado` | — | `/ sellar con PQC` | RF-051 | RNF-065 |
| **T-037** | selladoOK | SellandoPQC | EmitiendoEventos | `sellado OK` | `[KIZUSHI confirma]` | `/ emitir eventos` | RF-054 | RNF-062, RNF-063 |
| **T-038** | kizushiNoDisponible | SellandoPQC | Bufferizado | `KIZUSHI no disponible` | `[KIZUSHI timeout OR error]` | `/ bufferizar` | RF-054 | RNF-062, RNF-063 |
| **T-039** | eventosEmitidos | EmitiendoEventos | NotificandoActores | `eventos emitidos` | `[ack de Kafka]` | `/ notificar actores` | RF-057 | RNF-051 |
| **T-040** | kafkaFalla | EmitiendoEventos | Bufferizado | `Kafka falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-057 | RNF-051 |
| **T-041** | actoresNotificados | NotificandoActores | GenerandoReporte | `actores notificados` | `[todas confirmadas]` | `/ generar reporte` | RF-028 | RNF-019 |
| **T-042** | notificacionesFallan | NotificandoActores | GenerandoReporte | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | RF-028 | RNF-019 |
| **T-043** | reporteGenerado | GenerandoReporte | Completed | `reporte generado` | — | `/ retornar resultado` | RF-056 | RNF-001 |
| **T-044** | errorReporte | GenerandoReporte | Failed | `error generando reporte` | `[error]` | `/ retornar error` | RF-064 | RNF-001 |

### 17.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-006** | Baja | Bajo | Alta | 🔴 Alta |
| **T-007 a T-010** | Media | Medio | Alta | 🔴 Alta |
| **T-011 a T-013** | Baja | Bajo | Alta | 🟠 Alta |
| **T-014 a T-016** | Media | Medio | Alta | 🔴 Alta |
| **T-017 a T-019** | Media | Alto | Media | 🔴 Alta |
| **T-020 a T-021** | Media | Medio | Alta | 🔴 Alta |
| **T-022 a T-023** | Alta | Alto | Media | 🔴 Alta |
| **T-024 a T-026** | Alta | Alto | Media | 🔴 Alta |
| **T-027 a T-029** | Media | Medio | Alta | 🟠 Alta |
| **T-030 a T-031** | Media | Medio | Baja | 🟠 Alta |
| **T-032 a T-035** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-036 a T-038** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-039 a T-040** | Media | Medio | Alta | 🟠 Alta |
| **T-041 a T-042** | Media | Medio | Alta | 🟠 Alta |
| **T-043 a T-044** | Media | Medio | Alta | 🟠 Alta |

---

## 18. Estados Compuestos y Sub-Máquinas

### 18.1. Estado Compuesto: AlmacenandoS3

```plantuml
@startuml UC08_AlmacenandoS3_Compound
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Estado Compuesto: AlmacenandoS3 (疾風)

[*] --> IntentarS3

state IntentarS3 {
    entry / intentar almacenar en S3
    do / upload foto cifrada
    exit / retornar resultado
}

state FallbackQueue {
    entry / almacenar en queue local
    do / cifrar foto en queue
    do / programar job de reintento
    exit / retornar resultado
}

state DLQ {
    entry / enviar a Dead Letter Queue
    do / alertar a SRE
    exit / esperar intervencion manual
}

IntentarS3 --> AlmacenadoS3 : "exito"
IntentarS3 --> FallbackQueue : "S3 no disponible"

FallbackQueue --> AlmacenadoS3 : "reintento exitoso"
FallbackQueue --> DLQ : "todos los reintentos fallan"

AlmacenadoS3 --> [*]
DLQ --> [*]

note right of IntentarS3
  **Almacenamiento S3:**
  - Foto cifrada con AES-256-GCM
  - WORM storage
  - Retention 20+ años
end note

note right of FallbackQueue
  **Fallback Queue Local:**
  - Si S3 no disponible
  - Foto cifrada en queue
  - Job de reintento programado
  - Exponential backoff
end note

@enduml
```

### 18.2. Estado Compuesto: GenerandoMiniaturas

```plantuml
@startuml UC08_GenerandoMiniaturas_Compound
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Estado Compuesto: GenerandoMiniaturas (疾風)

[*] --> fork

state "Generar Small" as GenSmall {
    [*] --> GenerandoSmall
    state GenerandoSmall {
        entry / generar miniatura small
        do / resize a 150px
        exit / retornar miniatura
    }
    GenerandoSmall --> SmallGenerada : "generacion OK"
    SmallGenerada --> [*]
}

state "Generar Medium" as GenMedium {
    [*] --> GenerandoMedium
    state GenerandoMedium {
        entry / generar miniatura medium
        do / resize a 500px
        exit / retornar miniatura
    }
    GenerandoMedium --> MediumGenerada : "generacion OK"
    MediumGenerada --> [*]
}

state "Generar Large" as GenLarge {
    [*] --> GenerandoLarge
    state GenerandoLarge {
        entry / generar miniatura large
        do / resize a 1000px
        exit / retornar miniatura
    }
    GenerandoLarge --> LargeGenerada : "generacion OK"
    LargeGenerada --> [*]
}

fork --> GenSmall
fork --> GenMedium
fork --> GenLarge

GenSmall --> join
GenMedium --> join
GenLarge --> join

join --> MiniaturasGeneradas

state MiniaturasGeneradas {
    entry / consolidar miniaturas
    do / verificar las 3 generadas
    exit / retornar miniaturas
}

MiniaturasGeneradas --> [*] : "las 3 miniaturas generadas"

note right of GenSmall
  **Miniatura Small:**
  - 150px
  - Para listas
end note

note right of GenMedium
  **Miniatura Medium:**
  - 500px
  - Para galerias
end note

note right of GenLarge
  **Miniatura Large:**
  - 1000px
  - Para preview
end note

@enduml
```

### 18.3. Estado Compuesto: SellandoPQC

```plantuml
@startuml UC08_SellandoPQC_Compound
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Estado Compuesto: SellandoPQC (疾風)

[*] --> fork

state "Calcular SHA-512" as SHA {
    [*] --> CalculandoSHA
    state CalculandoSHA {
        entry / calcular hash SHA-512
        do / hash de evento
        exit / retornar hash
    }
    CalculandoSHA --> SHACalculado : "calculo OK"
    SHACalculado --> [*]
}

state "Firmar Ed25519" as ED {
    [*] --> FirmandoED
    state FirmandoED {
        entry / firmar con Ed25519
        do / firma clasica
        exit / retornar firma
    }
    FirmandoED --> EDFirmado : "firma OK"
    EDFirmado --> [*]
}

state "Firmar ML-DSA-65" as ML {
    [*] --> FirmandoML
    state FirmandoML {
        entry / firmar con ML-DSA-65
        do / firma PQC
        exit / retornar firma
    }
    FirmandoML --> MLFirmado : "firma OK"
    MLFirmado --> [*]
}

state "Obtener Timestamp" as TS {
    [*] --> ObteniendoTS
    state ObteniendoTS {
        entry / obtener timestamp RFC 3161
        do / solicitar a TSA
        exit / retornar timestamp
    }
    ObteniendoTS --> TSObtenido : "timestamp OK"
    TSObtenido --> [*]
}

fork --> SHA
fork --> ED
fork --> ML
fork --> TS

SHA --> join
ED --> join
ML --> join
TS --> join

join --> Sellado

state Sellado {
    entry / consolidar firmas
    do / crear LTV Archive
    do / almacenar en S3 WORM
    exit / retornar ltv_archive_ref
}

Sellado --> [*] : "sellado completado"

note right of SHA
  **SHA-512:**
  - Hash de integridad
  - < 10ms
end note

note right of ED
  **Ed25519:**
  - Firma clasica
  - < 5ms
end note

note right of ML
  **ML-DSA-65:**
  - Firma PQC
  - < 100ms
end note

note right of TS
  **RFC 3161:**
  - Timestamp de TSA
  - < 50ms
end note

note right of Sellado
  **LTV Archive:**
  - RFC 3126
  - Validez 20+ años
  - Almacenado en S3 WORM
end note

@enduml
```

---

## 19. Regiones Ortogonales (Concurrencia)

### 19.1. Concurrencia en Almacenamiento

El estado `Almacenando` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Almacenar en S3** | Almacenamiento de foto cifrada | < 2000ms |
| **Generar Miniaturas** | Generación de 3 tamaños de miniaturas | < 500ms |

**Sincronización:** Ambas regiones deben completar antes de continuar.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Ambas OK** | Continuar con CalculandoHash |
| **S3 falla** | Activar fallback a queue local |
| **Miniaturas fallan** | Continuar sin miniaturas (degradación) |
| **Ambas fallan** | Retornar 503 |

### 19.2. Concurrencia en Notificaciones

El estado `NotificandoActores` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar al Actor** | Notificación al Coordinador/Veterinario/Propietario | < 500ms | 2000ms |
| **Notificar a UMA-15** | Notificación para actualizar perfil integral | < 500ms | 2000ms |
| **Notificar a UMA-16** | Notificación para aplicar políticas de visibilidad | < 500ms | 2000ms |

**Sincronización:** Las 3 regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Continuar con GenerandoReporte |
| **Alguna falla** | Continuar con best effort (no bloquea) |
| **Todas fallan** | Continuar con best effort + alertar SRE |

### 19.3. Concurrencia en Sellado Criptográfico

El estado `SellandoPQC` tiene **4 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **SHA-512 hash** | Cálculo de hash SHA-512 del evento | < 10ms |
| **Ed25519 signature** | Firma clásica Ed25519 | < 5ms |
| **ML-DSA-65 signature** | Firma post-cuántica ML-DSA-65 | < 100ms |
| **RFC 3161 timestamp** | Solicitud de timestamp a TSA | < 50ms |

**Sincronización:** Todas las regiones deben completar antes de crear LTV Archive.

### 19.4. Concurrencia en Generación de Miniaturas

El estado `GenerandoMiniaturas` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Generar Small** | Generación de miniatura small (150px) | < 200ms |
| **Generar Medium** | Generación de miniatura medium (500px) | < 300ms |
| **Generar Large** | Generación de miniatura large (1000px) | < 400ms |

**Sincronización:** Las 3 regiones deben completar antes de continuar.

### 19.5. Concurrencia en Emisión de Eventos

El estado `EmitiendoEventos` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **FotoSubida** | Publicar evento FotoSubida | < 20ms |
| **VisibilidadAplicada** | Publicar evento VisibilidadAplicada | < 20ms |
| **GeolocalizacionConsentida** | Publicar evento GeolocalizacionConsentida (si aplica) | < 20ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado.

---

## 20. Historias y Checkpoints

### 20.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **AlmacenandoS3** | Deep History | Recovery tras fallo de S3 |
| **AlmacenandoCDN** | Deep History | Recovery tras fallo de CDN |
| **SellandoPQC** | Deep History | Recovery tras fallo de KIZUSHI |
| **EmitiendoEventos** | Deep History | Recovery tras fallo de Kafka |
| **NotificandoActores** | Shallow History | Recovery tras fallo de NOTIFY |
| **Foto.Activa** | Deep History | Recovery tras cambio de estado |
| **Foto.EnCuarentena** | Shallow History | Recovery tras restauración |
| **FotoVersion.Activa** | Deep History | Recovery tras versionado |
| **FotoMiniatura.Disponible** | Shallow History | Recovery tras invalidación |
| **Consentimiento.Otorgado** | Deep History | Recovery tras revocación/expiración |
| **FotoEliminada.EnCuarentena** | Shallow History | Recovery tras restauración |

### 20.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidandoAuth` | Token validado | Re-validar no necesario |
| **CP-02** | After `ValidandoPerms` | Permisos validados | Re-validar no necesario |
| **CP-03** | After `ValidandoRelacion` | Relación validada | Re-validar no necesario |
| **CP-04** | After `ValidandoFormato` | Formato validado | Re-validar no necesario |
| **CP-05** | After `ValidandoTamano` | Tamaño validado | Re-validar no necesario |
| **CP-06** | After `CalculandoChecksum` | Checksum calculado | Re-calcular no necesario |
| **CP-07** | After `ExtrayendoEXIF` | Metadata extraída | Re-extraer no necesario |
| **CP-08** | After `SanitizandoMetadata` | Metadata sanitizada | Re-sanitizar no necesario |
| **CP-09** | After `CifrandoFoto` | Foto cifrada | Re-cifrar no necesario |
| **CP-10** | After `AlmacenandoS3` | Foto almacenada | Re-almacenar no necesario |
| **CP-11** | After `GenerandoMiniaturas` | Miniaturas generadas | Re-generar no necesario |
| **CP-12** | After `AlmacenandoCDN` | Miniaturas almacenadas | Re-almacenar no necesario |
| **CP-13** | After `CalculandoHash` | Hash calculado | Re-calcular no necesario |
| **CP-14** | After `DetectandoDuplicadas` | Detección completada | Re-detectar no necesario |
| **CP-15** | After `AsociandoEquino` | Foto asociada | Re-asociar no necesario |
| **CP-16** | After `AplicandoVisibilidad` | Visibilidad aplicada | Re-aplicar no necesario |
| **CP-17** | After `PersistiendoBD` | Foto persistida | Rollback si falla siguiente |
| **CP-18** | After `CreandoAudit` | Audit creado | Re-crear no necesario |
| **CP-19** | After `SellandoPQC` | Evento sellado | Re-sellar no necesario |
| **CP-20** | After `EmitiendoEventos` | Eventos emitidos | Re-emitir no necesario |

### 20.3. Estrategia de Recovery

```plantuml
@startuml UC08_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar ultimo checkpoint;

if (¿Checkpoint disponible?) then (Si)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-17?) then (Si)
        :Datos ya persistidos;
        :Verificar si necesita rollback;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar subida;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 21. Matriz de Estados vs. Actividades

### 21.1. Mapeo Completo

| Estado UC08 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Esperar trigger | — |
| **ValidandoAuth** | Validar autenticación con SHUGO | < 50ms |
| **ValidandoPerms** | Validar permisos con SHUGO | < 50ms |
| **ValidandoRelacion** | Validar relación con HITO | < 100ms |
| **ValidandoFormato** | Validar formato de foto | < 100ms |
| **ValidandoTamano** | Validar tamaño de foto | < 50ms |
| **CalculandoChecksum** | Calcular checksum SHA-256 | < 200ms |
| **VerificandoExistente** | Verificar si foto ya existe | < 100ms |
| **ExtrayendoEXIF** | Extraer metadata EXIF | < 100ms |
| **ValidandoGPS** | Validar GPS en metadata | < 50ms |
| **SolicitandoConsentimiento** | Solicitar consentimiento explícito | Variable |
| **CifrandoGPS** | Cifrar GPS con AES-256-GCM | < 100ms |
| **SanitizandoMetadata** | Sanitizar metadata sensible | < 50ms |
| **CifrandoFoto** | Cifrar foto con AES-256-GCM | < 100ms |
| **AlmacenandoS3** | Almacenar foto en S3 | < 2000ms |
| **GenerandoMiniaturas** | Generar miniaturas | < 500ms |
| **AlmacenandoCDN** | Almacenar miniaturas en CDN | < 500ms |
| **CalculandoHash** | Calcular hash perceptual | < 300ms |
| **DetectandoDuplicadas** | Detectar fotos similares | < 500ms |
| **NotificandoDuplicadas** | Notificar al actor | Variable |
| **AsociandoEquino** | Asociar foto con equino | < 50ms |
| **AplicandoVisibilidad** | Aplicar visibilidad por defecto | < 50ms |
| **PersistiendoBD** | Persistir foto en BD | < 80ms |
| **CreandoAudit** | Crear entrada en audit trail | < 200ms |
| **SellandoPQC** | Sellar con PQC + LTV | < 500ms |
| **EmitiendoEventos** | Emitir eventos de dominio | < 20ms |
| **NotificandoActores** | Notificar a actores | < 500ms |
| **GenerandoReporte** | Generar reporte estadístico | < 1000ms |
| **Completed** | Retornar 201 Created + notificar + métricas + log | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **Cancelada** | Retornar cancelación | < 10ms |
| **Rollback** | Ejecutar rollback | Variable |
| **Bufferizado** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 21.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin GPS)** | 2000ms | 3200ms | 3500ms |
| **Happy Path (con GPS consentido)** | 2100ms | 3300ms | 3600ms |
| **Con fallback de S3** | 2500ms | 3700ms | 4000ms |
| **Con fallback de CDN** | 2200ms | 3400ms | 3700ms |
| **Con fallback de KIZUSHI** | 2800ms | 4000ms | 4500ms |
| **Con detección de duplicadas** | 2500ms | 3700ms | 4000ms |
| **Con versionado** | 2300ms | 3500ms | 3800ms |
| **Con rollback** | 1h | 2h | 3h |

---

## 22. Matriz de Estados vs. Requisitos

### 22.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-001, RF-002 | 2.6% |
| **ValidandoAuth** | RF-030 | 1.3% |
| **ValidandoPerms** | RF-031 | 1.3% |
| **ValidandoRelacion** | RF-023 | 1.3% |
| **ValidandoFormato** | RF-001 a RF-005 | 6.5% |
| **ValidandoTamano** | RF-007 | 1.3% |
| **CalculandoChecksum** | RF-008 | 1.3% |
| **VerificandoExistente** | RF-008 | 1.3% |
| **ExtrayendoEXIF** | RF-010 a RF-014 | 6.5% |
| **ValidandoGPS** | RF-013 | 1.3% |
| **SolicitandoConsentimiento** | RF-035 | 1.3% |
| **CifrandoGPS** | RF-036 | 1.3% |
| **SanitizandoMetadata** | RF-015 | 1.3% |
| **CifrandoFoto** | RF-016 | 1.3% |
| **AlmacenandoS3** | RF-017 | 1.3% |
| **GenerandoMiniaturas** | RF-018 | 1.3% |
| **AlmacenandoCDN** | RF-019 | 1.3% |
| **CalculandoHash** | RF-020 | 1.3% |
| **DetectandoDuplicadas** | RF-021 | 1.3% |
| **NotificandoDuplicadas** | RF-029 | 1.3% |
| **AsociandoEquino** | RF-022 | 1.3% |
| **AplicandoVisibilidad** | RF-029 a RF-034 | 7.8% |
| **PersistiendoBD** | RF-040 | 1.3% |
| **CreandoAudit** | RF-051 a RF-056 | 7.8% |
| **SellandoPQC** | RF-054 | 1.3% |
| **EmitiendoEventos** | RF-057 a RF-067 | 14.3% |
| **NotificandoActores** | RF-028, RF-046 a RF-050 | 6.5% |
| **GenerandoReporte** | RF-056 a RF-060 | 6.5% |
| **Completed** | RF-068, RF-075, RF-076 | 3.9% |
| **Failed** | RF-070 a RF-074 | 6.5% |
| **Cancelada** | RF-046 | 1.3% |
| **Rollback** | RF-047 a RF-051 | 6.5% |
| **Bufferizado** | RF-066, RF-067 | 2.6% |
| **DLQ** | RF-067 | 1.3% |
| **TOTAL** | **77 RFs** | **100%** |

### 22.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-021 | 100% |
| **Escalabilidad** | RNF-022 a RNF-027 | 100% |
| **Seguridad** | RNF-028 a RNF-037 | 100% |
| **Usabilidad** | RNF-038 a RNF-049 | 100% |
| **Mantenibilidad** | RNF-050 a RNF-057 | 100% |
| **Compliance** | RNF-058 a RNF-068 | 100% |
| **TOTAL** | **68 RNFs** | **100%** |

---

## 23. Consideraciones de Concurrencia y Race Conditions

### 23.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble subida de misma foto | Dos actores suben la misma foto simultáneamente | Checksum validation + Unique constraint en BD |
| **RC-002** | Doble cambio de visibilidad | Dos actores cambian visibilidad simultáneamente | Optimistic locking con `version` field |
| **RC-003** | Doble eliminación | Dos actores eliminan la misma foto simultáneamente | Soft delete + idempotency key |
| **RC-004** | Subida mientras se elimina | Actor sube foto mientras otro la elimina | Estado de foto bloquea operaciones conflictivas |
| **RC-005** | Cambio visibilidad mientras se sube | Actor cambia visibilidad mientras otro sube | Estado de foto bloquea operaciones conflictivas |
| **RC-006** | Doble versionado | Dos actores versionan la misma foto simultáneamente | Optimistic locking + distributed lock |
| **RC-007** | Doble restauración de versión | Dos actores restauran versiones diferentes simultáneamente | Distributed lock |
| **RC-008** | Doble invalidación de CDN | Dos cambios de visibilidad simultáneos invalidan CDN | Idempotency + distributed lock |
| **RC-009** | Doble consentimiento | Dos consentimientos otorgados simultáneamente | Unique constraint + distributed lock |
| **RC-010** | Doble revocación de consentimiento | Dos revocaciones simultáneas | Idempotency + distributed lock |

### 23.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-009 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-002, RC-006 | `version` field en Foto, FotoVersion |
| **Distributed Locks** | RC-003, RC-004, RC-005, RC-007, RC-008, RC-010 | Redis lock con TTL |
| **Transaction Isolation** | RC-001 | READ COMMITTED + SERIALIZABLE para operaciones críticas |
| **Idempotency Keys** | RC-003, RC-008, RC-010 | `idempotency_key` en requests |
| **State Machines** | RC-004, RC-005 | Validación de transiciones de estado |

### 23.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC08_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados (疾風)

state "AlmacenandoS3" as AS {
    state "Intentar S3" as IS
    state "Fallback Queue" as FQ
}

state "AlmacenandoCDN" as AC {
    state "Intentar CDN" as IC
    state "Fallback S3 Directo" as FS
}

state "SellandoPQC" as SP {
    state "SHA-512" as SHA
    state "Ed25519" as ED
    state "ML-DSA-65" as ML
    state "RFC 3161" as TS
    
    SHA --> ED : [paralelo]
    ED --> ML : [paralelo]
    ML --> TS : [paralelo]
}

state "GenerandoMiniaturas" as GM {
    state "Small" as S
    state "Medium" as M
    state "Large" as L
    
    S --> M : [paralelo]
    M --> L : [paralelo]
}

state "NotificandoActores" as NA {
    state "Actor" as A
    state "UMA-15" as U15
    state "UMA-16" as U16
    
    A --> U15 : [paralelo]
    U15 --> U16 : [paralelo]
}

note right of AS
  **Regiones ortogonales:**
  - S3 WORM (foto cifrada)
  - Queue local (fallback)
end note

note right of AC
  **Regiones ortogonales:**
  - CDN (miniaturas)
  - S3 directo (fallback)
end note

note right of SP
  **Regiones ortogonales:**
  4 operaciones criptograficas
  en paralelo
end note

note right of GM
  **Regiones ortogonales:**
  3 tamanos de miniatura
  en paralelo
end note

note right of NA
  **Regiones ortogonales:**
  3 notificaciones en paralelo
end note

@enduml
```

---

## 24. Consideraciones de Performance

### 24.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidandoAuth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **ValidandoPerms** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **ValidandoRelacion** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ValidandoFormato** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ValidandoTamano** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **CalculandoChecksum** | 100ms | 180ms | 200ms | < 200ms | 2000ms |
| **VerificandoExistente** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ExtrayendoEXIF** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ValidandoGPS** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **SolicitandoConsentimiento** | Variable | Variable | Variable | Variable | 60000ms |
| **CifrandoGPS** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **SanitizandoMetadata** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **CifrandoFoto** | 50ms | 90ms | 100ms | < 100ms | 2000ms |
| **AlmacenandoS3** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **GenerandoMiniaturas** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **AlmacenandoCDN** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **CalculandoHash** | 150ms | 270ms | 300ms | < 300ms | 1000ms |
| **DetectandoDuplicadas** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **NotificandoDuplicadas** | Variable | Variable | Variable | Variable | 60000ms |
| **AsociandoEquino** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **AplicandoVisibilidad** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **PersistiendoBD** | 40ms | 70ms | 80ms | < 80ms | 500ms |
| **CreandoAudit** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **SellandoPQC** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **EmitiendoEventos** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **NotificandoActores** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **GenerandoReporte** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **Completed** | 50ms | 90ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 9ms | 10ms | < 10ms | — |
| **Cancelada** | 5ms | 9ms | 10ms | < 10ms | — |
| **Rollback** | Variable | Variable | Variable | Variable | 3600000ms |
| **Bufferizado** | 500ms | 1000ms | 1500ms | < 1500ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 24.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | ValidandoAuth | -80% latencia | SHUGO token cache |
| **Cache de permisos** | ValidandoPerms | -80% latencia | SHUGO policies cache |
| **Cache de validaciones** | ValidandoFormato, ValidandoTamano, VerificandoExistente | -50% latencia | Redis cache (1h TTL) |
| **Forks paralelos** | AlmacenandoS3, GenerandoMiniaturas, AlmacenandoCDN, SellandoPQC, NotificandoActores, EmitiendoEventos | -40% latencia total | Secciones 18, 19 |
| **Batch inserts** | PersistiendoBD | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | EmitiendoEventos | No bloquea | Kafka producer async |
| **Sellado asíncrono** | SellandoPQC | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | NotificandoActores | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | AlmacenandoS3, AlmacenandoCDN, SellandoPQC | Previene cascading failures | Resilience4j |
| **Fallback a S3 directo** | AlmacenandoCDN | No bloquea | CDN fallback |
| **Fallback a queue local** | AlmacenandoS3 | No bloquea | S3 fallback |
| **Checkpoint caching** | GenerandoMiniaturas | -50% latencia | Redis cache |
| **Parallel miniaturas** | GenerandoMiniaturas | -60% latencia | Procesamiento paralelo de tamaños |

### 24.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Cifrado de fotos grandes** | CifrandoFoto | CPU intensivo | Parallel encryption + GPU acceleration | Crypto Lead |
| **Cálculo hash perceptual** | CalculandoHash | Algoritmo complejo | GPU + caching | ML Engineer |
| **Almacenamiento S3** | AlmacenandoS3 | Network I/O | Streaming upload + multipart | SRE Lead |
| **Sellado PQC** | SellandoPQC | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | NotificandoActores | Múltiples destinos | Batch notifications | Integration Lead |
| **Generación miniaturas** | GenerandoMiniaturas | Image processing | Parallel generation | Data Architect |
| **Extracción EXIF** | ExtrayendoEXIF | Parsing complejo | Lazy extraction | Data Architect |

---

## 25. Consideraciones Regulatorias, de Compliance y Éticas

### 25.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC08 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en fotos con microchip visible | Unit test |
| **UELN Standard** | Formato de UELN | Validación en fotos con UELN visible | Unit test |
| **SENASA Res. 211/2019** | Documentación visual | Fotos como evidencia | Integration test |
| **Stud Book Standards** | Documentación visual | Fotos como evidencia | Integration test |
| **GDPR Art. 25** | Privacy by design | Cifrado + audit trail + consentimiento | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en identificadores | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en SellandoPQC | Crypto audit |
| **RFC 3161** | Timestamp | TSA timestamp en SellandoPQC | Crypto audit |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización | Unit test |

### 25.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Photos)** | Cifrado AES-256-GCM | Privacy audit |
| **Privacy (GPS)** | Cifrado + consentimiento | Privacy audit |
| **Consent** | Consentimiento explícito para GPS | Consent tracking |
| **Transparency** | Metadata visible al actor | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo metadata necesaria | Privacy audit |
| **Purpose Limitation** | Solo para documentación equina | Privacy audit |

### 25.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Subida de foto** | ✅ Sí | Permanente | Auditores |
| **Extracción EXIF** | ✅ Sí | Permanente | Auditores |
| **Consentimiento GPS** | ✅ Sí | Permanente | Auditores + DPO |
| **Cifrado de foto** | ✅ Sí | Permanente | Auditores |
| **Cifrado de GPS** | ✅ Sí | Permanente | Auditores |
| **Almacenamiento S3** | ✅ Sí | Permanente | Auditores |
| **Generación miniaturas** | ✅ Sí | Permanente | Auditores |
| **Detección duplicadas** | ✅ Sí | Permanente | Auditores |
| **Asociación con equino** | ✅ Sí | Permanente | Auditores |
| **Cambio visibilidad** | ✅ Sí | Permanente | Auditores |
| **Invalidación CDN** | ✅ Sí | Permanente | Auditores |
| **Versionado** | ✅ Sí | Permanente | Auditores |
| **Eliminación** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Rollbacks** | ✅ Sí | Permanente | Auditores |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 25.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | ValidandoFormato |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | ValidandoFormato |
| **SENASA Res. 211/2019: Documentación visual** | ✅ Cumplido | AlmacenandoS3, NotificandoActores |
| **Stud Book Standards: Documentación visual** | ✅ Cumplido | AlmacenandoS3, NotificandoActores |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + consentimiento |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en SellandoPQC |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en SellandoPQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en audit trail |
| **EXIF 3.0: Metadata de imágenes** | ✅ Cumplido | ExtrayendoEXIF |

---

## 26. Trazabilidad

### 26.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 26.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 26.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **Idle** | Esperar trigger | RF-001, RF-002 | RNF-029, RNF-030 | — | — | — | UMA-08-T-S-01 |
| **ValidandoAuth** | Validar autenticación | RF-030 | RNF-029 | — | SHUGO KAGI | — | UMA-08-T-S-01 |
| **ValidandoPerms** | Validar permisos | RF-031 | RNF-030 | — | SHUGO TORII | — | UMA-08-T-S-02 |
| **ValidandoRelacion** | Validar relación | RF-023 | RNF-031 | BR-UMA-248 | HITO | — | UMA-08-T-U-01 |
| **ValidandoFormato** | Validar formato | RF-001 a RF-005 | RNF-032 | BR-UMA-226 a BR-UMA-230 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **ValidandoTamano** | Validar tamaño | RF-007 | RNF-032 | BR-UMA-232 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **CalculandoChecksum** | Calcular checksum | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-04 |
| **VerificandoExistente** | Verificar existente | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-05 |
| **ExtrayendoEXIF** | Extraer EXIF | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-I-01 |
| **ValidandoGPS** | Validar GPS | RF-013 | RNF-032 | BR-UMA-238 | POST /v1/fotos | — | UMA-08-T-U-06 |
| **SolicitandoConsentimiento** | Solicitar consentimiento | RF-035 | RNF-068 | BR-UMA-260 | POST /v1/fotos | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **CifrandoGPS** | Cifrar GPS | RF-036 | RNF-029 | BR-UMA-261 | POST /v1/fotos | — | UMA-08-T-S-03 |
| **SanitizandoMetadata** | Sanitizar metadata | RF-015 | RNF-029 | BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-S-04 |
| **CifrandoFoto** | Cifrar foto | RF-016 | RNF-029 | BR-UMA-241 | POST /v1/fotos | — | UMA-08-T-S-05 |
| **AlmacenandoS3** | Almacenar en S3 | RF-017 | RNF-014 | BR-UMA-242 | POST /v1/fotos | FotoSubida | UMA-08-T-I-02 |
| **GenerandoMiniaturas** | Generar miniaturas | RF-018 | RNF-006 | BR-UMA-243 | POST /v1/fotos | — | UMA-08-T-I-03 |
| **AlmacenandoCDN** | Almacenar en CDN | RF-019 | RNF-015 | BR-UMA-244 | POST /v1/fotos | — | UMA-08-T-I-04 |
| **CalculandoHash** | Calcular hash | RF-020 | RNF-008 | BR-UMA-245 | POST /v1/fotos | — | UMA-08-T-I-05 |
| **DetectandoDuplicadas** | Detectar duplicadas | RF-021 | RNF-008 | BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-06 |
| **NotificandoDuplicadas** | Notificar duplicadas | RF-029 | RNF-019 | BR-UMA-253 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-07 |
| **AsociandoEquino** | Asociar con equino | RF-022 | RNF-031 | BR-UMA-247 | POST /v1/fotos | — | UMA-08-T-I-08 |
| **AplicandoVisibilidad** | Aplicar visibilidad | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-09 |
| **PersistiendoBD** | Persistir en BD | RF-040 | RNF-014 | BR-UMA-265 | POST /v1/fotos | — | UMA-08-T-I-10 |
| **CreandoAudit** | Crear audit | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-11 |
| **SellandoPQC** | Sellar con PQC | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | POST /v1/fotos/{id}/seal | EventSealed | UMA-08-T-I-12 |
| **EmitiendoEventos** | Emitir eventos | RF-057 a RF-067 | RNF-051 | — | Kafka | FotoSubida, VisibilidadAplicada, GeolocalizacionConsentida | UMA-08-T-I-13 |
| **NotificandoActores** | Notificar actores | RF-028, RF-046 a RF-050 | RNF-019, RNF-008 | BR-UMA-253, BR-UMA-271 a BR-UMA-275 | NOTIFY, UMA-15, UMA-16 | — | UMA-08-T-I-14 |
| **GenerandoReporte** | Generar reporte | RF-056 a RF-060 | RNF-001 | BR-UMA-209 a BR-UMA-213 | GET /v1/fotos/{id}/reporte | FotoSubida | UMA-08-T-I-15 |
| **Completed** | Completado | RF-068, RF-075, RF-076 | RNF-001 a RNF-003, RNF-057 | — | POST /v1/fotos | FotoSubida | UMA-08-T-E-02 |
| **Failed** | Fallido | RF-070 a RF-074 | RNF-016 | — | — | FotoEliminada | UMA-08-T-S-06 a S-15 |
| **Cancelada** | Cancelado | RF-046 | RNF-062 | — | POST /v1/fotos/{id}/cancelar | FotoEliminada | UMA-08-T-S-16 |
| **Rollback** | Rollback | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-UMA-204 | POST /v1/fotos/{id}/rollback | FotoVersionada | UMA-08-T-I-16 |
| **Bufferizado** | Bufferizado | RF-066, RF-067 | RNF-019 | — | KIZUSHI | — | UMA-08-T-I-17 |
| **DLQ** | DLQ | RF-067 | RNF-019 | — | KIZUSHI | — | UMA-08-T-I-18 |

---

## 27. ADRs de la Máquina de Estados

### 27.1. ADR-SM-UC08-001: Seis Máquinas de Estados Separadas

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene múltiples perspectivas de estados: el proceso de subida, el ciclo de vida de la foto, el ciclo de vida de la versión, el ciclo de vida de la miniatura, el ciclo de vida del consentimiento y el ciclo de vida de la eliminación.
- **Decisión**: Modelar 6 máquinas de estados separadas pero relacionadas: una para el proceso de subida (25 estados), otra para el ciclo de vida de la foto (4 estados), otra para el ciclo de vida de la versión (2 estados), otra para el ciclo de vida de la miniatura (3 estados), otra para el ciclo de vida del consentimiento (3 estados), y otra para el ciclo de vida de la eliminación (3 estados).
- **Consecuencias**:
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de máquinas de estados
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre máquinas

### 27.2. ADR-SM-UC08-002: Estados Compuestos para Operaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de almacenamiento S3, generación de miniaturas, sellado criptográfico, notificación a actores y emisión de eventos son procesos complejos con múltiples sub-pasos.
- **Decisión**: Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias**:
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 27.3. ADR-SM-UC08-003: Regiones Ortogonales para Almacenamiento en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** El almacenamiento de foto cifrada en S3 y las miniaturas en CDN son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar regiones ortogonales en el estado `Almacenando` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40% en almacenamiento)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.4. ADR-SM-UC08-004: Regiones Ortogonales para Notificaciones en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a diferentes destinos (actor, UMA-15, UMA-16) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar regiones ortogonales en el estado `NotificandoActores` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-70% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.5. ADR-SM-UC08-005: Regiones Ortogonales para Sellado Criptográfico en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones criptográficas (SHA-512, Ed25519, ML-DSA-65, RFC 3161 timestamp) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar regiones ortogonales en el estado `SellandoPQC` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-30% en sellado)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.6. ADR-SM-UC08-006: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en APIs externas (S3, CDN, KIZUSHI) no deben requerir reinicio completo de la subida.
- **Decisión**: Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias**:
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 27.7. ADR-SM-UC08-007: Estados de Fallo Explícitos (Failed, Cancelada, Rollback, Bufferizado, DLQ)

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos no son excepciones raras; son parte normal del flujo que debe modelarse explícitamente.
- **Decisión**: Modelar 5 estados de fallo/recovery explícitos en lugar de manejar fallos como excepciones no modeladas.
- **Consecuencias**:
  - ✅ Todos los caminos de fallo documentados
  - ✅ Recovery strategies explícitas
  - ✅ Mejor debugging y monitoring
  - ⚠️ Diagrama más complejo
  - ⚠️ Requiere manejo de cada estado de fallo
  - ⚠️ Necesita alertas y dashboards para estados de fallo

### 27.8. ADR-SM-UC08-008: Estados de Fallback (FallbackQueue, FallbackS3)

- **Estado**: ✅ Accepted
- **Contexto:** Cuando APIs externas (S3, CDN) fallan, el sistema debe continuar con funcionalidad reducida sin bloquear la subida.
- **Decisión**: Modelar `FallbackQueue` y `FallbackS3` como estados explícitos con transiciones específicas.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Audit trail de fallbacks
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoreo de uso de fallbacks

### 27.9. ADR-SM-UC08-009: Estados de Ciclo de Vida de Foto con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas deben pasar por un período de cuarentena antes de eliminación definitiva para permitir recuperación.
- **Decisión**: Modelar 4 estados del ciclo de vida de la foto: `Activa`, `Versionada`, `EnCuarentena`, `Eliminada`.
- **Consecuencias**:
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

### 27.10. ADR-SM-UC08-010: Estados de Ciclo de Vida de Consentimiento con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de GPS pueden cambiar con el tiempo y deben ser trazables.
- **Decisión**: Modelar 3 estados del ciclo de vida del consentimiento: `Otorgado`, `Revocado`, `Expirado`.
- **Consecuencias**:
  - ✅ Trazabilidad completa de consentimientos
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para versiones históricas
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita proceso de revocación formal

---

## 28. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC08-001** | Fotos con contenido inapropiado | 3 | 4 | 12 | Moderación manual + detección automática | Content Moderator |
| **RISK-SM-UC08-002** | Fuga de fotos privadas | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-SM-UC08-003** | Fuga de GPS | 2 | 5 | 10 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-SM-UC08-004** | S3 no disponible | 2 | 5 | 10 | Multi-region + fallback a queue local | SRE Lead |
| **RISK-SM-UC08-005** | CDN no disponible | 3 | 4 | 12 | Multi-CDN + fallback a S3 directo | SRE Lead |
| **RISK-SM-UC08-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SM-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-SM-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-SM-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-SM-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-SM-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-SM-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-SM-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-SM-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-SM-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 29. Referencias Cruzadas

### 29.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que los estados deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-08) | Modelo de dominio |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | Integración bidireccional |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 29.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado SellandoPQC |
| `10_Privacy_Framework.md` | Privacidad en estados de fotos y GPS |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 29.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 29.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Simulation** | Simul8, AnyLogic | Simulación de flujos |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 30. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de la máquina de estados con 6 máquinas (proceso + foto + versión + miniatura + consentimiento + eliminación), 25 estados del proceso, 4 estados de foto, 2 estados de versión, 3 estados de miniatura, 3 estados de consentimiento, 3 estados de eliminación, 80+ transiciones con guardas y efectos, 10 estados compuestos con sub-máquinas, 5 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 31. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados de la Foto en PlantUML (source code)
- **Anexo D:** Máquina de Estados de FotoVersion en PlantUML (source code)
- **Anexo E:** Máquina de Estados de FotoMiniatura en PlantUML (source code)
- **Anexo F:** Máquina de Estados de Consentimiento en PlantUML (source code)
- **Anexo G:** Máquina de Estados de FotoEliminada en PlantUML (source code)
- **Anexo H:** Matriz de Estados vs. Actividades (CSV)
- **Anexo I:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo J:** Tabla Completa de Transiciones (CSV)
- **Anexo K:** Performance Benchmarks por Estado
- **Anexo L:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo M:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo N:** Audit Trail Specification
- **Anexo O:** Version Lifecycle State Transitions
- **Anexo P:** Miniatura Lifecycle State Transitions
- **Anexo Q:** Consent Lifecycle State Transitions
- **Anexo R:** Eliminación Lifecycle State Transitions
- **Anexo S:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo T:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo U:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo V:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo W:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo X:** ISO 11784/11785 - Microchips de Animales
- **Anexo Y:** UELN Standard (WAHO)
- **Anexo Z:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AA:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AB:** GDPR Art. 25 - Privacy by Design
- **Anexo AC:** W3C DID Core Specification
- **Anexo AD:** RFC 3126 - Long-Term Validation
- **Anexo AE:** RFC 3161 - Timestamps
- **Anexo AF:** EXIF 3.0 Specification
- **Anexo AG:** Lista de Formatos de Foto Soportados
- **Anexo AH:** Ejemplos de Metadata EXIF
- **Anexo AI:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo AJ:** Configuración de CDN
- **Anexo AK:** Procedimiento de Sanitización de Metadata
- **Anexo AL:** Procedimiento de Versionado de Fotos
- **Anexo AM:** Procedimiento de Eliminación Segura
- **Anexo AN:** Procedimiento de Cambio de Visibilidad
- **Anexo AO:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AP:** Procedimiento de Detección de Duplicadas
- **Anexo AQ:** Procedimiento de Recuperación ante Fallos

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-08. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>