# 02_Use_Case_Diagram — Diagrama de Casos de Uso del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Casos de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** UML 2.5 Use Case Diagrams, PlantUML 1.2026.7, Mermaid 11.x, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16 y 20, WAHO Stud Book Rules, ISAG 2023 Panel  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Casos de Uso Principal (PlantUML)](#4-diagrama-de-casos-de-uso-principal-plantuml)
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

Este documento define el **Diagrama de Casos de Uso** y sus especificaciones detalladas para el caso de uso **UMA-11: Gestionar Genealogía y DNA**. A diferencia de los UCs anteriores (UMA-01/02 de creación de identidad, UMA-03 de regularización, UMA-04 de gestión CRUD de identificadores, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias, UMA-10 de gestión de atributos versionados), este UC se centra en la **gestión integral de genealogía equina y certificación genética mediante DNA**, con particularidades críticas:

1. **Genealogía completa**: Registro de padre, madre, abuelos, bisabuelos con validación de linaje.
2. **Certificación DNA**: Pruebas genéticas para verificación de parentesco y pureza de raza.
3. **Prevención de endogamia**: Cálculo de coeficiente de consanguinidad y alertas automáticas.
4. **Trazabilidad genética inmutable**: Historial de pruebas DNA con firmas PQC + LTV.
5. **Integración con laboratorios**: Conexión con laboratorios de genética equina certificados.
6. **Cumplimiento Stud Book**: Validación de genealogía según reglas de WAHO y stud books oficiales.
7. **Protección de datos genéticos**: Cumplimiento estricto de GDPR Art. 9 (datos biométricos/genéticos).
8. **Consentimiento explícito**: Autorización del propietario para pruebas de DNA con versionado.
9. **Interoperabilidad clínica**: Soporte para HL7 FHIR R4 Genomics (MolecularSequence).
10. **Prevención de fraude**: Certificación criptográfica de resultados de DNA.

### 1.2. Propósito

1. **Visualizar las interacciones** entre los actores humanos y el sistema HAYATE.
2. **Definir claramente los límites** del sistema y las dependencias de sistemas externos (UMA-06, UMA-15, UMA-17, WAHO, ISAG, SENASA, Laboratorios de DNA, HL7 FHIR).
3. **Documentar los flujos principales, alternativos y de excepción** para cada caso de uso con granularidad paso a paso.
4. **Establecer la base** para el diseño de dominio, modelos de datos y casos de prueba BDD.
5. **Garantizar la trazabilidad** desde requisitos de negocio hasta implementación técnica.
6. **Modelar la complejidad genética** inherente a la gestión de genealogía y DNA (árbol genealógico, marcadores ISAG, coeficiente de Wright).
7. **Documentar compliance** con GDPR Art. 9, WAHO Stud Book Rules, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics.

### 1.3. Alcance

Este documento cubre:
- ✅ Registro, consulta, actualización y certificación de genealogía del equino.
- ✅ Solicitud, procesamiento y certificación de pruebas de DNA.
- ✅ Validación de parentesco con marcadores genéticos ISAG.
- ✅ Cálculo automático de coeficiente de endogamia (algoritmo de Wright).
- ✅ Certificación de pureza de raza según reglas WAHO.
- ✅ Gestión de consentimientos explícitos para pruebas de DNA (GDPR Art. 9).
- ✅ Integración con UMA-06 (nacimiento), UMA-15 (perfil), UMA-17 (pasaporte).
- ✅ Integración con WAHO Stud Book, ISAG, SENASA, Laboratorios de DNA.
- ✅ Exportación de certificados en formatos estándar (PDF, JSON, HL7 FHIR Genomics).
- ✅ Registro histórico inmutable con firmas PQC + LTV en KIZUSHI.

### 1.4. No Alcance

- ❌ Creación inicial de equino (→ **UMA-01 / UMA-02**).
- ❌ Gestión de identificadores (→ **UMA-04**).
- ❌ Registro de nacimiento (→ **UMA-06**).
- ❌ Gestión multimedia (→ **UMA-08**).
- ❌ Gestión de nombres (→ **UMA-09**).
- ❌ Gestión de atributos versionados (→ **UMA-10**).
- ❌ Secuenciación completa de genoma (fuera de scope, requiere proyecto específico).
- ❌ Predicción de características fenotípicas (requiere ML avanzado).

### 1.5. Particularidades Únicas de UC11

| Particularidad | Descripción | Impacto en el Diseño |
|----------------|-------------|----------------------|
| **Datos genéticos sensibles** | GDPR Art. 9 aplica estrictamente | Cifrado AES-256-GCM + consentimiento explícito versionado |
| **Árbol genealógico jerárquico** | Padre, madre, abuelos, bisabuelos | Estructura de datos recursiva con validación de aciclicidad |
| **Marcadores ISAG** | Estándar internacional de genética | Validación contra panel ISAG 2023 |
| **Coeficiente de Wright** | Algoritmo de cálculo de endogamia | Implementación de algoritmo genético especializado |
| **Laboratorios externos** | Procesamiento de muestras de DNA | Integración con APIs de laboratorios certificados |
| **Certificación oficial** | WAHO Stud Book, SENASA | Validación con reglas externas y notificación regulatoria |
| **HL7 FHIR Genomics** | Recurso MolecularSequence | Conversión e intercambio de datos genómicos |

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
| **UC4** | **Nomenclatura Consistente** | Verbos en infinitivo para casos de uso (ej. "Registrar Genealogía"). |
| **UC5** | **Trazabilidad** | Cada caso de uso debe vincularse a uno o más Requisitos Funcionales (RF). |
| **UC6** | **Exhaustividad** | Todos los flujos alternativos y de excepción deben estar documentados paso a paso. |
| **UC7** | **Genetics-Aware** | Los casos de uso deben reflejar la naturaleza genética y genealógica del dominio. |
| **UC8** | **Clinical-Aware** | Los casos de uso deben reflejar el contexto clínico veterinario y genético. |
| **UC9** | **Regulatory-Aware** | Los casos de uso deben reflejar los requisitos de WAHO, ISAG, SENASA, GDPR Art. 9. |
| **UC10** | **Privacy-by-Design** | Los casos de uso deben integrar protección de datos genéticos desde el diseño. |

---

## 3. Actores del Sistema

### 3.1. Actores Primarios (Humanos)

| Actor | Descripción | Responsabilidades en UC11 | Frecuencia de Uso |
|-------|-------------|---------------------------|-------------------|
| **Veterinario** | Profesional médico que atiende al equino | Solicita pruebas de DNA, toma muestras, firma digitalmente tomas de muestra, valida resultados clínicos. | Media (semanal) |
| **Genetista** | Especialista en genética equina | Analiza resultados de DNA, valida parentesco, calcula coeficientes de endogamia, certifica pureza de raza, firma digitalmente validaciones. | Media (semanal) |
| **Coordinador de Santuario** | Gestor operativo del santuario | Registra genealogía, solicita pruebas de DNA, consulta certificados, gestiona consentimientos. | Alta (diaria) |
| **Propietario** | Dueño legal del equino | Consiente pruebas de DNA (GDPR Art. 9), consulta genealogía y certificados, exporta documentación para venta. | Media (semanal) |
| **Laboratorio de DNA** | Laboratorio certificado de genética equina | Procesa muestras de DNA, envía resultados certificados, mantiene estándares ISAG. | Alta (por muestra) |

### 3.2. Actores Secundarios (Sistemas Externos)

| Actor | Descripción | Rol en UC11 | Criticidad |
|-------|-------------|-------------|------------|
| **Validador de Genealogía** | Motor interno de reglas de negocio | Valida consistencia de linaje, calcula endogamia, verifica aciclicidad. | 🔴 Alta |
| **UMA-06 (Registro Nacimiento)** | Sistema de registro de nacimiento | Provee datos de nacimiento y parentesco inicial. | 🔴 Alta |
| **UMA-15 (Perfil Integral)** | Sistema de perfil consolidado | Recibe actualizaciones de genealogía y DNA para perfil integral. | 🔴 Alta |
| **UMA-17 (Pasaporte de Vida)** | Sistema de documentación oficial | Recibe certificaciones de DNA y genealogía para pasaporte. | 🔴 Alta |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada prueba de DNA y certificación. | 🔴 Alta |
| **WAHO Stud Book** | Sistema de stud book oficial | Valida genealogía según reglas WAHO, certifica pureza de raza. | 🔴 Alta |
| **ISAG** | International Society for Animal Genetics | Provee estándares de marcadores genéticos y validación de laboratorios. | 🟠 Media |
| **SENASA** | Sistema regulatorio externo | Recibe notificaciones de certificaciones de DNA. | 🟠 Media |
| **HL7 FHIR Genomics Server** | Sistema de intercambio clínico | Intercambia datos genómicos en formato MolecularSequence. | 🟠 Media |

### 3.3. Jerarquía de Actores (Generalización)

```
Usuario
├── Veterinario (firma digital, toma de muestras)
├── Genetista (firma digital, validación genética)
├── Coordinador (gestión operativa de genealogía)
└── Propietario (consentimiento, consulta, exportación)

Sistema Externo
├── Laboratorio de DNA (procesamiento de muestras)
├── Validador de Genealogía (motor interno)
├── UMA-06/15/17 (sistemas HAYATE)
├── KIZUSHI (audit inmutable)
├── WAHO Stud Book (reglas genealógicas)
├── ISAG (estándares genéticos)
├── SENASA (regulador)
└── HL7 FHIR Genomics Server (intercambio clínico)
```

---

## 4. Diagrama de Casos de Uso Principal (PlantUML)

### 4.1. Diagrama UML Completo

