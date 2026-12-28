# 01_Requirements_Specification — Especificación de Requisitos del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Legal Counsel, Compliance Officers, Registradores de Stud Book y auditores de integridad de identidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148, Reglas de Nomenclatura de Stud Books Internacionales (WAHO), ISO 11784/11785, Ley 14.346, GDPR Art. 5 (Integridad y Confidencialidad)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Actores y Roles](#2-actores-y-roles)
- [3. Requisitos Funcionales (RF)](#3-requisitos-funcionales-rf)
- [4. Requisitos No Funcionales (RNF)](#4-requisitos-no-funcionales-rnf)
- [5. Requisitos de Ética y Compliance (RE)](#5-requisitos-de-ética-y-compliance-re)
- [6. Reglas de Negocio](#6-reglas-de-negocio)
- [7. Criterios de Aceptación de Alto Nivel](#7-criterios-de-aceptación-de-alto-nivel)
- [8. Matriz de Trazabilidad](#8-matriz-de-trazabilidad)
- [9. Riesgos y Mitigaciones](#9-riesgos-y-mitigaciones)
- [10. Referencias Cruzadas](#10-referencias-cruzadas)
- [11. Historial de Cambios](#11-historial-de-cambios)
- [12. Anexos](#12-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento define la **Especificación de Requisitos** para el caso de uso **UMA-09: Gestionar Nombres y Alias**. A diferencia de la creación inicial de la identidad (UMA-01/02), este UC se centra en la **gestión dinámica y histórica** de los nombres registrados, nombres de establo, alias y apodos de un equino a lo largo de su vida. 

Este proceso es crítico para la integridad de la identidad equina, ya que los cambios de nombre o la adición de alias deben cumplir con estrictas regulaciones de los Stud Books (ej. unicidad dentro del año de nacimiento, prohibición de nombres ofensivos o reservados) y deben dejar un rastro de auditoría inmutable para prevenir fraudes de identidad o suplantación.

### 1.2. Propósito

1. **Definir claramente** las funcionalidades necesarias para gestionar nombres y alias.
2. **Establecer reglas de validación** estrictas basadas en estándares de Stud Books internacionales.
3. **Garantizar la trazabilidad histórica** de todos los cambios de nombre.
4. **Prevenir fraudes** de identidad mediante controles de seguridad y auditoría inmutable.
5. **Servir como base** para el diseño de dominio, modelos de datos y casos de prueba.

### 1.3. Alcance

Este documento cubre:
- ✅ Creación, lectura, actualización y desactivación de nombres y alias.
- ✅ Validación automática de reglas de nomenclatura (longitud, caracteres, palabras reservadas, unicidad).
- ✅ Registro histórico inmutable de cambios de nombre.
- ✅ Integración con APIs de Stud Books para validación de disponibilidad de nombres.
- ✅ Prevención de fraude y suplantación de identidad.

### 1.4. No Alcance

- ❌ Creación inicial de la identidad del equino (→ **UMA-01 / UMA-02**).
- ❌ Cambio de propiedad del equino (→ **UMA-10**).
- ❌ Gestión de genealogía (→ **UMA-11**).

---

## 2. Actores y Roles

### 2.1. Actores Primarios

| Actor | Descripción | Responsabilidades en UC09 |
|-------|-------------|---------------------------|
| **Propietario** | Dueño legal del equino | Solicita cambios de nombre o adición de alias. Proporciona justificación para cambios. |
| **Coordinador de Santuario** | Gestor del santuario | Gestiona nombres de establo y alias internos para identificación operativa. |
| **Registrador de Stud Book** | Oficial de registro externo | Valida y aprueba cambios de nombre registrados oficialmente (vía integración o portal). |

### 2.2. Actores Secundarios (Sistemas)

| Actor | Descripción | Rol en UC09 |
|-------|-------------|-------------|
| **UMA-01/02 (Core Identity)** | Sistema de identidad central | Proporciona la identidad base del equino al que se le añaden nombres/alias. |
| **Validador de Nombres (Automated)** | Motor de reglas de negocio | Valida automáticamente longitud, caracteres, palabras reservadas y unicidad. |
| **API de Stud Book** | Sistema externo de registro | Valida la disponibilidad global del nombre y registra cambios oficiales. |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada cambio de nombre o alias. |

---

## 3. Requisitos Funcionales (RF)

### 3.1. Gestión CRUD de Nombres y Alias

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-001** | Registrar nombre oficial | El sistema debe permitir registrar un nombre oficial para un equino, sujeto a validación de Stud Book. | 🔴 Alta |
| **RF-002** | Registrar alias/nombre de establo | El sistema debe permitir registrar múltiples alias o nombres de establo para uso interno. | 🟠 Media |
| **RF-003** | Consultar historial de nombres | El sistema debe mostrar el historial completo de nombres y alias de un equino, con fechas y responsables. | 🔴 Alta |
| **RF-004** | Solicitar cambio de nombre | El sistema debe permitir solicitar un cambio de nombre oficial, requiriendo justificación obligatoria. | 🔴 Alta |
| **RF-005** | Desactivar alias | El sistema debe permitir desactivar (no eliminar físicamente) un alias que ya no se utiliza. | 🟠 Media |
| **RF-006** | Establecer nombre principal | El sistema debe permitir designar uno de los nombres registrados como el "nombre principal" visible. | 🟠 Media |

### 3.2. Validación de Nomenclatura

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-007** | Validar longitud del nombre | El sistema debe validar que el nombre tenga entre 2 y 50 caracteres. | 🔴 Alta |
| **RF-008** | Validar caracteres permitidos | El sistema debe validar que el nombre solo contenga letras (A-Z), números (0-9), espacios y guiones. | 🔴 Alta |
| **RF-009** | Validar palabras reservadas | El sistema debe rechazar nombres que contengan palabras reservadas (ej. "SOLD", "TEST", "UNKNOWN") o ofensivas. | 🔴 Alta |
| **RF-010** | Validar unicidad en Stud Book | El sistema debe consultar la API del Stud Book para verificar que el nombre oficial no esté registrado en el mismo año de nacimiento. | 🔴 Alta |
| **RF-011** | Validar unicidad de alias interno | El sistema debe validar que el alias no esté ya en uso activo dentro del mismo santuario/tenant. | 🟠 Media |
| **RF-012** | Validar formato de prefijos/sufijos | El sistema debe validar el uso correcto de prefijos de criadero (ej. "HF " para Haras F) si aplica. | 🟠 Media |

### 3.3. Trazabilidad y Auditoría

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-013** | Registro inmutable de cambios | El sistema debe registrar cada cambio de nombre o alias en un log inmutable (KIZUSHI) con marca de tiempo y DID del actor. | 🔴 Alta |
| **RF-014** | Justificación obligatoria | El sistema debe requerir una justificación escrita (mínimo 50 caracteres) para cualquier cambio de nombre oficial. | 🔴 Alta |
| **RF-015** | Historial de versiones de nombre | El sistema debe mantener todas las versiones anteriores del nombre, marcadas con fecha de inicio y fin de vigencia. | 🔴 Alta |

### 3.4. Integración con Sistemas Externos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RF-016** | Sincronización con Stud Book | El sistema debe sincronizar los cambios de nombre aprobados con la API del Stud Book correspondiente. | 🔴 Alta |
| **RF-017** | Notificación de rechazo de nombre | El sistema debe notificar al propietario si el Stud Book rechaza el nombre solicitado, incluyendo el motivo. | 🟠 Media |
| **RF-018** | Fallback de validación | Si la API del Stud Book no está disponible, el sistema debe permitir el registro como "pendiente de validación externa" con una advertencia clara. | 🟠 Media |

---

## 4. Requisitos No Funcionales (RNF)

### 4.1. Performance

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-001** | Latencia de validación de nombre | La validación local de reglas de nomenclatura debe completarse en < 200ms. | < 200ms (p95) |
| **RNF-002** | Latencia de consulta de Stud Book | La consulta de disponibilidad de nombre a la API externa debe tener un timeout de < 2000ms. | < 2000ms (p95) |
| **RNF-003** | Latencia de consulta de historial | La consulta del historial de nombres de un equino debe completarse en < 300ms. | < 300ms (p95) |

### 4.2. Seguridad

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-004** | Inmutabilidad del historial | Los registros históricos de nombres no deben poder ser modificados ni eliminados (solo desactivados o superados por una nueva versión). | 100% inmutable |
| **RNF-005** | Prevención de inyección de nombres | El sistema debe sanitizar todas las entradas de nombres para prevenir XSS o inyección de comandos. | 100% sanitizado |
| **RNF-006** | Autenticación fuerte para cambios | Los cambios de nombre oficial deben requerir autenticación MFA del propietario o un autorizado. | MFA obligatorio |

### 4.3. Usabilidad

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-007** | Feedback inmediato de validación | El sistema debe mostrar errores de validación de nombre en tiempo real mientras el usuario escribe. | < 500ms de retraso |
| **RNF-008** | Claridad en el historial | El historial de nombres debe mostrar claramente cuál es el nombre actual y cuáles son históricos. | 100% de claridad visual |

### 4.4. Compliance y Ética

| ID | Requisito | Descripción | Target |
|----|-----------|-------------|--------|
| **RNF-009** | Cumplimiento de reglas WAHO | El sistema debe aplicar las reglas de nomenclatura de la World Arabian Horse Organization (WAHO) o el Stud Book local. | 100% de cumplimiento |
| **RNF-010** | Prevención de nombres ofensivos | El sistema debe mantener y aplicar una lista negra actualizada de palabras ofensivas o inapropiadas. | 100% de bloqueo |

---

## 5. Requisitos de Ética y Compliance (RE)

| ID | Requisito | Descripción | Justificación Ética/Legal |
|----|-----------|-------------|---------------------------|
| **RE-001** | Transparencia en cambios de identidad | Todo cambio de nombre debe ser transparente y accesible en el historial público del equino. | Previene el fraude y la suplantación de identidad en ventas o competiciones. |
| **RE-002** | Protección contra nombres ofensivos | El sistema debe bloquear activamente nombres que sean insultantes, políticos o inapropiados. | Mantiene la dignidad del deporte ecuestre y cumple con normas de Stud Books. |
| **RE-003** | Derecho a la rectificación (GDPR) | Si un nombre contiene datos personales incorrectos, el propietario debe poder solicitar su corrección con trazabilidad. | Cumplimiento del GDPR Art. 16 (Derecho de rectificación). |
| **RE-004** | No repudio de cambios | El actor que solicita un cambio de nombre debe quedar vinculado criptográficamente a la solicitud. | Garantiza la responsabilidad y previene disputas legales. |

---

## 6. Reglas de Negocio

| ID | Regla de Negocio | Descripción |
|----|------------------|-------------|
| **BR-UMA-09-001** | Longitud mínima y máxima | Un nombre debe tener entre 2 y 50 caracteres. |
| **BR-UMA-09-002** | Caracteres permitidos | Solo se permiten letras mayúsculas/minúsculas (A-Z), números (0-9), espacios y guiones (-). No se permiten caracteres especiales (@, #, $, etc.). |
| **BR-UMA-09-003** | Prohibición de números puros | Un nombre no puede consistir únicamente en números. |
| **BR-UMA-09-004** | Lista negra de palabras | El nombre no puede contener palabras de la lista negra (ej. "SOLD", "TEST", "UNKNOWN", o palabras ofensivas configuradas). |
| **BR-UMA-09-005** | Unicidad en año de nacimiento | Un nombre oficial no puede estar registrado previamente para otro equino nacido en el mismo año en el mismo Stud Book. |
| **BR-UMA-09-006** | Prefijo de criadero | Si el equino tiene un criadero registrado, el nombre debe comenzar con el prefijo del criadero seguido de un espacio (ej. "HF NOMBRE"). |
| **BR-UMA-09-007** | Justificación de cambio | Cualquier cambio de nombre oficial requiere una justificación escrita de al menos 50 caracteres. |
| **BR-UMA-09-008** | Límite de alias | Un equino puede tener un máximo de 5 alias activos simultáneamente. |
| **BR-UMA-09-009** | Unicidad de alias interno | Un alias no puede estar activo para más de un equino dentro del mismo tenant/santuario al mismo tiempo. |
| **BR-UMA-09-010** | Fallback de validación externa | Si la API del Stud Book no responde en 2000ms, el nombre se marca como "Pendiente de Validación Externa" y se permite continuar con una advertencia. |

---

## 7. Criterios de Aceptación de Alto Nivel

1. **Dado** un Propietario autenticado con MFA, **cuando** solicita registrar un nombre válido y único, **entonces** el sistema lo registra, lo sincroniza con el Stud Book y actualiza el historial inmutable.
2. **Dado** un usuario que intenta registrar un nombre con caracteres prohibidos o de la lista negra, **entonces** el sistema rechaza la solicitud inmediatamente y muestra el motivo específico.
3. **Dado** un nombre que ya está registrado para otro equino del mismo año, **cuando** se intenta registrar, **entonces** el sistema rechaza la solicitud citando la regla de unicidad.
4. **Dado** un cambio de nombre oficial, **cuando** se guarda, **entonces** el nombre anterior se marca como histórico con fecha de fin, y el nuevo nombre se marca como actual, dejando un rastro de auditoría inmutable.
5. **Dado** que la API del Stud Book no está disponible, **cuando** se registra un nombre, **entonces** el sistema lo guarda como "Pendiente de Validación Externa" y programa un reintento automático.

---

## 8. Matriz de Trazabilidad

| ID Requisito | Diagrama de Casos de Uso | Diagrama de Actividad | Modelo de Dominio | Casos de Prueba BDD |
|--------------|--------------------------|-----------------------|-------------------|---------------------|
| **RF-001** a **RF-006** | UC-09.1, UC-09.2 | Flow-09.1 | Nombre, Alias, HistorialNombre | BDD-09-001 a BDD-09-006 |
| **RF-007** a **RF-012** | UC-09.3 | Flow-09.2 | ValidadorDeNombres | BDD-09-007 a BDD-09-012 |
| **RF-013** a **RF-015** | UC-09.4 | Flow-09.3 | AuditTrail, HistorialNombre | BDD-09-013 a BDD-09-015 |
| **RF-016** a **RF-018** | UC-09.5 | Flow-09.4 | IntegracionStudBook | BDD-09-016 a BDD-09-018 |
| **RNF-001** a **RNF-010** | N/A | N/A | N/A | BDD-09-019 a BDD-09-028 |
| **RE-001** a **RE-004** | N/A | N/A | N/A | BDD-09-029 a BDD-09-032 |

---

## 9. Riesgos y Mitigaciones

| ID | Riesgo | Probabilidad | Impacto | Score | Mitigación |
|----|--------|--------------|---------|-------|------------|
| **R-09-001** | Colisión de nombres no detectada por fallo en API de Stud Book | Media | Alto | 12 | Fallback a "Pendiente de Validación" + reintento programado + alerta manual. |
| **R-09-002** | Intento de fraude con cambio de nombre para ocultar historial | Baja | Crítico | 8 | Historial inmutable (KIZUSHI) que muestra todos los nombres anteriores. |
| **R-09-003** | Inyección de nombres maliciosos (XSS/SQLi) | Media | Alto | 12 | Sanitización estricta de entrada y validación de regex en el backend. |
| **R-09-004** | Lista negra de palabras desactualizada | Media | Medio | 9 | Proceso automatizado o semestral para actualizar la lista negra desde fuentes de Stud Books. |
| **R-09-005** | Pérdida de trazabilidad de cambios de nombre | Baja | Crítico | 8 | Uso obligatorio de KIZUSHI para sellar criptográficamente cada cambio. |

---

## 10. Referencias Cruzadas

### 10.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `02_Use_Case_Diagram.md` | Define los actores y límites del UC09. |
| `04_Initial_Domain_Model.md` | Define las entidades `Nombre`, `Alias` e `HistorialNombre`. |
| `11_UC_Specific_Security_Threats.md` | Detalla las amenazas de fraude de identidad y mitigaciones. |

### 10.2. Estándares Externos

| Estándar | Organización | Aplicación en UC09 |
|----------|--------------|---------------------|
| **WAHO Naming Rules** | World Arabian Horse Organization | Reglas de longitud, caracteres y unicidad de nombres. |
| **GDPR Art. 16** | Unión Europea | Derecho de rectificación de nombres que contengan datos personales. |
| **ISO 11784/11785** | ISO | Vinculación del nombre al identificador electrónico (microchip). |

---

## 11. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de la Especificación de Requisitos para UMA-09, incluyendo RFs, RNFs, REs, Reglas de Negocio y Matriz de Trazabilidad. |

---

## 12. Anexos

- **Anexo A:** Lista de Palabras Reservadas y Prohibidas (Lista Negra).
- **Anexo B:** Reglas de Nomenclatura Específicas de Stud Books (WAHO, Jockey Club, etc.).
- **Anexo C:** Diagrama de Flujo de Validación de Nombres.

---

<div align="center">
<i>馬 — "Caballo" — La integridad del nombre es la base de la identidad y el historial del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene la especificación de requisitos del UC UMA-09. Acceso obligatorio para Product Owners, Business Analysts, Legal Counsel y auditores.</i>
</div>