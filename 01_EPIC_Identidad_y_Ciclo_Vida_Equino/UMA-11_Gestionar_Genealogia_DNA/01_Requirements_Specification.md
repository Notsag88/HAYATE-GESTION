# 01_Requirements_Specification — Especificación de Requisitos del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148, HL7 FHIR R4 (Genomics), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9 (datos genéticos), WAHO Stud Book Rules, ISAG (International Society for Animal Genetics)  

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

Este documento define la **Especificación de Requisitos completa** para el caso de uso **UMA-11: Gestionar Genealogía y DNA**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias, UMA-10 de gestión de atributos versionados), este UC se centra en la **gestión integral de genealogía equina y certificación genética mediante DNA**, con particularidades críticas:

1. **Genealogía completa**: Registro de padre, madre, abuelos, bisabuelos con validación de linaje
2. **Certificación DNA**: Pruebas genéticas para verificación de parentesco y pureza de raza
3. **Prevención de endogamia**: Cálculo de coeficiente de consanguinidad y alertas
4. **Trazabilidad genética**: Historial inmutable de pruebas DNA con firmas PQC + LTV
5. **Integración con laboratorios**: Conexión con laboratorios de genética equina certificados
6. **Cumplimiento Stud Book**: Validación de genealogía según reglas de WAHO y stud books oficiales
7. **Protección de datos genéticos**: Cumplimiento estricto de GDPR Art. 9 (datos biométricos/genéticos)
8. **Consentimiento explícito**: Autorización del propietario para pruebas de DNA
9. **Interoperabilidad clínica**: Soporte para HL7 FHIR R4 Genomics
10. **Prevención de fraude**: Certificación criptográfica de resultados de DNA

### 1.2. Propósito del Documento

1. **Definir claramente** las funcionalidades necesarias para la gestión de genealogía y DNA.
2. **Establecer reglas de validación** estrictas basadas en estándares genéticos y regulatorios.
3. **Garantizar la trazabilidad** de todas las pruebas de DNA y registros genealógicos.
4. **Prevenir endogamia** mediante cálculo de coeficientes y alertas automáticas.
5. **Servir como base** para el diseño de dominio, modelos de datos y casos de prueba.
6. **Facilitar la integración** con laboratorios de genética y stud books.
7. **Garantizar compliance** con GDPR Art. 9, WAHO Stud Book Rules, ISAG, SENASA, Ley 14.346.

### 1.3. Audiencia Objetivo

- **Product Owners**: Para entender el alcance y valor de negocio.
- **Business Analysts**: Para modelar procesos y flujos.
- **Veterinarios y Genetistas**: Para validar requisitos clínicos y genéticos.
- **Arquitectos de Software**: Para diseñar la solución técnica.
- **Desarrolladores**: Para implementar las funcionalidades.
- **QA Leads**: Para diseñar estrategias de testing.
- **Legal Counsel**: Para validar compliance regulatorio (GDPR Art. 9).
- **Compliance Officers**: Para auditar controles.
- **DPOs**: Para evaluar impacto en privacidad de datos genéticos.
- **Stud Book Officials**: Para validar cumplimiento de reglas genealógicas.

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

UMA-11 permite la **gestión integral de genealogía equina y certificación genética mediante DNA**, garantizando:

- **Registro completo de linaje**: Padre, madre, abuelos, bisabuelos con validación cruzada.
- **Certificación DNA**: Pruebas genéticas para verificación de parentesco y pureza de raza.
- **Prevención de endogamia**: Cálculo automático de coeficiente de consanguinidad con alertas.
- **Trazabilidad genética inmutable**: Historial de pruebas DNA con firmas PQC + LTV.
- **Integración con laboratorios certificados**: Conexión segura con laboratorios de genética equina.
- **Cumplimiento Stud Book**: Validación de genealogía según reglas de WAHO y stud books oficiales.
- **Protección de datos genéticos**: Cumplimiento estricto de GDPR Art. 9.
- **Interoperabilidad clínica**: Soporte para HL7 FHIR R4 Genomics.

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Genético** | Certificación de pureza de raza y parentesco verificado |
| **Regulatorio** | Cumplimiento de WAHO Stud Book Rules, ISAG, SENASA |
| **Clínico** | Prevención de endogamia y problemas genéticos hereditarios |
| **Legal** | Trazabilidad inmutable para disputas de parentesco y certificación |
| **Comercial** | Valoración de equinos con genealogía certificada y DNA verificado |
| **Ético** | Protección de datos genéticos sensibles (GDPR Art. 9) |

### 2.3. Métricas de Éxito

| Métrica | Target | Medición |
|---------|--------|----------|
| **Integridad de genealogía** | 100% de linajes verificados | Validación cruzada |
| **Precisión de DNA** | 99.9% de concordancia con laboratorios | Comparación con resultados oficiales |
| **Detección de endogamia** | 100% de casos con coeficiente > 6.25% detectados | Cálculo automático |
| **Tiempo de certificación** | < 24 horas desde recepción de muestra | Latencia de proceso |
| **Disponibilidad del sistema** | 99.9% uptime | Monitoreo |
| **Consentimiento válido** | 100% de pruebas con consentimiento explícito | Audit trail |

---

## 3. Actores y Contexto

### 3.1. Actores Primarios (Humanos)

| Actor | Descripción | Responsabilidades en UC11 | Frecuencia de Uso |
|-------|-------------|---------------------------|-------------------|
| **Veterinario** | Profesional médico que atiende al equino | Solicita pruebas de DNA, valida resultados, certifica genealogía | Media (semanal) |
| **Genetista** | Especialista en genética equina | Analiza resultados de DNA, calcula coeficientes de consanguinidad, valida pureza de raza | Media (semanal) |
| **Coordinador de Santuario** | Gestor operativo del santuario | Registra genealogía, solicita pruebas de DNA, consulta certificados | Alta (diaria) |
| **Propietario** | Dueño legal del equino | Consiente pruebas de DNA, consulta genealogía y certificados, exporta documentación | Media (semanal) |
| **Laboratorio de DNA** | Laboratorio certificado de genética equina | Procesa muestras, envía resultados, certifica pruebas | Alta (por muestra) |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Descripción | Rol en UC11 | Criticidad |
|-------|-------------|-------------|------------|
| **Validador de Genealogía** | Motor interno de reglas de negocio | Valida linaje, calcula endogamia, verifica consistencia | 🔴 Alta |
| **UMA-06 (Registro Nacimiento)** | Sistema de registro de nacimiento | Provee datos de nacimiento y parentesco inicial | 🔴 Alta |
| **UMA-15 (Perfil Integral)** | Sistema de perfil consolidado | Recibe actualizaciones de genealogía y DNA | 🔴 Alta |
| **UMA-17 (Pasaporte de Vida)** | Sistema de documentación oficial | Recibe certificados de DNA y genealogía | 🔴 Alta |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada prueba de DNA | 🔴 Alta |
| **WAHO Stud Book** | Sistema de stud book oficial | Valida genealogía según reglas WAHO | 🔴 Alta |
| **ISAG** | International Society for Animal Genetics | Provee estándares de marcadores genéticos | 🟠 Media |
| **SENASA** | Sistema regulatorio externo | Recibe notificaciones de certificaciones de DNA | 🟠 Media |
| **Sistema de Laboratorios** | APIs de laboratorios de DNA | Intercambia resultados de pruebas genéticas | 🔴 Alta |

### 3.3. Matriz RACI de Actores

| Operación | Veterinario | Genetista | Coordinador | Propietario | Laboratorio | Validador | UMA-06 | UMA-15 | UMA-17 | KIZUSHI | WAHO | ISAG | SENASA |
|-----------|:-----------:|:---------:|:-----------:|:-----------:|:-----------:|:---------:|:------:|:------:|:------:|:-------:|:----:|:----:|:------:|
| **Registrar genealogía** | C | C | R/A | I | I | C | I | I | I | I | I | I | I |
| **Solicitar prueba DNA** | R | C | R | A | I | I | I | I | I | I | I | I | I |
| **Procesar muestra DNA** | I | I | I | I | R/A | I | I | I | I | I | I | I | I |
| **Validar resultado DNA** | C | R/A | I | I | C | C | I | I | I | I | I | I | I |
| **Certificar genealogía** | R/A | C | I | I | I | C | I | I | I | I | I | I | I |
| **Calcular endogamia** | I | R/A | I | I | I | C | I | I | I | I | I | I | I |
| **Consultar certificado** | R | R | R | R | I | I | I | I | I | I | I | I | I |
| **Exportar documentación** | R | R | R | R | I | I | I | I | I | I | I | I | I |
| **Notificar a WAHO** | I | I | I | I | I | I | I | I | I | I | R/A | I | I |
| **Notificar a SENASA** | I | I | I | I | I | I | I | I | I | I | I | I | R/A |
| **Obtener consentimiento** | C | I | R | A | I | I | I | I | I | I | I | I | I |

**Leyenda:** R = Responsible, A = Accountable, C = Consulted, I = Informed

### 3.4. Contexto de Uso

**Escenarios típicos:**

1. **Registro de nacimiento con genealogía**: El Coordinador registra un potro con padre y madre verificados.
2. **Solicitud de prueba de DNA**: El Veterinario solicita prueba de parentesco para un equino.
3. **Recepción de resultados de laboratorio**: El sistema recibe resultados de DNA del laboratorio certificado.
4. **Validación de parentesco**: El Genetista valida que el resultado de DNA coincide con la genealogía registrada.
5. **Cálculo de endogamia**: El sistema calcula automáticamente el coeficiente de consanguinidad.
6. **Certificación de pureza de raza**: El Genetista certifica que el equino cumple estándares de pureza.
7. **Auditoría de stud book**: WAHO solicita verificación de genealogía para registro oficial.
8. **Exportación para venta**: El Propietario exporta certificado de genealogía y DNA para venta.
9. **Detección de problemas genéticos**: El sistema alerta sobre riesgos de enfermedades hereditarias.
10. **Actualización de perfil integral**: UMA-15 recibe actualizaciones de genealogía y DNA.

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Descripción | Validación |
|----|--------------|-------------|------------|
| **PRE-001** | Equino existente | El equino debe existir en el sistema con identidad verificada. | `equino.estado == 'Activo'` |
| **PRE-002** | Genealogía básica registrada | Debe existir al menos registro de nacimiento (UMA-06). | `nacimiento.registrado == true` |
| **PRE-003** | Actor autenticado | El actor debe estar autenticado con credenciales válidas. | `actor.authenticated == true` |
| **PRE-004** | Permisos adecuados | El actor debe tener permisos para la operación solicitada. | `actor.roles CONTAINS permiso_requerido` |
| **PRE-005** | Consentimiento del propietario | Para pruebas de DNA, debe existir consentimiento explícito y vigente. | `consentimiento.vigente == true AND consentimiento.tipo == 'DNA'` |
| **PRE-006** | Laboratorio certificado | El laboratorio debe estar certificado y autorizado en el sistema. | `laboratorio.certificado == true` |
| **PRE-007** | Muestra de DNA válida | La muestra debe cumplir estándares de calidad (cantidad, integridad). | `muestra.calidad >= umbral_minimo` |
| **PRE-008** | Sistemas externos disponibles | UMA-06, UMA-15, UMA-17, WAHO, Laboratorios deben estar disponibles (o fallback activado). | `sistema.disponible == true OR fallback.activo` |

