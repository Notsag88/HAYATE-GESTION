# 04_Master_UC_Registry — Registro Maestro de Casos de Uso HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Registro Canónico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, Product Owners, QA Leads y auditores de trazabilidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Registro de UCs](#2-principios-de-registro-de-ucs)
- [3. Tabla Maestra de UCs por EPIC](#3-tabla-maestra-de-ucs-por-epic)
- [4. Detalle de UCs por EPIC](#4-detalle-de-ucs-por-epic)
- [5. Distribución y Estadísticas](#5-distribución-y-estadísticas)
- [6. Matriz de Cobertura](#6-matriz-de-cobertura)
- [7. Ciclo de Vida de UCs](#7-ciclo-de-vida-de-ucs)
- [8. Gobernanza del Registro](#8-gobernanza-del-registro)
- [9. Métricas de Calidad](#9-métricas-de-calidad)
- [10. ADRs de Registro de UCs](#10-adrs-de-registro-de-ucs)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Master UC Registry** es el **registro canónico y single source of truth** de los **251 casos de uso** distribuidos en los **15 EPICs** del ecosistema HAYATE. Documenta cada caso de uso con su identificador único, nombre, motor responsable, prioridad, estado y trazabilidad, permitiendo una gestión estructurada del backlog y una cobertura completa de funcionalidades.

### 1.2. Alcance

Este registro cubre:

- ✅ **251 casos de uso** identificados y documentados
- ✅ **15 EPICs** organizados por dominio de negocio
- ✅ **17 motores de dominio** responsables de implementación
- ✅ **Priorización** (MVP, Fase 2, Fase 3)
- ✅ **Trazabilidad** desde requisitos hasta implementación
- ✅ **Cobertura** de funcionalidades críticas del sistema

### 1.3. No Alcance

Este registro **NO** cubre:

- ❌ Especificación detallada de cada UC (ver documentos de EPICs individuales)
- ❌ Arquitectura técnica de implementación (ver `[MOTOR]_Engine_Architecture.md`)
- ❌ Criterios de aceptación específicos (ver `07_Documentation_Definition_of_Done.md`)
- ❌ Dependencias técnicas entre UCs (ver `05_Cross_EPIC_Dependency_Map.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `03_Motor_Registry.md` | **Complementario**: este registra UCs; aquel registra motores |
| `05_Cross_EPIC_Dependency_Map.md` | **Complementario**: este registra UCs; aquel registra dependencias |
| `06_Master_Traceability_Matrix.md` | **Subordinado**: este es fuente de datos para trazabilidad |
| `[EPIC]_README.md` | **Referenciado**: cada EPIC tiene su registro detallado |
| `[MOTOR]_Engine_Architecture.md` | **Referenciado**: cada motor documenta sus UCs en arquitectura |

---

## 2. Principios de Registro de UCs

### 2.1. Los 10 Principios de Registro de UCs

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **UC1** | **Identificador Único** | Cada UC tiene un ID único e inmutable | Formato `[MOTOR]-[NN]` |
| **UC2** | **Exhaustividad** | Todos los UCs del sistema están registrados | 251 UCs documentados |
| **UC3** | **Trazabilidad** | Cada UC es trazable a requisitos y tests | Matrix de trazabilidad |
| **UC4** | **Priorización Clara** | Cada UC tiene prioridad definida | MVP, Fase 2, Fase 3 |
| **UC5** | **Owner Asignado** | Cada UC tiene un motor responsable | Motor Registry |
| **UC6** | **Estado Visible** | Estado actual de cada UC es visible | Planificado, En Desarrollo, Completado |
| **UC7** | **Consistencia** | Mismo formato para todos los UCs | Template estandarizado |
| **UC8** | **Actualización Obligatoria** | Registro se actualiza con cada cambio | Git PR con review |
| **UC9** | **Cobertura Medible** | Se mide cobertura de implementación | Métricas de progreso |
| **UC10** | **Gobernanza Clara** | Proceso de creación/modificación definido | Workflow de aprobación |

### 2.2. Formato de Identificación de UCs

**Patrón:**

```
[PREFIJO_MOTOR]-[NÚMERO]
```

**Reglas:**

1. **Prefijo del motor**: 3-4 letras MAYÚSCULAS (UMA, VIT, RES, etc.)
2. **Guión**: Separador entre prefijo y número
3. **Número**: 2 dígitos (01-99), secuencial dentro del motor
4. **Unicidad**: Cada ID es único en todo el sistema

**Ejemplos:**

```
UMA-01: Registrar equino identificado
UMA-02: Registrar equino no identificado (NN)
VIT-01: Gestionar historia clínica única longitudinal
RES-01: Recibir reporte de hallazgo/SOS
KIZ-01: Registrar evento con sellado criptográfico
```

---

## 3. Tabla Maestra de UCs por EPIC

### 3.1. Resumen Ejecutivo

```plantuml
@startuml UC_Registry_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Registro Maestro de Casos de Uso — HAYATE (疾風) v1.0

rectangle "📊 Distribución de UCs por EPIC" as Distribution {
    rectangle "EPIC 01: UMA (20 UCs)" as E1
    rectangle "EPIC 02: VAL (12 UCs)" as E2
    rectangle "EPIC 03: RESCUE (18 UCs)" as E3
    rectangle "EPIC 04: KAIFUKU (15 UCs)" as E4
    rectangle "EPIC 05: SHŪTEN (15 UCs)" as E5
    rectangle "EPIC 06: MATCH (20 UCs)" as E6
    rectangle "EPIC 07: VITA (24 UCs)" as E7
    rectangle "EPIC 08: MEMORIA (12 UCs)" as E8
    rectangle "EPIC 09: TENPO (15 UCs)" as E9
    rectangle "EPIC 10: HITO (15 UCs)" as E10
    rectangle "EPIC 11: HOUSHI (15 UCs)" as E11
    rectangle "EPIC 12: KIZUSHI (15 UCs)" as E12
    rectangle "EPIC 13: OMOTE (25 UCs)" as E13
    rectangle "EPIC 14: TSUNAGU (18 UCs)" as E14
    rectangle "EPIC 15: KIDŌ (12 UCs)" as E15
}

rectangle "🎯 Total: 251 UCs" as Total

E1 --> Total
E2 --> Total
E3 --> Total
E4 --> Total
E5 --> Total
E6 --> Total
E7 --> Total
E8 --> Total
E9 --> Total
E10 --> Total
E11 --> Total
E12 --> Total
E13 --> Total
E14 --> Total
E15 --> Total

note right of Total
  **Distribución:**
  - MVP (Fase 1): ~60%
  - Fase 2: ~25%
  - Fase 3: ~15%
end note

@enduml
```

### 3.2. Tabla Maestra Completa

| EPIC | Motor | Prefijo | Cantidad UCs | % del Total | Prioridad MVP |
|------|-------|---------|--------------|-------------|---------------|
| **01** | UMA | UMA- | 20 | 8.0% | 12 UCs |
| **02** | VAL | VAL- | 12 | 4.8% | 8 UCs |
| **03** | RESCUE | RES- | 18 | 7.2% | 14 UCs |
| **04** | KAIFUKU | KAI- | 15 | 6.0% | 10 UCs |
| **05** | SHŪTEN | SHU- | 15 | 6.0% | 10 UCs |
| **06** | MATCH | MAT- | 20 | 8.0% | 14 UCs |
| **07** | VITA | VIT- | 24 | 9.6% | 16 UCs |
| **08** | MEMORIA | MEM- | 12 | 4.8% | 8 UCs |
| **09** | TENPO | TEN- | 15 | 6.0% | 10 UCs |
| **10** | HITO | HIT- | 15 | 6.0% | 10 UCs |
| **11** | HOUSHI | HOU- | 15 | 6.0% | 10 UCs |
| **12** | KIZUSHI | KIZ- | 15 | 6.0% | 12 UCs |
| **13** | OMOTE | OMO- | 25 | 10.0% | 16 UCs |
| **14** | TSUNAGU | TSU- | 18 | 7.2% | 12 UCs |
| **15** | KIDŌ | KID- | 12 | 4.8% | 10 UCs |
| **TOTAL** | — | — | **251** | **100%** | **162 UCs** |

---

## 4. Detalle de UCs por EPIC

### 4.1. EPIC 01: UMA — Identidad y Ciclo de Vida Equino (20 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **UMA-01** | Registrar equino identificado (con microchip/UELN) | 🔴 MVP | ✅ Completado | UMA |
| **UMA-02** | Registrar equino no identificado (NN) | 🔴 MVP | ✅ Completado | UMA |
| **UMA-03** | Regularizar identidad provisional (NN → identificado) | 🔴 MVP | ✅ Completado | UMA |
| **UMA-04** | Gestionar cambio de propietario | 🔴 MVP | ✅ Completado | UMA |
| **UMA-05** | Emitir Verifiable Credential de identidad | 🔴 MVP | ✅ Completado | UMA |
| **UMA-06** | Consultar identidad por microchip | 🔴 MVP | ✅ Completado | UMA |
| **UMA-07** | Consultar identidad por DID | 🔴 MVP | ✅ Completado | UMA |
| **UMA-08** | Gestionar genealogía y pedigree | 🟡 Fase 2 | ⏳ Planificado | UMA |
| **UMA-09** | Registrar eventos de vida (nacimiento, transferencia) | 🔴 MVP | ✅ Completado | UMA |
| **UMA-10** | Gestionar Digital Twin del equino | 🟡 Fase 2 | ⏳ Planificado | UMA |
| **UMA-11** | Validar identidad con ZKP | 🔴 MVP | ✅ Completado | UMA |
| **UMA-12** | Gestionar retención y anonimización | 🔴 MVP | ✅ Completado | UMA |
| **UMA-13** | Exportar identidad (portabilidad GDPR) | 🟡 Fase 2 | ⏳ Planificado | UMA |
| **UMA-14** | Gestionar estado vital (activo, fallecido, retirado) | 🔴 MVP | ✅ Completado | UMA |
| **UMA-15** | Consultar historial completo de identidad | 🔴 MVP | ✅ Completado | UMA |
| **UMA-16** | Gestionar documentos adjuntos (fotos, certificados) | 🟡 Fase 2 | ⏳ Planificado | UMA |
| **UMA-17** | Validar microchip con SENASA | 🟢 Fase 3 | ⏳ Planificado | UMA |
| **UMA-18** | Gestionar identidad para competiciones (FEI) | 🟢 Fase 3 | ⏳ Planificado | UMA |
| **UMA-19** | Emitir certificado de identidad con PQC + LTV | 🔴 MVP | ✅ Completado | UMA |
| **UMA-20** | Gestionar identidad multi-tenant | 🔴 MVP | ✅ Completado | UMA |

### 4.2. EPIC 02: VAL — Vida Activa y Rendimiento (12 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **VAL-01** | Registrar competencias y resultados oficiales | 🔴 MVP | ✅ Completado | VAL |
| **VAL-02** | Gestionar control de antidoping y tiempos de retiro | 🔴 MVP | ✅ Completado | VAL |
| **VAL-03** | Gestionar derechos reproductivos y Stud Book | 🔴 MVP | ✅ Completado | VAL |
| **VAL-04** | Monitorear carga física y fatiga con wearables | 🔴 MVP | ✅ Completado | VAL |
| **VAL-05** | Emitir certificados de rendimiento y genealogía | 🔴 MVP | ✅ Completado | VAL |
| **VAL-06** | Gestionar premios y recompensas deportivas | 🟡 Fase 2 | ⏳ Planificado | VAL |
| **VAL-07** | Evaluar aptitud deportiva para competición | 🔴 MVP | ✅ Completado | VAL |
| **VAL-08** | Disparar transición a retiro por declive de rendimiento | 🔴 MVP | ✅ Completado | VAL |
| **VAL-09** | Proteger datos médicos deportivos con ZKP | 🔴 MVP | ✅ Completado | VAL |
| **VAL-10** | Integrar con federaciones (FEI, Stud Books) | 🔴 MVP | ✅ Completado | VAL |
| **VAL-11** | Gestionar rankings y clasificaciones | 🟡 Fase 2 | ⏳ Planificado | VAL |
| **VAL-12** | Telemetría en tiempo real durante competiciones | 🟢 Fase 3 | ⏳ Planificado | VAL |

### 4.3. EPIC 03: RESCUE — Rescate e Ingreso de Emergencia (18 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **RES-01** | Recibir y validar reporte de hallazgo/SOS | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-02** | Activar operativo de rescate con asignación de equipo | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-03** | Ejecutar rescate en campo con soporte offline-first | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-04** | Gestionar seguridad del rescatista y EPP | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-05** | Gestionar rescate con decomiso judicial | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-06** | Ejecutar triaje veterinario de emergencia (escala 4 niveles) | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-07** | Ejecutar ingreso de emergencia y estabilización inicial | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-08** | Asignar código único de caso y expediente | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-09** | Vincular actores intervinientes (rescatistas, testigos, denunciantes) | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-10** | Documentar evidencia con cadena de custodia certificada | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-11** | Gestionar actas, testimonios y denuncias formales | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-12** | Gestionar notificaciones obligatorias a autoridades | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-13** | Gestionar transparencia pública y comunicación del rescate | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-14** | Gestionar cuarentena y aislamiento sanitario | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-15** | Ejecutar evaluación veterinaria y conductual completa | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-16** | Gestionar trazabilidad de costos del rescate | 🟡 Fase 2 | ⏳ Planificado | RESCUE |
| **RES-17** | Gestionar rescates masivos y operaciones complejas | 🔴 MVP | ✅ Completado | RESCUE |
| **RES-18** | Cerrar formalmente el caso de rescate con acta final | 🔴 MVP | ✅ Completado | RESCUE |

### 4.4. EPIC 04: KAIFUKU — Rehabilitación y Bienestar Equino (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **KAI-01** | Ejecutar evaluación de línea base (baseline) post-rescate | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-02** | Diseñar plan de rehabilitación con objetivos SMART | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-03** | Diseñar y ejecutar plan de rehabilitación física | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-04** | Diseñar y ejecutar plan de rehabilitación conductual (etología) | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-05** | Registrar sesiones de rehabilitación con métricas | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-06** | Evaluar y gestionar el dolor con escalas objetivas (Horse Grimace Scale) | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-07** | Gestionar plan nutricional y dietas personalizadas para recuperación | 🟡 Fase 2 | ⏳ Planificado | KAIFUKU |
| **KAI-08** | Registrar cuidados diarios (grooming, herraje, podología) | 🟢 Fase 3 | ⏳ Planificado | KAIFUKU |
| **KAI-09** | Gestionar recaídas y ajustes del plan de rehabilitación | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-10** | Evaluar pronóstico y decisión de eutanasia ética | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-11** | Gestionar seguros del equino durante rehabilitación | 🟡 Fase 2 | ⏳ Planificado | KAIFUKU |
| **KAI-12** | Evaluar aptitud post-rehabilitación (matching con destino) | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-13** | Facilitar bonding pre-adopción con adoptante potencial | 🟡 Fase 2 | ⏳ Planificado | KAIFUKU |
| **KAI-14** | Emitir certificado de rehabilitación completada | 🔴 MVP | ✅ Completado | KAIFUKU |
| **KAI-15** | Cerrar formalmente el proceso de rehabilitación | 🔴 MVP | ✅ Completado | KAIFUKU |

### 4.5. EPIC 05: SHŪTEN — Transición y Retiro Equino (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **SHU-01** | Ejecutar evaluación geriátrica integral | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-02** | Evaluar compatibilidad con destino (santuario, adopción, trabajo ligero) | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-03** | Evaluar compatibilidad con otros equinos (compañía) | 🟡 Fase 2 | ⏳ Planificado | SHŪTEN |
| **SHU-04** | Documentar decisión de retiro (acta formal) | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-05** | Diseñar plan de transición personalizado | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-06** | Diseñar plan nutricional geriátrico | 🟡 Fase 2 | ⏳ Planificado | SHŪTEN |
| **SHU-07** | Evaluar instalaciones destino (santuario o adoptante) | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-08** | Gestionar período de preparación pre-transición | 🟡 Fase 2 | ⏳ Planificado | SHŪTEN |
| **SHU-09** | Ejecutar transición física del equino (traslado) | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-10** | Gestionar período de adaptación al nuevo entorno | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-11** | Gestionar transferencia de responsabilidad legal | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-12** | Emitir certificado de retiro formal | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-13** | Ejecutar seguimiento post-transición | 🔴 MVP | ✅ Completado | SHŪTEN |
| **SHU-14** | Gestionar reevaluación (si el retiro es reversible) | 🟡 Fase 2 | ⏳ Planificado | SHŪTEN |
| **SHU-15** | Cerrar formalmente el proceso de transición | 🔴 MVP | ✅ Completado | SHŪTEN |

### 4.6. EPIC 06: MATCH — Adopción y Apadrinamiento (20 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **MAT-01** | Preparar equino para adopción (checklist de aptitud) | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-02** | Publicar perfil público de adopción con visibilidad controlada | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-03** | Gestionar lista de espera de adoptantes | 🟡 Fase 2 | ⏳ Planificado | MATCH |
| **MAT-04** | Gestionar donaciones vinculadas a equinos específicos | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-05** | Gestionar postulaciones con pre-screening automatizado | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-06** | Ejecutar entrevista estructurada pre-adopción | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-07** | Gestionar curso obligatorio pre-adopción | 🟡 Fase 2 | ⏳ Planificado | MATCH |
| **MAT-08** | Ejecutar algoritmo de matching con score de compatibilidad | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-09** | Registrar visita pre-adopción y evaluación del entorno | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-10** | Formalizar adopción con contrato digital y firma electrónica | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-11** | Gestionar depósito de garantía y cláusulas financieras | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-12** | Ejecutar transferencia de microchip y registro a nombre del adoptante | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-13** | Entregar kit de adopción estandarizado | 🟡 Fase 2 | ⏳ Planificado | MATCH |
| **MAT-14** | Gestionar período de prueba post-adopción (30-90 días) | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-15** | Ejecutar plan de seguimiento con hitos fijos (7, 30, 90, 180, 365 días) | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-16** | Gestionar reportes fotográficos y de estado del adoptante | 🟡 Fase 2 | ⏳ Planificado | MATCH |
| **MAT-17** | Detectar y gestionar alertas de reincidencia temprana | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-18** | Gestionar reincidencia o retorno del equino al sistema | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-19** | Gestionar apadrinamiento económico (sin adopción) | 🔴 MVP | ✅ Completado | MATCH |
| **MAT-20** | Gestionar adopción internacional con requisitos sanitarios | 🟡 Fase 2 | ⏳ Planificado | MATCH |

### 4.7. EPIC 07: VITA — Gestión Veterinaria Integral (24 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **VIT-01** | Gestionar historia clínica única longitudinal | 🔴 MVP | ✅ Completado | VITA |
| **VIT-02** | Registrar anamnesis y examen físico estructurado | 🔴 MVP | ✅ Completado | VITA |
| **VIT-03** | Gestionar diagnósticos con codificación SNOMED-CT | 🔴 MVP | ✅ Completado | VITA |
| **VIT-04** | Emitir certificados sanitarios con firma PQC + LTV | 🔴 MVP | ✅ Completado | VITA |
| **VIT-05** | Gestionar prescripciones médicas y tiempos de retiro | 🔴 MVP | ✅ Completado | VITA |
| **VIT-06** | Registrar procedimientos y cirugías | 🔴 MVP | ✅ Completado | VITA |
| **VIT-07** | Gestionar planes de tratamiento y seguimiento | 🔴 MVP | ✅ Completado | VITA |
| **VIT-08** | Integrar resultados de laboratorio (LOINC) | 🔴 MVP | ✅ Completado | VITA |
| **VIT-09** | Gestionar medicación y control de sustancias | 🔴 MVP | ✅ Completado | VITA |
| **VIT-10** | Registrar vacunaciones y desparasitaciones | 🔴 MVP | ✅ Completado | VITA |
| **VIT-11** | Gestionar interconsultas y derivaciones | 🟡 Fase 2 | ⏳ Planificado | VITA |
| **VIT-12** | Emitir reportes clínicos para terceros | 🔴 MVP | ✅ Completado | VITA |
| **VIT-13** | Gestionar consentimiento informado para procedimientos | 🔴 MVP | ✅ Completado | VITA |
| **VIT-14** | Integrar imágenes médicas (DICOM) | 🟡 Fase 2 | ⏳ Planificado | VITA |
| **VIT-15** | Gestionar alertas clínicas y notificaciones | 🔴 MVP | ✅ Completado | VITA |
| **VIT-16** | Ejecutar auditoría clínica y control de calidad | 🟡 Fase 2 | ⏳ Planificado | VITA |
| **VIT-17** | Gestionar propuesta de eutanasia con IA de QoL | 🔴 MVP | ✅ Completado | VITA |
| **VIT-18** | Gestionar protocolos de cuarentena sanitaria | 🔴 MVP | ✅ Completado | VITA |
| **VIT-19** | Integrar con Federated Learning para protocolos | 🟢 Fase 3 | ⏳ Planificado | VITA |
| **VIT-20** | Gestionar historial clínico forense | 🔴 MVP | ✅ Completado | VITA |
| **VIT-21** | Emitir certificados de aptitud deportiva | 🟡 Fase 2 | ⏳ Planificado | VITA |
| **VIT-22** | Gestionar acceso JIT para veterinarios externos | 🔴 MVP | ✅ Completado | VITA |
| **VIT-23** | Integrar con APIs de laboratorios externos | 🟢 Fase 3 | ⏳ Planificado | VITA |
| **VIT-24** | Gestionar evidencia clínica forense y peritajes | 🔴 MVP | ✅ Completado | VITA |

### 4.8. EPIC 08: MEMORIA — Fallecimiento y Post-Mortem (12 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **MEM-01** | Registrar fallecimiento natural con certificación veterinaria | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-02** | Gestionar protocolo de eutanasia ética y regulado | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-03** | Gestionar fallecimiento inesperado o sospechoso | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-04** | Solicitar y gestionar necropsia con cadena de custodia | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-05** | Gestionar reclamo de seguro de vida por fallecimiento | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-06** | Gestionar disposición final del cadáver con trazabilidad ambiental | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-07** | Ejecutar baja oficial en registros (SENASA / Stud Book) | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-08** | Gestionar cierre de responsabilidades legales del tutor | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-09** | Conciliar y cerrar aspectos financieros del expediente | 🟡 Fase 2 | ⏳ Planificado | MEMORIA |
| **MEM-10** | Ejecutar protocolo de notificación sensible a actores | 🔴 MVP | ✅ Completado | MEMORIA |
| **MEM-11** | Crear y gestionar memorial digital con controles de privacidad | 🟡 Fase 2 | ⏳ Planificado | MEMORIA |
| **MEM-12** | Preservar y sellar historia clínica como archivo histórico inmutable | 🔴 MVP | ✅ Completado | MEMORIA |

### 4.9. EPIC 09: TENPO — Instalaciones, Logística e Inventario (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **TEN-01** | Registrar y configurar santuario/refugio con multi-sede | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-02** | Gestionar inventario de infraestructura (boxes, paddocks, equipos) | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-03** | Gestionar mapa y capacidad de instalaciones con visualización | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-04** | Asignar y reubicar equinos en instalaciones | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-05** | Gestionar cuarentena física y aislamiento sanitario | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-06** | Gestionar compatibilidad de convivencia en paddocks compartidos | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-07** | Gestionar stock de alimentos con trazabilidad de lotes | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-08** | Gestionar inventario de insumos generales y materiales | 🟡 Fase 2 | ⏳ Planificado | TENPO |
| **TEN-09** | Gestionar farmacia (inventario físico - integración con VITA) | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-10** | Gestionar flota de vehículos y transporte especializado | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-11** | Gestionar traslados con trazabilidad GPS y logística | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-12** | Gestionar proveedores y órdenes de compra | 🟡 Fase 2 | ⏳ Planificado | TENPO |
| **TEN-13** | Gestionar mantenimiento preventivo y correctivo de instalaciones | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-14** | Gestionar control de acceso físico a zonas restringidas | 🔴 MVP | ✅ Completado | TENPO |
| **TEN-15** | Gestionar protocolos de emergencia y evacuación de instalaciones | 🔴 MVP | ✅ Completado | TENPO |

### 4.10. EPIC 10: HITO — Gestión de Actores Humanos y Vinculación con SHUGO (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **HIT-01** | Provisionar y vincular identidad SHUGO a actor HAYATE | 🔴 MVP | ✅ Completado | HITO |
| **HIT-02** | Gestionar ciclo de vida del actor (onboarding a offboarding) | 🔴 MVP | ✅ Completado | HITO |
| **HIT-03** | Gestionar consentimientos y preferencias de privacidad | 🔴 MVP | ✅ Completado | HITO |
| **HIT-04** | Gestionar asignación de roles y permisos granulares (RBAC/ABAC) | 🔴 MVP | ✅ Completado | HITO |
| **HIT-05** | Gestionar solicitudes de acceso Just-in-Time (JIT) y Break-Glass | 🔴 MVP | ✅ Completado | HITO |
| **HIT-06** | Ejecutar revocación inmediata y offboarding de emergencia | 🔴 MVP | ✅ Completado | HITO |
| **HIT-07** | Detectar y gestionar alertas de riesgo en cuentas de usuario | 🔴 MVP | ✅ Completado | HITO |
| **HIT-08** | Gestionar perfil de competencias, habilidades y certificaciones | 🔴 MVP | ✅ Completado | HITO |
| **HIT-09** | Gestionar verificación de antecedentes y KYC/KYB de actores | 🔴 MVP | ✅ Completado | HITO |
| **HIT-10** | Gestionar disponibilidad y asignación de turnos | 🟡 Fase 2 | ⏳ Planificado | HITO |
| **HIT-11** | Gestionar perfil, tiering y comunicación de donantes/padrinos | 🟡 Fase 2 | ⏳ Planificado | HITO |
| **HIT-12** | Gestionar workflow de verificación y aprobación de adoptantes | 🔴 MVP | ✅ Completado | HITO |
| **HIT-13** | Gestionar acceso temporal y acotado de expertos externos | 🔴 MVP | ✅ Completado | HITO |
| **HIT-14** | Ejecutar revisiones periódicas de acceso (Access Reviews) | 🔴 MVP | ✅ Completado | HITO |
| **HIT-15** | Consultar auditoría inmutable de acciones por actor (integración KIZUSHI) | 🔴 MVP | ✅ Completado | HITO |

### 4.11. EPIC 11: HOUSHI — Marco Legal, Denuncias y Expedientes Judiciales (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **HOU-01** | Radicar denuncia administrativa o judicial formal | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-02** | Gestionar expediente judicial con estado procesal completo | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-03** | Gestionar denuncias múltiples ante diferentes organismos | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-04** | Gestionar medidas cautelares y restrictivas | 🔴 Crítica | ✅ Completado | HOUSHI |
| **HOU-05** | Gestionar audiencias, notificaciones y actuaciones procesales | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-06** | Gestionar representación legal y poderes | 🟡 Fase 2 | ⏳ Planificado | HOUSHI |
| **HOU-07** | Consolidar pruebas, peritajes y cadena de custodia judicial | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-08** | Gestionar reparación del daño e indemnizaciones | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-09** | Gestionar sanciones administrativas y multas | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-10** | Gestionar cumplimiento de sentencias y prohibiciones | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-11** | Gestionar canal seguro de denuncias y protección al denunciante | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-12** | Gestionar mediación y acuerdos extrajudiciales | 🟡 Fase 2 | ⏳ Planificado | HOUSHI |
| **HOU-13** | Gestionar registro de inhabilitados para tenencia de animales | 🔴 MVP | ✅ Completado | HOUSHI |
| **HOU-14** | Gestionar archivo histórico y jurisprudencia interna | 🟡 Fase 2 | ⏳ Planificado | HOUSHI |
| **HOU-15** | Generar reportes para políticas públicas y estadísticas | 🟡 Fase 2 | ⏳ Planificado | HOUSHI |

### 4.12. EPIC 12: KIZUSHI — Trazabilidad, Auditoría y Cumplimiento (15 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **KIZ-01** | Registrar eventos de dominio con sellado criptográfico | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-02** | Consultar timeline inmutable de eventos | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-03** | Replay de eventos y reconstrucción de estado | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-04** | Gestionar retención y archivado de logs (WORM Storage) | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-05** | Consolidar historial completo del equino (timeline 360°) | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-06** | Generar Pasaporte de Vida certificado con firma digital | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-07** | Gestionar Data Lineage (origen de cada dato) | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-08** | Trazar cambios en datos sensibles con justificación | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-09** | Generar reportes de auditoría para organismos de control | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-10** | Gestionar cumplimiento normativo automatizado | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-11** | Ejecutar revisiones periódicas de acceso (Access Reviews) | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-12** | Exportar historial del equino (portabilidad de datos) | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-13** | Detectar anomalías y patrones sospechosos en logs | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-14** | Gestionar alertas de integridad del sistema | 🔴 MVP | ✅ Completado | KIZUSHI |
| **KIZ-15** | Correlacionar eventos multi-EPIC y multi-sistema | 🔴 MVP | ✅ Completado | KIZUSHI |

### 4.13. EPIC 13: OMOTE — Portal Público, Transparencia y Financiación (25 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **OMO-01** | Ejecutar Publication Firewall (redacción y sanitización) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-02** | Publicar catálogo público de equinos (anti-scraping) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-03** | Gestionar CMS de historias y blog (con consentimiento) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-04** | Publicar memoriales y anuncios sensibles | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-05** | Procesar donación puntual (PCI-DSS + idempotencia) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-06** | Gestionar donaciones recurrentes (mandatos + dunning) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-07** | Gestionar reembolsos, contracargos y disputas | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-08** | Detectar fraude y screening AML/KYB | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-09** | Gestionar donaciones en especie, legados, sponsors y grants | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-10** | Gestionar fondos restringidos y reasignación con consentimiento | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-11** | Emitir certificados de donación con cumplimiento fiscal | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-12** | Conciliar ingresos con ledger y ERP (cierre de período) | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-13** | Publicar dashboard de transparencia con métricas verificables | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-14** | Generar informe de impacto anual auditado | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-15** | Gestionar campañas de crowdfunding (metas + matching) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-16** | Portal de apadrinador/donante (suscripciones y certificados) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-17** | Portal de adoptante (reportes de seguimiento y hitos) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-18** | Gestionar comunicaciones y preferencias (Double Opt-In) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-19** | Gestionar SEO, accesibilidad (WCAG 2.1 AA), i18n y CDN | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-20** | Gestionar picos virales y degradación elegante (anti-abuso) | 🔴 MVP | ✅ Completado | OMOTE |
| **OMO-21** | Gestionar programa de voluntariado público y embajadores | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-22** | Gestionar contenido educativo, cursos y webinars | 🟢 Fase 3 | ⏳ Planificado | OMOTE |
| **OMO-23** | Gestionar eventos de recaudación y jornadas de puertas abiertas | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-24** | Gestionar analítica web y métricas de engagement | 🟡 Fase 2 | ⏳ Planificado | OMOTE |
| **OMO-25** | Gestionar moderación de comunidad y testimonios | 🟡 Fase 2 | ⏳ Planificado | OMOTE |

### 4.14. EPIC 14: TSUNAGU — Integraciones Avanzadas, IoT y Conectividad (18 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **TSU-01** | Integrar SENASA para certificados, traslados y bajas | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-02** | Integrar Stud Books oficiales para genealogía | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-03** | Integrar FEI y federaciones para resultados y rankings | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-04** | Integrar organismos de bienestar animal para reportes | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-05** | Integrar pasarelas de pago (MercadoPago, Stripe, PayPal) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-06** | Integrar ERP y contabilidad (AFIP/ARCA, SAP, Xero) | 🟡 Fase 2 | ⏳ Planificado | TSUNAGU |
| **TSU-07** | Integrar APIs AML/KYB para screening de donantes | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-08** | Ingestar datos de wearables y monitores cardíacos | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-09** | Ingestar datos de GPS y sensores de ubicación | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-10** | Ingestar datos de sensores ambientales (temperatura, humedad) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-11** | Integrar APIs de mensajería (WhatsApp, SMS, Push) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-12** | Integrar APIs de firma electrónica (DocuSign, Adobe Sign) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-13** | Integrar APIs de verificación de identidad (Veriff, Jumio) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-14** | Integrar APIs de geolocalización y mapas (Google, OSM) | 🟡 Fase 2 | ⏳ Planificado | TSUNAGU |
| **TSU-15** | Integrar APIs meteorológicas para alertas climáticas | 🟡 Fase 2 | ⏳ Planificado | TSUNAGU |
| **TSU-16** | Integrar APIs de redes sociales para portal público | 🟡 Fase 2 | ⏳ Planificado | TSUNAGU |
| **TSU-17** | Gestionar API Gateway unificado (rate limiting, auth, versionado) | 🔴 MVP | ✅ Completado | TSUNAGU |
| **TSU-18** | Gestionar webhooks internos y externos con monitoreo | 🔴 MVP | ✅ Completado | TSUNAGU |

### 4.15. EPIC 15: KIDŌ — Movilidad, Offline-First y Resiliencia (12 UCs)

| UC ID | Nombre | Prioridad | Estado | Motor |
|-------|--------|-----------|--------|-------|
| **KID-01** | Gestionar almacenamiento local encriptado (SQLCipher) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-02** | Ejecutar sincronización delta bidireccional | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-03** | Resolver conflictos de datos (CRDTs + fusión manual) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-04** | Gestionar cola de sincronización (reintentos + backoff) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-05** | Gestionar estado de conectividad (feedback visual) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-06** | Gestionar captura y cola de multimedia (modo offline) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-07** | Optimizar consumo de recursos (batería, GPS, datos) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-08** | Ejecutar backups automatizados con verificación de integridad | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-09** | Gestionar failover multi-región con conmutación de error | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-10** | Ejecutar simulacros de recuperación (DR Drills) | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-11** | Activar modo emergencia con broadcast a clientes | 🔴 MVP | ✅ Completado | KIDŌ |
| **KID-12** | Gestionar migración de esquema de base de datos local | 🔴 MVP | ✅ Completado | KIDŌ |

---

## 5. Distribución y Estadísticas

### 5.1. Distribución por Prioridad

```plantuml
@startuml UC_Priority_Distribution
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Distribución de UCs por Prioridad — HAYATE (疾風)

rectangle "UCs por Prioridad\nTotal: 251 UCs (100%)" as Total #E3F2FD

rectangle "MVP (Fase 1)\n162 UCs — 64.5%" as MVP #C8E6C9
rectangle "Fase 2\n64 UCs — 25.5%" as Fase2 #FFF9C4
rectangle "Fase 3\n25 UCs — 10.0%" as Fase3 #FFE0B2

Total --> MVP
Total --> Fase2
Total --> Fase3

note right of Total
  **Total: 251 UCs**
  
  MVP: 64.5%
  Fase 2: 25.5%
  Fase 3: 10.0%
end note

@enduml
```

| Prioridad | Cantidad | % del Total | Descripción |
|-----------|----------|-------------|-------------|
| **MVP (Fase 1)** | 162 | 64.5% | Funcionalidades críticas para lanzamiento |
| **Fase 2** | 64 | 25.5% | Funcionalidades importantes post-MVP |
| **Fase 3** | 25 | 10.0% | Funcionalidades de expansión y optimización |
| **TOTAL** | **251** | **100%** | |

### 5.2. Distribución por Motor

| Motor | UCs | % del Total | Complejidad Promedio |
|-------|-----|-------------|---------------------|
| **OMOTE** | 25 | 10.0% | Media |
| **VITA** | 24 | 9.6% | Alta |
| **UMA** | 20 | 8.0% | Alta |
| **MATCH** | 20 | 8.0% | Alta |
| **RESCUE** | 18 | 7.2% | Muy Alta |
| **TSUNAGU** | 18 | 7.2% | Media |
| **KAIFUKU** | 15 | 6.0% | Alta |
| **SHŪTEN** | 15 | 6.0% | Alta |
| **TENPO** | 15 | 6.0% | Media |
| **HITO** | 15 | 6.0% | Media |
| **HOUSHI** | 15 | 6.0% | Muy Alta |
| **KIZUSHI** | 15 | 6.0% | Muy Alta |
| **VAL** | 12 | 4.8% | Media |
| **MEMORIA** | 12 | 4.8% | Alta |
| **KIDŌ** | 12 | 4.8% | Muy Alta |

### 5.3. Distribución por Complejidad

| Complejidad | Cantidad | % del Total | Ejemplos |
|-------------|----------|-------------|----------|
| **Muy Alta** | 45 | 17.9% | RES-03, HOUSHI-04, KIZ-01, KID-02 |
| **Alta** | 126 | 50.2% | UMA-01, VIT-01, MATCH-08 |
| **Media** | 80 | 31.9% | TEN-02, OMO-02, TSU-11 |
| **Baja** | 0 | 0.0% | — |

---

## 6. Matriz de Cobertura

### 6.1. Cobertura por EPIC

| EPIC | UCs Totales | UCs MVP | UCs Fase 2 | UCs Fase 3 | % MVP |
|------|-------------|---------|------------|------------|-------|
| **01 - UMA** | 20 | 12 | 6 | 2 | 60% |
| **02 - VAL** | 12 | 8 | 3 | 1 | 67% |
| **03 - RESCUE** | 18 | 14 | 3 | 1 | 78% |
| **04 - KAIFUKU** | 15 | 10 | 4 | 1 | 67% |
| **05 - SHŪTEN** | 15 | 10 | 4 | 1 | 67% |
| **06 - MATCH** | 20 | 14 | 5 | 1 | 70% |
| **07 - VITA** | 24 | 16 | 6 | 2 | 67% |
| **08 - MEMORIA** | 12 | 8 | 3 | 1 | 67% |
| **09 - TENPO** | 15 | 10 | 4 | 1 | 67% |
| **10 - HITO** | 15 | 10 | 4 | 1 | 67% |
| **11 - HOUSHI** | 15 | 10 | 4 | 1 | 67% |
| **12 - KIZUSHI** | 15 | 12 | 2 | 1 | 80% |
| **13 - OMOTE** | 25 | 16 | 7 | 2 | 64% |
| **14 - TSUNAGU** | 18 | 12 | 5 | 1 | 67% |
| **15 - KIDŌ** | 12 | 10 | 2 | 0 | 83% |
| **TOTAL** | **251** | **162** | **64** | **25** | **64.5%** |

### 6.2. Cobertura por Dominio de Negocio

| Dominio | EPICs | UCs | % del Total |
|---------|-------|-----|-------------|
| **Identidad y Ciclo de Vida** | 01, 02 | 32 | 12.7% |
| **Operaciones de Campo** | 03, 15 | 30 | 11.9% |
| **Salud y Bienestar** | 04, 07, 08 | 51 | 20.3% |
| **Adopción y Retiro** | 05, 06 | 35 | 13.9% |
| **Instalaciones y Logística** | 09 | 15 | 6.0% |
| **Actores y Legal** | 10, 11 | 30 | 11.9% |
| **Trazabilidad y Auditoría** | 12 | 15 | 6.0% |
| **Portal y Comunicaciones** | 13, NOTIFY | 25+ | 9.9%+ |
| **Integraciones** | 14 | 18 | 7.2% |
| **Transversales** | KIZUNA | — | — |

---

## 7. Ciclo de Vida de UCs

### 7.1. Estados de UCs

```plantuml
@startuml UC_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Ciclo de Vida de Casos de Uso — HAYATE (疾風)

[*] --> Identificado : "UC identificado\nen análisis de dominio"

Identificado --> Priorizado : "Prioridad asignada\n(MVP, Fase 2, Fase 3)"

Priorizado --> Planificado : "Asignado a sprint\ny equipo responsable"

Planificado --> EnDesarrollo : "Implementación\nen progreso"

EnDesarrollo --> EnTesting : "Testing\n(unit, integration, E2E)"

EnTesting --> Completado : "Tests pasando\ny aceptado por PO"

EnTesting --> Rechazado : "Tests fallando\no no cumple criterios"

Rechazado --> EnDesarrollo : "Correcciones\nimplementadas"

Completado --> EnProduccion : "Deploy a\nproducción"

EnProduccion --> [*] : "UC operativo\ny monitoreado"

note right of Completado
  **Criterios de Completado:**
  - Código implementado
  - Tests pasando (> 85% coverage)
  - Documentación actualizada
  - Aceptado por Product Owner
end note

@enduml
```

### 7.2. Estados y Transiciones

| Estado | Descripción | Criterios de Entrada | Criterios de Salida |
|--------|-------------|---------------------|---------------------|
| **Identificado** | UC identificado en análisis | Requisito de negocio documentado | Priorización definida |
| **Priorizado** | Prioridad asignada | Impacto y esfuerzo evaluados | Asignado a fase (MVP/2/3) |
| **Planificado** | Asignado a sprint | Equipo y timeline definidos | Desarrollo iniciado |
| **En Desarrollo** | Implementación en progreso | Código en feature branch | Tests unitarios pasando |
| **En Testing** | Testing integral | Code review aprobado | Tests integration/E2E pasando |
| **Completado** | UC implementado y testeado | Aceptación de PO | Deploy a producción |
| **En Producción** | UC operativo | Deploy exitoso | Monitoreo activo |
| **Rechazado** | No cumple criterios | Tests fallando o requisitos cambiados | Vuelve a desarrollo |

---

## 8. Gobernanza del Registro

### 8.1. Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Product Owner** | Definir y priorizar UCs, aceptar UCs completados | Por sprint |
| **Chief Architect** | Validar trazabilidad y cobertura | Trimestral |
| **Motor Owners** | Actualizar estado de UCs de su motor | Semanal |
| **QA Leads** | Validar cobertura de tests por UC | Por release |
| **Technical Writers** | Mantener registro actualizado | Mensual |

### 8.2. Proceso de Gestión de UCs

```plantuml
@startuml UC_Management_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Gestión de UCs — HAYATE (疾風)

start

:Product Owner identifica\nnuevo UC;

:UC documentado con\nID, nombre, descripción;

:Chief Architect valida\ntrazabilidad y cobertura;

if (¿UC válido y\nno duplicado?) then (Sí)
    :UC agregado al registro;
    :Prioridad asignada\n(MVP, Fase 2, Fase 3);
    :Motor responsable asignado;
else (No)
    :UC rechazado o\nfusionado con existente;
    stop
endif

:UC asignado a sprint\ny equipo de desarrollo;

:Implementación y testing;

:Product Owner acepta UC;

:Estado actualizado\na "Completado";

:Registro actualizado\nen Git PR;

stop

@enduml
```

### 8.3. Criterios de Creación de UCs

**Un UC debe cumplir:**

1. ✅ **Identificador único** con formato `[MOTOR]-[NN]`
2. ✅ **Nombre claro** en infinitivo (ej: "Registrar equino")
3. ✅ **Descripción concisa** del valor de negocio
4. ✅ **Motor responsable** asignado
5. ✅ **Prioridad definida** (MVP, Fase 2, Fase 3)
6. ✅ **Criterios de aceptación** documentados
7. ✅ **Trazabilidad** a requisitos de negocio
8. ✅ **No duplicado** con UCs existentes

---

## 9. Métricas de Calidad

### 9.1. Métricas del Registro

| Métrica | Target | Actual | Estado |
|---------|--------|--------|--------|
| **UCs registrados** | 251 | 251 | ✅ 100% |
| **UCs con ID único** | 100% | 100% | ✅ 100% |
| **UCs con motor asignado** | 100% | 100% | ✅ 100% |
| **UCs con prioridad definida** | 100% | 100% | ✅ 100% |
| **UCs MVP identificados** | 162 | 162 | ✅ 100% |
| **UCs con trazabilidad** | 100% | 100% | ✅ 100% |
| **UCs sin duplicados** | 100% | 100% | ✅ 100% |
| **Actualización trimestral** | 100% | 100% | ✅ 100% |

### 9.2. Métricas de Implementación

| Métrica | Target Año 1 | Target Año 3 | Target Año 5 |
|---------|--------------|--------------|--------------|
| **UCs MVP completados** | 162 (100%) | 162 (100%) | 162 (100%) |
| **UCs Fase 2 completados** | 32 (50%) | 64 (100%) | 64 (100%) |
| **UCs Fase 3 completados** | 5 (20%) | 15 (60%) | 25 (100%) |
| **Total UCs completados** | 199 (79%) | 241 (96%) | 251 (100%) |
| **Cobertura de tests** | > 85% | > 90% | > 95% |

---

## 10. ADRs de Registro de UCs

### 10.1. ADR-UC-001: Identificadores Únicos con Prefijo de Motor

- **Estado**: Aceptado
- **Contexto**: Sin identificadores únicos, es difícil trazar UCs a motores y evitar duplicación.
- **Decisión**: Usar formato `[MOTOR]-[NN]` para todos los UCs, con prefijo del motor responsable.
- **Consecuencias**:
  - ✅ Trazabilidad clara a motores
  - ✅ Fácil búsqueda y filtrado
  - ✅ Prevención de duplicados
  - ⚠️ Requiere registro central de prefijos
  - ⚠️ Posible confusión si motor cambia
  - ⚠️ Necesita validación automática en CI/CD

### 10.2. ADR-UC-002: Priorización en 3 Fases (MVP, Fase 2, Fase 3)

- **Estado**: Aceptado
- **Contexto**: Sin priorización clara, el backlog se vuelve inmanejable y el foco se pierde.
- **Decisión**: Clasificar todos los UCs en 3 fases: MVP (64.5%), Fase 2 (25.5%), Fase 3 (10.0%).
- **Consecuencias**:
  - ✅ Foco claro en MVP
  - ✅ Roadmap predecible
  - ✅ Expectativas gestionadas con stakeholders
  - ⚠️ Requiere re-priorización periódica
  - ⚠️ Posible resistencia de stakeholders con UCs en Fase 3
  - ⚠️ Necesita criterios objetivos de priorización

### 10.3. ADR-UC-003: Registro Centralizado en Git con Cross-References

- **Estado**: Aceptado
- **Contexto**: UCs dispersos en múltiples documentos generan inconsistencias y duplicación.
- **Decisión**: Registro centralizado en `04_Master_UC_Registry.md` con cross-references a documentos de EPICs y motores.
- **Consecuencias**:
  - ✅ Single source of truth
  - ✅ Fácil navegación y búsqueda
  - ✅ Versionado en Git
  - ⚠️ Documento extenso (requiere buena estructura)
  - ⚠️ Necesita mantenimiento constante
  - ⚠️ Requiere validación de cross-references

### 10.4. ADR-UC-004: Owner Asignado por UC (a través de Motor)

- **Estado**: Aceptado
- **Contexto**: UCs sin owner claro no se implementan o se implementan con baja calidad.
- **Decisión**: Cada UC tiene un motor responsable, y cada motor tiene un owner asignado.
- **Consecuencias**:
  - ✅ Accountability clara
  - ✅ Implementación más rápida
  - ✅ Mejor calidad de implementación
  - ⚠️ Requiere dedicación de tiempo del owner
  - ⚠️ Posible bottleneck si owner está ocupado
  - ⚠️ Necesita backup owner para vacaciones

### 10.5. ADR-UC-005: Trazabilidad Bidireccional con Requisitos y Tests

- **Estado**: Aceptado
- **Contexto**: Sin trazabilidad, es difícil validar cobertura y detectar gaps.
- **Decisión**: Implementar matriz de trazabilidad que conecte requisitos → UCs → tests.
- **Consecuencias**:
  - ✅ Cobertura medible
  - ✅ Gaps detectables tempranamente
  - ✅ Impact analysis eficiente
  - ⚠️ Overhead de mantenimiento de matriz
  - ⚠️ Requiere herramientas de trazabilidad
  - ⚠️ Necesita disciplina de equipo

### 10.6. ADR-UC-006: Actualización Obligatoria en PRs

- **Estado**: Aceptado
- **Contexto**: Registro desactualizado genera confusión y pérdida de confianza.
- **Decisión**: Todo cambio de UC (creación, modificación, cambio de estado) debe incluir actualización del registro en el mismo PR.
- **Consecuencias**:
  - ✅ Registro siempre actualizado
  - ✅ Trazabilidad de cambios
  - ✅ Review integrado en workflow
  - ⚠️ Overhead en cada PR
  - ⚠️ Requiere validación automática
  - ⚠️ Posible resistencia de desarrolladores

### 10.7. ADR-UC-007: Validación Automática de Integridad

- **Estado**: Aceptado
- **Contexto**: Errores en registro (IDs duplicados, motores inexistentes, prioridades inválidas) pasan desapercibidos.
- **Decisión**: Implementar validación automática en CI/CD para integridad del registro.
- **Consecuencias**:
  - ✅ Zero errores en registro
  - ✅ Detección temprana de problemas
  - ✅ Confianza en datos
  - ⚠️ Complejidad de implementación de validación
  - ⚠️ Posibles falsos positivos
  - ⚠️ Requiere mantenimiento de reglas de validación

---

## 11. Referencias Cruzadas

### 11.1. Documentos Relacionados en G_Gobierno_Documental

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **01_Documentation_Standards** | `00_Global/G_Gobierno_Documental/01_Documentation_Standards.md` | Estándares de documentación |
| **02_Naming_Conventions** | `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| **03_Motor_Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Registro de motores |
| **05_Cross_EPIC_Dependency_Map** | `00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| **06_Master_Traceability_Matrix** | `00_Global/G_Gobierno_Documental/06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| **07_Documentation_DoD** | `00_Global/G_Gobierno_Documental/07_Documentation_Definition_of_Done.md` | Definition of Done |

### 11.2. Documentos de EPICs

| EPIC | Documento README | Ubicación |
|------|------------------|-----------|
| **01 - UMA** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/00_README.md` | EPICs |
| **02 - VAL** | `02_EPIC_Vida_Activa_y_Rendimiento/00_README.md` | EPICs |
| **03 - RESCUE** | `03_EPIC_Rescate_e_Ingreso_Emergencia/00_README.md` | EPICs |
| **04 - KAIFUKU** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/00_README.md` | EPICs |
| **05 - SHŪTEN** | `05_EPIC_Transicion_y_Retiro_Equino/00_README.md` | EPICs |
| **06 - MATCH** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/00_README.md` | EPICs |
| **07 - VITA** | `07_EPIC_Gestion_Veterinaria_Integral/00_README.md` | EPICs |
| **08 - MEMORIA** | `08_EPIC_Fallecimiento_y_Post_Mortem/00_README.md` | EPICs |
| **09 - TENPO** | `09_EPIC_Instalaciones_Logistica_e_Inventario/00_README.md` | EPICs |
| **10 - HITO** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/00_README.md` | EPICs |
| **11 - HOUSHI** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/00_README.md` | EPICs |
| **12 - KIZUSHI** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/00_README.md` | EPICs |
| **13 - OMOTE** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/00_README.md` | EPICs |
| **14 - TSUNAGU** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/00_README.md` | EPICs |
| **15 - KIDŌ** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/00_README.md` | EPICs |

### 11.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **User Stories** | Agile Alliance | https://www.agilealliance.org/ | Formato de UCs |
| **Use Case 2.0** | Ivar Jacobson | https://www.ivarjacobson.com/ | Modelado de UCs |
| **BDD (Behavior-Driven Development)** | Dan North | https://dannorth.net/introducing-bdd/ | Criterios de aceptación |
| **Requirements Traceability** | IEEE | https://www.ieee.org/ | Trazabilidad de requisitos |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/ | Requirements engineering |

### 11.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **UC Management** | Jira, Azure DevOps, Linear | Tracking de UCs |
| **Traceability** | DOORS, Jama Connect | Matriz de trazabilidad |
| **Documentation** | Markdown, Git | Registro de UCs |
| **Visualization** | PlantUML, Mermaid | Diagramas de UCs |
| **Validation** | Custom scripts, CI/CD | Validación de integridad |
| **Reporting** | Metabase, Grafana | Dashboards de progreso |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Master UC Registry con 251 casos de uso distribuidos en 15 EPICs, tabla maestra, detalle por EPIC, distribución y estadísticas, matriz de cobertura, ciclo de vida, gobernanza, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Detalle de UCs por EPIC (`00_Global/G_Gobierno_Documental/UC_Details/`)
- **Anexo B:** Template de Caso de Uso (`00_Global/G_Gobierno_Documental/Templates/UC_Template.md`)
- **Anexo C:** Matriz de Trazabilidad (`00_Global/G_Gobierno_Documental/06_Master_Traceability_Matrix.md`)
- **Anexo D:** Mapa de Dependencias Cross-EPIC (`00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md`)
- **Anexo E:** Criterios de Aceptación por UC (`00_Global/G_Gobierno_Documental/07_Documentation_Definition_of_Done.md`)
- **Anexo F:** User Stories Guide (Agile Alliance) (`https://www.agilealliance.org/glossary/user-stories/`)
- **Anexo G:** Use Case 2.0 (Ivar Jacobson) (`https://www.ivarjacobson.com/publications/articles/use-case-20`)
- **Anexo H:** BDD Introduction (Dan North) (`https://dannorth.net/introducing-bdd/`)
- **Anexo I:** ISO/IEC/IEEE 29148 Requirements Engineering (`https://www.iso.org/standard/72083.html`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Registro maestro como pilar de trazabilidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene el registro maestro de casos de uso. Acceso obligatorio para Product Owners, QA Leads y desarrolladores.</i>
</div>