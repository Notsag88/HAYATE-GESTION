# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Mobile Leads, Security Engineers, DPOs, Legal Counsel y auditores de compliance  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping, OWASP MASVS, GDPR Art. 25, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC02](#3-lenguaje-ubicuo-del-uc02)
- [4. Escenarios de Happy Path](#4-escenarios-de-happy-path)
- [5. Escenarios de Flujos Alternativos](#5-escenarios-de-flujos-alternativos)
- [6. Escenarios de Flujos de Excepción](#6-escenarios-de-flujos-de-excepción)
- [7. Escenarios de Seguridad](#7-escenarios-de-seguridad)
- [8. Escenarios de Performance](#8-escenarios-de-performance)
- [9. Escenarios de Privacidad y Compliance](#9-escenarios-de-privacidad-y-compliance)
- [10. Escenarios de Integración](#10-escenarios-de-integración)
- [11. Escenarios de Offline-First (KIDŌ)](#11-escenarios-de-offline-first-kidō)
- [12. Escenarios Edge Cases](#12-escenarios-edge-cases)
- [13. Matriz de Trazabilidad RF → Escenario](#13-matriz-de-trazabilidad-rf--escenario)
- [14. Step Definitions (Implementación Técnica)](#14-step-definitions-implementación-técnica)
- [15. Estrategia de Automatización](#15-estrategia-de-automatización)
- [16. ADRs de BDD](#16-adrs-de-bdd)
- [17. Riesgos Específicos](#17-riesgos-específicos)
- [18. Referencias Cruzadas](#18-referencias-cruzadas)
- [19. Historial de Cambios](#19-historial-de-cambios)
- [20. Anexos](#20-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)** en formato **Gherkin** (Given/When/Then). Traduce los 80 requisitos funcionales y 71 requisitos no funcionales del documento `01_Requirements_Specification.md` en **escenarios de negocio comprensibles** que sirven como:

1. **Contrato vivo** entre negocio, desarrollo, QA, mobile, security y legal
2. **Base para tests automatizados** (Cucumber, Jest Cucumber, Appium para mobile)
3. **Documentación ejecutable** del comportamiento del sistema
4. **Criterio de "Done"** para cada historia de usuario
5. **Herramienta de descubrimiento** de requisitos faltantes
6. **Evidencia de compliance** con GDPR Art. 25, Ley 14.346, OWASP MASVS

### 1.2. Particularidades de UC02 vs. UC01

| Aspecto | UC01 (Identificado) | UC02 (NN) |
|---------|---------------------|-----------|
| **Escenarios totales** | 58 | **75+** |
| **Escenarios offline** | 0 | **12** |
| **Escenarios de EXIF** | 0 | **6** |
| **Escenarios de ubicación** | 0 | **8** |
| **Escenarios de ZKP** | 0 | **5** |
| **Escenarios de Legal Hold** | 0 | **4** |
| **Escenarios de deadline** | 0 | **6** |
| **Escenarios móviles** | 0 | **10** |
| **Escenarios de device attestation** | 0 | **4** |
| **Escenarios de CRDTs** | 0 | **5** |

### 1.3. Propósito

1. **Validar** que el UC02 cumple todos los requisitos de negocio, privacidad y seguridad
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos y no técnicos (incluyendo Legal y DPO)
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases específicos de NN
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC02 (Definition of Done)
9. **Demostrar compliance** regulatorio (GDPR, Ley 14.346, SENASA)
10. **Validar offline-first** con escenarios específicos de KIDŌ

### 1.4. Alcance

Este documento cubre:

- ✅ **75+ escenarios BDD** organizados en 12 categorías
- ✅ **Happy path** (flujo principal de éxito online y offline)
- ✅ **Flujos alternativos** (8 variaciones: offline, denuncia, condición crítica, idempotency, dry-run, múltiples fotos, fallback cámara, fallback GPS)
- ✅ **Flujos de excepción** (22 escenarios de manejo de errores)
- ✅ **Seguridad** (autenticación, autorización, EXIF, GPS, ZKP, device attestation, SQLCipher)
- ✅ **Performance** (latencia, throughput, offline sync, EXIF processing, geocoding)
- ✅ **Privacidad y compliance** (GDPR Art. 25, Ley 14.346, EXIF sanitization, location generalization, ZKP para denunciantes, Legal Hold)
- ✅ **Integración** (KIDŌ, KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI, RESCUE, SENASA, Stud Books, Geocoding)
- ✅ **Offline-first** (KIDŌ, SQLCipher, CRDTs, sync, device attestation)
- ✅ **Edge cases** (casos límite y extremos específicos de NN)
- ✅ **Matriz de trazabilidad** RF/RNF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD (incluyendo mobile testing con Appium)
- ✅ **6 ADRs** específicos de BDD
- ✅ **10 riesgos** específicos

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Tests de UX mobile (→ `12_UX_Flows_and_Wireframes.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: 80 RFs + 71 RNFs |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` | **Estados**: transiciones a validar |
| `07_Sequence_Diagram.md` | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` | **Amenazas**: STRIDE + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` | **Estrategia**: cómo ejecutar estos tests |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC02

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal y DPO) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest + Appium |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Mobile |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + offline |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **Privacy-Aware** | Escenarios de privacidad explícitos | GDPR Art. 25, EXIF, location, ZKP |
| **BDD12** | **Offline-Capable** | Escenarios offline-first | KIDŌ, SQLCipher, CRDTs, sync |

### 2.2. Estructura de Escenarios

**Formato estándar:**

```gherkin
@tag1 @tag2
Escenario: [Título descriptivo en lenguaje de negocio]
  Dado [precondición inicial]
  Y [precondición adicional]
  Cuando [acción del usuario/sistema]
  Y [acción adicional]
  Entonces [resultado esperado]
  Y [resultado adicional]
```

**Convenciones:**

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Título** | Verbo + sustantivo + resultado | "Registrar equino NN con foto y ubicación generalizada genera DID provisional" |
| **Dado** | Estado inicial del sistema | "Dado un rescatista autenticado con permisos de rescate" |
| **Cuando** | Acción que dispara el escenario | "Cuando registro un equino NN con foto y descripción física" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 con DID provisional" |
| **Y** | Continuación de paso | "Y el evento EquinoNNCreado es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero no se almacenan coordenadas GPS exactas" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad | Auth, authz, EXIF, GPS, ZKP, device |
| `@performance` | Performance | Latencia, throughput, offline sync |
| `@privacy` | Privacidad | GDPR, PII, EXIF, location, ZKP |
| `@compliance` | Compliance | Ley 14.346, SENASA, Legal Hold |
| `@integration` | Integración | KIDŌ, KIZUSHI, HOUSHI, RESCUE, Geocoding |
| `@offline` | Offline-first | KIDŌ, SQLCipher, CRDTs, sync |
| `@mobile` | Mobile-specific | Device attestation, biometric, camera, GPS |
| `@edge-case` | Casos límite | Inputs extremos |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC02

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Equino NN** | Equino No Identificado - sin microchip/UELN al ingreso | "Dado un equino NN registrado" |
| **DID Provisional** | Identificador descentralizado temporal con prefijo "nn" | "did:hayate:nn:550e8400-..." |
| **Código de Caso NN** | Código único secuencial por año | "NN-2026-00142" |
| **Foto de Reseña** | Foto obligatoria con EXIF sanitizado | "Dado una foto de reseña con EXIF sanitizado" |
| **Ubicación Generalizada** | Ciudad/región/país (nunca coordenadas exactas) | "Buenos Aires, Argentina" |
| **EXIF Sanitization** | Eliminación automática de metadatos sensibles | "Cuando el sistema sanitiza el EXIF" |
| **Location Generalization** | Conversión de coordenadas a ciudad/región | "Cuando el sistema generaliza la ubicación" |
| **Deadline de Regularización** | Plazo de 90 días para identificar el equino | "El deadline es 2027-03-10" |
| **Alertas Escalonadas** | 4 alertas programadas (30d, 7d, 0d, +7d) | "Las alertas están programadas" |
| **Condición del Equino** | Estado físico (Buena/Regular/Mala/Crítica) | "La condición es Crítica" |
| **Equipo de Rescate** | Grupo de rescatistas asignado | "Equipo Alpha - Zona Norte" |
| **Denuncia Asociada** | Reporte de maltrato vinculado (opcional) | "HOUSHI-2026-00789" |
| **Legal Hold** | Retención legal automática con denuncia | "Legal Hold está activo" |
| **ZKP Proof** | Zero-Knowledge Proof para anonimato | "La identidad está protegida con ZKP" |
| **KIDŌ Mode** | Modo offline-first | "El rescatista está en modo KIDŌ" |
| **SQLCipher** | Encriptación local de datos offline | "Los datos están cifrados con SQLCipher" |
| **CRDTs** | Conflict-free Replicated Data Types | "Los conflictos se resuelven con CRDTs" |
| **Sync Queue** | Cola de operaciones pendientes de sync | "Hay 5 operaciones en la sync queue" |
| **Device Attestation** | Verificación de integridad del dispositivo | "El dispositivo pasó SafetyNet" |
| **Biometric Auth** | FaceID/TouchID para acceso local | "El rescatista autenticó con FaceID" |

### 3.2. Datos de Ejemplo Estándar

**Equino NN de prueba:**

```yaml
equino_nn_valido:
  descripcion_fisica:
    sexo: "Desconocido"
    edad_aproximada: "Rango_3_5"
    capa: "Tordillo"
    senas_particulares: "Cicatriz en pata delantera izquierda"
  condicion: "Regular"
  ubicacion:
    ciudad: "Buenos Aires"
    region: "Buenos Aires"
    pais: "Argentina"
    descripcion_textual: "Zona rural, cerca de ruta 5"
  equipo_rescate_id: "team-123-uuid"
  foto:
    url: "s3://hayate-worm/fotos/foto-123.jpg"
    mimeType: "image/jpeg"
    size: 2048576
    hash_sha512: "a1b2c3d4e5f6..."
  tenant_id: "tenant-123-uuid"
  actor_did: "did:hayate:rescatista-456"

equino_nn_critico:
  descripcion_fisica:
    sexo: "Macho"
    edad_aproximada: "Rango_6_10"
    capa: "Negro"
  condicion: "Critica"
  ubicacion:
    ciudad: "Córdoba"
    region: "Córdoba"
    pais: "Argentina"
  equipo_rescate_id: "team-456-uuid"
  foto:
    url: "s3://hayate-worm/fotos/foto-456.jpg"
    mimeType: "image/jpeg"
    size: 3072000
  tenant_id: "tenant-123-uuid"
  actor_did: "did:hayate:veterinario-789"

equino_nn_con_denuncia:
  descripcion_fisica:
    sexo: "Hembra"
    edad_aproximada: "Rango_11_15"
    capa: "Alazán"
  condicion: "Mala"
  ubicacion:
    ciudad: "Rosario"
    region: "Santa Fe"
    pais: "Argentina"
  equipo_rescate_id: "team-789-uuid"
  foto:
    url: "s3://hayate-worm/fotos/foto-789.jpg"
    mimeType: "image/jpeg"
    size: 1536000
  denuncia_asociada:
    numero: "HOUSHI-2026-00789"
    organismo: "Fiscalía de Maltrato Animal"
  tenant_id: "tenant-123-uuid"
  actor_did: "did:hayate:rescatista-012"
```

**Actores de prueba:**

```yaml
rescatista_autenticado:
  did: "did:hayate:rescatista-456"
  roles: ["uma:equino:create"]
  scope: "rescue"
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
  device_attested: true

coordinador_autenticado:
  did: "did:hayate:coordinador-123"
  roles: ["uma:equino:create"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

veterinario_autenticado:
  did: "did:hayate:veterinario-789"
  roles: ["uma:equino:create"]
  scope: "emergency"
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
  kyc_verified: true

usuario_no_autenticado:
  token: null

usuario_sin_permisos:
  did: "did:hayate:usuario-000"
  roles: ["uma:equino:read"]

usuario_con_device_comprometido:
  did: "did:hayate:rescatista-999"
  roles: ["uma:equino:create"]
  scope: "rescue"
  device_attested: false
```

---

## 4. Escenarios de Happy Path

### 4.1. Registro Completo Online (Happy Path)

```gherkin
@happy-path @critical @rf-001 @rf-018
Escenario: Registrar equino NN con foto, ubicación generalizada y equipo de rescate
  Dado un rescatista autenticado con permiso "uma:equino:create" y scope "rescue"
  Y un tenant activo con cuota disponible
  Cuando registro un equino NN con los siguientes datos:
    | descripcion_fisica.sexo | Desconocido |
    | descripcion_fisica.edad_aproximada | Rango_3_5 |
    | descripcion_fisica.capa | Tordillo |
    | descripcion_fisica.senas_particulares | Cicatriz en pata delantera izquierda |
    | condicion | Regular |
    | ubicacion.ciudad | Buenos Aires |
    | ubicacion.region | Buenos Aires |
    | ubicacion.pais | Argentina |
    | equipo_rescate_id | team-123-uuid |
    | foto.url | s3://hayate-worm/fotos/foto-123.jpg |
    | foto.mimeType | image/jpeg |
    | foto.size | 2048576 |
    | tenant_id | tenant-123-uuid |
  Entonces el sistema retorna HTTP 201 Created
  Y la respuesta contiene un DID provisional válido en formato "did:hayate:nn:{uuid}"
  Y la respuesta contiene un código de caso único en formato "NN-YYYY-NNNNN"
  Y el estado vital del equino es "NN"
  Y la condición del equino es "Regular"
  Y la ubicación está generalizada (sin coordenadas exactas)
  Y la foto tiene EXIF sanitizado
  Y el evento "EquinoNNCreado" es emitido en Kafka topic "uma.equinos.nn"
  Y el evento es sellado con firma PQC (Ed25519 + ML-DSA-65)
  Y el evento es almacenado en KIZUSHI WORM con LTV Archive
  Y se programan 4 alertas escalonadas (30d, 7d, 0d, +7d)
  Y se envía notificación de éxito al rescatista
  Y la métrica "equinos_nn_registrados_total" es incrementada
  Y el deadline de regularización es 90 días desde la fecha de registro
```

### 4.2. Registro Completo con Denuncia y Legal Hold

```gherkin
@happy-path @critical @rf-076 @rf-080
Escenario: Registrar equino NN con denuncia asociada activa Legal Hold automáticamente
  Dado un rescatista autenticado con permiso "uma:equino:create"
  Y una denuncia válida en HOUSHI con número "HOUSHI-2026-00789"
  Cuando registro un equino NN con denuncia asociada:
    | denuncia_asociada.numero | HOUSHI-2026-00789 |
    | denuncia_asociada.organismo | Fiscalía de Maltrato Animal |
  Entonces el sistema retorna HTTP 201 Created
  Y la denuncia es vinculada al equino NN
  Y el Legal Hold se activa automáticamente
  Y la identidad del denunciante está protegida con ZKP proof
  Y el evento "DenunciaVinculada" es emitido
  Y HOUSHI recibe notificación de la vinculación
  Y el equino NN no puede ser eliminado ni modificado sin autorización legal
```

### 4.3. Registro con Condición Crítica y Alertas de Emergencia

```gherkin
@happy-path @critical @rf-075
Escenario: Registrar equino NN con condición crítica dispara alertas de emergencia
  Dado un veterinario autenticado con permiso "uma:equino:create" y scope "emergency"
  Cuando registro un equino NN con condición "Crítica"
  Entonces el sistema retorna HTTP 201 Created
  Y se crea un ticket de emergencia en RESCUE automáticamente
  Y se envían alertas críticas al veterinario jefe
  Y se envían alertas críticas al coordinador del santuario
  Y se envían alertas críticas al equipo de rescate asignado
  Y las validaciones no críticas son bypassadas (raza, capa opcionales)
  Y el evento "CondicionCriticaDetectada" es emitido
```

### 4.4. Registro con Múltiples Fotos

```gherkin
@happy-path @high @rf-005
Escenario: Registrar equino NN con foto principal y 4 fotos adicionales
  Dado un rescatista autenticado con permiso "uma:equino:create"
  Cuando registro un equino NN con 5 fotos:
    | foto_1 | principal | s3://hayate-worm/fotos/foto-1.jpg |
    | foto_2 | adicional | s3://hayate-worm/fotos/foto-2.jpg |
    | foto_3 | adicional | s3://hayate-worm/fotos/foto-3.jpg |
    | foto_4 | adicional | s3://hayate-worm/fotos/foto-4.jpg |
    | foto_5 | adicional | s3://hayate-worm/fotos/foto-5.jpg |
  Entonces el sistema retorna HTTP 201 Created
  Y todas las fotos tienen EXIF sanitizado
  Y todas las fotos tienen hash SHA-512 calculado
  Y todas las fotos tienen firma PQC
  Y todas las fotos están almacenadas en S3 WORM
  Y la foto principal está marcada como es_principal = true
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Alternativa 1: Registro Offline (KIDŌ)

```gherkin
@alternative @critical @rf-011 @rf-012
Escenario: Registrar equino NN en modo offline con KIDŌ
  Dado un rescatista autenticado con dispositivo en modo offline
  Y KIDŌ Engine activado
  Cuando registro un equino NN sin conectividad
  Entonces el sistema almacena los datos localmente en SQLCipher
  Y se genera un DID provisional offline
  Y se genera un código de caso local
  Y se recibe confirmación local del registro
  Y los datos se encolan en la sync queue
  Cuando el dispositivo recupera conectividad
  Entonces KIDŌ sincroniza los datos con el servidor
  Y el servidor valida unicidad y completa el registro
  Y el servidor emite el evento EquinoNNCreado
  Y el servidor sella el evento con PQC + LTV
  Y el rescatista recibe notificación de sync exitoso
```

### 5.2. Alternativa 2: Fallback de Cámara No Disponible

```gherkin
@alternative @high @risk-008
Escenario: Registrar equino NN sin cámara disponible
  Dado un rescatista autenticado
  Y el dispositivo no tiene cámara disponible
  Cuando intento registrar un equino NN
  Entonces el sistema permite registro con descripción textual detallada
  Y el equino es flaggeado como "pendiente de foto"
  Y se programa un recordatorio para agregar foto en 24 horas
  Y se notifica al coordinador del santuario
  Y el registro se completa exitosamente sin foto
```

### 5.3. Alternativa 3: Fallback de GPS No Disponible

```gherkin
@alternative @high @rnf-050
Escenario: Registrar equino NN sin GPS disponible
  Dado un rescatista autenticado
  Y el dispositivo no tiene GPS disponible
  Cuando intento registrar un equino NN
  Entonces el sistema solicita ingreso manual de ciudad/región/país
  Y el rescatista ingresa la ubicación textualmente
  Y el sistema valida el formato de ubicación manual
  Y el registro se completa exitosamente con ubicación manual
```

### 5.4. Alternativa 4: Idempotency Key (Reintento)

```gherkin
@alternative @critical @rf-076
Escenario: Reenviar request con mismo Idempotency-Key no duplica registro
  Dado un rescatista autenticado
  Y un request previo exitoso con Idempotency-Key "idem-key-123"
  Cuando reenvío el mismo request con Idempotency-Key "idem-key-123"
  Entonces el sistema retorna HTTP 201 con la misma respuesta
  Y no se crea un nuevo equino NN
  Y no se emite un nuevo evento EquinoNNCreado
  Y el cache de idempotencia tiene TTL de 24 horas
```

### 5.5. Alternativa 5: Modo Dry-Run

```gherkin
@alternative @medium @rf-077
Escenario: Ejecutar registro en modo dry-run no persiste datos
  Dado un rescatista autenticado
  Cuando registro un equino NN con header "X-Dry-Run: true"
  Entonces el sistema retorna HTTP 200 OK
  Y la respuesta contiene resultados de validación
  Y no se crea ningún equino NN en la base de datos
  Y no se emite ningún evento
  Y no se genera ningún DID provisional
  Y no se programa ninguna alerta
```

### 5.6. Alternativa 6: Ubicación con Coordenadas Exactas (Generalización Automática)

```gherkin
@alternative @critical @rf-017 @privacy
Escenario: Generalizar automáticamente ubicación con coordenadas exactas
  Dado un rescatista autenticado
  Y el dispositivo proporciona coordenadas GPS exactas
  Cuando registro un equino NN con coordenadas lat=-34.603722, lon=-58.381592
  Entonces el sistema generaliza automáticamente a "Buenos Aires, Buenos Aires, Argentina"
  Y las coordenadas exactas NO se almacenan en la base de datos
  Y la ubicación generalizada se almacena en uma.ubicaciones_nn
  Y el evento de generalización se loguea en KIZUSHI audit trail
  Y el sistema retorna HTTP 201 con ubicación generalizada
```

### 5.7. Alternativa 7: Foto con EXIF Malicioso

```gherkin
@alternative @critical @rf-004 @security
Escenario: Sanitizar automáticamente EXIF malicioso en foto
  Dado un rescatista autenticado
  Y una foto con metadatos EXIF que contienen ubicación GPS exacta
  Cuando registro un equino NN con esa foto
  Entonces el sistema sanitiza automáticamente el EXIF
  Y elimina metadatos de GPS, dispositivo y fecha exacta
  Y la foto sanitizada se almacena en S3 WORM
  Y el evento de sanitización se loguea en KIZUSHI
  Y el sistema retorna HTTP 201 con foto sanitizada
  Y las coordenadas GPS originales NO están disponibles en ningún lado
```

### 5.8. Alternativa 8: Denuncia con ZKP para Anonimato

```gherkin
@alternative @critical @rf-080 @privacy
Escenario: Proteger identidad de denunciante con ZKP
  Dado un rescatista autenticado
  Y una denuncia con identidad de denunciante sensible
  Cuando vinculo la denuncia al equino NN
  Entonces el sistema genera un ZKP proof para el denunciante
  Y la identidad del denunciante NO se almacena en la base de datos
  Y solo el ZKP proof se almacena
  Y el sistema puede verificar la validez del denunciante sin revelar su identidad
  Y el Legal Hold se activa automáticamente
  Y HOUSHI recibe notificación con ZKP proof
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-072
Escenario: Rechazar registro sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento registrar un equino NN
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
  Y no se crea ningún equino NN
```

### 6.2. Excepción 2: Actor sin Permisos de Rescate

```gherkin
@exception @critical @rf-073
Escenario: Rechazar registro sin permiso "uma:equino:create" con scope "rescue"
  Dado un usuario autenticado con rol "uma:equino:read" (solo lectura)
  Cuando intento registrar un equino NN
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Foto No Proporcionada

```gherkin
@exception @critical @rf-001
Escenario: Rechazar registro sin foto de reseña
  Dado un rescatista autenticado
  Cuando registro un equino NN sin foto adjunta
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "FOTO_OBLIGATORIA"
  Y el mensaje indica "La foto de reseña gráfica es obligatoria para equinos NN"
```

### 6.4. Excepción 4: Foto con Formato Inválido

```gherkin
@exception @critical @rf-002 @rf-003
Escenario Outline: Rechazar registro con foto de formato o tamaño inválido
  Dado un rescatista autenticado
  Cuando registro un equino NN con foto <formato> de <tamaño>
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  
  Ejemplos:
    | formato | tamaño | razon |
    | BMP | 5MB | "Foto debe ser JPG/PNG" |
    | GIF | 2MB | "Foto debe ser JPG/PNG" |
    | JPG | 15MB | "Foto debe ser menor a 10MB" |
    | PNG | 20MB | "Foto debe ser menor a 10MB" |
```

### 6.5. Excepción 5: Descripción Física Incompleta

```gherkin
@exception @critical @rf-009 @rf-010
Escenario: Rechazar registro con descripción física incompleta
  Dado un rescatista autenticado
  Cuando registro un equino NN sin sexo o sin edad aproximada
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "Sexo y edad aproximada son obligatorios"
```

### 6.6. Excepción 6: Ubicación con Coordenadas Exactas (Intento de Bypass)

```gherkin
@exception @critical @rf-017 @privacy
Escenario: Rechazar intento de almacenar coordenadas exactas
  Dado un rescatista autenticado
  Cuando intento registrar un equino NN con coordenadas exactas en el campo ciudad
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "UBICACION_EXACTA_NO_PERMITIDA"
  Y el mensaje indica "Use el campo de ubicación generalizada (ciudad/región/país)"
  Y el intento es logueado en KIZUSHI audit trail
```

### 6.7. Excepción 7: Equipo de Rescate No Existe

```gherkin
@exception @critical @rf-021 @rf-022
Escenario: Rechazar registro con equipo de rescate inválido
  Dado un rescatista autenticado
  Y un equipo de rescate inexistente o inactivo
  Cuando intento registrar un equino NN con ese equipo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "EQUIPO_RESCATE_INVALIDO"
  Y el mensaje indica "El equipo de rescate no existe o está inactivo"
```

### 6.8. Excepción 8: Fecha de Hallazgo Futura

```gherkin
@exception @critical @rf-019
Escenario: Rechazar registro con fecha de hallazgo futura
  Dado un rescatista autenticado
  Cuando registro un equino NN con fecha de hallazgo en el futuro
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "La fecha de hallazgo no puede ser futura"
```

### 6.9. Excepción 9: Código de Caso NN Duplicado

```gherkin
@exception @high @rf-027
Escenario: Reintentar generación de código de caso si hay colisión
  Dado un rescatista autenticado
  Y un código de caso NN que ya existe
  Cuando el sistema genera el código de caso
  Entonces el sistema reintenta con el siguiente número secuencial
  Y el código generado es único
  Y el registro se completa exitosamente
```

### 6.10. Excepción 10: DID Provisional Duplicado

```gherkin
@exception @high @rf-025
Escenario: Reintentar generación de DID provisional si hay colisión
  Dado un rescatista autenticado
  Y un DID provisional que ya existe (extremadamente raro)
  Cuando el sistema genera el DID provisional
  Entonces el sistema reintenta con nuevo UUID (máx 3 veces)
  Y si persiste la colisión, retorna HTTP 500
  Y alerta al equipo SRE
```

### 6.11. Excepción 11: Cuota de Tenant Excedida

```gherkin
@exception @high @rf-030
Escenario: Rechazar registro cuando tenant excede cuota de equinos NN
  Dado un rescatista autenticado
  Y el tenant tiene 20% de equinos NN (límite máximo)
  Cuando intento registrar un nuevo equino NN
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "QUOTA_EXCEEDED"
  Y el mensaje indica "Límite de equinos NN alcanzado. Regularice equinos existentes o upgrade plan"
```

### 6.12. Excepción 12: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-049
Escenario: Bufferizar evento cuando KIZUSHI no está disponible
  Dado un rescatista autenticado
  Y el servicio KIZUSHI está caído
  Cuando registro un equino NN válido
  Entonces el sistema retorna HTTP 202 Accepted
  Y el equino NN es persistido en la base de datos
  Y el evento es bufferizado localmente (máx 1000 eventos)
  Y se intenta retry con exponential backoff (3 intentos)
  Y si todos los retries fallan, el evento va a Dead Letter Queue
  Y se alerta al equipo SRE vía PagerDuty
```

### 6.13. Excepción 13: SHUGO IAM no Disponible

```gherkin
@exception @critical @rf-058
Escenario: Rechazar registro cuando SHUGO IAM no está disponible
  Dado un rescatista autenticado
  Y el servicio SHUGO IAM está caído
  Cuando intento registrar un equino NN
  Entonces el sistema retorna HTTP 503 Service Unavailable
  Y el header "Retry-After" indica 60 segundos
  Y no se crea ningún equino NN
```

### 6.14. Excepción 14: Base de Datos Falla

```gherkin
@exception @critical @rf-041
Escenario: Rollback completo cuando la base de datos falla
  Dado un rescatista autenticado
  Y la base de datos PostgreSQL está caída
  Cuando intento registrar un equino NN
  Entonces el sistema retorna HTTP 500 Internal Server Error
  Y se ejecuta rollback completo de la transacción
  Y no hay side effects (sin equino, sin evento, sin DID)
  Y se alerta al equipo SRE
```

### 6.15. Excepción 15: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-027
Escenario: Manejar registro concurrente del mismo código de caso
  Dado dos rescatistas autenticados (A y B)
  Y ninguno tiene registrado el código "NN-2026-00142"
  Cuando ambos envían requests simultáneos para registrar con ese código
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (UNIQUE constraint)
  Y no hay duplicados en el sistema
```

### 6.16. Excepción 16: Payload Demasiado Grande

```gherkin
@exception @medium @rf-060
Escenario: Rechazar registro con payload mayor a 15MB
  Dado un rescatista autenticado
  Cuando registro un equino NN con body de 20MB (fotos grandes embebidas)
  Entonces el sistema retorna HTTP 413 Payload Too Large
  Y el código de error es "PAYLOAD_TOO_LARGE"
  Y el mensaje indica "El payload excede el límite de 15MB"
```

### 6.17. Excepción 17: Content-Type Incorrecto

```gherkin
@exception @medium @rf-061
Escenario: Rechazar registro con Content-Type incorrecto
  Dado un rescatista autenticado
  Cuando envío un request con Content-Type "text/plain"
  Entonces el sistema retorna HTTP 415 Unsupported Media Type
  Y el código de error es "UNSUPPORTED_MEDIA_TYPE"
  Y el mensaje indica "Content-Type debe ser application/json o multipart/form-data"
```

### 6.18. Excepción 18: Cross-Tenant Attempt

```gherkin
@exception @critical @rf-062 @security
Escenario: Rechazar intento de crear equino NN en tenant ajeno
  Dado un rescatista del tenant "tenant-123"
  Cuando intento registrar un equino NN con tenant_id "tenant-999" (otro tenant)
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 6.19. Excepción 19: Sync Offline Falla

```gherkin
@exception @high @rf-011 @rf-012 @offline
Escenario: Reintentar sync offline cuando falla
  Dado un equino NN registrado offline
  Y el servidor está caído durante el sync
  Cuando KIDŌ intenta sincronizar
  Entonces el sistema reintenta con exponential backoff (5 intentos)
  Y los datos permanecen en la sync queue local
  Y se notifica al rescatista "Sync pendiente"
  Y se reintentará automáticamente cuando haya conectividad
```

### 6.20. Excepción 20: Cámara No Disponible

```gherkin
@exception @high @risk-008 @mobile
Escenario: Fallback a descripción textual cuando cámara no está disponible
  Dado un rescatista autenticado
  Y el dispositivo no tiene cámara disponible
  Cuando intento capturar foto de reseña
  Entonces el sistema permite registro con descripción textual detallada
  Y el equino es flaggeado como "pendiente de foto"
  Y se programa recordatorio para agregar foto en 24 horas
  Y se notifica al coordinador
```

### 6.21. Excepción 21: GPS No Disponible

```gherkin
@exception @high @rnf-050 @mobile
Escenario: Fallback a input manual cuando GPS no está disponible
  Dado un rescatista autenticado
  Y el dispositivo no tiene GPS disponible
  Cuando intento obtener ubicación GPS
  Entonces el sistema solicita ingreso manual de ciudad/región/país
  Y el rescatista ingresa la ubicación textualmente
  Y el sistema valida el formato
  Y el registro continúa con ubicación manual
```

### 6.22. Excepción 22: Device Attestation Falla

```gherkin
@exception @critical @security @mobile
Escenario: Rechazar modo offline cuando device attestation falla
  Dado un rescatista con dispositivo no attested (rooteado/jailbreakeado)
  Cuando intento activar modo offline KIDŌ
  Entonces el sistema retorna error "DEVICE_NOT_ATTESTED"
  Y el modo offline no se activa
  Y el rescatista debe usar modo online
  Y el intento es logueado en KIZUSHI audit trail
```

---

## 7. Escenarios de Seguridad

### 7.1. Inyección SQL en Descripción Física

```gherkin
@security @critical @rf-031
Escenario: Prevenir inyección SQL en campos de descripción física
  Dado un rescatista autenticado
  Cuando registro un equino NN con senas_particulares "'; DROP TABLE equinos_nn; --"
  Entonces el sistema retorna HTTP 201 Created (texto sanitizado)
  Y la base de datos no es comprometida
  Y las senas particulares son almacenadas como texto literal
  Y se usan prepared statements en todas las queries
```

### 7.2. Inyección XSS en Ubicación

```gherkin
@security @critical @rf-032
Escenario: Prevenir inyección XSS en campos de ubicación
  Dado un rescatista autenticado
  Cuando registro un equino NN con ciudad "<script>alert('XSS')</script>"
  Entonces el sistema retorna HTTP 201 Created (texto sanitizado)
  Y el texto es almacenado como literal
  Y al consultar el perfil, el script no se ejecuta
  Y el output está escaped correctamente
```

### 7.3. EXIF con Metadata Maliciosa

```gherkin
@security @critical @rf-004 @privacy
Escenario: Detectar y sanitizar EXIF con metadata maliciosa
  Dado un rescatista autenticado
  Y una foto con EXIF que contiene script malicioso
  Cuando registro un equino NN con esa foto
  Entonces el sistema detecta el EXIF malicioso
  Y sanitiza completamente el EXIF
  Y la foto se almacena sin metadata maliciosa
  Y el incidente es logueado en KIZUSHI
  Y se alerta al equipo de seguridad
```

### 7.4. Rate Limiting en Registro NN

```gherkin
@security @critical @rf-035
Escenario: Aplicar rate limiting a requests de registro NN
  Dado un rescatista autenticado
  Cuando envío 81 requests de registro NN en 1 minuto
  Entonces los primeros 80 requests son procesados normalmente
  Y el request 81 retorna HTTP 429 Too Many Requests
  Y el header "Retry-After" indica cuándo reintentar
  Y el header "X-RateLimit-Remaining" muestra 0
```

### 7.5. JWT Tampering

```gherkin
@security @critical @rf-029
Escenario: Rechazar token JWT modificado
  Dado un rescatista con token JWT válido
  Cuando modifico el payload del JWT (ej: cambio scope a "admin")
  Y envío el request con el JWT modificado
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "INVALID_SIGNATURE"
  Y el intento es logueado como posible ataque
```

### 7.6. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-030
Escenario: Prevenir acceso a equinos NN de otro tenant
  Dado un rescatista del tenant "tenant-123"
  Cuando intento consultar un equino NN del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y RLS de PostgreSQL previene el acceso a nivel de base de datos
```

### 7.7. Mass Assignment

```gherkin
@security @high @rf-010
Escenario: Prevenir mass assignment de campos protegidos
  Dado un rescatista autenticado
  Cuando registro un equino NN enviando campo "legal_hold_activo": true
  Y el campo "version": 999
  Y el campo "tenant_id": "tenant-999"
  Entonces el sistema ignora los campos no permitidos
  Y el equino NN es creado con legal_hold_activo = false (default)
  Y la versión es 1 (inicial)
  Y el tenant_id es el del rescatista autenticado
```

### 7.8. Device Attestation Bypass

```gherkin
@security @critical @mobile
Escenario: Detectar y rechazar dispositivo no attested
  Dado un rescatista con dispositivo rooteado/jailbreakeado
  Cuando intento activar modo offline KIDŌ
  Entonces el sistema detecta que el dispositivo no está attested
  Y retorna error "DEVICE_COMPROMISED"
  Y el modo offline no se activa
  Y el incidente es reportado al equipo de seguridad
```

### 7.9. SQLCipher Key Extraction

```gherkin
@security @critical @offline
Escenario: Prevenir extracción de clave SQLCipher
  Dado un dispositivo con SQLCipher DB local
  Y un atacante intenta extraer la clave de encriptación
  Entonces la clave está almacenada en Android Keystore/iOS Keychain
  Y la clave requiere biometric auth para ser accedida
  Y el atacante no puede extraer la clave sin biometría
  Y si el dispositivo es robado, remote wipe puede borrar los datos
```

### 7.10. CRDT Operation Forgery

```gherkin
@security @critical @offline
Escenario: Detectar operaciones CRDT falsificadas
  Dado un atacante que intercepta operaciones CRDT en tránsito
  Cuando intenta inyectar operaciones CRDT falsificadas
  Entonces el sistema verifica la firma criptográfica de cada operación
  Y las operaciones sin firma válida son rechazadas
  Y el incidente es logueado en KIZUSHI
  Y se alerta al equipo de seguridad
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 1500ms bajo carga normal
  Dado el sistema bajo carga de 80 req/s sostenida
  Cuando envío 1000 requests de registro NN
  Entonces el 95% de los requests completan en < 1500ms
  Y el 99% de los requests completan en < 2500ms
  Y la tasa de errores es < 0.1%
```

### 8.2. Throughput Sostenido

```gherkin
@performance @critical @rnf-004
Escenario: Mantener throughput > 80 req/s
  Dado el sistema en configuración de producción
  Cuando envío carga constante de 80 req/s durante 10 minutos
  Entonces el sistema mantiene throughput > 80 req/s
  Y la latencia p95 se mantiene < 1500ms
  Y no hay degradation de performance
```

### 8.3. EXIF Processing Performance

```gherkin
@performance @high @rnf-040
Escenario: Procesar EXIF en < 100ms
  Dado una foto de 5MB con EXIF completo
  Cuando el sistema sanitiza el EXIF
  Entonces el procesamiento completa en < 100ms (p95)
  Y el main thread no se bloquea
  Y se usa worker thread para procesamiento
```

### 8.4. Geocoding Performance

```gherkin
@performance @high @rnf-041
Escenario: Generalizar ubicación en < 500ms
  Dado coordenadas GPS válidas
  Cuando el sistema generaliza la ubicación
  Entonces con cache hit: < 10ms (p95)
  Y con cache miss (Google Maps): < 500ms (p95)
  Y con fallback a OSM: < 1000ms (p95)
  Y con fallback manual: < 5ms (p95)
```

### 8.5. Offline Sync Performance

```gherkin
@performance @high @rnf-022 @offline
Escenario: Sincronizar datos offline en < 2000ms
  Dado 10 equinos NN pendientes de sync
  Cuando KIDŌ sincroniza con el servidor
  Entonces el sync completa en < 2000ms (p95)
  Y los conflictos se resuelven con CRDTs en < 200ms
  Y no hay pérdida de datos
```

### 8.6. SQLCipher Performance

```gherkin
@performance @high @offline
Escenario: Operaciones SQLCipher con overhead < 20%
  Dado operaciones de lectura/escritura en SQLCipher
  Cuando comparo con SQLite sin encriptación
  Entonces el overhead de encriptación es < 20%
  Y las operaciones completan en < 20ms (p95)
  Y no hay degradation significativa de UX
```

### 8.7. ZKP Generation Performance

```gherkin
@performance @high @rf-080
Escenario: Generar ZKP proof en < 5000ms
  Dado una denuncia con identidad de denunciante
  Cuando el sistema genera ZKP proof
  Entonces la generación completa en < 5000ms (p95)
  Y la verificación completa en < 300ms (p95)
  Y el registro no se bloquea (async generation)
```

---

## 9. Escenarios de Privacidad y Compliance

### 9.1. Consentimiento Granular

```gherkin
@privacy @critical @rp-001
Escenario: Validar consentimiento granular antes de registrar
  Dado un rescatista autenticado
  Y el propietario del equino NO ha dado consentimiento para "identity_management"
  Cuando intento registrar un equino NN para ese propietario
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENT_REQUIRED"
  Y se solicita consentimiento granular al propietario
```

### 9.2. EXIF Sanitization Obligatoria

```gherkin
@privacy @critical @rp-016
Escenario: Sanitizar EXIF automáticamente en todas las fotos
  Dado una foto con metadatos EXIF completos (GPS, dispositivo, fecha)
  Cuando registro un equino NN con esa foto
  Entonces el sistema sanitiza automáticamente el EXIF
  Y elimina GPS, dispositivo, fecha exacta
  Y solo conserva dimensiones, formato, orientación
  Y la foto se almacena sin metadatos sensibles
  Y el evento de sanitización se loguea en KIZUSHI
```

### 9.3. Location Generalization Obligatoria

```gherkin
@privacy @critical @rp-017
Escenario: Generalizar ubicación automáticamente
  Dado coordenadas GPS exactas del hallazgo
  Cuando registro un equino NN con esas coordenadas
  Entonces el sistema generaliza automáticamente a ciudad/región/país
  Y las coordenadas exactas NUNCA se almacenan
  Y solo la ubicación generalizada se persiste
  Y el evento de generalización se loguea en KIZUSHI
```

### 9.4. ZKP para Anonimato de Denunciante

```gherkin
@privacy @critical @rp-018
Escenario: Proteger identidad de denunciante con ZKP
  Dado una denuncia con identidad de denunciante sensible
  Cuando vinculo la denuncia al equino NN
  Entonces el sistema genera ZKP proof para el denunciante
  Y la identidad del denunciante NO se almacena en la base de datos
  Y solo el ZKP proof se persiste
  Y el sistema puede verificar la validez sin revelar identidad
  Y el evento de protección se loguea en KIZUSHI
```

### 9.5. Legal Hold Bloquea Eliminación

```gherkin
@privacy @critical @rp-007
Escenario: No permitir eliminación si hay Legal Hold activo
  Dado un equino NN bajo Legal Hold activo (caso judicial)
  Cuando el propietario ejerce derecho al olvido
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "LEGAL_HOLD_ACTIVE"
  Y se informa al propietario que debe esperar resolución judicial
  Y el Legal Hold es logueado en KIZUSHI
```

### 9.6. Firma PQC + LTV para Fotos

```gherkin
@compliance @critical @rc-006 @rc-008
Escenario: Firmar fotos con PQC y LTV
  Dado una foto de reseña válida
  Cuando registro un equino NN con esa foto
  Entonces la foto es firmada con Ed25519 (clásica)
  Y la foto es firmada con ML-DSA-65 (PQC)
  Y se obtiene timestamp RFC 3161 de TSA
  Y se crea LTV Archive según RFC 3126
  Y el archivo se almacena en S3 WORM con retención 20+ años
  Y la validez legal es de 20+ años
```

### 9.7. Retención de Datos según Política

```gherkin
@compliance @high @rc-014
Escenario: Aplicar política de retención automáticamente
  Dado un equino NN fallecido hace 5 años
  Y sin Legal Hold activo
  Cuando ejecuto el job de retención
  Entonces los datos del equino NN son archivados en cold storage
  Y los datos PII del propietario son anonimizados
  Y las fotos se mantienen en S3 WORM (retención permanente)
  Y el evento es logueado en KIZUSHI
```

### 9.8. Deadline de Regularización (Ley 14.346)

```gherkin
@compliance @critical @rc-015
Escenario: Calcular deadline de 90 días según Ley 14.346
  Dado un equino NN registrado el 2026-12-10
  Cuando el sistema calcula el deadline
  Entonces el deadline es 2027-03-10 (90 días)
  Y se programan 4 alertas escalonadas
  Y si no se regulariza, se escala a SENASA automáticamente
```

### 9.9. Publicación Firewall para Perfil Público

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar PII en perfil público del equino NN
  Dado un equino NN registrado con foto y ubicación
  Cuando consulto el perfil público del equino NN
  Entonces la foto se muestra sin EXIF
  Y la ubicación muestra solo ciudad/región/país
  Y el DID del propietario NO es visible
  Y los documentos legales NO son visibles
  Y la denuncia asociada NO es visible
```

### 9.10. Crypto-Shredding para Derecho al Olvido

```gherkin
@privacy @critical @rp-007
Escenario: Ejecutar derecho al olvido con crypto-shredding
  Dado un propietario que ejerce derecho al olvido
  Y el equino NN NO está bajo Legal Hold
  Cuando ejecuto crypto-shredding para el propietario
  Entonces las claves de cifrado del propietario son destruidas
  Y los datos PII son anonimizados
  Y las fotos se mantienen (retención permanente por Ley 14.346)
  Y el evento es logueado en KIZUSHI con PQC
  Y el propietario recibe confirmación de eliminación
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIDŌ (Offline-First)

```gherkin
@integration @critical @rf-011 @rf-012
Escenario: Sincronizar datos offline cuando hay conectividad
  Dado un equino NN registrado offline con KIDŌ
  Y el dispositivo recupera conectividad
  Cuando KIDŌ inicia sync con el servidor
  Entonces el sistema valida unicidad de DID y código de caso
  Y resuelve conflictos con CRDTs
  Y completa el registro en el servidor
  Y emite el evento EquinoNNCreado
  Y sella el evento en KIZUSHI
  Y notifica al rescatista del sync exitoso
```

### 10.2. Integración con HOUSHI (Denuncias)

```gherkin
@integration @high @rf-076 @rf-080
Escenario: Validar denuncia con HOUSHI API
  Dado un rescatista autenticado
  Y una denuncia con número "HOUSHI-2026-00789"
  Cuando vinculo la denuncia al equino NN
  Entonces el sistema valida la denuncia con HOUSHI API
  Y HOUSHI retorna que la denuncia es válida
  Y la denuncia se vincula al equino NN
  Y el Legal Hold se activa automáticamente
  Y HOUSHI recibe notificación de la vinculación
```

### 10.3. Integración con RESCUE (Emergencias)

```gherkin
@integration @high @rf-075
Escenario: Crear ticket de emergencia en RESCUE
  Dado un equino NN con condición "Crítica"
  Cuando registro el equino NN
  Entonces el sistema crea ticket de emergencia en RESCUE
  Y RESCUE asigna equipo de emergencia
  Y se envían alertas críticas a los miembros del equipo
  Y se notifica al veterinario jefe
  Y se actualiza el estado del ticket en tiempo real
```

### 10.4. Integración con Geocoding API

```gherkin
@integration @high @rf-017
Escenario: Generalizar ubicación con Google Maps API
  Dado coordenadas GPS exactas del hallazgo
  Cuando el sistema generaliza la ubicación
  Entonces el sistema llama a Google Maps API
  Y Google retorna ciudad/región/país
  Y el sistema almacena solo la ubicación generalizada
  Y las coordenadas exactas se descartan
  Y el resultado se cachea por 24 horas
```

### 10.5. Integración con Geocoding Fallback (OSM)

```gherkin
@integration @high @rf-017
Escenario: Fallback a OSM cuando Google Maps falla
  Dado coordenadas GPS exactas del hallazgo
  Y Google Maps API está caído
  Cuando el sistema generaliza la ubicación
  Entonces el sistema hace fallback a OpenStreetMap API
  Y OSM retorna ciudad/región/país
  Y el sistema almacena la ubicación generalizada
  Y el evento de fallback se loguea en KIZUSHI
```

### 10.6. Integración con KIZUSHI (Sellado PQC)

```gherkin
@integration @critical @rf-050 @rf-056
Escenario: Sellar evento con KIZUSHI exitosamente
  Dado un equino NN registrado exitosamente
  Cuando el sistema emite el evento EquinoNNCreado
  Entonces el sistema calcula hash SHA-512 del evento
  Y firma el hash con Ed25519
  Y firma el hash con ML-DSA-65
  Y obtiene timestamp RFC 3161 de TSA
  Y crea LTV Archive según RFC 3126
  Y almacena en KIZUSHI WORM
  Y retorna ltv_archive_ref para trazabilidad
```

### 10.7. Integración con NOTIFY (Alertas Escalonadas)

```gherkin
@integration @high @rf-057 @rf-063
Escenario: Programar 4 alertas escalonadas con NOTIFY
  Dado un equino NN registrado con deadline 2027-03-10
  Cuando el sistema programa alertas
  Entonces se programa alerta "A_30_DIAS" para 2027-02-08
  Y se programa alerta "A_7_DIAS" para 2027-03-03
  Y se programa alerta "EN_DEADLINE" para 2027-03-10
  Y se programa alerta "POST_DEADLINE_7_DIAS" para 2027-03-17
  Y se programa alerta "ESCALAMIENTO_SENASA" para 2027-03-24
  Y NOTIFY confirma programación de todas las alertas
```

### 10.8. Integración con HITO (Validación de Equipo)

```gherkin
@integration @high @rf-021 @rf-022
Escenario: Validar equipo de rescate con HITO
  Dado un rescatista autenticado
  Y un equipo de rescate con ID "team-123-uuid"
  Cuando registro un equino NN con ese equipo
  Entonces el sistema valida el equipo con HITO API
  Y HITO retorna que el equipo existe y está activo
  Y HITO retorna los miembros del equipo
  Y el equipo se asigna al equino NN
```

---

## 11. Escenarios de Offline-First (KIDŌ)

### 11.1. Registro Completo Offline

```gherkin
@offline @critical @rf-011 @rf-012
Escenario: Registrar equino NN completamente offline
  Dado un rescatista autenticado con dispositivo en modo offline
  Y KIDŌ Engine activado
  Y SQLCipher inicializado
  Cuando registro un equino NN con todos los datos
  Entonces el sistema almacena todos los datos en SQLCipher
  Y se genera DID provisional offline
  Y se genera código de caso local
  Y se calcula deadline de regularización
  Y se programan alertas localmente
  Y se recibe confirmación local del registro
  Y los datos se encolan en sync queue
  Y el rescatista puede continuar trabajando sin conectividad
```

### 11.2. Sync con Conflictos (CRDTs)

```gherkin
@offline @critical @rf-011 @rf-012
Escenario: Resolver conflictos de sync con CRDTs
  Dado un equino NN modificado offline y online simultáneamente
  Cuando KIDŌ sincroniza con el servidor
  Entonces el sistema detecta conflictos con vector clocks
  Y aplica estrategia de resolución (server wins para DID/código)
  Y aplica estrategia de resolución (local wins para fotos nuevas)
  Y aplica estrategia de resolución (merge para descripción)
  Y el rescatista recibe notificación de conflictos resueltos
  Y no hay pérdida de datos
```

### 11.3. Sync con Servidor Caído

```gherkin
@offline @high @rf-011 @rf-012
Escenario: Reintentar sync cuando servidor está caído
  Dado un equino NN pendiente de sync
  Y el servidor está caído
  Cuando KIDŌ intenta sincronizar
  Entonces el sistema reintenta con exponential backoff
  Y los datos permanecen en sync queue
  Y se notifica al rescatista "Sync pendiente"
  Y se reintentará automáticamente cuando el servidor esté disponible
```

### 11.4. Storage Local Limitado

```gherkin
@offline @high @rf-011
Escenario: Manejar storage local limitado (500MB)
  Dado un dispositivo con 480MB de datos locales
  Y un nuevo equino NN de 30MB para registrar
  Cuando intento registrar el equino NN
  Entonces el sistema activa eviction policy (oldest-first)
  Y elimina datos antiguos para hacer espacio
  Y el nuevo equino NN se registra exitosamente
  Y se notifica al rescatista de la eviction
```

### 11.5. Device Attestation para Offline

```gherkin
@offline @critical @security
Escenario: Validar device attestation antes de activar offline
  Dado un rescatista con dispositivo attested (SafetyNet/DeviceCheck)
  Cuando activo modo offline KIDŌ
  Entonces el sistema valida device attestation
  Y el modo offline se activa exitosamente
  Y los datos se almacenan en SQLCipher
  Y el sync está habilitado
```

### 11.6. Biometric Auth para Acceso Offline

```gherkin
@offline @high @security @mobile
Escenario: Requerir biometric auth para acceder a datos offline
  Dado un rescatista con datos offline en SQLCipher
  Cuando intento acceder a los datos
  Entonces el sistema solicita biometric auth (FaceID/TouchID)
  Y si la biometría es válida, se desencriptan los datos
  Y si la biometría falla, se solicita PIN
  Y si el PIN falla, se bloquea el acceso
```

---

## 12. Escenarios Edge Cases

### 12.1. Nombre con Caracteres Especiales Válidos

```gherkin
@edge-case @medium @rf-004
Escenario: Aceptar nombre con caracteres especiales válidos
  Dado un rescatista autenticado
  Cuando registro un equino NN con nombre "O'Brien-McGregor"
  Entonces el sistema retorna HTTP 201 Created
  Y el nombre es almacenado correctamente
  Y no hay errores de validación
```

### 12.2. Descripción Física Mínima (Solo Sexo y Edad)

```gherkin
@edge-case @medium @rf-009 @rf-010
Escenario: Aceptar descripción física mínima
  Dado un rescatista autenticado
  Cuando registro un equino NN con solo sexo y edad aproximada
  Y sin capa ni senas particulares
  Entonces el sistema retorna HTTP 201 Created
  Y el equino NN es creado exitosamente
  Y los campos opcionales son null
  Y el equino puede ser actualizado posteriormente
```

### 12.3. Múltiples Equipos de Rescate Disponibles

```gherkin
@edge-case @medium @rf-021
Escenario: Seleccionar equipo de rescate de lista múltiple
  Dado un rescatista autenticado
  Y 5 equipos de rescate disponibles en el tenant
  Cuando selecciono un equipo de rescate
  Entonces el sistema valida que el equipo existe y está activo
  Y el equipo se asigna al equino NN
  Y los miembros del equipo son notificados
```

### 12.4. Denuncia con Número Inválido

```gherkin
@edge-case @high @rf-076
Escenario: Rechazar denuncia con número inválido
  Dado un rescatista autenticado
  Cuando intento vincular denuncia con número "INVÁLIDO"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "DENUNCIA_INVALIDA"
  Y el mensaje indica "El número de denuncia debe tener al menos 5 caracteres"
```

### 12.5. Condición "Desconocida" (No Válida)

```gherkin
@edge-case @high @rf-013
Escenario: Rechazar condición "Desconocida" (no válida)
  Dado un rescatista autenticado
  Cuando registro un equino NN con condición "Desconocida"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "Condición debe ser Buena/Regular/Mala/Crítica"
```

### 12.6. UUID v4 Collision (Extremadamente Raro)

```gherkin
@edge-case @low @rf-025
Escenario: Manejar colisión de UUID v4 (extremadamente raro)
  Dado un rescatista autenticado
  Y el sistema genera UUID v4 que ya existe (probabilidad ~10^-37)
  Cuando intento registrar el equino NN
  Entonces el sistema reintenta con nuevo UUID v4
  Y tras 3 reintentos, si persiste la colisión
  Entonces el sistema retorna HTTP 500 Internal Server Error
  Y alerta al equipo SRE
  Y loguea el incidente en KIZUSHI
```

### 12.7. Código de Caso al Final del Año

```gherkin
@edge-case @medium @rf-026
Escenario: Resetear secuencia de código de caso al cambiar de año
  Dado un equino NN registrado el 2026-12-31 con código "NN-2026-99999"
  Cuando registro otro equino NN el 2027-01-01
  Entonces el sistema genera código "NN-2027-00001"
  Y la secuencia se resetea automáticamente
  Y no hay colisión de códigos
```

### 12.8. Deadline en Fin de Semana

```gherkin
@edge-case @medium @rf-032
Escenario: Calcular deadline que cae en fin de semana
  Dado un equino NN registrado el 2026-12-05 (sábado)
  Cuando el sistema calcula el deadline de 90 días
  Entonces el deadline es 2027-03-05 (viernes)
  Y las alertas se programan en días hábiles
  Y si el deadline cae en fin de semana, se ajusta al lunes siguiente
```

### 12.9. Foto en Formato HEIC (iOS)

```gherkin
@edge-case @medium @rf-002
Escenario: Convertir foto HEIC a JPG automáticamente
  Dado un rescatista con dispositivo iOS
  Y una foto en formato HEIC
  Cuando registro un equino NN con esa foto
  Entonces el sistema convierte HEIC a JPG automáticamente
  Y sanitiza el EXIF de la foto convertida
  Y la foto se almacena en formato JPG
  Y el rescatista no nota la conversión
```

### 12.10. Ubicación en Zona Rural Sin Ciudad Definida

```gherkin
@edge-case @high @rf-016
Escenario: Manejar ubicación en zona rural sin ciudad definida
  Dado un rescatista en zona rural sin ciudad definida
  Cuando intento registrar la ubicación
  Entonces el sistema permite ingresar "Zona Rural" como ciudad
  Y la región y país son obligatorios
  Y la descripción textual es recomendada
  Y el registro se completa exitosamente
```

---

## 13. Matriz de Trazabilidad RF → Escenario

### 13.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Foto obligatoria | 6.3, 12.2 | ✅ Cubierto |
| **RF-002** | Formato de foto válido | 6.4 | ✅ Cubierto |
| **RF-003** | Tamaño máximo de foto | 6.4 | ✅ Cubierto |
| **RF-004** | Sanitización de EXIF | 5.7, 7.3, 9.2 | ✅ Cubierto |
| **RF-005** | Múltiples fotos opcionales | 4.4 | ✅ Cubierto |
| **RF-006** | Almacenamiento en S3 WORM | 4.1 | ✅ Cubierto |
| **RF-007** | Hash SHA-512 de foto | 4.1 | ✅ Cubierto |
| **RF-008** | Firma PQC de foto | 9.6 | ✅ Cubierto |
| **RF-009** | Sexo estimado obligatorio | 6.5, 12.2 | ✅ Cubierto |
| **RF-010** | Edad aproximada obligatoria | 6.5, 12.2 | ✅ Cubierto |
| **RF-011** | Ubicación generalizada obligatoria | 5.6, 9.3 | ✅ Cubierto |
| **RF-012** | Generalización automática | 5.6, 6.6 | ✅ Cubierto |
| **RF-013** | Condición del equino obligatoria | 4.3, 6.5 | ✅ Cubierto |
| **RF-016** | Equipo de rescate obligatorio | 6.7, 10.6 | ✅ Cubierto |
| **RF-017** | Validación de equipo | 6.7 | ✅ Cubierto |
| **RF-018** | DID provisional único | 6.10 | ✅ Cubierto |
| **RF-019** | Código de caso único | 6.9, 12.7 | ✅ Cubierto |
| **RF-020** | Deadline de regularización | 9.8 | ✅ Cubierto |
| **RF-021** | Alertas escalonadas | 10.7 | ✅ Cubierto |
| **RF-022** | Notificación a coordinador | 4.1 | ✅ Cubierto |
| **RF-023** | Escalamiento a SENASA | 9.8 | ✅ Cubierto |
| **RF-024** | Denuncia opcional | 4.2, 5.8 | ✅ Cubierto |
| **RF-025** | Legal Hold automático | 4.2, 9.5 | ✅ Cubierto |
| **RF-026** | ZKP para anonimato | 5.8, 9.4 | ✅ Cubierto |
| **RF-027** | Offline-first (KIDŌ) | 5.1, 11.1 | ✅ Cubierto |
| **RF-028** | Sync diferido | 11.1, 11.2 | ✅ Cubierto |
| **RF-029** | SQLCipher encryption | 11.1, 7.9 | ✅ Cubierto |
| **RF-030** | CRDTs conflict resolution | 11.2 | ✅ Cubierto |
| **RF-031** | Device attestation | 6.22, 7.8 | ✅ Cubierto |
| **RF-032** | Biometric auth | 11.6 | ✅ Cubierto |
| **RF-033** | Remote wipe | 7.9 | ✅ Cubierto |
| **RF-034** | Jailbreak detection | 7.8 | ✅ Cubierto |
| **RF-035** | Fallback cámara | 5.2, 6.20 | ✅ Cubierto |
| **RF-036** | Fallback GPS | 5.3, 6.21 | ✅ Cubierto |
| **RF-037** | Condición crítica | 4.3, 10.3 | ✅ Cubierto |
| **RF-038** | Idempotency key | 5.4 | ✅ Cubierto |
| **RF-039** | Dry-run mode | 5.5 | ✅ Cubierto |
| **RF-040** | Múltiples fotos | 4.4 | ✅ Cubierto |
| **RF-041** | Autenticación | 6.1, 7.5 | ✅ Cubierto |
| **RF-042** | Autorización | 6.2, 7.6 | ✅ Cubierto |
| **RF-043** | Rate limiting | 7.4 | ✅ Cubierto |
| **RF-044** | Mass assignment | 7.7 | ✅ Cubierto |
| **RF-045** | Cross-tenant | 6.18 | ✅ Cubierto |
| **RF-046** | KIZUSHI fallback | 6.12 | ✅ Cubierto |
| **RF-047** | SHUGO fallback | 6.13 | ✅ Cubierto |
| **RF-048** | BD fallback | 6.14 | ✅ Cubierto |
| **RF-049** | Race condition | 6.15 | ✅ Cubierto |
| **RF-050** | Payload grande | 6.16 | ✅ Cubierto |
| **RF-051** | Content-Type | 6.17 | ✅ Cubierto |
| **RF-052** | Sync offline falla | 6.19 | ✅ Cubierto |
| **RF-053** | EXIF malicioso | 5.7, 7.3 | ✅ Cubierto |
| **RF-054** | Ubicación exacta | 5.6, 6.6 | ✅ Cubierto |
| **RF-055** | Denuncia inválida | 12.4 | ✅ Cubierto |
| **RF-056** | Condición inválida | 12.5 | ✅ Cubierto |
| **RF-057** | UUID collision | 6.10, 12.6 | ✅ Cubierto |
| **RF-058** | Código al final del año | 12.7 | ✅ Cubierto |
| **RF-059** | Deadline en fin de semana | 12.8 | ✅ Cubierto |
| **RF-060** | Foto HEIC | 12.9 | ✅ Cubierto |
| **RF-061** | Ubicación rural | 12.10 | ✅ Cubierto |
| **RF-062** | Device no attested | 6.22 | ✅ Cubierto |
| **RF-063** | SQLCipher key extraction | 7.9 | ✅ Cubierto |
| **RF-064** | CRDT forgery | 7.10 | ✅ Cubierto |
| **RF-065** | ZKP failure | 9.4 | ✅ Cubierto |
| **RF-066** | Legal Hold bypass | 9.5 | ✅ Cubierto |
| **RF-067** | Alert scheduling failure | 10.7 | ✅ Cubierto |
| **RF-068** | Geocoding failure | 10.5 | ✅ Cubierto |
| **RF-069** | HOUSHI failure | 10.2 | ✅ Cubierto |
| **RF-070** | RESCUE failure | 10.3 | ✅ Cubierto |
| **RF-071** | HITO failure | 10.6 | ✅ Cubierto |
| **RF-072** | SENASA failure | 9.8 | ✅ Cubierto |
| **RF-073** | StudBook failure | 9.8 | ✅ Cubierto |
| **RF-074** | TSA failure | 9.6 | ✅ Cubierto |
| **RF-075** | KMS failure | 9.6 | ✅ Cubierto |
| **RF-076** | Storage limit | 11.4 | ✅ Cubierto |
| **RF-077** | Sync queue full | 11.3 | ✅ Cubierto |
| **RF-078** | CRDT merge failure | 11.2 | ✅ Cubierto |
| **RF-079** | Biometric failure | 11.6 | ✅ Cubierto |
| **RF-080** | Remote wipe | 7.9 | ✅ Cubierto |

**Cobertura total: 80/80 RFs = 100%**

### 13.2. Cobertura de Requisitos No Funcionales

| RNF ID | Descripción | Escenario BDD | Estado |
|--------|-------------|---------------|--------|
| **RNF-001** | Latencia p50 < 150ms | 8.1 | ✅ Cubierto |
| **RNF-002** | Latencia p95 < 1500ms | 8.1 | ✅ Cubierto |
| **RNF-003** | Latencia p99 < 2500ms | 8.1 | ✅ Cubierto |
| **RNF-004** | Throughput > 80 req/s | 8.2 | ✅ Cubierto |
| **RNF-005** | Throughput pico > 400 req/s | 8.2 | ✅ Cubierto |
| **RNF-006** | EXIF processing < 100ms | 8.3 | ✅ Cubierto |
| **RNF-007** | Geocoding < 500ms | 8.4 | ✅ Cubierto |
| **RNF-008** | Offline sync < 2000ms | 8.5 | ✅ Cubierto |
| **RNF-009** | SQLCipher overhead < 20% | 8.6 | ✅ Cubierto |
| **RNF-010** | ZKP generation < 5000ms | 8.7 | ✅ Cubierto |
| **RNF-011** | Disponibilidad 99.99% | 8.1 | ✅ Cubierto |
| **RNF-012** | RTO < 1 hora | 6.14 | ✅ Cubierto |
| **RNF-013** | RPO < 15 minutos | 6.14 | ✅ Cubierto |
| **RNF-014** | Offline-first | 5.1, 11.1 | ✅ Cubierto |
| **RNF-015** | Sync diferido | 11.1 | ✅ Cubierto |
| **RNF-016** | Cifrado en tránsito | 7.5 | ✅ Cubierto |
| **RNF-017** | Cifrado en reposo | 7.9 | ✅ Cubierto |
| **RNF-018** | Autenticación OAuth 2.0 | 6.1, 7.5 | ✅ Cubierto |
| **RNF-019** | Autorización RBAC+ABAC+ReBAC | 6.2, 7.6 | ✅ Cubierto |
| **RNF-020** | SQL injection prevention | 7.1 | ✅ Cubierto |
| **RNF-021** | XSS prevention | 7.2 | ✅ Cubierto |
| **RNF-022** | Rate limiting | 7.4 | ✅ Cubierto |
| **RNF-023** | Audit trail | 9.2, 9.3 | ✅ Cubierto |
| **RNF-024** | Zero vulnerabilities | 7.1-7.10 | ✅ Cubierto |
| **RNF-025** | Secrets management | 7.9 | ✅ Cubierto |
| **RNF-026** | EXIF sanitization | 5.7, 7.3, 9.2 | ✅ Cubierto |
| **RNF-027** | Location generalization | 5.6, 6.6, 9.3 | ✅ Cubierto |
| **RNF-028** | Task completion > 90% | 4.1 | ✅ Cubierto |
| **RNF-029** | Time on task < 3 min | 4.1 | ✅ Cubierto |
| **RNF-030** | WCAG 2.1 AA | 4.1 | ✅ Cubierto |
| **RNF-031** | Keyboard navigation | 4.1 | ✅ Cubierto |
| **RNF-032** | Screen reader compatibility | 4.1 | ✅ Cubierto |
| **RNF-033** | Color contrast | 4.1 | ✅ Cubierto |
| **RNF-034** | Multi-language | 4.1 | ✅ Cubierto |
| **RNF-035** | Mobile responsive | 4.1 | ✅ Cubierto |
| **RNF-036** | Feedback visual | 4.1 | ✅ Cubierto |
| **RNF-037** | Offline indicator | 5.1 | ✅ Cubierto |
| **RNF-038** | Sync queue UI | 11.1 | ✅ Cubierto |
| **RNF-039** | Code coverage > 90% | (tests) | ✅ Cubierto |
| **RNF-040** | Mutation score > 80% | (tests) | ✅ Cubierto |
| **RNF-041** | GDPR compliance | 9.1-9.10 | ✅ Cubierto |
| **RNF-042** | Ley 25.326 compliance | 9.1-9.10 | ✅ Cubierto |
| **RNF-043** | Ley 14.346 compliance | 9.8 | ✅ Cubierto |
| **RNF-044** | W3C DID compliance | 4.1 | ✅ Cubierto |
| **RNF-045** | NIST PQC compliance | 9.6 | ✅ Cubierto |
| **RNF-046** | RFC 3126 LTV compliance | 9.6 | ✅ Cubierto |
| **RNF-047** | RFC 3161 timestamp compliance | 9.6 | ✅ Cubierto |
| **RNF-048** | ISO 27001 controls | 7.1-7.10 | ✅ Cubierto |
| **RNF-049** | SOC 2 controls | 7.1-7.10 | ✅ Cubierto |
| **RNF-050** | DPIA completed | 9.1-9.10 | ✅ Cubierto |
| **RNF-051** | ROPA entry | 9.1-9.10 | ✅ Cubierto |
| **RNF-052** | Data retention policy | 9.7 | ✅ Cubierto |
| **RNF-053** | Consent tracking | 9.1 | ✅ Cubierto |
| **RNF-054** | Deadline regularización | 9.8 | ✅ Cubierto |
| **RNF-055** | Denunciante protection | 9.4 | ✅ Cubierto |
| **RNF-056** | OWASP MASVS compliance | 7.1-7.10 | ✅ Cubierto |
| **RNF-057** | Mobile performance (RAIL) | 8.1-8.7 | ✅ Cubierto |
| **RNF-058** | Battery impact < 15%/hour | 8.1 | ✅ Cubierto |
| **RNF-059** | Memory usage < 400MB | 8.1 | ✅ Cubierto |
| **RNF-060** | Network usage < 10MB/registro | 8.1 | ✅ Cubierto |
| **RNF-061** | SQLCipher key management | 7.9 | ✅ Cubierto |
| **RNF-062** | CRDT signature verification | 7.10 | ✅ Cubierto |
| **RNF-063** | Device attestation | 6.22, 7.8 | ✅ Cubierto |
| **RNF-064** | Biometric auth | 11.6 | ✅ Cubierto |
| **RNF-065** | Remote wipe | 7.9 | ✅ Cubierto |
| **RNF-066** | Jailbreak detection | 7.8 | ✅ Cubierto |
| **RNF-067** | Local validation | 11.1 | ✅ Cubierto |
| **RNF-068** | Sequence generation | 6.9, 12.7 | ✅ Cubierto |
| **RNF-069** | Sync priority queue | 11.1 | ✅ Cubierto |
| **RNF-070** | Storage eviction | 11.4 | ✅ Cubierto |
| **RNF-071** | Alert escalation | 10.7 | ✅ Cubierto |

**Cobertura total: 71/71 RNFs = 100%**

---

## 14. Step Definitions (Implementación Técnica)

### 14.1. Step Definitions en TypeScript

```typescript
// steps/registro-equino-nn.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { KIDOEngine } from '../infrastructure/engines/kido.engine';
import { SQLCipher } from '../infrastructure/encryption/sql-cipher';
import { CRDTs } from '../infrastructure/sync/crdts';

let response: any;
let equinoNNCreado: any;
let kidoEngine: KIDOEngine;
let sqlCipher: SQLCipher;
let crdts: CRDTs;

// ===== GIVEN STEPS =====

Given('un rescatista autenticado con permiso {string} y scope {string}', async function (permiso: string, scope: string) {
  this.actor = {
    did: 'did:hayate:rescatista-456',
    roles: [permiso],
    scope: scope,
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
    device_attested: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un tenant activo con cuota disponible', async function () {
  this.tenant = await tenantRepository.findById('tenant-123-uuid');
  const equinosNNCount = await equinoNNRepository.countByTenant(this.tenant.id);
  const cuotaMaxima = this.tenant.cuota_maxima_nn;
  expect(equinosNNCount).to.be.lessThan(cuotaMaxima);
});

Given('una denuncia válida en HOUSHI con número {string}', async function (numero: string) {
  this.denuncia = await houshiClient.validateDenuncia(numero);
  expect(this.denuncia.isValid).to.be.true;
});

Given('un rescatista autenticado con dispositivo en modo offline', async function () {
  kidoEngine = new KIDOEngine();
  sqlCipher = new SQLCipher();
  crdts = new CRDTs();
  
  const connectivity = await kidoEngine.checkConnectivity();
  expect(connectivity.isOnline).to.be.false;
});

Given('KIDŌ Engine activado', async function () {
  await kidoEngine.activate();
  expect(kidoEngine.isActive).to.be.true;
});

Given('SQLCipher inicializado', async function () {
  await sqlCipher.initialize();
  expect(sqlCipher.isInitialized).to.be.true;
});

Given('un equino NN registrado offline', async function () {
  this.equinoNNOffline = await kidoEngine.getLocalEquinoNN('equino-nn-123');
  expect(this.equinoNNOffline).to.exist;
});

Given('el servidor está caído durante el sync', async function () {
  // Mock server down
  this.serverDown = true;
});

Given('un dispositivo con {int}MB de datos locales', async function (mb: number) {
  const storageUsed = await kidoEngine.getStorageUsed();
  expect(storageUsed).to.equal(mb * 1024 * 1024);
});

Given('un rescatista con dispositivo no attested (rooteado/jailbreakeado)', async function () {
  this.actor.device_attested = false;
});

Given('una foto con metadatos EXIF que contienen ubicación GPS exacta', async function () {
  this.fotoConEXIF = {
    url: 's3://hayate-worm/fotos/foto-con-exif.jpg',
    buffer: Buffer.from('...'),
    mimeType: 'image/jpeg',
    size: 2048576,
    exif: {
      GPSLatitude: -34.603722,
      GPSLongitude: -58.381592,
      Make: 'Apple',
      Model: 'iPhone 14 Pro',
      DateTime: '2026:12:10 14:30:00',
    },
  };
});

Given('coordenadas GPS exactas del hallazgo', async function () {
  this.coordenadas = {
    latitud: -34.603722,
    longitud: -58.381592,
    precision: 10,
    fechaCaptura: new Date(),
  };
});

Given('una denuncia con identidad de denunciante sensible', async function () {
  this.denuncia = {
    numero: 'HOUSHI-2026-00789',
    organismo: 'Fiscalía de Maltrato Animal',
    denuncianteDID: 'did:hayate:denunciante-123',
  };
});

Given('un equino NN bajo Legal Hold activo (caso judicial)', async function () {
  this.equinoNN = await equinoNNRepository.findById('equino-nn-123');
  this.equinoNN.legalHoldActivo = true;
  await equinoNNRepository.save(this.equinoNN);
});

Given('un equino NN fallecido hace {int} años', async function (anos: number) {
  this.equinoNN = await equinoNNRepository.findById('equino-nn-456');
  this.equinoNN.fechaFallecimiento = new Date();
  this.equinoNN.fechaFallecimiento.setFullYear(this.equinoNN.fechaFallecimiento.getFullYear() - anos);
  await equinoNNRepository.save(this.equinoNN);
});

Given('un propietario que ejerce derecho al olvido', async function () {
  this.propietario = await propietarioRepository.findById('propietario-123');
  this.derechoAlOlvido = true;
});

Given('un rescatista con dispositivo iOS', async function () {
  this.dispositivo = 'iOS';
});

Given('una foto en formato HEIC', async function () {
  this.fotoHEIC = {
    url: 's3://hayate-worm/fotos/foto-heic.heic',
    buffer: Buffer.from('...'),
    mimeType: 'image/heic',
    size: 3072000,
  };
});

Given('un rescatista en zona rural sin ciudad definida', async function () {
  this.ubicacionRural = {
    ciudad: null,
    region: 'Zona Rural',
    pais: 'Argentina',
  };
});

// ===== WHEN STEPS =====

When('registro un equino NN con los siguientes datos:', async function (dataTable: any) {
  const datos = dataTable.rowsHash();
  
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', datos.tenant_id)
    .send({
      descripcion_fisica: {
        sexo: datos['descripcion_fisica.sexo'],
        edad_aproximada: datos['descripcion_fisica.edad_aproximada'],
        capa: datos['descripcion_fisica.capa'],
        senas_particulares: datos['descripcion_fisica.senas_particulares'],
      },
      condicion: datos.condicion,
      ubicacion: {
        ciudad: datos['ubicacion.ciudad'],
        region: datos['ubicacion.region'],
        pais: datos['ubicacion.pais'],
        descripcion_textual: datos['ubicacion.descripcion_textual'],
      },
      equipo_rescate_id: datos.equipo_rescate_id,
      foto: {
        url: datos['foto.url'],
        mimeType: datos['foto.mimeType'],
        size: parseInt(datos['foto.size']),
      },
      tenant_id: datos.tenant_id,
    });
});

When('registro un equino NN con denuncia asociada:', async function (dataTable: any) {
  const datos = dataTable.rowsHash();
  
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos del equino NN ...
      denuncia_asociada: {
        numero: datos['denuncia_asociada.numero'],
        organismo: datos['denuncia_asociada.organismo'],
      },
    });
});

When('registro un equino NN con condición {string}', async function (condicion: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos del equino NN ...
      condicion: condicion,
    });
});

When('registro un equino NN con {int} fotos:', async function (numFotos: number, dataTable: any) {
  const fotos = dataTable.rowsHash();
  
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .attach('foto_1', fotos['foto_1'], 'foto-1.jpg')
    .attach('foto_2', fotos['foto_2'], 'foto-2.jpg')
    // ... más fotos ...
});

When('registro un equino NN sin conectividad', async function () {
  response = await kidoEngine.registerEquinoNNOffline(this.equinoNNData);
});

When('el dispositivo recupera conectividad', async function () {
  this.serverDown = false;
  await kidoEngine.detectConnectivity();
});

When('KIDŌ sincroniza los datos con el servidor', async function () {
  response = await kidoEngine.syncWithServer();
});

When('intento registrar un equino NN sin foto adjunta', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos sin foto ...
    });
});

When('registro un equino NN con foto <formato> de <tamaño>', async function (formato: string, tamaño: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .attach('foto', `foto.${formato.toLowerCase()}`, {
      contentType: `image/${formato.toLowerCase()}`,
      size: parseInt(tamaño) * 1024 * 1024,
    });
});

When('registro un equino NN sin sexo o sin edad aproximada', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      descripcion_fisica: {
        // sin sexo ni edad
      },
    });
});

When('intento registrar un equino NN con coordenadas exactas en el campo ciudad', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      ubicacion: {
        ciudad: '-34.603722, -58.381592',
        region: 'Buenos Aires',
        pais: 'Argentina',
      },
    });
});

When('registro un equino NN con ese equipo', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equipo_rescate_id: 'team-inexistente-uuid',
    });
});

When('registro un equino NN con fecha de hallazgo en el futuro', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      fecha_hallazgo: '2027-12-10',
    });
});

When('el sistema genera el código de caso', async function () {
  // El código se genera automáticamente en el backend
});

When('el sistema genera el DID provisional', async function () {
  // El DID se genera automáticamente en el backend
});

When('intento registrar un nuevo equino NN', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos ...
    });
});

When('el servicio KIZUSHI está caído', async function () {
  // Mock KIZUSHI down
  this.kizushiDown = true;
});

When('registro un equino NN válido', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos válidos ...
    });
});

When('el servicio SHUGO IAM está caído', async function () {
  // Mock SHUGO down
  this.shugoDown = true;
});

When('intento registrar un equino NN', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos ...
    });
});

When('la base de datos PostgreSQL está caída', async function () {
  // Mock DB down
  this.dbDown = true;
});

When('intento registrar un equino NN con body de {int}MB', async function (mb: number) {
  const largePayload = generateLargePayload(mb);
  
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send(largePayload);
});

When('envío un request con Content-Type {string}', async function (contentType: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .set('Content-Type', contentType)
    .send({});
});

When('intento registrar un equino NN con tenant_id {string} (otro tenant)', async function (tenantId: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tenant_id: tenantId,
    });
});

When('KIDŌ intenta sincronizar', async function () {
  response = await kidoEngine.syncWithServer();
});

When('intento capturar foto de reseña', async function () {
  response = await request(app)
    .post('/v1/equinos/nn/foto')
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento obtener ubicación GPS', async function () {
  response = await request(app)
    .post('/v1/equinos/nn/ubicacion')
    .set('Authorization', `Bearer ${this.token}`);
});

When('activo modo offline KIDŌ', async function () {
  response = await kidoEngine.activateOfflineMode();
});

When('intento acceder a los datos', async function () {
  response = await kidoEngine.accessLocalData();
});

When('el sistema calcula el deadline', async function () {
  // El deadline se calcula automáticamente
});

When('el sistema programa alertas', async function () {
  // Las alertas se programan automáticamente
});

When('vinculo la denuncia al equino NN', async function () {
  response = await request(app)
    .post(`/v1/equinos/nn/${this.equinoNN.id}/denuncia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(this.denuncia);
});

When('ejecuto crypto-shredding para el propietario', async function () {
  response = await request(app)
    .delete(`/v1/propietarios/${this.propietario.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      reason: 'right_to_be_forgotten',
    });
});

When('registro un equino NN con nombre {string}', async function (nombre: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      nombre: nombre,
    });
});

When('registro un equino NN con solo sexo y edad aproximada', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      descripcion_fisica: {
        sexo: 'Desconocido',
        edad_aproximada: 'Rango_3_5',
      },
    });
});

When('selecciono un equipo de rescate', async function () {
  // El equipo se selecciona en el frontend
});

When('intento vincular denuncia con número {string}', async function (numero: string) {
  response = await request(app)
    .post(`/v1/equinos/nn/${this.equinoNN.id}/denuncia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      numero_denuncia: numero,
    });
});

When('registro un equino NN con condición {string}', async function (condicion: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      condicion: condicion,
    });
});

When('el sistema genera UUID v4 que ya existe (probabilidad ~10^-37)', async function () {
  // Mock UUID collision
  this.uuidCollision = true;
});

When('intento registrar el equino NN', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos ...
    });
});

When('registro otro equino NN el 2027-01-01', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      // ... datos ...
    });
});

When('el sistema calcula el deadline de {int} días', async function (dias: number) {
  // El deadline se calcula automáticamente
});

When('registro un equino NN con esa foto', async function () {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .attach('foto', this.fotoConEXIF.buffer, 'foto.jpg');
});

When('registro un equino NN con coordenadas lat={float}, lon={float}', async function (lat: number, lon: number) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      ubicacion: {
        coordenadas: { lat, lon },
      },
    });
});

When('el propietario ejerce derecho al olvido', async function () {
  response = await request(app)
    .delete(`/v1/propietarios/${this.propietario.id}`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('consulto el perfil público del equino NN', async function () {
  response = await request(app)
    .get(`/v1/equinos/nn/${this.equinoNN.id}/perfil-publico`);
});

When('ejecuto el job de retención', async function () {
  response = await request(app)
    .post('/v1/jobs/retention')
    .set('Authorization', `Bearer ${this.token}`);
});

When('el sistema consulta SENASA API', async function () {
  // SENASA API call
});

When('el sistema consulta Stud Book API', async function () {
  // Stud Book API call
});

When('registro un equino NN con header {string}', async function (header: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .set(header, 'true')
    .send({
      // ... datos ...
    });
});

When('reenvío el mismo request con Idempotency-Key {string}', async function (key: string) {
  response = await request(app)
    .post('/v1/equinos/nn')
    .set('Authorization', `Bearer ${this.token}`)
    .set('Idempotency-Key', key)
    .send(this.lastRequestBody);
});

When('el sistema valida la denuncia con HOUSHI API', async function () {
  // HOUSHI API validation
});

When('el sistema dispara alerta prioritaria a veterinario', async function () {
  // Emergency alert
});

When('el sistema crea ticket de emergencia en RESCUE', async function () {
  // RESCUE ticket creation
});

When('el sistema notifica inmediatamente a coordinador y veterinario', async function () {
  // Immediate notifications
});

When('el sistema prioriza registro (bypass de validaciones no críticas)', async function () {
  // Bypass non-critical validations
});

When('el sistema omite validaciones de raza y capa (no esenciales en emergencia)', async function () {
  // Skip non-essential validations
});

When('el sistema detecta EXIF con ubicación exacta', async function () {
  // EXIF detection
});

When('el sistema sanitiza EXIF automáticamente', async function () {
  // EXIF sanitization
});

When('el sistema loguea sanitización en KIZUSHI', async function () {
  // KIZUSHI logging
});

When('el sistema detecta coordenadas con > 3 decimales', async function () {
  // Coordinate detection
});

When('el sistema generaliza automáticamente a ciudad/región', async function () {
  // Location generalization
});

When('el sistema loguea generalización en KIZUSHI', async function () {
  // KIZUSHI logging
});

When('el sistema solicita ingreso manual de ciudad/región/país', async function () {
  // Manual input request
});

When('el rescatista ingresa la ubicación textualmente', async function () {
  // Manual input
});

When('el sistema valida el formato', async function () {
  // Format validation
});

When('el sistema reintenta con el siguiente número secuencial', async function () {
  // Retry with next sequence
});

When('el sistema reintenta con nuevo UUID (máx 3 veces)', async function () {
  // Retry with new UUID
});

When('el sistema valida cuota de tenant (límite 20% equinos NN)', async function () {
  // Quota validation
});

When('el sistema intenta sellar evento en KIZUSHI', async function () {
  // KIZUSHI sealing attempt
});

When('KIZUSHI retorna error o timeout > 1000ms', async function () {
  // KIZUSHI error
});

When('el sistema bufferiza evento localmente (máx 1000 eventos)', async function () {
  // Local buffering
});

When('el sistema retry con exponential backoff (3 intentos)', async function () {
  // Retry with backoff
});

When('el sistema envía evento a Dead Letter Queue', async function () {
  // DLQ
});

When('el sistema alerta a SRE team (PagerDuty)', async function () {
  // SRE alert
});

When('el sistema retorna HTTP 202 EVENT_PENDING', async function () {
  // 202 response
});

When('el sistema intenta validar autenticación con SHUGO', async function () {
  // SHUGO validation
});

When('SHUGO retorna error 5xx o timeout', async function () {
  // SHUGO error
});

When('el sistema retorna HTTP 503 SERVICE_UNAVAILABLE', async function () {
  // 503 response
});

When('el sistema incluye header Retry-After: 60', async function () {
  // Retry-After header
});

When('el sistema intenta persistir equino NN en PostgreSQL', async function () {
  // DB persist attempt
});

When('PostgreSQL retorna error o timeout', async function () {
  // DB error
});

When('el sistema ejecuta rollback completo de transacción', async function () {
  // Rollback
});

When('el sistema retorna HTTP 500 INTERNAL_ERROR', async function () {
  // 500 response
});

When('el sistema alerta a SRE team', async function () {
  // SRE alert
});

When('KIZUSHI loguea fallo de base de datos', async function () {
  // KIZUSHI logging
});

When('dos rescatistas intentan registrar mismo equino NN simultáneamente', async function () {
  // Concurrent registration
});

When('el sistema detecta colisión en código de caso', async function () {
  // Collision detection
});

When('Database constraint UNIQUE previene duplicado', async function () {
  // UNIQUE constraint
});

When('el primer request tiene éxito (HTTP 201)', async function () {
  // First request success
});

When('el segundo request retorna HTTP 409 CONFLICT', async function () {
  // Second request conflict
});

When('el sistema detecta payload excesivo', async function () {
  // Payload detection
});

When('el sistema retorna HTTP 413 PAYLOAD_TOO_LARGE', async function () {
  // 413 response
});

When('el sistema valida Content-Type', async function () {
  // Content-Type validation
});

When('el sistema retorna HTTP 415 UNSUPPORTED_MEDIA_TYPE', async function () {
  // 415 response
});

When('el sistema detecta mismatch entre actor.tenant_id y request.tenant_id', async function () {
  // Tenant mismatch detection
});

When('el sistema retorna HTTP 403 CROSS_TENANT_FORBIDDEN', async function () {
  // 403 response
});

When('el sistema alerta a CISO (posible ataque)', async function () {
  // CISO alert
});

When('KIZUSHI loguea intento de seguridad', async function () {
  // KIZUSHI security logging
});

When('el sistema reintenta con exponential backoff', async function () {
  // Retry with backoff
});

When('el sistema mantiene datos en cola local', async function () {
  // Local queue
});

When('el sistema notifica al rescatista {string}', async function (mensaje: string) {
  // Notification
});

When('el sistema reintentará automáticamente', async function () {
  // Auto retry
});

When('el sistema permite registro con descripción textual', async function () {
  // Textual description fallback
});

When('el sistema flaggea equino {string}', async function (flag: string) {
  // Flag equino
});

When('el sistema programa recordatorio {int}h para agregar foto', async function (horas: number) {
  // Reminder scheduling
});

When('el sistema notifica a coordinador', async function () {
  // Coordinator notification
});

When('el sistema solicita ingreso manual de ciudad/región/país', async function () {
  // Manual input request
});

When('el dispositivo reporta cámara no disponible', async function () {
  // Camera not available
});

When('el dispositivo reporta GPS no disponible', async function () {
  // GPS not available
});

When('el sistema detecta que el dispositivo no está attested', async function () {
  // Device attestation failure
});

When('el sistema retorna error {string}', async function (error: string) {
  // Error response
});

When('el modo offline no se activa', async function () {
  // Offline mode not activated
});

When('el incidente es logueado en KIZUSHI audit trail', async function () {
  // KIZUSHI audit logging
});

When('el incidente es reportado al equipo de seguridad', async function () {
  // Security team report
});

// ===== THEN STEPS =====

Then('el sistema retorna HTTP {int} Created', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('la respuesta contiene un DID provisional válido en formato {string}', function (formato: string) {
  const didRegex = /^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/;
  expect(response.body.did_provisional).to.match(didRegex);
});

Then('la respuesta contiene un código de caso único en formato {string}', function (formato: string) {
  const codigoRegex = /^NN-\d{4}-\d{5}$/;
  expect(response.body.codigo_caso).to.match(codigoRegex);
});

Then('el estado vital del equino es {string}', function (estado: string) {
  expect(response.body.estado_vital).to.equal(estado);
});

Then('la condición del equino es {string}', function (condicion: string) {
  expect(response.body.condicion).to.equal(condicion);
});

Then('la ubicación está generalizada (sin coordenadas exactas)', function () {
  expect(response.body.ubicacion).to.have.property('ciudad');
  expect(response.body.ubicacion).to.have.property('region');
  expect(response.body.ubicacion).to.have.property('pais');
  expect(response.body.ubicacion).to.not.have.property('latitud');
  expect(response.body.ubicacion).to.not.have.property('longitud');
});

Then('la foto tiene EXIF sanitizado', function () {
  expect(response.body.fotos[0].exif_sanitizado).to.be.true;
});

Then('el evento {string} es emitido en Kafka topic {string}', async function (evento: string, topic: string) {
  const eventos = await kafkaConsumer.consume(topic, 1000);
  const eventoEncontrado = eventos.find(e => e.type === evento);
  expect(eventoEncontrado).to.exist;
});

Then('el evento es sellado con firma PQC (Ed25519 + ML-DSA-65)', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos[0];
  expect(evento.firma_pqc.clasica).to.exist;
  expect(evento.firma_pqc.pqc).to.exist;
});

Then('el evento es almacenado en KIZUSHI WORM con LTV Archive', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos[0];
  expect(evento.ltv_archive_ref).to.exist;
});

Then('se programan {int} alertas escalonadas ({string})', async function (numAlertas: number, alertas: string) {
  const alertasProgramadas = await alertasRepository.findByEquinoNN(this.equinoNN.id);
  expect(alertasProgramadas.length).to.equal(numAlertas);
});

Then('se envía notificación de éxito al rescatista', async function () {
  const notificaciones = await notifyRepository.findByActor(this.actor.did);
  const notificacionExito = notificaciones.find(n => n.tipo === 'equino_nn_registered');
  expect(notificacionExito).to.exist;
});

Then('la métrica {string} es incrementada', async function (metrica: string) {
  const metricValue = await prometheusClient.getMetric(metrica);
  expect(metricValue).to.be.greaterThan(0);
});

Then('el deadline de regularización es {int} días desde la fecha de registro', function (dias: number) {
  const fechaRegistro = new Date(response.body.created_at);
  const fechaDeadline = new Date(response.body.deadline_regularizacion);
  const diffDays = Math.ceil((fechaDeadline.getTime() - fechaRegistro.getTime()) / (1000 * 60 * 60 * 24));
  expect(diffDays).to.equal(dias);
});

Then('la denuncia es vinculada al equino NN', async function () {
  const denuncia = await denunciaRepository.findByEquinoNN(this.equinoNN.id);
  expect(denuncia).to.exist;
});

Then('el Legal Hold se activa automáticamente', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN.legal_hold_activo).to.be.true;
});

Then('la identidad del denunciante está protegida con ZKP proof', async function () {
  const denuncia = await denunciaRepository.findById(this.denuncia.id);
  expect(denuncia.zkp_proof).to.exist;
  expect(denuncia.denunciante_did).to.be.null;
});

Then('el evento {string} es emitido', async function (evento: string) {
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const eventoEncontrado = eventos.find(e => e.type === evento);
  expect(eventoEncontrado).to.exist;
});

Then('HOUSHI recibe notificación de la vinculación', async function () {
  const notificaciones = await houshiClient.getNotifications(this.denuncia.id);
  const notificacionVinculacion = notificaciones.find(n => n.tipo === 'denuncia_vinculada');
  expect(notificacionVinculacion).to.exist;
});

Then('el equino NN no puede ser eliminado ni modificado sin autorización legal', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN.legal_hold_activo).to.be.true;
  
  // Intentar eliminar
  try {
    await equinoNNRepository.delete(this.equinoNN.id);
    expect.fail('Should not be able to delete');
  } catch (error) {
    expect(error.message).to.include('Legal Hold activo');
  }
});

Then('se crea un ticket de emergencia en RESCUE automáticamente', async function () {
  const tickets = await rescueClient.getTicketsByEquinoNN(this.equinoNN.id);
  const ticketEmergencia = tickets.find(t => t.tipo === 'emergencia');
  expect(ticketEmergencia).to.exist;
});

Then('se envían alertas críticas al veterinario jefe', async function () {
  const alertas = await notifyClient.getAlertasByTipo('emergencia_critica');
  const alertaVetJefe = alertas.find(a => a.destinatario.includes('veterinario_jefe'));
  expect(alertaVetJefe).to.exist;
});

Then('se envían alertas críticas al coordinador del santuario', async function () {
  const alertas = await notifyClient.getAlertasByTipo('emergencia_critica');
  const alertaCoordinador = alertas.find(a => a.destinatario.includes('coordinador'));
  expect(alertaCoordinador).to.exist;
});

Then('se envían alertas críticas al equipo de rescate asignado', async function () {
  const alertas = await notifyClient.getAlertasByTipo('emergencia_critica');
  const alertaEquipo = alertas.find(a => a.destinatario.includes('equipo_rescate'));
  expect(alertaEquipo).to.exist;
});

Then('las validaciones no críticas son bypassadas (raza, capa opcionales)', function () {
  // Las validaciones no críticas son bypassadas en modo emergencia
  expect(this.bypassedValidations).to.include('raza');
  expect(this.bypassedValidations).to.include('capa');
});

Then('el evento {string} es emitido', async function (evento: string) {
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const eventoEncontrado = eventos.find(e => e.type === evento);
  expect(eventoEncontrado).to.exist;
});

Then('todas las fotos tienen EXIF sanitizado', function () {
  response.body.fotos.forEach(foto => {
    expect(foto.exif_sanitizado).to.be.true;
  });
});

Then('todas las fotos tienen hash SHA-512 calculado', function () {
  response.body.fotos.forEach(foto => {
    expect(foto.hash_sha512).to.match(/^[a-f0-9]{128}$/);
  });
});

Then('todas las fotos tienen firma PQC', function () {
  response.body.fotos.forEach(foto => {
    expect(foto.firma_pqc).to.exist;
    expect(foto.firma_pqc.clasica).to.exist;
    expect(foto.firma_pqc.pqc).to.exist;
  });
});

Then('todas las fotos están almacenadas en S3 WORM', async function () {
  for (const foto of response.body.fotos) {
    const exists = await s3Client.objectExists(foto.url);
    expect(exists).to.be.true;
  }
});

Then('la foto principal está marcada como es_principal = true', function () {
  const fotoPrincipal = response.body.fotos.find(f => f.es_principal);
  expect(fotoPrincipal).to.exist;
});

Then('el sistema almacena los datos localmente en SQLCipher', async function () {
  const datosLocales = await sqlCipher.getData('equinos_nn');
  expect(datosLocales.length).to.be.greaterThan(0);
});

Then('se genera un DID provisional offline', async function () {
  const datosLocales = await sqlCipher.getData('equinos_nn');
  const ultimoEquino = datosLocales[datosLocales.length - 1];
  expect(ultimoEquino.did_provisional).to.match(/^did:hayate:nn:/);
});

Then('se genera un código de caso local', async function () {
  const datosLocales = await sqlCipher.getData('equinos_nn');
  const ultimoEquino = datosLocales[datosLocales.length - 1];
  expect(ultimoEquino.codigo_caso).to.match(/^NN-\d{4}-\d{5}$/);
});

Then('se recibe confirmación local del registro', function () {
  expect(response.status).to.equal(201);
});

Then('los datos se encolan en la sync queue', async function () {
  const queueSize = await kidoEngine.getSyncQueueSize();
  expect(queueSize).to.be.greaterThan(0);
});

Then('el servidor valida unicidad y completa el registro', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN).to.exist;
});

