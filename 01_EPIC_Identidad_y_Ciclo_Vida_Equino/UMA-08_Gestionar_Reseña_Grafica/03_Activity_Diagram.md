# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.1  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrorador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, Data Architects, QA Leads, Legal Counsel, Compliance Officers y auditores de procesos de gestión multimedia  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  
> **PlantUML Version:** 1.2026.7  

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

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la gestión de fotos de equinos, con énfasis en las particularidades únicas de este UC:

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
- **Integración con UMA-15** (perfil integral) y **UMA-16** (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC08 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica (miniaturas, notificaciones, sellado)
5. **Servir como contrato** entre negocio, desarrollo, legal y compliance
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
11. **Documentar compliance ético** (GDPR Art. 25 para fotos y GPS)
12. **Modelar integración bidireccional** con UMA-15 y UMA-16
13. **Modelar fallbacks graceful** (S3 directo, queue local, validación manual)
14. **Modelar procesamiento asíncrono** con generación de miniaturas
15. **Modelar versionado** de fotos con preservación de historial
16. **Modelar eliminación segura** con cuarentena de 30 días

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 12+ swimlanes (~45 pasos)
- ✅ **5 diagramas de flujos alternativos** (consentimiento GPS, sin GPS, versionado, cambio visibilidad, eliminación segura)
- ✅ **10 diagramas de flujos de excepción** (formato inválido, tamaño excedido, S3 no disponible, CDN no disponible, KIZUSHI no disponible, equino no encontrado, permisos insuficientes, foto corrupta, consentimiento revocado, duplicada detectada)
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
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-08) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | **Integración bidireccional**: validación de equinos, perfil integral, visibilidad |
| `04_Initial_Domain_Model.md` (UMA-08) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-08) | **Complementa**: estados de foto |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC08 |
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
| **AD10** | **Ethics Compliance** | Protección de datos sensibles (GDPR Art. 25) |
| **AD11** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente |
| **AD12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **AD13** | **Async-Processing-Aware** | Procesamiento asíncrono con generación de miniaturas |
| **AD14** | **Privacy-Aware** | Protección de fotos y GPS |
| **AD15** | **Consent-Aware** | Consentimiento explícito para geolocalización |
| **AD16** | **Versioning-Aware** | Versionado de fotos con preservación de historial |
| **AD17** | **Graceful Fallback** | Fallbacks graceful modelados explícitamente |
| **AD18** | **Bidirectional Integration** | Integración con UMA-15 y UMA-16 |
| **AD19** | **CDN-Aware** | Distribución de contenido con invalidación rápida |
| **AD20** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Subir foto`, `Cifrar foto` |
| **Decisión** | Pregunta con ¿? | `¿Formato válido?`, `¿GPS presente?` |
| **Swimlane Actor** | Nombre del rol | `Actor`, `Coordinador`, `Veterinario` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA`, `S3`, `CDN` |
| **Objeto** | Sustantivo con tipo | `Foto : Entity`, `MetadataEXIF : ValueObject` |
| **Excepción** | Nombre del error | `FORMATO_INVALIDO`, `TAMANO_EXCEDIDO` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, UMA-15, UMA-16 |
| **🟣 Morado** | Sistemas externos multimedia | Cámara/Móvil, EXIF Parser, Hash Perceptual |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | NOTIFY, generación de miniaturas |
| **🟤 Marrón** | Multimedia Data | Fotos, miniaturas, metadata |
| **🔷 Cian** | Storage/Distribution | S3 WORM, CDN |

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
[REG: GDPR Art. 25] [ETH: Privacy by Design] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC08_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal - UMA-08: Resena Grafica (疾風)

|Actor|

start

:Iniciar proceso de subida de foto;
note right
  **Trigger:**
  - Foto disponible en dispositivo
  - Actor inicia wizard de subida
  - Permisos de subida validados
end note

:Seleccionar foto desde dispositivo;

:Seleccionar equino asociado;

:Configurar opciones iniciales;

|SHUGO|

:Validar autenticacion (OAuth 2.0 + MFA);
note right
  **RF-UMA-08-030**
  **RNF-UMA-08-030**
  SLA: < 50ms
end note

if (¿Token valido?) then (No)

  |UMA|
  :Retornar HTTP 401 AUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-08-071**
    **Excepcion 1**
  end note
  stop

else (Si)

  :Validar permisos (uma:foto:create);
  note right
    **RF-UMA-08-031**
    **RNF-UMA-08-031**
    SLA: < 50ms
  end note
endif

if (¿Permisos OK?) then (No)

  |UMA|
  :Retornar HTTP 403 INSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-08-071**
    **Excepcion 2**
  end note
  stop

else (Si)
endif

|HITO|

:Validar relacion actor-equino;
note right
  **RF-UMA-08-023**
  SLA: < 100ms
end note

if (¿Relacion valida?) then (No)

  |UMA|
  :Retornar HTTP 403 RELACION_NO_VALIDA;
  note right
    **RF-UMA-08-071**
    **Excepcion 3**
  end note
  stop

else (Si)
endif

|UMA|

:Validar formato de foto;
note right
  **RF-UMA-08-006**
  Validacion de:
  - Extension
  - MIME type
  - Magic bytes
  SLA: < 100ms
end note

if (¿Formato valido?) then (No)
  :Retornar HTTP 400 FORMATO_NO_SOPORTADO;
  note right
    **RF-UMA-08-070**
    **Excepcion 4**
  end note
  stop
else (Si)
endif

:Validar tamano de foto (<= 50MB);
note right
  **RF-UMA-08-007**
  SLA: < 50ms
end note

if (¿Tamano valido?) then (No)
  :Retornar HTTP 400 TAMANO_EXCEDIDO;
  note right
    **RF-UMA-08-070**
    **Excepcion 5**
  end note
  stop
else (Si)
endif

:Calcular checksum SHA-256 de la foto;
note right
  **RF-UMA-08-008**
  Para integridad
  SLA: < 200ms por 10MB
end note

:Verificar que no exista foto con mismo checksum;

if (¿Foto ya existe?) then (Si)
  :Retornar HTTP 409 FOTO_DUPLICADA_EXACTA;
  note right
    **RF-UMA-08-073**
    **Excepcion 6**
  end note
  stop
else (No)
endif

|EXIF|