```plantuml
@startuml UC11_Use_Case_Diagram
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

title Diagrama de Casos de Uso - UC11: Gestionar Genealogia y DNA\nSistema HAYATE - Motor UMA (馬)\n\n

' ===== ACTORES PRIMARIOS =====
actor "Veterinario\n(Humano - Firma Digital)" as Veterinario
actor "Genetista\n(Humano - Firma Digital)" as Genetista
actor "Coordinador de\nSantuario (Humano)" as Coordinador
actor "Propietario\n(Humano - Consentimiento)" as Propietario
actor "Laboratorio de DNA\n(Humano/Sistema)" as Laboratorio

' ===== ACTORES SECUNDARIOS =====
actor "Validador de\nGenealogia (Sistema)" as Validador <<system>>
actor "UMA-06\nRegistro Nacimiento" as UMA06 <<system>>
actor "UMA-15\nPerfil Integral" as UMA15 <<system>>
actor "UMA-17\nPasaporte de Vida" as UMA17 <<system>>
actor "KIZUSHI\nAudit + PQC + LTV" as KIZUSHI <<system>>
actor "WAHO\nStud Book" as WAHO <<system>>
actor "ISAG\nGenetic Standards" as ISAG <<system>>
actor "SENASA\nRegulador" as SENASA <<system>>
actor "HL7 FHIR\nGenomics Server" as HL7 <<system>>

' ===== LÍMITE DEL SISTEMA =====
rectangle "Sistema HAYATE - UC11: Gestionar Genealogia y DNA" as Sistema {

    ' ===== CASOS DE USO PRINCIPALES =====
    usecase "UC11.1: Registrar\nGenealogia" as UC11_1
    usecase "UC11.2: Solicitar\nPrueba DNA" as UC11_2
    usecase "UC11.3: Validar\nParentesco DNA" as UC11_3
    usecase "UC11.4: Calcular\nCoeficiente Endogamia" as UC11_4
    usecase "UC11.5: Certificar\nPureza de Raza" as UC11_5
    usecase "UC11.6: Consultar\nCertificado DNA" as UC11_6
    usecase "UC11.7: Exportar\nDocumentacion Genetica" as UC11_7
    usecase "UC11.8: Gestionar\nConsentimientos DNA" as UC11_8

    ' ===== CASOS DE USO DE SOPORTE =====
    usecase "UC11.9: Validar Consistencia\nGenealogica" as UC11_9
    usecase "UC11.10: Validar Resultado\nDNA (ISAG)" as UC11_10
    usecase "UC11.11: Cifrar Datos\nGeneticos" as UC11_11
    usecase "UC11.12: Registrar\nConsentimiento" as UC11_12
    usecase "UC11.13: Sellar con\nPQC + LTV" as UC11_13
    usecase "UC11.14: Sincronizar con\nUMA-15" as UC11_14
    usecase "UC11.15: Sincronizar con\nUMA-17" as UC11_15
    usecase "UC11.16: Notificar a\nSENASA" as UC11_16
    usecase "UC11.17: Validar con\nWAHO Stud Book" as UC11_17
    usecase "UC11.18: Detectar\nEndogamia Alta" as UC11_18
    usecase "UC11.19: Detectar\nInconsistencia Parentesco" as UC11_19
    usecase "UC11.20: Intercambiar\nHL7 FHIR Genomics" as UC11_20
    usecase "UC11.21: Fallback de\nSincronizacion" as UC11_21
}

' ===== RELACIONES PRINCIPALES (ACTORES → CASOS DE USO) =====
Veterinario --> UC11_1 : Registra genealogia\nclinica
Veterinario --> UC11_2 : Solicita prueba DNA\ncon firma
Veterinario --> UC11_3 : Valida parentesco\ncon DNA
Veterinario --> UC11_6 : Consulta certificado\nDNA
Veterinario --> UC11_7 : Exporta documentacion\ngenetica

Genetista --> UC11_3 : Valida parentesco\ngenetico
Genetista --> UC11_4 : Calcula endogamia\ncon Wright
Genetista --> UC11_5 : Certifica pureza\nde raza
Genetista --> UC11_6 : Consulta certificado\nDNA
Genetista --> UC11_7 : Exporta documentacion\ngenetica

Coordinador --> UC11_1 : Registra genealogia\noperativa
Coordinador --> UC11_2 : Solicita prueba DNA
Coordinador --> UC11_6 : Consulta certificado
Coordinador --> UC11_7 : Exporta documentacion
Coordinador --> UC11_8 : Gestiona consentimientos

Propietario --> UC11_6 : Consulta certificado
Propietario --> UC11_7 : Exporta documentacion\n(DSAR)
Propietario --> UC11_8 : Otorga consentimiento\nDNA

Laboratorio --> UC11_2 : Procesa muestra DNA
Laboratorio --> UC11_3 : Envía resultado DNA

' ===== RELACIONES <<include>> (OBLIGATORIAS) =====
UC11_1 ..> UC11_9 : <<include>>
UC11_1 ..> UC11_12 : <<include>>
UC11_1 ..> UC11_13 : <<include>>
UC11_1 ..> UC11_14 : <<include>>
UC11_1 ..> UC11_15 : <<include>>

UC11_2 ..> UC11_11 : <<include>>
UC11_2 ..> UC11_12 : <<include>>
UC11_2 ..> UC11_13 : <<include>>

UC11_3 ..> UC11_10 : <<include>>
UC11_3 ..> UC11_13 : <<include>>
UC11_3 ..> UC11_14 : <<include>>
UC11_3 ..> UC11_15 : <<include>>

UC11_4 ..> UC11_9 : <<include>>
UC11_4 ..> UC11_18 : <<include>>

UC11_5 ..> UC11_10 : <<include>>
UC11_5 ..> UC11_17 : <<include>>
UC11_5 ..> UC11_13 : <<include>>
UC11_5 ..> UC11_16 : <<include>>

UC11_6 ..> UC11_13 : <<include>>
UC11_7 ..> UC11_20 : <<include>>
UC11_7 ..> UC11_13 : <<include>>

UC11_8 ..> UC11_12 : <<include>>
UC11_8 ..> UC11_13 : <<include>>

' ===== RELACIONES <<extend>> (CONDICIONALES) =====
UC11_1 ..> UC11_18 : <<extend>>\n[endogamia > umbral]
UC11_1 ..> UC11_19 : <<extend>>\n[inconsistencia detectada]

UC11_3 ..> UC11_19 : <<extend>>\n[concordancia < 95%]

UC11_4 ..> UC11_18 : <<extend>>\n[coeficiente > 6.25%]

UC11_5 ..> UC11_19 : <<extend>>\n[pureza no confirmada]

UC11_14 ..> UC11_21 : <<extend>>\n[UMA-15 no disponible]
UC11_15 ..> UC11_21 : <<extend>>\n[UMA-17 no disponible]
UC11_16 ..> UC11_21 : <<extend>>\n[SENASA no disponible]
UC11_17 ..> UC11_21 : <<extend>>\n[WAHO no disponible]

' ===== RELACIONES <<invoke>> (INVOCACIONES A SISTEMAS EXTERNOS) =====
UC11_9 ..> Validador : <<invoke>>
UC11_10 ..> ISAG : <<invoke>>
UC11_11 ..> KIZUSHI : <<invoke>>
UC11_12 ..> KIZUSHI : <<invoke>>
UC11_13 ..> KIZUSHI : <<invoke>>
UC11_14 ..> UMA15 : <<invoke>>
UC11_15 ..> UMA17 : <<invoke>>
UC11_16 ..> SENASA : <<invoke>>
UC11_17 ..> WAHO : <<invoke>>
UC11_20 ..> HL7 : <<invoke>>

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

note right of UC11_1
  **Caso de Uso Central:**
  Registrar genealogia completa
  con padre, madre, abuelos.
  Requiere validacion de
  consistencia y consentimiento.
end note

note right of UC11_2
  **Prueba de DNA:**
  Requiere consentimiento
  explicito del propietario
  (GDPR Art. 9) y firma
  digital del Veterinario.
end note

note right of UC11_4
  **Coeficiente de Wright:**
  Calculo automatico de
  endogamia con alertas
  configurables (> 6.25%).
end note

note right of UC11_13
  **Certificacion PQC + LTV:**
  Cada operacion critica se
  sella con firma post-cuantica
  y Long-Term Validation
  para validez legal 20+ anos.
end note

note right of UC11_11
  **Cifrado AES-256-GCM:**
  Datos geneticos sensibles
  cifrados en reposo y
  transito (GDPR Art. 9).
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

1. **Cinco actores humanos** (Veterinario, Genetista, Coordinador, Propietario, Laboratorio) interactúan con el sistema a través de casos de uso principales.
2. **Nueve sistemas externos** (Validador, UMA-06, UMA-15, UMA-17, KIZUSHI, WAHO, ISAG, SENASA, HL7) son invocados por los casos de uso de soporte.
3. **Los casos de uso de soporte** (UC11.9 a UC11.21) son reutilizados por múltiples casos de uso principales mediante relaciones `<<include>>`, garantizando consistencia en validación, cifrado, auditoría y sincronización.
4. **El límite del sistema** encapsula toda la lógica de negocio de UC11, dejando claramente fuera a los actores y sistemas externos.
5. **Las relaciones `<<extend>>`** modelan comportamientos condicionales (ej: alerta de endogamia solo cuando coeficiente > 6.25%, fallback solo cuando sistema externo no responde).
6. **GDPR Art. 9** está integrado en múltiples casos de uso (UC11.2, UC11.8, UC11.11, UC11.12) reflejando la naturaleza sensible de los datos genéticos.

---

## 5. Especificación Detallada de Casos de Uso

### 5.1. UC11.1: Registrar Genealogía

**Descripción:** Permite al Veterinario o Coordinador registrar la genealogía completa de un equino (padre, madre, abuelos paternos y maternos), con validación de consistencia y consentimiento.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.1 |
| **Actor Primario** | Veterinario (genealogía clínica), Coordinador (genealogía operativa) |
| **Actores Secundarios** | Validador de Genealogía, KIZUSHI, UMA-06, UMA-15, UMA-17 |
| **Precondiciones** | 1. El actor está autenticado. <br> 2. El equino existe y está activo en el sistema. <br> 3. Los padres declarados existen en el sistema (si aplica). <br> 4. El propietario ha dado consentimiento para registro de genealogía. |
| **Postcondiciones** | 1. La genealogía se registra con estructura jerárquica completa. <br> 2. Se valida consistencia de linaje (no ciclos, no padres duplicados). <br> 3. Se calcula coeficiente de endogamia preliminar. <br> 4. Se registra en audit trail inmutable con firma PQC + LTV. <br> 5. Se sincroniza con UMA-15 y UMA-17. <br> 6. Si se detecta endogamia alta, se genera alerta. |
| **Flujo Principal** | 1. El actor selecciona el equino. <br> 2. El sistema muestra formulario de genealogía. <br> 3. El actor ingresa datos de padre, madre, abuelos. <br> 4. El sistema incluye "Validar Consistencia Genealógica" (UC11.9). <br> 5. El sistema incluye "Registrar Consentimiento" (UC11.12). <br> 6. El sistema calcula coeficiente de endogamia preliminar. <br> 7. Si endogamia > umbral: incluye "Detectar Endogamia Alta" (UC11.18). <br> 8. Si inconsistencia detectada: incluye "Detectar Inconsistencia Parentesco" (UC11.19). <br> 9. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 10. El sistema incluye "Sincronizar con UMA-15" (UC11.14). <br> 11. El sistema incluye "Sincronizar con UMA-17" (UC11.15). <br> 12. El sistema confirma el registro exitoso. |
| **Flujo Alternativo A** | 6a. Se detecta endogamia > 6.25%: <br> 6a1. El sistema incluye "Detectar Endogamia Alta" (UC11.18). <br> 6a2. El sistema genera alerta al Veterinario y Genetista. <br> 6a3. El sistema notifica al Propietario. |
| **Flujo Alternativo B** | 7a. Se detecta inconsistencia de parentesco: <br> 7a1. El sistema incluye "Detectar Inconsistencia Parentesco" (UC11.19). <br> 7a2. El sistema genera alerta al Genetista. <br> 7a3. El Genetista revisa y decide corregir o rechazar. |
| **Flujo de Excepción A** | 4a. La genealogía tiene ciclos (equino es su propio ancestro): <br> 4a1. El sistema rechaza el registro. <br> 4a2. El sistema muestra error específico. <br> 4a3. El actor corrige la genealogía. |
| **Flujo de Excepción B** | 5a. El consentimiento no es válido o está expirado: <br> 5a1. El sistema rechaza el registro. <br> 5a2. El sistema solicita renovar consentimiento. |
| **Reglas de Negocio** | BR-UMA-11-001, BR-UMA-11-002, BR-UMA-11-003, BR-UMA-11-004, BR-UMA-11-005, BR-UMA-11-013, BR-UMA-11-014 |

### 5.2. UC11.2: Solicitar Prueba de DNA

**Descripción:** Permite al Veterinario o Coordinador solicitar una prueba de DNA para un equino, con consentimiento explícito del propietario y firma digital del Veterinario.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.2 |
| **Actor Primario** | Veterinario (solicitud clínica), Coordinador (solicitud operativa) |
| **Actores Secundarios** | KIZUSHI, Laboratorio de DNA, Propietario |
| **Precondiciones** | 1. El actor está autenticado. <br> 2. El equino existe y está activo. <br> 3. El propietario ha dado consentimiento explícito para prueba de DNA (GDPR Art. 9). <br> 4. El laboratorio está certificado y autorizado. |
| **Postcondiciones** | 1. Se genera orden formal de prueba de DNA. <br> 2. Se registra consentimiento en audit trail. <br> 3. Se cifran datos genéticos con AES-256-GCM. <br> 4. Se sella la solicitud con PQC + LTV. <br> 5. Se notifica al laboratorio para procesamiento. |
| **Flujo Principal** | 1. El actor selecciona el equino y tipo de prueba (Parentesco, Pureza, Enfermedad). <br> 2. El sistema muestra formulario de solicitud. <br> 3. El actor ingresa datos de la muestra. <br> 4. El Veterinario firma digitalmente la toma de muestra. <br> 5. El sistema incluye "Cifrar Datos Genéticos" (UC11.11). <br> 6. El sistema incluye "Registrar Consentimiento" (UC11.12). <br> 7. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 8. El sistema genera orden de prueba. <br> 9. El sistema notifica al laboratorio. <br> 10. El sistema confirma la solicitud. |
| **Flujo de Excepción A** | 3a. El consentimiento no es válido: <br> 3a1. El sistema rechaza la solicitud. <br> 3a2. El sistema solicita renovar consentimiento. |
| **Flujo de Excepción B** | 4a. La firma digital del Veterinario no es válida: <br> 4a1. El sistema rechaza la solicitud. <br> 4a2. El sistema loguea intento en audit trail. |
| **Reglas de Negocio** | BR-UMA-11-006, BR-UMA-11-007, BR-UMA-11-023, BR-UMA-11-024 |

### 5.3. UC11.3: Validar Parentesco con DNA

**Descripción:** Permite al Veterinario o Genetista validar el parentesco declarado de un equino comparando marcadores genéticos con los de los padres declarados.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.3 |
| **Actor Primario** | Veterinario, Genetista |
| **Actores Secundarios** | Laboratorio de DNA, ISAG, KIZUSHI, UMA-15, UMA-17 |
| **Precondiciones** | 1. Existe prueba de DNA completada para el equino y padres declarados. <br> 2. El laboratorio está certificado. <br> 3. Los resultados cumplen estándares ISAG. |
| **Postcondiciones** | 1. Se calcula concordancia genética. <br> 2. Si concordancia >= 95%: parentesco validado. <br> 3. Si concordancia < 95%: se genera alerta de inconsistencia. <br> 4. Se registra validación en audit trail. <br> 5. Se sincroniza con UMA-15 y UMA-17. |
| **Flujo Principal** | 1. El actor selecciona la prueba de DNA. <br> 2. El sistema obtiene resultados del laboratorio. <br> 3. El sistema incluye "Validar Resultado DNA (ISAG)" (UC11.10). <br> 4. El sistema calcula concordancia genética. <br> 5. Si concordancia >= 95%: <br> 5a1. El sistema valida parentesco. <br> 5a2. El sistema actualiza genealogía. <br> 6. Si concordancia < 95%: <br> 6a1. El sistema incluye "Detectar Inconsistencia Parentesco" (UC11.19). <br> 6a2. El Genetista revisa y decide acción. <br> 7. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 8. El sistema incluye "Sincronizar con UMA-15" (UC11.14). <br> 9. El sistema incluye "Sincronizar con UMA-17" (UC11.15). <br> 10. El sistema confirma la validación. |
| **Flujo Alternativo A** | 5a. Concordancia entre 90-95%: <br> 5a1. El sistema marca como "validación pendiente". <br> 5a2. El Genetista revisa manualmente. |
| **Flujo de Excepción A** | 3a. Los resultados no cumplen estándares ISAG: <br> 3a1. El sistema rechaza la validación. <br> 3a2. El sistema solicita nueva prueba. |
| **Reglas de Negocio** | BR-UMA-11-011, BR-UMA-11-012 |

### 5.4. UC11.4: Calcular Coeficiente de Endogamia

**Descripción:** Permite al Genetista calcular automáticamente el coeficiente de consanguinidad de un equino usando el algoritmo de Wright, con alertas configurables.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.4 |
| **Actor Primario** | Genetista |
| **Actores Secundarios** | Validador de Genealogía, KIZUSHI |
| **Precondiciones** | 1. Existe genealogía registrada hasta nivel de bisabuelos. <br> 2. El Genetista está autenticado. |
| **Postcondiciones** | 1. Se calcula coeficiente de endogamia. <br> 2. Si coeficiente > 6.25%: se genera alerta. <br> 3. Si coeficiente > 25%: se bloquea registro automáticamente. <br> 4. Se registra cálculo en audit trail. |
| **Flujo Principal** | 1. El Genetista selecciona el equino. <br> 2. El sistema incluye "Validar Consistencia Genealógica" (UC11.9). <br> 3. El sistema ejecuta algoritmo de Wright. <br> 4. El sistema calcula coeficiente de endogamia. <br> 5. Si coeficiente > umbral configurado: <br> 5a1. El sistema incluye "Detectar Endogamia Alta" (UC11.18). <br> 5a2. El sistema genera alerta al Veterinario y Genetista. <br> 5a3. El sistema notifica al Propietario. <br> 6. El sistema registra cálculo en audit trail. <br> 7. El sistema confirma el cálculo. |
| **Flujo Alternativo A** | 5a. Coeficiente > 25% (endogamia crítica): <br> 5a1. El sistema bloquea registro automáticamente. <br> 5a2. El sistema genera alerta crítica. <br> 5a3. Requiere justificación especial del Genetista para aprobar. |
| **Reglas de Negocio** | BR-UMA-11-013, BR-UMA-11-014 |

### 5.5. UC11.5: Certificar Pureza de Raza

**Descripción:** Permite al Genetista certificar que un equino cumple los requisitos de pureza de raza según reglas de WAHO Stud Book, con evidencia de DNA.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.5 |
| **Actor Primario** | Genetista |
| **Actores Secundarios** | WAHO Stud Book, ISAG, KIZUSHI, SENASA |
| **Precondiciones** | 1. Existe genealogía completa registrada. <br> 2. Existe prueba de DNA validada. <br> 3. El Genetista está autenticado con firma digital. |
| **Postcondiciones** | 1. Se valida genealogía según reglas WAHO. <br> 2. Se valida DNA según estándares ISAG. <br> 3. Se genera certificado de pureza de raza. <br> 4. Se sella certificado con PQC + LTV. <br> 5. Se notifica a SENASA (si aplica). |
| **Flujo Principal** | 1. El Genetista selecciona el equino. <br> 2. El sistema incluye "Validar Resultado DNA (ISAG)" (UC11.10). <br> 3. El sistema incluye "Validar con WAHO Stud Book" (UC11.17). <br> 4. Si genealogía y DNA cumplen requisitos: <br> 4a1. El Genetista firma digitalmente la certificación. <br> 4a2. El sistema genera certificado de pureza de raza. <br> 4a3. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 4a4. El sistema incluye "Notificar a SENASA" (UC11.16). <br> 5. Si no cumplen requisitos: <br> 5a1. El sistema incluye "Detectar Inconsistencia Parentesco" (UC11.19). <br> 5a2. El Genetista decide acción. <br> 6. El sistema confirma la certificación. |
| **Flujo de Excepción A** | 3a. WAHO no disponible: <br> 3a1. El sistema activa fallback (UC11.21). <br> 3a2. El sistema marca certificación como "pendiente de validación WAHO". |
| **Reglas de Negocio** | BR-UMA-11-021, BR-UMA-11-022 |

### 5.6. UC11.6: Consultar Certificado de DNA

**Descripción:** Permite a cualquier actor autorizado consultar el certificado de DNA de un equino, incluyendo historial completo de pruebas.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.6 |
| **Actor Primario** | Veterinario, Genetista, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de lectura sobre el equino. |
| **Postcondiciones** | 1. Se muestra el certificado de DNA con todos sus metadatos. <br> 2. Se verifica integridad de firmas PQC. |
| **Flujo Principal** | 1. El usuario selecciona el equino. <br> 2. El usuario solicita "Ver Certificado de DNA". <br> 3. El sistema valida permisos de lectura. <br> 4. El sistema recupera el certificado de DNA. <br> 5. El sistema verifica integridad de firmas PQC de cada prueba. <br> 6. El sistema muestra el certificado con: <br> &nbsp;&nbsp;&nbsp;- Datos del equino <br> &nbsp;&nbsp;&nbsp;- Resultados de pruebas de DNA <br> &nbsp;&nbsp;&nbsp;- Concordancia genética <br> &nbsp;&nbsp;&nbsp;- Coeficiente de endogamia <br> &nbsp;&nbsp;&nbsp;- Certificación de pureza de raza <br> &nbsp;&nbsp;&nbsp;- Firmas PQC + LTV <br> &nbsp;&nbsp;&nbsp;- Historial de pruebas |
| **Flujo de Excepción A** | 5a. Firma PQC inválida en alguna prueba: <br> 5a1. El sistema muestra advertencia: "Integridad comprometida en prueba X". <br> 5a2. El sistema alerta al equipo de seguridad. |
| **Reglas de Negocio** | BR-UMA-11-017, BR-UMA-11-020 |

### 5.7. UC11.7: Exportar Documentación Genética

**Descripción:** Permite exportar la documentación genética completa (genealogía, certificados de DNA, pureza de raza) en formatos estándar (PDF, JSON, HL7 FHIR Genomics).

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.7 |
| **Actor Primario** | Veterinario, Genetista, Coordinador, Propietario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de exportación. |
| **Postcondiciones** | 1. Se genera archivo descargable en el formato solicitado. <br> 2. Se registra exportación en audit trail. |
| **Flujo Principal** | 1. El usuario selecciona el equino. <br> 2. El usuario selecciona formato (PDF, JSON, HL7 FHIR Genomics). <br> 3. El usuario selecciona rango de documentación (opcional). <br> 4. El sistema incluye "Intercambiar HL7 FHIR Genomics" (UC11.20) si aplica. <br> 5. El sistema recupera documentación genética. <br> 6. El sistema verifica integridad de firmas PQC. <br> 7. El sistema genera archivo en formato solicitado. <br> 8. El sistema retorna archivo descargable. <br> 9. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 10. El sistema registra exportación en audit trail. |
| **Flujo Alternativo A** | 2a. Formato PDF: <br> 2a1. El sistema genera PDF con árbol genealógico visual, certificados y firmas PQC visibles. |
| **Flujo Alternativo B** | 2b. Formato JSON: <br> 2b1. El sistema genera JSON estructurado con toda la documentación genética. |
| **Flujo Alternativo C** | 2c. Formato HL7 FHIR Genomics: <br> 2c1. El sistema genera bundle FHIR con recursos MolecularSequence para cada prueba de DNA. |
| **Reglas de Negocio** | BR-UMA-11-019, BR-UMA-11-030 |

### 5.8. UC11.8: Gestionar Consentimientos de DNA

**Descripción:** Permite al Propietario otorgar, renovar o revocar consentimiento explícito para pruebas de DNA, con versionado y trazabilidad completa (GDPR Art. 9).

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.8 |
| **Actor Primario** | Propietario |
| **Actores Secundarios** | KIZUSHI |
| **Precondiciones** | 1. El Propietario está autenticado. <br> 2. El Propietario tiene relación verificada con el equino. |
| **Postcondiciones** | 1. Se registra consentimiento versionado. <br> 2. Se sella consentimiento con PQC + LTV. <br> 3. Se notifica a actores relevantes. |
| **Flujo Principal** | 1. El Propietario selecciona el equino. <br> 2. El sistema muestra estado actual de consentimiento. <br> 3. El Propietario selecciona acción (otorgar, renovar, revocar). <br> 4. El sistema incluye "Registrar Consentimiento" (UC11.12). <br> 5. El sistema incluye "Sellar con PQC + LTV" (UC11.13). <br> 6. El sistema confirma la acción. |
| **Flujo de Excepción A** | 3a. El Propietario intenta revocar consentimiento con pruebas en curso: <br> 3a1. El sistema advierte sobre implicaciones. <br> 3a2. El Propietario confirma revocación. <br> 3a3. El sistema cancela pruebas en curso. |
| **Reglas de Negocio** | BR-UMA-11-023, BR-UMA-11-024 |

### 5.9. UC11.9: Validar Consistencia Genealógica (Soporte)

**Descripción:** Motor interno que valida automáticamente la consistencia de la genealogía (aciclicidad, no duplicados, existencia de padres).

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.9 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | Validador de Genealogía |
| **Entrada** | Genealogía a validar |
| **Salida** | Resultado de validación (válido/inválido + lista de errores) |
| **Reglas Validadas** | BR-UMA-11-001 (no ciclos), BR-UMA-11-002 (padres únicos), BR-UMA-11-003 (existencia de padres) |
| **SLA** | < 100ms (p95) |

### 5.10. UC11.10: Validar Resultado de DNA (ISAG) (Soporte)

**Descripción:** Valida que los resultados de DNA cumplan con los estándares del panel ISAG 2023.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.10 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | ISAG |
| **Entrada** | Resultado de DNA |
| **Salida** | Resultado de validación (cumple ISAG / no cumple) |
| **Reglas Validadas** | BR-UMA-11-009, BR-UMA-11-010 |
| **SLA** | < 200ms (p95) |

### 5.11. UC11.11: Cifrar Datos Genéticos (Soporte)

**Descripción:** Cifra datos genéticos sensibles con AES-256-GCM para cumplir GDPR Art. 9.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.11 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Datos genéticos en texto plano |
| **Salida** | Datos genéticos cifrados |
| **Algoritmo** | AES-256-GCM |
| **SLA** | < 100ms (p95) |

### 5.12. UC11.12: Registrar Consentimiento (Soporte)

**Descripción:** Registra consentimiento explícito del propietario para pruebas de DNA, con versionado.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.12 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Datos del consentimiento (propietario, equino, tipo, fecha) |
| **Salida** | Consentimiento registrado con versión |
| **SLA** | < 200ms (p95) |

### 5.13. UC11.13: Sellar con PQC + LTV (Soporte)

**Descripción:** Sella eventos con criptografía post-cuántica y Long-Term Validation.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.13 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Eventos a sellar |
| **Salida** | Firmas PQC + LTV Archives |
| **Algoritmos** | SHA-512 + Ed25519 + ML-DSA-65 + RFC 3161 timestamp + RFC 3126 LTV |
| **SLA** | < 500ms (p95) |

### 5.14. UC11.14: Sincronizar con UMA-15 (Soporte)

**Descripción:** Sincroniza genealogía y DNA con el perfil integral.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.14 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | UMA-15 |
| **Entrada** | Datos de genealogía/DNA actualizados |
| **Salida** | Confirmación de sincronización |
| **Timeout** | 500ms |
| **Fallback** | Si falla → buffer + retry (UC11.21) |
| **Reglas** | BR-UMA-11-025, BR-UMA-11-026 |

### 5.15. UC11.15: Sincronizar con UMA-17 (Soporte)

**Descripción:** Sincroniza certificaciones de DNA con el pasaporte de vida.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.15 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | UMA-17 |
| **Entrada** | Certificaciones de DNA |
| **Salida** | Confirmación de sincronización |
| **Timeout** | 500ms |
| **Fallback** | Si falla → buffer + retry (UC11.21) |
| **Reglas** | BR-UMA-11-025, BR-UMA-11-026 |

### 5.16. UC11.16: Notificar a SENASA (Soporte - Extend)

**Descripción:** Notifica a SENASA certificaciones de DNA oficiales.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.16 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | SENASA |
| **Condición** | Solo si la certificación es oficial |
| **Entrada** | Datos de la certificación |
| **Salida** | Confirmación de notificación |
| **Timeout** | 2000ms |
| **Fallback** | Si falla → notificación diferida con reintento |
| **Reglas** | SENASA Res. 211/2019 |

### 5.17. UC11.17: Validar con WAHO Stud Book (Soporte)

**Descripción:** Valida genealogía según reglas de WAHO Stud Book.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.17 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | WAHO Stud Book |
| **Entrada** | Genealogía a validar |
| **Salida** | Resultado de validación WAHO |
| **Timeout** | 1000ms |
| **Fallback** | Si falla → validación local con reglas cacheadas |
| **Reglas** | WAHO Stud Book Rules |

### 5.18. UC11.18: Detectar Endogamia Alta (Soporte - Extend)

**Descripción:** Detecta cuando el coeficiente de endogamia excede umbrales configurables.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.18 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | Validador de Genealogía |
| **Condición** | Solo si coeficiente > umbral configurado (default 6.25%) |
| **Salida** | Alerta de endogamia generada |
| **Reglas** | BR-UMA-11-013, BR-UMA-11-014 |

### 5.19. UC11.19: Detectar Inconsistencia de Parentesco (Soporte - Extend)

**Descripción:** Detecta inconsistencias entre genealogía declarada y resultados de DNA.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.19 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Actor Secundario** | Validador de Genealogía |
| **Condición** | Solo si concordancia genética < 95% |
| **Salida** | Alerta de inconsistencia generada |
| **Reglas** | BR-UMA-11-011, BR-UMA-11-012 |

### 5.20. UC11.20: Intercambiar HL7 FHIR Genomics (Soporte)

**Descripción:** Intercambio de datos genómicos en formato HL7 FHIR R4 MolecularSequence.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.20 |
| **Tipo** | Caso de Uso de Soporte |
| **Actor Secundario** | HL7 FHIR Genomics Server |
| **Entrada/Salida** | Bundle FHIR con recursos MolecularSequence |
| **Estándar** | HL7 FHIR R4 Genomics |
| **Reglas** | RNF-011 |

### 5.21. UC11.21: Fallback de Sincronización (Soporte - Extend)

**Descripción:** Maneja fallos de sincronización con UMA-15/17, SENASA, WAHO.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC11.21 |
| **Tipo** | Caso de Uso de Soporte (`<<extend>>`) |
| **Condición** | Solo si sistema externo no responde |
| **Estrategia** | Buffer local + reintento con backoff exponencial (1min, 5min, 15min, 1h, 6h) + reconciliación periódica |
| **Reglas** | BR-UMA-11-026 |

---

## 6. Relaciones entre Casos de Uso

### 6.1. Relaciones `<<include>>` (Obligatorias)

| Caso de Uso Base | Caso de Uso Incluido | Justificación |
|------------------|----------------------|---------------|
| UC11.1 (Registrar Genealogía) | UC11.9 (Validar Consistencia) | Toda genealogía debe validar consistencia. |
| UC11.1 (Registrar Genealogía) | UC11.12 (Registrar Consentimiento) | Toda genealogía requiere consentimiento. |
| UC11.1 (Registrar Genealogía) | UC11.13 (Sellar PQC) | Toda genealogía debe sellarse. |
| UC11.1 (Registrar Genealogía) | UC11.14 (Sincronizar UMA-15) | Toda genealogía se sincroniza con perfil. |
| UC11.1 (Registrar Genealogía) | UC11.15 (Sincronizar UMA-17) | Toda genealogía se sincroniza con pasaporte. |
| UC11.2 (Solicitar Prueba DNA) | UC11.11 (Cifrar Datos Genéticos) | Datos genéticos deben cifrarse. |
| UC11.2 (Solicitar Prueba DNA) | UC11.12 (Registrar Consentimiento) | Prueba DNA requiere consentimiento. |
| UC11.2 (Solicitar Prueba DNA) | UC11.13 (Sellar PQC) | Solicitud debe sellarse. |
| UC11.3 (Validar Parentesco) | UC11.10 (Validar ISAG) | Resultado DNA debe cumplir ISAG. |
| UC11.3 (Validar Parentesco) | UC11.13 (Sellar PQC) | Validación debe sellarse. |
| UC11.3 (Validar Parentesco) | UC11.14 (Sincronizar UMA-15) | Validación se sincroniza con perfil. |
| UC11.3 (Validar Parentesco) | UC11.15 (Sincronizar UMA-17) | Validación se sincroniza con pasaporte. |
| UC11.4 (Calcular Endogamia) | UC11.9 (Validar Consistencia) | Endogamia requiere genealogía válida. |
| UC11.4 (Calcular Endogamia) | UC11.18 (Detectar Endogamia Alta) | Si coeficiente > umbral. |
| UC11.5 (Certificar Pureza) | UC11.10 (Validar ISAG) | Certificación requiere DNA válido. |
| UC11.5 (Certificar Pureza) | UC11.17 (Validar WAHO) | Certificación requiere validación WAHO. |
| UC11.5 (Certificar Pureza) | UC11.13 (Sellar PQC) | Certificación debe sellarse. |
| UC11.5 (Certificar Pureza) | UC11.16 (Notificar SENASA) | Certificación oficial notifica SENASA. |
| UC11.6 (Consultar Certificado) | UC11.13 (Sellar PQC) | Consulta audita sellado. |
| UC11.7 (Exportar Documentación) | UC11.20 (Intercambiar HL7) | Exportación FHIR requiere intercambio. |
| UC11.7 (Exportar Documentación) | UC11.13 (Sellar PQC) | Exportación debe sellarse. |
| UC11.8 (Gestionar Consentimientos) | UC11.12 (Registrar Consentimiento) | Gestión requiere registro. |
| UC11.8 (Gestionar Consentimientos) | UC11.13 (Sellar PQC) | Consentimiento debe sellarse. |

### 6.2. Relaciones `<<extend>>` (Condicionales)

| Caso de Uso Base | Punto de Extensión | Caso de Uso Extensor | Condición |
|------------------|--------------------|----------------------|-----------|
| UC11.1 (Registrar Genealogía) | Después de registrar | UC11.18 (Detectar Endogamia Alta) | Si coeficiente > umbral. |
| UC11.1 (Registrar Genealogía) | Después de registrar | UC11.19 (Detectar Inconsistencia) | Si inconsistencia detectada. |
| UC11.3 (Validar Parentesco) | Después de validar | UC11.19 (Detectar Inconsistencia) | Si concordancia < 95%. |
| UC11.4 (Calcular Endogamia) | Después de calcular | UC11.18 (Detectar Endogamia Alta) | Si coeficiente > 6.25%. |
| UC11.5 (Certificar Pureza) | Después de certificar | UC11.19 (Detectar Inconsistencia) | Si pureza no confirmada. |
| UC11.14 (Sincronizar UMA-15) | Al fallar sincronización | UC11.21 (Fallback) | Si UMA-15 no responde. |
| UC11.15 (Sincronizar UMA-17) | Al fallar sincronización | UC11.21 (Fallback) | Si UMA-17 no responde. |
| UC11.16 (Notificar SENASA) | Al fallar notificación | UC11.21 (Fallback) | Si SENASA no responde. |
| UC11.17 (Validar WAHO) | Al fallar validación | UC11.21 (Fallback) | Si WAHO no responde. |

### 6.3. Diagrama de Relaciones Detallado (Mermaid)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    %% Casos de Uso Principales
    UC01(["UC11.1: Registrar Genealogia"])
    UC02(["UC11.2: Solicitar Prueba DNA"])
    UC03(["UC11.3: Validar Parentesco DNA"])
    UC04(["UC11.4: Calcular Endogamia"])
    UC05(["UC11.5: Certificar Pureza Raza"])
    UC06(["UC11.6: Consultar Certificado"])
    UC07(["UC11.7: Exportar Documentacion"])
    UC08(["UC11.8: Gestionar Consentimientos"])
    
    %% Casos de Uso de Soporte
    UC09(["UC11.9: Validar Consistencia"])
    UC10(["UC11.10: Validar ISAG"])
    UC11(["UC11.11: Cifrar Datos Geneticos"])
    UC12(["UC11.12: Registrar Consentimiento"])
    UC13(["UC11.13: Sellar PQC+LTV"])
    UC14(["UC11.14: Sync UMA-15"])
    UC15(["UC11.15: Sync UMA-17"])
    UC16(["UC11.16: Notificar SENASA"])
    UC17(["UC11.17: Validar WAHO"])
    UC18(["UC11.18: Detectar Endogamia Alta"])
    UC19(["UC11.19: Detectar Inconsistencia"])
    UC20(["UC11.20: Intercambio HL7"])
    UC21(["UC11.21: Fallback Sync"])
    
    %% Relaciones <<include>>
    UC01 -. "include" .-> UC09
    UC01 -. "include" .-> UC12
    UC01 -. "include" .-> UC13
    UC01 -. "include" .-> UC14
    UC01 -. "include" .-> UC15
    
    UC02 -. "include" .-> UC11
    UC02 -. "include" .-> UC12
    UC02 -. "include" .-> UC13
    
    UC03 -. "include" .-> UC10
    UC03 -. "include" .-> UC13
    UC03 -. "include" .-> UC14
    UC03 -. "include" .-> UC15
    
    UC04 -. "include" .-> UC09
    UC04 -. "include" .-> UC18
    
    UC05 -. "include" .-> UC10
    UC05 -. "include" .-> UC17
    UC05 -. "include" .-> UC13
    UC05 -. "include" .-> UC16
    
    UC06 -. "include" .-> UC13
    UC07 -. "include" .-> UC20
    UC07 -. "include" .-> UC13
    UC08 -. "include" .-> UC12
    UC08 -. "include" .-> UC13
    
    %% Relaciones <<extend>>
    UC01 -. "extend [endogamia > umbral]" .-> UC18
    UC01 -. "extend [inconsistencia]" .-> UC19
    
    UC03 -. "extend [concordancia < 95%]" .-> UC19
    
    UC04 -. "extend [coeficiente > 6.25%]" .-> UC18
    
    UC05 -. "extend [pureza no confirmada]" .-> UC19
    
    UC14 -. "extend [UMA-15 caido]" .-> UC21
    UC15 -. "extend [UMA-17 caido]" .-> UC21
    UC16 -. "extend [SENASA caido]" .-> UC21
    UC17 -. "extend [WAHO caido]" .-> UC21
    
    %% Estilos
    classDef principal fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef soporte fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff
    
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07,UC08 principal
    class UC09,UC10,UC11,UC12,UC13,UC14,UC15,UC16,UC17,UC18,UC19,UC20,UC21 soporte
```