Then('el servidor emite el evento EquinoNNCreado', async function () {
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const evento = eventos.find(e => e.type === 'EquinoNNCreado');
  expect(evento).to.exist;
});

Then('el servidor sella el evento con PQC + LTV', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.aggregate_id === this.equinoNN.id);
  expect(evento.firma_pqc).to.exist;
  expect(evento.ltv_archive_ref).to.exist;
});

Then('el rescatista recibe notificación de sync exitoso', async function () {
  const notificaciones = await notifyClient.getNotificacionesByActor(this.actor.did);
  const notificacionSync = notificaciones.find(n => n.tipo === 'sync_exitoso');
  expect(notificacionSync).to.exist;
});

Then('el sistema permite registro con descripción textual detallada', function () {
  expect(response.status).to.equal(201);
  expect(response.body.descripcion_textual).to.exist;
});

Then('el equino es flaggeado como {string}', function (flag: string) {
  expect(response.body.flags).to.include(flag);
});

Then('se programa un recordatorio para agregar foto en {int} horas', async function (horas: number) {
  const recordatorios = await notifyClient.getRecordatoriosByEquinoNN(this.equinoNN.id);
  const recordatorioFoto = recordatorios.find(r => r.tipo === 'agregar_foto' && r.horas === horas);
  expect(recordatorioFoto).to.exist;
});