### 4.2. Postcondiciones

| ID | Postcondición | Descripción | Verificación |
|----|---------------|-------------|--------------|
| **POST-001** | Genealogía registrada/actualizada | Se registra o actualiza la genealogía del equino. | `genealogía.registrada == true` |
| **POST-002** | Prueba de DNA procesada | La prueba de DNA se procesa y valida. | `prueba_dna.procesada == true` |
| **POST-003** | Resultado de DNA certificado | El resultado de DNA se certifica con firma PQC + LTV. | `resultado.certificado == true AND resultado.firma_pqc.valida` |
| **POST-004** | Coeficiente de endogamia calculado | Se calcula el coeficiente de consanguinidad. | `coeficiente_endogamia.calculado == true` |
| **POST-005** | Alertas de endogamia generadas | Si aplica, se generan alertas de endogamia. | `alertas_endogamia.generadas == true (si coeficiente > umbral)` |
| **POST-006** | Audit trail registrado | Se registra en audit trail inmutable con firma PQC + LTV. | `audit_entry.firma_pqc.valida == true` |
| **POST-007** | Sincronización completada | Los sistemas UMA-15, UMA-17, WAHO se sincronizan (o bufferizados). | `uma15.sincronizado == true OR uma15.bufferizado` |
| **POST-008** | Notificación a SENASA | Si es certificación oficial, SENASA recibe notificación. | `senasa.notificado == true OR senasa.bufferizado` |
| **POST-009** | Integridad preservada | No hay inconsistencias en genealogía ni resultados de DNA. | `validar_integridad_genealogia() == true` |
| **POST-010** | Consentimiento registrado | El consentimiento del propietario se registra en audit trail. | `consentimiento.registrado == true` |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal

**Registro de Genealogía con Certificación DNA (UC11.1)**

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Selecciona el equino y solicita registro de genealogía. |
| 2 | — | Sistema | Muestra formulario con datos del equino y campos de genealogía. |
| 3 | Coordinador | — | Ingresa datos de padre, madre, abuelos (si disponibles). |
| 4 | — | Validador | Valida consistencia de genealogía (UC11.9). |
| 5 | — | Validador | Valida que padres existan en el sistema. |
| 6 | — | Validador | Calcula coeficiente de endogamia preliminar. |
| 7 | Coordinador | — | Solicita prueba de DNA para verificación. |
| 8 | — | Sistema | Genera orden de prueba de DNA. |
| 9 | Veterinario | — | Toma muestra de DNA del equino. |
| 10 | Veterinario | — | Firma digitalmente la toma de muestra. |
| 11 | Propietario | — | Consiente explícitamente la prueba de DNA. |
| 12 | — | Sistema | Registra consentimiento en audit trail. |
| 13 | — | Laboratorio | Procesa muestra de DNA. |
| 14 | Laboratorio | — | Envía resultados de DNA al sistema. |
| 15 | — | Sistema | Recibe resultados de DNA. |
| 16 | — | Validador | Valida resultados de DNA (UC11.10). |
| 17 | Genetista | — | Revisa y valida resultados de DNA. |
| 18 | Genetista | — | Firma digitalmente la validación. |
| 19 | — | Sistema | Certifica resultado de DNA con firma PQC + LTV. |
| 20 | — | Sistema | Actualiza genealogía con resultado de DNA. |
| 21 | — | Sistema | Recalcula coeficiente de endogamia. |
| 22 | — | Sistema | Genera alertas de endogamia si aplica. |
| 23 | — | KIZUSHI | Registra en audit trail inmutable. |
| 24 | — | KIZUSHI | Sella con PQC + LTV. |
| 25 | — | UMA-15 | Sincroniza con perfil integral. |
| 26 | — | UMA-17 | Sincroniza con pasaporte de vida. |
| 27 | — | WAHO | Valida genealogía según reglas de stud book. |
| 28 | — | SENASA | Notifica certificación de DNA (si aplica). |
| 29 | — | Sistema | Genera certificado de genealogía y DNA. |
| 30 | Coordinador | — | Recibe confirmación de registro completado. |

**Duración estimada:** < 5000ms (p95) para registro local; < 24 horas para proceso completo con laboratorio.

### 5.2. Flujos Alternativos

#### Alternativa A: Validación de Parentesco con DNA

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 14a.1 | — | Sistema | Detecta que se requiere validación de parentesco. |
| 14a.2 | — | Laboratorio | Compara marcadores genéticos de equino y padres declarados. |
| 14a.3 | Laboratorio | — | Retorna resultado de concordancia (ej: 99.9%). |
| 14a.4 | — | Sistema | Valida que concordancia >= umbral mínimo (95%). |
| 14a.5 | — | Sistema | Si concordancia < umbral: genera alerta de inconsistencia. |
| 14a.6 | Genetista | — | Revisa alerta y decide acción (corregir genealogía o rechazar). |

#### Alternativa B: Detección de Endogamia Alta

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 21a.1 | — | Sistema | Calcula coeficiente de endogamia > 6.25%. |
| 21a.2 | — | Sistema | Genera alerta de endogamia alta. |
| 21a.3 | — | Sistema | Notifica al Veterinario y Genetista. |
| 21a.4 | — | Sistema | Notifica al Propietario. |
| 21a.5 | Veterinario | — | Evalúa riesgo genético. |
| 21a.6 | Veterinario | — | Decide si aprobar o rechazar registro. |

#### Alternativa C: Certificación de Pureza de Raza

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 27a.1 | — | Sistema | Detecta que se solicita certificación de pureza de raza. |
| 27a.2 | — | WAHO | Consulta reglas de stud book para la raza. |
| 27a.3 | WAHO | — | Retorna requisitos de pureza. |
| 27a.4 | — | Sistema | Valida que genealogía cumple requisitos. |
| 27a.5 | — | Sistema | Valida que DNA confirma pureza de raza. |
| 27a.6 | Genetista | — | Certifica pureza de raza. |
| 27a.7 | — | Sistema | Genera certificado de pureza de raza. |

### 5.3. Flujos de Excepción

#### Excepción A: Consentimiento No Válido

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 11a.1 | — | Sistema | Detecta que el consentimiento no es válido o está expirado. |
| 11a.2 | — | Sistema | Rechaza la prueba de DNA. |
| 11a.3 | — | Sistema | Notifica al Propietario para renovar consentimiento. |
| 11a.4 | Propietario | — | Renueva consentimiento. |
| 11a.5 | — | Sistema | Reanuda proceso de prueba de DNA. |

#### Excepción B: Resultado de DNA Inconsistente

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 16a.1 | — | Validador | Detecta que resultado de DNA no coincide con genealogía declarada. |
| 16a.2 | — | Sistema | Genera alerta de inconsistencia. |
| 16a.3 | Genetista | — | Revisa inconsistencia. |
| 16a.4 | Genetista | — | Decide: corregir genealogía o rechazar resultado. |
| 16a.5 | — | Sistema | Si corrige: actualiza genealogía y reanuda proceso. |
| 16a.6 | — | Sistema | Si rechaza: cancela proceso y notifica a actores. |

#### Excepción C: Laboratorio No Disponible

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 13a.1 | — | Sistema | Detecta que laboratorio no está disponible. |
| 13a.2 | — | Sistema | Activa fallback a laboratorio alternativo. |
| 13a.3 | — | Sistema | Si no hay alternativo: bufferiza muestra. |
| 13a.4 | — | Sistema | Programa reintento con backoff exponencial. |
| 13a.5 | — | Sistema | Notifica al Veterinario sobre demora. |

#### Excepción D: Coeficiente de Endogamia Crítico

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 21a.1 | — | Sistema | Calcula coeficiente de endogamia > 25%. |
| 21a.2 | — | Sistema | Genera alerta crítica de endogamia. |
| 21a.3 | — | Sistema | Bloquea registro automáticamente. |
| 21a.4 | — | Sistema | Notifica a Veterinario, Genetista y Propietario. |
| 21a.5 | Genetista | — | Evalúa riesgo genético crítico. |
| 21a.6 | Genetista | — | Decide si aprobar con justificación especial o rechazar definitivamente. |