---

## 7. Matriz de Actores vs. Casos de Uso

| Caso de Uso | Veterinario | Genetista | Coordinador | Propietario | Laboratorio | Validador | UMA-06 | UMA-15 | UMA-17 | KIZUSHI | WAHO | ISAG | SENASA | HL7 |
|-------------|:-----------:|:---------:|:-----------:|:-----------:|:-----------:|:---------:|:------:|:------:|:------:|:-------:|:----:|:----:|:------:|:---:|
| **UC11.1: Registrar Genealogía** | ✅ | ✅ | ✅ | I | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **UC11.2: Solicitar Prueba DNA** | ✅ | ❌ | ✅ | A (consiente) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **UC11.3: Validar Parentesco DNA** | ✅ | ✅ | ❌ | I | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| **UC11.4: Calcular Endogamia** | ❌ | ✅ | ❌ | I | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **UC11.5: Certificar Pureza Raza** | ❌ | ✅ | ❌ | I | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **UC11.6: Consultar Certificado** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.7: Exportar Documentación** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **UC11.8: Gestionar Consentimientos** | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **UC11.9: Validar Consistencia** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.10: Validar ISAG** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ |
| **UC11.11: Cifrar Datos Genéticos** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ |
| **UC11.12: Registrar Consentimiento** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ |
| **UC11.13: Sellar PQC+LTV** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ |
| **UC11.14: Sincronizar UMA-15** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.15: Sincronizar UMA-17** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.16: Notificar SENASA** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ |
| **UC11.17: Validar WAHO** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ | ❌ | ❌ |
| **UC11.18: Detectar Endogamia Alta** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.19: Detectar Inconsistencia** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **UC11.20: Intercambio HL7** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (Responde) |
| **UC11.21: Fallback Sync** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