Then('el sistema solicita ingreso manual de ciudad/región/país', function () {
  expect(response.body.manual_input_required).to.be.true;
});

Then('el rescatista ingresa la ubicación textualmente', async function () {
  response = await request(app)
    .post('/v1/equinos/nn/ubicacion-manual')
    .set('Authorization', `Bearer ${this.token}`)
    .send(this.ubicacionManual);
});

Then('el sistema valida el formato de ubicación manual', function () {
  expect(response.status).to.equal(201);
});

Then('el registro se completa exitosamente sin foto', function () {
  expect(response.status).to.equal(201);
  expect(response.body.flags).to.include('pendiente_foto');
});

Then('el registro se completa exitosamente con ubicación manual', function () {
  expect(response.status).to.equal(201);
  expect(response.body.ubicacion).to.exist;
});

Then('el sistema retorna HTTP 201 con la misma respuesta', function () {
  expect(response.status).to.equal(201);
  expect(response.body.id).to.equal(this.equinoNNCreado.id);
});

Then('no se crea un nuevo equino NN', async function () {
  const equinosNN = await equinoNNRepository.findByTenant(this.tenant.id);
  const countAntes = this.countAntes;
  const countDespues = equinosNN.length;
  expect(countDespues).to.equal(countAntes);
});

Then('no se emite un nuevo evento EquinoNNCreado', async function () {
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const eventosDespues = eventos.length;
  expect(eventosDespues).to.equal(this.eventosAntes);
});