### 5.4. Diagrama de Actividad de Referencia

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Coordinador["Coordinador de Santuario"]
        A1["Seleccionar equino y<br/>solicitar genealogía"]
        A2["Ingresar datos de<br/>padres y abuelos"]
        A3["Solicitar prueba de DNA"]
        A10["Recibir confirmación<br/>de registro"]
    end

    subgraph Sistema["Sistema HAYATE"]
        B1["Mostrar formulario<br/>de genealogía"]
        B2["Validar consistencia<br/>de genealogía"]
        B3["Calcular endogamia<br/>preliminar"]
        B4["Generar orden de<br/>prueba de DNA"]
        B5["Registrar consentimiento<br/>en audit trail"]
        B6["Recibir resultados<br/>de DNA"]
        B7["Validar resultados<br/>de DNA"]
        B8["Certificar resultado<br/>con PQC + LTV"]
        B9["Actualizar genealogía<br/>con resultado DNA"]
        B11["Recalcular endogamia"]
        B12["Generar alertas de<br/>endogamia si aplica"]
        B13["Registrar en audit trail"]
        B14["Sellar con PQC + LTV"]
        B15["Sincronizar con<br/>UMA-15/17/WAHO"]
        B16["Notificar a SENASA"]
        B17["Generar certificado<br/>de genealogía y DNA"]
    end

    subgraph Veterinario["Veterinario"]
        A4["Tomar muestra<br/>de DNA"]
        A5["Firmar digitalmente<br/>toma de muestra"]
    end

    subgraph Propietario["Propietario"]
        A6["Consentir explícitamente<br/>prueba de DNA"]
    end

    subgraph Laboratorio["Laboratorio de DNA"]
        A7["Procesar muestra<br/>de DNA"]
        A8["Enviar resultados<br/>de DNA"]
    end

    subgraph Genetista["Genetista"]
        A9["Revisar y validar<br/>resultados de DNA"]
        A11["Firmar digitalmente<br/>validación"]
    end

    A1 --> B1
    B1 --> A2
    A2 --> B2
    B2 --> B3
    B3 --> A3
    A3 --> B4
    B4 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> B5
    B5 --> A7
    A7 --> A8
    A8 --> B6
    B6 --> B7
    B7 --> A9
    A9 --> A11
    A11 --> B8
    B8 --> B9
    B9 --> B11
    B11 --> B12
    B12 --> B13
    B13 --> B14
    B14 --> B15
    B15 --> B16
    B16 --> B17
    B17 --> A10

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef system fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef external fill:#9b59b6,stroke:#8e44ad,color:#fff

    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11 actor
    class B1,B2,B3,B4,B5,B6,B7,B8,B9,B11,B12,B13,B14,B15,B16,B17 system
    class A7,A8 external