### 7.1. Análisis de la Matriz

**Observaciones clave:**

1. **Veterinario** es el actor clínico principal: puede registrar genealogía, solicitar pruebas DNA, validar parentesco, consultar y exportar certificados.
2. **Genetista** es el actor genético principal: puede validar parentesco, calcular endogamia, certificar pureza de raza, consultar y exportar.
3. **Coordinador** tiene rol operativo: puede registrar genealogía, solicitar pruebas, gestionar consentimientos, consultar y exportar.
4. **Propietario** tiene rol de consentimiento y consulta: otorga consentimiento (GDPR Art. 9), consulta certificados, exporta documentación (GDPR Art. 20).
5. **Laboratorio** es actor externo clave: procesa muestras y envía resultados.
6. **KIZUSHI** es invocado en 8 de los 8 casos de uso principales, reflejando su papel central en la auditoría inmutable y cifrado.
7. **UMA-15 y UMA-17** son sincronizados en cada operación de escritura, garantizando consistencia eventual.
8. **WAHO, ISAG, SENASA, HL7** son sistemas externos críticos para validación regulatoria e interoperabilidad.

---

## 8. Reglas de Negocio Aplicadas

| ID Regla | Descripción | Casos de Uso Aplicados |
|----------|-------------|------------------------|
| **BR-UMA-11-001** | Genealogía sin ciclos: un equino no puede ser su propio ancestro. | UC11.1, UC11.4, UC11.9 |
| **BR-UMA-11-002** | Padres únicos: cada equino tiene un único padre y una única madre biológicos. | UC11.1, UC11.9 |
| **BR-UMA-11-003** | Existencia de padres: los padres declarados deben existir en el sistema. | UC11.1, UC11.9 |
| **BR-UMA-11-004** | Nivel de genealogía: se registra hasta nivel de bisabuelos. | UC11.1 |
| **BR-UMA-11-005** | Actualización con justificación: cambios en genealogía requieren justificación. | UC11.1 |
| **BR-UMA-11-006** | Solicitud formal de DNA: toda prueba requiere orden formal. | UC11.2 |
| **BR-UMA-11-007** | Firma digital del Veterinario: toma de muestra requiere firma. | UC11.2 |
| **BR-UMA-11-008** | Laboratorio certificado: solo laboratorios autorizados procesan muestras. | UC11.2, UC11.3 |
| **BR-UMA-11-009** | Estándares ISAG: resultados deben cumplir panel ISAG 2023. | UC11.3, UC11.5, UC11.10 |
| **BR-UMA-11-010** | Concordancia mínima: parentesco requiere >= 95% concordancia. | UC11.3, UC11.10 |
| **BR-UMA-11-011** | Validación de parentesco: comparación de marcadores genéticos. | UC11.3, UC11.19 |
| **BR-UMA-11-012** | Alerta de inconsistencia: concordancia < 95% genera alerta. | UC11.3, UC11.19 |
| **BR-UMA-11-013** | Cálculo de endogamia: algoritmo de Wright automático. | UC11.4, UC11.18 |
| **BR-UMA-11-014** | Umbral de endogamia: alerta automática si coeficiente > 6.25%. | UC11.4, UC11.18 |
| **BR-UMA-11-015** | Certificación inmutable: certificados sellados con PQC + LTV. | UC11.5, UC11.13 |
| **BR-UMA-11-016** | Validación WAHO: genealogía debe cumplir reglas de stud book. | UC11.5, UC11.17 |
| **BR-UMA-11-017** | Consulta auditada: toda consulta de certificado se registra. | UC11.6 |
| **BR-UMA-11-018** | Historial inmutable: pruebas de DNA no pueden modificarse. | UC11.6 |
| **BR-UMA-11-019** | Exportación estándar: documentación en PDF, JSON, HL7 FHIR. | UC11.7, UC11.20 |
| **BR-UMA-11-020** | Consulta de historial: acceso completo a pruebas de DNA. | UC11.6 |
| **BR-UMA-11-021** | Pureza de raza: certificación basada en genealogía + DNA. | UC11.5 |
| **BR-UMA-11-022** | Reglas WAHO: validación según stud book oficial. | UC11.5, UC11.17 |
| **BR-UMA-11-023** | Consentimiento explícito: obligatorio para pruebas de DNA (GDPR Art. 9). | UC11.2, UC11.8, UC11.12 |
| **BR-UMA-11-024** | Versionado de consentimiento: cada consentimiento tiene versión. | UC11.8, UC11.12 |
| **BR-UMA-11-025** | Sincronización eventual con UMA-15/17: < 5 segundos. | UC11.1, UC11.3, UC11.14, UC11.15 |
| **BR-UMA-11-026** | Fallback de sincronización: buffer + retry + reconciliación. | UC11.14, UC11.15, UC11.16, UC11.17, UC11.21 |
| **BR-UMA-11-027** | Cifrado de datos genéticos: AES-256-GCM obligatorio. | UC11.2, UC11.11 |
| **BR-UMA-11-028** | Retención mínima de historial: 20 años para datos genéticos. | UC11.6, UC11.7 |
| **BR-UMA-11-029** | Notificación a SENASA: certificaciones oficiales se notifican. | UC11.5, UC11.16 |
| **BR-UMA-11-030** | Interoperabilidad HL7 FHIR: soporte para MolecularSequence. | UC11.7, UC11.20 |