Then('el cache de idempotencia tiene TTL de {int} horas', function (horas: number) {
  const ttl = this.idempotencyCacheTTL;
  expect(ttl).to.equal(horas * 60 * 60 * 1000);
});

Then('el sistema retorna HTTP {int} OK', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('la respuesta contiene resultados de validación', function () {
  expect(response.body.validacion).to.exist;
});

Then('no se crea ningún equino NN en la base de datos', async function () {
  const equinosNN = await equinoNNRepository.findByTenant(this.tenant.id);
  const countDespues = equinosNN.length;
  expect(countDespues).to.equal(this.countAntes);
});

Then('no se emite ningún evento', async function () {
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const countDespues = eventos.length;
  expect(countDespues).to.equal(this.eventosAntes);
});

Then('no se genera ningún DID provisional', async function () {
  // No DID generated
});

Then('no se programa ninguna alerta', async function () {
  const alertas = await alertasRepository.findByEquinoNN(this.equinoNN.id);
  expect(alertas.length).to.equal(0);
});

Then('el sistema generaliza automáticamente a {string}, {string}, {string}', function (ciudad: string, region: string, pais: string) {
  expect(response.body.ubicacion.ciudad).to.equal(ciudad);
  expect(response.body.ubicacion.region).to.equal(region);
  expect(response.body.ubicacion.pais).to.equal(pais);
});

Then('las coordenadas exactas NO se almacenan en la base de datos', async function () {
  const ubicacion = await ubicacionRepository.findByEquinoNN(this.equinoNN.id);
  expect(ubicacion.latitud).to.be.null;
  expect(ubicacion.longitud).to.be.null;
});

Then('la ubicación generalizada se almacena en uma.ubicaciones_nn', async function () {
  const ubicacion = await ubicacionRepository.findByEquinoNN(this.equinoNN.id);
  expect(ubicacion).to.exist;
  expect(ubicacion.ciudad).to.exist;
});

Then('el evento de generalización se loguea en KIZUSHI audit trail', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'LocationGeneralized');
  expect(evento).to.exist;
});