:Extraer metadata EXIF (camara, fecha, GPS, autor);
note right
  **RF-UMA-08-010 a RF-08-014**
  SLA: < 100ms
end note

|UMA|

if (¿GPS presente en metadata?) then (Si)

  |Actor|

  :Solicitar consentimiento explicito para geolocalizacion;
  note right
    **RF-UMA-08-035**
    **RP-UMA-08-001**
    GDPR Art. 25 compliance
  end note

  if (¿Consentimiento otorgado?) then (No)

    |UMA|
    :Eliminar GPS de metadata EXIF;
    note right
      **RF-UMA-08-037**
      **RP-UMA-08-015**
      Sanitizacion automatica
    end note

  else (Si)

    |UMA|
    :Cifrar GPS con AES-256-GCM;
    note right
      **RF-UMA-08-036**
      **RP-UMA-08-004**
      Cifrado en reposo
    end note

  endif

else (No)
endif

|UMA|

:Sanitizar metadata sensible;
note right
  **RF-UMA-08-015**
  **RP-UMA-08-015**
  Eliminar datos innecesarios
end note

:Cifrar foto con AES-256-GCM;
note right
  **RF-UMA-08-016**
  **RS-UMA-08-019**
  Cifrado en reposo
  SLA: < 100ms por 10MB
end note

fork

  |S3|

  :Almacenar foto cifrada en S3 WORM;
  note right
    **RF-UMA-08-017**
    SLA: < 2000ms
  end note

  if (¿S3 disponible?) then (No)

    |UMA|
    :Activar fallback a queue local;
    note right
      **RNF-UMA-08-018**
      Circuit breaker se abre
    end note

    :Almacenar foto en queue local cifrada;

    :Programar job de reintento;

  else (Si)
  endif

fork again

  |UMA|

  :Generar miniaturas (small, medium, large);
  note right
    **RF-UMA-08-018**
    - small: 150px
    - medium: 500px
    - large: 1000px
    SLA: < 500ms
  end note

  |CDN|

  :Almacenar miniaturas en CDN;
  note right
    **RF-UMA-08-019**
    SLA: < 500ms
  end note

  if (¿CDN disponible?) then (No)

    |UMA|
    :Activar fallback a S3 directo;
    note right
      **RNF-UMA-08-019**
      Degradacion graceful
    end note

    :Almacenar miniaturas en S3;

    :Programar job de sincronizacion con CDN;

  else (Si)
  endif

end fork

|HashP|

:Calcular hash perceptual (pHash/dHash);
note right
  **RF-UMA-08-020**
  SLA: < 300ms
end note

|UMA|

:Detectar fotos similares por hash perceptual;
note right
  **RF-UMA-08-021**
  SLA: < 500ms
end note

if (¿Fotos similares detectadas?) then (Si)

  :Notificar al actor sobre fotos similares;

  |Actor|

  :Decidir: (a) reemplazar, (b) subir como nueva, (c) cancelar;

  if (¿Decision?) then (Cancelar)
    :Cancelar subida;
    stop
  else (Reemplazar / Subir nueva)
  endif

else (No)
endif

|UMA|

:Asociar foto con equino;
note right
  **RF-UMA-08-022**
  SLA: < 50ms
end note

:Aplicar visibilidad por defecto;
note right
  **RF-UMA-08-015**
  - Privada (propietario)
  - Restringida (veterinario)
  - Publica (coordinador)
end note

:Persistir foto en BD (transaccion ACID);
note right
  **RF-UMA-08-040**
  SLA: < 80ms
end note

:Crear entrada en audit trail;
note right
  **RF-UMA-08-051**
  Audit trail inmutable
  SLA: < 200ms
end note

|KIZUSHI|

:Sellar entrada de audit con PQC + LTV;
note right
  **RF-UMA-08-054**
  **RC-UMA-08-009**
  - Ed25519 (firma clasica)
  - ML-DSA-65 (firma PQC)
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  SLA: < 500ms
end note

if (¿KIZUSHI disponible?) then (No)

  |UMA|
  :Bufferizar evento localmente;
  :Reintentar con exponential backoff;

  if (¿Todos los reintentos fallan?) then (Si)
    :Enviar a Dead Letter Queue;
    :Alertar a SRE team;
  else (No)
    :Sellar exitosamente;
  endif

else (Si)
endif

|UMA|

:Emitir eventos de dominio;
note right
  **RF-UMA-08-057**
  - FotoSubida
  - VisibilidadAplicada
  - GeolocalizacionConsentida (si aplica)
  SLA: < 20ms (async)
end note

fork

  |NOTIFY|

  :Notificar al actor;
  note right
    **RF-UMA-08-028**
    Email + Push
    SLA: < 500ms
  end note

fork again

  |UMA15|

  :Consumir evento para actualizar perfil integral;
  note right
    **RF-UMA-08-046**
    **RF-UMA-08-047**
    SLA: < 500ms
  end note

fork again

  |UMA16|

  :Consumir evento para aplicar politicas de visibilidad;
  note right
    **RF-UMA-08-049**
    **RF-UMA-08-050**
    SLA: < 500ms
  end note

end fork

|UMA|

:Retornar HTTP 201 Created con metadata de foto;
note right
  **RF-UMA-08-068**
  **RF-UMA-08-075**
  **RF-UMA-08-076**
  Incluye:
  - foto_id
  - URLs de miniaturas
  - metadata EXIF
  - visibilidad
  - audit_trail_ref
end note

:Incrementar metricas;

:Loguear operacion en KIZUSHI audit trail;
note right
  **RF-UMA-08-051**
  SLA: < 50ms
end note

|Actor|

:Recibe confirmacion con metadata de foto;

stop

@enduml
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-08 consta de **~45 pasos** distribuidos en **12+ swimlanes** (Actor, SHUGO, HITO, UMA, EXIF, S3, CDN, HashP, KIZUSHI, NOTIFY, UMA15, UMA16) con **3 forks de concurrencia** y **15+ decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~45 |
| **Total de decisiones** | 15+ |
| **Total de forks** | 3 |
| **Total de joins** | 3 |
| **Swimlanes** | 12+ |
| **Tiempo total estimado (p50)** | ~2500ms |
| **Tiempo total estimado (p95)** | ~4000ms |
| **Tiempo total estimado (p99)** | ~5000ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Actor** | 6 | 13% |
| **SHUGO** | 2 | 4% |
| **HITO** | 1 | 2% |
| **UMA** | 18 | 40% |
| **EXIF** | 1 | 2% |
| **S3** | 1 | 2% |
| **CDN** | 1 | 2% |
| **HashP** | 1 | 2% |
| **KIZUSHI** | 1 | 2% |
| **NOTIFY** | 1 | 2% |
| **UMA15** | 1 | 2% |
| **UMA16** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Subida con Geolocalización Consentida