---

## 9. Consideraciones de Seguridad y Compliance

### 9.1. Seguridad

1. **Firma Digital del Veterinario/Genetista**: Cualquier operación crítica (toma de muestra, validación de DNA, certificación de pureza) requiere firma digital válida para prevenir suplantación.
2. **Inmutabilidad del Historial de DNA**: El historial de pruebas de DNA se almacena utilizando KIZUSHI (PQC + LTV), garantizando que ningún administrador o usuario pueda borrar o alterar una prueba.
3. **Cifrado de Datos Genéticos**: Los datos genéticos sensibles se cifran con AES-256-GCM tanto en reposo como en tránsito, cumpliendo GDPR Art. 9.
4. **Sanitización de Entrada**: Todas las entradas de datos genéticos se sanitizan estrictamente en el backend para prevenir ataques de Inyección (SQLi) y Cross-Site Scripting (XSS).
5. **Control de Acceso Basado en Roles (RBAC)**: Los permisos `uma:genealogia:create`, `uma:genealogia:read`, `uma:genealogia:update`, `uma:dna:create`, `uma:dna:read`, `uma:dna:certify`, `uma:consentimiento:manage` están estrictamente controlados.
6. **No Repudio Criptográfico**: Cada operación queda sellada con firma PQC en KIZUSHI, vinculando al actor responsable de forma irrefutable.
7. **Validación de Aciclicidad**: La genealogía se valida para prevenir ciclos (un equino no puede ser su propio ancestro).