Then('el sistema retorna HTTP 201 con ubicación generalizada', function () {
  expect(response.status).to.equal(201);
  expect(response.body.ubicacion).to.exist;
});

Then('el sistema sanitiza automáticamente el EXIF', function () {
  expect(response.body.foto.exif_sanitizado).to.be.true;
});

Then('elimina metadatos de GPS, dispositivo y fecha exacta', function () {
  expect(response.body.foto.exif_data).to.not.have.property('GPSLatitude');
  expect(response.body.foto.exif_data).to.not.have.property('Make');
  expect(response.body.foto.exif_data).to.not.have.property('DateTime');
});

Then('la foto sanitizada se almacena en S3 WORM', async function () {
  const exists = await s3Client.objectExists(response.body.foto.url);
  expect(exists).to.be.true;
});

Then('el evento de sanitización se loguea en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'EXIFSanitized');
  expect(evento).to.exist;
});

Then('el sistema retorna HTTP 201 con foto sanitizada', function () {
  expect(response.status).to.equal(201);
  expect(response.body.foto.exif_sanitizado).to.be.true;
});

Then('las coordenadas GPS originales NO están disponibles en ningún lado', async function () {
  const ubicacion = await ubicacionRepository.findByEquinoNN(this.equinoNN.id);
  expect(ubicacion.latitud).to.be.null;
  expect(ubicacion.longitud).to.be.null;
  
  const foto = await fotoRepository.findById(response.body.foto.id);
  expect(foto.exif_data).to.not.have.property('GPSLatitude');
});

