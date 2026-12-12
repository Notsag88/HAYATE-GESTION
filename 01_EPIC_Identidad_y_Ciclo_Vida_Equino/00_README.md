# 00_README — EPIC 01: Identidad y Ciclo de Vida Equino (UMA)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor Principal:** UMA (馬) — Caballo  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Índice de EPIC — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Arquitectos de Dominio, QA Leads y auditores de trazabilidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Visión del EPIC](#2-visión-del-epic)
- [3. Alcance](#3-alcance)
- [4. Documentos Maestros del EPIC](#4-documentos-maestros-del-epic)
- [5. Casos de Uso](#5-casos-de-uso)
- [6. Mapa de Relaciones con Otros EPICs y Motores](#6-mapa-de-relaciones-con-otros-epics-y-motores)
- [7. Principios del EPIC](#7-principios-del-epic)
- [8. Orden de Lectura Recomendado](#8-orden-de-lectura-recomendado)
- [9. Métricas de Éxito](#9-métricas-de-éxito)
- [10. Roadmap dentro del MVP](#10-roadmap-dentro-del-mvp)
- [11. Gobernanza](#11-gobernanza)
- [12. Criterios de Calidad Cumplidos](#12-criterios-de-calidad-cumplidos)
- [13. ADRs del EPIC](#13-adrs-del-epic)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este EPIC?

El **EPIC 01: Identidad y Ciclo de Vida Equino** es el **EPIC fundacional** del ecosistema HAYATE. Implementa el motor **UMA (馬 — Caballo)**, responsable de gestionar la **identidad única, verificable y soberana** de cada equino a lo largo de todo su ciclo de vida: desde el nacimiento (o rescate) hasta el fallecimiento, pasando por rehabilitación, adopción, retiro y memoriales.

UMA es el **corazón identitario** de HAYATE: todos los demás motores (VITA, RESCUE, MATCH, MEMORIA, etc.) consultan y referencian la identidad gestionada aquí. Sin UMA, no hay equino; sin equino, no hay HAYATE.

### 1.2. Propósito del EPIC

1. **Establecer identidad única** para cada equino mediante DIDs (Decentralized Identifiers), microchip ISO 11784/11785 y UELN (Universal Equine Life Number).
2. **Gestionar el ciclo de vida completo** con transiciones de estado trazables e inmutables.
3. **Emitir Verifiable Credentials (VCs)** con firma PQC + LTV para validez legal internacional de 20+ años.
4. **Preservar genealogía y pedigree** con integración a Stud Books oficiales.
5. **Habilitar Digital Twin** del equino para simulaciones y predicciones.
6. **Garantizar privacidad y soberanía** de la identidad mediante ZKP y Publication Firewall.
7. **Proveer Pasaporte de Vida** como documento maestro consolidado del equino.

### 1.3. Problema que Resuelve

> *"Actualmente, la identidad de los equinos rescatados es fragmentada: microchips en una base de datos, papeles en otra, historiales clínicos en cuadernos, y genealogías en la memoria de los rescatistas. Esto genera duplicados, fraudes, pérdida de trazabilidad legal, y dificulta adopciones responsables. HAYATE/UMA unifica todo en una identidad digital soberana, verificable criptográficamente y con validez legal internacional."*

---

## 2. Visión del EPIC

### 2.1. Visión

> *"Cada equino, desde el momento en que entra al sistema HAYATE (por nacimiento o rescate), tiene una identidad digital única, inmutable y verificable que lo acompaña durante toda su vida y más allá. Esta identidad es soberana (controlada por el propietario legítimo), privada (protegida con ZKP cuando es necesario), interoperable (estándares W3C, ISO, FEI), y legalmente válida por 20+ años (PQC + LTV)."*

### 2.2. Objetivos Estratégicos

| Objetivo | Descripción | Métrica de Éxito |
|----------|-------------|------------------|
| **O1: Identidad Única** | Cero duplicados en el sistema | < 0.1% duplicados detectados |
| **O2: Trazabilidad Legal** | Todo cambio de estado es auditable | 100% eventos sellados con PQC |
| **O3: Interoperabilidad** | Compatible con SENASA, FEI, Stud Books | 100% estándares adoptados |
| **O4: Soberanía** | El propietario controla su identidad | 100% DIDs auto-soberanos |
| **O5: Privacidad** | Datos sensibles protegidos | 0 brechas de privacidad |
| **O6: Longevidad** | Validez legal 20+ años | 100% documentos con LTV |

---

## 3. Alcance

### 3.1. Incluye

- ✅ Gestión de identidad única (DID, microchip, UELN, nombres, alias)
- ✅ Registro de equinos identificados y no identificados (NN)
- ✅ Regularización de identidades provisionales
- ✅ Detección y resolución de duplicados (ML + reglas)
- ✅ Registro de nacimientos y crías
- ✅ Gestión de genealogía y DNA (pedigree)
- ✅ Gestión de multimedia (fotos, videos, documentos)
- ✅ Gestión de documentos de propiedad
- ✅ Versionado de atributos (audit trail)
- ✅ Búsqueda y listado de equinos
- ✅ Perfil integral consultable
- ✅ Gestión de visibilidad y privacidad (Publication Firewall)
- ✅ Generación de Pasaporte de Vida (VC consolidado)
- ✅ Transiciones de ciclo de vida (Activo → Rescate → Rehab → Adoptado → Retirado → Fallecido)
- ✅ Archivado y restauración de registros
- ✅ Retención y Legal Hold
- ✅ Importación masiva y migración desde sistemas legacy

### 3.2. No Incluye

- ❌ Historia clínica veterinaria (→ **VITA**)
- ❌ Operativos de rescate en campo (→ **RESCUE**)
- ❌ Planes de rehabilitación (→ **KAIFUKU**)
- ❌ Proceso de adopción y matching (→ **MATCH**)
- ❌ Evaluación geriátrica y retiro (→ **SHŪTEN**)
- ❌ Certificación de fallecimiento (→ **MEMORIA**)
- ❌ Gestión de instalaciones (→ **TENPO**)
- ❌ Identidad de actores humanos (→ **HITO**)
- ❌ Expedientes legales (→ **HOUSHI**)
- ❌ Sellado de eventos (→ **KIZUSHI**) — UMA los emite, KIZUSHI los sella

### 3.3. Límites del Motor UMA

**UMA es dueño de:**
- Identidad única del equino (DID, microchip, UELN)
- Atributos básicos (nombre, raza, sexo, fecha de nacimiento, capa)
- Estado vital y transiciones de ciclo de vida
- Genealogía (padre, madre, abuelos)
- Documentos de propiedad y transferencia
- Multimedia asociada al equino
- Visibilidad y privacidad del perfil
- Pasaporte de Vida (VC consolidado)
- Versionado de atributos

**UMA NO es dueño de:**
- Datos clínicos (→ VITA)
- Ubicación física actual (→ TENPO)
- Historial de rescate (→ RESCUE)
- Plan de rehabilitación (→ KAIFUKU)
- Contrato de adopción (→ MATCH)
- Certificado de defunción (→ MEMORIA)
- Eventos sellados (→ KIZUSHI)
- Identidad del propietario humano (→ HITO)

---

## 4. Documentos Maestros del EPIC

### 4.1. Lista de Documentos

| # | Documento | Propósito | Estado | Versión |
|---|-----------|-----------|--------|---------|
| 1 | [`00_README.md`](./00_README.md) | Índice y visión del EPIC | ✅ Completado | 1.0 |
| 2 | [`01_EPIC_Domain_Model.md`](./01_EPIC_Domain_Model.md) | Modelo de dominio completo (entidades, value objects, aggregates) | ⏳ Pendiente | — |
| 3 | [`02_Equine_Lifecycle_State_Model.md`](./02_Equine_Lifecycle_State_Model.md) | Máquina de estados del ciclo de vida | ⏳ Pendiente | — |
| 4 | [`03_Business_Rules_Catalog.md`](./03_Business_Rules_Catalog.md) | Catálogo de reglas de negocio (BR-UMA-XXX) | ⏳ Pendiente | — |
| 5 | [`04_Identifier_Standards.md`](./04_Identifier_Standards.md) | Estándares de identificadores (DID, microchip, UELN) | ⏳ Pendiente | — |
| 6 | [`05_Data_Dictionary.md`](./05_Data_Dictionary.md) | Diccionario de datos completo | ⏳ Pendiente | — |
| 7 | [`06_API_Contract_OpenAPI.md`](./06_API_Contract_OpenAPI.md) | Especificación OpenAPI 3.0 de APIs | ⏳ Pendiente | — |
| 8 | [`07_Domain_Events_Contract.md`](./07_Domain_Events_Contract.md) | Contrato de eventos de dominio | ⏳ Pendiente | — |
| 9 | [`08_SHUGO_Authorization_Matrix.md`](./08_SHUGO_Authorization_Matrix.md) | Matriz de autorización con SHUGO IAM | ⏳ Pendiente | — |
| 10 | [`09_NFR_and_Performance_Targets.md`](./09_NFR_and_Performance_Targets.md) | Requisitos no funcionales y targets de performance | ⏳ Pendiente | — |
| 11 | [`10_Privacy_Retention_LegalHold.md`](./10_Privacy_Retention_LegalHold.md) | Privacidad, retención y Legal Hold | ⏳ Pendiente | — |
| 12 | [`11_Import_Migration_Strategy.md`](./11_Import_Migration_Strategy.md) | Estrategia de importación y migración | ⏳ Pendiente | — |
| 13 | [`12_UX_Flows_and_Wireframes.md`](./12_UX_Flows_and_Wireframes.md) | Flujos UX y wireframes | ⏳ Pendiente | — |
| 14 | [`13_Test_Strategy_and_Acceptance.md`](./13_Test_Strategy_and_Acceptance.md) | Estrategia de testing y aceptación | ⏳ Pendiente | — |
| 15 | [`14_Traceability_Matrix.md`](./14_Traceability_Matrix.md) | Matriz de trazabilidad requisito → UC → test | ⏳ Pendiente | — |
| 16 | [`15_ADR_Register.md`](./15_ADR_Register.md) | Registro de ADRs del EPIC | ⏳ Pendiente | — |
| 17 | [`16_Risk_Register_and_Assumptions.md`](./16_Risk_Register_and_Assumptions.md) | Registro de riesgos y supuestos | ⏳ Pendiente | — |

### 4.2. Convenciones de Documentos

Todos los documentos del EPIC siguen los estándares definidos en:
- `00_Global/G_Gobierno_Documental/01_Documentation_Standards_and_Templates.md`
- `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md`
- `00_Global/G_Gobierno_Documental/07_Documentation_Definition_of_Done.md`

---

## 5. Casos de Uso

### 5.1. Tabla Maestra de UCs

| UC ID | Nombre | Prioridad | Fase MVP | Estado | Documentos |
|-------|--------|-----------|----------|--------|------------|
| **UMA-01** | Registrar equino identificado (con microchip/UELN) | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-02** | Registrar equino no identificado (NN) | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-03** | Regularizar identidad provisional (NN → identificado) | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-04** | Vincular, validar y gestionar identificadores | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-05** | Detectar y resolver duplicados | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-06** | Registrar nacimiento/cria | 🟡 Alta | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-07** | Importación masiva y migración desde legacy | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-08** | Gestionar reseña gráfica (señas particulares) | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-09** | Gestionar nombres y alias | 🟢 Media | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-10** | Actualizar atributos con versionado | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-11** | Gestionar genealogía y DNA | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-12** | Gestionar multimedia y documentos | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-13** | Gestionar documentos de propiedad | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-14** | Buscar y listar equinos | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-15** | Consultar perfil integral | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-16** | Gestionar visibilidad y privacidad | 🟡 Alta | 🟡 Fase 2 | ⏳ Pendiente | 14 docs |
| **UMA-17** | Generar Pasaporte de Vida (VC consolidado) | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-18** | Gestionar transiciones de ciclo de vida | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |
| **UMA-19** | Archivar y restaurar registro | 🟢 Media | 🟢 Fase 3 | ⏳ Pendiente | 14 docs |
| **UMA-20** | Gestionar retención y Legal Hold | 🔴 Crítica | ✅ Sí | ⏳ Pendiente | 14 docs |

### 5.2. Distribución por Prioridad

```plantuml
@startuml UC_Distribution
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title Distribución de UCs por Prioridad — EPIC 01 UMA (疾風)

rectangle "Total: 20 UCs" as Total #F4F6F9 {
  rectangle "Critica (MVP): 12 UCs (60%)" as P1 #FADBD8
  rectangle "Alta (Fase 2): 6 UCs (30%)" as P2 #FCF3CF
  rectangle "Media (Fase 3): 2 UCs (10%)" as P3 #D4EFDF
}

P1 -[hidden]down-> P2
P2 -[hidden]down-> P3

@enduml
```

| Prioridad | Cantidad | % del EPIC | UCs |
|-----------|----------|-----------|-----|
| **🔴 Crítica (MVP)** | 12 | 60% | 01, 02, 03, 04, 05, 06, 11, 14, 15, 17, 18, 20 |
| **🟡 Alta (Fase 2)** | 6 | 30% | 07, 08, 09, 10, 12, 13, 16 |
| **🟢 Media (Fase 3)** | 2 | 10% | 19 |
| **TOTAL** | **20** | **100%** | — |

### 5.3. Estructura de Documentos por UC

Cada caso de uso tiene **14 documentos** siguiendo el estándar de `00_Global/G_Gobierno_Documental/01_Documentation_Standards_and_Templates.md`:

| # | Documento | Propósito |
|---|-----------|-----------|
| 01 | `Requirements_Specification.md` | Especificación de requisitos funcionales y no funcionales |
| 02 | `Use_Case_Diagram.md` | Diagrama UML de caso de uso |
| 03 | `Activity_Diagram.md` | Diagrama de actividad (flujo) |
| 04 | `Initial_Domain_Model.md` | Modelo de dominio inicial |
| 05 | `State_Machine_Diagram.md` | Diagrama de máquina de estados |
| 06 | `Robustness_Diagram.md` | Diagrama de robustez (boundary-control-entity) |
| 07 | `Sequence_Diagram.md` | Diagrama de secuencia |
| 08 | `Final_Class_Design.md` | Diseño final de clases |
| 09 | `Modern_Artifacts.md` | Artefactos modernos (C4, event storming, etc.) |
| 10 | `UC_Specific_Data_Model.md` | Modelo de datos específico del UC |
| 11 | `UC_Specific_Security_Threats.md` | Amenazas de seguridad específicas |
| 12 | `UC_Specific_Performance_Benchmarks.md` | Benchmarks de performance específicos |
| 13 | `EPIC_Context_and_Cross_References.md` | Contexto del EPIC y referencias cruzadas |
| 14 | `Acceptance_Criteria_BDD.md` | Criterios de aceptación en formato BDD (Gherkin) |

---

## 6. Mapa de Relaciones con Otros EPICs y Motores

### 6.1. Diagrama de Relaciones

```plantuml
@startuml UMA_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del EPIC 01 UMA — HAYATE (疾風)

package "🐎 EPIC 01: UMA (Identidad Equina)" as UMA {
    rectangle "UMA Engine" as UMA_Engine
}

package "🏥 EPIC 07: VITA (Veterinaria)" as VITA {
    rectangle "VITA Engine" as VITA_Engine
}

package "🚨 EPIC 03: RESCUE (Rescate)" as RESCUE {
    rectangle "RESCUE Engine" as RESCUE_Engine
}

package "💊 EPIC 04: KAIFUKU (Rehabilitación)" as KAIFUKU {
    rectangle "KAIFUKU Engine" as KAIFUKU_Engine
}

package "🏠 EPIC 06: MATCH (Adopción)" as MATCH {
    rectangle "MATCH Engine" as MATCH_Engine
}

package "🌅 EPIC 05: SHŪTEN (Retiro)" as SHUTEN {
    rectangle "SHŪTEN Engine" as SHUTEN_Engine
}

package "🕊️ EPIC 08: MEMORIA (Fallecimiento)" as MEMORIA {
    rectangle "MEMORIA Engine" as MEMORIA_Engine
}

package "📜 EPIC 12: KIZUSHI (Trazabilidad)" as KIZUSHI {
    rectangle "KIZUSHI Engine" as KIZUSHI_Engine
}

package "👤 EPIC 10: HITO (Actores)" as HITO {
    rectangle "HITO Engine" as HITO_Engine
}

package "🔗 EPIC 14: TSUNAGU (Integraciones)" as TSUNAGU {
    rectangle "TSUNAGU Engine" as TSUNAGU_Engine
}

' Relaciones
UMA_Engine --> VITA_Engine : "Proporciona identidad\npara historia clínica"
UMA_Engine --> RESCUE_Engine : "Crea identidad NN\npara equinos rescatados"
UMA_Engine --> KAIFUKU_Engine : "Identidad para\nplan de rehabilitación"
UMA_Engine --> MATCH_Engine : "Identidad + VC aptitud\npara adopción"
UMA_Engine --> SHUTEN_Engine : "Historial de vida\npara evaluación geriátrica"
UMA_Engine --> MEMORIA_Engine : "Cambia estado a\n'Fallecido' + VC defunción"
UMA_Engine --> KIZUSHI_Engine : "Emite eventos para\nsellado PQC + LTV"
UMA_Engine --> HITO_Engine : "Consulta identidad\ndel propietario"
UMA_Engine --> TSUNAGU_Engine : "Integra con SENASA,\nFEI, Stud Books"

VITA_Engine --> UMA_Engine : "Actualiza atributos\nde salud"
RESCUE_Engine --> UMA_Engine : "Regulariza identidad\nNN → identificada"
MATCH_Engine --> UMA_Engine : "Actualiza propietario\npost-adopción"
MEMORIA_Engine --> UMA_Engine : "Certifica fallecimiento"
KIZUSHI_Engine --> UMA_Engine : "Confirma sellado\nde eventos"

note right of UMA_Engine
  **Motor Central:**
  Todos los motores
  consultan o actualizan
  la identidad gestionada
  por UMA
end note

@enduml
```

### 6.2. Matriz de Dependencias

| EPIC/Motor | Tipo de Relación | Dirección | Datos Compartidos | Eventos |
|------------|------------------|-----------|-------------------|---------|
| **VITA** | Consulta identidad | UMA → VITA | DID, microchip, estado vital | `EquinoIdentificado` |
| **RESCUE** | Crea identidad NN | RESCUE → UMA | Datos mínimos de NN | `EquinoNNCreado` |
| **KAIFUKU** | Consulta para plan | UMA → KAIFUKU | Edad, raza, historial | — |
| **MATCH** | Consulta aptitud | UMA → MATCH | Estado vital, VC aptitud | `EstadoVitalCambiado` |
| **SHŪTEN** | Consulta historial | UMA → SHŪTEN | Ciclo de vida completo | — |
| **MEMORIA** | Actualiza estado | MEMORIA → UMA | Estado → "Fallecido" | `FallecimientoRegistrado` |
| **KIZUSHI** | Sella eventos | UMA → KIZUSHI | Todos los eventos | `EquinoRegistrado`, etc. |
| **HITO** | Consulta propietario | UMA → HITO | DID del propietario | — |
| **TSUNAGU** | Integra externos | UMA ↔ TSUNAGU | Microchip, UELN | `IdentidadValidadaExterna` |

---

## 7. Principios del EPIC

### 7.1. Los 10 Principios de UMA

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **UMA1** | **Identidad Soberana** | El equino (a través de su propietario) controla su identidad | DIDs, VCs, consentimiento granular |
| **UMA2** | **Unicidad Garantizada** | Un equino = una identidad, sin duplicados | ML deduplication, reglas de negocio estrictas |
| **UMA3** | **Trazabilidad Inmutable** | Todo cambio queda registrado para siempre | Event sourcing, hash chain, PQC + LTV |
| **UMA4** | **Interoperabilidad Global** | Compatible con estándares internacionales | W3C DID/VC, ISO 11784/11785, UELN, FEI |
| **UMA5** | **Privacidad por Diseño** | Datos sensibles protegidos criptográficamente | ZKP, Publication Firewall, TEE |
| **UMA6** | **Longevidad Legal** | Validez de documentos por 20+ años | PQC (ML-DSA) + LTV (RFC 3126) |
| **UMA7** | **Ciclo de Vida Completo** | Desde nacimiento hasta fallecimiento y más allá | Máquina de estados con 7+ estados |
| **UMA8** | **Digital Twin Nativo** | Representación digital rica del equino | Modelo de dominio extensible, multimedia |
| **UMA9** | **Offline-First** | Operación sin conectividad cuando sea necesario | KIDŌ integration, CRDTs para sync |
| **UMA10** | **Ética en Identidad** | Respeto por la identidad del equino y su historia | Consentimiento, derecho al olvido controlado |

### 7.2. Comparación: Gestión de Identidad Tradicional vs. HAYATE/UMA

| Aspecto | Tradicional | HAYATE/UMA |
|---------|-------------|------------|
| **Identificador** | Microchip o papel | DID + microchip + UELN (multi-identifier) |
| **Almacenamiento** | Base de datos centralizada | Distributed + WORM + LTV |
| **Verificación** | Manual o API simple | ZKP + PQC signatures |
| **Trazabilidad** | Logs básicos | Event sourcing con hash chain |
| **Validez legal** | 5-10 años | 20+ años (PQC + LTV) |
| **Interoperabilidad** | Nacional | Global (W3C, ISO, FEI) |
| **Privacidad** | Acceso libre o denegado | Granular con ZKP |
| **Duplicados** | Comunes y difíciles de detectar | ML detection + resolución automática |
| **Ciclo de vida** | Fragmentado en sistemas | Unificado en una identidad |
| **Documentos** | Papel o PDF | Verifiable Credentials |

---

## 8. Orden de Lectura Recomendado

### 8.1. Para Product Owners y Stakeholders de Negocio

1. **`00_README.md`** (este documento, 20 min) — Visión y alcance del EPIC
2. **`01_EPIC_Domain_Model.md`** (Secciones 1-3, 30 min) — Entidades principales
3. **`02_Equine_Lifecycle_State_Model.md`** (30 min) — Ciclo de vida completo
4. **`12_UX_Flows_and_Wireframes.md`** (45 min) — Experiencia de usuario

### 8.2. Para Arquitectos de Dominio y Desarrolladores Senior

1. **`01_EPIC_Domain_Model.md`** (completo, 60 min) — Modelo de dominio detallado
2. **`04_Identifier_Standards.md`** (45 min) — Estándares de identificadores
3. **`03_Business_Rules_Catalog.md`** (45 min) — Reglas de negocio
4. **`06_API_Contract_OpenAPI.md`** (45 min) — Contratos de API
5. **`07_Domain_Events_Contract.md`** (30 min) — Eventos de dominio
6. **`05_Data_Dictionary.md`** (30 min) — Diccionario de datos

### 8.3. Para QA Leads y Auditores

1. **`14_Traceability_Matrix.md`** (45 min) — Trazabilidad completa
2. **`13_Test_Strategy_and_Acceptance.md`** (45 min) — Estrategia de testing
3. **`03_Business_Rules_Catalog.md`** (30 min) — Reglas a validar
4. **`16_Risk_Register_and_Assumptions.md`** (30 min) — Riesgos a cubrir

### 8.4. Para CISOs y DPOs

1. **`10_Privacy_Retention_LegalHold.md`** (45 min) — Privacidad y retención
2. **`11_UC_Specific_Security_Threats.md`** (por UC crítico, 30 min c/u) — Amenazas
3. **`08_SHUGO_Authorization_Matrix.md`** (30 min) — Autorización
4. **`04_Identifier_Standards.md`** (Secciones de DID y ZKP, 30 min)

### 8.5. Para cada Caso de Uso (desarrollo)

Orden recomendado para implementar un UC específico:

1. `01_Requirements_Specification.md` — Qué hay que hacer
2. `14_Acceptance_Criteria_BDD.md` — Criterios de aceptación
3. `02_Use_Case_Diagram.md` — Actores y relaciones
4. `03_Activity_Diagram.md` — Flujo de actividad
5. `05_State_Machine_Diagram.md` — Estados involucrados
6. `06_Robustness_Diagram.md` — Boundary/Control/Entity
7. `07_Sequence_Diagram.md` — Interacciones
8. `04_Initial_Domain_Model.md` → `08_Final_Class_Design.md` — Evolución del diseño
9. `10_UC_Specific_Data_Model.md` — Modelo de datos específico
10. `11_UC_Specific_Security_Threats.md` — Amenazas específicas
11. `12_UC_Specific_Performance_Benchmarks.md` — Benchmarks
12. `13_EPIC_Context_and_Cross_References.md` — Contexto
13. `09_Modern_Artifacts.md` — Artefactos modernos (C4, etc.)

---

## 9. Métricas de Éxito

### 9.1. Métricas de Producto

| Métrica | Target MVP | Target Año 3 | Target Año 5 | Medición |
|---------|-----------|--------------|--------------|----------|
| **Equinos registrados** | 2,000 | 50,000 | 500,000 | UMA metrics |
| **Duplicados detectados** | < 1% | < 0.5% | < 0.1% | Deduplication service |
| **Identidades NN regularizadas** | > 80% en 90 días | > 90% en 60 días | > 95% en 30 días | UMA metrics |
| **VCs emitidos** | 2,000 | 50,000 | 500,000 | UMA metrics |
| **Pasaportes de Vida generados** | 500 | 20,000 | 200,000 | UMA metrics |
| **Transiciones de estado** | 5,000 | 200,000 | 2,000,000 | KIZUSHI events |

### 9.2. Métricas Técnicas

| Métrica | Target | Medición |
|---------|--------|----------|
| **Latencia p95 (registro)** | < 200ms | APM |
| **Latencia p95 (consulta)** | < 100ms | APM |
| **Latencia p95 (búsqueda)** | < 300ms | APM |
| **Disponibilidad** | 99.99% | Uptime monitoring |
| **Detección de duplicados** | < 5 min desde registro | ML pipeline |
| **Emisión de VC** | < 2s | UMA metrics |
| **Generación de Pasaporte** | < 10s | UMA metrics |
| **Eventos sellados en KIZUSHI** | < 1s | KIZUSHI metrics |
| **Cobertura de tests** | > 90% (dominio), > 85% (total) | CI/CD |

### 9.3. Métricas de Negocio

| Métrica | Target MVP | Target Año 3 | Target Año 5 |
|---------|-----------|--------------|--------------|
| **Santuarios usando UMA** | 10 | 500 | 2,000 |
| **Estudios veterinarios integrados** | 5 | 200 | 1,000 |
| **Stud Books conectados** | 2 | 10 | 25 |
| **Federaciones (FEI) integradas** | 0 | 3 | 10 |
| **Certificados emitidos con validez legal** | 2,000 | 50,000 | 500,000 |

---

## 10. Roadmap dentro del MVP

### 10.1. Fases de Implementación del EPIC 01

```plantuml
@startuml UMA_Roadmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Roadmap del EPIC 01 UMA — HAYATE (疾風)

rectangle "🏗️ Sprint 1-2: Fundación de Identidad" as S1 {
    rectangle "UMA-01: Registrar equino identificado" as UC01
    rectangle "UMA-02: Registrar equino NN" as UC02
    rectangle "UMA-04: Gestionar identificadores" as UC04
    rectangle "UMA-14: Buscar/listar equinos" as UC14
}

rectangle "🔍 Sprint 3-4: Calidad de Datos" as S2 {
    rectangle "UMA-05: Detectar duplicados" as UC05
    rectangle "UMA-03: Regularizar NN" as UC03
    rectangle "UMA-06: Registrar nacimiento" as UC06
    rectangle "UMA-15: Consultar perfil integral" as UC15
}

rectangle "🧬 Sprint 5-6: Genealogía y VC" as S3 {
    rectangle "UMA-11: Gestionar genealogía/DNA" as UC11
    rectangle "UMA-17: Generar Pasaporte de Vida" as UC17
    rectangle "UMA-18: Transiciones de ciclo de vida" as UC18
    rectangle "UMA-20: Retención y Legal Hold" as UC20
}

rectangle "✨ Sprint 7-8: Polish y MVP" as S4 {
    rectangle "UMA-07 a UMA-13, 16, 19 (Fase 2/3)" as Others
    rectangle "Performance optimization" as Perf
    rectangle "Security audit" as Sec
    rectangle "UAT con santuarios beta" as UAT
}

S1 --> S2 : "Identidad básica lista"
S2 --> S3 : "Calidad de datos validada"
S3 --> S4 : "VCs y genealogía operativos"

note right of S1
  **Entregable:**
  Registro básico de
  equinos identificados
  y NN
end note

note right of S2
  **Entregable:**
  Detección de duplicados
  y regularización
end note

note right of S3
  **Entregable:**
  Genealogía, Pasaporte
  de Vida, transiciones
end note

note right of S4
  **Entregable:**
  MVP completo con
  12 UCs críticos
end note

@enduml
```

### 10.2. Cronograma Detallado

| Sprint | Duración | UCs Objetivo | Entregable Clave |
|--------|----------|--------------|------------------|
| **Sprint 1-2** | Semanas 1-4 | UMA-01, 02, 04, 14 | Registro básico + búsqueda |
| **Sprint 3-4** | Semanas 5-8 | UMA-03, 05, 06, 15 | Detección de duplicados + perfil |
| **Sprint 5-6** | Semanas 9-12 | UMA-11, 17, 18, 20 | Genealogía + Pasaporte de Vida |
| **Sprint 7-8** | Semanas 13-16 | UMA-07 a 13, 16, 19 | UCs Fase 2/3 + polish |
| **Sprint 9** | Semanas 17-18 | UAT + hardening | MVP ready para 10 santuarios beta |

---

## 11. Gobernanza

### 11.1. Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Product Owner (UMA)** | Definir prioridades, aceptar UCs, validar con usuarios | Por sprint |
| **Motor Owner (UMA)** | Arquitectura técnica, decisiones de diseño, code review | Continuo |
| **Domain Expert (Equino)** | Validar reglas de negocio, genealogía, estándares FEI | Por UC crítico |
| **Security Engineer** | Revisar amenazas, validar PQC/ZKP | Por UC + trimestral |
| **QA Lead** | Validar cobertura de tests, ejecutar UAT | Por sprint |
| **DPO** | Validar privacidad, consentimiento, retención | Por UC con PII |
| **Chief Architect** | Aprobar decisiones arquitectónicas (ADRs) | Por ADR |

### 11.2. Ceremonies Específicas del EPIC

| Ceremony | Frecuencia | Participantes | Objetivo |
|----------|-----------|---------------|----------|
| **EPIC Planning** | Inicio de EPIC | PO, Motor Owner, Arquitectos | Alinear visión y alcance |
| **UC Grooming** | Por UC | PO, Motor Owner, QA | Refinar requisitos |
| **Architecture Review** | Por ADR | Motor Owner, Chief Architect | Aprobar decisiones técnicas |
| **Security Review** | Por UC crítico | Security Engineer, CISO | Validar amenazas |
| **Privacy Review** | Por UC con PII | DPO, Motor Owner | Validar privacidad |
| **Sprint Review** | Cada 2 semanas | Equipo + stakeholders | Demostrar progreso |
| **EPIC Retrospective** | Fin de EPIC | Equipo completo | Aprender y mejorar |

### 11.3. Criterios de Aceptación del EPIC

El EPIC 01 se considera **completado** cuando:

1. ✅ **12 UCs críticos del MVP** implementados y aceptados por PO
2. ✅ **Cobertura de tests** > 90% en dominio, > 85% en total
3. ✅ **0 bugs críticos** en producción
4. ✅ **Performance targets** cumplidos (latencia, disponibilidad)
5. ✅ **Security audit** aprobado sin findings críticos
6. ✅ **Privacy audit** aprobado por DPO
7. ✅ **Documentación completa** (17 documentos maestros + 14 docs por UC)
8. ✅ **UAT con 10 santuarios beta** completado con NPS > 40
9. ✅ **Integración con KIZUSHI** validada (eventos sellados con PQC)
10. ✅ **Integración con SHUGO IAM** validada (autorización ReBAC)

---

## 12. Criterios de Calidad Cumplidos

### 12.1. Calidad de Documentación

| Criterio | Target | Actual | Estado |
|----------|--------|--------|--------|
| **Documentos maestros** | 17 | 1/17 | 🔄 6% |
| **Documentos por UC** | 14 × 20 = 280 | 0/280 | ⏳ 0% |
| **Total documentos EPIC** | 297 | 1/297 | 🔄 <1% |
| **Cross-references validados** | 100% | — | ⏳ Pendiente |
| **Diagramas PlantUML** | 3+ por UC | — | ⏳ Pendiente |
| **ADRs documentados** | 7+ | — | ⏳ Pendiente |

### 12.2. Calidad Técnica (Targets)

| Criterio | Target MVP | Medición |
|----------|-----------|----------|
| **Code coverage (dominio)** | > 90% | CI/CD |
| **Code coverage (total)** | > 85% | CI/CD |
| **Mutation score** | > 80% | Stryker |
| **Performance p95** | < 200ms | APM |
| **Disponibilidad** | 99.99% | Uptime monitoring |
| **Security vulnerabilities** | 0 críticas, 0 altas | SAST/DAST |
| **Accessibility (WCAG)** | 2.1 AA | axe-core |

---

## 13. ADRs del EPIC

### 13.1. Lista de ADRs Planificados

Los siguientes ADRs serán documentados en `15_ADR_Register.md` durante el desarrollo del EPIC:

| ADR ID | Título | Estado | Prioridad |
|--------|--------|--------|-----------|
| **ADR-UMA-001** | DID como identificador primario (sobre UUID tradicional) | ⏳ Pendiente | 🔴 |
| **ADR-UMA-002** | Multi-identifier strategy (DID + microchip + UELN) | ⏳ Pendiente | 🔴 |
| **ADR-UMA-003** | Event sourcing para trazabilidad de identidad | ⏳ Pendiente | 🔴 |
| **ADR-UMA-004** | ML para detección de duplicados (sobre reglas determinísticas) | ⏳ Pendiente | 🟡 |
| **ADR-UMA-005** | Verifiable Credentials para Pasaporte de Vida | ⏳ Pendiente | 🔴 |
| **ADR-UMA-006** | Digital Twin como agregado rico (sobre entidad plana) | ⏳ Pendiente | 🟡 |
| **ADR-UMA-007** | Publication Firewall para perfiles públicos | ⏳ Pendiente | 🔴 |

### 13.2. ADRs Heredados de 00_Global

Los siguientes ADRs de `00_Global` aplican directamente al EPIC 01:

| ADR | Documento Origen | Aplicación en UMA |
|-----|------------------|-------------------|
| **ADR-DOC-001** | Documentation Standards | Formato de documentos del EPIC |
| **ADR-NAME-001** | Naming Conventions | Nombres de entidades, APIs, eventos |
| **ADR-NAME-002** | Naming Conventions | UUIDs v4 para IDs internos |
| **ADR-NAME-003** | Naming Conventions | DIDs para identidad descentralizada |
| **ADR-CRYPTO-001** | Cryptographic Standards | Firmas híbridas Ed25519 + ML-DSA |
| **ADR-CRYPTO-002** | Cryptographic Standards | zk-STARKs para ZKP |
| **ADR-CRYPTO-003** | Cryptographic Standards | LTV con RFC 3126 |
| **ADR-PRIV-001** | Privacy Framework | Consentimiento granular con ZKP |
| **ADR-PRIV-002** | Privacy Framework | Crypto-shredding para derecho al olvido |

---

## 14. Referencias Cruzadas

### 14.1. Documentos de 00_Global Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **UMA Engine Architecture** | `00_Global/B_Arquitectura/UMA_Engine_Architecture.md` | Arquitectura detallada del motor |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Registro de los 20 UCs |
| **05_Cross_EPIC_Dependency_Map** | `00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md` | Dependencias con otros EPICs |
| **09_Cryptographic_Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | PQC, ZKP, LTV |
| **10_AI_Ethics_Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Ética en ML de duplicados |
| **11_Privacy_Framework** | `00_Global/G_Gobierno_Documental/11_Privacy_Retention_and_Consent_Framework.md` | Privacidad y consentimiento |
| **02_Naming_Conventions** | `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| **01_Documentation_Standards** | `00_Global/G_Gobierno_Documental/01_Documentation_Standards_and_Templates.md` | Estándares de documentación |

### 14.2. Motores Relacionados

| Motor | Relación con UMA | Tipo de Integración |
|-------|------------------|---------------------|
| **VITA** | Consulta identidad para historia clínica | API REST (GET /equinos/{id}) |
| **RESCUE** | Crea identidad NN para equinos rescatados | API REST (POST /equinos/nn) |
| **KAIFUKU** | Consulta identidad para plan de rehabilitación | API REST (GET /equinos/{id}) |
| **MATCH** | Consulta identidad + VC aptitud para adopción | API REST + Events |
| **SHŪTEN** | Consulta historial de vida para evaluación geriátrica | API REST (GET /equinos/{id}/historial) |
| **MEMORIA** | Actualiza estado a "Fallecido" + emite VC defunción | API REST (PATCH /equinos/{id}/estado) |
| **KIZUSHI** | Recibe eventos de UMA para sellado | Events (EquinoRegistrado, etc.) |
| **HITO** | Consulta identidad del propietario | API REST (GET /actores/{id}) |
| **TSUNAGU** | Integra con SENASA, FEI, Stud Books | APIs externas |
| **KIDŌ** | Operación offline de registro de equinos | Sync diferido con CRDTs |

### 14.3. Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identificadores descentralizados |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **FEI Database** | FEI | https://inside.fei.org/ | Registro de competiciones |
| **Stud Book Standards** | Varios | — | Genealogía y pedigree |
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Firmas post-cuánticas |
| **RFC 3126 (LTV)** | IETF | https://tools.ietf.org/html/rfc3126 | Validación a largo plazo |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |

### 14.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso en UMA |
|-----------|-------------|-----------|
| **DID Methods** | did:web, did:key, did:ion | Generación y resolución de DIDs |
| **VC Libraries** | @sphereon/ssi, Veramo | Emisión y verificación de VCs |
| **ZKP Frameworks** | Circom, SnarkJS, StarkWare | Proofs de identidad sin revelar datos |
| **ML Deduplication** | scikit-learn, TensorFlow | Detección de duplicados |
| **Graph DB** | Neo4j, Amazon Neptune | Genealogía y pedigree |
| **Document Storage** | S3 + WORM | Multimedia y documentos |
| **OCR** | Tesseract, Google Vision | Extracción de datos de documentos |
| **Image Analysis** | OpenCV, TensorFlow | Reseña gráfica, identificación visual |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del README del EPIC 01 UMA con visión, alcance, 20 UCs, 17 documentos maestros, mapa de relaciones, principios, métricas, roadmap, gobernanza y 7 ADRs planificados |

---

## 📎 Anexos

- **Anexo A:** Glosario específico del EPIC (`00_Global/A_Fundacionales/Glossary.md` — Sección Equinos)
- **Anexo B:** Arquitectura del motor UMA (`00_Global/B_Arquitectura/UMA_Engine_Architecture.md`)
- **Anexo C:** Registro de UCs del EPIC (`00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` — Sección UMA)
- **Anexo D:** Mapa de dependencias (`00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA ética (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Framework de privacidad (`00_Global/G_Gobierno_Documental/11_Privacy_Retention_and_Consent_Framework.md`)
- **Anexo W3C:** DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo VC:** Verifiable Credentials Data Model (`https://www.w3.org/TR/vc-data-model-2.0/`)
- **Anexo ISO:** ISO 11784/11785 Animal Identification (`https://www.iso.org/`)
- **Anexo UELN:** Universal Equine Life Number (`https://www.waho.org/`)
- **Anexo NIST:** Post-Quantum Cryptography Standards (`https://csrc.nist.gov/pqc`)

---

<div align="center">

# 馬 UMA

### "Caballo" — El corazón identitario de HAYATE

---

**20 casos de uso · 17 documentos maestros · ~300 documentos totales · 12 UCs en MVP · 6 fases de sprint**

---

*Documento índice del EPIC 01 — Identidad y Ciclo de Vida Equino*

*Nivel: Premium Enterprise*

*Última actualización: 2026-12-10*

*🐎 馬疾風*

</div>