### 9.2. Compliance y Ética

1. **Cumplimiento GDPR Art. 9**: Los datos genéticos se tratan como datos sensibles especiales con protección reforzada.
2. **Cumplimiento WAHO Stud Book Rules**: El sistema aplica programáticamente las reglas de genealogía de WAHO, validando automáticamente la pureza de raza.
3. **Cumplimiento ISAG Standards**: Los resultados de DNA se validan contra el panel ISAG 2023 de marcadores genéticos.
4. **Cumplimiento SENASA Res. 211/2019**: Las certificaciones de DNA se notifican automáticamente a SENASA.
5. **Cumplimiento Ley 14.346**: Al mantener un historial inmutable con firmas PQC + LTV, se garantiza la trazabilidad completa requerida por la ley.
6. **Cumplimiento HL7 FHIR R4 Genomics**: El sistema soporta intercambio de datos genómicos en formato estándar HL7 FHIR MolecularSequence.
7. **GDPR Art. 7 (Consentimiento)**: El consentimiento del propietario se obtiene explícitamente para pruebas de DNA, con versionado completo.
8. **GDPR Art. 16 (Rectificación)**: Si un dato genético contiene un error, el sistema permite la corrección con un flujo de auditoría claro.
9. **GDPR Art. 20 (Portabilidad)**: El propietario puede exportar la documentación genética completa en formato estándar (JSON, HL7 FHIR Genomics).
10. **GDPR Art. 17 (Derecho al olvido)**: El sistema soporta crypto-shredding de datos genéticos cuando se solicita, manteniendo audit trail anonimizado.

---

## 10. Trazabilidad