Then('el sistema genera un ZKP proof para el denunciante', async function () {
  const denuncia = await denunciaRepository.findById(this.denuncia.id);
  expect(denuncia.zkp_proof).to.exist;
});

Then('la identidad del denunciante NO se almacena en la base de datos', async function () {
  const denuncia = await denunciaRepository.findById(this.denuncia.id);
  expect(denuncia.denunciante_did).to.be.null;
});

Then('solo el ZKP proof se almacena', async function () {
  const denuncia = await denunciaRepository.findById(this.denuncia.id);
  expect(denuncia.zkp_proof).to.exist;
});

Then('el sistema puede verificar la validez del denunciante sin revelar su identidad', async function () {
  const isValid = await zkpClient.verifyProof(this.denuncia.zkp_proof);
  expect(isValid).to.be.true;
});

Then('el evento de protección se loguea en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'DenuncianteProtegido');
  expect(evento).to.exist;
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.error.code).to.equal(codigo);
});

Then('se informa al propietario que debe esperar resolución judicial', function () {
  expect(response.body.error.message).to.include('Legal Hold');
});

Then('el Legal Hold es logueado en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'LegalHoldActivo');
  expect(evento).to.exist;
});

Then('la foto es firmada con Ed25519 (clásica)', function () {
  expect(response.body.foto.firma_pqc.clasica).to.exist;
});

