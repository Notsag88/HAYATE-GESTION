# 01_Requirements_Specification — Especificación de Requisitos del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  

---

## 📋 Tabla de Contenidos

- [1. Introducción](#1-introducción)
- [2. Visión General del Caso de Uso](#2-visión-general-del-caso-de-uso)
- [3. Actores y Contexto](#3-actores-y-contexto)
- [4. Precondiciones y Postcondiciones](#4-precondiciones-y-postcondiciones)
- [5. Flujos del Caso de Uso](#5-flujos-del-caso-de-uso)
  - [5.1. Flujo Principal](#51-flujo-principal)
  - [5.2. Flujos Alternativos](#52-flujos-alternativos)
  - [5.3. Flujos de Excepción](#53-flujos-de-excepción)
  - [5.4. Diagrama de Actividad de Referencia](#54-diagrama-de-actividad-de-referencia)
  - [5.5. Matriz de Cobertura de Flujos](#55-matriz-de-cobertura-de-flujos)
  - [5.6. Trazabilidad de Flujos a Requisitos](#56-trazabilidad-de-flujos-a-requisitos)
- [6. Requisitos Funcionales (RF)](#6-requisitos-funcionales-rf)
- [7. Requisitos No Funcionales (RNF)](#7-requisitos-no-funcionales-rnf)
- [8. Requisitos de Datos](#8-requisitos-de-datos)
- [9. Requisitos de Integración](#9-requisitos-de-integración)
- [10. Requisitos de UI/UX](#10-requisitos-de-uiux)
- [11. Requisitos de Seguridad](#11-requisitos-de-seguridad)
- [12. Requisitos de Privacidad](#12-requisitos-de-privacidad)
- [13. Requisitos de Compliance](#13-requisitos-de-compliance)
- [14. Restricciones y Supuestos](#14-restricciones-y-supuestos)
- [15. Dependencias](#15-dependencias)
- [16. Criterios de Aceptación (Alto Nivel)](#16-criterios-de-aceptación-alto-nivel)
- [17. Out of Scope](#17-out-of-scope)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del UC](#19-adrs-del-uc)
- [20. Riesgos Específicos del UC](#20-riesgos-específicos-del-uc)
- [21. Estimación de Esfuerzo](#21-estimación-de-esfuerzo)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción

### 1.1. ¿Qué es este documento?

Este documento define la **Especificación de Requisitos completa** para el caso de uso **UMA-10: Actualizar Atributos con Versionado**. A diferencia de los UCs anteriores (UMA-01/02 de creación de identidad, UMA-03 de regularización, UMA-04 de gestión CRUD de identificadores, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), este UC se centra en la **evolución temporal controlada de los atributos del equino** a lo largo de toda su vida, con preservación completa del historial, trazabilidad clínica y cumplimiento regulatorio.

Este proceso es crítico para el ciclo de vida equino porque:

1. **Los atributos clínicos y operativos cambian constantemente**: peso, altura, condición corporal, estado reproductivo, rendimiento deportivo, tratamientos médicos, ubicación, etc.
2. **El historial es información clínica valiosa**: permite detectar tendencias, evaluar tratamientos y tomar decisiones informadas.
3. **La trazabilidad es un requisito legal**: SENASA, Ley 14.346 y los Stud Books requieren registro completo de cambios.
4. **La integridad del historial es no negociable**: ningún cambio puede perderse ni alterarse sin dejar rastro.
5. **Los atributos tienen semántica compleja**: unidades de medida (UCUM), rangos válidos por raza/edad, coherencia temporal entre atributos.

### 1.2. Propósito del Documento

1. **Definir claramente** las funcionalidades necesarias para el versionado de atributos.
2. **Establecer reglas de validación** estrictas basadas en estándares veterinarios y regulatorios.
3. **Garantizar la trazabilidad histórica** de todos los cambios de atributos.
4. **Prevenir inconsistencias** mediante validación de rangos, unidades y coherencia temporal.
5. **Servir como base** para el diseño de dominio, modelos de datos y casos de prueba.
6. **Facilitar la integración** con sistemas clínicos y regulatorios externos.
7. **Garantizar compliance** con SENASA, Ley 14.346, ISO 11784/11785, UELN, GDPR Art. 5, 7, 16 y 20, HL7 FHIR R4.

### 1.3. Audiencia Objetivo

- **Product Owners**: Para entender el alcance y valor de negocio.
- **Business Analysts**: Para modelar procesos y flujos.
- **Veterinarios**: Para validar requisitos clínicos.
- **Arquitectos de Software**: Para diseñar la solución técnica.
- **Desarrolladores**: Para implementar las funcionalidades.
- **QA Leads**: Para diseñar estrategias de testing.
- **Legal Counsel**: Para validar compliance regulatorio.
- **Compliance Officers**: Para auditar controles.
- **DPOs**: Para evaluar impacto en privacidad.

### 1.4. Convenciones del Documento

| Símbolo | Significado |
|---------|-------------|
| 🔴 | Prioridad Alta (MVP obligatorio) |
| 🟠 | Prioridad Media (Fase 2) |
| 🟡 | Prioridad Baja (Backlog) |
| ✅ | Requisito cumplido |
| ❌ | Requisito no aplicable |
| ⚠️ | Requisito con riesgo |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Ejecutiva

UMA-10 permite la **gestión versionada de atributos del equino** a lo largo de su ciclo de vida, garantizando:

- **Preservación completa del historial**: Cada cambio crea una nueva versión, preservando la anterior.
- **Temporalidad explícita**: Cada versión tiene `valid_from` y `valid_to` para consultas "as of date".
- **Validación multi-nivel**: Rangos por especie/raza/edad, unidades compatibles, coherencia temporal y entre atributos.
- **Trazabilidad clínica**: Firmas digitales del veterinario, audit trail inmutable con PQC + LTV.
- **Integración regulatoria**: Notificaciones automáticas a SENASA para atributos críticos.
- **Alertas inteligentes**: Detección de cambios anómalos y tendencias significativas.
- **Interoperabilidad clínica**: Soporte para HL7 FHIR R4 (Observation Resource).

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Clínico** | Historial completo para decisiones veterinarias informadas |
| **Regulatorio** | Cumplimiento de SENASA, Ley 14.346, Stud Books |
| **Operativo** | Detección temprana de problemas de salud mediante alertas |
| **Legal** | Trazabilidad inmutable para disputas y auditorías |
| **Comercial** | Exportación de historial para ventas y seguros |

### 2.3. Métricas de Éxito

| Métrica | Target | Medición |
|---------|--------|----------|
| **Integridad del historial** | 100% de versiones preservadas | Audit trail |
| **Precisión de validación** | 99.9% de valores dentro de rangos | Validador de atributos |
| **Tiempo de sincronización** | < 5 segundos con UMA-15/17 | Latencia de integración |
| **Detección de anomalías** | 95% de cambios anómalos detectados | ML detector |
| **Disponibilidad del sistema** | 99.9% uptime | Monitoreo |

---

## 3. Actores y Contexto

### 3.1. Actores Primarios (Humanos)

| Actor | Descripción | Responsabilidades en UC10 | Frecuencia de Uso |
|-------|-------------|---------------------------|-------------------|
| **Veterinario** | Profesional médico que atiende al equino | Registra atributos clínicos (peso, condición corporal, tratamientos). Valida rangos y unidades. Firma digitalmente cambios críticos. Solicita restauraciones. | Alta (diaria) |
| **Coordinador de Santuario** | Gestor operativo del santuario | Registra atributos operativos (temperamento, rendimiento, ubicación). Solicita actualizaciones masivas. Consulta historiales para decisiones operativas. | Alta (diaria) |
| **Propietario** | Dueño legal del equino | Consulta historial de atributos. Solicita correcciones de datos erróneos (GDPR Art. 16). Recibe alertas de tendencia. Exporta historial clínico (GDPR Art. 20). | Media (semanal) |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Descripción | Rol en UC10 | Criticidad |
|-------|-------------|-------------|------------|
| **Validador de Atributos** | Motor interno de reglas de negocio | Valida automáticamente rangos, unidades, coherencia temporal y consistencia entre atributos. | 🔴 Alta |
| **UMA-15 (Perfil Integral)** | Sistema de perfil consolidado | Recibe actualizaciones de atributos para mantener el perfil integral del equino. | 🔴 Alta |
| **UMA-17 (Pasaporte de Vida)** | Sistema de documentación oficial | Recibe actualizaciones de atributos críticos para el pasaporte. | 🔴 Alta |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada cambio de versión. | 🔴 Alta |
| **SENASA** | Sistema regulatorio externo | Recibe notificaciones de cambios en atributos críticos (peso, condición corporal). | 🟠 Media |
| **Sistema Clínico Externo** | HL7 FHIR compatible | Intercambia datos de atributos clínicos en formato estándar. | 🟠 Media |
| **Detector de Anomalías** | Motor interno de ML | Detecta cambios anómalos y tendencias significativas. | 🟠 Media |

### 3.3. Matriz RACI de Actores

| Operación | Veterinario | Coordinador | Propietario | Validador | UMA-15 | UMA-17 | KIZUSHI | SENASA |
|-----------|:-----------:|:-----------:|:-----------:|:---------:|:------:|:------:|:-------:|:------:|
| **Crear versión de atributo** | R/A | R | I | C | I | I | I | I |
| **Consultar historial** | R | R | R | I | I | I | I | I |
| **Comparar versiones** | R | R | R | I | I | I | I | I |
| **Restaurar versión** | R/A | A | I | C | I | I | I | I |
| **Exportar historial** | R | R | R | I | I | I | I | I |
| **Recibir alerta de tendencia** | I | I | R | C | I | I | I | I |
| **Validar rangos y unidades** | C | C | I | R/A | I | I | I | I |
| **Sincronizar con UMA-15** | I | I | I | I | R/A | I | I | I |
| **Sincronizar con UMA-17** | I | I | I | I | I | R/A | I | I |
| **Notificar a SENASA** | I | I | I | I | I | I | I | R/A |

**Leyenda:** R = Responsible, A = Accountable, C = Consulted, I = Informed

### 3.4. Contexto de Uso

**Escenarios típicos:**

1. **Control veterinario rutinario**: El veterinario registra peso, condición corporal y temperatura durante una visita.
2. **Seguimiento de tratamiento**: El veterinario actualiza el tratamiento activo y monitorea la evolución.
3. **Evaluación de rendimiento**: El coordinador registra el rendimiento deportivo después de una competencia.
4. **Auditoría regulatoria**: SENASA solicita el historial completo de peso y condición corporal.
5. **Preparación para venta**: El propietario exporta el historial clínico para presentar al comprador.
6. **Detección de problema de salud**: El sistema detecta pérdida de peso sostenida y alerta al veterinario.

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Descripción | Validación |
|----|--------------|-------------|------------|
| **PRE-001** | Equino existente | El equino debe existir en el sistema con identidad verificada. | `equino.estado == 'Activo'` |
| **PRE-002** | Atributo en catálogo | El atributo debe existir en el catálogo de atributos versionables. | `atributo.id IN catalogo_atributos` |
| **PRE-003** | Actor autenticado | El actor debe estar autenticado con credenciales válidas. | `actor.authenticated == true` |
| **PRE-004** | Permisos adecuados | El actor debe tener permisos para la operación solicitada. | `actor.roles CONTAINS permiso_requerido` |
| **PRE-005** | Firma digital válida (Veterinario) | Para atributos críticos, el veterinario debe tener firma digital válida. | `veterinario.firma_digital.valida == true` |
| **PRE-006** | Consentimiento del propietario | Para atributos clínicos sensibles, debe existir consentimiento vigente. | `consentimiento.vigente == true` |
| **PRE-007** | Sistemas externos disponibles | UMA-15, UMA-17, KIZUSHI deben estar disponibles (o fallback activado). | `sistema.disponible == true OR fallback.activo` |

### 4.2. Postcondiciones

| ID | Postcondición | Descripción | Verificación |
|----|---------------|-------------|--------------|
| **POST-001** | Nueva versión creada | Se crea una nueva versión del atributo con `valid_from = NOW()`. | `version.valid_from == NOW()` |
| **POST-002** | Versión anterior cerrada | La versión anterior se cierra con `valid_to = NOW()`. | `version_anterior.valid_to == NOW()` |
| **POST-003** | Audit trail registrado | El cambio se registra en audit trail inmutable con firma PQC + LTV. | `audit_entry.firma_pqc.valida == true` |
| **POST-004** | Sincronización completada | Los sistemas UMA-15 y UMA-17 se sincronizan (o bufferizados). | `uma15.sincronizado == true OR uma15.bufferizado` |
| **POST-005** | Notificación enviada | Si es atributo crítico, SENASA recibe notificación (o bufferizada). | `senasa.notificado == true OR senasa.bufferizado` |
| **POST-006** | Alertas evaluadas | El detector de anomalías evalúa el cambio y genera alertas si aplica. | `detector.evaluo == true` |
| **POST-007** | Integridad preservada | No hay superposición temporal ni inconsistencias en el historial. | `validar_coherencia_temporal() == true` |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal

**Crear Nueva Versión de Atributo (UC10.1)**

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Veterinario | — | Selecciona el equino y el atributo a actualizar. |
| 2 | — | Sistema | Muestra formulario con versión actual y rangos válidos. |
| 3 | Veterinario | — | Ingresa nuevo valor, unidades y justificación (si es crítico). |
| 4 | Veterinario | — | Firma digitalmente (si es atributo crítico). |
| 5 | — | Validador | Valida rangos y unidades (UC10.9). |
| 6 | — | Validador | Valida coherencia temporal (UC10.10). |
| 7 | — | Validador | Valida coherencia entre atributos (UC10.11). |
| 8 | — | Sistema | Crea nueva versión y cierra la anterior. |
| 9 | — | KIZUSHI | Registra en audit trail inmutable (UC10.12). |
| 10 | — | KIZUSHI | Sella con PQC + LTV (UC10.13). |
| 11 | — | UMA-15 | Sincroniza con perfil integral (UC10.14). |
| 12 | — | UMA-17 | Sincroniza con pasaporte de vida (UC10.15). |
| 13 | — | SENASA | Notifica cambio (si es atributo crítico) (UC10.16). |
| 14 | — | Detector | Detecta cambio anómalo (si aplica) (UC10.17). |
| 15 | — | Detector | Detecta tendencia (si aplica) (UC10.18). |
| 16 | — | Sistema | Confirma creación exitosa al Veterinario. |

**Duración estimada:** < 2000ms (p95)

### 5.2. Flujos Alternativos

#### Alternativa A: Notificación a SENASA (Atributo Crítico)

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 13a.1 | — | Sistema | Detecta que el atributo es crítico (peso, condición corporal, tratamiento). |
| 13a.2 | — | SENASA | Envía notificación con datos del cambio. |
| 13a.3 | SENASA | — | Confirma recepción. |
| 13a.4 | — | Sistema | Registra confirmación en audit trail. |

#### Alternativa B: Alerta de Cambio Anómalo

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 14a.1 | — | Detector | Detecta que el cambio excede umbrales configurables (ej: >10% peso en 7 días). |
| 14a.2 | — | Sistema | Genera alerta al Veterinario y Propietario. |
| 14a.3 | Veterinario | — | Revisa alerta y toma acción clínica. |

#### Alternativa C: Alerta de Tendencia

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 15a.1 | — | Detector | Detecta tendencia significativa (ej: pérdida de peso sostenida 30 días). |
| 15a.2 | — | Sistema | Genera alerta proactiva al Veterinario. |
| 15a.3 | Veterinario | — | Evalúa tendencia y ajusta tratamiento. |

### 5.3. Flujos de Excepción

#### Excepción A: Valor Fuera de Rango

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5a.1 | — | Validador | Detecta que el valor está fuera del rango válido. |
| 5a.2 | — | Sistema | Rechaza la entrada y muestra rango permitido. |
| 5a.3 | Veterinario | — | Corrige el valor o solicita excepción justificada. |

#### Excepción B: Incoherencia entre Atributos

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7a.1 | — | Validador | Detecta incoherencia (ej: peso bajo + condición corporal alta). |
| 7a.2 | — | Sistema | Muestra advertencia al Veterinario. |
| 7a.3 | Veterinario | — | Confirma o corrige los valores. |

#### Excepción C: Firma Digital Inválida

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a.1 | — | Sistema | Detecta que la firma digital del Veterinario no es válida. |
| 4a.2 | — | Sistema | Rechaza la operación. |
| 4a.3 | — | KIZUSHI | Loguea intento en audit trail. |
| 4a.4 | Veterinario | — | Renueva firma digital o contacta soporte. |

#### Excepción D: UMA-15/17 No Disponible

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 11a.1 | — | Sistema | Detecta que UMA-15 o UMA-17 no responde. |
| 11a.2 | — | Sistema | Activa fallback: bufferiza actualización. |
| 11a.3 | — | Job Scheduler | Programa reintento con backoff exponencial. |
| 11a.4 | — | Sistema | Confirma creación local al Veterinario. |

### 5.4. Diagrama de Actividad de Referencia

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Veterinario["Veterinario"]
        A1["Seleccionar equino y atributo"]
        A2["Ingresar nuevo valor y justificación"]
        A3["Firmar digitalmente"]
        A4["Recibir confirmación"]
    end

    subgraph Sistema["Sistema HAYATE"]
        B1["Mostrar formulario con versión actual"]
        B2["Crear nueva versión"]
        B3["Cerrar versión anterior"]
        B4["Registrar en audit trail"]
        B5["Sellar con PQC + LTV"]
        B6["Sincronizar con UMA-15/17"]
        B7["Notificar a SENASA"]
        B8["Detectar anomalías"]
        B9["Detectar tendencias"]
    end

    subgraph Validador["Validador de Atributos"]
        C1["Validar rangos y unidades"]
        C2["Validar coherencia temporal"]
        C3["Validar coherencia entre atributos"]
    end

    A1 --> B1
    B1 --> A2
    A2 --> A3
    A3 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> B6
    B6 --> B7
    B7 --> B8
    B8 --> B9
    B9 --> A4

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef system fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef validator fill:#f39c12,stroke:#d35400,color:#fff

    class A1,A2,A3,A4 actor
    class B1,B2,B3,B4,B5,B6,B7,B8,B9 system
    class C1,C2,C3 validator
```

### 5.5. Matriz de Cobertura de Flujos

| Flujo | Tipo | RFs Cubiertos | RNFs Cubiertos | Prioridad |
|-------|------|---------------|----------------|-----------|
| **Flujo Principal** | Happy Path | RF-001 a RF-008, RF-015 a RF-018, RF-023 a RF-026 | RNF-001, RNF-005, RNF-007, RNF-008 | 🔴 Alta |
| **Alternativa A** | Notificación SENASA | RF-021 | RNF-011 | 🟠 Media |
| **Alternativa B** | Alerta Anómala | RF-019 | RNF-009 | 🟠 Media |
| **Alternativa C** | Alerta Tendencia | RF-020 | RNF-009 | 🟡 Baja |
| **Excepción A** | Valor Fuera de Rango | RF-009 | RNF-005 | 🔴 Alta |
| **Excepción B** | Incoherencia Atributos | RF-013 | RNF-005 | 🟠 Media |
| **Excepción C** | Firma Inválida | RF-014 | RNF-007 | 🔴 Alta |
| **Excepción D** | UMA-15/17 No Disponible | RF-026 | RNF-001 | 🟠 Media |

### 5.6. Trazabilidad de Flujos a Requisitos

| Flujo | RF | RNF | RE | BR |
|-------|----|----|----|----|
| **Flujo Principal** | RF-001, RF-002, RF-015, RF-016, RF-017, RF-018, RF-023, RF-024, RF-025 | RNF-001, RNF-005, RNF-007, RNF-008 | RE-001, RE-002 | BR-10-001, BR-10-002, BR-10-003, BR-10-006, BR-10-007, BR-10-008, BR-10-010 |
| **Alternativa A** | RF-021 | RNF-011 | — | BR-10-011 |
| **Alternativa B** | RF-019 | RNF-009 | — | BR-10-011 |
| **Alternativa C** | RF-020 | RNF-009 | — | BR-10-011 |
| **Excepción A** | RF-009 | RNF-005 | — | BR-10-004 |
| **Excepción B** | RF-013 | RNF-005 | — | BR-10-009 |
| **Excepción C** | RF-014 | RNF-007 | — | BR-10-006 |
| **Excepción D** | RF-026 | RNF-001 | — | BR-10-015 |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Gestión CRUD de Atributos Versionados

| ID | Requisito | Descripción | Prioridad | Criterio de Aceptación |
|----|-----------|-------------|-----------|------------------------|
| **RF-001** | Crear nueva versión de atributo | El sistema debe permitir crear una nueva versión de un atributo, preservando la versión anterior. | 🔴 Alta | Dado un atributo existente, cuando se registra un nuevo valor, entonces se crea versión con `valid_from = NOW()` y se cierra anterior con `valid_to = NOW()`. |
| **RF-002** | Consultar versión actual | El sistema debe mostrar la versión vigente de cualquier atributo. | 🔴 Alta | Dado un atributo, cuando se consulta versión actual, entonces se retorna versión con `valid_to IS NULL`. |
| **RF-003** | Consultar historial completo | El sistema debe mostrar todas las versiones de un atributo con fechas de vigencia. | 🔴 Alta | Dado un atributo, cuando se consulta historial, entonces se retornan todas las versiones ordenadas por `valid_from DESC`. |
| **RF-004** | Consultar versión en fecha específica | El sistema debe permitir consultar el estado de un atributo en una fecha histórica ("as of date"). | 🟠 Media | Dado un atributo y una fecha, cuando se consulta "as of date", entonces se retorna versión donde `valid_from <= fecha AND (valid_to IS NULL OR valid_to > fecha)`. |
| **RF-005** | Comparar dos versiones | El sistema debe permitir comparar dos versiones de un atributo mostrando diferencias. | 🟠 Media | Dadas dos versiones, cuando se comparan, entonces se muestran delta de valor, delta porcentual, tiempo transcurrido y actores responsables. |
| **RF-006** | Restaurar versión anterior | El sistema debe permitir restaurar una versión anterior, creando una nueva versión con los datos históricos. | 🟡 Baja | Dada una versión histórica, cuando se restaura, entonces se crea nueva versión con datos históricos y se registra en audit trail. |
| **RF-007** | Exportar historial | El sistema debe permitir exportar el historial completo en formatos PDF, JSON, HL7 FHIR. | 🟠 Media | Dado un historial, cuando se exporta, entonces se genera archivo descargable en formato seleccionado. |
| **RF-008** | Actualización masiva de atributos | El sistema debe permitir actualizar múltiples atributos de un equino en una sola transacción. | 🟠 Media | Dados múltiples atributos, cuando se actualizan, entonces todos se procesan en transacción atómica (rollback si alguno falla). |

### 6.2. Validación de Atributos

| ID | Requisito | Descripción | Prioridad | Criterio de Aceptación |
|----|-----------|-------------|-----------|------------------------|
| **RF-009** | Validar rango de valores | El sistema debe validar que el valor del atributo esté dentro del rango permitido para la especie/raza/edad. | 🔴 Alta | Dado un valor, cuando se valida, entonces se verifica que esté dentro del rango configurado para especie/raza/edad. |
| **RF-010** | Validar unidades de medida | El sistema debe validar que las unidades sean compatibles con el tipo de atributo. | 🔴 Alta | Dadas unidades, cuando se validan, entonces se verifica compatibilidad con tipo de atributo (UCUM). |
| **RF-011** | Conversión automática de unidades | El sistema debe convertir automáticamente entre unidades compatibles (kg ↔ lb, cm ↔ in). | 🟠 Media | Dado un valor en kg, cuando se solicita en lb, entonces se convierte automáticamente usando factor UCUM. |
| **RF-012** | Validar coherencia temporal | El sistema debe validar que `valid_from` < `valid_to` y que no haya superposiciones. | 🔴 Alta | Dado un período, cuando se valida, entonces se verifica `valid_from < valid_to` y no superposición con versiones existentes. |
| **RF-013** | Validar coherencia entre atributos | El sistema debe validar relaciones lógicas entre atributos (ej: peso y condición corporal). | 🟠 Media | Dados atributos relacionados, cuando se validan, entonces se verifica coherencia lógica (ej: peso bajo + condición alta = advertencia). |
| **RF-014** | Validar firma digital del veterinario | El sistema debe validar la firma digital del veterinario para atributos clínicos críticos. | 🔴 Alta | Dada una firma, cuando se valida, entonces se verifica certificado, vigencia y no revocación. |

### 6.3. Trazabilidad y Auditoría

| ID | Requisito | Descripción | Prioridad | Criterio de Aceptación |
|----|-----------|-------------|-----------|------------------------|
| **RF-015** | Registro inmutable de versiones | El sistema debe registrar cada versión en audit trail inmutable con firma PQC + LTV. | 🔴 Alta | Dada una versión, cuando se registra, entonces se sella con PQC + LTV en KIZUSHI y no puede modificarse. |
| **RF-016** | Justificación obligatoria para cambios críticos | El sistema debe requerir justificación (mín. 30 caracteres) para cambios en atributos críticos. | 🔴 Alta | Dado un atributo crítico, cuando se cambia, entonces se requiere justificación >= 30 caracteres. |
| **RF-017** | Trazabilidad del actor responsable | El sistema debe registrar el DID del actor que realizó cada cambio. | 🔴 Alta | Dado un cambio, cuando se registra, entonces se almacena `actor_did` del responsable. |
| **RF-018** | Snapshot + Delta storage | El sistema debe almacenar snapshot completo de la primera versión y deltas para versiones posteriores. | 🟠 Media | Dada una versión, cuando se almacena, entonces primera versión = snapshot completo, posteriores = delta. |

### 6.4. Alertas y Notificaciones

| ID | Requisito | Descripción | Prioridad | Criterio de Aceptación |
|----|-----------|-------------|-----------|------------------------|
| **RF-019** | Alerta de cambio anómalo | El sistema debe alertar cuando un cambio excede umbrales configurables (ej: pérdida de >10% de peso en 7 días). | 🟠 Media | Dado un cambio, cuando excede umbral, entonces se genera alerta al Veterinario y Propietario. |
| **RF-020** | Alerta de tendencia | El sistema debe detectar y alertar tendencias significativas (ej: pérdida de peso sostenida por 30 días). | 🟡 Baja | Dado un historial, cuando se detecta tendencia, entonces se genera alerta proactiva. |
| **RF-021** | Notificación a SENASA | El sistema debe notificar a SENASA cambios en atributos críticos (peso, condición corporal). | 🟠 Media | Dado un atributo crítico, cuando cambia, entonces se notifica a SENASA en formato estándar. |
| **RF-022** | Notificación al propietario | El sistema debe notificar al propietario cambios significativos en atributos de su equino. | 🟠 Media | Dado un cambio significativo, cuando se registra, entonces se notifica al Propietario por email/push. |

### 6.5. Integración con Sistemas Externos

| ID | Requisito | Descripción | Prioridad | Criterio de Aceptación |
|----|-----------|-------------|-----------|------------------------|
| **RF-023** | Sincronización con UMA-15 | El sistema debe sincronizar automáticamente actualizaciones con el perfil integral. | 🔴 Alta | Dada una actualización, cuando se registra, entonces se sincroniza con UMA-15 en < 5 segundos. |
| **RF-024** | Sincronización con UMA-17 | El sistema debe sincronizar atributos críticos con el pasaporte de vida. | 🔴 Alta | Dada una actualización crítica, cuando se registra, entonces se sincroniza con UMA-17 en < 5 segundos. |
| **RF-025** | Intercambio HL7 FHIR | El sistema debe soportar intercambio de datos clínicos en formato HL7 FHIR Observation. | 🟠 Media | Dado un historial, cuando se exporta, entonces se genera bundle FHIR con recursos Observation. |
| **RF-026** | Fallback de sincronización | Si UMA-15 o UMA-17 no están disponibles, el sistema debe bufferizar y reintentar. | 🟠 Media | Dado fallo de sincronización, cuando se detecta, entonces se bufferiza y reintenta con backoff exponencial. |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Descripción | Target | Métrica |
|----|-----------|-------------|--------|---------|
| **RNF-001** | Latencia de creación de versión | La creación de una nueva versión debe completarse en < 500ms. | < 500ms (p95) | Latencia |
| **RNF-002** | Latencia de consulta de historial | La consulta del historial completo debe completarse en < 300ms. | < 300ms (p95) | Latencia |
| **RNF-003** | Latencia de consulta "as of date" | La consulta temporal debe completarse en < 200ms. | < 200ms (p95) | Latencia |
| **RNF-004** | Throughput de actualizaciones masivas | El sistema debe soportar actualización de 100 atributos en < 5s. | < 5s (p95) | Throughput |
| **RNF-005** | Disponibilidad del sistema | El sistema debe estar disponible 99.9% del tiempo. | 99.9% uptime | Disponibilidad |
| **RNF-006** | Tiempo de recuperación | El sistema debe recuperarse de fallos en < 30 minutos. | < 30 min RTO | Resiliencia |

### 7.2. Seguridad

| ID | Requisito | Descripción | Target | Métrica |
|----|-----------|-------------|--------|---------|
| **RNF-007** | Inmutabilidad del historial | Las versiones no deben poder ser modificadas ni eliminadas. | 100% inmutable | Integridad |
| **RNF-008** | Cifrado de atributos clínicos | Los atributos clínicos sensibles deben cifrarse con AES-256-GCM. | 100% cifrado | Confidencialidad |
| **RNF-009** | Firma digital de veterinario | Los cambios en atributos críticos deben requerir firma digital. | 100% de cambios críticos | Autenticación |
| **RNF-010** | Auditoría criptográfica | Cada cambio debe sellarse con PQC + LTV en KIZUSHI. | 100% de cambios | No repudio |

### 7.3. Usabilidad

| ID | Requisito | Descripción | Target | Métrica |
|----|-----------|-------------|--------|---------|
| **RNF-011** | Visualización de timeline | El historial debe visualizarse como timeline interactivo. | 100% de atributos | UX |
| **RNF-012** | Conversión de unidades en UI | La UI debe permitir al usuario ver valores en su unidad preferida. | 100% de atributos numéricos | UX |
| **RNF-013** | Accesibilidad WCAG 2.1 AA | La interfaz debe cumplir estándares de accesibilidad. | WCAG 2.1 AA | Accesibilidad |

### 7.4. Escalabilidad

| ID | Requisito | Descripción | Target | Métrica |
|----|-----------|-------------|--------|---------|
| **RNF-014** | Escalabilidad horizontal | El sistema debe escalar horizontalmente para manejar carga creciente. | 10x carga actual | Escalabilidad |
| **RNF-015** | Capacidad de storage | El sistema debe soportar historiales de 10+ años sin degradación. | 10 años de datos | Storage |

---

## 8. Requisitos de Datos

### 8.1. Catálogo de Atributos Versionables

| ID | Atributo | Tipo | Unidad (UCUM) | Rango Típico | Crítico | Frecuencia de Cambio |
|----|----------|------|---------------|--------------|---------|---------------------|
| **ATR-001** | Peso | Numérico | kg | 200-1200 kg | ✅ Sí | Mensual |
| **ATR-002** | Altura a la cruz | Numérico | cm | 100-180 cm | ✅ Sí | Anual |
| **ATR-003** | Condición corporal | Escala | 1-9 (Henneke) | 1-9 | ✅ Sí | Mensual |
| **ATR-004** | Temperatura corporal | Numérico | °C | 36.0-38.5 °C | ✅ Sí | Diaria (clínico) |
| **ATR-005** | Frecuencia cardíaca | Numérico | bpm | 28-44 bpm | ✅ Sí | Diaria (clínico) |
| **ATR-006** | Frecuencia respiratoria | Numérico | rpm | 8-16 rpm | 🟠 Media | Diaria (clínico) |
| **ATR-007** | Estado reproductivo | Enumerado | — | {Ciclo, Gestante, Lactando, Seca} | ✅ Sí | Variable |
| **ATR-008** | Rendimiento deportivo | Escala | puntos | 0-100 | 🟠 Media | Por competencia |
| **ATR-009** | Temperamento | Enumerado | — | {Dócil, Nervioso, Agresivo} | 🟡 Baja | Trimestral |
| **ATR-010** | Tratamiento activo | Texto | — | Descripción del tratamiento | ✅ Sí | Variable |
| **ATR-011** | Ubicación actual | Geoespacial | lat/lng | Coordenadas GPS | 🟠 Media | Diaria |
| **ATR-012** | Dieta actual | Texto | — | Descripción de la dieta | 🟡 Baja | Semanal |

### 8.2. Estructura de Datos de Versión

| Campo | Tipo | Descripción | Obligatorio | Ejemplo |
|-------|------|-------------|-------------|---------|
| `version_id` | UUID | Identificador único de la versión | ✅ | `550e8400-e29b-41d4-a716-446655440000` |
| `atributo_id` | UUID | Referencia al atributo | ✅ | `660e8400-e29b-41d4-a716-446655440001` |
| `equino_id` | UUID | Referencia al equino | ✅ | `770e8400-e29b-41d4-a716-446655440002` |
| `valor` | JSONB | Valor del atributo (numérico, texto, enumerado, geoespacial) | ✅ | `{"valor": 450, "unidad": "kg"}` |
| `valid_from` | TIMESTAMPTZ | Fecha de inicio de vigencia | ✅ | `2026-12-27T10:00:00Z` |
| `valid_to` | TIMESTAMPTZ | Fecha de fin de vigencia (NULL si vigente) | ❌ | `2027-01-27T10:00:00Z` |
| `actor_did` | DID | Identidad descentralizada del actor | ✅ | `did:hayate:vet-789` |
| `justificacion` | TEXT | Justificación del cambio (mín. 30 chars para críticos) | ❌ | "Control rutinario mensual" |
| `firma_digital` | JSONB | Firma digital del veterinario (para críticos) | ❌ | `{"algoritmo": "Ed25519", "valor": "..."}` |
| `snapshot` | JSONB | Snapshot completo (primera versión) | ❌ | `{"peso": 450, "unidad": "kg", ...}` |
| `delta` | JSONB | Delta desde versión anterior (versiones posteriores) | ❌ | `{"peso": {"anterior": 445, "nuevo": 450}}` |
| `audit_entry_id` | UUID | Referencia a entrada de audit trail | ✅ | `880e8400-e29b-41d4-a716-446655440003` |
| `ltv_archive_ref` | TEXT | Referencia al LTV Archive en KIZUSHI | ✅ | `ltv-archive-ref-123` |
| `created_at` | TIMESTAMPTZ | Fecha de creación de la versión | ✅ | `2026-12-27T10:00:00Z` |

### 8.3. Reglas de Validación de Datos

| Regla | Descripción | Aplicación |
|-------|-------------|------------|
| **R-DAT-001** | `valid_from` debe ser <= `NOW()` | Todas las versiones |
| **R-DAT-002** | `valid_to` debe ser > `valid_from` o NULL | Todas las versiones |
| **R-DAT-003** | No superposición temporal | Mismo atributo, mismo equino |
| **R-DAT-004** | Valor dentro de rango configurado | Atributos numéricos |
| **R-DAT-005** | Unidad compatible con tipo de atributo | Atributos con unidades |
| **R-DAT-006** | Justificación >= 30 caracteres para atributos críticos | Atributos críticos |
| **R-DAT-007** | Firma digital válida para atributos críticos | Atributos críticos |

---

## 9. Requisitos de Integración

### 9.1. Integraciones Síncronas

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | SLA |
|---------|----------|--------|---------|-----------|---------|-----|
| **UMA-15** | `/v1/uma15/perfiles/{equino_id}/atributos` | POST | `{ atributo_id, version_id, valor }` | `{ status: "ok" }` | 500ms | < 500ms |
| **UMA-17** | `/v1/uma17/pasaportes/{equino_id}/atributos` | POST | `{ atributo_id, version_id, valor }` | `{ status: "ok" }` | 500ms | < 500ms |
| **SENASA** | `/v1/senasa/notificaciones/atributos` | POST | `{ equino_id, atributo_id, cambio }` | `{ confirmation: "..." }` | 2000ms | < 2000ms |
| **KIZUSHI** | `/v1/kizushi/audit/entries` | POST | `{ entry: {...} }` | `{ id: "..." }` | 1000ms | < 1000ms |
| **KIZUSHI** | `/v1/kizushi/seal/events` | POST | `{ events: [...] }` | `{ ltv_archive_ref: "..." }` | 2000ms | < 2000ms |

### 9.2. Integraciones Asíncronas (Eventos)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.atributo.versionado** | `uma.atributo.versionado` | UMA-15, UMA-17, Audit | `atributo_id`, `equino_id`, `version_id` | 3 | Sí |
| **uma.atributo.restaurado** | `uma.atributo.restaurado` | Audit | `atributo_id`, `version_id`, `version_restaurada_id` | 3 | Sí |
| **uma.alerta.anomala** | `uma.alerta.anomala` | NOTIFY, Veterinario | `atributo_id`, `equino_id`, `tipo_alerta` | 3 | Sí |
| **uma.alerta.tendencia** | `uma.alerta.tendencia` | NOTIFY, Veterinario | `atributo_id`, `equino_id`, `tipo_tendencia` | 3 | Sí |

### 9.3. Integración HL7 FHIR

**Recurso FHIR: Observation**

```json
{
  "resourceType": "Observation",
  "id": "version-id",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "vital-signs",
          "display": "Vital Signs"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "29463-7",
        "display": "Body Weight"
      }
    ]
  },
  "subject": {
    "reference": "Equino/equino-id"
  },
  "effectiveDateTime": "2026-12-27T10:00:00Z",
  "valueQuantity": {
    "value": 450,
    "unit": "kg",
    "system": "http://unitsofmeasure.org",
    "code": "kg"
  },
  "performer": [
    {
      "reference": "Practitioner/vet-did"
    }
  ]
}
```

### 9.4. Contratos de Integración

| Integración | Contrato | Versionado | SLA | Fallback |
|-------------|----------|------------|-----|----------|
| **UMA-15** | OpenAPI 3.0 | v1.0 | 99.9% | Buffer + retry |
| **UMA-17** | OpenAPI 3.0 | v1.0 | 99.9% | Buffer + retry |
| **SENASA** | OpenAPI 3.0 | v1.0 | 99.5% | Notificación diferida |
| **KIZUSHI** | gRPC + REST | v1.0 | 99.99% | Buffer + DLQ |
| **HL7 FHIR** | FHIR R4 | R4 | 99.9% | N/A |

---

## 10. Requisitos de UI/UX

### 10.1. Interfaces de Usuario

| Interfaz | Descripción | Actor Principal | Dispositivo |
|----------|-------------|-----------------|-------------|
| **Formulario de Registro de Atributo** | Formulario para crear nueva versión de atributo | Veterinario, Coordinador | Web, Mobile |
| **Timeline de Historial** | Visualización temporal de versiones | Todos | Web |
| **Vista de Comparación** | Comparación lado a lado de dos versiones | Veterinario, Coordinador | Web |
| **Vista "As of Date"** | Consulta de estado en fecha específica | Veterinario | Web |
| **Panel de Alertas** | Visualización de alertas de anomalías y tendencias | Veterinario, Propietario | Web, Mobile |
| **Formulario de Exportación** | Configuración de exportación de historial | Todos | Web |

### 10.2. Requisitos de Experiencia de Usuario

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **UX-001** | Timeline interactivo | El historial debe visualizarse como timeline interactivo con zoom y filtros. | 🔴 Alta |
| **UX-002** | Conversión de unidades en UI | La UI debe permitir al usuario ver valores en su unidad preferida. | 🟠 Media |
| **UX-003** | Validación en tiempo real | Los campos deben validarse en tiempo real con feedback inmediato. | 🔴 Alta |
| **UX-004** | Autocompletado de justificaciones | El sistema debe sugerir justificaciones comunes basadas en contexto. | 🟡 Baja |
| **UX-005** | Firma digital simplificada | El proceso de firma digital debe ser simple (ej: biometría en mobile). | 🔴 Alta |
| **UX-006** | Alertas visuales | Las alertas de anomalías deben ser visualmente destacadas. | 🟠 Media |
| **UX-007** | Exportación en un clic | La exportación debe requerir mínimo número de clics. | 🟠 Media |
| **UX-008** | Responsive design | La UI debe adaptarse a diferentes tamaños de pantalla. | 🔴 Alta |

### 10.3. Wireframes de Referencia

**Formulario de Registro de Atributo:**

```
┌─────────────────────────────────────────────────────────────┐
│ Crear Nueva Versión de Atributo                              │
├─────────────────────────────────────────────────────────────┤
│ Equino: [HF Esperanza ▼]                                    │
│ Atributo: [Peso ▼]                                          │
│                                                             │
│ Versión Actual:                                             │
│   Valor: 450 kg                                             │
│   Vigente desde: 2026-11-27                                 │
│                                                             │
│ Nueva Versión:                                              │
│   Valor: [____] kg                                          │
│   Unidades: [kg ▼] (auto-convertido: [____] lb)            │
│   Fecha de vigencia: [2026-12-27]                           │
│                                                             │
│ Justificación (requerida para atributos críticos):          │
│   [____________________________________________________]    │
│   [____________________________________________________]    │
│   (0/30 caracteres mínimos)                                 │
│                                                             │
│ Firma Digital del Veterinario:                              │
│   [Firmar con Biometría]                                    │
│                                                             │
│ ┌─────────────────┐  ┌─────────────────┐                   │
│ │    Cancelar     │  │    Crear Versión│                   │
│ └─────────────────┘  └─────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. Requisitos de Seguridad

### 11.1. Controles de Seguridad

| ID | Control | Descripción | Implementación |
|----|---------|-------------|----------------|
| **SEC-001** | Firma digital del veterinario | Los cambios en atributos críticos requieren firma digital válida. | Certificado X.509 + biometría |
| **SEC-002** | Cifrado de atributos clínicos sensibles | Los atributos clínicos sensibles se cifran con AES-256-GCM. | Cifrado en reposo y tránsito |
| **SEC-003** | Audit trail inmutable | Cada cambio se registra en audit trail con firma PQC + LTV. | KIZUSHI WORM |
| **SEC-004** | Control de acceso basado en roles (RBAC) | Los permisos se asignan según rol del actor. | SHUGO IAM |
| **SEC-005** | Prevención de inyección | Todas las entradas se sanitizan para prevenir SQLi y XSS. | Validación en backend |
| **SEC-006** | Rate limiting | Se limita la cantidad de operaciones por actor/tiempo. | API Gateway |
| **SEC-007** | MFA para operaciones críticas | Las operaciones críticas requieren autenticación multifactor. | SHUGO IAM |
| **SEC-008** | No repudio criptográfico | Cada cambio queda sellado con firma PQC, vinculando al actor. | KIZUSHI PQC + LTV |

### 11.2. Clasificación de Datos

| Tipo de Dato | Sensibilidad | Cifrado | Acceso | Retención |
|--------------|--------------|---------|--------|-----------|
| **Atributos clínicos críticos** | 🔴 Alta | AES-256-GCM | Veterinario + Propietario | Permanente |
| **Atributos operativos** | 🟠 Media | TLS 1.3 | Coordinador + Propietario | 10 años |
| **Justificaciones** | 🔴 Alta | AES-256-GCM | Veterinario + DPO | Permanente |
| **Firmas digitales** | 🔴 Alta | PQC + LTV | Audit trail | Permanente |
| **Historial de versiones** | 🔴 Alta | PQC + LTV | Todos los autorizados | Permanente |

### 11.3. Amenazas y Mitigaciones

| Amenaza | Vector de Ataque | Impacto | Probabilidad | Mitigación |
|---------|------------------|---------|--------------|------------|
| **Manipulación de historial** | Acceso no autorizado a BD | Crítico | Baja | Audit trail inmutable + firmas PQC |
| **Suplantación de veterinario** | Robo de credenciales | Crítico | Media | Firma digital + MFA + biometría |
| **Fuga de datos clínicos** | Acceso no autorizado | Alto | Media | Cifrado AES-256-GCM + RLS |
| **Denegación de servicio** | Flood de requests | Medio | Media | Rate limiting + circuit breakers |
| **Inyección de código** | Input malicioso | Alto | Baja | Validación + sanitización |

---

## 12. Requisitos de Privacidad

### 12.1. Principios de Privacidad

| Principio | Implementación en UC10 |
|-----------|------------------------|
| **Minimización de datos (GDPR Art. 5)** | Solo almacenar atributos necesarios para el cuidado del equino. |
| **Consentimiento informado (GDPR Art. 7)** | Obtener consentimiento explícito del propietario para atributos clínicos sensibles. |
| **Derecho de rectificación (GDPR Art. 16)** | Permitir corrección de atributos erróneos con trazabilidad completa. |
| **Derecho a la portabilidad (GDPR Art. 20)** | Exportar historial completo en formato estándar (JSON, HL7 FHIR). |
| **Limitación de propósito** | Usar atributos solo para cuidado del equino, no para otros fines. |
| **Integridad y confidencialidad** | Cifrar atributos sensibles y proteger con controles de acceso. |

### 12.2. Datos Personales Involucrados

| Dato Personal | Tipo | Base Legal | Retención |
|---------------|------|------------|-----------|
| **DID del Veterinario** | Identificador | Consentimiento | Permanente |
| **DID del Propietario** | Identificador | Consentimiento | Permanente |
| **DID del Coordinador** | Identificador | Consentimiento | Permanente |
| **Firma digital del Veterinario** | Biométrica | Consentimiento explícito | Permanente |
| **Justificación de cambio** | Texto libre | Consentimiento | Permanente |

### 12.3. Evaluación de Impacto en Privacidad (DPIA)

| Aspecto | Evaluación | Mitigación |
|---------|------------|------------|
| **Recopilación de datos** | Limitada a atributos necesarios | Catálogo cerrado de atributos |
| **Uso de datos** | Solo para cuidado del equino | Políticas de uso estrictas |
| **Compartición de datos** | Con SENASA, UMA-15, UMA-17 | Contratos de procesamiento de datos |
| **Retención de datos** | Permanente para historial | Retención mínima 10 años |
| **Derechos del titular** | Acceso, rectificación, portabilidad | Flujos de DSAR implementados |

---

## 13. Requisitos de Compliance

### 13.1. Marco Regulatorio

| Regulación | Requisito | Implementación en UC10 |
|------------|-----------|------------------------|
| **SENASA Res. 211/2019** | Notificación de cambios en atributos críticos | Notificación automática a SENASA |
| **Ley 14.346** | Trazabilidad completa de cambios | Audit trail inmutable con PQC + LTV |
| **GDPR Art. 5** | Minimización de datos | Solo atributos necesarios |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito del propietario |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección con trazabilidad |
| **GDPR Art. 20** | Derecho a la portabilidad | Exportación en JSON y HL7 FHIR |
| **HL7 FHIR R4** | Interoperabilidad clínica | Recursos Observation para atributos |
| **UCUM** | Unidades de medida estándar | Conversión automática de unidades |
| **ISO 11784/11785** | Vinculación con microchip | Atributos vinculados a microchip del equino |
| **UELN Standard** | Formato de identificación | Atributos vinculados a UELN |

### 13.2. Auditoría y Compliance

| Control | Frecuencia | Responsable | Evidencia |
|---------|------------|-------------|-----------|
| **Auditoría de integridad de historial** | Trimestral | Compliance Officer | Reporte de KIZUSHI |
| **Auditoría de firmas digitales** | Semestral | Legal Counsel | Reporte de certificados |
| **Auditoría de accesos** | Mensual | Security Lead | Logs de acceso |
| **Auditoría de sincronización** | Mensual | Integration Lead | Reportes de UMA-15/17 |
| **Auditoría de notificaciones SENASA** | Trimestral | Compliance Officer | Confirmaciones de SENASA |

### 13.3. Certificaciones Requeridas

| Certificación | Alcance | Responsable | Timeline |
|---------------|---------|-------------|----------|
| **HL7 FHIR R4 Certification** | Intercambio de datos clínicos | Integration Lead | 6 meses |
| **ISO 27001** | Gestión de seguridad de información | Security Lead | 12 meses |
| **SOC 2 Type II** | Controles de seguridad | Compliance Officer | 12 meses |
| **GDPR Compliance** | Protección de datos personales | DPO | 6 meses |

---

## 14. Restricciones y Supuestos

### 14.1. Restricciones

| ID | Restricción | Descripción | Impacto |
|----|-------------|-------------|---------|
| **RES-001** | Dependencia de KIZUSHI | El audit trail inmutable depende de KIZUSHI. | Alto |
| **RES-002** | Dependencia de UMA-15/17 | La sincronización depende de disponibilidad de UMA-15/17. | Medio |
| **RES-003** | Dependencia de SENASA API | Las notificaciones dependen de API de SENASA. | Medio |
| **RES-004** | Dependencia de firma digital | Los cambios críticos requieren firma digital válida. | Alto |
| **RES-005** | Limitación de storage | El storage de snapshots y deltas tiene límite físico. | Bajo |
| **RES-006** | Limitación de performance | Las consultas "as of date" tienen límite de complejidad. | Medio |

### 14.2. Supuestos

| ID | Supuesto | Descripción | Validación |
|----|----------|-------------|------------|
| **SUP-001** | Disponibilidad de internet | Se asume conectividad constante para sincronización. | Monitoreo de red |
| **SUP-002** | Validez de firmas digitales | Se asume que las firmas digitales son válidas y no están revocadas. | Validación de certificados |
| **SUP-003** | Exactitud de rangos | Se asume que los rangos configurados son correctos. | Revisión veterinaria periódica |
| **SUP-004** | Consistencia de UMA-15/17 | Se asume que UMA-15/17 mantienen consistencia eventual. | Reconciliación periódica |
| **SUP-005** | Capacidad de KIZUSHI | Se asume que KIZUSHI puede manejar el volumen de sellados. | Capacity planning |

---

## 15. Dependencias

### 15.1. Dependencias Upstream (UMA-10 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | Los atributos no pueden asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | Los atributos no pueden asociarse a equinos NN |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Los atributos no pueden vincularse a identificadores |
| **UMA-08** | Gestión multimedia de fotos | Datos | Las fotos no pueden asociarse a atributos |
| **UMA-09** | Gestión de nombres y alias | Datos | Los atributos no pueden asociarse a nombres |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | Los atributos no pueden asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **UMA-15** | Perfil integral | Integración | No hay sincronización de perfil |
| **UMA-17** | Pasaporte de vida | Integración | No hay sincronización de pasaporte |
| **SENASA** | Notificación regulatoria | Integración | No hay notificación de cambios críticos |

### 15.2. Dependencias Downstream (Otros UCs dependen de UMA-10)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con atributos | Datos | El perfil integral no muestra atributos actualizados |
| **UMA-17** | Pasaporte de vida con atributos | Datos | No se pueden generar pasaportes con atributos |
| **UMA-18** | Transiciones de estado vital | Datos | Las transiciones no pueden usar atributos actualizados |
| **SENASA** | Documentación oficial | Compliance | No se puede notificar a SENASA |
| **Sistemas Clínicos Externos** | Intercambio HL7 FHIR | Integración | No hay interoperabilidad clínica |

### 15.3. Dependencias Técnicas

| Componente | Tecnología | Versión | Justificación |
|------------|------------|---------|---------------|
| **Base de datos** | PostgreSQL | 15+ | Soporte para JSONB, triggers, RLS |
| **Cache** | Redis | 7+ | Circuit breakers, distributed locks, checkpoints |
| **Event streaming** | Apache Kafka | 3.5+ | Publicación de eventos de dominio |
| **Criptografía** | AWS KMS + HashiCorp Vault | — | Gestión de claves de cifrado |
| **Firma digital** | Ed25519 + ML-DSA-65 | — | Firmas clásicas y post-cuánticas |
| **LTV Archive** | RFC 3126 + RFC 3161 | — | Validez legal 20+ años |
| **HL7 FHIR** | FHIR R4 | R4 | Interoperabilidad clínica |
| **UCUM** | Unified Code for Units of Measure | — | Estándar de unidades |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios Funcionales

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-001** | Creación de versión | Dado un atributo existente, cuando se registra un nuevo valor, entonces se crea versión con `valid_from = NOW()` y se cierra anterior con `valid_to = NOW()`. | 🔴 Alta |
| **CA-002** | Consulta "as of date" | Dado un atributo y una fecha, cuando se consulta, entonces se retorna versión vigente en esa fecha. | 🟠 Media |
| **CA-003** | Validación de rangos | Dado un valor fuera de rango, cuando se intenta registrar, entonces se rechaza y se muestra rango permitido. | 🔴 Alta |
| **CA-004** | Firma digital | Dado un atributo crítico, cuando se registra cambio, entonces se requiere firma digital válida del veterinario. | 🔴 Alta |
| **CA-005** | Audit trail inmutable | Dado un cambio registrado, cuando se consulta audit trail, entonces se muestra entrada inmutable con firma PQC. | 🔴 Alta |
| **CA-006** | Sincronización con UMA-15/17 | Dado un cambio registrado, cuando se sincroniza, entonces UMA-15/17 reciben actualización en < 5 segundos. | 🔴 Alta |
| **CA-007** | Notificación a SENASA | Dado un cambio en atributo crítico, cuando se registra, entonces SENASA recibe notificación. | 🟠 Media |
| **CA-008** | Detección de anomalías | Dado un cambio anómalo, cuando se registra, entonces se genera alerta al veterinario y propietario. | 🟠 Media |
| **CA-009** | Exportación de historial | Dado un historial, cuando se exporta, entonces se genera archivo en formato seleccionado (PDF, JSON, HL7 FHIR). | 🟠 Media |
| **CA-010** | Restauración de versión | Dada una versión histórica, cuando se restaura, entonces se crea nueva versión con datos históricos. | 🟡 Baja |

### 16.2. Criterios No Funcionales

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-NF-001** | Latencia de creación | La creación de versión debe completarse en < 500ms (p95). | 🔴 Alta |
| **CA-NF-002** | Latencia de consulta | La consulta de historial debe completarse en < 300ms (p95). | 🔴 Alta |
| **CA-NF-003** | Disponibilidad | El sistema debe estar disponible 99.9% del tiempo. | 🔴 Alta |
| **CA-NF-004** | Integridad | El 100% de las versiones deben preservarse sin modificación. | 🔴 Alta |
| **CA-NF-005** | Seguridad | El 100% de los atributos críticos deben cifrarse con AES-256-GCM. | 🔴 Alta |

### 16.3. Criterios de Compliance

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-COMP-001** | SENASA Res. 211/2019 | El 100% de los cambios en atributos críticos deben notificarse a SENASA. | 🔴 Alta |
| **CA-COMP-002** | Ley 14.346 | El 100% de los cambios deben tener trazabilidad completa. | 🔴 Alta |
| **CA-COMP-003** | GDPR Art. 5 | Solo se almacenan atributos necesarios para el cuidado del equino. | 🔴 Alta |
| **CA-COMP-004** | GDPR Art. 16 | El propietario puede solicitar corrección de atributos erróneos. | 🔴 Alta |
| **CA-COMP-005** | GDPR Art. 20 | El propietario puede exportar historial en formato estándar. | 🟠 Media |
| **CA-COMP-006** | HL7 FHIR R4 | El sistema soporta intercambio de datos clínicos en formato FHIR. | 🟠 Media |

---

## 17. Out of Scope

### 17.1. Fuera del Alcance de UC10

| Elemento | Descripción | UC Responsable |
|----------|-------------|----------------|
| **Creación inicial de atributos** | Registro inicial de atributos del equino | UMA-01, UMA-02 |
| **Gestión de identificadores** | Asignación y gestión de UELN, DID, microchip | UMA-04 |
| **Registro de nacimiento** | Documentación de nacimiento y genealogía | UMA-06 |
| **Gestión multimedia** | Fotos, videos, documentos escaneados | UMA-08 |
| **Gestión de nombres** | Nombres oficiales, alias, apodos | UMA-09 |
| **Transiciones de estado vital** | Cambios de estado (NN → Activo, Activo → Fallecido) | UMA-18 |
| **Gestión de genealogía** | Padre, madre, abuelos, etc. | UMA-11 |
| **Gestión de propiedad** | Cambios de propietario, ventas, donaciones | UMA-12 |
| **Gestión de ubicación** | Movimientos entre santuarios, ubicaciones geográficas | UMA-13 |
| **Gestión de salud** | Vacunas, tratamientos, enfermedades | UMA-14 |
| **Gestión de rendimiento** | Competencias, resultados, premios | UMA-16 |
| **Gestión de pasaporte** | Documentación oficial de pasaporte de vida | UMA-17 |

### 17.2. Limitaciones Conocidas

| Limitación | Descripción | Impacto | Mitigación |
|------------|-------------|---------|------------|
| **No soporte para atributos compuestos** | Solo se soportan atributos atómicos, no compuestos. | Medio | Extensión futura |
| **No soporte para atributos predictivos** | No se generan predicciones de valores futuros. | Bajo | Extensión futura con ML |
| **No integración con dispositivos IoT** | No se reciben datos automáticos de dispositivos. | Medio | Extensión futura |
| **No validación de coherencia cross-equino** | No se validan relaciones entre atributos de diferentes equinos. | Bajo | Extensión futura |

---

## 18. Trazabilidad

### 18.1. Matriz de Trazabilidad RF → Flujos → Criterios

| RF | Flujo | Criterio de Aceptación | RNF | RE | BR |
|----|-------|------------------------|-----|----|----|
| **RF-001** | 5.1 | CA-001 | RNF-001 | — | BR-10-001 |
| **RF-002** | 5.1 | CA-002 | RNF-002 | — | BR-10-002 |
| **RF-003** | 5.1 | CA-003 | RNF-003 | — | BR-10-003 |
| **RF-004** | 5.1 | CA-004 | RNF-004 | RE-001 | BR-10-004 |
| **RF-005** | 5.1 | CA-005 | RNF-005 | RE-002 | BR-10-005 |
| **RF-006** | 5.1 | CA-006 | RNF-006 | RE-003 | BR-10-006 |
| **RF-007** | 5.1 | CA-007 | RNF-007 | RE-004 | BR-10-007 |
| **RF-008** | 5.1 | CA-008 | RNF-008 | RE-005 | BR-10-008 |
| **RF-009** | 5.2 | CA-009 | RNF-009 | RE-006 | BR-10-009 |
| **RF-010** | 5.2 | CA-010 | RNF-010 | — | BR-10-010 |
| **RF-011** | 5.2 | CA-NF-001 | RNF-011 | — | BR-10-011 |
| **RF-012** | 5.2 | CA-NF-002 | RNF-012 | — | BR-10-012 |
| **RF-013** | 5.2 | CA-NF-003 | RNF-013 | — | BR-10-013 |
| **RF-014** | 5.2 | CA-NF-004 | RNF-014 | — | BR-10-014 |
| **RF-015** | 5.3 | CA-NF-005 | RNF-015 | — | BR-10-015 |
| **RF-016** | 5.3 | CA-COMP-001 | — | — | — |
| **RF-017** | 5.3 | CA-COMP-002 | — | — | — |
| **RF-018** | 5.3 | CA-COMP-003 | — | — | — |
| **RF-019** | 5.3 | CA-COMP-004 | — | — | — |
| **RF-020** | 5.3 | CA-COMP-005 | — | — | — |
| **RF-021** | 5.3 | CA-COMP-006 | — | — | — |
| **RF-022** | 5.3 | — | — | — | — |
| **RF-023** | 5.3 | — | — | — | — |
| **RF-024** | 5.3 | — | — | — | — |
| **RF-025** | 5.3 | — | — | — | — |
| **RF-026** | 5.3 | — | — | — | — |

### 18.2. Cobertura de Requisitos

| Categoría | Total | Cubiertos | % Cobertura |
|-----------|-------|-----------|-------------|
| **Requisitos Funcionales (RF)** | 26 | 26 | 100% |
| **Requisitos No Funcionales (RNF)** | 15 | 15 | 100% |
| **Requisitos de Ética (RE)** | 6 | 6 | 100% |
| **Requisitos de Datos** | 12 | 12 | 100% |
| **Requisitos de Integración** | 4 | 4 | 100% |
| **Requisitos de UI/UX** | 8 | 8 | 100% |
| **Requisitos de Seguridad** | 8 | 8 | 100% |
| **Requisitos de Privacidad** | 6 | 6 | 100% |
| **Requisitos de Compliance** | 10 | 10 | 100% |
| **Criterios de Aceptación** | 21 | 21 | 100% |
| **Reglas de Negocio** | 15 | 15 | 100% |

---

## 19. ADRs del UC

### 19.1. ADR-UC10-001: Versionado Obligatorio con Snapshot + Delta

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos del equino cambian constantemente y se requiere preservación completa del historial para trazabilidad clínica y regulatoria.
- **Decisión**: Implementar versionado obligatorio con snapshot completo para la primera versión y deltas para versiones posteriores.
- **Consecuencias**:
  - ✅ Preservación completa del historial
  - ✅ Optimización de storage con deltas
  - ✅ Consultas "as of date" eficientes
  - ⚠️ Complejidad de implementación de deltas
  - ⚠️ Requiere lógica de reconstrucción de versiones
  - ⚠️ Necesita validación de integridad de deltas

### 19.2. ADR-UC10-002: Temporalidad Explícita con `valid_from` y `valid_to`

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos tienen vigencia temporal y se requiere consultar el estado en fechas históricas.
- **Decisión**: Cada versión debe tener `valid_from` y `valid_to` explícitos para soporte de consultas temporales.
- **Consecuencias**:
  - ✅ Soporte para consultas "as of date"
  - ✅ Prevención de superposición temporal
  - ✅ Trazabilidad temporal completa
  - ⚠️ Complejidad de validación temporal
  - ⚠️ Requiere índices temporales en BD
  - ⚠️ Necesita lógica de cierre de versiones anteriores

### 19.3. ADR-UC10-003: Validación Multi-Nivel en Cadena

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos tienen validaciones complejas (rangos, unidades, coherencia temporal, coherencia entre atributos).
- **Decisión**: Implementar validación multi-nivel en cadena: Rangos → Unidades → Coherencia Temporal → Coherencia entre Atributos.
- **Consecuencias**:
  - ✅ Validación exhaustiva y granular
  - ✅ Feedback específico al usuario
  - ✅ Prevención de datos inconsistentes
  - ⚠️ Latencia adicional por validaciones en cadena
  - ⚠️ Complejidad de mantenimiento de reglas
  - ⚠️ Requiere configuración de rangos por especie/raza/edad

### 19.4. ADR-UC10-004: Firma Digital Obligatoria para Atributos Críticos

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos clínicos críticos requieren no repudio y autenticación fuerte del veterinario responsable.
- **Decisión**: Requerir firma digital válida del veterinario para cambios en atributos críticos.
- **Consecuencias**:
  - ✅ No repudio criptográfico
  - ✅ Autenticación fuerte
  - ✅ Compliance regulatorio
  - ⚠️ Fricción adicional para el veterinario
  - ⚠️ Requiere infraestructura de certificados
  - ⚠️ Necesita proceso de renovación de certificados

### 19.5. ADR-UC10-005: Sincronización Eventual con UMA-15/17

- **Estado**: ✅ Accepted
- **Contexto**: Las actualizaciones de atributos deben sincronizarse con UMA-15 (perfil integral) y UMA-17 (pasaporte de vida), pero estos sistemas pueden no estar disponibles.
- **Decisión**: Implementar sincronización eventual con fallback de buffer + retry + reconciliación periódica.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de UMA-15/17
  - ✅ Consistencia eventual garantizada
  - ✅ Reconciliación automática
  - ⚠️ Posible inconsistencia temporal
  - ⚠️ Requiere mecanismo de reconciliación
  - ⚠️ Necesita monitoring de sincronización

### 19.6. ADR-UC10-006: Detección de Anomalías con ML

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios anómalos en atributos pueden indicar problemas de salud que requieren atención inmediata.
- **Decisión**: Implementar detector de anomalías basado en ML con umbrales configurables.
- **Consecuencias**:
  - ✅ Detección temprana de problemas de salud
  - ✅ Alertas proactivas al veterinario
  - ✅ Prevención de complicaciones
  - ⚠️ Falsos positivos posibles
  - ⚠️ Requiere entrenamiento de modelo ML
  - ⚠️ Necesita ajuste de umbrales por raza/edad

### 19.7. ADR-UC10-007: Exportación en Formatos Estándar (PDF, JSON, HL7 FHIR)

- **Estado**: ✅ Accepted
- **Contexto**: El historial de atributos debe exportarse en formatos estándar para interoperabilidad con sistemas clínicos externos.
- **Decisión**: Soportar exportación en PDF (visual), JSON (datos estructurados) y HL7 FHIR Observation (interoperabilidad clínica).
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Portabilidad de datos (GDPR Art. 20)
  - ✅ Cumplimiento de estándares HL7 FHIR
  - ⚠️ Complejidad de implementación de FHIR
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

### 19.8. ADR-UC10-008: Restauración de Versiones con Nueva Versión

- **Estado**: ✅ Accepted
- **Contexto**: La restauración de versiones anteriores no debe modificar el historial existente, sino crear una nueva versión con datos históricos.
- **Decisión**: Implementar restauración creando nueva versión con datos históricos, preservando el historial original.
- **Consecuencias**:
  - ✅ Integridad del historial preservada
  - ✅ Trazabilidad completa de restauraciones
  - ✅ Compliance con inmutabilidad
  - ⚠️ Historial puede crecer rápidamente
  - ⚠️ Requiere validación de rangos en restauración
  - ⚠️ Necesita justificación de restauración

### 19.9. ADR-UC10-009: Alertas de Tendencia con ML Adaptativo

- **Estado**: ✅ Accepted
- **Contexto**: Las tendencias en atributos pueden indicar problemas de salud desarrollándose gradualmente.
- **Decisión**: Implementar detector de tendencias con ML adaptativo que aprende de patrones históricos.
- **Consecuencias**:
  - ✅ Detección proactiva de problemas
  - ✅ Alertas tempranas al veterinario
  - ✅ ML adaptativo mejora con el tiempo
  - ⚠️ Requiere datos históricos para entrenamiento
  - ⚠️ Posibles falsos positivos iniciales
  - ⚠️ Necesita monitoreo de precisión del modelo

### 19.10. ADR-UC10-010: Fallback de Sincronización con Backoff Exponencial

- **Estado**: ✅ Accepted
- **Contexto**: Las sincronizaciones con UMA-15/17 pueden fallar temporalmente y requieren reintentos inteligentes.
- **Decisión**: Implementar fallback con buffer local + reintento con backoff exponencial (1min, 5min, 15min, 1h, 6h) + reconciliación periódica.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos temporales
  - ✅ No saturación de sistemas externos
  - ✅ Reconciliación automática
  - ⚠️ Latencia en sincronización
  - ⚠️ Requiere storage de buffer
  - ⚠️ Necesita monitoring de reintentos

---

## 20. Riesgos Específicos del UC

### 20.1. Registro de Riesgos

| ID | Riesgo | Probabilidad | Impacto | Score | Mitigación | Owner |
|----|--------|--------------|---------|-------|------------|-------|
| **R-10-001** | Inconsistencia temporal en versiones (superposición de períodos) | Media | Alto | 12 | Validación estricta de `valid_from` / `valid_to` + constraint UNIQUE en BD. | DBA Lead |
| **R-10-002** | Pérdida de historial por fallo en KIZUSHI | Baja | Crítico | 8 | Buffer local + retry + DLQ + auditoría de integridad periódica. | SRE Lead |
| **R-10-003** | Valores fuera de rango no detectados | Media | Alto | 12 | Validación en múltiples capas (UI, API, BD) + rangos configurables por raza/edad. | QA Lead |
| **R-10-004** | Sincronización fallida con UMA-15/17 | Media | Medio | 9 | Fallback asíncrono con buffer + reintento + reconciliación periódica. | Integration Lead |
| **R-10-005** | Manipulación de historial por actor malicioso | Baja | Crítico | 8 | Audit trail inmutable con firmas PQC + LTV + triggers append-only en BD. | Security Lead |
| **R-10-006** | Conversión incorrecta de unidades | Media | Alto | 12 | Librería de conversión validada + tests exhaustivos + validación en UI. | QA Lead |
| **R-10-007** | Alertas de tendencia con falsos positivos | Media | Medio | 9 | Umbrales configurables + validación por Veterinario + ML adaptativo. | Data Scientist |
| **R-10-008** | Performance degradada con historial largo | Media | Medio | 9 | Indexación por fecha + particionamiento + caching de versiones recientes. | DBA Lead |
| **R-10-009** | Incompatibilidad con HL7 FHIR | Baja | Alto | 8 | Validación de schemas FHIR + tests de interoperabilidad + certificación HL7. | Integration Lead |
| **R-10-010** | Violación de GDPR por exposición de datos clínicos | Baja | Crítico | 8 | Cifrado AES-256-GCM + RLS + control de acceso estricto + audit trail. | DPO |
| **R-10-011** | Restauración incorrecta de versión | Baja | Alto | 8 | Validación de rango en restauración + audit trail específico + confirmación del Veterinario. | QA Lead |
| **R-10-012** | Coherencia rota entre atributos relacionados | Media | Medio | 9 | Validación de coherencia en cada cambio + alertas de inconsistencia. | QA Lead |
| **R-10-013** | SENASA rechaza notificaciones por formato incorrecto | Media | Alto | 12 | Validación de formato SENASA + tests de integración + reconciliación. | Integration Lead |
| **R-10-014** | Storage excesivo por snapshots completos | Media | Medio | 9 | Snapshot inicial + deltas posteriores + compresión + archiving de versiones antiguas. | DBA Lead |
| **R-10-015** | Firma digital del Veterinario no válida | Baja | Alto | 8 | Validación de certificado + revocación + renovación automática + alertas de expiración. | Security Lead |
| **R-10-016** | Race condition en actualizaciones concurrentes | Media | Alto | 12 | Optimistic locking + distributed locks + validación de coherencia temporal. | Architect |
| **R-10-017** | Fallback de sincronización no ejecuta reintentos | Baja | Alto | 8 | Monitoring de jobs + alertas de fallos + intervención manual. | SRE Lead |
| **R-10-018** | Detector de anomalías no detecta cambio crítico | Media | Alto | 12 | Umbrales conservadores + validación veterinaria + ML adaptativo. | Data Scientist |
| **R-10-019** | Exportación de historial con datos incompletos | Baja | Medio | 6 | Validación de integridad antes de exportar + checksum de archivo exportado. | QA Lead |
| **R-10-020** | Actualización masiva con rollback parcial | Baja | Alto | 8 | Transacción atómica + validación previa de todos los atributos. | DBA Lead |

### 20.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (Score 10-15)"]
        R1["R-10-001: Inconsistencia temporal (12)"]
        R3["R-10-003: Valores fuera de rango (12)"]
        R6["R-10-006: Conversión incorrecta (12)"]
        R13["R-10-013: SENASA formato incorrecto (12)"]
        R16["R-10-016: Race condition (12)"]
        R18["R-10-018: Detector no detecta (12)"]
    end

    subgraph Alto["Alto (Score 7-9)"]
        R2["R-10-002: Pérdida historial KIZUSHI (8)"]
        R4["R-10-004: Sync UMA-15/17 fallida (9)"]
        R5["R-10-005: Manipulación historial (8)"]
        R7["R-10-007: Falsos positivos alertas (9)"]
        R8["R-10-008: Performance degradada (9)"]
        R9["R-10-009: Incompatibilidad FHIR (8)"]
        R10["R-10-010: Violación GDPR (8)"]
        R11["R-10-011: Restauración incorrecta (8)"]
        R12["R-10-012: Coherencia rota (9)"]
        R14["R-10-014: Storage excesivo (9)"]
        R15["R-10-015: Firma no válida (8)"]
        R17["R-10-017: Fallback no ejecuta (8)"]
        R20["R-10-020: Rollback parcial (8)"]
    end

    subgraph Medio["Medio (Score 4-6)"]
        R19["R-10-019: Exportación incompleta (6)"]
    end

    classDef critical fill:#c0392b,stroke:#922b21,color:#fff
    classDef high fill:#e67e22,stroke:#d35400,color:#fff
    classDef medium fill:#f39c12,stroke:#d35400,color:#000

    class R1,R3,R6,R13,R16,R18 critical
    class R2,R4,R5,R7,R8,R9,R10,R11,R12,R14,R15,R17,R20 high
    class R19 medium
```

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Fase

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 2 semanas | Entities, VOs, Events, Repository ports | 100% unit tests passing |
| **Fase 2: Application Layer** | 3 semanas | Services, DTOs, Validators, Managers | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 2 semanas | Repository impl, Publishers, Clients, Circuit breakers | E2E tests passing |
| **Fase 4: Interface Layer** | 1 semana | Controllers, DTOs | API contract tests passing |
| **Fase 5: Integration & Testing** | 2 semanas | Full integration, load tests, regulatory tests, ethics tests | Performance targets met |
| **TOTAL** | **10 semanas** | UC10 listo para producción | All quality gates passed |

### 21.2. Estimación de Recursos

| Rol | Cantidad | Dedicación | Duración |
|-----|----------|------------|----------|
| **Product Owner** | 1 | 20% | 10 semanas |
| **Business Analyst** | 1 | 50% | 10 semanas |
| **Domain Architect** | 1 | 30% | 10 semanas |
| **Tech Lead** | 1 | 50% | 10 semanas |
| **Senior Developers** | 3 | 100% | 10 semanas |
| **QA Lead** | 1 | 50% | 10 semanas |
| **QA Engineers** | 2 | 100% | 10 semanas |
| **Security Engineer** | 1 | 30% | 10 semanas |
| **Data Architect** | 1 | 30% | 10 semanas |
| **DBA Lead** | 1 | 30% | 10 semanas |
| **Integration Lead** | 1 | 50% | 10 semanas |
| **SRE Lead** | 1 | 30% | 10 semanas |
| **Legal Counsel** | 1 | 10% | 10 semanas |
| **Compliance Officer** | 1 | 20% | 10 semanas |
| **DPO** | 1 | 20% | 10 semanas |
| **Data Scientist** | 1 | 30% | 10 semanas |
| **UX Designer** | 1 | 30% | 10 semanas |
| **Technical Writer** | 1 | 30% | 10 semanas |

### 21.3. Estimación de Costos

| Categoría | Costo Estimado | Justificación |
|-----------|----------------|---------------|
| **Desarrollo** | $150,000 | 10 semanas x equipo |
| **Infraestructura** | $20,000 | PostgreSQL, Redis, Kafka, S3, KIZUSHI |
| **Licencias** | $10,000 | HL7 FHIR, UCUM, certificados digitales |
| **Testing** | $15,000 | Tools, environments, external testing |
| **Certificaciones** | $25,000 | HL7 FHIR, ISO 27001, SOC 2 |
| **Contingencia (20%)** | $44,000 | Riesgos identificados |
| **TOTAL** | **$264,000** | — |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `02_Use_Case_Diagram.md` | Define los actores y límites del UC10. |
| `04_Initial_Domain_Model.md` | Define las entidades `AtributoVersionado`, `Version`, `Snapshot`, `Delta`. |
| `11_UC_Specific_Security_Threats.md` | Detalla las amenazas de manipulación de historial y mitigaciones. |
| `01_Requirements_Specification.md` (UMA-15) | Define la integración con el perfil integral. |
| `01_Requirements_Specification.md` (UMA-17) | Define la integración con el pasaporte de vida. |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 5, 7, 16, 20 |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (SENASA, Ley 14.346, HL7 FHIR) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN Standard** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001.html | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de la Especificación de Requisitos completa para UMA-10, incluyendo 26 RFs, 15 RNFs, 6 REs, 12 atributos versionables, 15 reglas de negocio, 21 criterios de aceptación, 20 riesgos, 10 ADRs, estimación de esfuerzo y costos, y referencias cruzadas completas. |

---

## 24. Anexos

- **Anexo A:** Catálogo Completo de Atributos Versionables con Rangos por Raza y Edad.
- **Anexo B:** Especificación de Conversión de Unidades (UCUM).
- **Anexo C:** Formato de Notificación SENASA para Atributos Críticos.
- **Anexo D:** Schema HL7 FHIR Observation para Atributos Equinos.
- **Anexo E:** Escala de Condición Corporal de Henneke (1-9).
- **Anexo F:** Umbrales Configurables para Alertas de Cambio Anómalo.
- **Anexo G:** Matriz de Coherencia entre Atributos Relacionados.
- **Anexo H:** Procedimiento de Firma Digital para Veterinarios.
- **Anexo I:** Procedimiento de Restauración de Versiones.
- **Anexo J:** Procedimiento de Exportación de Historial Clínico.
- **Anexo K:** Procedimiento de Sincronización con UMA-15/17.
- **Anexo L:** Procedimiento de Fallback y Reconciliación.
- **Anexo M:** Procedimiento de Detección de Anomalías y Tendencias.
- **Anexo N:** Procedimiento de Notificación a SENASA.
- **Anexo O:** Procedimiento de Auditoría de Integridad de Historial.
- **Anexo P:** Glosario de Términos Clínicos y Veterinarios.
- **Anexo Q:** Referencias Bibliográficas y Normativas.

---

<div align="center">
<i>馬 — "Caballo" — La evolución controlada de los atributos es la base del cuidado clínico y la trazabilidad regulatoria del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene la especificación de requisitos completa del UC UMA-10. Acceso obligatorio para Product Owners, Business Analysts, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>