**Condición de activación:** Foto tiene GPS en metadata EXIF y actor otorga consentimiento explícito.

```plantuml
@startuml UC08_Alt_GPS_Consentido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 - Subida con Geolocalizacion Consentida (疾風)

|Actor|

start

:Actor inicia subida de foto;

|UMA|

:UMA valida formato y tamano;

|EXIF|

:EXIF Parser extrae metadata EXIF;

|UMA|

:UMA detecta GPS en metadata;

|Actor|

:Sistema solicita consentimiento explicito para geolocalizacion;
note right
  **RF-UMA-08-035**
  **RP-UMA-08-001**
  GDPR Art. 25 compliance
  Consentimiento versionado
end note

:Actor otorga consentimiento con firma digital;

|UMA|

:Valida consentimiento (version + vigencia);

:Cifra GPS con AES-256-GCM;
note right
  **RF-UMA-08-036**
  **RP-UMA-08-004**
  Cifrado en reposo
end note

|S3|

:Almacena GPS cifrado en S3 WORM;

|UMA|

:Asocia GPS con foto en BD;

:Continua con flujo principal desde paso 10;

stop

@enduml
```

**Resultado:** GPS almacenado cifrado, consentimiento versionado en audit trail.

---

### 5.2. Alternativa 2: Subida sin Geolocalización

**Condición de activación:** Foto tiene GPS en metadata EXIF pero actor NO otorga consentimiento.

```plantuml
@startuml UC08_Alt_Sin_GPS
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 - Subida sin Geolocalizacion (疾風)

|Actor|

start

:Actor inicia subida de foto;

|UMA|

:UMA valida formato y tamano;

|EXIF|

:EXIF Parser extrae metadata EXIF;

|UMA|

:UMA detecta GPS en metadata;

|Actor|

:Sistema solicita consentimiento explicito para geolocalizacion;

:Actor NO otorga consentimiento;

|UMA|

:Elimina GPS de metadata EXIF;
note right
  **RF-UMA-08-037**
  **RP-UMA-08-015**
  Sanitizacion automatica
end note

:Loguea rechazo de consentimiento en audit trail;

:Continua con flujo principal desde paso 10;

stop

@enduml
```

**Resultado:** GPS removido, foto almacenada sin geolocalización, rechazo registrado en audit trail.

---

### 5.3. Alternativa 3: Versionado de Foto

**Condición de activación:** Actor quiere reemplazar una foto existente manteniendo historial.

```plantuml
@startuml UC08_Alt_Versionado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 - Versionado de Foto (疾風)

|Actor|

start

:Actor selecciona foto existente para reemplazar;

|UMA|

:UMA valida permisos de actualizacion;

:UMA crea version anterior (snapshot);
note right
  **RF-UMA-08-043**
  **RF-UMA-08-044**
  Preservacion de historial
end note

:UMA mueve version anterior a bucket de historico;

|Actor|

:Actor sube nueva foto;

|UMA|

:Continua con flujo principal desde paso 5;

:Al completar subida:

:Actualiza referencia de foto activa;

:Emite evento FotoVersionada;

|KIZUSHI|

:Sella evento con PQC + LTV;

|UMA|

:Loguea versionado en audit trail;

stop

@enduml
```

**Resultado:** Foto reemplazada, versión anterior preservada en histórico, audit trail completo.

---

### 5.4. Alternativa 4: Cambio de Visibilidad con Invalidación de CDN

**Condición de activación:** Actor cambia visibilidad de foto (ej: pública → privada).

```plantuml
@startuml UC08_Alt_Cambio_Visibilidad
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 - Cambio de Visibilidad (疾風)

|Actor|

start

:Actor selecciona foto;

:Actor cambia visibilidad (publica/privada/restringida);

|UMA|

:UMA valida permisos de gestion de visibilidad;

:UMA actualiza visibilidad en BD;
note right
  **RF-UMA-08-032**
  Optimistic locking
end note

:UMA emite evento VisibilidadCambiada;

fork

  |UMA16|

  :UMA-16 consume evento para actualizar politicas;
  note right
    **RF-UMA-08-050**
    SLA: < 500ms
  end note

fork again

  |CDN|

  :CDN invalida cache de miniaturas;
  note right
    **RF-UMA-08-033**
    SLA: < 100ms
  end note

  if (¿Visibilidad cambio a privada?) then (Si)
    :Elimina miniaturas de CDN;
  else (No)
    :Actualiza politicas de acceso;
  endif

end fork

|UMA|

:Crea entrada en audit trail;

|KIZUSHI|

:Sella entrada con PQC + LTV;

|UMA|

:Retorna HTTP 200 OK;

stop

@enduml
```

**Resultado:** Visibilidad actualizada, cache de CDN invalidado, UMA-16 actualizado.

---

### 5.5. Alternativa 5: Eliminación Segura

**Condición de activación:** Actor quiere eliminar una foto existente.

```plantuml
@startuml UC08_Alt_Eliminacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 - Eliminacion Segura (疾風)

|Actor|

start

:Actor selecciona foto para eliminar;

|UMA|

:UMA valida permisos de eliminacion;

:UMA solicita confirmacion;

|Actor|

:Actor confirma eliminacion;

|UMA|

:Marca foto como eliminada (soft delete);
note right
  **RF-UMA-08-040**
  Eliminacion reversible
end note

fork

  |CDN|

  :Elimina miniaturas de CDN;
  note right
    **RF-UMA-08-041**
  end note

fork again

  |S3|

  :Mueve foto cifrada a bucket de cuarentena;
  note right
    **RF-UMA-08-042**
    Cuarentena de 30 dias
  end note

end fork

|UMA|

:Actualiza asociacion con equino;

:Emite evento FotoEliminada;

fork

  |UMA15|

  :UMA-15 consume evento para actualizar perfil;

fork again

  |UMA16|

  :UMA-16 consume evento para actualizar visibilidad;

end fork

|UMA|

:Crea entrada en audit trail;

|KIZUSHI|

:Sella entrada con PQC + LTV;

|UMA|

:Programa job de eliminacion definitiva en 30 dias;

:Retorna HTTP 200 OK;

stop

@enduml
```