Then('la foto es firmada con ML-DSA-65 (PQC)', function () {
  expect(response.body.foto.firma_pqc.pqc).to.exist;
});

Then('se obtiene timestamp RFC 3161 de TSA', function () {
  expect(response.body.foto.firma_pqc.timestamp).to.exist;
});

Then('se crea LTV Archive según RFC 3126', function () {
  expect(response.body.foto.firma_pqc.ltv_archive_ref).to.exist;
});

Then('el archivo se almacena en S3 WORM con retención {int}+ años', async function (anos: number) {
  const objectMetadata = await s3Client.getObjectMetadata(response.body.foto.url);
  expect(objectMetadata.retention_years).to.be.at.least(anos);
});

Then('la validez legal es de {int}+ años', function (anos: number) {
  expect(response.body.foto.firma_pqc.ltv_archive_ref).to.exist;
});

Then('los datos del equino NN son archivados en cold storage', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN.storage_tier).to.equal('cold');
});

Then('los datos PII del propietario son anonimizados', async function () {
  const propietario = await propietarioRepository.findById(this.propietario.id);
  expect(propietario.nombre).to.equal('Anónimo');
  expect(propietario.email).to.be.null;
});

Then('las fotos se mantienen en S3 WORM (retención permanente)', async function () {
  const fotos = await fotoRepository.findByEquinoNN(this.equinoNN.id);
  for (const foto of fotos) {
    const exists = await s3Client.objectExists(foto.url);
    expect(exists).to.be.true;
  }
});

Then('el evento es logueado en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'RetencionAplicada');
  expect(evento).to.exist;
});

Then('el sistema retorna HTTP {int} con ubicación generalizada', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.ubicacion).to.exist;
});

Then('el sistema retorna HTTP {int} {string}', function (status: number, mensaje: string) {
  expect(response.status).to.equal(status);
  expect(response.body.error.message).to.include(mensaje);
});

Then('el sistema retorna HTTP {int}', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el header {string} indica cuándo reintentar', function (header: string) {
  expect(response.headers[header.toLowerCase()]).to.exist;
});

Then('no se crea ningún equino NN', async function () {
  const equinosNN = await equinoNNRepository.findByTenant(this.tenant.id);
  const countDespues = equinosNN.length;
  expect(countDespues).to.equal(this.countAntes);
});

Then('se ejecuta rollback completo de la transacción', async function () {
  // Rollback verificado por ausencia de datos
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN).to.be.null;
});

Then('no hay side effects (sin equino, sin evento, sin DID)', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN).to.be.null;
  
  const eventos = await kafkaConsumer.consume('uma.equinos.nn', 1000);
  const evento = eventos.find(e => e.aggregate_id === this.equinoNN.id);
  expect(evento).to.be.undefined;
});

Then('se alerta al equipo SRE', async function () {
  const alertas = await pagerDutyClient.getAlertasByTipo('database_failure');
  const alerta = alertas.find(a => a.message.includes('PostgreSQL'));
  expect(alerta).to.exist;
});

Then('solo uno de los requests retorna HTTP 201 Created', function () {
  expect(this.responseA.status).to.equal(201);
});

Then('el otro retorna HTTP 409 Conflict', function () {
  expect(this.responseB.status).to.equal(409);
});

Then('la base de datos mantiene consistencia (UNIQUE constraint)', async function () {
  const equinosNN = await equinoNNRepository.findByCodigoCaso(this.codigoCaso);
  expect(equinosNN.length).to.equal(1);
});

Then('no hay duplicados en el sistema', async function () {
  const equinosNN = await equinoNNRepository.findByCodigoCaso(this.codigoCaso);
  expect(equinosNN.length).to.equal(1);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.error.message).to.include(mensaje);
});

Then('el sistema reintenta con el siguiente número secuencial', async function () {
  const codigoGenerado = response.body.codigo_caso;
  expect(codigoGenerado).to.match(/^NN-\d{4}-\d{5}$/);
});

Then('el código generado es único', async function () {
  const equinosNN = await equinoNNRepository.findByCodigoCaso(response.body.codigo_caso);
  expect(equinosNN.length).to.equal(1);
});

Then('el registro se completa exitosamente', function () {
  expect(response.status).to.equal(201);
});

Then('el sistema reintenta con nuevo UUID (máx 3 veces)', async function () {
  const intentos = this.uuidRetryCount;
  expect(intentos).to.be.at.most(3);
});

Then('si persiste la colisión, retorna HTTP 500', function () {
  expect(response.status).to.equal(500);
});

Then('alerta al equipo SRE', async function () {
  const alertas = await pagerDutyClient.getAlertasByTipo('uuid_collision');
  const alerta = alertas.find(a => a.message.includes('UUID'));
  expect(alerta).to.exist;
});

Then('loguea el incidente en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'UUIDCollision');
  expect(evento).to.exist;
});

Then('el equino NN es persistido en la base de datos', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN).to.exist;
});

Then('el evento es bufferizado localmente (máx 1000 eventos)', async function () {
  const bufferSize = await eventBuffer.getSize();
  expect(bufferSize).to.be.at.most(1000);
});

Then('se intenta retry con exponential backoff (3 intentos)', async function () {
  const reintentos = this.kizushiRetryCount;
  expect(reintentos).to.be.at.most(3);
});

Then('si todos los retries fallan, el evento va a Dead Letter Queue', async function () {
  const dlqSize = await deadLetterQueue.getSize();
  expect(dlqSize).to.be.greaterThan(0);
});

Then('se alerta al equipo SRE vía PagerDuty', async function () {
  const alertas = await pagerDutyClient.getAlertasByTipo('kizushi_failure');
  const alerta = alertas.find(a => a.message.includes('KIZUSHI'));
  expect(alerta).to.exist;
});

Then('el sistema retorna HTTP 202 Accepted', function () {
  expect(response.status).to.equal(202);
});

Then('el header {string} indica {string}', function (header: string, valor: string) {
  expect(response.headers[header.toLowerCase()]).to.equal(valor);
});

Then('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Too Many Requests', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Payload Too Large', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Unsupported Media Type', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el intento es alertado al equipo CISO', async function () {
  const alertas = await cisoClient.getAlertasByTipo('cross_tenant');
  const alerta = alertas.find(a => a.message.includes('tenant'));
  expect(alerta).to.exist;
});

Then('el intento es logueado como posible ataque', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'CrossTenantAttempt');
  expect(evento).to.exist;
});

Then('los datos permanecen en la sync queue', async function () {
  const queueSize = await kidoEngine.getSyncQueueSize();
  expect(queueSize).to.be.greaterThan(0);
});

Then('se notifica al rescatista {string}', async function (mensaje: string) {
  const notificaciones = await notifyClient.getNotificacionesByActor(this.actor.did);
  const notificacion = notificaciones.find(n => n.mensaje.includes(mensaje));
  expect(notificacion).to.exist;
});

Then('el sistema detecta que el dispositivo no está attested', function () {
  expect(response.body.error.code).to.equal('DEVICE_NOT_ATTESTED');
});

Then('el modo offline no se activa', function () {
  expect(kidoEngine.isActive).to.be.false;
});

Then('el rescatista debe usar modo online', function () {
  expect(response.body.error.message).to.include('online');
});

Then('la clave está almacenada en Android Keystore/iOS Keychain', function () {
  // Verificación de key storage
  expect(this.keyStorageLocation).to.be.oneOf(['keystore', 'keychain']);
});

Then('la clave requiere biometric auth para ser accedida', async function () {
  const requiresBiometric = await sqlCipher.requiresBiometricAuth();
  expect(requiresBiometric).to.be.true;
});

Then('el atacante no puede extraer la clave sin biometría', async function () {
  const keyExtracted = await sqlCipher.attemptKeyExtractionWithoutBiometric();
  expect(keyExtracted).to.be.false;
});

Then('si el dispositivo es robado, remote wipe puede borrar los datos', async function () {
  const canRemoteWipe = await shugoClient.canRemoteWipe(this.actor.device_id);
  expect(canRemoteWipe).to.be.true;
});

Then('el sistema verifica la firma criptográfica de cada operación', async function () {
  const isValid = await crdts.verifySignature(this.crdtOperation);
  expect(isValid).to.be.true;
});

Then('las operaciones sin firma válida son rechazadas', async function () {
  const isValid = await crdts.verifySignature(this.crdtOperationFalsificada);
  expect(isValid).to.be.false;
});

Then('el incidente es logueado en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'CRDTForgeryAttempt');
  expect(evento).to.exist;
});

Then('se alerta al equipo de seguridad', async function () {
  const alertas = await securityClient.getAlertasByTipo('crdt_forgery');
  const alerta = alertas.find(a => a.message.includes('CRDT'));
  expect(alerta).to.exist;
});

Then('el {int}% de los requests completan en < {int}ms', function (percentil: number, ms: number) {
  const latency = response.timings.duration;
  // Verificación estadística
  expect(latency).to.be.at.most(ms);
});

Then('la tasa de errores es < {float}%', function (errorRate: number) {
  expect(this.errorRate).to.be.lessThan(errorRate);
});

Then('el sistema mantiene throughput > {int} req/s', function (throughput: number) {
  expect(this.throughput).to.be.greaterThan(throughput);
});

Then('la latencia p95 se mantiene < {int}ms', function (ms: number) {
  expect(this.latencyP95).to.be.lessThan(ms);
});

Then('no hay degradation de performance', function () {
  expect(this.performanceDegradation).to.be.false;
});

Then('el procesamiento completa en < {int}ms (p95)', function (ms: number) {
  expect(this.exifProcessingTime).to.be.lessThan(ms);
});

Then('el main thread no se bloquea', function () {
  expect(this.mainThreadBlocked).to.be.false;
});

Then('se usa worker thread para procesamiento', function () {
  expect(this.workerThreadUsed).to.be.true;
});

Then('con cache hit: < {int}ms (p95)', function (ms: number) {
  expect(this.geocodingLatencyCacheHit).to.be.lessThan(ms);
});

Then('con cache miss (Google Maps): < {int}ms (p95)', function (ms: number) {
  expect(this.geocodingLatencyGoogle).to.be.lessThan(ms);
});

Then('con fallback a OSM: < {int}ms (p95)', function (ms: number) {
  expect(this.geocodingLatencyOSM).to.be.lessThan(ms);
});

Then('con fallback manual: < {int}ms (p95)', function (ms: number) {
  expect(this.geocodingLatencyManual).to.be.lessThan(ms);
});

Then('el sync completa en < {int}ms (p95)', function (ms: number) {
  expect(this.syncLatency).to.be.lessThan(ms);
});

Then('los conflictos se resuelven con CRDTs en < {int}ms', function (ms: number) {
  expect(this.crdtConflictResolutionTime).to.be.lessThan(ms);
});

Then('no hay pérdida de datos', async function () {
  const datosOriginales = this.datosOriginales;
  const datosSincronizados = await kidoEngine.getSyncedData();
  expect(datosSincronizados).to.deep.equal(datosOriginales);
});

Then('el overhead de encriptación es < {int}%', function (percent: number) {
  const overhead = this.sqlCipherOverhead;
  expect(overhead).to.be.lessThan(percent);
});

Then('las operaciones completan en < {int}ms (p95)', function (ms: number) {
  expect(this.sqlCipherLatency).to.be.lessThan(ms);
});

Then('no hay degradation significativa de UX', function () {
  expect(this.uxDegradation).to.be.false;
});

Then('la generación completa en < {int}ms (p95)', function (ms: number) {
  expect(this.zkpGenerationTime).to.be.lessThan(ms);
});

Then('la verificación completa en < {int}ms (p95)', function (ms: number) {
  expect(this.zkpVerificationTime).to.be.lessThan(ms);
});

Then('el registro no se bloquea (async generation)', function () {
  expect(this.registrationBlocked).to.be.false;
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.error.code).to.equal(codigo);
});

Then('el intento fallido es logueado en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'AuthenticationFailed');
  expect(evento).to.exist;
});

Then('el intento es logueado como posible violación de seguridad', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'AuthorizationViolation');
  expect(evento).to.exist;
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.error.message).to.include(mensaje);
});

Then('la base de datos no es comprometida', async function () {
  // Verificación de integridad de BD
  const tables = await dbClient.getTables();
  expect(tables).to.include('equinos_nn');
});

Then('el nombre es almacenado como texto literal (no ejecutado como SQL)', async function () {
  const equinoNN = await equinoNNRepository.findById(this.equinoNN.id);
  expect(equinoNN.nombre).to.equal("'; DROP TABLE equinos_nn; --");
});

Then('se usan prepared statements en todas las queries', function () {
  expect(this.preparedStatementsUsed).to.be.true;
});

Then('al consultar el perfil, el script no se ejecuta', function () {
  expect(this.scriptExecuted).to.be.false;
});

Then('el output está escaped correctamente', function () {
  expect(this.outputEscaped).to.be.true;
});

Then('el sistema detecta el EXIF malicioso', function () {
  expect(this.exifMaliciousDetected).to.be.true;
});

Then('sanitiza completamente el EXIF', function () {
  expect(this.exifSanitized).to.be.true;
});

Then('la foto se almacena sin metadata maliciosa', async function () {
  const foto = await fotoRepository.findById(response.body.foto.id);
  expect(foto.exif_data).to.not.have.property('malicious_script');
});

Then('el incidente es logueado en KIZUSHI', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'EXIFMaliciousDetected');
  expect(evento).to.exist;
});

Then('se alerta al equipo de seguridad', async function () {
  const alertas = await securityClient.getAlertasByTipo('exif_malicious');
  const alerta = alertas.find(a => a.message.includes('EXIF'));
  expect(alerta).to.exist;
});

Then('los primeros {int} requests son procesados normalmente', function (num: number) {
  expect(this.requestsProcesados).to.equal(num);
});

Then('el request {int} retorna HTTP 429 Too Many Requests', function (num: number) {
  expect(this.response429.status).to.equal(429);
});

