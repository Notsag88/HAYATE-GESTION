# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Data Architects, Tech Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Caso de Uso UML](#4-diagrama-de-caso-de-uso-uml)
- [5. Descripción Detallada de Actores](#5-descripción-detallada-de-actores)
- [6. Descripción Detallada de Casos de Uso](#6-descripción-detallada-de-casos-de-uso)
- [7. Relaciones entre Casos de Uso](#7-relaciones-entre-casos-de-uso)
- [8. Matriz de Actores vs. Casos de Uso](#8-matriz-de-actores-vs-casos-de-uso)
- [9. Escenarios de Uso](#9-escenarios-de-uso)
- [10. Casos de Uso Relacionados (EPIC 01)](#10-casos-de-uso-relacionados-epic-01)
- [11. Trazabilidad](#11-trazabilidad)
- [12. Consideraciones de Seguridad, Privacidad y Compliance](#12-consideraciones-de-seguridad-privacidad-y-compliance)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades únicas de este UC:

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
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, desarrollo, legal y compliance
5. **Facilitar la trazabilidad** desde requisitos hasta implementación
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-08
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance** regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346)
10. **Modelar integración** con sistemas multimedia (S3, CDN, KIZUSHI)
11. **Modelar procesamiento masivo** con bulk operations
12. **Modelar procesamiento asíncrono** con generación de miniaturas
13. **Modelar protección especial** de datos sensibles (fotos, GPS)
14. **Modelar consentimiento** para geolocalización
15. **Modelar versionado** de fotos con preservación de historial

### 1.3. Alcance

Este documento cubre:

- ✅ **13 actores** (3 primarios, 7 secundarios internos, 3 secundarios externos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-08) con 20 sub-casos include y 10 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **8 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad, privacidad y compliance**
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01 a UMA-07) | **Integración**: modelos de dominio compartidos |
| `01_EPIC_Domain_Model.md` | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad y retención |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en este documento |
|----------|----------|----------------------|
| **Actor** | Stick figure | Representa roles que interactúan con el sistema |
| **Use Case** | Elipse | Representa funcionalidad observable |
| **System Boundary** | Rectángulo | Delimita el sistema UMA |
| **Association** | Línea sólida | Relación actor-caso de uso |
| **Include** | Línea punteada con `<<include>>` | Comportamiento obligatorio |
| **Extend** | Línea punteada con `<<extend>>` | Comportamiento opcional |
| **Generalization** | Línea sólida con triángulo | Herencia entre actores o casos de uso |

### 2.2. Modelo de Cockburn

**Niveles de caso de uso aplicados:**

| Nivel | Descripción | Aplicación en UMA-08 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-08 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |
| **Cloud Level (Enterprise)** | Objetivo empresarial | ✅ Gestión multimedia completa del santuario |

### 2.3. Principios de Diseño del Diagrama

| # | Principio | Descripción |
|---|-----------|-------------|
| **UCD1** | **Actor-Centric** | Cada actor tiene un propósito claro |
| **UCD2** | **Goal-Oriented** | Cada caso de uso representa un objetivo |
| **UCD3** | **Minimal Coupling** | Casos de uso independientes cuando es posible |
| **UCD4** | **Maximal Cohesion** | Cada caso de uso hace una sola cosa |
| **UCD5** | **Boundary Clarity** | Límites del sistema bien definidos |
| **UCD6** | **Traceability** | Cada elemento es trazable a requisitos |
| **UCD7** | **Completeness** | Todos los actores y casos de uso documentados |
| **UCD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **UCD9** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente |
| **UCD10** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **UCD11** | **Async-Processing-Aware** | Procesamiento asíncrono con generación de miniaturas |
| **UCD12** | **Privacy-Aware** | Protección de datos sensibles (fotos, GPS) |
| **UCD13** | **Consent-Aware** | Consentimiento explícito para geolocalización |
| **UCD14** | **Versioning-Aware** | Versionado de fotos con preservación de historial |
| **UCD15** | **CDN-Aware** | Distribución de contenido con invalidación rápida |
| **UCD16** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario | Coordinador/Veterinario/Propietario | Revisor + ML Engineer + Ethics | Coordinador + Veterinario + Propietario | DMS + Administrador | **Coordinador + Veterinario + Propietario** |
| **Propósito** | Crear ID | Crear NN | Regularizar | Gestionar IDs | Detectar duplicados | Registrar nacimiento | Importar masivamente | **Gestionar fotos** |
| **Operación** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Volumen** | 1 | 1 | 1 | 1 | 1 | 1 | Miles/millones | **Miles de fotos** |
| **Multi-formato** | No | No | No | No | No | No | Sí | **Sí (JPEG, PNG, HEIC, WebP, TIFF)** |
| **Async processing** | No | No | No | No | No | No | Sí | **Sí (miniaturas, hash perceptual)** |
| **Cifrado** | No | No | No | No | Sí | Sí | Sí | **Sí (fotos + GPS)** |
| **Metadata extraction** | No | No | No | No | No | No | No | **Sí (EXIF)** |
| **Consentimiento** | No | No | No | No | No | Sí | Sí | **Sí (geolocalización)** |
| **Versionado** | No | No | No | No | No | No | No | **Sí (fotos)** |
| **CDN integration** | No | No | No | No | No | No | No | **Sí** |
| **Hash perceptual** | No | No | No | No | No | No | No | **Sí** |
| **Sub-casos include** | 10 | 13 | 15 | 14 | 16 | 16 | 20 | **20** |
| **Sub-casos extend** | 2 | 1 | 4 | 4 | 5 | 5 | 10 | **10** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | Muy Alta | Alta | Muy Alta | **Alta** |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Coordinador, Veterinario, Propietario | Inician la gestión de fotos para lograr un objetivo |
| **Secundarios (Internos)** | KIZUSHI, SHUGO IAM, S3 WORM, CDN, UMA-15, UMA-16, HITO | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | Cámara/Móvil, EXIF Parser, Hash Perceptual Service | Sistemas externos que proveen o reciben datos |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Coordinador | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-02** | Veterinario | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-03** | Propietario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-04** | KIZUSHI | Secundario Interno | Alta (por foto) | 🔴 Crítica |
| **ACT-05** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-06** | S3 WORM | Secundario Interno | Alta (por foto) | 🔴 Crítica |
| **ACT-07** | CDN | Secundario Interno | Alta (por visualización) | 🟠 Alta |
| **ACT-08** | UMA-15 | Secundario Interno | Media (por foto) | 🟠 Alta |
| **ACT-09** | UMA-16 | Secundario Interno | Media (por cambio visibilidad) | 🟠 Alta |
| **ACT-10** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-11** | Cámara/Móvil | Secundario Externo | Alta (por foto) | 🟠 Alta |
| **ACT-12** | EXIF Parser | Secundario Externo | Alta (por foto) | 🟠 Alta |
| **ACT-13** | Hash Perceptual Service | Secundario Externo | Alta (por foto) | 🟠 Alta |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC08_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

left to right direction

title Diagrama de Caso de Uso - UMA-08: Resena Grafica

actor "Coordinador" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario" as Prop #1976D2

actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "S3 WORM\n(Storage)" as S3 #757575
actor "CDN\n(Distribucion)" as CDN #757575
actor "UMA-15\n(Perfil Integral)" as UMA15 #757575
actor "UMA-16\n(Visibilidad)" as UMA16 #757575

actor "Camara/Movil\n(Fuente de Fotos)" as Camara #795548
actor "EXIF Parser\n(Metadata)" as EXIF #795548
actor "Hash Perceptual\nService" as HashP #795548

actor "Usuario Autorizado\n(uma:foto:create)" as UserAuth1 #4CAF50
actor "Usuario Autorizado\n(uma:foto:read)" as UserAuth2 #4CAF50
actor "Usuario Autorizado\n(uma:foto:update)" as UserAuth3 #4CAF50
actor "Usuario Autorizado\n(uma:foto:delete)" as UserAuth4 #4CAF50

package "Sistema HAYATE\n(UMA-08 Engine)" {
    usecase "UMA-08: Resena\nGrafica" as UC08 #4CAF50

    usecase "Validar Autenticacion" as UC08_1
    usecase "Validar Permisos" as UC08_2
    usecase "Validar Formato\nde Foto" as UC08_3
    usecase "Validar Tamano\nde Foto" as UC08_4
    usecase "Calcular Checksum\nSHA-256" as UC08_5
    usecase "Extraer Metadata\nEXIF" as UC08_6
    usecase "Sanitizar Metadata\nSensible" as UC08_7
    usecase "Cifrar Foto\n(AES-256-GCM)" as UC08_8
    usecase "Almacenar en\nS3 WORM" as UC08_9
    usecase "Generar Miniaturas" as UC08_10
    usecase "Almacenar Miniaturas\nen CDN" as UC08_11
    usecase "Calcular Hash\nPerceptual" as UC08_12
    usecase "Detectar Duplicadas" as UC08_13
    usecase "Asociar con Equino" as UC08_14
    usecase "Aplicar Visibilidad\npor Defecto" as UC08_15
    usecase "Crear Audit Entry" as UC08_16
    usecase "Sellar con PQC + LTV" as UC08_17
    usecase "Emitir Eventos\nde Dominio" as UC08_18
    usecase "Notificar a UMA-15" as UC08_19
    usecase "Notificar a UMA-16" as UC08_20
}

usecase "Consentimiento de\nGeolocalizacion" as UC08_21
usecase "Almacenar GPS\nCifrado" as UC08_22
usecase "Etiquetado de Foto" as UC08_23
usecase "Ordenamiento\nde Fotos" as UC08_24
usecase "Cambio de Visibilidad" as UC08_25
usecase "Invalidacion de\nCache CDN" as UC08_26
usecase "Versionado de Foto" as UC08_27
usecase "Eliminacion Segura" as UC08_28
usecase "Comparacion Visual\nde Duplicadas" as UC08_29
usecase "Mapa de Fotos\nGeolocalizadas" as UC08_30

Coord --> UC08 : "Sube fotos\nGestiona visibilidad\nEtiqueta y ordena"
Vet --> UC08 : "Sube fotos clinicas\nGestiona visibilidad"
Prop --> UC08 : "Sube fotos personales\nGestiona visibilidad"
Camara --> UC08 : "Provee fotos"

Coord -up-|> UserAuth1
Coord -up-|> UserAuth2
Coord -up-|> UserAuth3
Coord -up-|> UserAuth4

Vet -up-|> UserAuth1
Vet -up-|> UserAuth2
Vet -up-|> UserAuth3

Prop -up-|> UserAuth1
Prop -up-|> UserAuth2
Prop -up-|> UserAuth4

UserAuth1 --> UC08
UserAuth2 --> UC08
UserAuth3 --> UC08
UserAuth4 --> UC08

UC08 ..> UC08_1 : <<include>>
UC08 ..> UC08_2 : <<include>>
UC08 ..> UC08_3 : <<include>>
UC08 ..> UC08_4 : <<include>>
UC08 ..> UC08_5 : <<include>>
UC08 ..> UC08_6 : <<include>>
UC08 ..> UC08_7 : <<include>>
UC08 ..> UC08_8 : <<include>>
UC08 ..> UC08_9 : <<include>>
UC08 ..> UC08_10 : <<include>>
UC08 ..> UC08_11 : <<include>>
UC08 ..> UC08_12 : <<include>>
UC08 ..> UC08_13 : <<include>>
UC08 ..> UC08_14 : <<include>>
UC08 ..> UC08_15 : <<include>>
UC08 ..> UC08_16 : <<include>>
UC08 ..> UC08_17 : <<include>>
UC08 ..> UC08_18 : <<include>>
UC08 ..> UC08_19 : <<include>>
UC08 ..> UC08_20 : <<include>>

UC08_21 .> UC08_6 : <<extend>>
UC08_22 .> UC08_8 : <<extend>>
UC08_23 .> UC08_14 : <<extend>>
UC08_24 .> UC08_14 : <<extend>>
UC08_25 .> UC08_15 : <<extend>>
UC08_26 .> UC08_25 : <<extend>>
UC08_27 .> UC08_14 : <<extend>>
UC08_28 .> UC08_16 : <<extend>>
UC08_29 .> UC08_13 : <<extend>>
UC08_30 .> UC08_22 : <<extend>>

UC08_1 --> SHUGO : "Valida token"
UC08_2 --> SHUGO : "Evalua permisos"
UC08_3 --> EXIF : "Parsea formato"
UC08_6 --> EXIF : "Extrae metadata"
UC08_8 --> S3 : "Cifra y almacena"
UC08_9 --> S3 : "Almacena foto"
UC08_11 --> CDN : "Almacena miniaturas"
UC08_12 --> HashP : "Calcula hash"
UC08_13 --> HashP : "Compara hashes"
UC08_14 --> HITO : "Valida relacion"
UC08_16 --> KIZUSHI : "Registra audit"
UC08_17 --> KIZUSHI : "Sella con PQC"
UC08_18 --> UMA15 : "Notifica"
UC08_20 --> UMA16 : "Notifica"
UC08_21 --> Prop : "Solicita consentimiento"
UC08_22 --> S3 : "Almacena GPS cifrado"
UC08_26 --> CDN : "Invalida cache"
UC08_28 --> S3 : "Mueve a cuarentena"
UC08_30 --> Prop : "Muestra mapa"

note right of UC08
  **Caso de Uso Principal:**
  - ID: UMA-08
  - Prioridad: Alta (Fase 2)
  - Fase: Sprint 10-11
  - Complejidad: Alta
  - Volumen: Miles de fotos
  - Multi-formato: Si
  - Async: Si (miniaturas)
  - Cifrado: Si (fotos + GPS)
end note

note right of UC08_8
  **Cifrado AES-256-GCM:**
  - Fotos cifradas en reposo
  - GPS cifrado si consentimiento
  - Integridad verificada
end note

note right of UC08_12
  **Hash Perceptual:**
  - pHash o dHash
  - Deteccion de duplicadas
  - Threshold configurable
end note

note right of UC08_17
  **Sellado PQC + LTV:**
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - Validez 20+ anos
end note

note right of UC08_21
  **Consentimiento GPS:**
  - Explicito y versionado
  - Revocable
  - GDPR Art. 25 compliant
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC08_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas - UMA-08

package "Actores Primarios" {
    actor "Coordinador" as DMS
    actor "Veterinario" as Vet
    actor "Propietario" as Prop
}

package "Usuarios Autorizados (Generalizacion)" {
    actor "Usuario Autorizado\n(uma:foto:*)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC08.1: Validar Autenticacion" as UC1
    usecase "UC08.2: Validar Permisos" as UC2
    usecase "UC08.3: Validar Formato" as UC3
    usecase "UC08.4: Validar Tamano" as UC4
    usecase "UC08.5: Calcular Checksum" as UC5
    usecase "UC08.6: Extraer Metadata EXIF" as UC6
    usecase "UC08.7: Sanitizar Metadata" as UC7
    usecase "UC08.8: Cifrar Foto" as UC8
    usecase "UC08.9: Almacenar en S3" as UC9
    usecase "UC08.10: Generar Miniaturas" as UC10
    usecase "UC08.11: Almacenar en CDN" as UC11
    usecase "UC08.12: Calcular Hash Perceptual" as UC12
    usecase "UC08.13: Detectar Duplicadas" as UC13
    usecase "UC08.14: Asociar con Equino" as UC14
    usecase "UC08.15: Aplicar Visibilidad" as UC15
    usecase "UC08.16: Crear Audit Entry" as UC16
    usecase "UC08.17: Sellar con PQC" as UC17
    usecase "UC08.18: Emitir Eventos" as UC18
    usecase "UC08.19: Notificar UMA-15" as UC19
    usecase "UC08.20: Notificar UMA-16" as UC20
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC08.21: Consentimiento GPS" as UC21
    usecase "UC08.22: Almacenar GPS Cifrado" as UC22
    usecase "UC08.23: Etiquetado" as UC23
    usecase "UC08.24: Ordenamiento" as UC24
    usecase "UC08.25: Cambio Visibilidad" as UC25
    usecase "UC08.26: Invalidacion CDN" as UC26
    usecase "UC08.27: Versionado" as UC27
    usecase "UC08.28: Eliminacion Segura" as UC28
    usecase "UC08.29: Comparacion Visual" as UC29
    usecase "UC08.30: Mapa Fotos" as UC30
}

UserAuth --> DMS : <<generalize>>
UserAuth --> Vet : <<generalize>>
UserAuth --> Prop : <<generalize>>

UC1 ..> UC08_Main : <<include>>
UC2 ..> UC08_Main : <<include>>
UC3 ..> UC08_Main : <<include>>
UC4 ..> UC08_Main : <<include>>
UC5 ..> UC08_Main : <<include>>
UC6 ..> UC08_Main : <<include>>
UC7 ..> UC08_Main : <<include>>
UC8 ..> UC08_Main : <<include>>
UC9 ..> UC08_Main : <<include>>
UC10 ..> UC08_Main : <<include>>
UC11 ..> UC08_Main : <<include>>
UC12 ..> UC08_Main : <<include>>
UC13 ..> UC08_Main : <<include>>
UC14 ..> UC08_Main : <<include>>
UC15 ..> UC08_Main : <<include>>
UC16 ..> UC08_Main : <<include>>
UC17 ..> UC08_Main : <<include>>
UC18 ..> UC08_Main : <<include>>
UC19 ..> UC08_Main : <<include>>
UC20 ..> UC08_Main : <<include>>

UC21 .> UC6 : <<extend>>
UC22 .> UC8 : <<extend>>
UC23 .> UC14 : <<extend>>
UC24 .> UC14 : <<extend>>
UC25 .> UC15 : <<extend>>
UC26 .> UC25 : <<extend>>
UC27 .> UC14 : <<extend>>
UC28 .> UC16 : <<extend>>
UC29 .> UC13 : <<extend>>
UC30 .> UC22 : <<extend>>

note right of UC8
  **Cifrado AES-256-GCM:**
  Fotos y GPS cifrados
  en reposo
end note

note right of UC12
  **Hash Perceptual:**
  pHash/dHash para
  deteccion de duplicadas
end note

note right of UC17
  **Sellado PQC + LTV:**
  Firma criptografica
  con validez legal 20+ anos
end note

note right of UC21
  **Consentimiento GPS:**
  Explicito y versionado
  GDPR Art. 25 compliant
end note

note right of UC28
  **Eliminacion Segura:**
  Soft delete + cuarentena
  30 dias antes de eliminacion
end note

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Coordinador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la gestión de fotos del santuario, sube fotos institucionales y gestiona visibilidad |
| **Objetivo Principal** | Documentar visualmente a los equinos del santuario |
| **Frecuencia de Uso** | Alta (diaria) |
| **Nivel de Autoridad** | Alto: puede crear, leer, actualizar y eliminar fotos |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:foto:create`, `uma:foto:read`, `uma:foto:update`, `uma:foto:delete`, `uma:foto:manage_visibility` |
| **Dispositivos** | Web (desktop) + Mobile (iOS/Android) |
| **Conectividad** | Online + Offline-queue (mobile) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media-Alta |
| **Pain Points** | Subida masiva de fotos, gestión de visibilidad, detección de duplicadas |
| **Relación con UC** | Actor principal en 80% de las operaciones |

**Escenario Típico:**
> "María, Coordinadora del Refugio Los Aromos, sube 50 fotos de los nuevos equinos rescatados. Configura visibilidad pública para las fotos institucionales, etiqueta las fotos con 'rescate', 'junio-2026', y ordena cronológicamente. El sistema detecta 3 fotos duplicadas y le sugiere eliminarlas. María acepta y el sistema actualiza el perfil integral de cada equino en UMA-15."

---

#### **ACT-02: Veterinario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de fotos clínicas (evoluciones, tratamientos, lesiones) |
| **Objetivo Principal** | Documentar visualmente la evolución clínica de los equinos |
| **Frecuencia de Uso** | Alta (diaria) |
| **Nivel de Autoridad** | Medio: puede crear, leer y actualizar fotos clínicas |
| **Autenticación** | OAuth 2.0 + MFA + KYC |
| **Permisos Requeridos** | `uma:foto:clinical:create`, `uma:foto:clinical:read`, `uma:foto:clinical:update` |
| **Dispositivos** | Mobile (iOS/Android) + Web (desktop) |
| **Conectividad** | Online + Offline-queue (mobile) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Alta |
| **Pain Points** | Subida rápida desde móvil, metadata clínica, visibilidad restringida |
| **Relación con UC** | Actor principal en 15% de las operaciones |

**Escenario Típico:**
> "Dr. Juan, veterinario del santuario, sube fotos de la evolución de una herida de un equino desde su móvil. El sistema extrae metadata EXIF (fecha, ubicación GPS con consentimiento), etiqueta como 'clínica', 'herida', 'tratamiento-día-3'. Configura visibilidad restringida solo para veterinarios y coordinadores. El sistema actualiza el perfil integral en UMA-15."

---

#### **ACT-03: Propietario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Dueño del equino que sube fotos personales |
| **Objetivo Principal** | Documentar visualmente a su equino y compartir con el santuario |
| **Frecuencia de Uso** | Media (semanal) |
| **Nivel de Autoridad** | Bajo: puede crear, leer y eliminar sus propias fotos |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:foto:personal:create`, `uma:foto:personal:read`, `uma:foto:personal:update`, `uma:foto:personal:delete` |
| **Dispositivos** | Mobile (iOS/Android) principalmente |
| **Conectividad** | Online + Offline-queue (mobile) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Subida fácil desde móvil, privacidad, consentimiento GPS |
| **Relación con UC** | Actor principal en 5% de las operaciones |

**Escenario Típico:**
> "Ana, propietaria de 'Trueno', sube fotos de su equino desde su móvil. El sistema le pide consentimiento explícito para geolocalización (las fotos tienen GPS). Ana otorga consentimiento. El sistema cifra el GPS, asocia las fotos con 'Trueno', y configura visibilidad privada por defecto. Ana puede cambiar visibilidad a pública si desea compartir."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC08** | Persistir audit trail, sellar eventos de subida/eliminación/cambio visibilidad |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-05: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC08** | Validar autenticación y permisos de subida/consulta/eliminación |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-06: S3 WORM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Almacenamiento inmutable de fotos cifradas |
| **Interacción con UC08** | Almacenar fotos cifradas, miniaturas, versiones históricas |
| **Protocolo** | AWS SDK |
| **SLA** | 99.999999999% durabilidad, 99.99% disponibilidad |
| **Fallback** | Queue local + retry |
| **Criticalidad** | 🔴 Sin S3, no hay storage de fotos |

---

#### **ACT-07: CDN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Distribución global de miniaturas y fotos |
| **Interacción con UC08** | Servir miniaturas, invalidar cache al cambiar visibilidad |
| **Protocolo** | HTTP/HTTPS |
| **SLA** | 99.9% disponibilidad, < 100ms latency global |
| **Fallback** | S3 directo |
| **Criticalidad** | 🟠 Alta para performance |

---

#### **ACT-08: UMA-15**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Perfil integral del equino |
| **Interacción con UC08** | Recibir eventos de subida/eliminación de fotos para actualizar perfil |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Best effort |
| **Criticalidad** | 🟠 Alta |

---

#### **ACT-09: UMA-16**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Control de visibilidad |
| **Interacción con UC08** | Recibir eventos de cambio de visibilidad para aplicar políticas |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Best effort |
| **Criticalidad** | 🟠 Alta |

---

#### **ACT-10: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de actores y relaciones |
| **Interacción con UC08** | Validar que el actor tiene relación con el equino |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de relaciones |
| **Criticalidad** | 🟠 Alta |

---

### 5.3. Actores Secundarios Externos

#### **ACT-11: Cámara/Móvil**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Fuente de fotos |
| **Interacción con UC08** | Proveer fotos con metadata EXIF |
| **Protocolo** | File upload |
| **SLA** | Variable (depende del dispositivo) |
| **Fallback** | Ninguno |
| **Criticalidad** | 🟠 Alta (fuente de datos) |

---

#### **ACT-12: EXIF Parser**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Extracción de metadata EXIF |
| **Interacción con UC08** | Extraer cámara, fecha, GPS, autor de fotos |
| **Protocolo** | Librería interna |
| **SLA** | < 100ms por foto |
| **Fallback** | Metadata vacía |
| **Criticalidad** | 🟠 Alta |

---

#### **ACT-13: Hash Perceptual Service**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Cálculo de hash perceptual |
| **Interacción con UC08** | Calcular pHash/dHash para detección de duplicadas |
| **Protocolo** | Librería interna |
| **SLA** | < 300ms por foto |
| **Fallback** | Sin detección de duplicadas |
| **Criticalidad** | 🟠 Alta |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-08

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-08 |
| **Nombre** | Reseña Gráfica (Gestión de Fotos e Imágenes) |
| **Actor Principal** | Coordinador (gestión institucional) + Veterinario (fotos clínicas) + Propietario (fotos personales) |
| **Actores Secundarios** | KIZUSHI, SHUGO IAM, S3 WORM, CDN, UMA-15, UMA-16, HITO, Cámara/Móvil, EXIF Parser, Hash Perceptual Service |
| **Descripción** | Permite subir, almacenar, organizar y servir fotos de equinos de forma segura, con cifrado, metadata, miniaturas, detección de duplicadas, visibilidad configurable, versionado y eliminación segura |
| **Precondiciones** | Foto disponible en formato soportado, equino existe, actor autenticado con permisos, S3/CDN/KIZUSHI disponibles |
| **Postcondiciones (Éxito)** | Foto cifrada y almacenada, metadata extraída, miniaturas generadas, hash perceptual calculado, foto asociada a equino, audit trail completo, eventos emitidos y sellados, UMA-15/16 notificados |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 31 pasos (ver `01_Requirements_Specification.md` sección 5) |
| **Flujos Alternativos** | 10 (consentimiento GPS, almacenamiento GPS, etiquetado, ordenamiento, cambio visibilidad, invalidación CDN, versionado, eliminación segura, comparación visual, mapa fotos) |
| **Flujos de Excepción** | 10 (formato no soportado, tamaño excedido, foto duplicada, S3 no disponible, CDN no disponible, KIZUSHI no disponible, consentimiento revocado, equino no encontrado, permisos insuficientes, foto corrupta) |
| **Frecuencia** | Alta (diaria) |
| **Complejidad** | Alta (multi-formato + cifrado + metadata + visibilidad) |
| **Prioridad MVP** | 🟠 Alta (Fase 2) |
| **Fase** | Fase 2: Core (Sprint 10-11) |
| **Estimación** | 355 Story Points, 6 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC08.1: Validar Autenticación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SHUGO IAM |
| **Descripción** | Validar autenticación del actor con SHUGO |
| **Entrada** | Token JWT |
| **Salida** | Claims validados |
| **Errores** | Token inválido, token expirado |
| **SLA** | < 50ms |

---

#### **UC08.2: Validar Permisos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SHUGO IAM |
| **Descripción** | Validar permisos específicos de foto (RBAC + ABAC + ReBAC) |
| **Entrada** | Claims, acción solicitada |
| **Salida** | Decisión de autorización |
| **Errores** | Permisos insuficientes |
| **SLA** | < 50ms |

---

#### **UC08.3: Validar Formato de Foto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | EXIF Parser |
| **Descripción** | Validar que la foto está en formato soportado (JPEG, PNG, HEIC, WebP, TIFF) |
| **Entrada** | Foto |
| **Salida** | Validación exitosa o error |
| **Errores** | Formato no soportado |
| **SLA** | < 100ms |

---

#### **UC08.4: Validar Tamaño de Foto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que el tamaño de la foto no excede 50MB |
| **Entrada** | Foto |
| **Salida** | Validación exitosa o error |
| **Errores** | Tamaño excedido |
| **SLA** | < 50ms |

---

#### **UC08.5: Calcular Checksum SHA-256**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Calcular checksum SHA-256 de la foto para integridad |
| **Entrada** | Foto |
| **Salida** | Hash SHA-256 |
| **Errores** | Error de cálculo |
| **SLA** | < 200ms por 10MB |

---

#### **UC08.6: Extraer Metadata EXIF**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | EXIF Parser |
| **Descripción** | Extraer metadata EXIF de la foto (cámara, fecha, GPS, autor) |
| **Entrada** | Foto |
| **Salida** | Metadata EXIF extraída |
| **Errores** | Metadata no disponible, metadata corrupta |
| **SLA** | < 100ms |

---

#### **UC08.7: Sanitizar Metadata Sensible**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Sanitizar metadata sensible antes de almacenamiento |
| **Entrada** | Metadata EXIF |
| **Salida** | Metadata sanitizada |
| **Errores** | Error de sanitización |
| **SLA** | < 50ms |

---

#### **UC08.8: Cifrar Foto (AES-256-GCM)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | S3 WORM |
| **Descripción** | Cifrar foto con AES-256-GCM antes de almacenamiento |
| **Entrada** | Foto |
| **Salida** | Foto cifrada |
| **Errores** | Error de cifrado |
| **SLA** | < 100ms por 10MB |

---

#### **UC08.9: Almacenar en S3 WORM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | S3 WORM |
| **Descripción** | Almacenar foto cifrada en S3 WORM |
| **Entrada** | Foto cifrada |
| **Salida** | S3 key |
| **Errores** | S3 no disponible, error de almacenamiento |
| **SLA** | < 2000ms |

---

#### **UC08.10: Generar Miniaturas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Generar miniaturas (small: 150px, medium: 500px, large: 1000px) |
| **Entrada** | Foto |
| **Salida** | 3 miniaturas |
| **Errores** | Error de generación |
| **SLA** | < 500ms |

---

#### **UC08.11: Almacenar Miniaturas en CDN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | CDN |
| **Descripción** | Almacenar miniaturas en CDN para distribución global |
| **Entrada** | 3 miniaturas |
| **Salida** | URLs de CDN |
| **Errores** | CDN no disponible, error de almacenamiento |
| **SLA** | < 500ms |

---

#### **UC08.12: Calcular Hash Perceptual**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Hash Perceptual Service |
| **Descripción** | Calcular hash perceptual (pHash/dHash) para detección de duplicadas |
| **Entrada** | Foto |
| **Salida** | Hash perceptual |
| **Errores** | Error de cálculo |
| **SLA** | < 300ms |

---

#### **UC08.13: Detectar Duplicadas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Hash Perceptual Service |
| **Descripción** | Detectar fotos visualmente similares usando hash perceptual |
| **Entrada** | Hash perceptual |
| **Salida** | Lista de duplicadas detectadas |
| **Errores** | Error de comparación |
| **SLA** | < 500ms |

---

#### **UC08.14: Asociar con Equino**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO |
| **Descripción** | Asociar foto con equino específico validando relación actor-equino |
| **Entrada** | Foto, equino_id, actor |
| **Salida** | Asociación validada |
| **Errores** | Equino no encontrado, relación no válida |
| **SLA** | < 100ms |

---

#### **UC08.15: Aplicar Visibilidad por Defecto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Aplicar visibilidad por defecto según rol del actor (privada para propietario, restringida para veterinario, pública para coordinador) |
| **Entrada** | Foto, rol del actor |
| **Salida** | Visibilidad aplicada |
| **Errores** | Error de aplicación |
| **SLA** | < 50ms |

---

#### **UC08.16: Crear Audit Entry**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Crear entrada en audit trail inmutable |
| **Entrada** | Operación realizada, actor, timestamp |
| **Salida** | Audit entry creada |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 200ms |

---

#### **UC08.17: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar audit entry con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Audit entry |
| **Salida** | Audit entry sellada con ltv_archive_ref |
| **Errores** | KIZUSHI no disponible, error de sellado |
| **SLA** | < 500ms |

---

#### **UC08.18: Emitir Eventos de Dominio**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir eventos de dominio (FotoSubida, FotoEliminada, VisibilidadCambiada, etc.) |
| **Entrada** | Operación realizada |
| **Salida** | Eventos publicados en Kafka |
| **Errores** | Kafka no disponible |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC08.19: Notificar a UMA-15**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-15 |
| **Descripción** | Notificar a UMA-15 para actualizar perfil integral del equino |
| **Entrada** | Evento FotoSubida/FotoEliminada |
| **Salida** | Notificación enviada |
| **Errores** | UMA-15 no disponible |
| **SLA** | < 500ms |

---

#### **UC08.20: Notificar a UMA-16**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-16 |
| **Descripción** | Notificar a UMA-16 para aplicar políticas de visibilidad |
| **Entrada** | Evento VisibilidadCambiada |
| **Salida** | Notificación enviada |
| **Errores** | UMA-16 no disponible |
| **SLA** | < 500ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC08.21: Consentimiento de Geolocalización**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Propietario |
| **Condición de Extensión** | Si foto tiene GPS en metadata EXIF |
| **Descripción** | Solicitar consentimiento explícito del propietario para almacenar GPS |
| **Entrada** | Foto con GPS |
| **Salida** | Consentimiento otorgado o revocado |
| **Errores** | Consentimiento no otorgado |
| **SLA** | Variable (depende del usuario) |

---

#### **UC08.22: Almacenar GPS Cifrado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | S3 WORM |
| **Condición de Extensión** | Si consentimiento de geolocalización otorgado |
| **Descripción** | Almacenar coordenadas GPS cifradas con AES-256-GCM |
| **Entrada** | Coordenadas GPS |
| **Salida** | GPS cifrado almacenado |
| **Errores** | Error de cifrado, S3 no disponible |
| **SLA** | < 100ms |

---

#### **UC08.23: Etiquetado de Foto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si actor desea etiquetar foto |
| **Descripción** | Etiquetar foto con tags personalizados |
| **Entrada** | Foto, tags |
| **Salida** | Foto etiquetada |
| **Errores** | Tags inválidos |
| **SLA** | < 100ms |

---

#### **UC08.24: Ordenamiento de Fotos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si actor desea ordenar fotos |
| **Descripción** | Ordenar fotos por fecha, nombre o criterio custom |
| **Entrada** | Fotos, criterio de ordenamiento |
| **Salida** | Fotos ordenadas |
| **Errores** | Criterio inválido |
| **SLA** | < 200ms |

---

#### **UC08.25: Cambio de Visibilidad**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si actor desea cambiar visibilidad |
| **Descripción** | Cambiar visibilidad de foto (pública, privada, restringida) |
| **Entrada** | Foto, nueva visibilidad |
| **Salida** | Visibilidad actualizada |
| **Errores** | Visibilidad inválida, permisos insuficientes |
| **SLA** | < 100ms |

---

#### **UC08.26: Invalidación de Cache CDN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | CDN |
| **Condición de Extensión** | Si visibilidad cambia a privada |
| **Descripción** | Invalidar cache de CDN para foto que pasó a privada |
| **Entrada** | Foto, URLs de miniaturas |
| **Salida** | Cache invalidado |
| **Errores** | CDN no disponible |
| **SLA** | < 100ms |

---

#### **UC08.27: Versionado de Foto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si actor desea reemplazar foto manteniendo historial |
| **Descripción** | Crear versión de foto preservando versión anterior |
| **Entrada** | Foto existente, nueva foto |
| **Salida** | Foto versionada |
| **Errores** | Foto no encontrada, permisos insuficientes |
| **SLA** | < 2000ms |

---

#### **UC08.28: Eliminación Segura**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Propietario |
| **Condición de Extensión** | Si actor desea eliminar foto |
| **Descripción** | Eliminar foto de forma segura (soft delete + cuarentena 30 días) |
| **Entrada** | Foto |
| **Salida** | Foto marcada como eliminada |
| **Errores** | Foto no encontrada, permisos insuficientes |
| **SLA** | < 1000ms |

---

#### **UC08.29: Comparación Visual de Duplicadas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si se detectan fotos similares |
| **Descripción** | Mostrar comparación visual de fotos similares para decisión del actor |
| **Entrada** | Fotos similares |
| **Salida** | Comparación visual |
| **Errores** | Error de renderizado |
| **SLA** | < 500ms |

---

#### **UC08.30: Mapa de Fotos Geolocalizadas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Coordinador/Veterinario/Propietario |
| **Condición de Extensión** | Si hay fotos con GPS |
| **Descripción** | Mostrar mapa interactivo con fotos geolocalizadas |
| **Entrada** | Fotos con GPS |
| **Salida** | Mapa con fotos |
| **Errores** | Error de renderizado, GPS no disponible |
| **SLA** | < 2000ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC08 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC08 incluye UC08.1 a UC08.20 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC08.21 a UC08.30 extienden UC08 o sub-UCs |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Coord, Vet, Prop generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC08 (Principal)** | UC08.1 a UC08.20 | UC08.21, UC08.23, UC08.24, UC08.25, UC08.27, UC08.28 | — |
| **UC08.6 (Extraer Metadata)** | — | UC08.21 | — |
| **UC08.8 (Cifrar Foto)** | — | UC08.22 | — |
| **UC08.13 (Detectar Duplicadas)** | — | UC08.29 | — |
| **UC08.14 (Asociar con Equino)** | — | UC08.23, UC08.24, UC08.27 | — |
| **UC08.15 (Aplicar Visibilidad)** | — | UC08.25 | — |
| **UC08.16 (Crear Audit Entry)** | — | UC08.28 | — |
| **UC08.22 (Almacenar GPS Cifrado)** | — | UC08.30 | — |
| **UC08.25 (Cambio Visibilidad)** | — | UC08.26 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC08_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones - UMA-08

rectangle "UC08: Resena Grafica" as UC08

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC08.1: Validar Auth" as UC1
    rectangle "UC08.2: Validar Permisos" as UC2
    rectangle "UC08.3: Validar Formato" as UC3
    rectangle "UC08.4: Validar Tamano" as UC4
    rectangle "UC08.5: Calcular Checksum" as UC5
    rectangle "UC08.6: Extraer Metadata" as UC6
    rectangle "UC08.7: Sanitizar Metadata" as UC7
    rectangle "UC08.8: Cifrar Foto" as UC8
    rectangle "UC08.9: Almacenar S3" as UC9
    rectangle "UC08.10: Generar Miniaturas" as UC10
    rectangle "UC08.11: Almacenar CDN" as UC11
    rectangle "UC08.12: Calcular Hash" as UC12
    rectangle "UC08.13: Detectar Duplicadas" as UC13
    rectangle "UC08.14: Asociar Equino" as UC14
    rectangle "UC08.15: Aplicar Visibilidad" as UC15
    rectangle "UC08.16: Crear Audit" as UC16
    rectangle "UC08.17: Sellar PQC" as UC17
    rectangle "UC08.18: Emitir Eventos" as UC18
    rectangle "UC08.19: Notificar UMA-15" as UC19
    rectangle "UC08.20: Notificar UMA-16" as UC20
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC08.21: Consentimiento GPS" as UC21
    rectangle "UC08.22: Almacenar GPS" as UC22
    rectangle "UC08.23: Etiquetado" as UC23
    rectangle "UC08.24: Ordenamiento" as UC24
    rectangle "UC08.25: Cambio Visibilidad" as UC25
    rectangle "UC08.26: Invalidacion CDN" as UC26
    rectangle "UC08.27: Versionado" as UC27
    rectangle "UC08.28: Eliminacion Segura" as UC28
    rectangle "UC08.29: Comparacion Visual" as UC29
    rectangle "UC08.30: Mapa Fotos" as UC30
}

UC08 ..> UC1 : <<include>>
UC08 ..> UC2 : <<include>>
UC08 ..> UC3 : <<include>>
UC08 ..> UC4 : <<include>>
UC08 ..> UC5 : <<include>>
UC08 ..> UC6 : <<include>>
UC08 ..> UC7 : <<include>>
UC08 ..> UC8 : <<include>>
UC08 ..> UC9 : <<include>>
UC08 ..> UC10 : <<include>>
UC08 ..> UC11 : <<include>>
UC08 ..> UC12 : <<include>>
UC08 ..> UC13 : <<include>>
UC08 ..> UC14 : <<include>>
UC08 ..> UC15 : <<include>>
UC08 ..> UC16 : <<include>>
UC08 ..> UC17 : <<include>>
UC08 ..> UC18 : <<include>>
UC08 ..> UC19 : <<include>>
UC08 ..> UC20 : <<include>>

UC21 .> UC6 : <<extend>>
UC22 .> UC8 : <<extend>>
UC23 .> UC14 : <<extend>>
UC24 .> UC14 : <<extend>>
UC25 .> UC15 : <<extend>>
UC26 .> UC25 : <<extend>>
UC27 .> UC14 : <<extend>>
UC28 .> UC16 : <<extend>>
UC29 .> UC13 : <<extend>>
UC30 .> UC22 : <<extend>>

note right of Include
  **20 sub-casos obligatorios:**
  Validar + Formato + Tamano +
  Checksum + Metadata + Cifrar +
  Almacenar + Miniaturas + CDN +
  Hash + Duplicadas + Asociar +
  Visibilidad + Audit + Sellar +
  Eventos + Notificar UMA-15/16
end note

note right of Extend
  **10 sub-casos opcionales:**
  Consentimiento GPS + Almacenar GPS +
  Etiquetado + Ordenamiento +
  Cambio Visibilidad + Invalidacion CDN +
  Versionado + Eliminacion Segura +
  Comparacion Visual + Mapa Fotos
end note

note bottom of UC21
  **Consentimiento GPS:**
  Solicita consentimiento
  explicito del propietario
  GDPR Art. 25 compliant
end note

note bottom of UC28
  **Eliminacion Segura:**
  Soft delete + cuarentena
  30 dias antes de
  eliminacion definitiva
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC08 | UC08.1 | UC08.2 | UC08.3 | UC08.4 | UC08.5 | UC08.6 | UC08.7 | UC08.8 | UC08.9 | UC08.10 | UC08.11 | UC08.12 | UC08.13 | UC08.14 | UC08.15 | UC08.16 | UC08.17 | UC08.18 | UC08.19 | UC08.20 | UC08.21 | UC08.22 | UC08.23 | UC08.24 | UC08.25 | UC08.26 | UC08.27 | UC08.28 | UC08.29 | UC08.30 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — | — | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E |
| **Veterinario** | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — | — | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | — | ✅ E | ✅ E |
| **Propietario** | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — | — | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E | ✅ E |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **S3 WORM** | — | — | — | — | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | ✅ S | — | — |
| **CDN** | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — |
| **UMA-15** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-16** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Cámara/Móvil** | — | — | — | ✅ S | ✅ S | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **EXIF Parser** | — | — | — | ✅ S | — | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Hash Perceptual** | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Coordinador, Veterinario, Propietario) |
| **Actores Secundarios Internos** | 7 (KIZUSHI, SHUGO IAM, S3 WORM, CDN, UMA-15, UMA-16, HITO) |
| **Actores Secundarios Externos** | 3 (Cámara/Móvil, EXIF Parser, Hash Perceptual Service) |
| **Total de Actores** | 13 |
| **Casos de Uso Include** | 20 |
| **Casos de Uso Extend** | 10 |
| **Total de Casos de Uso** | 31 (1 principal + 20 include + 10 extend) |
| **Complejidad de Interacción** | Alta (13 actores × 31 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Subida Completa de Foto)

**Actor:** Coordinador  
**Contexto:** Subida de foto institucional de un equino

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador inicia proceso de subida | Wizard de subida abierto |
| 2 | Sistema valida autenticación con SHUGO | Token validado |
| 3 | Sistema valida permisos | Permisos OK |
| 4 | Coordinador selecciona foto desde dispositivo | Foto cargada |
| 5 | Sistema valida formato (JPEG) | Formato válido |
| 6 | Sistema valida tamaño (5MB ≤ 50MB) | Tamaño válido |
| 7 | Sistema calcula checksum SHA-256 | Checksum calculado |
| 8 | Sistema extrae metadata EXIF | Metadata extraída |
| 9 | Sistema sanitiza metadata sensible | Metadata sanitizada |
| 10 | Sistema cifra foto con AES-256-GCM | Foto cifrada |
| 11 | Sistema almacena en S3 WORM | Foto almacenada |
| 12 | Sistema genera miniaturas (3 tamaños) | Miniaturas generadas |
| 13 | Sistema almacena miniaturas en CDN | Miniaturas en CDN |
| 14 | Sistema calcula hash perceptual | Hash calculado |
| 15 | Sistema detecta duplicadas | Sin duplicadas |
| 16 | Sistema asocia foto con equino | Foto asociada |
| 17 | Sistema aplica visibilidad por defecto (pública) | Visibilidad aplicada |
| 18 | Sistema crea audit entry | Audit entry creada |
| 19 | Sistema sella con PQC + LTV | Audit sellado |
| 20 | Sistema emite eventos de dominio | Eventos emitidos |
| 21 | Sistema notifica a UMA-15 | UMA-15 notificado |
| 22 | Sistema notifica a UMA-16 | UMA-16 notificado |
| 23 | Sistema retorna HTTP 201 Created con metadata | Respuesta enviada |
| 24 | Coordinador recibe confirmación | Foto subida exitosamente |

**Resultado:** Foto subida exitosamente con trazabilidad completa.

---

### 9.2. Escenario 2: Subida con Geolocalización Consentida

**Actor:** Veterinario  
**Contexto:** Subida de foto clínica con GPS

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-9 | (Mismos que escenario 1) | — |
| 10 | Sistema detecta GPS en metadata EXIF | GPS detectado |
| 11 | Sistema solicita consentimiento explícito | Consentimiento solicitado |
| 12 | Veterinario otorga consentimiento | Consentimiento otorgado |
| 13 | Sistema cifra GPS con AES-256-GCM | GPS cifrado |
| 14 | Sistema almacena GPS cifrado en S3 | GPS almacenado |
| 15-24 | (Continúa con escenario 1 desde paso 10) | — |

**Resultado:** Foto subida con GPS cifrado y consentimiento versionado.

---

### 9.3. Escenario 3: Subida sin Geolocalización

**Actor:** Propietario  
**Contexto:** Subida de foto personal con GPS pero sin consentimiento

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-9 | (Mismos que escenario 1) | — |
| 10 | Sistema detecta GPS en metadata EXIF | GPS detectado |
| 11 | Sistema solicita consentimiento explícito | Consentimiento solicitado |
| 12 | Propietario NO otorga consentimiento | Consentimiento NO otorgado |
| 13 | Sistema elimina GPS de metadata | GPS eliminado |
| 14-24 | (Continúa con escenario 1 desde paso 10) | — |

**Resultado:** Foto subida sin GPS, consentimiento NO otorgado registrado en audit trail.

---

### 9.4. Escenario 4: Detección de Foto Duplicada

**Actor:** Coordinador  
**Contexto:** Subida de foto similar a una existente

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-13 | (Mismos que escenario 1) | — |
| 14 | Sistema calcula hash perceptual | Hash calculado |
| 15 | Sistema detecta foto similar (hash perceptual) | Duplicada detectada |
| 16 | Sistema muestra comparación visual | Comparación mostrada |
| 17 | Coordinador decide: (a) reemplazar, (b) subir como nueva, (c) cancelar | Decisión tomada |
| 18 | Sistema ejecuta decisión | Decisión ejecutada |
| 19-24 | (Continúa con escenario 1 según decisión) | — |

**Resultado:** Foto duplicada manejada según decisión del coordinador.

---

### 9.5. Escenario 5: Cambio de Visibilidad con Invalidación de CDN

**Actor:** Propietario  
**Contexto:** Cambio de foto de pública a privada

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Propietario selecciona foto pública | Foto seleccionada |
| 2 | Propietario cambia visibilidad a privada | Visibilidad solicitada |
| 3 | Sistema valida permisos | Permisos OK |
| 4 | Sistema actualiza visibilidad en BD | Visibilidad actualizada |
| 5 | Sistema emite evento VisibilidadCambiada | Evento emitido |
| 6 | Sistema invalida cache de CDN | Cache invalidado |
| 7 | Sistema notifica a UMA-16 | UMA-16 notificado |
| 8 | Sistema crea audit entry | Audit entry creada |
| 9 | Sistema sella con PQC + LTV | Audit sellado |
| 10 | Sistema retorna HTTP 200 OK | Respuesta enviada |
| 11 | Propietario recibe confirmación | Visibilidad cambiada |

**Resultado:** Foto ahora es privada, cache de CDN invalidado, UMA-16 actualizado.

---

### 9.6. Escenario 6: Versionado de Foto

**Actor:** Veterinario  
**Contexto:** Reemplazo de foto clínica manteniendo historial

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Veterinario selecciona foto existente | Foto seleccionada |
| 2 | Veterinario solicita reemplazo | Reemplazo solicitado |
| 3 | Sistema valida permisos | Permisos OK |
| 4 | Sistema crea versión anterior (snapshot) | Snapshot creado |
| 5 | Sistema mueve versión anterior a histórico | Histórico actualizado |
| 6 | Veterinario sube nueva foto | Nueva foto subida |
| 7-30 | (Mismos pasos que escenario 1 desde paso 5) | — |
| 31 | Sistema actualiza referencia de foto activa | Referencia actualizada |
| 32 | Sistema emite evento FotoVersionada | Evento emitido |
| 33 | Sistema notifica a UMA-15 | UMA-15 notificado |
| 34 | Sistema crea audit entry | Audit entry creada |
| 35 | Sistema retorna HTTP 201 Created | Respuesta enviada |

**Resultado:** Foto reemplazada, versión anterior preservada en histórico.

---

### 9.7. Escenario 7: Eliminación Segura

**Actor:** Propietario  
**Contexto:** Eliminación de foto personal

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Propietario selecciona foto | Foto seleccionada |
| 2 | Propietario solicita eliminación | Eliminación solicitada |
| 3 | Sistema valida permisos | Permisos OK |
| 4 | Sistema solicita confirmación | Confirmación solicitada |
| 5 | Propietario confirma eliminación | Confirmación otorgada |
| 6 | Sistema marca foto como eliminada (soft delete) | Foto marcada |
| 7 | Sistema elimina miniaturas de CDN | Miniaturas eliminadas |
| 8 | Sistema mueve foto cifrada a bucket de cuarentena | Foto en cuarentena |
| 9 | Sistema actualiza asociación con equino | Asociación actualizada |
| 10 | Sistema emite evento FotoEliminada | Evento emitido |
| 11 | Sistema notifica a UMA-15 | UMA-15 notificado |
| 12 | Sistema notifica a UMA-16 | UMA-16 notificado |
| 13 | Sistema crea audit entry | Audit entry creada |
| 14 | Sistema sella con PQC + LTV | Audit sellado |
| 15 | Sistema retorna HTTP 200 OK | Respuesta enviada |
| 16 | Propietario recibe confirmación | Foto eliminada |

**Resultado:** Foto marcada como eliminada, en cuarentena 30 días, audit trail completo.

---

### 9.8. Escenario 8: Fallback a S3 Directo cuando CDN no está Disponible

**Actor:** Sistema  
**Contexto:** CDN no disponible durante almacenamiento de miniaturas

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-10 | (Mismos que escenario 1) | — |
| 11 | Sistema intenta almacenar miniaturas en CDN | CDN no responde |
| 12 | Circuit breaker de CDN se abre | Fallback activado |
| 13 | Sistema almacena miniaturas en S3 directamente | Miniaturas en S3 |
| 14 | Sistema programa job de sincronización con CDN | Job programado |
| 15 | Sistema retorna HTTP 201 Created con advertencia | Respuesta enviada |
| 16 | Coordinador recibe confirmación con advertencia | Coordinador informado |
| 17 | Job de sincronización ejecutado cada hora | Sincronización en progreso |
| 18 | En segundo reintento, CDN está disponible | CDN disponible |
| 19 | Sistema sincroniza miniaturas con CDN | Miniaturas sincronizadas |
| 20 | Sistema actualiza URLs de miniaturas | URLs actualizadas |

**Resultado:** Miniaturas almacenadas en S3 temporalmente, sincronizadas con CDN cuando está disponible.

---

## 10. Casos de Uso Relacionados (EPIC 01)

### 10.1. Mapa de Casos de Uso del EPIC 01

```plantuml
@startuml EPIC01_UC_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Casos de Uso - EPIC 01 UMA

package "MVP Critico (12 UCs)" {
    rectangle "UMA-01: Registrar\nEquino Identificado" as UC01
    rectangle "UMA-02: Registrar\nEquino NN" as UC02
    rectangle "UMA-03: Regularizar\nIdentidad" as UC03
    rectangle "UMA-04: Gestionar\nIdentificadores" as UC04
    rectangle "UMA-05: Detectar\nDuplicados" as UC05
    rectangle "UMA-06: Registrar\nNacimiento" as UC06
    rectangle "UMA-07: Importacion\nMasiva Legacy" as UC07
    rectangle "UMA-08: Resena\nGrafica" as UC08
    rectangle "UMA-11: Gestionar\nGenealogia" as UC11
    rectangle "UMA-14: Buscar\nEquinos" as UC14
    rectangle "UMA-15: Consultar\nPerfil" as UC15
    rectangle "UMA-16: Visibilidad\nPrivacidad" as UC16
}

package "Fase 2 (7 UCs)" {
    rectangle "UMA-09: Nombres\nAlias" as UC09
    rectangle "UMA-10: Actualizar\nAtributos" as UC10
    rectangle "UMA-12: Multimedia\nDocumentos" as UC12
    rectangle "UMA-13: Documentos\nPropiedad" as UC13
    rectangle "UMA-17: Generar\nPasaporte Vida" as UC17
    rectangle "UMA-18: Gestionar\nTransiciones" as UC18
    rectangle "UMA-20: Gestionar\nLegal Hold" as UC20
}

UC01 --> UC08 : "Provee modelo\nde equino"
UC02 --> UC08 : "Provee modelo\nde equino NN"
UC03 --> UC08 : "Regulariza equinos"
UC04 --> UC08 : "Gestiona IDs"
UC05 --> UC08 : "Detecta duplicados\nde equinos"
UC06 --> UC08 : "Provee modelo\nde nacimiento"
UC07 --> UC08 : "Importa equinos\nlegacy"
UC08 --> UC15 : "Habilita perfil\nintegral con fotos"
UC08 --> UC16 : "Habilita control\nde visibilidad"

note right of UC08
  **Resena Grafica:**
  UC08 es el sistema de
  gestion multimedia
  del ecosistema HAYATE
  Integra con UCs anteriores
  para validar datos
  Integra con UCs posteriores
  para habilitar funcionalidades
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Predecesor | Provee modelo de equino identificado |
| **UMA-02** | Predecesor | Provee modelo de equino NN |
| **UMA-03** | Bidireccional | UC08 solicita regularización; UC03 consume eventos de fotos |
| **UMA-04** | Bidireccional | UC08 solicita gestión de IDs; UC04 consume eventos de fotos |
| **UMA-05** | Bidireccional | UC08 solicita detección de duplicadas de equinos; UC05 consume eventos |
| **UMA-06** | Predecesor | Provee modelo de nacimiento |
| **UMA-07** | Predecesor | Importa equinos legacy que pueden tener fotos |
| **UMA-08** | — | Este caso de uso |
| **UMA-09** | Consecuente | Gestión de nombres y alias post-fotos |
| **UMA-10** | Consecuente | Actualización de atributos post-fotos |
| **UMA-11** | Consecuente | Gestión de genealogía post-fotos |
| **UMA-12** | Relacionado | Multimedia y documentos (complementario) |
| **UMA-13** | Consecuente | Documentos de propiedad post-fotos |
| **UMA-14** | Consecuente | Búsqueda de equinos con fotos |
| **UMA-15** | Bidireccional | UC08 notifica fotos; UC15 consume para perfil integral |
| **UMA-16** | Bidireccional | UC08 notifica cambios visibilidad; UC16 aplica políticas |
| **UMA-17** | Consecuente | Pasaporte de Vida requiere fotos |
| **UMA-18** | Consecuente | Transiciones de estado vital post-fotos |
| **UMA-20** | Relacionado | Legal Hold puede bloquear eliminación de fotos |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Actores** | `01_Requirements_Specification.md` (sección 3) |
| **Casos de Uso Include** | `01_Requirements_Specification.md` (sección 6.1 a 6.11) |
| **Casos de Uso Extend** | `01_Requirements_Specification.md` (sección 6.3 a 6.7) |
| **Relaciones** | `03_Business_Rules_Catalog.md` (BR-UMA-226 a BR-UMA-281) |
| **Permisos** | `08_SHUGO_Authorization_Matrix.md` |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Actores** | `03_Activity_Diagram.md` (swimlanes) |
| **Casos de Uso** | `07_Sequence_Diagram.md` (interacciones) |
| **Relaciones** | `08_Final_Class_Design.md` (clases) |
| **Permisos** | `13_Test_Strategy_and_Acceptance.md` (tests de autorización) |
| **Todos** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |

### 11.3. Matriz de Trazabilidad

| Actor | UC08 | UC08.1 | UC08.2 | UC08.3 | UC08.4 | UC08.5 | UC08.6 | UC08.7 | UC08.8 | UC08.9 | UC08.10 | UC08.11 | UC08.12 | UC08.13 | UC08.14 | UC08.15 | UC08.16 | UC08.17 | UC08.18 | UC08.19 | UC08.20 | UC08.21 | UC08.22 | UC08.23 | UC08.24 | UC08.25 | UC08.26 | UC08.27 | UC08.28 | UC08.29 | UC08.30 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **RF-001** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-010** | I | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-016** | I | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-022** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-029** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-035** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | E | — | — | — | — | — | — | — | — | — |
| **RF-040** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | E | — | — |
| **RF-046** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | E | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-051** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-057** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | E | — | — | — | — | — | — | — | — | — | — | — | — |
| **RF-068** | E | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RNF-001** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **RNF-028** | I | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

---

## 12. Consideraciones de Seguridad, Privacidad y Compliance

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Propietario** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **S3 WORM** | AWS IAM + KMS | Bucket policies | AWS CloudTrail |
| **CDN** | API Key + HTTPS | CDN policies | CDN logs |
| **UMA-15** | mTLS + JWT | Internal | Internal logs |
| **UMA-16** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **Cámara/Móvil** | File upload | File validation | External logs |
| **EXIF Parser** | Internal | Internal | Internal logs |
| **Hash Perceptual** | Internal | Internal | Internal logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Coordinador** | Fotos institucionales | 🟡 Confidencial | ✅ Sí |
| **Veterinario** | Fotos clínicas | 🔴 Crítico | ✅ Sí |
| **Propietario** | Fotos personales | 🔴 Crítico | ✅ Sí |
| **KIZUSHI** | Audit trail | 🔴 Crítico | ✅ Sí |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **S3 WORM** | Fotos cifradas | 🔴 Crítico | ✅ Sí |
| **CDN** | Miniaturas | 🟢 Público (si visibilidad pública) | ✅ Sí |
| **UMA-15** | Fotos de equino | 🟡 Confidencial | ✅ Sí |
| **UMA-16** | Visibilidad | 🟡 Confidencial | ✅ Sí |
| **HITO** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **Cámara/Móvil** | Fotos + metadata | 🔴 Crítico | ✅ Sí |
| **EXIF Parser** | Metadata EXIF | 🟠 Restringido | ✅ Sí |
| **Hash Perceptual** | Hash de foto | 🟢 Público (no reversible) | ✅ Sí |

### 12.3. Compliance Regulatorio

| Regulación | Requisito | Implementación en UC08 | Verificación |
|------------|-----------|------------------------|--------------|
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
| **RFC 3126** | Long-Term Validation | LTV Archive en audit trail | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización | Unit test |

### 12.4. Controles de Seguridad Específicos

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA | UC08.1 |
| **Autorización** | RBAC + ABAC + ReBAC | UC08.2 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | UC08.8, UC08.22 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | UC08.17 |
| **Hash de integridad** | SHA-256 | UC08.5 |
| **Audit trail** | KIZUSHI WORM | UC08.16 |
| **Privacy by design** | Cifrado + audit trail + consentimiento | UC08.21, UC08.22 |
| **Rate limiting** | 50 subidas/hora por actor | UC08 |
| **Input validation** | JSON Schema + custom | UC08.3, UC08.4 |
| **Output sanitization** | Metadata sanitization | UC08.7 |
| **Secret management** | KMS + HSM | UC08.8 |
| **Mass assignment prevention** | DTOs estrictos | UC08 |
| **BOLA prevention** | RLS + tenant validation | UC08.14 |
| **Optimistic locking** | Version field | UC08.25, UC08.27 |
| **Append-only enforcement** | Triggers en BD | UC08.16 |
| **Consent tracking** | Granular + versionado | UC08.21 |
| **Circuit breakers** | Resilience4j | UC08.9, UC08.11 |
| **Fallback graceful** | S3 directo si CDN falla | UC08.11 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | UC08.3, UC08.14 |
| **Ethics compliance** | GDPR Art. 25 | UC08.21, UC08.22 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC08-001: Cifrado AES-256-GCM para Fotos en Reposo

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

### 13.2. ADR-UCD-UC08-002: Hash Perceptual para Detección de Duplicadas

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

### 13.3. ADR-UCD-UC08-003: Generación Automática de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** Las galerías de fotos necesitan cargar rápidamente múltiples imágenes.
- **Decisión**: Generar automáticamente 3 tamaños de miniaturas (small: 150px, medium: 500px, large: 1000px) al subir foto.
- **Consecuencias**:
  - ✅ Carga rápida de galerías
  - ✅ Mejor experiencia de usuario
  - ✅ Menor uso de bandwidth
  - ⚠️ Overhead de procesamiento en subida
  - ⚠️ Storage adicional para miniaturas
  - ⚠️ Sincronización entre miniaturas y foto original

### 13.4. ADR-UCD-UC08-004: Visibilidad por Defecto Privada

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

### 13.5. ADR-UCD-UC08-005: Consentimiento Explícito para Geolocalización

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener GPS en metadata EXIF, lo que revela ubicación del actor/equino.
- **Decisión**: Requerir consentimiento explícito para almacenar GPS, con opción de eliminarlo automáticamente.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Fricción adicional en flujo de subida
  - ⚠️ Requiere UI clara para consentimiento
  - ⚠️ Necesita versionado de consentimientos

### 13.6. ADR-UCD-UC08-006: CDN con Invalidación Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos deben servirse rápidamente a usuarios en todo el mundo.
- **Decisión**: Usar CDN con invalidación rápida (< 100ms) al cambiar visibilidad.
- **Consecuencias**:
  - ✅ Performance global
  - ✅ Mejor experiencia de usuario
  - ✅ Reducción de carga en S3
  - ⚠️ Costo adicional de CDN
  - ⚠️ Complejidad de invalidación
  - ⚠️ Posible cache stale si invalidación falla

### 13.7. ADR-UCD-UC08-007: Soft Delete con Cuarentena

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

### 13.8. ADR-UCD-UC08-008: Versionado de Fotos

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden querer reemplazar fotos manteniendo historial.
- **Decisión**: Implementar versionado de fotos con preservación de versiones anteriores.
- **Consecuencias**:
  - ✅ Historial completo de cambios
  - ✅ Posibilidad de restaurar versiones
  - ✅ Audit trail de cambios
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI para visualizar historial

### 13.9. ADR-UCD-UC08-009: Integración Event-Driven con UMA-15 y UMA-16

- **Estado**: ✅ Accepted
- **Contexto:** UMA-08 debe integrarse con UMA-15 (perfil integral) y UMA-16 (visibilidad) sin acoplamiento fuerte.
- **Decisión**: Usar integración event-driven vía Kafka para notificar cambios de fotos.
- **Consecuencias**:
  - ✅ Desacoplamiento entre UCs
  - ✅ Escalabilidad
  - ✅ Resiliencia (eventos pueden reintentarse)
  - ⚠️ Eventual consistency
  - ⚠️ Complejidad de manejo de eventos
  - ⚠️ Necesita DLQ para eventos fallidos

### 13.10. ADR-UCD-UC08-010: Sanitización de Metadata EXIF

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
| **RISK-UCD-UC08-001** | Fotos con contenido inapropiado | 3 | 4 | 12 | Moderación manual + detección automática | Content Moderator |
| **RISK-UCD-UC08-002** | Fuga de fotos privadas | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-UCD-UC08-003** | Fuga de GPS | 2 | 5 | 10 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-UCD-UC08-004** | S3 no disponible | 2 | 5 | 10 | Multi-region + fallback a queue local | SRE Lead |
| **RISK-UCD-UC08-005** | CDN no disponible | 3 | 4 | 12 | Multi-CDN + fallback a S3 directo | SRE Lead |
| **RISK-UCD-UC08-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-UCD-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-UCD-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-UCD-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-UCD-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-UCD-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-UCD-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-UCD-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-UCD-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-UCD-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01 a UMA-07) | UCs complementarios |
| `01_EPIC_Domain_Model.md` | Entidades compartidas |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `06_API_Contract_OpenAPI.md` | APIs expuestas |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Testing de UC |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + AES-256-GCM |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Cockburn Use Case Model** | Alistair Cockburn | https://alistair.cockburn.us/ | Modelo de casos de uso |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Use Case Diagram con 13 actores, 31 casos de uso (1 principal + 20 include + 10 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 8 escenarios, casos de uso relacionados, trazabilidad, consideraciones de seguridad/privacidad/compliance y 10 ADRs |

---

## 17. Anexos

- **Anexo A:** Diagrama UML en PlantUML (source code)
- **Anexo B:** Matriz de Actores vs. Casos de Uso (CSV)
- **Anexo C:** Glosario de Términos UML
- **Anexo D:** Referencia UML 2.5 (https://www.omg.org/spec/UML/)
- **Anexo E:** Use Case Model de Cockburn (https://alistair.cockburn.us/)
- **Anexo F:** IEEE 830 Standard (https://en.wikipedia.org/wiki/IEEE_830)
- **Anexo G:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo H:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)
- **Anexo I:** GDPR (https://gdpr.eu/)
- **Anexo J:** ISO 11784/11785 Standard
- **Anexo K:** UELN Standard (WAHO)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** Ley 25.326 - Protección de Datos Argentina
- **Anexo O:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)
- **Anexo P:** EXIF 3.0 Specification
- **Anexo Q:** Lista de Formatos de Foto Soportados
- **Anexo R:** Ejemplos de Metadata EXIF
- **Anexo S:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo T:** Configuración de CDN
- **Anexo U:** Procedimiento de Sanitización de Metadata
- **Anexo V:** Procedimiento de Versionado de Fotos
- **Anexo W:** Procedimiento de Eliminación Segura
- **Anexo X:** Procedimiento de Cambio de Visibilidad
- **Anexo Y:** Procedimiento de Consentimiento de Geolocalización
- **Anexo Z:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-08. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Data Architects, Tech Leads, Legal Counsel y auditores.</i>
</div>