### 10.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **UC11.1: Registrar Genealogía** | `01_Requirements_Specification.md` (RF-001, RF-002, RF-003, RF-004, RF-005) |
| **UC11.2: Solicitar Prueba DNA** | `01_Requirements_Specification.md` (RF-006, RF-007, RF-023, RF-024) |
| **UC11.3: Validar Parentesco DNA** | `01_Requirements_Specification.md` (RF-008, RF-009, RF-011, RF-012) |
| **UC11.4: Calcular Endogamia** | `01_Requirements_Specification.md` (RF-013, RF-014) |
| **UC11.5: Certificar Pureza Raza** | `01_Requirements_Specification.md` (RF-021, RF-022) |
| **UC11.6: Consultar Certificado** | `01_Requirements_Specification.md` (RF-020) |
| **UC11.7: Exportar Documentación** | `01_Requirements_Specification.md` (RF-005, RF-019, RF-030) |
| **UC11.8: Gestionar Consentimientos** | `01_Requirements_Specification.md` (RF-023, RF-024) |
| **UC11.9: Validar Consistencia** | `01_Requirements_Specification.md` (RF-002) |
| **UC11.10: Validar ISAG** | `01_Requirements_Specification.md` (RF-009) |
| **UC11.11: Cifrar Datos Genéticos** | `01_Requirements_Specification.md` (RNF-008) |
| **UC11.12: Registrar Consentimiento** | `01_Requirements_Specification.md` (RF-023, RF-024) |
| **UC11.13: Sellar PQC+LTV** | `01_Requirements_Specification.md` (RF-015, RF-018) |
| **UC11.14: Sincronizar UMA-15** | `01_Requirements_Specification.md` (RF-025) |
| **UC11.15: Sincronizar UMA-17** | `01_Requirements_Specification.md` (RF-026) |
| **UC11.16: Notificar SENASA** | `01_Requirements_Specification.md` (RF-028) |
| **UC11.17: Validar WAHO** | `01_Requirements_Specification.md` (RF-027) |
| **UC11.18: Detectar Endogamia Alta** | `01_Requirements_Specification.md` (RF-014) |
| **UC11.19: Detectar Inconsistencia** | `01_Requirements_Specification.md` (RF-011, RF-012) |
| **UC11.20: Intercambio HL7** | `01_Requirements_Specification.md` (RF-030) |
| **UC11.21: Fallback Sync** | `01_Requirements_Specification.md` (RF-026) |

### 10.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **UC11.1 a UC11.8** | `03_Activity_Diagram.md` (Flujos detallados) |
| **UC11.9 a UC11.21** | `04_Initial_Domain_Model.md` (Entidades y VOs) |
| **Relaciones `<<include>>`** | `07_Sequence_Diagram.md` (Interacciones) |
| **Actores Primarios** | `08_SHUGO_Authorization_Matrix.md` (Permisos) |
| **Reglas de Negocio** | `14_Acceptance_Criteria_BDD.md` (Criterios BDD) |

### 10.3. Matriz Completa de Trazabilidad

| Elemento del Diagrama | RFs | RNFs | Reglas (BR) |
|-----------------------|-----|------|-------------|
| **UC11.1: Registrar Genealogía** | RF-001 a RF-005, RF-015, RF-017, RF-025, RF-026 | RNF-001, RNF-005, RNF-009, RNF-010 | BR-11-001 a BR-11-005, BR-11-013, BR-11-014, BR-11-025, BR-11-026 |
| **UC11.2: Solicitar Prueba DNA** | RF-006, RF-007, RF-023, RF-024 | RNF-007, RNF-008, RNF-009 | BR-11-006, BR-11-007, BR-11-023, BR-11-024, BR-11-027 |
| **UC11.3: Validar Parentesco DNA** | RF-008, RF-009, RF-011, RF-012 | RNF-002, RNF-005 | BR-11-008, BR-11-009, BR-11-010, BR-11-011, BR-11-012 |
| **UC11.4: Calcular Endogamia** | RF-013, RF-014 | RNF-003 | BR-11-013, BR-11-014 |
| **UC11.5: Certificar Pureza Raza** | RF-021, RF-022 | RNF-011 | BR-11-021, BR-11-022, BR-11-015, BR-11-016, BR-11-029 |
| **UC11.6: Consultar Certificado** | RF-020 | RNF-002 | BR-11-017, BR-11-018, BR-11-028 |
| **UC11.7: Exportar Documentación** | RF-005, RF-019, RF-030 | RNF-011 | BR-11-019, BR-11-030 |
| **UC11.8: Gestionar Consentimientos** | RF-023, RF-024 | RNF-007 | BR-11-023, BR-11-024 |
| **UC11.9: Validar Consistencia** | RF-002 | RNF-005 | BR-11-001, BR-11-002, BR-11-003 |
| **UC11.10: Validar ISAG** | RF-009 | RNF-005 | BR-11-009, BR-11-010 |
| **UC11.11: Cifrar Datos Genéticos** | RNF-008 | RNF-008 | BR-11-027 |
| **UC11.12: Registrar Consentimiento** | RF-023, RF-024 | RNF-007 | BR-11-023, BR-11-024 |
| **UC11.13: Sellar PQC+LTV** | RF-015, RF-018 | RNF-010 | BR-11-015 |
| **UC11.14: Sincronizar UMA-15** | RF-025 | RNF-001 | BR-11-025, BR-11-026 |
| **UC11.15: Sincronizar UMA-17** | RF-026 | RNF-001 | BR-11-025, BR-11-026 |
| **UC11.16: Notificar SENASA** | RF-028 | RNF-001 | BR-11-029 |
| **UC11.17: Validar WAHO** | RF-027 | RNF-005 | BR-11-016, BR-11-022 |
| **UC11.18: Detectar Endogamia Alta** | RF-014 | RNF-009 | BR-11-013, BR-11-014 |
| **UC11.19: Detectar Inconsistencia** | RF-011, RF-012 | RNF-005 | BR-11-011, BR-11-012 |
| **UC11.20: Intercambio HL7** | RF-030 | RNF-011 | BR-11-019, BR-11-030 |
| **UC11.21: Fallback Sync** | RF-026 | RNF-001 | BR-11-026 |

---

## 11. ADRs del Diagrama

### 11.1. ADR-UCD-11-001: Separación entre Genealogía Clínica y Operativa

- **Estado**: ✅ Accepted
- **Contexto**: La genealogía clínica (registrada por Veterinario) requiere firma digital y validación genética, mientras que la genealogía operativa (registrada por Coordinador) tiene requisitos menos estrictos.
- **Decisión**: Modelar dos flujos de registro de genealogía con diferentes niveles de validación y firma.
- **Consecuencias**:
  - ✅ Mayor flexibilidad operativa para genealogía no crítica.
  - ✅ Cumplimiento estricto de normas clínicas solo cuando es necesario.
  - ⚠️ Requiere lógica de UI clara para diferenciar ambos tipos.
  - ⚠️ Dos flujos de validación distintos que mantener.

### 11.2. ADR-UCD-11-002: Fallback Asíncrono para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de UMA-15, UMA-17, SENASA y WAHO pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la sincronización supera los 500ms (UMA-15/17) o 1000ms (WAHO) o 2000ms (SENASA), el sistema acepta la operación localmente y delega la sincronización a un job en segundo plano con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos.
  - ✅ Resiliencia ante caídas de servicios externos.
  - ⚠️ Requiere un mecanismo robusto de reintento y reconciliación.
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse.

### 11.3. ADR-UCD-11-003: Inmutabilidad Criptográfica del Historial de DNA

- **Estado**: ✅ Accepted
- **Contexto**: Los resultados de pruebas de DNA son vectores comunes de fraude en el mundo ecuestre (manipulación de parentesco, falsificación de pureza de raza).
- **Decisión**: Cada prueba de DNA debe ser sellada en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación.
  - ✅ Cumplimiento de no repudio legal.
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms).
  - ⚠️ Dependencia crítica de KIZUSHI.

### 11.4. ADR-UCD-11-004: Cálculo de Endogamia con Algoritmo de Wright

- **Estado**: ✅ Accepted
- **Contexto**: La endogamia puede causar problemas genéticos graves en equinos y debe detectarse proactivamente.
- **Decisión**: Implementar algoritmo de Wright para cálculo de coeficiente de consanguinidad, con umbrales configurables (6.25% alerta, 25% bloqueo automático).
- **Consecuencias**:
  - ✅ Prevención proactiva de problemas genéticos.
  - ✅ Cumplimiento de normas de bienestar animal.
  - ⚠️ Requiere genealogía completa hasta bisabuelos.
  - ⚠️ Complejidad computacional para genealogías profundas.
  - ⚠️ Posibles falsos positivos que requieren revisión de Genetista.

### 11.5. ADR-UCD-11-005: Consentimiento Explícito Versionado para DNA (GDPR Art. 9)

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos son datos sensibles especiales según GDPR Art. 9 y requieren consentimiento explícito versionado.
- **Decisión**: Implementar consentimiento explícito versionado con trazabilidad completa, cifrado AES-256-GCM y crypto-shredding cuando se solicita.
- **Consecuencias**:
  - ✅ Cumplimiento estricto de GDPR Art. 9.
  - ✅ Protección de datos genéticos sensibles.
  - ✅ Trazabilidad completa de consentimientos.
  - ⚠️ Fricción adicional para el propietario.
  - ⚠️ Requiere gestión de versiones de consentimiento.
  - ⚠️ Necesita validación de vigencia antes de cada prueba.

### 11.6. ADR-UCD-11-006: Integración Solo con Laboratorios Certificados

- **Estado**: ✅ Accepted
- **Contexto**: Las pruebas de DNA requieren laboratorios certificados con estándares ISAG para garantizar calidad de resultados.
- **Decisión**: Integrar solo con laboratorios certificados y autorizados en el sistema, con validación de certificación antes de cada prueba.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada.
  - ✅ Cumplimiento de estándares ISAG.
  - ✅ Trazabilidad de laboratorios.
  - ⚠️ Limitación de laboratorios disponibles.
  - ⚠️ Requiere proceso de certificación de laboratorios.
  - ⚠️ Necesita monitoring de calidad de laboratorios.

### 11.7. ADR-UCD-11-007: Validación de Genealogía con Reglas WAHO