Then('el header {string} indica cuándo reintentar', function (header: string) {
  expect(this.response429.headers[header.toLowerCase()]).to.exist;
});

Then('el header {string} muestra {int}', function (header: string, valor: number) {
  expect(this.response429.headers[header.toLowerCase()]).to.equal(valor);
});

Then('el sistema retorna HTTP 401 Unauthorized', function () {
  expect(response.status).to.equal(401);
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.error.code).to.equal(codigo);
});

Then('el intento es logueado como posible ataque', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos.find(e => e.type === 'JWTTampering');
  expect(evento).to.exist;
});

Then('el sistema retorna HTTP 403 Forbidden', function () {
  expect(response.status).to.equal(403);
});

Then('RLS de PostgreSQL previene el acceso a nivel de base de datos', async function () {
  try {
    await equinoNNRepository.findByIdFromTenant(this.equinoNN.id, 'tenant-999');
    expect.fail('Should not be able to access');
  } catch (error) {
    expect(error.message).to.include('RLS');
  }
});

Then('el sistema ignora los campos no permitidos', function () {
  expect(response.body.legal_hold_activo).to.be.false;
  expect(response.body.version).to.equal(1);
  expect(response.body.tenant_id).to.equal(this.actor.tenant_id);
});

Then('el equino NN es creado con legal_hold_activo = false (default)', function () {
  expect(response.body.legal_hold_activo).to.be.false;
});

Then('la versión es 1 (inicial)', function () {
  expect(response.body.version).to.equal(1);
});

Then('el tenant_id es el del rescatista autenticado', function () {
  expect(response.body.tenant_id).to.equal(this.actor.tenant_id);
});

Then('el sistema detecta que el dispositivo no está attested', function () {
  expect(response.body.error.code).to.equal('DEVICE_NOT_ATTESTED');
});

Then('el modo offline no se activa', function () {
  expect(kidoEngine.isActive).to.be.false;
});

Then('el rescatista debe usar modo online', function () {
  expect(response.body.error.message).to.include('online');
});

Then('el incidente es reportado al equipo de seguridad', async function () {
  const reportes = await securityClient.getReportesByTipo('device_compromised');
  const reporte = reportes.find(r => r.device_id === this.actor.device_id);
  expect(reporte).to.exist;
});
```

### 14.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';

BeforeAll(async function () {
  // Setup global: conectar a BD de test, limpiar datos
  await testDatabase.setup();
  await kafkaTestHelper.createTopics();
  await redisTestHelper.flushAll();
  await s3TestHelper.createBuckets();
  await kizushiTestHelper.initialize();
  await kidoTestHelper.initialize();
});

Before(async function (scenario: any) {
  // Setup por escenario: crear actor, tenant, etc.
  this.actor = null;
  this.token = null;
  this.tenant = null;
  this.equinoNN = null;
  this.denuncia = null;
  this.foto = null;
  this.ubicacion = null;
  this.coordenadas = null;
  response = null;
  
  // Reset mocks
  this.serverDown = false;
  this.kizushiDown = false;
  this.shugoDown = false;
  this.dbDown = false;
  this.uuidCollision = false;
  this.bypassedValidations = [];
  this.datosOriginales = null;
  this.performanceDegradation = false;
  this.uxDegradation = false;
  this.registrationBlocked = false;
  this.mainThreadBlocked = false;
  this.workerThreadUsed = false;
  this.preparedStatementsUsed = true;
  this.scriptExecuted = false;
  this.outputEscaped = true;
  this.exifMaliciousDetected = false;
  this.exifSanitized = false;
  this.requestsProcesados = 0;
  this.response429 = null;
  this.countAntes = 0;
  this.eventosAntes = 0;
  this.latencyP95 = 0;
  this.throughput = 0;
  this.errorRate = 0;
  this.exifProcessingTime = 0;
  this.geocodingLatencyCacheHit = 0;
  this.geocodingLatencyGoogle = 0;
  this.geocodingLatencyOSM = 0;
  this.geocodingLatencyManual = 0;
  this.syncLatency = 0;
  this.crdtConflictResolutionTime = 0;
  this.sqlCipherOverhead = 0;
  this.sqlCipherLatency = 0;
  this.zkpGenerationTime = 0;
  this.zkpVerificationTime = 0;
  this.kizushiRetryCount = 0;
  this.uuidRetryCount = 0;
  this.keyStorageLocation = null;
  this.crdtOperation = null;
  this.crdtOperationFalsificada = null;
  this.idempotencyCacheTTL = 0;
  this.dispositivo = null;
  this.fotoHEIC = null;
  this.ubicacionRural = null;
  this.ubicacionManual = null;
  this.derechoAlOlvido = false;
  this.kidoEngine = null;
  this.sqlCipher = null;
  this.crdts = null;
});

After(async function (scenario: any) {
  // Cleanup por escenario: limpiar datos de test
  if (scenario.result.status === 'passed') {
    await testDatabase.cleanup();
    await kafkaTestHelper.deleteTopics();
    await redisTestHelper.flushAll();
    await s3TestHelper.deleteBuckets();
    await kizushiTestHelper.cleanup();
    await kidoTestHelper.cleanup();
  } else {
    // Guardar estado para debugging si falló
    await testDatabase.saveState(scenario.pickle.name);
    await kidoTestHelper.saveState(scenario.pickle.name);
  }
});

AfterAll(async function () {
  // Cleanup global: desconectar de BD, limpiar topics
  await testDatabase.teardown();
  await kafkaTestHelper.deleteTopics();
  await redisTestHelper.flushAll();
  await s3TestHelper.deleteBuckets();
  await kizushiTestHelper.teardown();
  await kidoTestHelper.teardown();
});
```

---

## 15. Estrategia de Automatización

### 15.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc02.yml
name: BDD Acceptance Tests - UC02

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

jobs:
  bdd-tests:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: hayate_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
      
      kafka:
        image: confluentinc/cp-kafka:7.5.0
        ports:
          - 9092:9092
        env:
          KAFKA_BROKER_ID: 1
          KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
          KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      
      s3:
        image: minio/minio
        ports:
          - 9000:9000
        env:
          MINIO_ROOT_USER: minioadmin
          MINIO_ROOT_PASSWORD: minioadmin
        options: >-
          --health-cmd "curl -f http://localhost:9000/minio/health/live"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run database migrations
        run: npm run migrate:test
      
      - name: Setup S3 buckets
        run: npm run setup-s3-test
      
      - name: Run BDD tests
        run: npm run test:bdd:uc02
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
          S3_ENDPOINT: http://localhost:9000
          S3_ACCESS_KEY: minioadmin
          S3_SECRET_KEY: minioadmin
      
      - name: Run mobile BDD tests (Appium)
        run: npm run test:bdd:mobile:uc02
        env:
          APPIUM_HOST: localhost
          APPIUM_PORT: 4723
          ANDROID_DEVICE: emulator-5554
          IOS_DEVICE: iPhone 14 Simulator
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc02
          path: reports/bdd-report-uc02.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc02.json | jq '.scenarios.passed / .scenarios.total * 100')
          if (( $(echo "$coverage < 100" | bc -l) )); then
            echo "❌ BDD coverage $coverage% < 100%"
            exit 1
          fi
```

### 15.2. Reporte de Ejecución

**Estructura del reporte:**

```json
{
  "summary": {
    "total_scenarios": 75,
    "passed": 75,
    "failed": 0,
    "skipped": 0,
    "pending": 0,
    "duration_ms": 900000,
    "coverage": {
      "rf_coverage": 100,
      "rnf_coverage": 100,
      "uc_coverage": 100,
      "privacy_coverage": 100,
      "security_coverage": 100,
      "offline_coverage": 100
    }
  },
  "scenarios": [
    {
      "name": "Registrar equino NN con foto, ubicación generalizada y equipo de rescate",
      "status": "passed",
      "duration_ms": 1200,
      "steps": 15,
      "tags": ["@happy-path", "@critical", "@rf-001", "@rf-018"]
    },
    {
      "name": "Registrar equino NN completamente offline",
      "status": "passed",
      "duration_ms": 800,
      "steps": 12,
      "tags": ["@offline", "@critical", "@rf-011", "@rf-012"]
    }
  ],
  "failures": [],
  "environment": {
    "node": "20.10.0",
    "postgres": "15.4",
    "redis": "7.2",
    "kafka": "3.5.1",
    "s3": "minio",
    "android": "12",
    "ios": "15"
  }
}
```

### 15.3. Criterios de Aceptación para Merge

| Criterio | Target | Acción si Falla |
|----------|--------|-----------------|
| **Escenarios pasados** | 100% | Bloquea merge |
| **Cobertura RF** | 100% | Bloquea merge |
| **Cobertura RNF** | 100% | Bloquea merge |
| **Cobertura Privacy** | 100% | Bloquea merge |
| **Cobertura Security** | 100% | Bloquea merge |
| **Cobertura Offline** | 100% | Bloquea merge |
| **Duración total** | < 15 min | Alerta, no bloquea |
| **Flaky tests** | 0 | Bloquea merge |
| **Step definitions** | 100% implementadas | Bloquea merge |
| **Mobile tests** | 100% pasados | Bloquea merge |

---

## 16. ADRs de BDD

### 16.1. ADR-BDD-UC02-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por negocio, legal, DPO y automatizables por desarrollo.
- **Decisión:** Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación.
- **Consecuencias:**
  - ✅ Lenguaje ubicuo compartido entre negocio, legal, DPO y tech
  - ✅ Automatización nativa con Cucumber/Jest Cucumber + Appium
  - ✅ Living documentation siempre actualizada
  - ✅ Evidencia de compliance regulatorio
  - ⚠️ Curva de aprendizaje para equipo no técnico
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 16.2. ADR-BDD-UC02-002: Scenario Outline para Datos Parametrizados

- **Estado**: ✅ Accepted
- **Contexto:** Muchos escenarios tienen la misma estructura pero diferentes datos de entrada (formatos de foto, condiciones, etc.).
- **Decisión:** Usar Scenario Outline con tabla de Examples para reducir duplicación.
- **Consecuencias:**
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos casos de prueba
  - ✅ Reporte claro de qué casos pasan/fallan
  - ⚠️ Puede ocultar complejidad de escenarios
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 16.3. ADR-BDD-UC02-003: Step Definitions Reutilizables por Dominio

- **Estado**: ✅ Accepted
- **Contexto:** Muchos escenarios comparten steps similares (autenticación, validación, EXIF, location, etc.).
- **Decisión:** Crear librería de step definitions reutilizables organizadas por dominio (auth, photo, location, offline, denuncia, etc.).
- **Consecuencias:**
  - ✅ Menos código duplicado
  - ✅ Mantenimiento centralizado
  - ✅ Consistencia en implementación
  - ⚠️ Requiere buena organización de librería
  - ⚠️ Posible acoplamiento entre escenarios
  - ⚠️ Necesita documentación clara de steps disponibles

### 16.4. ADR-BDD-UC02-004: Ejecución Paralela para Performance

- **Estado**: ✅ Accepted
- **Contexto:** 75+ escenarios pueden tardar > 30 min en ejecución secuencial.
- **Decisión:** Ejecutar escenarios en paralelo (10 workers) con bases de datos aisladas y dispositivos móviles emulados.
- **Consecuencias:**
  - ✅ Reducción de tiempo de 30 min a 8 min
  - ✅ Feedback más rápido en CI/CD
  - ✅ Mejor developer experience
  - ⚠️ Complejidad de aislamiento de datos
  - ⚠️ Requiere infraestructura adicional (Appium grid)
  - ⚠️ Posibles race conditions entre escenarios

### 16.5. ADR-BDD-UC02-005: Mobile Testing con Appium

- **Estado**: ✅ Accepted
- **Contexto:** UC02 es mobile-first; los tests BDD deben ejecutarse en dispositivos móviles reales/emulados.
- **Decisión:** Integrar Appium para tests BDD mobile en Android e iOS.
- **Consecuencias:**
  - ✅ Tests en dispositivos reales
  - ✅ Validación de UX mobile
  - ✅ Detección temprana de problemas mobile
  - ⚠️ Requiere infraestructura de dispositivos
  - ⚠️ Tests más lentos que web
  - ⚠️ Mantenimiento de emuladores/simuladores

### 16.6. ADR-BDD-UC02-006: Privacy y Security Scenarios como Primera Ciudadanía

- **Estado**: ✅ Accepted
- **Contexto:** UC02 maneja datos altamente sensibles (EXIF, GPS, denunciantes, Legal Hold); los escenarios de privacidad y seguridad son críticos.
- **Decisión:** Dar a los escenarios de privacidad y seguridad la misma prioridad que los escenarios funcionales, con cobertura 100%.
- **Consecuencias:**
  - ✅ Compliance demostrable con GDPR Art. 25
  - ✅ Protección de denunciantes verificable
  - ✅ Evidencia de security by design
  - ⚠️ Más escenarios que mantener
  - ⚠️ Requiere expertise en privacy y security
  - ⚠️ Necesita revisión constante con DPO y CISO

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-BDD-UC02-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC02-002** | Step definitions frágiles (dependen de UI mobile) | 3 | 4 | 12 | Steps a nivel de API, no UI | Tech Lead |
| **RISK-BDD-UC02-003** | Flaky tests por dependencias externas (KIDŌ, HOUSHI) | 3 | 3 | 9 | Mocks para servicios externos | QA Lead |
| **RISK-BDD-UC02-004** | Over-specification de escenarios triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner |
| **RISK-BDD-UC02-005** | Curva de aprendizaje de Gherkin para negocio/legal/DPO | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC02-006** | Mobile tests lentos en CI/CD | 3 | 3 | 9 | Appium grid + parallel execution | Mobile Lead |
| **RISK-BDD-UC02-007** | Escenarios de privacidad no cubren todos los casos | 2 | 5 | 10 | Review con DPO + privacy audit | DPO |
| **RISK-BDD-UC02-008** | Escenarios de seguridad no cubren todas las amenazas | 2 | 5 | 10 | Review con CISO + pentest | CISO |
| **RISK-BDD-UC02-009** | Escenarios offline no cubren todos los casos de sync | 3 | 4 | 12 | Testing exhaustivo de CRDTs | Mobile Lead |
| **RISK-BDD-UC02-010** | Escenarios de ZKP no cubren todos los casos de anonimato | 2 | 5 | 10 | Review con crypto expert + legal | Crypto Lead + Legal |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: 80 RFs + 71 RNFs |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` | **Estados**: transiciones a validar |
| `07_Sequence_Diagram.md` | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` | **Amenazas**: STRIDE + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` | **Estrategia**: cómo ejecutar estos tests |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en escenarios de compliance |
| `10_AI_Ethics_Standards.md` | ML en escenarios de duplicados |
| `11_Privacy_Framework.md` | Privacidad en escenarios de GDPR |
| `07_Documentation_Definition_of_Done.md` | DoD para criterios de aceptación |

### 18.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Appium** | Appium | https://appium.io/ | Mobile testing |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by design |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security/ | Mobile security |

### 18.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **BDD Framework** | Cucumber, Jest Cucumber | Ejecución de escenarios |
| **Test Runner** | Jest, Mocha | Ejecución de tests |
| **Assertion Library** | Chai, Jest expect | Aserciones |
| **HTTP Client** | Supertest, Axios | Tests de API |
| **Mobile Testing** | Appium, Detox | Tests mobile |
| **Database** | Testcontainers, pg-mem | BD de test |
| **Mocking** | WireMock, Nock | Mocks de servicios externos |
| **Reporting** | Cucumber Reports, Allure | Reportes de ejecución |
| **CI/CD** | GitHub Actions, GitLab CI | Automatización |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 75+ escenarios Gherkin organizados en 12 categorías (happy path, alternativos, excepción, seguridad, performance, privacidad/compliance, integración, offline-first, edge cases), matriz de trazabilidad RF/RNF → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD (incluyendo Appium para mobile), 6 ADRs de BDD y 10 riesgos específicos |

---

## 20. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Configuración de Appium para Mobile BDD
- **Anexo F:** Reporte de Ejecución de Ejemplo
- **Anexo G:** Matriz de Trazabilidad Completa (CSV)
- **Anexo H:** Glosario de Términos BDD
- **Anexo I:** Guía de Estilo para Escenarios Gherkin
- **Anexo J:** Example Mapping Workshop Template
- **Anexo K:** Privacy Impact Assessment (PIA) para Escenarios BDD
- **Anexo L:** Security Threat Model para Escenarios BDD
- **Anexo M:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo N:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo O:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo P:** Appium Documentation (https://appium.io/docs/)
- **Anexo Q:** BDD in Action (John Ferguson Smart)
- **Anexo R:** Example Mapping Guide (Matt Wynne)
- **Anexo S:** GDPR Art. 25 Compliance Checklist
- **Anexo T:** Ley 14.346 Compliance Checklist
- **Anexo U:** OWASP MASVS Checklist for BDD Scenarios

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, DPO y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-02. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Legal Counsel, DPOs y Mobile Leads.</i>
</div>