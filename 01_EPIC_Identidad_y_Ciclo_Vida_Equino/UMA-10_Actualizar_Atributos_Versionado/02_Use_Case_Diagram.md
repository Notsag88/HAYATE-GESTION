# 02_Use_Case_Diagram — Diagrama de Casos de Uso del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Casos de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** UML 2.5 Use Case Diagrams, PlantUML 1.2026.7, Mermaid 11.x, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Casos de Uso Principal](#4-diagrama-de-casos-de-uso-principal)
- [5. Especificación Detallada de Casos de Uso](#5-especificación-detallada-de-casos-de-uso)
- [6. Relaciones entre Casos de Uso](#6-relaciones-entre-casos-de-uso)
- [7. Matriz de Actores vs. Casos de Uso](#7-matriz-de-actores-vs-casos-de-uso)
- [8. Reglas de Negocio Aplicadas](#8-reglas-de-negocio-aplicadas)
- [9. Consideraciones de Seguridad y Compliance](#9-consideraciones-de-seguridad-y-compliance)
- [10. Trazabilidad](#10-trazabilidad)
- [11. ADRs del Diagrama](#11-adrs-del-diagrama)
- [12. Riesgos Específicos](#12-riesgos-específicos)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)
- [15. Anexos](#15-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento define el **Diagrama de Casos de Uso** y sus especificaciones detalladas para el caso de uso **UMA-10: Actualizar Atributos con Versionado**. A diferencia de los UCs anteriores (UMA-01/02 de creación de identidad, UMA-03 de regularización, UMA-04 de gestión CRUD de identificadores, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), este UC se centra en la **evolución temporal controlada de los atributos del equino** a lo largo de toda su vida, con preservación completa del historial, trazabilidad clínica y cumplimiento regulatorio.

Este proceso es crítico para el ciclo de vida equino porque:

1. **Los atributos clínicos y operativos cambian constantemente**: peso, altura, condición corporal, estado reproductivo, rendimiento deportivo, tratamientos médicos, ubicación, etc.
2. **El historial es información clínica valiosa**: permite detectar tendencias, evaluar tratamientos y tomar decisiones informadas.
3. **La trazabilidad es un requisito legal**: SENASA, Ley 14.346 y los Stud Books requieren registro completo de cambios.
4. **La integridad del historial es no negociable**: ningún cambio puede perderse ni alterarse sin dejar rastro.
5. **Los atributos tienen semántica compleja**: unidades de medida (UCUM), rangos válidos por raza/edad, coherencia temporal entre atributos.

### 1.2. Propósito

1. **Visualizar las interacciones** entre los actores humanos y el sistema HAYATE.
2. **Definir claramente los límites** del sistema y las dependencias de sistemas externos (UMA-15, UMA-17, SENASA, HL7 FHIR, KIZUSHI).
3. **Documentar los flujos principales, alternativos y de excepción** para cada caso de uso con granularidad paso a paso.
4. **Establecer la base** para el diseño de dominio, modelos de datos y casos de prueba BDD.
5. **Garantizar la trazabilidad** desde requisitos de negocio hasta implementación técnica.
6. **Modelar la complejidad temporal** inherente al versionado de atributos (snapshot + delta, consultas "as of date").
7. **Documentar compliance** con HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.3. Alcance

Este documento cubre:
- ✅ Creación, lectura, actualización y versionado de atributos del equino.
- ✅ Validación automática de rangos, unidades y coherencia temporal.
- ✅ Registro histórico inmutable de versiones con firmas PQC + LTV.
- ✅ Consultas temporales ("as of date") y comparaciones entre versiones.
- ✅ Restauración controlada de versiones anteriores.
- ✅ Integración con UMA-15 (perfil integral) y UMA-17 (pasaporte de vida).
- ✅ Alertas de tendencia y detección de anomalías.
- ✅ Exportación de historial clínico en formatos estándar (PDF, JSON, HL7 FHIR).

### 1.4. No Alcance

- ❌ Creación inicial de atributos (→ **UMA-01 / UMA-02**).
- ❌ Gestión de identificadores (→ **UMA-04**).
- ❌ Registro de nacimiento (→ **UMA-06**).
- ❌ Gestión multimedia (→ **UMA-08**).
- ❌ Gestión de nombres (→ **UMA-09**).
- ❌ Transiciones de estado vital (→ **UMA-18**).

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Use Case Diagrams

Se utiliza el estándar UML 2.5 para la modelación de casos de uso, incluyendo:
- **Actores**: Primarios (inician la interacción) y Secundarios (sistemas externos que responden).
- **Casos de Uso**: Óvalos que representan funcionalidades discretas y valiosas para el actor.
- **Relaciones**:
  - `<<include>>`: Comportamiento obligatorio incluido en el caso de uso base.
  - `<<extend>>`: Comportamiento opcional o condicional que extiende el caso de uso base bajo condiciones específicas.
  - **Generalización**: Relación "es un tipo de" entre actores o casos de uso.

### 2.2. Decisión de Herramienta: PlantUML para Casos de Uso

**Justificación técnica:**

| Criterio | Mermaid | PlantUML | Decisión |
|----------|---------|----------|----------|
| **Soporte nativo de Use Case Diagram** | ❌ No existe `usecaseDiagram` | ✅ Soporte completo con `actor`, `usecase`, `rectangle` | **PlantUML** |
| **Sintaxis UML estándar** | ⚠️ Requiere emular con flowchart | ✅ Sintaxis UML nativa | **PlantUML** |
| **Relaciones include/extend** | ⚠️ Emuladas con etiquetas | ✅ Notación nativa `..>` con estereotipos | **PlantUML** |
| **Calidad visual para UML** | ⚠️ Aceptable | ✅ Excelente | **PlantUML** |
| **Otros diagramas (ERD, sequence, state)** | ✅ Excelente | ✅ Bueno | **Mermaid** (en otros docs) |

**Conclusión:** Para este documento de casos de uso, se utiliza **PlantUML** por su soporte nativo y calidad visual superior. Para los demás documentos del UC (ERD, sequence, state, activity), se continuará utilizando **Mermaid** con tema oscuro.

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **UC1** | **Valor para el Actor** | Cada caso de uso debe entregar un resultado observable y valioso. |
| **UC2** | **Nivel de Abstracción Correcto** | Evitar detalles de implementación; centrarse en el "qué", no en el "cómo". |
| **UC3** | **Límites Claros** | Definir claramente qué está dentro y fuera del sistema HAYATE. |
| **UC4** | **Nomenclatura Consistente** | Verbos en infinitivo para casos de uso (ej. "Crear Nueva Versión de Atributo"). |
| **UC5** | **Trazabilidad** | Cada caso de uso debe vincularse a uno o más Requisitos Funcionales (RF). |
| **UC6** | **Exhaustividad** | Todos los flujos alternativos y de excepción deben estar documentados paso a paso. |
| **UC7** | **Temporalidad Explícita** | Los casos de uso deben reflejar la naturaleza versionada y temporal de los atributos. |
| **UC8** | **Clinical-Aware** | Los casos de uso deben reflejar el contexto clínico veterinario. |
| **UC9** | **Regulatory-Aware** | Los casos de uso deben reflejar los requisitos de SENASA, Ley 14.346, HL7 FHIR. |

---

## 3. Actores del Sistema

### 3.1. Actores Primarios (Humanos)

| Actor | Descripción | Responsabilidades en UC10 | Frecuencia de Uso |
|-------|-------------|---------------------------|-------------------|
| **Veterinario** | Profesional médico que atiende al equino | Registra atributos clínicos (peso, condición corporal, tratamientos). Valida rangos y unidades. Firma digitalmente cambios críticos. Solicita restauraciones. | Alta (diaria) |
| **Coordinador de Santuario** | Gestor operativo del santuario | Registra atributos operativos (temperamento, rendimiento, ubicación). Solicita actualizaciones masivas. Consulta historiales para decisiones operativas. | Alta (diaria) |
| **Propietario** | Dueño legal del equino | Consulta historial de atributos. Solicita correcciones de datos erróneos (GDPR Art. 16). Recibe alertas de tendencia. Exporta historial clínico (GDPR Art. 20). | Media (semanal) |

### 3.2. Actores Secundarios (Sistemas Externos)

| Actor | Descripción | Rol en UC10 | Criticidad |
|-------|-------------|-------------|------------|
| **Validador de Atributos** | Motor interno de reglas de negocio | Valida automáticamente rangos, unidades, coherencia temporal y consistencia entre atributos. | 🔴 Alta |
| **UMA-15 (Perfil Integral)** | Sistema de perfil consolidado | Recibe actualizaciones de atributos para mantener el perfil integral del equino. | 🔴 Alta |
| **UMA-17 (Pasaporte de Vida)** | Sistema de documentación oficial | Recibe actualizaciones de atributos críticos para el pasaporte. | 🔴 Alta |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada cambio de versión. | 🔴 Alta |
| **SENASA** | Sistema regulatorio externo | Recibe notificaciones de cambios en atributos críticos (peso, condición corporal). | 🟠 Media |
| **Sistema Clínico Externo** | HL7 FHIR compatible | Intercambia datos de atributos clínicos en formato estándar. | 🟠 Media |
| **Detector de Anomalías** | Motor interno de ML | Detecta cambios anómalos y tendencias significativas. | 🟠 Media |

### 3.3. Jerarquía de Actores (Generalización)

```
Usuario
├── Veterinario (firma digital, atributos clínicos)
├── Coordinador (atributos operativos, actualizaciones masivas)
└── Propietario (consulta, exportación, corrección)
```

---

## 4. Diagrama de Casos de Uso Principal

### 4.1. Diagrama UML Completo (PlantUML)

```plantuml
@startuml UC10_Use_Case_Diagram
skinparam backgroundColor #1a1a1a
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

skinparam actor {
    BackgroundColor #3498db
    BorderColor #2980b9
    ArrowColor #95a5a6
    FontColor #ecf0f1
}

skinparam usecase {
    BackgroundColor #2ecc71
    BorderColor #27ae60
    ArrowColor #95a5a6
    FontColor #ecf0f1
    StereotypeFontColor #f39c12
}

skinparam rectangle {
    BackgroundColor #34495e
    BorderColor #95a5a6
    FontColor #ecf0f1
}

skinparam package {
    BackgroundColor #2c3e50
    BorderColor #7f8c8d
    FontColor #ecf0f1
}

left to right direction

title Diagrama de Casos de Uso - UC10: Actualizar Atributos con Versionado\nSistema HAYATE - Motor UMA (馬)\n\n

' ===== ACTORES PRIMARIOS =====
actor "Veterinario\n(Humano - Firma Digital)" as Veterinario
actor "Coordinador de\nSantuario (Humano)" as Coordinador
actor "Propietario\n(Humano)" as Propietario

' ===== ACTORES SECUNDARIOS =====
actor "Validador de\nAtributos (Sistema)" as Validador <<system>>
actor "UMA-15\nPerfil Integral" as UMA15 <<system>>
actor "UMA-17\nPasaporte de Vida" as UMA17 <<system>>
actor "KIZUSHI\nAudit + PQC + LTV" as KIZUSHI <<system>>
actor "SENASA\nRegulador" as SENASA <<system>>
actor "Sistema Clinico\nHL7 FHIR" as HL7 <<system>>
actor "Detector de\nAnomalias (ML)" as Detector <<system>>

' ===== LÍMITE DEL SISTEMA =====
rectangle "Sistema HAYATE - UC10: Actualizar Atributos con Versionado" as Sistema {

    ' ===== CASOS DE USO PRINCIPALES =====
    usecase "UC10.1: Crear Nueva\nVersion de Atributo" as UC10_1
    usecase "UC10.2: Consultar\nVersion Actual" as UC10_2
    usecase "UC10.3: Consultar\nHistorial Completo" as UC10_3
    usecase "UC10.4: Consultar Version\nen Fecha Especifica\n(as of date)" as UC10_4
    usecase "UC10.5: Comparar\nDos Versiones" as UC10_5
    usecase "UC10.6: Restaurar\nVersion Anterior" as UC10_6
    usecase "UC10.7: Exportar\nHistorial" as UC10_7
    usecase "UC10.8: Actualizacion\nMasiva de Atributos" as UC10_8

    ' ===== CASOS DE USO DE SOPORTE =====
    usecase "UC10.9: Validar Rangos\ny Unidades" as UC10_9
    usecase "UC10.10: Validar Coherencia\nTemporal" as UC10_10
    usecase "UC10.11: Validar Coherencia\nentre Atributos" as UC10_11
    usecase "UC10.12: Registrar en\nAudit Trail Inmutable" as UC10_12
    usecase "UC10.13: Sellar con\nPQC + LTV" as UC10_13
    usecase "UC10.14: Sincronizar con\nUMA-15" as UC10_14
    usecase "UC10.15: Sincronizar con\nUMA-17" as UC10_15
    usecase "UC10.16: Notificar a\nSENASA" as UC10_16
    usecase "UC10.17: Detectar Cambio\nAnomalo" as UC10_17
    usecase "UC10.18: Detectar\nTendencia" as UC10_18
    usecase "UC10.19: Intercambiar\nHL7 FHIR" as UC10_19
    usecase "UC10.20: Fallback de\nSincronizacion" as UC10_20
}

' ===== RELACIONES PRINCIPALES (ACTORES → CASOS DE USO) =====
Veterinario --> UC10_1 : Registra atributos\nclinicos con firma
Veterinario --> UC10_3 : Consulta historial\nclinico
Veterinario --> UC10_4 : Consulta estado\nen fecha pasada
Veterinario --> UC10_5 : Compara versiones\npara evaluacion
Veterinario --> UC10_6 : Restaura version\nanterior
Veterinario --> UC10_7 : Exporta historial\nclinico

Coordinador --> UC10_1 : Registra atributos\noperativos
Coordinador --> UC10_2 : Consulta version\nactual
Coordinador --> UC10_3 : Consulta historial\noperativo
Coordinador --> UC10_8 : Solicita actualizacion\nmasiva

Propietario --> UC10_2 : Consulta version\nactual
Propietario --> UC10_3 : Consulta historial
Propietario --> UC10_7 : Exporta historial\n(DSAR)

' ===== RELACIONES <<include>> (OBLIGATORIAS) =====
UC10_1 ..> UC10_9 : <<include>>
UC10_1 ..> UC10_10 : <<include>>
UC10_1 ..> UC10_11 : <<include>>
UC10_1 ..> UC10_12 : <<include>>
UC10_1 ..> UC10_13 : <<include>>
UC10_1 ..> UC10_14 : <<include>>
UC10_1 ..> UC10_15 : <<include>>

UC10_6 ..> UC10_9 : <<include>>
UC10_6 ..> UC10_12 : <<include>>
UC10_6 ..> UC10_13 : <<include>>

UC10_8 ..> UC10_9 : <<include>>
UC10_8 ..> UC10_10 : <<include>>
UC10_8 ..> UC10_12 : <<include>>
UC10_8 ..> UC10_13 : <<include>>
UC10_8 ..> UC10_14 : <<include>>
UC10_8 ..> UC10_15 : <<include>>

UC10_3 ..> UC10_12 : <<include>>
UC10_7 ..> UC10_12 : <<include>>

' ===== RELACIONES <<extend>> (CONDICIONALES) =====
UC10_1 ..> UC10_16 : <<extend>>\n[atributo critico]
UC10_1 ..> UC10_17 : <<extend>>\n[cambio anomalo]
UC10_1 ..> UC10_18 : <<extend>>\n[tendencia detectada]

UC10_8 ..> UC10_16 : <<extend>>\n[atributo critico]
UC10_8 ..> UC10_17 : <<extend>>\n[cambio anomalo]

UC10_14 ..> UC10_20 : <<extend>>\n[UMA-15 no disponible]
UC10_15 ..> UC10_20 : <<extend>>\n[UMA-17 no disponible]

' ===== RELACIONES <<invoke>> (INVOCACIONES A SISTEMAS EXTERNOS) =====
UC10_9 ..> Validador : <<invoke>>
UC10_12 ..> KIZUSHI : <<invoke>>
UC10_13 ..> KIZUSHI : <<invoke>>
UC10_14 ..> UMA15 : <<invoke>>
UC10_15 ..> UMA17 : <<invoke>>
UC10_16 ..> SENASA : <<invoke>>
UC10_17 ..> Detector : <<invoke>>
UC10_18 ..> Detector : <<invoke>>
UC10_19 ..> HL7 : <<invoke>>

' ===== LEYENDA =====
legend right
  | **Leyenda** |
  | 🔵 Azul | Actores Primarios (Humanos) |
  | 🟢 Verde | Casos de Uso Principales |
  | 🟠 Naranja | Casos de Uso de Soporte |
  | 🔴 Rojo | Sistemas Externos |
  | ━━━ | Asociación (síncrona) |
  | - - ▶ | Include / Extend / Invoke |
endlegend

note right of UC10_1
  **Caso de Uso Central:**
  Crear nueva version preservando
  la anterior. Requiere firma
  digital del Veterinario para
  atributos criticos.
end note

note right of UC10_4
  **Consulta Temporal:**
  Permite consultar el estado
  de un atributo en cualquier
  fecha historica ("as of date").
end note

note right of UC10_12
  **Audit Trail Inmutable:**
  Cada version se sella con
  PQC + LTV en KIZUSHI para
  garantizar no repudio y
  validez legal 20+ anos.
end note

note right of UC10_17
  **Deteccion de Anomalias:**
  Motor de ML detecta cambios
  que exceden umbrales
  configurables (ej: >10% peso
  en 7 dias).
end note

@enduml
```

### 4.2. Leyenda del Diagrama

| Símbolo | Significado | Color |
|---------|-------------|-------|
| **Actor Primario** | Humano que inicia la interacción | 🔵 Azul |
| **Actor Secundario** | Sistema externo que responde | 🔴 Rojo |
| **Caso de Uso Principal** | Funcionalidad de alto nivel | 🟢 Verde |
| **Caso de Uso de Soporte** | Funcionalidad reutilizable | 🟠 Naranja |
| **Línea sólida** | Asociación Actor → Caso de Uso | — |
| **Línea punteada con `<<include>>`** | Inclusión obligatoria | - - |
| **Línea punteada con `<<extend>>`** | Extensión condicional | - - |
| **Línea punteada con `<<invoke>>`** | Invocación a sistema externo | - - |
| **Rectángulo** | Límite del Sistema HAYATE | ⬛ Gris oscuro |

### 4.3. Interpretación del Diagrama

El diagrama muestra claramente:

1. **Tres actores humanos** (Veterinario, Coordinador, Propietario) interactúan con el sistema a través de casos de uso principales.
2. **Siete sistemas externos** (Validador, UMA-15, UMA-17, KIZUSHI, SENASA, HL7, Detector) son invocados por los casos de uso de soporte.
3. **Los casos de uso de soporte** (UC10.9 a UC10.20) son reutilizados por múltiples casos de uso principales mediante relaciones `<<include>>`, garantizando consistencia en validación, auditoría y sincronización.
4. **El límite del sistema** encapsula toda la lógica de negocio de UC10, dejando claramente fuera a los actores y sistemas externos.
5. **Las relaciones `<<extend>>`** modelan comportamientos condicionales (ej: notificación a SENASA solo cuando el atributo es crítico).

---

## 5. Especificación Detallada de Casos de Uso

### 5.1. UC10.1: Crear Nueva Versión de Atributo

**Descripción:** Permite al Veterinario o Coordinador registrar una nueva versión de un atributo del equino, preservando la versión anterior y creando una nueva línea temporal.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.1 |
| **Actor Primario** | Veterinario (atributos clínicos), Coordinador (atributos operativos) |
| **Actores Secundarios** | Validador de Atributos, KIZUSHI, UMA-15, UMA-17, SENASA (condicional), Detector de Anomalías (condicional) |
| **Precondiciones** | 1. El actor está autenticado. <br> 2. El Veterinario tiene firma digital válida (para atributos críticos). <br> 3. El equino existe y está activo en el sistema. <br> 4. El atributo existe en el catálogo de atributos versionables. |
| **Postcondiciones** | 1. La nueva versión se registra con `valid_from = NOW()`. <br> 2. La versión anterior se cierra con `valid_to = NOW()`. <br> 3. Se registra el cambio en audit trail inmutable con firma PQC + LTV. <br> 4. Se sincroniza con UMA-15 y UMA-17. <br> 5. Si es atributo crítico, se notifica a SENASA. <br> 6. Si hay cambio anómalo, se genera alerta. |
| **Flujo Principal** | 1. El actor selecciona el equino y el atributo a actualizar. <br> 2. El sistema muestra el formulario con la versión actual y los rangos válidos. <br> 3. El actor ingresa el nuevo valor, unidades y justificación (si es crítico). <br> 4. El Veterinario firma digitalmente (si es atributo crítico). <br> 5. El sistema incluye "Validar Rangos y Unidades" (UC10.9). <br> 6. El sistema incluye "Validar Coherencia Temporal" (UC10.10). <br> 7. El sistema incluye "Validar Coherencia entre Atributos" (UC10.11). <br> 8. El sistema crea la nueva versión y cierra la anterior. <br> 9. El sistema incluye "Registrar en Audit Trail Inmutable" (UC10.12). <br> 10. El sistema incluye "Sellar con PQC + LTV" (UC10.13). <br> 11. El sistema incluye "Sincronizar con UMA-15" (UC10.14). <br> 12. El sistema incluye "Sincronizar con UMA-17" (UC10.15). <br> 13. El sistema confirma la creación exitosa. |
| **Flujo Alternativo A** | 13a. El atributo es crítico (peso, condición corporal, tratamiento): <br> 13a1. El sistema incluye "Notificar a SENASA" (UC10.16). <br> 13a2. SENASA confirma recepción. |
| **Flujo Alternativo B** | 13b. El cambio excede umbrales configurables (ej: >10% peso en 7 días): <br> 13b1. El sistema incluye "Detectar Cambio Anómalo" (UC10.17). <br> 13b2. El sistema genera alerta al Veterinario y Propietario. |
| **Flujo Alternativo C** | 13c. Se detecta tendencia significativa (ej: pérdida sostenida 30 días): <br> 13c1. El sistema incluye "Detectar Tendencia" (UC10.18). <br> 13c2. El sistema genera alerta proactiva. |
| **Flujo de Excepción A** | 5a. El valor está fuera del rango válido: <br> 5a1. El sistema rechaza la entrada y muestra el rango permitido. <br> 5a2. El flujo retorna al paso 3. |
| **Flujo de Excepción B** | 7a. Hay incoherencia con otros atributos (ej: peso bajo + condición corporal alta): <br> 7a1. El sistema muestra advertencia. <br> 7a2. El actor confirma o corrige. |
| **Flujo de Excepción C** | 4a. La firma digital del Veterinario no es válida: <br> 4a1. El sistema rechaza la operación. <br> 4a2. El sistema loguea intento en audit trail. |
| **Reglas de Negocio** | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003, BR-UMA-10-004, BR-UMA-10-005, BR-UMA-10-006, BR-UMA-10-007, BR-UMA-10-009 |

### 5.2. UC10.2: Consultar Versión Actual

**Descripción:** Permite a cualquier actor autorizado ver la versión vigente de un atributo específico del equino.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.2 |
| **Actor Primario** | Veterinario, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de lectura (`uma:atributo:read`) sobre el equino. |
| **Postcondiciones** | 1. Se muestra la versión vigente del atributo con todos sus metadatos. |
| **Flujo Principal** | 1. El usuario selecciona el equino y el atributo. <br> 2. El sistema valida permisos de lectura. <br> 3. El sistema recupera la versión vigente (`valid_to IS NULL`). <br> 4. El sistema muestra: valor, unidades, fecha de vigencia, actor que registró, firma PQC. |
| **Flujo de Excepción A** | 3a. No existe versión vigente: <br> 3a1. El sistema muestra mensaje: "No hay versión vigente para este atributo". |
| **Reglas de Negocio** | N/A (Solo consulta) |

### 5.3. UC10.3: Consultar Historial Completo

**Descripción:** Permite a cualquier usuario autorizado ver la línea de tiempo completa de versiones de un atributo, incluyendo fechas de vigencia y responsables.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.3 |
| **Actor Primario** | Veterinario, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de lectura sobre el equino. |
| **Postcondiciones** | 1. Se muestra el historial completo ordenado cronológicamente. |
| **Flujo Principal** | 1. El usuario selecciona el equino y el atributo. <br> 2. El usuario solicita "Ver Historial Completo". <br> 3. El sistema recupera todas las versiones del atributo. <br> 4. El sistema verifica integridad de firmas PQC de cada versión. <br> 5. El sistema muestra el historial como timeline interactivo con: <br> &nbsp;&nbsp;&nbsp;- Valor y unidades <br> &nbsp;&nbsp;&nbsp;- Período de vigencia (`valid_from` → `valid_to`) <br> &nbsp;&nbsp;&nbsp;- Actor responsable (DID) <br> &nbsp;&nbsp;&nbsp;- Justificación (si aplica) <br> &nbsp;&nbsp;&nbsp;- Firma PQC (primeros 8 caracteres) <br> &nbsp;&nbsp;&nbsp;- LTV Archive Reference |
| **Flujo Alternativo A** | 5a. El usuario solicita vista tabular en lugar de timeline: <br> 5a1. El sistema muestra tabla con todas las versiones. |
| **Flujo de Excepción A** | 4a. Firma PQC inválida en alguna versión: <br> 4a1. El sistema muestra advertencia: "Integridad comprometida en versión X". <br> 4a2. El sistema alerta al equipo de seguridad. |
| **Reglas de Negocio** | BR-UMA-10-012 (retención mínima 10 años) |

### 5.4. UC10.4: Consultar Versión en Fecha Específica (As Of Date)

**Descripción:** Permite consultar el estado de un atributo en una fecha histórica específica.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.4 |
| **Actor Primario** | Veterinario, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de lectura sobre el equino. <br> 3. La fecha solicitada es posterior a la creación del atributo. |
| **Postcondiciones** | 1. Se muestra la versión vigente en la fecha solicitada. |
| **Flujo Principal** | 1. El usuario selecciona el equino, atributo y fecha. <br> 2. El sistema valida que la fecha es válida. <br> 3. El sistema busca la versión donde `valid_from <= fecha AND (valid_to IS NULL OR valid_to > fecha)`. <br> 4. El sistema muestra la versión con todos sus metadatos. |
| **Flujo de Excepción A** | 3a. No existe versión para la fecha solicitada: <br> 3a1. El sistema muestra mensaje: "No hay datos para la fecha solicitada". |
| **Reglas de Negocio** | BR-UMA-10-002, BR-UMA-10-003 |

### 5.5. UC10.5: Comparar Dos Versiones

**Descripción:** Permite comparar dos versiones específicas de un atributo mostrando diferencias.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.5 |
| **Actor Primario** | Veterinario, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. Existen al menos dos versiones del atributo. |
| **Postcondiciones** | 1. Se muestra la comparación detallada entre las dos versiones. |
| **Flujo Principal** | 1. El usuario selecciona el equino, atributo y dos versiones. <br> 2. El sistema recupera ambas versiones. <br> 3. El sistema calcula diferencias: <br> &nbsp;&nbsp;&nbsp;- Delta del valor <br> &nbsp;&nbsp;&nbsp;- Delta porcentual <br> &nbsp;&nbsp;&nbsp;- Tiempo transcurrido entre versiones <br> &nbsp;&nbsp;&nbsp;- Actores responsables de cada versión <br> &nbsp;&nbsp;&nbsp;- Justificaciones de cada cambio <br> 4. El sistema visualiza la comparación lado a lado. |
| **Flujo Alternativo A** | 4a. El usuario solicita gráfico de tendencia: <br> 4a1. El sistema muestra gráfico de línea con todas las versiones. |
| **Reglas de Negocio** | N/A |

### 5.6. UC10.6: Restaurar Versión Anterior

**Descripción:** Permite al Veterinario restaurar una versión anterior de un atributo, creando una nueva versión con los datos históricos.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.6 |
| **Actor Primario** | Veterinario (requiere firma digital) |
| **Precondiciones** | 1. El Veterinario está autenticado con firma digital válida. <br> 2. Existe al menos una versión anterior del atributo. <br> 3. El Veterinario tiene permisos de restauración (`uma:atributo:restore`). |
| **Postcondiciones** | 1. Se crea una nueva versión con los datos de la versión histórica. <br> 2. La versión actual se cierra con `valid_to = NOW()`. <br> 3. Se registra la restauración en audit trail con justificación obligatoria. |
| **Flujo Principal** | 1. El Veterinario selecciona el equino, atributo y versión a restaurar. <br> 2. El sistema muestra los datos de la versión histórica. <br> 3. El Veterinario ingresa justificación de la restauración (mín. 30 caracteres). <br> 4. El Veterinario firma digitalmente. <br> 5. El sistema incluye "Validar Rangos y Unidades" (UC10.9). <br> 6. El sistema crea nueva versión con datos históricos. <br> 7. El sistema incluye "Registrar en Audit Trail Inmutable" (UC10.12). <br> 8. El sistema incluye "Sellar con PQC + LTV" (UC10.13). <br> 9. El sistema confirma la restauración. |
| **Flujo de Excepción A** | 5a. Los datos históricos están fuera del rango actual: <br> 5a1. El sistema muestra advertencia. <br> 5a2. El Veterinario confirma o cancela. |
| **Reglas de Negocio** | BR-UMA-10-001, BR-UMA-10-006, BR-UMA-10-007, BR-UMA-10-013 |

### 5.7. UC10.7: Exportar Historial

**Descripción:** Permite exportar el historial completo de atributos en formatos estándar (PDF, JSON, HL7 FHIR).

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.7 |
| **Actor Primario** | Veterinario, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de exportación. |
| **Postcondiciones** | 1. Se genera archivo descargable en el formato solicitado. |
| **Flujo Principal** | 1. El usuario selecciona el equino y rango de atributos. <br> 2. El usuario selecciona formato (PDF, JSON, HL7 FHIR). <br> 3. El usuario selecciona rango de fechas (opcional). <br> 4. El sistema recupera historial. <br> 5. El sistema verifica integridad de firmas PQC. <br> 6. El sistema genera archivo en formato solicitado. <br> 7. El sistema retorna archivo descargable. <br> 8. El sistema registra exportación en audit trail. |
| **Flujo Alternativo A** | 2a. Formato PDF: <br> 2a1. El sistema genera PDF con timeline visual, tablas y firmas PQC visibles. |
| **Flujo Alternativo B** | 2b. Formato JSON: <br> 2b1. El sistema genera JSON estructurado con todas las versiones y metadatos. |
| **Flujo Alternativo C** | 2c. Formato HL7 FHIR: <br> 2c1. El sistema genera bundle FHIR con recursos Observation para cada versión. |
| **Reglas de Negocio** | BR-UMA-10-014 |

### 5.8. UC10.8: Actualización Masiva de Atributos

**Descripción:** Permite al Coordinador actualizar múltiples atributos de un equino en una sola transacción.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.8 |
| **Actor Primario** | Coordinador de Santuario |
| **Precondiciones** | 1. El Coordinador está autenticado. <br> 2. El Coordinador tiene permisos de actualización masiva. |
| **Postcondiciones** | 1. Todos los atributos se actualizan en una transacción atómica. <br> 2. Si algún atributo falla, todos se revierten (rollback). |
| **Flujo Principal** | 1. El Coordinador selecciona el equino. <br> 2. El sistema muestra formulario con todos los atributos versionables. <br> 3. El Coordinador ingresa nuevos valores para múltiples atributos. <br> 4. El sistema incluye "Validar Rangos y Unidades" (UC10.9) para cada atributo. <br> 5. El sistema incluye "Validar Coherencia Temporal" (UC10.10) para cada atributo. <br> 6. El sistema crea transacción atómica. <br> 7. El sistema crea nuevas versiones para cada atributo. <br> 8. El sistema incluye "Registrar en Audit Trail Inmutable" (UC10.12). <br> 9. El sistema incluye "Sellar con PQC + LTV" (UC10.13). <br> 10. El sistema incluye "Sincronizar con UMA-15" (UC10.14). <br> 11. El sistema incluye "Sincronizar con UMA-17" (UC10.15). <br> 12. El sistema confirma la actualización masiva. |
| **Flujo de Excepción A** | 4a. Algún atributo falla validación: <br> 4a1. El sistema revierte toda la transacción. <br> 4a2. El sistema muestra errores específicos por atributo. |
| **Reglas de Negocio** | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003, BR-UMA-10-004, BR-UMA-10-005 |

### 5.9. UC10.9: Validar Rangos y Unidades (Soporte)

**Descripción:** Motor interno que valida automáticamente rangos y unidades de los atributos.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.9 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | Validador de Atributos |
| **Entrada** | Valor, unidades, especie, raza, edad del equino |
| **Salida** | Resultado de validación (válido/inválido + lista de errores) |
| **Reglas Validadas** | BR-UMA-10-004 (rango válido), BR-UMA-10-005 (unidades compatibles) |
| **SLA** | < 100ms (p95) |

### 5.10. UC10.10: Validar Coherencia Temporal (Soporte)

**Descripción:** Valida que no existan superposiciones temporales entre versiones.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.10 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | Validador de Atributos |
| **Entrada** | `valid_from`, `valid_to`, atributo_id |
| **Salida** | Resultado de validación |
| **Reglas Validadas** | BR-UMA-10-002 (temporalidad explícita), BR-UMA-10-003 (no superposición) |
| **SLA** | < 50ms (p95) |

### 5.11. UC10.11: Validar Coherencia entre Atributos (Soporte)

**Descripción:** Valida relaciones lógicas entre atributos relacionados.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.11 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | Validador de Atributos |
| **Entrada** | Conjunto de atributos a validar |
| **Salida** | Resultado de validación (válido/advertencia) |
| **Reglas Validadas** | BR-UMA-10-009 (coherencia entre atributos) |
| **Ejemplos** | Peso bajo + condición corporal alta = advertencia |
| **SLA** | < 100ms (p95) |

### 5.12. UC10.12: Registrar en Audit Trail Inmutable (Soporte)

**Descripción:** Registra cada cambio en audit trail inmutable con firma PQC + LTV.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.12 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Tipo de cambio, actor DID, equino ID, atributo, versión anterior, versión nueva, timestamp |
| **Salida** | LTV Archive Reference |
| **SLA** | < 500ms (p95) |
| **Garantías** | Inmutabilidad, no repudio, validez legal 20+ años |

### 5.13. UC10.13: Sellar con PQC + LTV (Soporte)

**Descripción:** Sella eventos con criptografía post-cuántica y Long-Term Validation.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.13 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Eventos a sellar |
| **Salida** | Firmas PQC + LTV Archives |
| **Algoritmos** | SHA-512 + Ed25519 + ML-DSA-65 + RFC 3161 timestamp + RFC 3126 LTV |
| **SLA** | < 500ms (p95) |

### 5.14. UC10.14: Sincronizar con UMA-15 (Soporte)

**Descripción:** Sincroniza actualizaciones de atributos con el perfil integral.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.14 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | UMA-15 |
| **Entrada** | Datos de atributo actualizado |
| **Salida** | Confirmación de sincronización |
| **Timeout** | 500ms |
| **Fallback** | Si falla → buffer + retry (UC10.20) |
| **Reglas** | BR-UMA-10-010, BR-UMA-10-015 |

### 5.15. UC10.15: Sincronizar con UMA-17 (Soporte)

**Descripción:** Sincroniza atributos críticos con el pasaporte de vida.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.15 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | UMA-17 |
| **Entrada** | Datos de atributo crítico actualizado |
| **Salida** | Confirmación de sincronización |
| **Timeout** | 500ms |
| **Fallback** | Si falla → buffer + retry (UC10.20) |
| **Reglas** | BR-UMA-10-010, BR-UMA-10-015 |

### 5.16. UC10.16: Notificar a SENASA (Soporte - Extend)

**Descripción:** Notifica a SENASA cambios en atributos críticos.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.16 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | SENASA |
| **Condición** | Solo si el atributo es crítico (peso, condición corporal, tratamiento) |
| **Entrada** | Datos del cambio |
| **Salida** | Confirmación de notificación |
| **Timeout** | 2000ms |
| **Fallback** | Si falla → notificación diferida con reintento |
| **Reglas** | SENASA Res. 211/2019 |

### 5.17. UC10.17: Detectar Cambio Anómalo (Soporte - Extend)

**Descripción:** Detecta cambios que exceden umbrales configurables.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.17 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | Detector de Anomalías (ML) |
| **Condición** | Solo si el cambio excede umbrales configurables |
| **Ejemplos** | Pérdida >10% de peso en 7 días, temperatura >39°C |
| **Salida** | Alerta generada |
| **Reglas** | BR-UMA-10-011 |

### 5.18. UC10.18: Detectar Tendencia (Soporte - Extend)

**Descripción:** Detecta tendencias significativas en atributos.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.18 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | Detector de Anomalías (ML) |
| **Condición** | Solo si se detecta tendencia significativa |
| **Ejemplos** | Pérdida de peso sostenida por 30 días |
| **Salida** | Alerta proactiva generada |

### 5.19. UC10.19: Intercambiar HL7 FHIR (Soporte)

**Descripción:** Intercambio de datos clínicos en formato HL7 FHIR R4 Observation.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.19 |
| **Tipo** | Caso de Uso de Soporte |
| **Actor Secundario** | Sistema Clínico Externo (HL7 FHIR) |
| **Entrada/Salida** | Bundle FHIR con recursos Observation |
| **Estándar** | HL7 FHIR R4 |
| **Reglas** | RNF-013 |

### 5.20. UC10.20: Fallback de Sincronización (Soporte - Extend)

**Descripción:** Maneja fallos de sincronización con UMA-15/17.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC10.20 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Condición** | Solo si UMA-15 o UMA-17 no responden |
| **Estrategia** | Buffer local + reintento con backoff exponencial (1min, 5min, 15min, 1h, 6h) + reconciliación periódica |
| **Reglas** | BR-UMA-10-015 |

---

## 6. Relaciones entre Casos de Uso

### 6.1. Relaciones `<<include>>` (Obligatorias)

| Caso de Uso Base | Caso de Uso Incluido | Justificación |
|------------------|----------------------|---------------|
| UC10.1 (Crear Versión) | UC10.9 (Validar Rangos) | Todo cambio debe pasar por validación de rangos y unidades. |
| UC10.1 (Crear Versión) | UC10.10 (Validar Coherencia Temporal) | Todo cambio debe validar que no haya superposición temporal. |
| UC10.1 (Crear Versión) | UC10.11 (Validar Coherencia entre Atributos) | Todo cambio debe validar coherencia con otros atributos. |
| UC10.1 (Crear Versión) | UC10.12 (Registrar en Audit) | Todo cambio debe quedar registrado en audit trail inmutable. |
| UC10.1 (Crear Versión) | UC10.13 (Sellar con PQC) | Todo cambio debe sellarse con PQC + LTV. |
| UC10.1 (Crear Versión) | UC10.14 (Sincronizar UMA-15) | Todo cambio debe sincronizarse con perfil integral. |
| UC10.1 (Crear Versión) | UC10.15 (Sincronizar UMA-17) | Todo cambio debe sincronizarse con pasaporte de vida. |
| UC10.6 (Restaurar Versión) | UC10.9 (Validar Rangos) | La restauración debe validar rangos. |
| UC10.6 (Restaurar Versión) | UC10.12 (Registrar en Audit) | La restauración debe auditarse. |
| UC10.6 (Restaurar Versión) | UC10.13 (Sellar con PQC) | La restauración debe sellarse. |
| UC10.8 (Actualización Masiva) | UC10.9, UC10.10, UC10.12, UC10.13, UC10.14, UC10.15 | Mismo flujo que UC10.1 pero para múltiples atributos. |
| UC10.3 (Consultar Historial) | UC10.12 (Registrar en Audit) | La consulta también se audita (acceso a datos). |
| UC10.7 (Exportar Historial) | UC10.12 (Registrar en Audit) | La exportación se audita. |

### 6.2. Relaciones `<<extend>>` (Condicionales)

| Caso de Uso Base | Punto de Extensión | Caso de Uso Extensor | Condición |
|------------------|--------------------|----------------------|-----------|
| UC10.1 (Crear Versión) | Después de crear versión | UC10.16 (Notificar SENASA) | Si el atributo es crítico. |
| UC10.1 (Crear Versión) | Después de crear versión | UC10.17 (Detectar Anómalo) | Si el cambio excede umbrales. |
| UC10.1 (Crear Versión) | Después de crear versión | UC10.18 (Detectar Tendencia) | Si se detecta tendencia. |
| UC10.8 (Actualización Masiva) | Después de actualizar | UC10.16 (Notificar SENASA) | Si algún atributo es crítico. |
| UC10.8 (Actualización Masiva) | Después de actualizar | UC10.17 (Detectar Anómalo) | Si algún cambio excede umbrales. |
| UC10.14 (Sincronizar UMA-15) | Al fallar sincronización | UC10.20 (Fallback) | Si UMA-15 no responde. |
| UC10.15 (Sincronizar UMA-17) | Al fallar sincronización | UC10.20 (Fallback) | Si UMA-17 no responde. |

### 6.3. Diagrama de Relaciones Detallado (Mermaid)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    %% Casos de Uso Principales
    UC01(["UC10.1: Crear Version"])
    UC02(["UC10.2: Consultar Actual"])
    UC03(["UC10.3: Consultar Historial"])
    UC04(["UC10.4: Consultar As-Of-Date"])
    UC05(["UC10.5: Comparar Versiones"])
    UC06(["UC10.6: Restaurar Version"])
    UC07(["UC10.7: Exportar Historial"])
    UC08(["UC10.8: Actualizacion Masiva"])
    
    %% Casos de Uso de Soporte
    UC09(["UC10.9: Validar Rangos"])
    UC10(["UC10.10: Validar Coherencia Temporal"])
    UC11(["UC10.11: Validar Coherencia Atributos"])
    UC12(["UC10.12: Audit Trail"])
    UC13(["UC10.13: Sellar PQC+LTV"])
    UC14(["UC10.14: Sync UMA-15"])
    UC15(["UC10.15: Sync UMA-17"])
    UC16(["UC10.16: Notificar SENASA"])
    UC17(["UC10.17: Detectar Anomalo"])
    UC18(["UC10.18: Detectar Tendencia"])
    UC19(["UC10.19: Intercambio HL7"])
    UC20(["UC10.20: Fallback Sync"])
    
    %% Relaciones <<include>>
    UC01 -. "include" .-> UC09
    UC01 -. "include" .-> UC10
    UC01 -. "include" .-> UC11
    UC01 -. "include" .-> UC12
    UC01 -. "include" .-> UC13
    UC01 -. "include" .-> UC14
    UC01 -. "include" .-> UC15
    
    UC06 -. "include" .-> UC09
    UC06 -. "include" .-> UC12
    UC06 -. "include" .-> UC13
    
    UC08 -. "include" .-> UC09
    UC08 -. "include" .-> UC10
    UC08 -. "include" .-> UC12
    UC08 -. "include" .-> UC13
    UC08 -. "include" .-> UC14
    UC08 -. "include" .-> UC15
    
    UC03 -. "include" .-> UC12
    UC07 -. "include" .-> UC12
    
    %% Relaciones <<extend>>
    UC01 -. "extend [atributo critico]" .-> UC16
    UC01 -. "extend [cambio anomalo]" .-> UC17
    UC01 -. "extend [tendencia]" .-> UC18
    
    UC08 -. "extend [atributo critico]" .-> UC16
    UC08 -. "extend [cambio anomalo]" .-> UC17
    
    UC14 -. "extend [UMA-15 caido]" .-> UC20
    UC15 -. "extend [UMA-17 caido]" .-> UC20
    
    %% Estilos
    classDef principal fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef soporte fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff
    
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07,UC08 principal
    class UC09,UC10,UC11,UC12,UC13,UC14,UC15,UC16,UC17,UC18,UC19,UC20 soporte
```

---

## 7. Matriz de Actores vs. Casos de Uso

| Caso de Uso | Veterinario | Coordinador | Propietario | Validador | UMA-15 | UMA-17 | KIZUSHI | SENASA | HL7 | Detector |
|-------------|:-----------:|:-----------:|:-----------:|:---------:|:------:|:------:|:-------:|:------:|:---:|:--------:|
| **UC10.1: Crear Versión** | ✅ (firma) | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ (cond.) | ❌ | ✅ (cond.) |
| **UC10.2: Consultar Actual** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.3: Consultar Historial** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.4: Consultar As-Of-Date** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.5: Comparar Versiones** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.6: Restaurar Versión** | ✅ (firma) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **UC10.7: Exportar Historial** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **UC10.8: Actualización Masiva** | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ (cond.) | ❌ | ✅ (cond.) |
| **UC10.9: Validar Rangos** | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.10: Validar Coherencia Temporal** | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.11: Validar Coherencia Atributos** | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.12: Audit Trail** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ |
| **UC10.13: Sellar PQC+LTV** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ |
| **UC10.14: Sincronizar UMA-15** | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC10.15: Sincronizar UMA-17** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ | ❌ | ❌ |
| **UC10.16: Notificar SENASA** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ |
| **UC10.17: Detectar Anómalo** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) |
| **UC10.18: Detectar Tendencia** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) |
| **UC10.19: Intercambio HL7** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ |
| **UC10.20: Fallback Sync** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

### 7.1. Análisis de la Matriz

**Observaciones clave:**

1. **Veterinario** es el actor más privilegiado: puede crear versiones, restaurar, comparar y exportar, siempre con firma digital para operaciones críticas.
2. **Coordinador** tiene un rol más operativo: puede crear versiones operativas y ejecutar actualizaciones masivas.
3. **Propietario** tiene rol de consulta y exportación (GDPR Art. 20), sin capacidad de modificación directa.
4. **KIZUSHI** es invocado en 5 de los 8 casos de uso principales, reflejando su papel central en la auditoría inmutable.
5. **UMA-15 y UMA-17** son sincronizados en cada operación de escritura, garantizando consistencia eventual.
6. **SENASA** solo se notifica condicionalmente cuando hay cambios en atributos críticos.
7. **Detector de Anomalías** opera de forma condicional, solo cuando se detectan cambios anómalos o tendencias.

---

## 8. Reglas de Negocio Aplicadas

| ID Regla | Descripción | Casos de Uso Aplicados |
|----------|-------------|------------------------|
| **BR-UMA-10-001** | Versionado obligatorio: todo cambio crea nueva versión preservando la anterior. | UC10.1, UC10.6, UC10.8 |
| **BR-UMA-10-002** | Temporalidad explícita: cada versión tiene `valid_from` y `valid_to`. | UC10.1, UC10.4, UC10.8 |
| **BR-UMA-10-003** | No superposición temporal: no pueden existir dos versiones con períodos superpuestos. | UC10.1, UC10.4, UC10.8, UC10.10 |
| **BR-UMA-10-004** | Rango válido por especie/raza/edad: el valor debe estar dentro del rango permitido. | UC10.1, UC10.6, UC10.8, UC10.9 |
| **BR-UMA-10-005** | Unidades compatibles: las unidades deben ser compatibles con el tipo de atributo. | UC10.1, UC10.8, UC10.9 |
| **BR-UMA-10-006** | Firma digital para atributos críticos: cambios en atributos críticos requieren firma del Veterinario. | UC10.1, UC10.6 |
| **BR-UMA-10-007** | Justificación obligatoria: cambios en atributos críticos requieren justificación (mín. 30 caracteres). | UC10.1, UC10.6 |
| **BR-UMA-10-008** | Snapshot inicial + deltas: primera versión almacena snapshot completo, posteriores almacenan delta. | UC10.1, UC10.12 |
| **BR-UMA-10-009** | Coherencia entre atributos: validar relaciones lógicas entre atributos relacionados. | UC10.1, UC10.8, UC10.11 |
| **BR-UMA-10-010** | Sincronización eventual con UMA-15/17: actualizaciones deben sincronizarse en < 5 segundos. | UC10.1, UC10.8, UC10.14, UC10.15 |
| **BR-UMA-10-011** | Alerta de cambio anómalo: alertar cuando cambio excede umbrales configurables. | UC10.1, UC10.8, UC10.17 |
| **BR-UMA-10-012** | Retención mínima de historial: conservar historial por al menos 10 años. | UC10.3, UC10.7 |
| **BR-UMA-10-013** | Restauración con nueva versión: restaurar versión anterior crea nueva versión, no modifica existente. | UC10.6 |
| **BR-UMA-10-014** | Exportación en formatos estándar: historial debe exportarse en PDF, JSON y HL7 FHIR. | UC10.7, UC10.19 |
| **BR-UMA-10-015** | Fallback de sincronización: si UMA-15/17 fallan, bufferizar y reintentar con backoff exponencial. | UC10.14, UC10.15, UC10.20 |

---

## 9. Consideraciones de Seguridad y Compliance

### 9.1. Seguridad

1. **Firma Digital del Veterinario**: Cualquier cambio en atributos críticos (UC10.1, UC10.6) requiere firma digital válida del Veterinario para prevenir suplantación.
2. **Inmutabilidad del Historial**: El historial de versiones se almacena utilizando KIZUSHI (PQC + LTV), garantizando que ningún administrador o usuario pueda borrar o alterar una versión anterior.
3. **Cifrado de Atributos Clínicos Sensibles**: Los atributos clínicos sensibles se cifran con AES-256-GCM tanto en reposo como en tránsito.
4. **Sanitización de Entrada**: Todas las entradas de valores y unidades se sanitizan estrictamente en el backend para prevenir ataques de Inyección (SQLi) y Cross-Site Scripting (XSS).
5. **Control de Acceso Basado en Roles (RBAC)**: Los permisos `uma:atributo:create`, `uma:atributo:read`, `uma:atributo:update`, `uma:atributo:restore`, `uma:atributo:export` están estrictamente controlados.
6. **No Repudio Criptográfico**: Cada cambio queda sellado con firma PQC en KIZUSHI, vinculando al actor responsable de forma irrefutable.

### 9.2. Compliance y Ética

1. **Cumplimiento SENASA**: El sistema aplica programáticamente las reglas de SENASA Res. 211/2019 para atributos críticos, notificando automáticamente los cambios.
2. **Cumplimiento Ley 14.346**: Al mantener un historial inmutable con firmas PQC + LTV, se garantiza la trazabilidad completa requerida por la ley.
3. **Cumplimiento HL7 FHIR R4**: El sistema soporta intercambio de datos clínicos en formato estándar HL7 FHIR Observation, facilitando la interoperabilidad con sistemas clínicos externos.
4. **GDPR Art. 5 (Minimización)**: Solo se almacenan atributos estrictamente necesarios para el cuidado del equino.
5. **GDPR Art. 7 (Consentimiento)**: El consentimiento del propietario se obtiene explícitamente para el registro de atributos clínicos sensibles.
6. **GDPR Art. 16 (Rectificación)**: Si un atributo contiene un error, el sistema permite la corrección con un flujo de auditoría claro que justifica la rectificación.
7. **GDPR Art. 20 (Portabilidad)**: El propietario puede exportar el historial completo de atributos en formato estándar (JSON, HL7 FHIR).

---

## 10. Trazabilidad

### 10.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **UC10.1: Crear Versión** | `01_Requirements_Specification.md` (RF-001) |
| **UC10.2: Consultar Actual** | `01_Requirements_Specification.md` (RF-002) |
| **UC10.3: Consultar Historial** | `01_Requirements_Specification.md` (RF-003) |
| **UC10.4: Consultar As-Of-Date** | `01_Requirements_Specification.md` (RF-004) |
| **UC10.5: Comparar Versiones** | `01_Requirements_Specification.md` (RF-005) |
| **UC10.6: Restaurar Versión** | `01_Requirements_Specification.md` (RF-006) |
| **UC10.7: Exportar Historial** | `01_Requirements_Specification.md` (RF-007) |
| **UC10.8: Actualización Masiva** | `01_Requirements_Specification.md` (RF-008) |
| **UC10.9: Validar Rangos** | `01_Requirements_Specification.md` (RF-009, RF-010) |
| **UC10.10: Validar Coherencia Temporal** | `01_Requirements_Specification.md` (RF-012) |
| **UC10.11: Validar Coherencia Atributos** | `01_Requirements_Specification.md` (RF-013) |
| **UC10.12: Audit Trail** | `01_Requirements_Specification.md` (RF-015, RF-017) |
| **UC10.13: Sellar PQC+LTV** | `01_Requirements_Specification.md` (RF-015) |
| **UC10.14: Sincronizar UMA-15** | `01_Requirements_Specification.md` (RF-023) |
| **UC10.15: Sincronizar UMA-17** | `01_Requirements_Specification.md` (RF-024) |
| **UC10.16: Notificar SENASA** | `01_Requirements_Specification.md` (RF-021) |
| **UC10.17: Detectar Anómalo** | `01_Requirements_Specification.md` (RF-019) |
| **UC10.18: Detectar Tendencia** | `01_Requirements_Specification.md` (RF-020) |
| **UC10.19: Intercambio HL7** | `01_Requirements_Specification.md` (RF-025) |
| **UC10.20: Fallback Sync** | `01_Requirements_Specification.md` (RF-026) |

### 10.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **UC10.1 a UC10.8** | `03_Activity_Diagram.md` (Flujos detallados) |
| **UC10.9 a UC10.20** | `04_Initial_Domain_Model.md` (Entidades y VOs) |
| **Relaciones `<<include>>`** | `07_Sequence_Diagram.md` (Interacciones) |
| **Actores Primarios** | `08_SHUGO_Authorization_Matrix.md` (Permisos) |
| **Reglas de Negocio** | `14_Acceptance_Criteria_BDD.md` (Criterios BDD) |

### 10.3. Matriz Completa de Trazabilidad

| Elemento del Diagrama | RFs | RNFs | Reglas (BR) |
|-----------------------|-----|------|-------------|
| **UC10.1: Crear Versión** | RF-001 a RF-008, RF-015 a RF-018, RF-023 a RF-026 | RNF-001, RNF-005, RNF-007, RNF-008 | BR-10-001 a BR-10-015 |
| **UC10.2: Consultar Actual** | RF-002 | RNF-002 | N/A |
| **UC10.3: Consultar Historial** | RF-003 | RNF-002 | BR-10-012 |
| **UC10.4: Consultar As-Of-Date** | RF-004 | RNF-003 | BR-10-002, BR-10-003 |
| **UC10.5: Comparar Versiones** | RF-005 | RNF-002 | N/A |
| **UC10.6: Restaurar Versión** | RF-006 | RNF-005, RNF-007 | BR-10-001, BR-10-006, BR-10-007, BR-10-013 |
| **UC10.7: Exportar Historial** | RF-007 | RNF-002 | BR-10-012, BR-10-014 |
| **UC10.8: Actualización Masiva** | RF-008 | RNF-001, RNF-004 | BR-10-001 a BR-10-005 |
| **UC10.9: Validar Rangos** | RF-009, RF-010 | RNF-005 | BR-10-004, BR-10-005 |
| **UC10.10: Validar Coherencia Temporal** | RF-012 | RNF-005 | BR-10-002, BR-10-003 |
| **UC10.11: Validar Coherencia Atributos** | RF-013 | RNF-005 | BR-10-009 |
| **UC10.12: Audit Trail** | RF-015, RF-017 | RNF-008 | BR-10-008 |
| **UC10.13: Sellar PQC+LTV** | RF-015 | RNF-008 | BR-10-008 |
| **UC10.14: Sincronizar UMA-15** | RF-023 | RNF-001 | BR-10-010, BR-10-015 |
| **UC10.15: Sincronizar UMA-17** | RF-024 | RNF-001 | BR-10-010, BR-10-015 |
| **UC10.16: Notificar SENASA** | RF-021 | RNF-011 | SENASA Res. 211/2019 |
| **UC10.17: Detectar Anómalo** | RF-019 | RNF-009 | BR-10-011 |
| **UC10.18: Detectar Tendencia** | RF-020 | RNF-009 | BR-10-011 |
| **UC10.19: Intercambio HL7** | RF-025 | RNF-013 | HL7 FHIR R4 |
| **UC10.20: Fallback Sync** | RF-026 | RNF-001 | BR-10-015 |

---

## 11. ADRs del Diagrama

### 11.1. ADR-UCD-10-001: Separación entre Atributos Clínicos y Operativos

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos clínicos (peso, condición corporal, tratamientos) requieren firma digital del veterinario, mientras que los operativos (temperamento, ubicación) no.
- **Decisión**: Modelar dos categorías de atributos con diferentes niveles de validación y firma.
- **Consecuencias**:
  - ✅ Mayor flexibilidad operativa para atributos no críticos.
  - ✅ Cumplimiento estricto de normas clínicas solo cuando es necesario.
  - ⚠️ Requiere lógica de UI clara para diferenciar ambos tipos.
  - ⚠️ Dos flujos de validación distintos que mantener.

### 11.2. ADR-UCD-10-002: Fallback Asíncrono para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de UMA-15, UMA-17 y SENASA pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la sincronización supera los 500ms, el sistema acepta la operación localmente y delega la sincronización a un job en segundo plano con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos.
  - ✅ Resiliencia ante caídas de servicios externos.
  - ⚠️ Requiere un mecanismo robusto de reintento y reconciliación.
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse.

### 11.3. ADR-UCD-10-003: Inmutabilidad Criptográfica del Historial

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de atributos son vectores comunes de fraude en el mundo ecuestre (manipulación de historial clínico).
- **Decisión**: Cada cambio de atributo debe ser sellado en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación.
  - ✅ Cumplimiento de no repudio legal.
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms).
  - ⚠️ Dependencia crítica de KIZUSHI.

### 11.4. ADR-UCD-10-004: Validación de Rangos Configurables por Raza/Edad

- **Estado**: ✅ Accepted
- **Contexto**: Los rangos válidos de atributos varían según la raza y edad del equino (ej: peso típico de un Purasangre vs. un Clydesdale).
- **Decisión**: Integrar la validación de rangos como un paso `<<include>>` obligatorio en el validador automático, con rangos configurables por raza/edad.
- **Consecuencias**:
  - ✅ Prevención proactiva de entradas inválidas.
  - ✅ Cumplimiento de normas veterinarias.
  - ⚠️ Requiere mantenimiento de tabla de rangos por raza/edad.
  - ⚠️ Posibles falsos positivos que requieren revisión manual.

### 11.5. ADR-UCD-10-005: Reutilización de Casos de Uso de Soporte

- **Estado**: ✅ Accepted
- **Contexto**: Múltiples casos de uso principales requieren las mismas operaciones de validación, auditoría y sincronización.
- **Decisión**: Modelar operaciones comunes (UC10.9 a UC10.20) como casos de uso de soporte reutilizables mediante relaciones `<<include>>`.
- **Consecuencias**:
  - ✅ Reducción de duplicación en el modelo.
  - ✅ Consistencia en la aplicación de reglas y auditoría.
  - ✅ Facilidad de mantenimiento (un cambio en UC10.9 afecta a todos los que lo incluyen).
  - ⚠️ Mayor complejidad del diagrama.

### 11.6. ADR-UCD-10-006: Consultas Temporales "As Of Date"

- **Estado**: ✅ Accepted
- **Contexto**: Los veterinarios y auditores necesitan consultar el estado de un atributo en fechas históricas específicas para análisis clínicos y regulatorios.
- **Decisión**: Implementar UC10.4 como caso de uso principal con soporte nativo para consultas temporales.
- **Consecuencias**:
  - ✅ Soporte para análisis clínicos retrospectivos.
  - ✅ Cumplimiento de requisitos de auditoría regulatoria.
  - ⚠️ Requiere índices temporales en la base de datos.
  - ⚠️ Complejidad de queries con rangos de fechas.

### 11.7. ADR-UCD-10-007: Detección de Anomalías con ML

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios anómalos en atributos pueden indicar problemas de salud que requieren atención inmediata.
- **Decisión**: Integrar detector de anomalías basado en ML como caso de uso de soporte condicional (`<<extend>>`).
- **Consecuencias**:
  - ✅ Detección temprana de problemas de salud.
  - ✅ Alertas proactivas al veterinario.
  - ⚠️ Requiere entrenamiento de modelo ML con datos históricos.
  - ⚠️ Posibles falsos positivos que requieren ajuste de umbrales.

### 11.8. ADR-UCD-10-008: Exportación en Formatos Estándar (HL7 FHIR)

- **Estado**: ✅ Accepted
- **Contexto**: El historial de atributos debe exportarse en formatos estándar para interoperabilidad con sistemas clínicos externos.
- **Decisión**: Implementar UC10.7 con soporte para PDF, JSON y HL7 FHIR R4 Observation.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos.
  - ✅ Cumplimiento de GDPR Art. 20 (portabilidad).
  - ⚠️ Complejidad de implementación de FHIR.
  - ⚠️ Requiere certificación HL7.

### 11.9. ADR-UCD-10-009: Snapshot + Delta para Optimización de Storage

- **Estado**: ✅ Accepted
- **Contexto**: El historial de versiones puede crecer rápidamente, requiriendo optimización de storage.
- **Decisión**: Almacenar snapshot completo para la primera versión y deltas para versiones posteriores.
- **Consecuencias**:
  - ✅ Optimización de storage (~70% reducción).
  - ✅ Reconstrucción eficiente de versiones históricas.
  - ⚠️ Complejidad de lógica de reconstrucción.
  - ⚠️ Requiere validación de integridad de deltas.

### 11.10. ADR-UCD-10-010: Actualización Masiva Atómica

- **Estado**: ✅ Accepted
- **Contexto**: Los coordinadores necesitan actualizar múltiples atributos simultáneamente (ej: después de una visita veterinaria completa).
- **Decisión**: Implementar UC10.8 con transacción atómica (rollback si algún atributo falla).
- **Consecuencias**:
  - ✅ Eficiencia operativa para actualizaciones masivas.
  - ✅ Consistencia de datos garantizada.
  - ⚠️ Mayor complejidad de transacciones.
  - ⚠️ Posible bloqueo de recursos durante transacción larga.

---

## 12. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **R-UCD-10-001** | Inconsistencia temporal en versiones (superposición de períodos) | Media | Alto | 12 | Validación estricta de `valid_from` / `valid_to` + constraint UNIQUE en BD. |
| **R-UCD-10-002** | Pérdida de historial por fallo en KIZUSHI | Baja | Crítico | 8 | Buffer local + retry + DLQ + auditoría de integridad periódica. |
| **R-UCD-10-003** | Valores fuera de rango no detectados | Media | Alto | 12 | Validación en múltiples capas (UI, API, BD) + rangos configurables por raza/edad. |
| **R-UCD-10-004** | Sincronización fallida con UMA-15/17 | Media | Medio | 9 | Fallback asíncrono con buffer + reintento + reconciliación periódica. |
| **R-UCD-10-005** | Manipulación de historial por actor malicioso | Baja | Crítico | 8 | Audit trail inmutable con firmas PQC + LTV + triggers append-only en BD. |
| **R-UCD-10-006** | Conversión incorrecta de unidades | Media | Alto | 12 | Librería de conversión validada + tests exhaustivos + validación en UI. |
| **R-UCD-10-007** | Alertas de tendencia con falsos positivos | Media | Medio | 9 | Umbrales configurables + validación por Veterinario + ML adaptativo. |
| **R-UCD-10-008** | Performance degradada con historial largo | Media | Medio | 9 | Indexación por fecha + particionamiento + caching de versiones recientes. |
| **R-UCD-10-009** | Incompatibilidad con HL7 FHIR | Baja | Alto | 8 | Validación de schemas FHIR + tests de interoperabilidad + certificación HL7. |
| **R-UCD-10-010** | Violación de GDPR por exposición de datos clínicos | Baja | Crítico | 8 | Cifrado AES-256-GCM + RLS + control de acceso estricto + audit trail. |
| **R-UCD-10-011** | Restauración incorrecta de versión | Baja | Alto | 8 | Validación de rango en restauración + audit trail específico + confirmación del Veterinario. |
| **R-UCD-10-012** | Coherencia rota entre atributos relacionados | Media | Medio | 9 | Validación de coherencia en cada cambio + alertas de inconsistencia. |
| **R-UCD-10-013** | SENASA rechaza notificaciones por formato incorrecto | Media | Alto | 12 | Validación de formato SENASA + tests de integración + reconciliación. |
| **R-UCD-10-014** | Storage excesivo por snapshots completos | Media | Medio | 9 | Snapshot inicial + deltas posteriores + compresión + archiving de versiones antiguas. |
| **R-UCD-10-015** | Firma digital del Veterinario no válida | Baja | Alto | 8 | Validación de certificado + revocación + renovación automática + alertas de expiración. |
| **R-UCD-10-016** | Race condition en actualizaciones concurrentes | Media | Alto | 12 | Optimistic locking + distributed locks + validación de coherencia temporal. |
| **R-UCD-10-017** | Fallback de sincronización no ejecuta reintentos | Baja | Alto | 8 | Monitoring de jobs + alertas de fallos + intervención manual. |
| **R-UCD-10-018** | Detector de anomalías no detecta cambio crítico | Media | Alto | 12 | Umbrales conservadores + validación veterinaria + ML adaptativo. |
| **R-UCD-10-019** | Exportación de historial con datos incompletos | Baja | Medio | 6 | Validación de integridad antes de exportar + checksum de archivo exportado. |
| **R-UCD-10-020** | Actualización masiva con rollback parcial | Baja | Alto | 8 | Transacción atómica + validación previa de todos los atributos. |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: Requisitos que este diagrama visualiza y detalla. |
| `03_Activity_Diagram.md` (UMA-10) | **Evoluciona**: Flujos detallados paso a paso. |
| `04_Initial_Domain_Model.md` (UMA-10) | **Complementa**: Entidades `AtributoVersionado`, `Version`, `Snapshot`, `Delta`. |
| `07_Sequence_Diagram.md` (UMA-10) | **Evoluciona**: Interacciones detalladas entre actores y sistemas. |
| `08_Final_Class_Design.md` (UMA-10) | **Evoluciona**: Clases concretas que implementan los casos de uso. |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | **Complementa**: Análisis de amenazas de manipulación de historial. |
| `14_Acceptance_Criteria_BDD.md` (UMA-10) | **Deriva**: Casos de prueba BDD basados en estos flujos. |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores (RBAC). |
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI. |
| `10_Privacy_Framework.md` | GDPR Art. 5, 7, 16, 20. |
| `11_Privacy_Framework.md` | Marco global de privacidad. |
| `Compliance_Framework.md` | SENASA, Ley 14.346, HL7 FHIR. |

### 13.3. Estándares Externos

| Estándar | Organización | URL | Aplicación en UC10 |
|----------|--------------|-----|---------------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de casos de uso. |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos. |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud. |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9). |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip. |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN. |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina. |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal. |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos. |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento. |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación. |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad. |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial exhaustiva del Diagrama de Casos de Uso para UMA-10, incluyendo diagrama PlantUML con tema oscuro, especificaciones paso a paso de 20 casos de uso, matriz de actores, reglas de negocio, 10 ADRs y 20 riesgos. |

---

## 15. Anexos

- **Anexo A:** Diagrama de Casos de Uso en PlantUML (source code).
- **Anexo B:** Diagrama de Relaciones en Mermaid (source code).
- **Anexo C:** Catálogo Completo de Atributos Versionables con Rangos por Raza y Edad.
- **Anexo D:** Especificación de Conversión de Unidades (UCUM).
- **Anexo E:** Formato de Notificación SENASA para Atributos Críticos.
- **Anexo F:** Schema HL7 FHIR Observation para Atributos Equinos.
- **Anexo G:** Escala de Condición Corporal de Henneke (1-9).
- **Anexo H:** Umbrales Configurables para Alertas de Cambio Anómalo.
- **Anexo I:** Matriz de Coherencia entre Atributos Relacionados.
- **Anexo J:** Procedimiento de Firma Digital para Veterinarios.
- **Anexo K:** UML 2.5 Use Case Diagram Specification.
- **Anexo L:** HL7 FHIR R4 Specification.
- **Anexo M:** UCUM Specification.
- **Anexo N:** ISO 11784/11785 Standard.
- **Anexo O:** UELN Standard (WAHO).
- **Anexo P:** SENASA Resolución 211/2019.
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina.
- **Anexo R:** GDPR Art. 5, 7, 16, 20.
- **Anexo S:** Lista de Atributos Críticos para Notificación SENASA.
- **Anexo T:** Lista de Rangos Válidos por Raza y Edad.

---

<div align="center">
<i>馬 — "Caballo" — La integridad del historial de atributos es la base del cuidado clínico y la trazabilidad regulatoria del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene el diagrama de casos de uso del UC UMA-10. Acceso obligatorio para Product Owners, Business Analysts, Veterinarios, Legal Counsel y auditores.</i>
</div>