**Resultado:** Foto marcada como eliminada, miniaturas removidas, cuarentena de 30 días, audit trail completo.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC08_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 1 - Actor no Autenticado (疾風)

|Actor|

start

:Actor envia request de subida sin token o con token expirado;

|SHUGO|

:Valida token;

if (¿Token valido?) then (No)

  |UMA|
  :Retorna HTTP 401 AUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-08-071**
    **RNF-UMA-08-030**
  end note

  |KIZUSHI|
  :Loguea intento fallido;
  note right
    **RNF-UMA-08-034**
  end note

  stop

else (Si)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Subida

```plantuml
@startuml UC08_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 2 - Sin Permisos de Subida (疾風)

|Actor|

start

:Actor autenticado pero sin permiso "uma:foto:create";

|SHUGO|

:Evalua permisos;

if (¿Permisos OK?) then (No)

  |UMA|
  :Retorna HTTP 403 INSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-08-071**
    **RNF-UMA-08-031**
  end note

  |KIZUSHI|
  :Loguea intento;
  note right
    **RNF-UMA-08-034**
  end note

  stop

else (Si)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

### 6.3. Excepción 3: Relación Actor-Equino No Válida

```plantuml
@startuml UC08_Exc_RelacionNoValida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 3 - Relacion Actor-Equino No Valida (疾風)

|Actor|

start

:Actor intenta subir foto de equino sin relacion;

|HITO|

:Valida relacion actor-equino;

if (¿Relacion valida?) then (No)

  |UMA|
  :Retorna HTTP 403 RELACION_NO_VALIDA;
  note right
    **RF-UMA-08-071**
    **RF-UMA-08-023**
  end note

  |KIZUSHI|
  :Loguea intento;

  stop

else (Si)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

### 6.4. Excepción 4: Formato de Foto No Soportado

```plantuml
@startuml UC08_Exc_FormatError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 4 - Formato de Foto No Soportado (疾風)

|Actor|

start

:Actor sube foto;

|UMA|

:Valida formato de foto;

switch (Tipo de error)
  case (Formato no soportado)
    :Retorna HTTP 400 FORMATO_NO_SOPORTADO;
    note right
      **RF-UMA-08-070**
      Formatos soportados:
      JPEG, PNG, HEIC, WebP, TIFF
    end note
  case (Archivo corrupto)
    :Retorna HTTP 400 ARCHIVO_CORRUPTO;
  case (Checksum invalido)
    :Retorna HTTP 400 CHECKSUM_INVALIDO;
  case (Extension no coincide)
    :Retorna HTTP 400 EXTENSION_NO_COINCIDE;
endswitch

|KIZUSHI|
:Loguea error;

stop

@enduml
```

---

### 6.5. Excepción 5: Tamaño de Foto Excedido

```plantuml
@startuml UC08_Exc_SizeError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 5 - Tamano de Foto Excedido (疾風)

|Actor|

start

:Actor sube foto;

|UMA|

:Valida tamano de foto;

if (¿Tamano > 50MB?) then (Si)

  :Retorna HTTP 400 TAMANO_EXCEDIDO;
  note right
    **RF-UMA-08-070**
    **RF-UMA-08-007**
    Limite: 50MB
  end note

  :Sugiere compresion de foto;

  |KIZUSHI|
  :Loguea error;

  stop

else (No)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

### 6.6. Excepción 6: Foto Duplicada Exacta Detectada

```plantuml
@startuml UC08_Exc_DuplicadaExacta
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 6 - Foto Duplicada Exacta (疾風)

|Actor|

start

:Actor sube foto;

|UMA|

:Calcula checksum SHA-256;

:Verifica si existe foto con mismo checksum;

if (¿Checksum ya existe?) then (Si)

  :Retorna HTTP 409 FOTO_DUPLICADA_EXACTA;
  note right
    **RF-UMA-08-073**
    Muestra foto existente
  end note

  :Ofrece opciones:
  - Ver foto existente
  - Cancelar subida
  - Subir con otro equino;

  |Actor|

  :Actor decide accion;

  stop

else (No)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

### 6.7. Excepción 7: S3 no Disponible

```plantuml
@startuml UC08_Exc_S3NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 7 - S3 no Disponible (疾風)

|UMA|

start

:UMA intenta almacenar foto cifrada en S3;

|S3|

:S3 retorna error o timeout > 2000ms;

|UMA|

:Circuit breaker de S3 se abre (tras 5 fallos);
note right
  **RNF-UMA-08-020**
end note

:Activa fallback a queue local;
note right
  **RNF-UMA-08-018**
end note

:Almacena foto en queue local cifrada;

:Programa job de reintento;

:Retorna HTTP 202 Accepted (foto pendiente);

stop

@enduml
```

---

### 6.8. Excepción 8: CDN no Disponible

```plantuml
@startuml UC08_Exc_CDNNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 8 - CDN no Disponible (疾風)

|UMA|

start

:UMA intenta almacenar miniaturas en CDN;

|CDN|

:CDN retorna error o timeout > 500ms;

|UMA|

:Circuit breaker de CDN se abre (tras 5 fallos);
note right
  **RNF-UMA-08-019**
end note

:Activa fallback a S3 directo;

:Almacena miniaturas en S3;

:Programa job de sincronizacion con CDN;

:Retorna HTTP 201 Created (miniaturas en S3 temporalmente);

stop

@enduml
```

---

### 6.9. Excepción 9: KIZUSHI no Disponible

```plantuml
@startuml UC08_Exc_KIZUSHINoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 9 - KIZUSHI no Disponible (疾風)

|UMA|

start

:UMA intenta sellar entrada de audit con KIZUSHI;

|KIZUSHI|

:KIZUSHI retorna error o timeout > 1000ms;

|UMA|

:Bufferiza evento localmente;

:Reintenta con exponential backoff (3 intentos);

if (¿Todos los reintentos fallan?) then (Si)

  :Envia eventos a Dead Letter Queue;

  :Alerta a SRE team via PagerDuty;
  note right
    **RF-UMA-08-067**
  end note

else (No)

  :Sella eventos exitosamente;

endif

:Continua con flujo normal;

stop

@enduml
```