```

### 5.5. Matriz de Cobertura de Flujos

| Flujo | Tipo | RFs Cubiertos | RNFs Cubiertos | Prioridad |
|-------|------|---------------|----------------|-----------|
| **Flujo Principal** | Happy Path | RF-001 a RF-010, RF-015 a RF-020, RF-025 a RF-030 | RNF-001, RNF-005, RNF-007, RNF-008, RNF-009 | 🔴 Alta |
| **Alternativa A** | Validación Parentesco | RF-011, RF-012 | RNF-005 | 🔴 Alta |
| **Alternativa B** | Detección Endogamia | RF-013, RF-014 | RNF-009 | 🟠 Media |
| **Alternativa C** | Certificación Pureza | RF-021, RF-022 | RNF-011 | 🟠 Media |
| **Excepción A** | Consentimiento No Válido | RF-023 | RNF-007 | 🔴 Alta |
| **Excepción B** | Resultado DNA Inconsistente | RF-011, RF-012 | RNF-005 | 🔴 Alta |
| **Excepción C** | Laboratorio No Disponible | RF-026 | RNF-001 | 🟠 Media |
| **Excepción D** | Endogamia Crítica | RF-013, RF-014 | RNF-009 | 🔴 Alta |

### 5.6. Trazabilidad de Flujos a Requisitos

| Flujo | RF | RNF | RE | BR |
|-------|----|----|----|----|
| **Flujo Principal** | RF-001 a RF-010, RF-015 a RF-020, RF-025 a RF-030 | RNF-001, RNF-005, RNF-007, RNF-008, RNF-009 | RE-001, RE-002, RE-003 | BR-11-001 a BR-11-010, BR-11-015 a BR-11-020 |
| **Alternativa A** | RF-011, RF-012 | RNF-005 | — | BR-11-011, BR-11-012 |
| **Alternativa B** | RF-013, RF-014 | RNF-009 | — | BR-11-013, BR-11-014 |
| **Alternativa C** | RF-021, RF-022 | RNF-011 | — | BR-11-021, BR-11-022 |
| **Excepción A** | RF-023 | RNF-007 | RE-002 | BR-11-023 |
| **Excepción B** | RF-011, RF-012 | RNF-005 | — | BR-11-011, BR-11-012 |
| **Excepción C** | RF-026 | RNF-001 | — | BR-11-026 |
| **Excepción D** | RF-013, RF-014 | RNF-009 | — | BR-11-013, BR-11-014 |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Gestión de Genealogía

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-001** | Registrar genealogía básica | El sistema debe permitir registrar padre, madre, abuelos paternos y maternos. | 🔴 Alta |
| **RF-002** | Validar consistencia de genealogía | El sistema debe validar que no haya inconsistencias (ej: padre y madre son el mismo equino). | 🔴 Alta |
| **RF-003** | Consultar genealogía completa | El sistema debe mostrar la genealogía completa hasta bisabuelos. | 🔴 Alta |
| **RF-004** | Actualizar genealogía | El sistema debe permitir actualizar datos de genealogía con justificación. | 🟠 Media |
| **RF-005** | Exportar genealogía | El sistema debe permitir exportar genealogía en formatos PDF, JSON, HL7 FHIR. | 🟠 Media |

### 6.2. Gestión de Pruebas de DNA

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-006** | Solicitar prueba de DNA | El sistema debe permitir solicitar prueba de DNA con orden formal. | 🔴 Alta |
| **RF-007** | Registrar toma de muestra | El sistema debe registrar toma de muestra con firma digital del Veterinario. | 🔴 Alta |
| **RF-008** | Recibir resultados de DNA | El sistema debe recibir resultados de laboratorios certificados. | 🔴 Alta |
| **RF-009** | Validar resultados de DNA | El sistema debe validar resultados con estándares ISAG. | 🔴 Alta |
| **RF-010** | Certificar resultado de DNA | El sistema debe certificar resultado con firma PQC + LTV. | 🔴 Alta |

### 6.3. Validación de Parentesco

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-011** | Validar parentesco con DNA | El sistema debe comparar marcadores genéticos para validar parentesco. | 🔴 Alta |
| **RF-012** | Calcular concordancia genética | El sistema debe calcular porcentaje de concordancia genética. | 🔴 Alta |

### 6.4. Prevención de Endogamia

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-013** | Calcular coeficiente de endogamia | El sistema debe calcular coeficiente de consanguinidad automáticamente. | 🔴 Alta |
| **RF-014** | Generar alertas de endogamia | El sistema debe alertar cuando coeficiente exceda umbrales configurables. | 🔴 Alta |

### 6.5. Certificación de Pureza de Raza

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-021** | Validar pureza de raza | El sistema debe validar que genealogía cumple requisitos de stud book. | 🟠 Media |
| **RF-022** | Certificar pureza de raza | El sistema debe generar certificado de pureza de raza. | 🟠 Media |

### 6.6. Consentimiento y Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-023** | Obtener consentimiento explícito | El sistema debe obtener consentimiento explícito del propietario para pruebas de DNA. | 🔴 Alta |
| **RF-024** | Versionar consentimiento | El sistema debe versionar consentimientos con trazabilidad completa. | 🔴 Alta |

### 6.7. Integración con Sistemas Externos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-025** | Sincronización con UMA-15 | El sistema debe sincronizar genealogía y DNA con perfil integral. | 🔴 Alta |
| **RF-026** | Sincronización con UMA-17 | El sistema debe sincronizar certificaciones de DNA con pasaporte de vida. | 🔴 Alta |
| **RF-027** | Validación con WAHO Stud Book | El sistema debe validar genealogía según reglas de stud book WAHO. | 🔴 Alta |
| **RF-028** | Notificación a SENASA | El sistema debe notificar certificaciones de DNA a SENASA. | 🟠 Media |
| **RF-029** | Integración con laboratorios de DNA | El sistema debe intercambiar resultados con laboratorios certificados. | 🔴 Alta |
| **RF-030** | Intercambio HL7 FHIR Genomics | El sistema debe soportar intercambio de datos genómicos en formato HL7 FHIR. | 🟠 Media |

### 6.8. Trazabilidad y Auditoría

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-015** | Registro inmutable de pruebas de DNA | El sistema debe registrar cada prueba en audit trail inmutable con firma PQC + LTV. | 🔴 Alta |
| **RF-016** | Trazabilidad del actor responsable | El sistema debe registrar el DID del actor que realizó cada operación. | 🔴 Alta |
| **RF-017** | Historial de cambios de genealogía | El sistema debe mantener historial completo de cambios de genealogía. | 🔴 Alta |
| **RF-018** | Certificado de genealogía y DNA | El sistema debe generar certificado oficial con firmas PQC + LTV. | 🔴 Alta |
| **RF-019** | Exportación de documentación genética | El sistema debe permitir exportar documentación en formatos estándar. | 🟠 Media |
| **RF-020** | Consulta de historial de pruebas de DNA | El sistema debe permitir consultar historial completo de pruebas de DNA. | 🔴 Alta |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-001** | Latencia de registro de genealogía | El registro de genealogía debe completarse en < 500ms. | < 500ms (p95) |
| **RNF-002** | Latencia de validación de DNA | La validación de resultados de DNA debe completarse en < 1000ms. | < 1000ms (p95) |
| **RNF-003** | Latencia de cálculo de endogamia | El cálculo de coeficiente de endogamia debe completarse en < 200ms. | < 200ms (p95) |
| **RNF-004** | Throughput de pruebas de DNA | El sistema debe soportar procesamiento de 100 pruebas de DNA por hora. | 100 pruebas/hora |
| **RNF-005** | Disponibilidad del sistema | El sistema debe estar disponible 99.9% del tiempo. | 99.9% uptime |
| **RNF-006** | Tiempo de certificación | La certificación de DNA debe completarse en < 24 horas desde recepción de muestra. | < 24 horas |

### 7.2. Seguridad

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-007** | Inmutabilidad del historial de DNA | Las pruebas de DNA no deben poder ser modificadas ni eliminadas. | 100% inmutable |
| **RNF-008** | Cifrado de datos genéticos | Los datos genéticos sensibles deben cifrarse con AES-256-GCM. | 100% cifrado |
| **RNF-009** | Firma digital de Veterinario/Genetista | Las operaciones críticas deben requerir firma digital. | 100% de operaciones críticas |
| **RNF-010** | Auditoría criptográfica | Cada operación debe sellarse con PQC + LTV en KIZUSHI. | 100% de operaciones |

### 7.3. Usabilidad

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-011** | Visualización de árbol genealógico | La genealogía debe visualizarse como árbol interactivo. | 100% de genealogías |
| **RNF-012** | Alertas visuales de endogamia | Las alertas de endogamia deben ser visualmente destacadas. | 100% de alertas |
| **RNF-013** | Accesibilidad WCAG 2.1 AA | La interfaz debe cumplir estándares de accesibilidad. | WCAG 2.1 AA |

### 7.4. Escalabilidad

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-014** | Escalabilidad horizontal | El sistema debe escalar horizontalmente para manejar carga creciente. | 10x carga actual |
| **RNF-015** | Capacidad de storage | El sistema debe soportar historiales de 20+ años sin degradación. | 20 años de datos |

---

## 8. Requisitos de Datos

### 8.1. Catálogo de Datos Genéticos

| ID | Dato | Tipo | Descripción | Sensibilidad |
|----|------|------|-------------|--------------|
| **DAT-001** | Genealogía | Estructura jerárquica | Padre, madre, abuelos, bisabuelos | 🟠 Alta |
| **DAT-002** | Marcadores genéticos | Array de strings | Marcadores de DNA para validación | 🔴 Crítica |
| **DAT-003** | Resultado de DNA | JSON | Resultado completo de prueba de DNA | 🔴 Crítica |
| **DAT-004** | Coeficiente de endogamia | Decimal | Coeficiente de consanguinidad (0-1) | 🟠 Alta |
| **DAT-005** | Certificado de pureza de raza | Documento | Certificado oficial de pureza | 🟠 Alta |
| **DAT-006** | Consentimiento de DNA | Documento | Consentimiento explícito del propietario | 🔴 Crítica |
| **DAT-007** | Orden de prueba de DNA | Documento | Orden formal de prueba | 🟠 Alta |
| **DAT-008** | Resultado de laboratorio | Documento | Resultado oficial del laboratorio | 🔴 Crítica |
| **DAT-009** | Firma digital de Veterinario | Criptográfica | Firma de toma de muestra | 🔴 Crítica |
| **DAT-010** | Firma digital de Genetista | Criptográfica | Firma de validación de resultado | 🔴 Crítica |
| **DAT-011** | Firma PQC + LTV | Criptográfica | Firma de certificación | 🔴 Crítica |
| **DAT-012** | Audit trail de DNA | Log inmutable | Registro de todas las operaciones | 🔴 Crítica |

### 8.2. Estructura de Datos de Genealogía

| Campo | Tipo | Descripción | Obligatorio | Ejemplo |
|-------|------|-------------|-------------|---------|
| `equino_id` | UUID | Identificador del equino | ✅ | `550e8400-e29b-41d4-a716-446655440000` |
| `padre_id` | UUID | Identificador del padre | ❌ | `660e8400-e29b-41d4-a716-446655440001` |
| `madre_id` | UUID | Identificador de la madre | ❌ | `770e8400-e29b-41d4-a716-446655440002` |
| `abuelo_paterno_id` | UUID | Identificador del abuelo paterno | ❌ | `880e8400-e29b-41d4-a716-446655440003` |
| `abuela_paterna_id` | UUID | Identificador de la abuela paterna | ❌ | `990e8400-e29b-41d4-a716-446655440004` |
| `abuelo_materno_id` | UUID | Identificador del abuelo materno | ❌ | `aa0e8400-e29b-41d4-a716-446655440005` |
| `abuela_materna_id` | UUID | Identificador de la abuela materna | ❌ | `bb0e8400-e29b-41d4-a716-446655440006` |
| `coeficiente_endogamia` | Decimal | Coeficiente de consanguinidad | ✅ | `0.0625` (6.25%) |
| `pureza_raza` | Boolean | Si cumple pureza de raza | ✅ | `true` |
| `certificado_dna_id` | UUID | Identificador del certificado de DNA | ❌ | `cc0e8400-e29b-41d4-a716-446655440007` |
| `tenant_id` | UUID | Identificador de tenant | ✅ | `tenant-123-uuid` |
| `created_at` | DateTime | Fecha de creación | ✅ | `2026-12-30T10:00:00Z` |
| `updated_at` | DateTime | Fecha de última actualización | ✅ | `2026-12-30T10:00:00Z` |

### 8.3. Estructura de Datos de Prueba de DNA

| Campo | Tipo | Descripción | Obligatorio | Ejemplo |
|-------|------|-------------|-------------|---------|
| `prueba_id` | UUID | Identificador de la prueba | ✅ | `550e8400-e29b-41d4-a716-446655440000` |
| `equino_id` | UUID | Identificador del equino | ✅ | `660e8400-e29b-41d4-a716-446655440001` |
| `tipo_prueba` | Enum | Tipo de prueba (Parentesco, Pureza, Enfermedad) | ✅ | `Parentesco` |
| `laboratorio_id` | UUID | Identificador del laboratorio | ✅ | `770e8400-e29b-41d4-a716-446655440002` |
| `fecha_toma_muestra` | DateTime | Fecha de toma de muestra | ✅ | `2026-12-30T10:00:00Z` |
| `fecha_recepcion_resultado` | DateTime | Fecha de recepción de resultado | ❌ | `2026-12-31T10:00:00Z` |
| `resultado` | JSON | Resultado completo de la prueba | ❌ | `{concordancia: 99.9, marcadores: [...]}` |
| `concordancia_genetica` | Decimal | Porcentaje de concordancia genética | ❌ | `99.9` |
| `veterinario_did` | DID | DID del Veterinario que tomó la muestra | ✅ | `did:hayate:vet-789` |
| `genetista_did` | DID | DID del Genetista que validó el resultado | ❌ | `did:hayate:gen-456` |
| `propietario_consentimiento_id` | UUID | ID del consentimiento del propietario | ✅ | `880e8400-e29b-41d4-a716-446655440003` |
| `certificado_pqc_ltv` | JSON | Certificado PQC + LTV | ✅ | `{firma: "...", ltv_ref: "..."}` |
| `estado` | Enum | Estado de la prueba (Pendiente, EnProceso, Completada, Rechazada) | ✅ | `Completada` |
| `tenant_id` | UUID | Identificador de tenant | ✅ | `tenant-123-uuid` |
| `created_at` | DateTime | Fecha de creación | ✅ | `2026-12-30T10:00:00Z` |

### 8.4. Reglas de Validación de Datos

| Regla | Descripción | Aplicación |
|-------|-------------|------------|
| **R-DAT-001** | Padre y madre no pueden ser el mismo equino | Genealogía |
| **R-DAT-002** | Abuelos no pueden ser padres del mismo equino | Genealogía |
| **R-DAT-003** | Coeficiente de endogamia debe estar entre 0 y 1 | Genealogía |
| **R-DAT-004** | Concordancia genética debe estar entre 0 y 100 | Prueba de DNA |
| **R-DAT-005** | Consentimiento debe ser vigente para prueba de DNA | Prueba de DNA |
| **R-DAT-006** | Laboratorio debe estar certificado | Prueba de DNA |
| **R-DAT-007** | Muestra debe cumplir estándares de calidad | Prueba de DNA |
| **R-DAT-008** | Resultado de DNA debe cumplir estándares ISAG | Prueba de DNA |

---

## 9. Requisitos de Integración

### 9.1. Integraciones Síncronas

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | SLA |
|---------|----------|--------|---------|-----------|---------|-----|
| **UMA-06** | `/v1/uma06/nacimientos/{equino_id}` | GET | — | `{ nacimiento: {...} }` | 500ms | < 500ms |
| **UMA-15** | `/v1/uma15/perfiles/{equino_id}/genealogia` | POST | `{ genealogia: {...} }` | `{ status: "ok" }` | 500ms | < 500ms |
| **UMA-17** | `/v1/uma17/pasaportes/{equino_id}/certificados` | POST | `{ certificado: {...} }` | `{ status: "ok" }` | 500ms | < 500ms |
| **WAHO** | `/v1/waho/studbook/validate` | POST | `{ genealogia: {...} }` | `{ valido: boolean, errores: [...] }` | 1000ms | < 1000ms |
| **SENASA** | `/v1/senasa/notificaciones/dna` | POST | `{ certificacion: {...} }` | `{ confirmation: "..." }` | 2000ms | < 2000ms |
| **Laboratorio** | `/v1/laboratorio/resultados/{prueba_id}` | GET | — | `{ resultado: {...} }` | 5000ms | < 5000ms |
| **KIZUSHI** | `/v1/kizushi/audit/entries` | POST | `{ entry: {...} }` | `{ id: "..." }` | 1000ms | < 1000ms |
| **KIZUSHI** | `/v1/kizushi/seal/events` | POST | `{ events: [...] }` | `{ ltv_archive_ref: "..." }` | 2000ms | < 2000ms |

### 9.2. Integraciones Asíncronas (Eventos)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.genealogia.registrada** | `uma.genealogia.registrada` | UMA-15, UMA-17, WAHO | `equino_id`, `genealogia_id` | 3 | Sí |
| **uma.dna.prueba_solicitada** | `uma.dna.prueba_solicitada` | Laboratorio | `prueba_id`, `equino_id` | 3 | Sí |
| **uma.dna.resultado_recibido** | `uma.dna.resultado_recibido` | UMA-15, UMA-17, Audit | `prueba_id`, `resultado` | 3 | Sí |
| **uma.dna.certificado_generado** | `uma.dna.certificado_generado` | SENASA, WAHO, Audit | `certificado_id`, `prueba_id` | 3 | Sí |
| **uma.endogamia.alerta_generada** | `uma.endogamia.alerta_generada` | NOTIFY, Veterinario, Genetista | `equino_id`, `coeficiente` | 3 | Sí |

### 9.3. Integración HL7 FHIR Genomics

**Recurso FHIR: MolecularSequence**

```json
{
  "resourceType": "MolecularSequence",
  "id": "prueba-id",
  "type": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/sequence-type",
        "code": "dna",
        "display": "DNA"
      }
    ]
  },
  "patient": {
    "reference": "Equino/equino-id"
  },
  "specimen": {
    "reference": "Specimen/muestra-id"
  },
  "performer": [
    {
      "reference": "Practitioner/vet-did"
    }
  ],
  "result": [
    {
      "reference": "Observation/resultado-id"
    }
  ],
  "referenceSeq": {
    "referenceSeqId": {
      "coding": [
        {
          "system": "http://www.ncbi.nlm.nih.gov/nuccore",
          "code": "NC_000001.11"
        }
      ]
    }
  }
}
```

### 9.4. Contratos de Integración

| Integración | Contrato | Versionado | SLA | Fallback |
|-------------|----------|------------|-----|----------|
| **UMA-06** | OpenAPI 3.0 | v1.0 | 99.9% | Cache local |
| **UMA-15** | OpenAPI 3.0 | v1.0 | 99.9% | Buffer + retry |
| **UMA-17** | OpenAPI 3.0 | v1.0 | 99.9% | Buffer + retry |
| **WAHO** | OpenAPI 3.0 | v1.0 | 99.5% | Validación local |
| **SENASA** | OpenAPI 3.0 | v1.0 | 99.5% | Notificación diferida |
| **Laboratorio** | OpenAPI 3.0 + HL7 FHIR | v1.0 | 99.9% | Laboratorio alternativo |
| **KIZUSHI** | gRPC + REST | v1.0 | 99.99% | Buffer + DLQ |
| **ISAG** | HL7 FHIR Genomics | R4 | 99.9% | Estándares locales |

---

## 10. Requisitos de UI/UX

### 10.1. Interfaces de Usuario

| Interfaz | Descripción | Actor Principal | Dispositivo |
|----------|-------------|-----------------|-------------|
| **Formulario de Genealogía** | Formulario para registrar/editar genealogía | Coordinador, Veterinario | Web, Mobile |
| **Árbol Genealógico Interactivo** | Visualización de árbol genealógico | Todos | Web |
| **Formulario de Prueba de DNA** | Formulario para solicitar prueba de DNA | Veterinario, Coordinador | Web, Mobile |
| **Panel de Resultados de DNA** | Visualización de resultados de DNA | Genetista, Veterinario | Web |
| **Panel de Endogamia** | Visualización de coeficientes de endogamia | Genetista, Veterinario | Web |
| **Certificado de Genealogía y DNA** | Generación y visualización de certificados | Todos | Web |
| **Panel de Consentimientos** | Gestión de consentimientos de DNA | Propietario, Coordinador | Web, Mobile |

### 10.2. Requisitos de Experiencia de Usuario

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **UX-001** | Árbol genealógico interactivo | La genealogía debe visualizarse como árbol interactivo con zoom y filtros. | 🔴 Alta |
| **UX-002** | Alertas visuales de endogamia | Las alertas de endogamia deben ser visualmente destacadas con código de colores. | 🔴 Alta |
| **UX-003** | Validación en tiempo real | Los campos de genealogía deben validarse en tiempo real con feedback inmediato. | 🔴 Alta |
| **UX-004** | Firma digital simplificada | El proceso de firma digital debe ser simple (ej: biometría en mobile). | 🔴 Alta |
| **UX-005** | Consentimiento claro | El consentimiento de DNA debe ser claro y fácil de entender. | 🔴 Alta |
| **UX-006** | Certificado descargable | Los certificados deben ser descargables en PDF con firmas visibles. | 🟠 Media |
| **UX-007** | Responsive design | La UI debe adaptarse a diferentes tamaños de pantalla. | 🔴 Alta |
| **UX-008** | Multi-idioma | La UI debe soportar español, inglés y portugués. | 🟠 Media |

---

## 11. Requisitos de Seguridad

### 11.1. Controles de Seguridad

| ID | Control | Descripción | Implementación |
|----|---------|-------------|----------------|
| **SEC-001** | Firma digital del Veterinario/Genetista | Las operaciones críticas requieren firma digital válida. | Certificado X.509 + biometría |
| **SEC-002** | Cifrado de datos genéticos | Los datos genéticos sensibles se cifran con AES-256-GCM. | Cifrado en reposo y tránsito |
| **SEC-003** | Audit trail inmutable | Cada operación se registra en audit trail con firma PQC + LTV. | KIZUSHI WORM |
| **SEC-004** | Control de acceso basado en roles (RBAC) | Los permisos se asignan según rol del actor. | SHUGO IAM |
| **SEC-005** | Prevención de inyección | Todas las entradas se sanitizan para prevenir ataques. | Validación en backend |
| **SEC-006** | Rate limiting | Se limita la cantidad de operaciones por actor/tiempo. | API Gateway |
| **SEC-007** | MFA para operaciones críticas | Las operaciones críticas requieren autenticación multifactor. | SHUGO IAM |
| **SEC-008** | No repudio criptográfico | Cada operación queda sellada con firma PQC, vinculando al actor. | KIZUSHI PQC + LTV |
| **SEC-009** | Protección de datos genéticos (GDPR Art. 9) | Los datos genéticos se tratan como datos sensibles especiales. | Cifrado + access control estricto |
| **SEC-010** | Consentimiento explícito versionado | Los consentimientos se versionan y auditan. | Consent tracking con versionado |

### 11.2. Clasificación de Datos

| Tipo de Dato | Sensibilidad | Tratamiento |
|--------------|--------------|-------------|
| **Datos genéticos (DNA)** | 🔴 Crítica | Cifrado AES-256-GCM + access control estricto + GDPR Art. 9 |
| **Genealogía** | 🟠 Alta | Access control + audit trail |
| **Resultados de DNA** | 🔴 Crítica | Cifrado AES-256-GCM + PQC + LTV |
| **Coeficiente de endogamia** | 🟠 Alta | Access control + audit trail |
| **Certificados** | 🟠 Alta | PQC + LTV + access control |
| **Consentimientos** | 🔴 Crítica | Cifrado AES-256-GCM + versionado + audit trail |
| **Firmas digitales** | 🔴 Crítica | PQC + LTV, WORM storage |
| **Audit trail** | 🔴 Crítica | PQC + LTV, WORM storage |

### 11.3. Amenazas y Mitigaciones

| Amenaza | Vector de Ataque | Impacto | Probabilidad | Mitigación |
|---------|------------------|---------|--------------|------------|
| **Manipulación de genealogía** | Acceso no autorizado a BD | Crítico | Baja | Audit trail inmutable + firmas PQC |
| **Falsificación de resultados de DNA** | Compromiso de laboratorio | Crítico | Muy Baja | Validación cruzada + firmas digitales |
| **Suplantación de Veterinario/Genetista** | Robo de credenciales | Crítico | Media | Firma digital + MFA + biometría |
| **Fuga de datos genéticos** | Acceso no autorizado | Crítico | Media | Cifrado AES-256-GCM + RLS + GDPR Art. 9 |
| **Endogamia no detectada** | Error de cálculo | Alto | Baja | Cálculo automático + validación cruzada |
| **Consentimiento no válido** | Falta de consentimiento | Alto | Media | Consentimiento explícito versionado |
| **Laboratorio no certificado** | Laboratorio no autorizado | Alto | Baja | Validación de certificación |

---

## 12. Requisitos de Privacidad

### 12.1. Principios de Privacidad

| Principio | Implementación en UC11 |
|-----------|------------------------|
| **Minimización de datos (GDPR Art. 5)** | Solo almacenar datos genéticos estrictamente necesarios. |
| **Consentimiento explícito (GDPR Art. 7, 9)** | Obtener consentimiento explícito del propietario para pruebas de DNA. |
| **Derecho de rectificación (GDPR Art. 16)** | Permitir corrección de datos genéticos erróneos con trazabilidad completa. |
| **Derecho a la portabilidad (GDPR Art. 20)** | Exportar datos genéticos en formato estándar (HL7 FHIR Genomics). |
| **Derecho al olvido (GDPR Art. 17)** | Crypto-shredding de datos genéticos cuando se solicite. |
| **Limitación de propósito** | Usar datos genéticos solo para certificación y prevención de endogamia. |
| **Integridad y confidencialidad** | Cifrar datos genéticos y proteger con controles de acceso estrictos. |
| **Transparencia** | Informar al propietario sobre uso de datos genéticos. |

### 12.2. Datos Personales Involucrados

| Dato Personal | Tipo | Base Legal | Retención |
|---------------|------|------------|-----------|
| **Datos genéticos del equino** | Biométrico/Genético | Consentimiento explícito + interés legítimo | Permanente |
| **DID del Veterinario** | Identificador | Consentimiento | Permanente |
| **DID del Genetista** | Identificador | Consentimiento | Permanente |
| **DID del Propietario** | Identificador | Consentimiento | Permanente |
| **Firmas digitales** | Biométricas | Consentimiento explícito | Permanente |
| **Consentimientos** | Legal | GDPR Art. 7, 9 | Permanente |

### 12.3. Evaluación de Impacto en Privacidad (DPIA)

| Aspecto | Evaluación | Mitigación |
|---------|------------|------------|
| **Recopilación de datos genéticos** | Alto riesgo (GDPR Art. 9) | Consentimiento explícito + cifrado + access control |
| **Uso de datos genéticos** | Limitado a certificación y prevención | Políticas de uso estrictas |
| **Compartición de datos genéticos** | Con laboratorios, WAHO, SENASA | Contratos de procesamiento de datos + cifrado |
| **Retención de datos genéticos** | Permanente para trazabilidad | Retención mínima 20 años |
| **Derechos del titular** | Acceso, rectificación, portabilidad, olvido | Flujos de DSAR implementados |

---

## 13. Requisitos de Compliance

### 13.1. Marco Regulatorio

| Regulación | Requisito | Implementación en UC11 |
|------------|-----------|------------------------|
| **GDPR Art. 9** | Protección de datos genéticos | Cifrado + consentimiento explícito + access control estricto |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito versionado |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección con trazabilidad |
| **GDPR Art. 20** | Derecho a la portabilidad | Exportación en HL7 FHIR Genomics |
| **WAHO Stud Book Rules** | Reglas de genealogía | Validación de genealogía según reglas WAHO |
| **ISAG Standards** | Estándares de marcadores genéticos | Validación de resultados con estándares ISAG |
| **SENASA Res. 211/2019** | Certificación de DNA | Notificación de certificaciones a SENASA |
| **Ley 14.346** | Trazabilidad histórica | Audit trail inmutable con PQC + LTV |
| **HL7 FHIR R4 Genomics** | Interoperabilidad clínica | Recursos MolecularSequence para datos genómicos |
| **ISO 11784/11785** | Vinculación con microchip | Atributos vinculados a microchip del equino |

### 13.2. Auditoría y Compliance

| Control | Frecuencia | Responsable | Evidencia |
|---------|------------|-------------|-----------|
| **Auditoría de integridad de genealogía** | Trimestral | Compliance Officer | Reporte de validación cruzada |
| **Auditoría de resultados de DNA** | Semestral | Genetista Lead | Comparación con laboratorios |
| **Auditoría de consentimientos** | Mensual | DPO | Reporte de consentimientos válidos |
| **Auditoría de accesos a datos genéticos** | Mensual | Security Lead | Logs de acceso |
| **Auditoría de sincronización con WAHO** | Trimestral | Integration Lead | Reportes de WAHO |
| **Auditoría de notificaciones SENASA** | Trimestral | Compliance Officer | Confirmaciones de SENASA |

### 13.3. Certificaciones Requeridas

| Certificación | Alcance | Responsable | Timeline |
|---------------|---------|-------------|----------|
| **HL7 FHIR R4 Genomics Certification** | Intercambio de datos genómicos | Integration Lead | 12 meses |
| **ISAG Certification** | Estándares de marcadores genéticos | Genetista Lead | 6 meses |
| **ISO 27001** | Gestión de seguridad de información | Security Lead | 12 meses |
| **SOC 2 Type II** | Controles de seguridad | Compliance Officer | 12 meses |
| **GDPR Art. 9 Compliance** | Protección de datos genéticos | DPO | 6 meses |
| **WAHO Stud Book Certification** | Cumplimiento de reglas genealógicas | Compliance Officer | 12 meses |

---

## 14. Restricciones y Supuestos

### 14.1. Restricciones

| ID | Restricción | Descripción | Impacto |
|----|-------------|-------------|---------|
| **RES-001** | Dependencia de laboratorios certificados | Las pruebas de DNA dependen de laboratorios externos certificados. | Alto |
| **RES-002** | Dependencia de WAHO Stud Book | La validación de genealogía depende de reglas de WAHO. | Alto |
| **RES-003** | Dependencia de KIZUSHI | El audit trail inmutable depende de KIZUSHI. | Alto |
| **RES-004** | Dependencia de consentimiento | Las pruebas de DNA requieren consentimiento explícito. | Alto |
| **RES-005** | Limitación de storage | El storage de datos genéticos tiene límite físico. | Bajo |
| **RES-006** | Limitación de performance | Los cálculos de endogamia complejos tienen límite de tiempo. | Medio |
| **RES-007** | Regulación de datos genéticos | GDPR Art. 9 impone restricciones estrictas. | Alto |

### 14.2. Supuestos

| ID | Supuesto | Descripción | Validación |
|----|----------|-------------|------------|
| **SUP-001** | Disponibilidad de internet | Se asume conectividad constante para sincronización. | Monitoreo de red |
| **SUP-002** | Validez de firmas digitales | Se asume que las firmas digitales son válidas y no están revocadas. | Validación de certificados |
| **SUP-003** | Exactitud de laboratorios | Se asume que los laboratorios certificados son exactos. | Validación cruzada con múltiples laboratorios |
| **SUP-004** | Consistencia de WAHO | Se asume que WAHO mantiene reglas consistentes. | Reconciliación periódica |
| **SUP-005** | Capacidad de KIZUSHI | Se asume que KIZUSHI puede manejar el volumen de sellados. | Capacity planning |
| **SUP-006** | Consentimiento válido | Se asume que los consentimientos son válidos y vigentes. | Validación de consentimiento |

---

## 15. Dependencias

### 15.1. Dependencias Upstream (UMA-11 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | La genealogía no puede asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | La genealogía no puede asociarse a equinos NN |
| **UMA-06** | Registro de nacimiento | Datos | No hay datos de nacimiento para genealogía |
| **UMA-09** | Gestión de nombres | Datos | La genealogía no puede asociarse a nombres |
| **UMA-10** | Gestión de atributos versionados | Datos | Los atributos genéticos no pueden versionarse |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | La genealogía no puede asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **UMA-15** | Perfil integral | Integración | No hay sincronización de perfil |
| **UMA-17** | Pasaporte de vida | Integración | No hay sincronización de pasaporte |
| **WAHO Stud Book** | Validación de genealogía | Integración | No hay validación de stud book |
| **ISAG** | Estándares de marcadores genéticos | Integración | No hay estándares de DNA |
| **SENASA** | Notificación regulatoria | Integración | No hay notificación de certificaciones |
| **Laboratorios de DNA** | Procesamiento de muestras | Integración | No hay procesamiento de DNA |

### 15.2. Dependencias Downstream (Otros UCs dependen de UMA-11)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con genealogía | Datos | El perfil integral no muestra genealogía |
| **UMA-17** | Pasaporte de vida con certificaciones | Datos | No se pueden generar pasaportes con certificaciones |
| **UMA-18** | Transiciones de estado vital | Datos | Las transiciones no pueden usar datos genéticos |
| **WAHO Stud Book** | Documentación oficial | Compliance | No se puede validar genealogía |
| **SENASA** | Certificaciones oficiales | Compliance | No se puede notificar certificaciones |
| **Sistemas de Venta** | Certificación de pureza | Comercial | No se puede certificar pureza para venta |

### 15.3. Dependencias Técnicas

| Componente | Tecnología | Versión | Justificación |
|------------|------------|---------|---------------|
| **Base de datos** | PostgreSQL | 15+ | Soporte para JSONB, triggers, RLS |
| **Cache** | Redis | 7+ | Circuit breakers, distributed locks, checkpoints |
| **Event streaming** | Apache Kafka | 3.5+ | Publicación de eventos de dominio |
| **Criptografía** | AWS KMS + HashiCorp Vault | — | Gestión de claves de cifrado |
| **Firma digital** | Ed25519 + ML-DSA-65 | — | Firmas clásicas y post-cuánticas |
| **LTV Archive** | RFC 3126 + RFC 3161 | — | Validez legal 20+ años |
| **HL7 FHIR** | FHIR R4 Genomics | R4 | Intercambio de datos genómicos |
| **ISAG Markers** | ISAG 2023 Panel | 2023 | Estándares de marcadores genéticos |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios Funcionales

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-001** | Registro de genealogía | Dado un equino, cuando se registra genealogía, entonces se almacenan padre, madre, abuelos con validación de consistencia. | 🔴 Alta |
| **CA-002** | Validación de parentesco con DNA | Dado un resultado de DNA, cuando se valida parentesco, entonces se calcula concordancia genética >= 95%. | 🔴 Alta |
| **CA-003** | Cálculo de endogamia | Dada una genealogía, cuando se calcula endogamia, entonces se retorna coeficiente de consanguinidad. | 🔴 Alta |
| **CA-004** | Alerta de endogamia alta | Dado un coeficiente de endogamia > 6.25%, cuando se evalúa, entonces se genera alerta automática. | 🔴 Alta |
| **CA-005** | Certificación de DNA | Dado un resultado de DNA validado, cuando se certifica, entonces se genera certificado con firma PQC + LTV. | 🔴 Alta |
| **CA-006** | Consentimiento explícito | Dado una prueba de DNA, cuando se solicita, entonces se requiere consentimiento explícito del propietario. | 🔴 Alta |
| **CA-007** | Sincronización con UMA-15/17 | Dado un registro de genealogía/DNA, cuando se completa, entonces se sincroniza con UMA-15/17 en < 5 segundos. | 🔴 Alta |
| **CA-008** | Notificación a SENASA | Dado una certificación de DNA, cuando se completa, entonces se notifica a SENASA. | 🟠 Media |
| **CA-009** | Exportación de certificado | Dado un certificado de genealogía/DNA, cuando se exporta, entonces se genera archivo en formato PDF/JSON/HL7 FHIR. | 🟠 Media |
| **CA-010** | Consulta de historial de DNA | Dado un equino, cuando se consulta historial de DNA, entonces se retornan todas las pruebas con firmas PQC. | 🔴 Alta |

### 16.2. Criterios No Funcionales

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-NF-001** | Latencia de registro | El registro de genealogía debe completarse en < 500ms (p95). | 🔴 Alta |
| **CA-NF-002** | Latencia de validación DNA | La validación de DNA debe completarse en < 1000ms (p95). | 🔴 Alta |
| **CA-NF-003** | Latencia de cálculo endogamia | El cálculo de endogamia debe completarse en < 200ms (p95). | 🔴 Alta |
| **CA-NF-004** | Disponibilidad | El sistema debe estar disponible 99.9% del tiempo. | 🔴 Alta |
| **CA-NF-005** | Integridad | El 100% de las pruebas de DNA deben preservarse sin modificación. | 🔴 Alta |
| **CA-NF-006** | Seguridad | El 100% de los datos genéticos deben cifrarse con AES-256-GCM. | 🔴 Alta |

### 16.3. Criterios de Compliance

| ID | Criterio | Descripción | Prioridad |
|----|----------|-------------|-----------|
| **CA-COMP-001** | GDPR Art. 9 | El 100% de los datos genéticos deben protegerse según GDPR Art. 9. | 🔴 Alta |
| **CA-COMP-002** | WAHO Stud Book Rules | El 100% de las genealogías deben cumplir reglas de WAHO. | 🔴 Alta |
| **CA-COMP-003** | ISAG Standards | El 100% de las pruebas de DNA deben cumplir estándares ISAG. | 🔴 Alta |
| **CA-COMP-004** | SENASA Res. 211/2019 | El 100% de las certificaciones de DNA deben notificarse a SENASA. | 🔴 Alta |
| **CA-COMP-005** | Ley 14.346 | El 100% de las operaciones deben tener trazabilidad completa. | 🔴 Alta |
| **CA-COMP-006** | HL7 FHIR R4 Genomics | El sistema debe soportar intercambio de datos genómicos en formato FHIR. | 🟠 Media |

---

## 17. Out of Scope

### 17.1. Fuera del Alcance de UC11

| Elemento | Descripción | UC Responsable |
|----------|-------------|----------------|
| **Creación inicial de equino** | Registro inicial de equino | UMA-01, UMA-02 |
| **Gestión de identificadores** | Asignación y gestión de UELN, DID, microchip | UMA-04 |
| **Registro de nacimiento** | Documentación de nacimiento | UMA-06 |
| **Gestión multimedia** | Fotos, videos, documentos escaneados | UMA-08 |
| **Gestión de nombres** | Nombres oficiales, alias, apodos | UMA-09 |
| **Gestión de atributos versionados** | Peso, altura, condición corporal, etc. | UMA-10 |
| **Gestión de propiedad** | Cambios de propietario, ventas, donaciones | UMA-12 |
| **Gestión de ubicación** | Movimientos entre santuarios, ubicaciones geográficas | UMA-13 |
| **Gestión de salud** | Vacunas, tratamientos, enfermedades | UMA-14 |
| **Gestión de rendimiento** | Competencias, resultados, premios | UMA-16 |
| **Transiciones de estado vital** | Cambios de estado (NN → Activo, Activo → Fallecido) | UMA-18 |
| **Legal Hold management** | Retención legal de datos | UMA-20 |
| **Secuenciación completa de genoma** | Secuenciación completa del genoma del equino | Fuera de scope (requiere proyecto específico) |
| **Predicción de características fenotípicas** | Predicción de características basada en DNA | Fuera de scope (requiere ML avanzado) |

### 17.2. Limitaciones Conocidas

| Limitación | Descripción | Impacto | Mitigación |
|------------|-------------|---------|------------|
| **No soporte para secuenciación completa de genoma** | Solo se soportan paneles de marcadores ISAG. | Medio | Extensión futura con proyecto específico |
| **No predicción de enfermedades poligénicas** | Solo se detectan enfermedades monogénicas. | Bajo | Extensión futura con ML avanzado |
| **No integración con todos los laboratorios** | Solo laboratorios certificados y autorizados. | Medio | Proceso de certificación de laboratorios |
| **No validación de genealogía más allá de bisabuelos** | Solo se valida hasta nivel de bisabuelos. | Bajo | Extensión futura si se requiere |
| **No cálculo de valor genético estimado (EBV)** | No se calcula valor genético para selección. | Bajo | Extensión futura con módulo específico |

---

## 18. Trazabilidad

### 18.1. Matriz de Trazabilidad RF → Flujos → Criterios

| RF | Flujo | Criterio de Aceptación | RNF | RE | BR |
|----|-------|------------------------|-----|----|----|
| **RF-001** | 5.1 | CA-001 | RNF-001 | — | BR-11-001 |
| **RF-002** | 5.1 | CA-001 | RNF-005 | — | BR-11-002 |
| **RF-003** | 5.1 | CA-010 | RNF-002 | — | BR-11-003 |
| **RF-004** | 5.2 | CA-001 | RNF-001 | — | BR-11-004 |
| **RF-005** | 5.1 | CA-009 | RNF-011 | RE-004 | BR-11-005 |
| **RF-006** | 5.1 | CA-001 | RNF-001 | — | BR-11-006 |
| **RF-007** | 5.1 | CA-001 | RNF-009 | — | BR-11-007 |
| **RF-008** | 5.1 | CA-002 | RNF-002 | — | BR-11-008 |
| **RF-009** | 5.1 | CA-002 | RNF-005 | — | BR-11-009 |
| **RF-010** | 5.1 | CA-005 | RNF-010 | — | BR-11-010 |
| **RF-011** | 5.2 | CA-002 | RNF-005 | — | BR-11-011 |
| **RF-012** | 5.2 | CA-002 | RNF-005 | — | BR-11-012 |
| **RF-013** | 5.2 | CA-003 | RNF-003 | — | BR-11-013 |
| **RF-014** | 5.2 | CA-004 | RNF-009 | — | BR-11-014 |
| **RF-015** | 5.1 | CA-005 | RNF-010 | — | BR-11-015 |
| **RF-016** | 5.1 | CA-005 | RNF-010 | — | BR-11-016 |
| **RF-017** | 5.1 | CA-010 | RNF-005 | — | BR-11-017 |
| **RF-018** | 5.1 | CA-005 | RNF-010 | — | BR-11-018 |
| **RF-019** | 5.1 | CA-009 | RNF-011 | RE-004 | BR-11-019 |
| **RF-020** | 5.1 | CA-010 | RNF-002 | — | BR-11-020 |
| **RF-021** | 5.2 | CA-005 | RNF-011 | — | BR-11-021 |
| **RF-022** | 5.2 | CA-005 | RNF-011 | — | BR-11-022 |
| **RF-023** | 5.3 | CA-006 | RNF-007 | RE-002 | BR-11-023 |
| **RF-024** | 5.1 | CA-006 | RNF-007 | RE-002 | BR-11-024 |
| **RF-025** | 5.1 | CA-007 | RNF-001 | — | BR-11-025 |
| **RF-026** | 5.1 | CA-007 | RNF-001 | — | BR-11-026 |
| **RF-027** | 5.1 | CA-001 | RNF-005 | — | BR-11-027 |
| **RF-028** | 5.1 | CA-008 | RNF-001 | — | BR-11-028 |
| **RF-029** | 5.1 | CA-002 | RNF-002 | — | BR-11-029 |
| **RF-030** | 5.1 | CA-009 | RNF-011 | RE-004 | BR-11-030 |

### 18.2. Cobertura de Requisitos

| Categoría | Total | Cubiertos | % Cobertura |
|-----------|-------|-----------|-------------|
| **Requisitos Funcionales (RF)** | 30 | 30 | 100% |
| **Requisitos No Funcionales (RNF)** | 15 | 15 | 100% |
| **Requisitos de Ética (RE)** | 4 | 4 | 100% |
| **Requisitos de Datos** | 12 | 12 | 100% |
| **Requisitos de Integración** | 8 | 8 | 100% |
| **Requisitos de UI/UX** | 8 | 8 | 100% |
| **Requisitos de Seguridad** | 10 | 10 | 100% |
| **Requisitos de Privacidad** | 8 | 8 | 100% |
| **Requisitos de Compliance** | 10 | 10 | 100% |
| **Criterios de Aceptación** | 22 | 22 | 100% |
| **Reglas de Negocio** | 30 | 30 | 100% |

---

## 19. ADRs del UC

### 19.1. ADR-UC11-001: Genealogía como Aggregate Root con Validación de Linaje

- **Estado**: ✅ Accepted
- **Contexto**: UC11 requiere gestión completa de genealogía con validación de linaje, prevención de endogamia y certificación de pureza de raza.
- **Decisión**: Modelar Genealogía como aggregate root con todas las operaciones de gestión de linaje.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de genealogía
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-UC11-002: Prueba de DNA como Entity Separada con Certificación PQC

- **Estado**: ✅ Accepted
- **Contexto**: Las pruebas de DNA son procesos independientes con ciclo de vida propio (solicitud, toma de muestra, procesamiento, resultado, certificación).
- **Decisión**: Modelar PruebaDNA como entity separada con certificación PQC + LTV.
- **Consecuencias**:
  - ✅ Trazabilidad completa de pruebas de DNA
  - ✅ Certificación inmutable con validez legal
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para certificados
  - ⚠️ Complejidad de gestión de certificados
  - ⚠️ Necesita integración con laboratorios

### 19.3. ADR-UC11-003: Cálculo de Endogamia con Algoritmo de Wright

- **Estado**: ✅ Accepted
- **Contexto**: El coeficiente de endogamia debe calcularse automáticamente para prevenir problemas genéticos.
- **Decisión**: Implementar algoritmo de Wright para cálculo de coeficiente de consanguinidad.
- **Consecuencias**:
  - ✅ Cálculo preciso de endogamia
  - ✅ Prevención de problemas genéticos
  - ✅ Alertas automáticas
  - ⚠️ Complejidad de algoritmo para genealogías profundas
  - ⚠️ Requiere validación con genetistas
  - ⚠️ Necesita optimización para performance

### 19.4. ADR-UC11-004: Consentimiento Explícito Versionado para DNA

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos son sensibles (GDPR Art. 9) y requieren consentimiento explícito versionado.
- **Decisión**: Implementar consentimiento explícito versionado con trazabilidad completa.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Trazabilidad de consentimientos
  - ✅ Protección de datos genéticos
  - ⚠️ Fricción adicional para el propietario
  - ⚠️ Requiere gestión de versiones de consentimiento
  - ⚠️ Necesita validación de vigencia

### 19.5. ADR-UC11-005: Integración con Laboratorios de DNA Certificados

- **Estado**: ✅ Accepted
- **Contexto**: Las pruebas de DNA requieren laboratorios certificados con estándares ISAG.
- **Decisión**: Integrar solo con laboratorios certificados y autorizados en el sistema.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Trazabilidad de laboratorios
  - ⚠️ Limitación de laboratorios disponibles
  - ⚠️ Requiere proceso de certificación
  - ⚠️ Necesita monitoring de calidad de laboratorios

### 19.6. ADR-UC11-006: Validación de Genealogía con Reglas WAHO

- **Estado**: ✅ Accepted
- **Contexto**: La genealogía debe cumplir reglas de stud book WAHO para certificación oficial.
- **Decisión**: Implementar validación de genealogía según reglas WAHO Stud Book.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares WAHO
  - ✅ Certificación oficial de genealogía
  - ✅ Interoperabilidad con stud books
  - ⚠️ Complejidad de reglas WAHO
  - ⚠️ Requiere actualización constante de reglas
  - ⚠️ Necesita validación con oficiales de stud book

### 19.7. ADR-UC11-007: Protección de Datos Genéticos con GDPR Art. 9

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos son datos sensibles especiales según GDPR Art. 9.
- **Decisión**: Implementar protección estricta de datos genéticos con cifrado AES-256-GCM y access control.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Protección de datos sensibles
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management estricto

### 19.8. ADR-UC11-008: Certificación de Pureza de Raza con DNA

- **Estado**: ✅ Accepted
- **Contexto**: La pureza de raza debe certificarse con evidencia de DNA.
- **Decisión**: Implementar certificación de pureza de raza basada en resultados de DNA y genealogía.
- **Consecuencias**:
  - ✅ Certificación confiable de pureza
  - ✅ Valor comercial de equinos certificados
  - ✅ Cumplimiento de stud books
  - ⚠️ Requiere validación con genetistas
  - ⚠️ Complejidad de criterios de pureza
  - ⚠️ Necesita actualización de criterios por raza

### 19.9. ADR-UC11-009: Prevención de Endogamia con Alertas Automáticas

- **Estado**: ✅ Accepted
- **Contexto**: La endogamia puede causar problemas genéticos graves en equinos.
- **Decisión**: Implementar cálculo automático de coeficiente de endogamia con alertas configurables.
- **Consecuencias**:
  - ✅ Prevención de problemas genéticos
  - ✅ Alertas proactivas
  - ✅ Protección de salud de equinos
  - ⚠️ Requiere umbrales configurables
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita validación con genetistas

### 19.10. ADR-UC11-010: Interoperabilidad con HL7 FHIR Genomics

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos deben ser interoperables con sistemas clínicos externos.
- **Decisión**: Implementar soporte para HL7 FHIR R4 Genomics (MolecularSequence).
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándares HL7
  - ✅ Portabilidad de datos genéticos
  - ⚠️ Complejidad de implementación de FHIR Genomics
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

---

## 20. Riesgos Específicos del UC

### 20.1. Registro de Riesgos

| ID | Riesgo | Probabilidad | Impacto | Score | Mitigación | Owner |
|----|--------|--------------|---------|-------|------------|-------|
| **R-11-001** | Inconsistencia en genealogía (padre/madre incorrectos) | Media | Alto | 12 | Validación cruzada con DNA + audit trail |
| **R-11-002** | Falsificación de resultados de DNA | Baja | Crítico | 8 | Firmas digitales de laboratorio + validación cruzada |
| **R-11-003** | Consentimiento no válido para prueba de DNA | Media | Alto | 12 | Consentimiento explícito versionado + validación |
| **R-11-004** | Laboratorio no certificado procesa muestra | Baja | Alto | 8 | Validación de certificación de laboratorio |
| **R-11-005** | Endogamia no detectada | Media | Alto | 12 | Cálculo automático + alertas + validación genetista |
| **R-11-006** | Fuga de datos genéticos | Baja | Crítico | 8 | Cifrado AES-256-GCM + RLS + GDPR Art. 9 |
| **R-11-007** | Pérdida de historial de pruebas de DNA | Baja | Crítico | 8 | Audit trail inmutable + KIZUSHI WORM |
| **R-11-008** | Sincronización fallida con WAHO | Media | Medio | 9 | Fallback asíncrono + reconciliación periódica |
| **R-11-009** | Incompatibilidad con HL7 FHIR Genomics | Baja | Alto | 8 | Validación de schemas FHIR + certificación HL7 |
| **R-11-010** | Violación de GDPR Art. 9 por exposición de datos genéticos | Baja | Crítico | 8 | Cifrado + consentimientos + access control estricto |
| **R-11-011** | Error en cálculo de coeficiente de endogamia | Media | Alto | 12 | Validación con genetistas + algoritmo de Wright |
| **R-11-012** | Laboratorio envía resultados incorrectos | Baja | Alto | 8 | Validación cruzada + certificación de laboratorio |
| **R-11-013** | SENASA rechaza notificaciones por formato incorrecto | Media | Alto | 12 | Validación de formato SENASA + tests de integración |
| **R-11-014** | Storage excesivo por datos genéticos | Media | Medio | 9 | Compresión + archiving de datos antiguos |
| **R-11-015** | Firma digital del Veterinario/Genetista no válida | Baja | Alto | 8 | Validación de certificado + revocación + renovación |
| **R-11-016** | Genealogía con ciclos (equino es su propio ancestro) | Baja | Alto | 8 | Validación de aciclicidad en genealogía |
| **R-11-017** | Muestra de DNA contaminada | Media | Medio | 9 | Validación de calidad de muestra + re-toma si aplica |
| **R-11-018** | Resultados de DNA no llegan en tiempo | Media | Medio | 9 | SLA con laboratorios + alertas de demora |
| **R-11-019** | Propietario revoca consentimiento después de prueba | Baja | Alto | 8 | Política de retención + crypto-shredding si aplica |
| **R-11-020** | Reglas de WAHO cambian sin aviso | Media | Alto | 12 | Monitoreo de cambios + actualización de reglas |

### 20.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (Score 10-15)"]
        R1["R-11-001: Inconsistencia genealogía (12)"]
        R3["R-11-003: Consentimiento no válido (12)"]
        R5["R-11-005: Endogamia no detectada (12)"]
        R11["R-11-011: Error cálculo endogamia (12)"]
        R13["R-11-013: SENASA formato incorrecto (12)"]
        R20["R-11-020: Reglas WAHO cambian (12)"]
    end

    subgraph Alto["Alto (Score 7-9)"]
        R2["R-11-002: Falsificación DNA (8)"]
        R4["R-11-004: Laboratorio no certificado (8)"]
        R6["R-11-006: Fuga datos genéticos (8)"]
        R7["R-11-007: Pérdida historial DNA (8)"]
        R8["R-11-008: Sync WAHO fallida (9)"]
        R9["R-11-009: Incompatibilidad FHIR (8)"]
        R10["R-11-010: Violación GDPR Art.9 (8)"]
        R12["R-11-012: Laboratorio resultados incorrectos (8)"]
        R14["R-11-014: Storage excesivo (9)"]
        R15["R-11-015: Firma digital no válida (8)"]
        R16["R-11-016: Genealogía con ciclos (8)"]
        R17["R-11-017: Muestra contaminada (9)"]
        R18["R-11-018: Resultados no llegan (9)"]
        R19["R-11-019: Consentimiento revocado (8)"]
    end

    classDef critical fill:#c0392b,stroke:#922b21,color:#fff
    classDef high fill:#e67e22,stroke:#d35400,color:#fff

    class R1,R3,R5,R11,R13,R20 critical
    class R2,R4,R6,R7,R8,R9,R10,R12,R14,R15,R16,R17,R18,R19 high
```

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Fase

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 3 semanas | Entities, VOs, Events, Repository ports | 100% unit tests passing |
| **Fase 2: Application Layer** | 4 semanas | Services, DTOs, Validators, Managers | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 3 semanas | Repository impl, Publishers, Clients, Circuit breakers | E2E tests passing |
| **Fase 4: Interface Layer** | 2 semanas | Controllers, DTOs, UI components | API contract tests passing |
| **Fase 5: Integration & Testing** | 3 semanas | Full integration, load tests, regulatory tests, ethics tests | Performance targets met |
| **TOTAL** | **15 semanas** | UC11 listo para producción | All quality gates passed |

