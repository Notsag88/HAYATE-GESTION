# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-24  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Legal Counsel, Compliance Officers y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148, TOGAF, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC06 en el EPIC 01](#2-contexto-del-uc06-en-el-epic-01)
- [3. Mapa de Dependencias de Casos de Uso](#3-mapa-de-dependencias-de-casos-de-uso)
- [4. Puntos de Contacto de Integración (APIs, Eventos, Datos)](#4-puntos-de-contacto-de-integración-apis-eventos-datos)
- [5. Referencias Cruzadas con Documentos del EPIC 01](#5-referencias-cruzadas-con-documentos-del-epic-01)
- [6. Referencias Cruzadas con Documentos de 00_Global](#6-referencias-cruzadas-con-documentos-de-00_global)
- [7. Referencias Cruzadas con Estándares Externos](#7-referencias-cruzadas-con-estándares-externos)
- [8. Matriz de Trazabilidad Completa](#8-matriz-de-trazabilidad-completa)
- [9. ADRs de Contexto e Integración](#9-adrs-de-contexto-e-integración)
- [10. Riesgos de Contexto e Integración](#10-riesgos-de-contexto-e-integración)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)
- [12. Historial de Cambios](#12-historial-de-cambios)
- [13. Anexos](#13-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento establece el **contexto arquitectónico y de negocio** del Caso de Uso **UMA-06: Registrar Nacimiento** dentro del ecosistema HAYATE y el **EPIC 01: Identidad y Ciclo de Vida Equino**. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** con todos los artefactos del proyecto y estándares externos aplicables.

UMA-06 es el **evento fundacional** del ciclo de vida del equino en el sistema. A diferencia de otros UCs que gestionan estados existentes, UMA-06 crea la identidad inicial, vincula la genealogía (padres), valida la unicidad (anti-duplicados) y emite el primer certificado legal, estableciendo las bases para todos los procesos posteriores (genealogía, pasaporte de vida, competiciones).

### 1.2. Propósito

1. **Situar UMA-06** en el contexto global del EPIC 01 y la arquitectura HAYATE.
2. **Mapear dependencias** críticas con otros UCs (UMA-01, UMA-02, UMA-05, UMA-11, UMA-17).
3. **Definir contratos de integración** claros (endpoints, payloads, eventos Kafka).
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta estándares regulatorios.
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto e integración.
6. **Identificar y mitigar riesgos** de integración y dependencia de sistemas externos.

---

## 2. Contexto del UC06 en el EPIC 01

### 2.1. Posición en el Ciclo de Vida Equino

UMA-06 representa el **punto de partida** (génesis) de la identidad digital del equino en HAYATE. Es el primer punto de contacto donde se establecen:
- La identidad provisional (UELN provisional, código de caso).
- La genealogía inmediata (vinculación con madre y padre registrados).
- La validación de unicidad (prevención de registros duplicados).
- La base legal inicial (primer certificado con validez regulatoria).

### 2.2. Diagrama de Contexto del EPIC 01

```plantuml
@startuml EPIC01_Context_UMA06
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UMA-06 en el EPIC 01: Identidad y Ciclo de Vida (疾風)

rectangle "EPIC 01: Identidad y Ciclo de Vida Equino" {
    
    rectangle "UMA-01\nRegistrar Equino Identificado" as UMA01
    rectangle "UMA-02\nRegistrar Equino NN" as UMA02
    rectangle "UMA-05\nDetectar Duplicados" as UMA05
    
    rectangle "UMA-06\nRegistrar Nacimiento\n(Punto de Partida)" as UMA06 #LightGreen
    
    rectangle "UMA-11\nGestionar Genealogía" as UMA11
    rectangle "UMA-17\nGenerar Pasaporte de Vida" as UMA17
    rectangle "UMA-18\nGestionar Transiciones" as UMA18
}

' Upstream Dependencies
UMA01 .up.> UMA06 : "Provee datos de padres\n(Identificados)"
UMA02 .up.> UMA06 : "Provee datos de padres\n(NN)"
UMA05 .up.> UMA06 : "Validación de unicidad\n(Pre-requisito)"

' Downstream Dependencies
UMA06 .down.> UMA11 : "Dispara registro de\ngenealogía"
UMA06 .down.> UMA17 : "Habilita generación de\nPasaporte de Vida"
UMA06 .down.> UMA18 : "Establece estado\ninicial 'NN' o 'Activo'"

note right of UMA06
  **El Evento Fundacional:**
  - Crea identidad provisional
  - Vincula genealogía
  - Valida unicidad
  - Emite primer certificado legal
  - Base para todos los UCs downstream
end note

@enduml
```

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (Pre-requisitos)

| UC Dependiente | Tipo de Dependencia | Descripción del Impacto |
|----------------|---------------------|-------------------------|
| **UMA-01** | Datos | Requiere que los padres (si son identificados) existan y estén en estado válido en UMA-01. |
| **UMA-02** | Datos | Requiere que los padres (si son NN) existan y estén registrados en UMA-02. |
| **UMA-05** | Síncrona (Pre-requisito) | Debe ejecutarse UMA-05 para validar que el nuevo nacimiento no es un duplicado antes de finalizar el registro en UMA-06. |

### 3.2. Dependencias Downstream (Consumidores)

| UC Consumidor | Tipo de Dependencia | Descripción del Impacto |
|---------------|---------------------|-------------------------|
| **UMA-11** | Evento de Dominio | Consume `uma.nacimientos.genealogias` para construir el árbol genealógico del equino. |
| **UMA-17** | Datos / Evento | Requiere que el nacimiento esté registrado y certificado para permitir la generación del "Pasaporte de Vida". |
| **UMA-18** | Datos | Utiliza el estado inicial establecido en UMA-06 para gestionar futuras transiciones de estado vital. |

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Contratos de API (Entrada/Salida)

| Dirección | Sistema | Endpoint / Topic | Método | Payload Clave |
|-----------|---------|------------------|--------|---------------|
| **Entrada** | Frontend / Mobile | `POST /v1/nacimientos/registrar` | POST | `{ equino_id, madre_id, padre_id, fecha_nacimiento, lugar_nacimiento, sexo, raza }` |
| **Entrada** | Frontend / Mobile | `POST /v1/nacimientos/{id}/validar-genealogia` | POST | `{ stud_book_id }` |
| **Entrada** | Frontend / Mobile | `POST /v1/nacimientos/{id}/certificado` | POST | `{ tipo: 'Permanente' \| 'Temporal' }` |
| **Salida** | UMA-11 | `uma.nacimientos.genealogias` (Kafka) | Event | `{ nacimiento_id, madre_id, padre_id, validada_por_uma11 }` |
| **Salida** | UMA-17 | `uma.nacimientos.certificados` (Kafka) | Event | `{ nacimiento_id, certificado_id, tipo, fecha_emision }` |

### 4.2. Integraciones con Sistemas Externos

| Sistema Externo | Propósito | Protocolo | SLA | Fallback |
|-----------------|-----------|-----------|-----|----------|
| **SENASA** | Validación y notificación de nacimiento | REST API (HTTPS) | < 2000ms, 99.5% | Job de reintento diferido |
| **Stud Books** | Validación de genealogía y pureza de raza | REST API (HTTPS) | < 2000ms, 99% | Fallback a validación manual (ticket) |
| **Laboratorios DNA** | Verificación de parentesco genético | REST API (HTTPS) | Variable (días) | Registro marcado como "pendiente de DNA" |
| **UMA-05 Engine** | Validación de unicidad (anti-duplicados) | gRPC / REST | < 1000ms, 99.9% | Validación local básica + flag de revisión |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-06 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` (UMA-06) | RF-001 a RF-070, RNF-001 a RNF-065 | Fuente primaria de requisitos funcionales y no funcionales. |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores, Casos de Uso | Define los actores (Coordinador, Veterinario) y sus interacciones. |
| `03_Activity_Diagram.md` (UMA-06) | Flujos de actividad | Base para los benchmarks de tiempo y flujos de integración. |
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades, Value Objects | Base para el modelo de datos físico y las APIs. |
| `05_State_Machine_Diagram.md` (UMA-06) | Estados del nacimiento | Define las transiciones de estado (Pendiente → Validado → Certificado). |
| `06_Robustness_Diagram.md` (UMA-06) | Componentes BCE | Base para la arquitectura de capas y servicios. |
| `07_Sequence_Diagram.md` (UMA-06) | Mensajes, Timings | Base para los contratos de API y eventos de dominio. |
| `08_Final_Class_Design.md` (UMA-06) | Clases, Métodos | Implementación concreta de las entidades y servicios. |
| `09_Modern_Artifacts.md` (UMA-06) | C4, Event Storming | Visualización de la arquitectura y flujos de eventos. |
| `10_UC_Specific_Data_Model.md` (UMA-06) | Tablas, Índices, Triggers | Esquema físico de la base de datos y reglas de integridad. |
| `11_UC_Specific_Security_Threats.md` (UMA-06) | Amenazas, Controles | Controles de seguridad aplicados a las integraciones. |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-06) | SLAs, Métricas | Targets de performance para las APIs y eventos. |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-06 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario global de datos | Alineación de nombres de campos y tipos de datos. |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP | Especificaciones para la firma de certificados y protección de datos DNA. |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR | Reglas de retención para `consentimientos_dna` y `audit_entries`. |
| `11_Privacy_Framework.md` | Marco de privacidad global | Aplicación de Privacy by Design en el registro de nacimiento. |
| `Observability_Strategy.md` | Monitoreo, Alertas | Configuración de dashboards y alertas para UMA-06. |
| `Compliance_Framework.md` | Marco regulatorio | Cumplimiento de SENASA, Stud Books, Ley 14.346. |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar / Regulación | Artículo / Sección | Aplicación en UMA-06 |
|-----------------------|--------------------|----------------------|
| **ISO 11784/11785** | Formato de microchip | Validación del formato de 15 dígitos con checksum Luhn en el registro. |
| **UELN Standard (WAHO)** | Formato de UELN | Generación y validación del UELN provisional (PAÍS-AÑO-SECUENCIA). |
| **SENASA Res. 211/2019** | Notificación de nacimientos | Endpoint de notificación y validación de nacimientos equinos en Argentina. |
| **GDPR Art. 9** | Categorías especiales de datos | Protección especial y consentimiento explícito para datos de verificación DNA. |
| **GDPR Art. 25** | Privacy by Design | Cifrado de datos DNA, ZKP, y minimización de datos en el registro. |
| **Ley 14.346 (Argentina)** | Bienestar animal | Registro obligatorio de nacimientos para trazabilidad y bienestar. |
| **W3C DID Core** | Identidad descentralizada | Uso de DIDs para identificar de forma única y descentralizada a los actores y equinos. |
| **RFC 3126 / RFC 3161** | LTV y Timestamps | Validez legal a largo plazo de los certificados de nacimiento emitidos. |

---

## 8. Matriz de Trazabilidad Completa

### 8.1. Trazabilidad de Requisitos (Ejemplo Representativo)

| ID Requisito | Descripción | Artefacto de Diseño | Implementación (Clase/Tabla) | Test Case |
|--------------|-------------|---------------------|------------------------------|-----------|
| **RF-001** | Registrar nacimiento con datos básicos | `07_Sequence_Diagram.md` (Secuencia de registro) | `NacimientoRegistrationCoordinator`, Tabla `nacimientos` | `UMA-06-T-I-01` |
| **RF-010** | Validar genealogía con Stud Book | `07_Sequence_Diagram.md` (Validación paralela) | `StudBookValidator`, Tabla `validaciones_genealogicas` | `UMA-06-T-I-02` |
| **RF-020** | Verificación DNA con consentimiento | `07_Sequence_Diagram.md` (Flujo DNA) | `DNAVerificationService`, `ConsentValidator`, Tabla `verificaciones_dna` | `UMA-06-T-I-03` |
| **RF-030** | Emitir certificado con validez legal | `07_Sequence_Diagram.md` (Emisión certificado) | `CertificateIssuer`, `SealingManager`, Tabla `certificados_nacimiento` | `UMA-06-T-I-04` |
| **RNF-010** | Latencia p95 < 3500ms | `12_UC_Specific_Performance_Benchmarks.md` | Optimización de queries, caching, parallel validation | `UMA-06-T-P-01` |
| **RNF-020** | Cifrado de datos DNA (GDPR Art. 9) | `11_UC_Specific_Security_Threats.md` | `DNADataEncryption` (AES-256-GCM), ZKP | `UMA-06-T-S-01` |
| **RE-001** | Consentimiento explícito para DNA | `10_Privacy_Retention_LegalHold.md` | Tabla `consentimientos_dna` (append-only) | `UMA-06-T-C-01` |

---

## 9. ADRs de Contexto e Integración

### 9.1. ADR-CTX-001: Validación de Duplicados (UMA-05) como Pre-requisito Síncrono

- **Estado**: ✅ Accepted
- **Contexto:** Registrar un nacimiento que es un duplicado genera inconsistencia legal y operativa grave.
- **Decisión:** La llamada a UMA-05 para validar duplicados debe ser **síncrona** y bloqueante antes de permitir la finalización del registro en UMA-06.
- **Consecuencias:**
  - ✅ Garantía de unicidad antes de la persistencia final.
  - ⚠️ Aumenta la latencia total del registro en ~1000ms.
  - ⚠️ Requiere circuit breaker y fallback local si UMA-05 no está disponible.

### 9.2. ADR-CTX-002: Integración con UMA-11 mediante Eventos de Dominio (Asíncrona)

- **Estado**: ✅ Accepted
- **Contexto:** El registro de la genealogía en UMA-11 no debe bloquear la respuesta al usuario en UMA-06.
- **Decisión:** La comunicación con UMA-11 se realiza mediante la publicación de un evento de dominio (`uma.nacimientos.genealogias`) en Kafka, aceptando consistencia eventual.
- **Consecuencias:**
  - ✅ Respuesta rápida al usuario en UMA-06.
  - ✅ Desacoplamiento entre el registro de nacimiento y la gestión de genealogía.
  - ⚠️ Requiere manejo de reintentos y dead-letter queues (DLQ) para eventos fallidos.

### 9.3. ADR-CTX-003: Fallback a Validación Manual para Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Stud Books externos tienen una disponibilidad del ~99% y pueden caer, bloqueando el registro.
- **Decisión:** Implementar un circuit breaker. Si la API falla, el sistema permite el registro marcando la genealogía como "pendiente de validación manual" y genera un ticket para un validador humano.
- **Consecuencias:**
  - ✅ Alta disponibilidad del sistema de registro (no se bloquea).
  - ⚠️ Requiere un proceso operativo manual para resolver los tickets pendientes.
  - ⚠️ El certificado emitido inicialmente será "Temporal" hasta que se complete la validación.

---

## 10. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **CTX-RISK-001** | API de SENASA caída impide notificación | 3 | 4 | 12 | Fallback a job de reintento diferido con exponential backoff. | Integration Lead |
| **CTX-RISK-002** | API de Stud Book caída impide validación | 3 | 4 | 12 | Fallback a validación manual (ticket) + certificado temporal. | Integration Lead |
| **CTX-RISK-003** | Datos de padres (UMA-01/02) inconsistentes o no encontrados | 2 | 5 | 10 | Validación estricta de existencia y estado de los padres antes del registro. | Product Owner |
| **CTX-RISK-004** | UMA-05 (Duplicados) no disponible o lento | 2 | 5 | 10 | Circuit breaker + validación local básica + flag de revisión manual obligatoria. | Architect |
| **CTX-RISK-005** | Laboratorio DNA no devuelve resultados en tiempo razonable | 4 | 3 | 12 | Registro marcado como "pendiente de DNA". Notificación automática al propietario/veterinario. | Integration Lead |
| **CTX-RISK-006** | Inconsistencia eventual entre UMA-06 y UMA-11 (Kafka) | 2 | 4 | 8 | Implementación de DLQ, reintentos automáticos y dashboard de monitoreo de lag. | SRE Lead |
| **CTX-RISK-007** | Violación de GDPR Art. 9 por manejo inadecuado de datos DNA | 1 | 5 | 5 | Cifrado AES-256-GCM, ZKP, consentimiento explícito append-only, acceso restringido por rol. | DPO + Security |
| **CTX-RISK-008** | Agotamiento de secuencias de UELN o código de caso | 1 | 5 | 5 | Monitoreo de uso de secuencias, alertas de umbral, procedimiento de reset manual controlado. | DBA Lead |

---

## 11. Referencias Cruzadas

*(Esta sección consolida las referencias mencionadas en las secciones 5, 6 y 7 para facilitar la navegación).*

- **EPIC 01 Documents:** `01_Requirements` a `12_Performance_Benchmarks`.
- **Global Documents:** `05_Data_Dictionary`, `09_Cryptographic_Standards`, `10_Privacy_Retention`, `11_Privacy_Framework`, `Observability_Strategy`, `Compliance_Framework`.
- **External Standards:** ISO 11784/11785, UELN, SENASA Res. 211/2019, GDPR (Art. 9, 25), Ley 14.346, W3C DID Core, RFC 3126/3161.

---

## 12. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-24 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-06, incluyendo mapa de dependencias, puntos de contacto de integración, matriz de trazabilidad, ADRs de contexto y riesgos de integración. |

---

## 13. Anexos

- **Anexo A:** Diagrama de Contexto del EPIC 01 (PlantUML source).
- **Anexo B:** Contratos de API detallados (OpenAPI/Swagger specs para UMA-06).
- **Anexo C:** Contratos de Eventos de Dominio (CloudEvents schemas para Kafka).
- **Anexo D:** Matriz de Trazabilidad Completa (CSV/Excel export).
- **Anexo E:** Procedimiento de Fallback para Validación Manual de Stud Books.
- **Anexo F:** Procedimiento de Reintento Diferido para Notificaciones a SENASA.
- **Anexo H:** Lista de Contactos de Integración (SENASA, Stud Books, Laboratorios DNA).

---

<div align="center">
<i>馬 — "Caballo" — El contexto y la integración como pilares de la coherencia del ecosistema HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-06. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Legal Counsel y Compliance Officers.</i>
</div>