---

### 6.10. Excepción 10: Consentimiento Revocado

```plantuml
@startuml UC08_Exc_ConsentimientoRevocado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepcion 10 - Consentimiento Revocado (疾風)

|Actor|

start

:Actor intenta subir foto con GPS en metadata;

|UMA|

:Valida consentimiento de geolocalizacion;

if (¿Consentimiento vigente?) then (No)

  :Retorna HTTP 403 CONSENTIMIENTO_INVALIDO;
  note right
    **RF-UMA-08-071**
    **RP-UMA-08-012**
  end note

  :Elimina GPS de metadata automaticamente;
  note right
    **RF-UMA-08-037**
  end note

  :Loguea intento en audit trail;

  :Notifica a DPO;

  stop

else (Si)
  :Continua con flujo principal;
  stop
endif

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC08 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 10 | Fin de flujos de excepción |
| **Action** | ▭ | ~45 | Actividades atómicas |
| **Decision/Merge** | ◇ | 15+ | Gateways con condiciones |
| **Fork** | ▬ | 3 | Inicio de concurrencia |
| **Join** | ▬ | 3 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~30 | Paso de datos |
| **Note** | 📝 | ~40 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO | < 50ms | RF-030 | RNF-030 |
| **A02** | Validar permisos | SHUGO | < 50ms | RF-031 | RNF-031 |
| **A03** | Validar relación actor-equino | HITO | < 100ms | RF-023 | RNF-031 |
| **A04** | Validar formato de foto | UMA | < 100ms | RF-006 | RNF-032 |
| **A05** | Validar tamaño de foto | UMA | < 50ms | RF-007 | RNF-032 |
| **A06** | Calcular checksum SHA-256 | UMA | < 200ms/10MB | RF-008 | RNF-032 |
| **A07** | Verificar foto existente | UMA | < 100ms | RF-008 | RNF-032 |
| **A08** | Extraer metadata EXIF | EXIF | < 100ms | RF-010 a RF-014 | RNF-032 |
| **A09** | Solicitar consentimiento GPS | Actor | Variable | RF-035 | RNF-068 |
| **A10** | Cifrar GPS con AES-256-GCM | UMA | < 100ms | RF-036 | RNF-029 |
| **A11** | Eliminar GPS de metadata | UMA | < 50ms | RF-037 | RNF-029 |
| **A12** | Sanitizar metadata sensible | UMA | < 50ms | RF-015 | RNF-029 |
| **A13** | Cifrar foto con AES-256-GCM | UMA | < 100ms/10MB | RF-016 | RNF-029 |
| **A14** | Almacenar foto en S3 WORM | S3 | < 2000ms | RF-017 | RNF-014 |
| **A15** | Generar miniaturas | UMA | < 500ms | RF-018 | RNF-006 |
| **A16** | Almacenar miniaturas en CDN | CDN | < 500ms | RF-019 | RNF-015 |
| **A17** | Calcular hash perceptual | HashP | < 300ms | RF-020 | RNF-008 |
| **A18** | Detectar fotos similares | UMA | < 500ms | RF-021 | RNF-008 |
| **A19** | Asociar foto con equino | UMA | < 50ms | RF-022 | RNF-031 |
| **A20** | Aplicar visibilidad por defecto | UMA | < 50ms | RF-015, RF-029 | RNF-031 |
| **A21** | Persistir foto en BD | UMA | < 80ms | RF-040 | RNF-014 |
| **A22** | Crear entrada en audit trail | UMA | < 200ms | RF-051 | RNF-065 |
| **A23** | Sellar entrada con PQC + LTV | KIZUSHI | < 500ms | RF-054 | RNF-065, RNF-066 |
| **A24** | Emitir eventos de dominio | UMA | < 20ms | RF-057 | RNF-051 |
| **A25** | Notificar al actor | NOTIFY | < 500ms | RF-028 | RNF-019 |
| **A26** | Notificar a UMA-15 | UMA15 | < 500ms | RF-046, RF-047 | RNF-008 |
| **A27** | Notificar a UMA-16 | UMA16 | < 500ms | RF-049, RF-050 | RNF-008 |
| **A28** | Retornar HTTP 201 Created | UMA | < 50ms | RF-068 | RNF-001 |
| **A29** | Incrementar métricas | UMA | < 10ms | — | RNF-055 |
| **A30** | Loguear operación en KIZUSHI | KIZUSHI | < 50ms | RF-051 | RNF-065 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-030 |
| **D02** | ¿Permisos OK? | RBAC + ABAC + ReBAC | Sí/No | RF-031 |
| **D03** | ¿Relación válida? | Actor-equino | Sí/No | RF-023 |
| **D04** | ¿Formato válido? | Extensión + MIME + magic bytes | Sí/No | RF-006 |
| **D05** | ¿Tamaño válido? | ≤ 50MB | Sí/No | RF-007 |
| **D06** | ¿Foto ya existe? | Checksum SHA-256 | Sí/No | RF-008 |
| **D07** | ¿GPS presente en metadata? | EXIF GPS tag | Sí/No | RF-013 |
| **D08** | ¿Consentimiento otorgado? | Consentimiento vigente | Sí/No | RF-035 |
| **D09** | ¿Fotos similares detectadas? | Hash perceptual | Sí/No | RF-021 |
| **D10** | ¿Decisión del actor? | Reemplazar/Subir/Cancelar | 3 opciones | RF-029 |
| **D11** | ¿S3 disponible? | Health check + circuit breaker | Sí/No | RF-017 |
| **D12** | ¿CDN disponible? | Health check + circuit breaker | Sí/No | RF-019 |
| **D13** | ¿KIZUSHI disponible? | Health check + circuit breaker | Sí/No | RF-054 |
| **D14** | ¿Todos los reintentos fallan? | Retry count | Sí/No | RF-067 |
| **D15** | ¿Visibilidad cambió a privada? | Estado anterior vs nuevo | Sí/No | RF-033 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-030 | 1.3% |
| **A02 (Permisos)** | RF-031 | 1.3% |
| **A03 (Relación)** | RF-023 | 1.3% |
| **A04 (Formato)** | RF-001 a RF-005 | 6.5% |
| **A05 (Tamaño)** | RF-007 | 1.3% |
| **A06 (Checksum)** | RF-008 | 1.3% |
| **A07 (Existente)** | RF-008 | 1.3% |
| **A08 (EXIF)** | RF-010 a RF-014 | 6.5% |
| **A09 (Consentimiento)** | RF-035 | 1.3% |
| **A10 (Cifrar GPS)** | RF-036 | 1.3% |
| **A11 (Eliminar GPS)** | RF-037 | 1.3% |
| **A12 (Sanitizar)** | RF-015 | 1.3% |
| **A13 (Cifrar foto)** | RF-016 | 1.3% |
| **A14 (S3)** | RF-017 | 1.3% |
| **A15 (Miniaturas)** | RF-018 | 1.3% |
| **A16 (CDN)** | RF-019 | 1.3% |
| **A17 (Hash perceptual)** | RF-020 | 1.3% |
| **A18 (Duplicadas)** | RF-021 | 1.3% |
| **A19 (Asociar)** | RF-022 | 1.3% |
| **A20 (Visibilidad)** | RF-029 a RF-034 | 7.8% |
| **A21 (Persistir)** | RF-040 | 1.3% |
| **A22 (Audit)** | RF-051 a RF-056 | 7.8% |
| **A23 (Sellado)** | RF-054 | 1.3% |
| **A24 (Eventos)** | RF-057 a RF-067 | 14.3% |
| **A25 (Notif actor)** | RF-028 | 1.3% |
| **A26 (UMA-15)** | RF-046, RF-047 | 2.6% |
| **A27 (UMA-16)** | RF-049, RF-050 | 2.6% |
| **A28 (Response)** | RF-068 a RF-077 | 13.0% |
| **A29 (Métricas)** | — | 0% |
| **A30 (Log)** | RF-051 | 1.3% |
| **Flujos Alternativos** | RF-024 a RF-028, RF-038, RF-039, RF-041 a RF-045 | 15.6% |
| **Flujos de Excepción** | RF-070 a RF-077 | 10.4% |
| **TOTAL** | **77 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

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

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Almacenamiento foto + miniaturas | S3 WORM + CDN | Ambas completadas | RNF-014, RNF-015 |
| **F02** | Notificaciones múltiples | Actor + UMA-15 + UMA-16 | Todas completadas | RNF-019, RNF-008 |
| **F03** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-065, RNF-066 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Subida de foto** | Transacción ACID completa | Consistencia fuerte requerida |
| **Almacenamiento S3** | Asíncrona con fallback | Performance + resiliencia |
| **Generación miniaturas** | Asíncrona con fallback | Performance + resiliencia |
| **Notificaciones** | Asíncronas best-effort | Performance + resiliencia |
| **Sellado PQC** | Asíncrono con buffer + retry | Performance + resiliencia |
| **Cambio visibilidad** | Síncrono con optimistic locking | Consistencia fuerte |
| **Eliminación** | Soft delete + cuarentena | Recuperabilidad |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación |
|-----------|------------|
| **Doble subida de misma foto** | Database constraint `UNIQUE(checksum, tenant_id)` + transaction isolation |
| **Doble cambio de visibilidad** | Optimistic locking con `version` field |
| **Doble eliminación** | Soft delete + idempotency key |
| **Subida mientras se elimina** | Estado de foto bloquea operaciones conflictivas |
| **Cambio visibilidad mientras se sube** | Estado de foto bloquea operaciones conflictivas |

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01: Validar auth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **A03: Validar relación** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A04: Validar formato** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A05: Validar tamaño** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A06: Calcular checksum** | 100ms | 180ms | 200ms | < 200ms/10MB | 2000ms |
| **A07: Verificar existente** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A08: Extraer EXIF** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A09: Solicitar consentimiento** | Variable | Variable | Variable | Variable | 60000ms |
| **A10: Cifrar GPS** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A11: Eliminar GPS** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A12: Sanitizar metadata** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A13: Cifrar foto** | 50ms | 90ms | 100ms | < 100ms/10MB | 2000ms |
| **A14: Almacenar S3** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A15: Generar miniaturas** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A16: Almacenar CDN** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A17: Calcular hash perceptual** | 150ms | 270ms | 300ms | < 300ms | 1000ms |
| **A18: Detectar similares** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A19: Asociar con equino** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A20: Aplicar visibilidad** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A21: Persistir BD** | 40ms | 70ms | 80ms | < 80ms | 500ms |
| **A22: Crear audit entry** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A23: Sellar PQC** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A24: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A25: Notificar actor** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A26: Notificar UMA-15** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A27: Notificar UMA-16** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A28: Retornar response** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A29: Incrementar métricas** | 5ms | 9ms | 10ms | < 10ms | 50ms |
| **A30: Loguear operación** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **TOTAL (p50)** | ~2500ms | — | — | < 3000ms | — |
| **TOTAL (p95)** | — | ~4000ms | — | < 5000ms | — |
| **TOTAL (p99)** | — | — | ~5000ms | < 6000ms | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | A01 | -80% latencia | SHUGO token cache |
| **Cache de permisos** | A02 | -80% latencia | SHUGO policies cache |
| **Cache de validaciones** | A04, A05, A07 | -50% latencia | Redis cache (1h TTL) |
| **Forks paralelos** | A14, A15, A23, A25, A26, A27 | -40% latencia total | Secciones 4.1, 9.1 |
| **Streaming upload** | A14 | -60% latencia | Chunked upload a S3 |
| **Async miniaturas** | A15, A16 | No bloquea | Background job |
| **Async notificaciones** | A25, A26, A27 | No bloquea | Event-driven |
| **Async sellado** | A23 | No bloquea | Buffer + retry |
| **Circuit breakers** | A14, A16, A23 | Previene cascading failures | Resilience4j |
| **Fallback a S3 directo** | A16 | No bloquea | CDN fallback |
| **Fallback a queue local** | A14 | No bloquea | S3 fallback |
| **Batch miniaturas** | A15 | -40% latencia | Múltiples tamaños en paralelo |
| **Hash perceptual cache** | A17 | -50% latencia | Redis cache |
| **Lazy EXIF extraction** | A08 | -30% latencia | Extraer solo campos necesarios |
| **CDN pre-warming** | A16 | -20% latencia | Pre-cargar miniaturas comunes |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Cifrado de fotos grandes** | A13 | CPU intensivo | Parallel encryption + GPU acceleration | Crypto Lead |
| **Cálculo hash perceptual** | A17 | Algoritmo complejo | GPU + caching | ML Engineer |
| **Almacenamiento S3** | A14 | Network I/O | Streaming upload + multipart | SRE Lead |
| **Sellado PQC** | A23 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | A25, A26, A27 | Múltiples destinos | Batch notifications | Integration Lead |
| **Generación miniaturas** | A15 | Image processing | Parallel generation | Data Architect |
| **Extracción EXIF** | A08 | Parsing complejo | Lazy extraction | Data Architect |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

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
| **W3C DID Core** | Identidad descentralizada | DID en audit trail | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en A23 | Crypto audit |
| **RFC 3161** | Timestamp | TSA timestamp en A23 | Crypto audit |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización | Unit test |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Photos)** | Cifrado AES-256-GCM | Privacy audit |
| **Privacy (GPS)** | Cifrado + consentimiento | Privacy audit |
| **Consent** | Consentimiento explícito para GPS | Consent tracking |
| **Transparency** | Metadata visible al actor | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo metadata necesaria | Privacy audit |
| **Purpose Limitation** | Solo para documentación equina | Privacy audit |

### 11.3. Audit Trail Regulatorio y Ético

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
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | A04 |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | A04 |
| **SENASA Res. 211/2019: Documentación visual** | ✅ Cumplido | A14, A25 |
| **Stud Book Standards: Documentación visual** | ✅ Cumplido | A14, A25 |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + consentimiento |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en A23 |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en A23 |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en audit trail |
| **EXIF 3.0: Metadata de imágenes** | ✅ Cumplido | A08 |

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

| Actividad | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|-----------|----------|-----------|-------------|-----------|--------------|------------|
| **A01** | RF-030 | RNF-030 | — | SHUGO KAGI | — | UMA-08-T-S-01 |
| **A02** | RF-031 | RNF-031 | — | SHUGO TORII | — | UMA-08-T-S-02 |
| **A03** | RF-023 | RNF-031 | BR-UMA-248 | HITO | — | UMA-08-T-U-01 |
| **A04** | RF-001 a RF-005 | RNF-032 | BR-UMA-226 a BR-UMA-230 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **A05** | RF-007 | RNF-032 | BR-UMA-232 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **A06** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-04 |
| **A07** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-05 |
| **A08** | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-I-01 |
| **A09** | RF-035 | RNF-068 | BR-UMA-260 | POST /v1/fotos | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **A10** | RF-036 | RNF-029 | BR-UMA-261 | POST /v1/fotos | — | UMA-08-T-S-03 |
| **A11** | RF-037 | RNF-029 | BR-UMA-262 | POST /v1/fotos | — | UMA-08-T-S-04 |
| **A12** | RF-015 | RNF-029 | BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-S-05 |
| **A13** | RF-016 | RNF-029 | BR-UMA-241 | POST /v1/fotos | — | UMA-08-T-S-06 |
| **A14** | RF-017 | RNF-014 | BR-UMA-242 | POST /v1/fotos | FotoSubida | UMA-08-T-I-02 |
| **A15** | RF-018 | RNF-006 | BR-UMA-243 | POST /v1/fotos | — | UMA-08-T-I-03 |
| **A16** | RF-019 | RNF-015 | BR-UMA-244 | POST /v1/fotos | — | UMA-08-T-I-04 |
| **A17** | RF-020 | RNF-008 | BR-UMA-245 | POST /v1/fotos | — | UMA-08-T-I-05 |
| **A18** | RF-021 | RNF-008 | BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-06 |
| **A19** | RF-022 | RNF-031 | BR-UMA-247 | POST /v1/fotos | — | UMA-08-T-I-07 |
| **A20** | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-08 |
| **A21** | RF-040 | RNF-014 | BR-UMA-265 | POST /v1/fotos | — | UMA-08-T-I-09 |
| **A22** | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-10 |
| **A23** | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | POST /v1/fotos/{id}/seal | EventSealed | UMA-08-T-I-11 |
| **A24** | RF-057 a RF-067 | RNF-051 | — | Kafka | FotoSubida, VisibilidadAplicada | UMA-08-T-I-12 |
| **A25** | RF-028 | RNF-019 | BR-UMA-253 | NOTIFY | — | UMA-08-T-I-13 |
| **A26** | RF-046, RF-047 | RNF-008 | BR-UMA-271, BR-UMA-272 | UMA-15 | FotoSubida | UMA-08-T-I-14 |
| **A27** | RF-049, RF-050 | RNF-008 | BR-UMA-274, BR-UMA-275 | UMA-16 | VisibilidadCambiada | UMA-08-T-I-15 |
| **A28** | RF-068 a RF-077 | RNF-001 a RNF-003 | — | POST /v1/fotos | FotoSubida | UMA-08-T-E-02 |
| **A29** | — | RNF-055 | — | — | — | UMA-08-T-P-01 |
| **A30** | RF-051 | RNF-065 | BR-UMA-276 | KIZUSHI | — | UMA-08-T-I-16 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC08-001: Cifrado AES-256-GCM para Fotos en Reposo

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible (equinos valiosos, personas, ubicaciones) que requiere protección especial.
- **Decisión**: Cifrar todas las fotos con AES-256-GCM antes de almacenar en S3.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 32
  - ✅ Integridad verificada (GCM incluye autenticación)
  - ⚠️ Overhead de performance en cifrado/descifrado
  - ⚠️ Requiere gestión de claves (KMS)
  - ⚠️ Complejidad adicional en recuperación de fotos

### 13.2. ADR-AD-UC08-002: Hash Perceptual para Detección de Duplicadas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden subir accidentalmente fotos duplicadas o muy similares.
- **Decisión**: Usar hash perceptual (pHash, dHash) para detectar fotos visualmente similares.
- **Consecuencias**:
  - ✅ Detección de duplicadas incluso con pequeñas variaciones
  - ✅ Reducción de storage
  - ✅ Mejor experiencia de usuario
  - ⚠️ Overhead de cálculo de hash
  - ⚠️ Posibles falsos positivos/negativos
  - ⚠️ Requiere threshold configurable

### 13.3. ADR-AD-UC08-003: Generación Asíncrona de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** Las galerías de fotos necesitan cargar rápidamente múltiples imágenes, pero la generación de miniaturas puede ser lenta.
- **Decisión**: Generar miniaturas de forma asíncrona después de la subida, con fallback a S3 directo si CDN falla.
- **Consecuencias**:
  - ✅ Subida más rápida (no bloquea en generación)
  - ✅ Carga rápida de galerías
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad de sincronización
  - ⚠️ Posible delay en disponibilidad de miniaturas
  - ⚠️ Necesita monitoring de generación

### 13.4. ADR-AD-UC08-004: Forks Paralelos para Almacenamiento

- **Estado**: ✅ Accepted
- **Contexto:** El almacenamiento de foto cifrada en S3 y las miniaturas en CDN son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar forks paralelos para almacenamiento en S3 y CDN.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40%)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.5. ADR-AD-UC08-005: Forks Paralelos para Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a diferentes destinos (actor, UMA-15, UMA-16) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar forks paralelos para notificaciones a múltiples destinos.
- **Consecuencias**:
  - ✅ Reduce latencia total (-70%)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.6. ADR-AD-UC08-006: Consentimiento Explícito para Geolocalización

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener GPS en metadata EXIF, lo que revela ubicación del actor/equino.
- **Decisión**: Requerir consentimiento explícito para almacenar GPS, con opción de eliminarlo automáticamente si no se otorga.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Fricción adicional en flujo de subida
  - ⚠️ Requiere UI clara para consentimiento
  - ⚠️ Necesita versionado de consentimientos

### 13.7. ADR-AD-UC08-007: Visibilidad por Defecto Privada

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible que no debe ser pública por defecto.
- **Decisión**: Establecer visibilidad por defecto como "privada" (solo actor y propietarios del equino).
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25 (Privacy by Default)
  - ✅ Control granular por el actor
  - ⚠️ Requiere acción explícita para hacer pública
  - ⚠️ Posible frustración de usuarios que quieren compartir
  - ⚠️ Necesita UI clara para cambio de visibilidad

### 13.8. ADR-AD-UC08-008: CDN con Invalidación Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos deben servirse rápidamente a usuarios en todo el mundo, pero la invalidación de cache puede ser lenta.
- **Decisión**: Usar CDN con invalidación rápida (< 100ms) al cambiar visibilidad.
- **Consecuencias**:
  - ✅ Performance global
  - ✅ Mejor experiencia de usuario
  - ✅ Reducción de carga en S3
  - ⚠️ Costo adicional de CDN
  - ⚠️ Complejidad de invalidación
  - ⚠️ Posible cache stale si invalidación falla

### 13.9. ADR-AD-UC08-009: Soft Delete con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas pueden necesitar ser recuperadas o auditadas.
- **Decisión**: Implementar soft delete con movimiento a bucket de cuarentena (30 días) antes de eliminación definitiva.
- **Consecuencias**:
  - ✅ Posibilidad de recuperación
  - ✅ Audit trail completo
  - ✅ Cumplimiento de requisitos legales
  - ⚠️ Storage adicional durante cuarentena
  - ⚠️ Complejidad de gestión de cuarentena
  - ⚠️ Necesita job de limpieza automática

### 13.10. ADR-AD-UC08-010: Sanitización de Metadata EXIF

- **Estado**: ✅ Accepted
- **Contexto:** La metadata EXIF puede contener información sensible (ubicación de casa, modelo de cámara, etc.).
- **Decisión**: Sanitizar metadata EXIF antes de almacenamiento, manteniendo solo información relevante (fecha, dimensiones).
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Reducción de storage
  - ⚠️ Pérdida de información potencialmente útil
  - ⚠️ Complejidad de sanitización
  - ⚠️ Necesita configuración de qué sanitizar

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC08-001** | Fotos con contenido inapropiado | 3 | 4 | 12 | Moderación manual + detección automática | Content Moderator |
| **RISK-AD-UC08-002** | Fuga de fotos privadas | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-AD-UC08-003** | Fuga de GPS | 2 | 5 | 10 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-AD-UC08-004** | S3 no disponible | 2 | 5 | 10 | Multi-region + fallback a queue local | SRE Lead |
| **RISK-AD-UC08-005** | CDN no disponible | 3 | 4 | 12 | Multi-CDN + fallback a S3 directo | SRE Lead |
| **RISK-AD-UC08-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-AD-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-AD-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-AD-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-AD-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-AD-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-AD-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-AD-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-AD-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-AD-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-08) | Entidades y VOs |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado A23 |
| `11_Privacy_Framework.md` | Privacidad en estados de fotos y GPS |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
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

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del diagrama de actividad |
| 1.1 | 2026-12-27 | Gastón Ruiz | Corrección de sintaxis PlantUML para compatibilidad con versión 1.2026.7: swimlanes simplificados, caracteres especiales removidos, sintaxis de if/switch/fork verificada |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo H:** Audit Trail Specification
- **Anexo I:** Lista de Formatos de Foto Soportados
- **Anexo J:** Ejemplos de Metadata EXIF
- **Anexo K:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo L:** Configuración de CDN
- **Anexo M:** Procedimiento de Sanitización de Metadata
- **Anexo N:** Procedimiento de Versionado de Fotos
- **Anexo O:** Procedimiento de Eliminación Segura
- **Anexo P:** Procedimiento de Cambio de Visibilidad
- **Anexo Q:** Procedimiento de Consentimiento de Geolocalización
- **Anexo R:** Procedimiento de Detección de Duplicadas
- **Anexo S:** Procedimiento de Recuperación ante Fallos
- **Anexo T:** Procedimiento de Invalidación de CDN
- **Anexo U:** UML 2.5 Activity Diagram Specification
- **Anexo V:** BPMN 2.0 Specification
- **Anexo W:** ISO 11784/11785 - Microchips de Animales
- **Anexo X:** UELN Standard (WAHO)
- **Anexo Y:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Z:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AA:** GDPR Art. 25 - Privacy by Design
- **Anexo AB:** RFC 3126 - Long-Term Validation
- **Anexo AC:** RFC 3161 - Timestamps
- **Anexo AD:** EXIF 3.0 Specification

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-08. Acceso obligatorio para Tech Leads, Business Analysts, Data Architects, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores.</i>
</div>