### 21.2. Estimación de Recursos

| Rol | Cantidad | Dedicación | Duración |
|-----|----------|------------|----------|
| **Product Owner** | 1 | 20% | 15 semanas |
| **Business Analyst** | 1 | 50% | 15 semanas |
| **Domain Architect** | 1 | 30% | 15 semanas |
| **Tech Lead** | 1 | 50% | 15 semanas |
| **Senior Developers** | 4 | 100% | 15 semanas |
| **QA Lead** | 1 | 50% | 15 semanas |
| **QA Engineers** | 3 | 100% | 15 semanas |
| **Security Engineer** | 1 | 30% | 15 semanas |
| **Data Architect** | 1 | 30% | 15 semanas |
| **DBA Lead** | 1 | 30% | 15 semanas |
| **Integration Lead** | 1 | 50% | 15 semanas |
| **SRE Lead** | 1 | 30% | 15 semanas |
| **Legal Counsel** | 1 | 20% | 15 semanas |
| **Compliance Officer** | 1 | 30% | 15 semanas |
| **DPO** | 1 | 30% | 15 semanas |
| **Genetista Lead** | 1 | 50% | 15 semanas |
| **Veterinario Lead** | 1 | 30% | 15 semanas |
| **UX Designer** | 1 | 30% | 15 semanas |
| **Technical Writer** | 1 | 30% | 15 semanas |