- **Estado**: ✅ Accepted
- **Contexto**: La genealogía debe cumplir reglas de stud book WAHO para certificación oficial de pureza de raza.
- **Decisión**: Implementar validación de genealogía según reglas WAHO Stud Book, con fallback a validación local si WAHO no está disponible.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares WAHO.
  - ✅ Certificación oficial de genealogía.
  - ✅ Interoperabilidad con stud books.
  - ⚠️ Complejidad de reglas WAHO.
  - ⚠️ Requiere actualización constante de reglas.
  - ⚠️ Necesita validación con oficiales de stud book.

### 11.8. ADR-UCD-11-008: Cifrado AES-256-GCM para Datos Genéticos

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos son sensibles (GDPR Art. 9) y requieren protección especial tanto en reposo como en tránsito.
- **Decisión**: Implementar cifrado AES-256-GCM para todos los datos genéticos (resultados de DNA, marcadores genéticos, certificados).
- **Consecuencias**:
  - ✅ Protección de datos genéticos sensibles.
  - ✅ Cumplimiento de GDPR Art. 9.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management estricto.

### 11.9. ADR-UCD-11-009: Prevención de Ciclos en Genealogía

- **Estado**: ✅ Accepted
- **Contexto**: Una genealogía con ciclos (un equino es su propio ancestro) es biológicamente imposible y indica error de datos.
- **Decisión**: Implementar validación de aciclicidad en cada registro de genealogía, rechazando automáticamente genealogías con ciclos.
- **Consecuencias**:
  - ✅ Integridad de genealogía garantizada.
  - ✅ Prevención de errores de datos.
  - ✅ Cumplimiento biológico.
  - ⚠️ Complejidad de algoritmo de detección de ciclos.
  - ⚠️ Requiere validación recursiva de ancestros.

### 11.10. ADR-UCD-11-010: Interoperabilidad con HL7 FHIR Genomics

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos deben ser interoperables con sistemas clínicos externos usando estándar HL7 FHIR R4 Genomics.
- **Decisión**: Implementar soporte para HL7 FHIR R4 Genomics (recurso MolecularSequence) en exportación e importación de datos genómicos.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos.
  - ✅ Cumplimiento de estándar HL7 FHIR R4 Genomics.
  - ✅ Portabilidad de datos genéticos (GDPR Art. 20).
  - ⚠️ Complejidad de implementación de FHIR Genomics.
  - ⚠️ Requiere certificación HL7.
  - ⚠️ Necesita mantenimiento de schemas FHIR.

---

## 12. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **R-UCD-11-001** | Inconsistencia en genealogía (padre/madre incorrectos) | Media | Alto | 12 | Validación cruzada con DNA + audit trail |
| **R-UCD-11-002** | Falsificación de resultados de DNA | Baja | Crítico | 8 | Firmas digitales de laboratorio + validación cruzada |
| **R-UCD-11-003** | Consentimiento no válido para prueba de DNA | Media | Alto | 12 | Consentimiento explícito versionado + validación |
| **R-UCD-11-004** | Laboratorio no certificado procesa muestra | Baja | Alto | 8 | Validación de certificación de laboratorio |
| **R-UCD-11-005** | Endogamia no detectada | Media | Alto | 12 | Cálculo automático + alertas + validación genetista |
| **R-UCD-11-006** | Fuga de datos genéticos | Baja | Crítico | 8 | Cifrado AES-256-GCM + RLS + GDPR Art. 9 |
| **R-UCD-11-007** | Pérdida de historial de pruebas de DNA | Baja | Crítico | 8 | Audit trail inmutable + KIZUSHI WORM |
| **R-UCD-11-008** | Sincronización fallida con WAHO | Media | Medio | 9 | Fallback asíncrono + reconciliación periódica |
| **R-UCD-11-009** | Incompatibilidad con HL7 FHIR Genomics | Baja | Alto | 8 | Validación de schemas FHIR + certificación HL7 |
| **R-UCD-11-010** | Violación de GDPR Art. 9 por exposición de datos genéticos | Baja | Crítico | 8 | Cifrado + consentimientos + access control estricto |
| **R-UCD-11-011** | Error en cálculo de coeficiente de endogamia | Media | Alto | 12 | Validación con genetistas + algoritmo de Wright |
| **R-UCD-11-012** | Laboratorio envía resultados incorrectos | Baja | Alto | 8 | Validación cruzada + certificación de laboratorio |
| **R-UCD-11-013** | SENASA rechaza notificaciones por formato incorrecto | Media | Alto | 12 | Validación de formato SENASA + tests de integración |
| **R-UCD-11-014** | Storage excesivo por datos genéticos | Media | Medio | 9 | Compresión + archiving de datos antiguos |
| **R-UCD-11-015** | Firma digital del Veterinario/Genetista no válida | Baja | Alto | 8 | Validación de certificado + revocación + renovación |
| **R-UCD-11-016** | Genealogía con ciclos (equino es su propio ancestro) | Baja | Alto | 8 | Validación de aciclicidad en genealogía |
| **R-UCD-11-017** | Muestra de DNA contaminada | Media | Medio | 9 | Validación de calidad de muestra + re-toma si aplica |
| **R-UCD-11-018** | Resultados de DNA no llegan en tiempo | Media | Medio | 9 | SLA con laboratorios + alertas de demora |
| **R-UCD-11-019** | Propietario revoca consentimiento después de prueba | Baja | Alto | 8 | Política de retención + crypto-shredding si aplica |
| **R-UCD-11-020** | Reglas de WAHO cambian sin aviso | Media | Alto | 12 | Monitoreo de cambios + actualización de reglas |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: Requisitos que este diagrama visualiza y detalla. |
| `03_Activity_Diagram.md` (UMA-11) | **Evoluciona**: Flujos detallados paso a paso. |
| `04_Initial_Domain_Model.md` (UMA-11) | **Complementa**: Entidades `Genealogía`, `PruebaDNA`, `CertificadoDNA`, `ConsentimientoDNA`. |
| `07_Sequence_Diagram.md` (UMA-11) | **Evoluciona**: Interacciones detalladas entre actores y sistemas. |
| `08_Final_Class_Design.md` (UMA-11) | **Evoluciona**: Clases concretas que implementan los casos de uso. |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | **Complementa**: Análisis de amenazas de manipulación de genealogía y DNA. |
| `14_Acceptance_Criteria_BDD.md` (UMA-11) | **Deriva**: Casos de prueba BDD basados en estos flujos. |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores (RBAC). |
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI. |
| `10_Privacy_Framework.md` | GDPR Art. 9 para datos genéticos. |
| `11_Privacy_Framework.md` | Marco global de privacidad. |
| `Compliance_Framework.md` | WAHO, ISAG, SENASA, Ley 14.346, GDPR Art. 9. |

### 13.3. Estándares Externos

| Estándar | Organización | URL | Aplicación en UC11 |
|----------|--------------|-----|---------------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de casos de uso. |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos. |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos. |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía. |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos. |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento. |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación. |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido (crypto-shredding). |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad. |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip. |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN. |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA. |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal. |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia. |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial exhaustiva del Diagrama de Casos de Uso para UMA-11, incluyendo diagrama PlantUML con tema oscuro, especificaciones paso a paso de 21 casos de uso, matriz de actores, reglas de negocio, 10 ADRs y 20 riesgos. |

---

## 15. Anexos

- **Anexo A:** Diagrama de Casos de Uso en PlantUML (source code).
- **Anexo B:** Diagrama de Relaciones en Mermaid (source code).
- **Anexo C:** Catálogo Completo de Marcadores Genéticos ISAG 2023.
- **Anexo D:** Especificación de HL7 FHIR R4 Genomics (MolecularSequence).
- **Anexo E:** Formato de Notificación SENASA para Certificaciones de DNA.
- **Anexo F:** Schema HL7 FHIR MolecularSequence para Datos Genómicos Equinos.
- **Anexo G:** Reglas de Genealogía WAHO Stud Book.
- **Anexo H:** Algoritmo de Wright para Cálculo de Endogamia.
- **Anexo I:** Umbrales Configurables para Alertas de Endogamia.
- **Anexo J:** Matriz de Consanguinidad Permitida por Raza.
- **Anexo K:** Procedimiento de Firma Digital para Veterinarios y Genetistas.
- **Anexo L:** Procedimiento de Consentimiento para Pruebas de DNA.
- **Anexo M:** Procedimiento de Certificación de Pureza de Raza.
- **Anexo N:** Procedimiento de Sincronización con UMA-15/17.
- **Anexo O:** Procedimiento de Notificación a SENASA.
- **Anexo P:** Procedimiento de Validación con WAHO Stud Book.
- **Anexo Q:** Procedimiento de Integración con Laboratorios de DNA.
- **Anexo R:** Procedimiento de Fallback y Reconciliación.
- **Anexo S:** Procedimiento de Auditoría de Integridad de Genealogía.
- **Anexo T:** UML 2.5 Use Case Diagram Specification.
- **Anexo U:** HL7 FHIR R4 Genomics Specification.
- **Anexo V:** ISAG 2023 Panel Specification.
- **Anexo W:** WAHO Stud Book Rules.
- **Anexo X:** GDPR Art. 5, 7, 9, 16, 17, 20.
- **Anexo Y:** ISO 11784/11785 Standard.
- **Anexo Z:** UELN Standard (WAHO).
- **Anexo AA:** SENASA Resolución 211/2019.
- **Anexo AB:** Ley 14.346 - Bienestar Animal Argentina.
- **Anexo AC:** Wright's Coefficient of Inbreeding.
- **Anexo AD:** Lista de Laboratorios de DNA Certificados.
- **Anexo AE:** Lista de Razas con Reglas de Pureza Específicas.
- **Anexo AF:** Lista de Enfermedades Genéticas Hereditarias Conocidas.

---

<div align="center">
<i>馬 — "Caballo" — La genealogía certificada y el DNA verificado son la base de la integridad genética y el valor comercial del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene el diagrama de casos de uso del UC UMA-11. Acceso obligatorio para Product Owners, Business Analysts, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores.</i>
</div>