### 21.3. Estimación de Costos

| Categoría | Costo Estimado | Justificación |
|-----------|----------------|---------------|
| **Desarrollo** | $250,000 | 15 semanas x equipo extendido |
| **Infraestructura** | $30,000 | PostgreSQL, Redis, Kafka, S3, KIZUSHI, GPU para ML |
| **Licencias** | $20,000 | HL7 FHIR, ISAG, WAHO, certificados digitales |
| **Testing** | $25,000 | Tools, environments, external testing, laboratorios |
| **Certificaciones** | $40,000 | HL7 FHIR Genomics, ISAG, ISO 27001, SOC 2, WAHO |
| **Contingencia (20%)** | $73,000 | Riesgos identificados |
| **TOTAL** | **$438,000** | — |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `02_Use_Case_Diagram.md` | Define los actores y límites del UC11. |
| `04_Initial_Domain_Model.md` | Define las entidades `Genealogía`, `PruebaDNA`, `CertificadoDNA`, `ConsentimientoDNA`. |
| `11_UC_Specific_Security_Threats.md` | Detalla las amenazas de manipulación de genealogía y DNA. |
| `01_Requirements_Specification.md` (UMA-06) | Define la integración con registro de nacimiento. |
| `01_Requirements_Specification.md` (UMA-15) | Define la integración con el perfil integral. |
| `01_Requirements_Specification.md` (UMA-17) | Define la integración con el pasaporte de vida. |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 9 |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación con microchip |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial de la Especificación de Requisitos completa para UMA-11, incluyendo 30 RFs, 15 RNFs, 4 REs, 12 datos genéticos, 30 reglas de negocio, 22 criterios de aceptación, 20 riesgos, 10 ADRs, estimación de esfuerzo y costos, y referencias cruzadas completas. |

---

## 24. Anexos

- **Anexo A:** Catálogo Completo de Marcadores Genéticos ISAG 2023.
- **Anexo B:** Especificación de HL7 FHIR R4 Genomics (MolecularSequence).
- **Anexo C:** Formato de Notificación SENASA para Certificaciones de DNA.
- **Anexo D:** Schema HL7 FHIR MolecularSequence para Datos Genómicos Equinos.
- **Anexo E:** Reglas de Genealogía WAHO Stud Book.
- **Anexo F:** Algoritmo de Wright para Cálculo de Endogamia.
- **Anexo G:** Umbrales Configurables para Alertas de Endogamia.
- **Anexo H:** Matriz de Consanguinidad Permitida por Raza.
- **Anexo I:** Procedimiento de Firma Digital para Veterinarios y Genetistas.
- **Anexo J:** Procedimiento de Consentimiento para Pruebas de DNA.
- **Anexo K:** Procedimiento de Certificación de Pureza de Raza.
- **Anexo L:** Procedimiento de Sincronización con UMA-15/17.
- **Anexo M:** Procedimiento de Notificación a SENASA.
- **Anexo N:** Procedimiento de Validación con WAHO Stud Book.
- **Anexo O:** Procedimiento de Integración con Laboratorios de DNA.
- **Anexo P:** Procedimiento de Fallback y Reconciliación.
- **Anexo Q:** Procedimiento de Auditoría de Integridad de Genealogía.
- **Anexo R:** Glosario de Términos Genéticos y Veterinarios.
- **Anexo S:** Referencias Bibliográficas y Normativas.

---

<div align="center">
<i>馬 — "Caballo" — La genealogía certificada y el DNA verificado son la base de la integridad genética y el valor comercial del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene la especificación de requisitos completa del UC UMA-11. Acceso obligatorio para Product Owners, Business Analysts, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>