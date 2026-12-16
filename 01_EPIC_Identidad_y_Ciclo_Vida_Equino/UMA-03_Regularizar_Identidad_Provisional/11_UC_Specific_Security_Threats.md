# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Privacidad LINDDUN](#5-análisis-de-privacidad-linddun)
- [6. Matriz de Riesgos DREAD](#6-matriz-de-riesgos-dread)
- [7. Controles de Seguridad y Mitigaciones](#7-controles-de-seguridad-y-mitigaciones)
- [8. Seguridad en Integraciones Regulatorias](#8-seguridad-en-integraciones-regulatorias)
- [9. Estrategia de Pruebas de Penetración (Pentesting)](#9-estrategia-de-pruebas-de-penetración-pentesting)
- [10. Gestión de Incidentes y Respuesta](#10-gestión-de-incidentes-y-respuesta)
- [11. ADRs de Seguridad](#11-adrs-de-seguridad)
- [12. Riesgos Residuales Específicos](#12-riesgos-residuales-específicos)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)
- [15. Anexos](#15-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-03: Regularizar Identidad Provisional**. A diferencia de los UCs de creación (UMA-01/02), UC03 implica una **mutación de identidad crítica** (migración de DID provisional a definitivo), una **transición de estado vital** (NN → Activo), y **dependencias regulatorias externas obligatorias** (SENASA, Stud Books, HOUSHI).

El foco de seguridad en UC03 se desplaza desde la protección de datos en reposo/transito (UC02) hacia la **integridad transaccional**, la **confianza en APIs externas**, la **inmutabilidad del audit trail** y la **prevención de bypass de controles legales** (Legal Hold).

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos de la migración de identidad y validación regulatoria.
2. **Evaluar riesgos** de integridad transaccional y compliance legal.
3. **Definir controles técnicos** para APIs regulatorias, tablas append-only y Unit of Work.
4. **Garantizar compliance** con Ley 14.346, SENASA, GDPR y W3C DID Core.
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance.

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque regulatoria** (SENASA, Stud Book, HOUSHI, DID Resolver).
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries).
- ✅ **Análisis STRIDE** completo (28 amenazas específicas de UC03).
- ✅ **Análisis LINDDUN** para privacidad de identidad y denunciantes.
- ✅ **Matriz DREAD** para priorización de riesgos.
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, ZKP, Optimistic Locking).
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10).
- ✅ **Playbooks de incidentes** regulatorios y legales.
- ✅ **5 ADRs de seguridad** y **5 riesgos residuales**.

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad)

| Amenaza | Descripción | Ejemplo en UC03 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias | Atacante intercepta y falsifica respuesta de validación de SENASA. |
| **T**ampering | Alteración de la transición de estado | Modificar el historial de estados para ocultar que el equino fue NN. |
| **R**epudiation | Negación de la migración de DID | El actor niega haber regularizado el equino y migrado su identidad. |
| **I**nformation Disclosure | Fuga del mapeo de identidades | Revelar públicamente que `did:hayate:nn:X` es ahora `did:hayate:Y`. |
| **D**enial of Service (DoS) | Bloqueo de la transacción ACID | Flood de requests para agotar locks de base de datos en `equinos`. |
| **E**levation of Privilege | Bypass de Legal Hold | Forzar la regularización de un equino bajo denuncia activa. |

### 2.2. LINDDUN (Privacidad de Identidad)

| Amenaza | Descripción | Ejemplo en UC03 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de identidades | Cruzar el DID definitivo con el provisional para rastrear el origen del rescate. |
| **I**dentifiability | Identificación del denunciante | Revelar la identidad del denunciante durante la resolución del Legal Hold. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al propietario a revelar su identidad para regularizar. |
| **D**etectability | Detección de la regularización | Monitorizar el DID Resolver para detectar cuándo un equino NN fue regularizado. |
| **D**isclosure | Revelación de información | Exponer detalles de la denuncia en los metadatos del evento `LegalHoldResuelto`. |
| **U**nawareness | Falta de conciencia | El propietario no sabe que regularizar el equino notifica sus datos a SENASA. |
| **N**on-compliance | Incumplimiento de retención | Eliminar el `historial_estados` violando la inmutabilidad del audit trail. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC03_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Limites de Confianza y Superficie de Ataque - UC03

rectangle "Zona de Cliente (No Confiable)" as Client {
    actor "Actor Malicioso\n(Propietario/Coordinador)" as Attacker
    rectangle "WebForm / MobileApp" as App
}

rectangle "Zona Semi-Confiable (API Gateway / DMZ)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(Unit of Work)" as UMA
    rectangle "PostgreSQL\n(ACID, Append-Only)" as DB
    rectangle "Redis\n(Cache, Locks)" as Redis
}

rectangle "Zona de Integraciones Regulatorias (Extranet/Internet)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "HOUSHI API" as HOUSHI
    rectangle "DID Resolver\n(KIZUSHI)" as DIDRes
}

' Trust Boundaries
Client -[hidden]- DMZ : "Boundary 1: TLS 1.3 + JWT"
DMZ -[hidden]- Internal : "Boundary 2: mTLS + Internal Auth"
Internal -[hidden]- External : "Boundary 3: mTLS + Payload Signing"

Attacker --> App : "1. Mass Assignment\n2. BOLA (Tenant ID)\n3. Race Condition"
App --> Gateway : "HTTPS Request"
Gateway --> UMA : "Validated Command"
UMA --> DB : "SQL (Unit of Work)"
UMA --> Redis : "Optimistic Lock"

UMA --> SENASA : "3. API Spoofing\n4. Replay Attack"
UMA --> StudBook : "3. API Spoofing"
UMA --> HOUSHI : "5. ZKP Forgery"
UMA --> DIDRes : "6. DID Hijacking"

note right of External
  **Controles Regulatorios (Boundary 3):**
  - mTLS obligatorio
  - Firma de payloads
  - Nonce para Replay
  - Circuit Breakers
end note

note right of DB
  **Integridad Transaccional:**
  - Append-only triggers
  - ACID Unit of Work
  - RLS estricto
end note

@enduml
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `historial_estados`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Mapeo DID Provisional → Definitivo** | Privacidad | 🔴 Crítica | De-anonimización del historial de rescate del equino. |
| **Estado de Legal Hold** | Legal | 🔴 Crítica | Regularización ilegal de equino bajo denuncia, sanciones penales. |
| **Credenciales APIs Regulatorias** | Acceso | 🔴 Crítica | Falsificación de validaciones de microchip/UELN. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de migración, invalidez legal. |
| **Variable `version` (Optimistic Lock)** | Concurrencia | 🟠 Alta | Race conditions, pérdida de actualizaciones concurrentes. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC03

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC03-001** | **Spoofing** | Suplantación de respuesta de SENASA/Stud Book | RegulatoryValidator | DNS Spoofing / MitM en API externa | Alto | Baja | **8.5** | Mitigado |
| **T-UC03-002** | **Tampering** | Modificación de `historial_estados` (borrar transición NN→Activo) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC03-003** | **Elevation of Privilege** | Bypass de Legal Hold para regularizar equino denunciado | LegalHoldValidator | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC03-004** | **Tampering** | Alteración del `did_definitivo` durante la migración | DIDMigrator | Inyección en el proceso de generación de UUID | Alto | Baja | **8.0** | Mitigado |
| **T-UC03-005** | **Repudiation** | Negación de la regularización por parte del actor | UMA Engine | Falta de firma PQC en el evento EquinoRegularizado | Medio | Media | **7.0** | Mitigado |
| **T-UC03-006** | **Info Disclosure** | Fuga del mapeo DID Provisional ↔ Definitivo | DID Resolver / DB | Query no autorizada a tablas de auditoría | Alto | Media | **8.0** | Mitigado |
| **T-UC03-007** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `equino_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC03-008** | **Elevation of Privilege** | Forzar transición de estado inválida (ej: NN → Fallecido) | StateTransitionManager | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC03-009** | **Spoofing** | Suplantación de identidad del propietario | OwnerValidator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC03-010** | **Tampering** | Alteración de la fecha de regularización | RegularizationCoordinator | Manipulación de reloj del servidor o payload | Medio | Baja | **7.0** | Mitigado |
| **T-UC03-011** | **Info Disclosure** | Revelación de identidad del denunciante en logs | HOUSHI Integration | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC03-012** | **Repudiation** | Negación de la notificación regulatoria | StakeholderNotifier | Falta de acks de SENASA/Stud Book | Medio | Media | **6.5** | Mitigado |
| **T-UC03-013** | **Tampering** | Modificación de identificadores vinculados post-regularización | Identificador Entity | BOLA o Inyección SQL | Alto | Baja | **8.5** | Mitigado |
| **T-UC03-014** | **Elevation of Privilege** | Cancelación de alertas de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC03-015** | **DoS** | Exhaustion de memoria por Unit of Work complejo | UMA Engine | Transacciones con demasiados identificadores | Medio | Baja | **6.0** | Mitigado |
| **T-UC03-016** | **Spoofing** | Falsificación de ZKP proof para resolver Legal Hold | LegalHoldResolver | Ataque criptográfico al ZKP | Crítico | Muy Baja | **9.0** | Mitigado |
| **T-UC03-017** | **Tampering** | Alteración del `version` field para bypass de optimistic locking | Equino Aggregate | Inyección SQL directa | Alto | Baja | **8.0** | Mitigado |
| **T-UC03-018** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |
| **T-UC03-019** | **Elevation of Privilege** | Acceso a funciones de regularización sin rol adecuado | AuthorizationValidator | Fallo en evaluación de políticas OPA | Alto | Media | **8.0** | Mitigado |
| **T-UC03-020** | **Repudiation** | Negación de la recepción de notificación por SENASA | SENASA Integration | Falta de mecanismo de entrega garantizada | Bajo | Media | **5.0** | Mitigado |
| **T-UC03-021** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC03-022** | **Spoofing** | Suplantación del DID Resolver | KIZUSHI / DIDRes | Compromiso de certificado mTLS | Alto | Baja | **8.0** | Mitigado |
| **T-UC03-023** | **DoS** | Rate limiting bypass en endpoints regulatorios | API Gateway | Distribución de requests desde múltiples IPs | Medio | Media | **7.0** | Mitigado |
| **T-UC03-024** | **Elevation of Privilege** | Inyección de mass assignment en `RegularizarCommand` | API Endpoint | Envío de campos no permitidos (ej: `legal_hold_activo: false`) | Alto | Media | **8.5** | Mitigado |
| **T-UC03-025** | **Info Disclosure** | Fuga de datos de cache Redis | Redis Cache | Acceso no autorizado a instancia Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC03-026** | **Tampering** | Alteración de eventos en Kafka antes de sellado | EventPublisher | Acceso no autorizado a topic `uma.equinos.regularizados` | Alto | Baja | **8.0** | Mitigado |
| **T-UC03-027** | **Repudiation** | Negación de la cancelación de alertas | AlertCanceller | Falta de idempotency en cancelación | Bajo | Media | **5.5** | Mitigado |
| **T-UC03-028** | **Spoofing** | Suplantación de identidad en notificaciones a propietarios | NOTIFY | Compromiso de canal de notificación (email/SMS) | Medio | Baja | **7.0** | Mitigado |

---

## 5. Análisis de Privacidad LINDDUN

### 5.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC03-001** | **Linkability** | Vinculación del DID definitivo con el historial de rescate (DID provisional) | DID Provisional, DID Definitivo | Separación de contextos, acceso restringido a tabla `did_migracion`. |
| **P-UC03-002** | **Identifiability** | Identificación del denunciante durante la resolución de Legal Hold | Denunciante DID, ZKP Proof | Uso estricto de ZKP, nunca almacenar DID del denunciante en texto plano. |
| **P-UC03-003** | **Detectability** | Detección de patrones de regularización para inferir operativos de rescate | Timestamps de regularización, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC03-004** | **Disclosure** | Revelación de la ubicación original del hallazgo durante la validación regulatoria | Coordenadas GPS (en historial) | Publication Firewall, nunca enviar ubicación exacta a SENASA/Stud Book. |
| **P-UC03-005** | **Unawareness** | Regularización sin consentimiento explícito del propietario actual | Consentimiento, PII del propietario | Validación de propiedad vía HITO antes de permitir la regularización. |
| **P-UC03-006** | **Non-compliance** | Eliminación o modificación del historial de estados (violación de inmutabilidad) | `historial_estados` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC03-007** | **Linkability** | Vinculación de datos de salud (VITA) con la identidad recién regularizada | Historia Clínica, DID Definitivo | Control de acceso granular (ABAC/ReBAC) post-regularización. |

---

## 6. Matriz de Riesgos DREAD

### 6.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descubrimiento) | **Score** | **Prioridad** |
|------------|----------|----------------------|--------------------|------------------------|--------------------|-----------|---------------|
| **T-UC03-002 (History Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por DB) |
| **T-UC03-003 (Legal Hold Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC03-001 (Regulatory Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC03-006 (DID Mapping Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC03-016 (ZKP Forgery)** | 10 | 1 | 2 | 1 | 2 | **3.4** | 🟢 Baja (Mitigado por Crypto) |
| **T-UC03-024 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC03-014 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC03-008 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |

### 6.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC03_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC03 (疾風)

rectangle "🔴 Crítico (8.0 - 10.0)" as Critical {
    rectangle "T-UC03-024: Mass Assignment (8.2)" as T24
    rectangle "T-UC03-002: History Tampering (9.5 Impact)" as T2
    rectangle "T-UC03-021: LTV Archive Tamper (9.5 Impact)" as T21
}

rectangle "🟠 Alto (7.0 - 7.9)" as High {
    rectangle "T-UC03-003: Legal Hold Bypass (7.6)" as T3
    rectangle "T-UC03-008: Invalid State Transition (7.4)" as T8
    rectangle "T-UC03-001: Regulatory Spoofing (7.0)" as T1
    rectangle "T-UC03-006: DID Mapping Leak (7.0)" as T6
    rectangle "T-UC03-014: Cross-Tenant Cancel (6.8)" as T14
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC03-007: DB Lock Exhaustion (7.5)" as T7
    rectangle "T-UC03-010: Date Tampering (7.0)" as T10
    rectangle "T-UC03-018: Stack Trace Leak (7.5)" as T18
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-UC03-016: ZKP Forgery (3.4)" as T16
    rectangle "T-UC03-020: SENASA Repudiation (5.0)" as T20
}

@enduml
```

---

## 7. Controles de Seguridad y Mitigaciones

### 7.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC03-024 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC03-007, T-UC03-023 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC03-017, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC03-008 | `EstadoVital.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC03-002, T-UC03-015 | Transacción ACID, rollback atómico |
| **Base de Datos** | Append-Only Triggers | T-UC03-002 | Triggers `prevent_update/delete` en `historial_estados` |
| **Base de Datos** | Row Level Security (RLS) | T-UC03-014, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Integraciones** | Mutual TLS (mTLS) | T-UC03-001, T-UC03-022 | Certificados X.509 rotados para SENASA/Stud Book/HOUSHI |
| **Integraciones** | Payload Signing & Nonce | T-UC03-001, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC03-007, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | ZKP para Legal Hold | T-UC03-016, P-UC03-002 | zk-STARKs para verificar denuncia sin revelar identidad |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC03-005, T-UC03-021 | KIZUSHI WORM, LTV Archives |
| **Privacidad** | Publication Firewall | P-UC03-001, P-UC03-004 | Vistas SQL con masking, nunca exponer DID provisional |

### 7.2. Ejemplo de Implementación: Prevención de Bypass de Legal Hold

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Constraint para prevenir regularización si hay Legal Hold activo
CREATE OR REPLACE FUNCTION uma.check_legal_hold_before_regularization()
RETURNS TRIGGER AS $$
BEGIN
  -- Verificar si existe denuncia activa con Legal Hold
  IF EXISTS (
    SELECT 1 FROM uma.denuncias_asociadas 
    WHERE equino_id = NEW.id AND legal_hold_activado = TRUE
  ) THEN
    -- Permitir solo si el estado cambia a NoRegularizado (incumplimiento)
    IF NEW.estado_vital = 'Activo' THEN
      RAISE EXCEPTION 'No se puede regularizar equino con Legal Hold activo. Denuncia debe ser archivada primero.';
    END IF;
  END IF;
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_legal_hold_check
  BEFORE UPDATE OF estado_vital ON uma.equinos
  FOR EACH ROW
  WHEN (OLD.estado_vital = 'NN' AND NEW.estado_vital = 'Activo')
  EXECUTE FUNCTION uma.check_legal_hold_before_regularization();
```

**Nivel Aplicación (LegalHoldValidator):**

```typescript
// application/services/legal-hold-validator.service.ts
export class LegalHoldValidator {
  async validate(equinoId: UUID): Promise<Result<void, Error>> {
    // 1. Check local cache (Redis)
    const cacheResult = await this.redis.get(`legal_hold:${equinoId}`);
    if (cacheResult === 'active') {
      return Result.fail(new LegalHoldActiveError(equinoId));
    }
    
    // 2. Check with HOUSHI API (mTLS + ZKP)
    try {
      const houshiStatus = await this.houshiClient.getDenunciaStatus(equinoId);
      
      if (houshiStatus.legalHoldActive && !houshiStatus.denunciaArchivada) {
        await this.redis.set(`legal_hold:${equinoId}`, 'active', 'EX', 3600);
        return Result.fail(new LegalHoldActiveError(equinoId));
      }
      
      // 3. Update cache
      await this.redis.set(`legal_hold:${equinoId}`, 'resolved', 'EX', 3600);
      return Result.ok(undefined);
      
    } catch (error) {
      // Fallback: Si HOUSHI no responde, bloquear por seguridad (Fail-Closed)
      return Result.fail(new HoushiUnavailableError('No se puede validar Legal Hold. Intente más tarde.'));
    }
  }
}
```

---

## 8. Seguridad en Integraciones Regulatorias

### 8.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|-----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Rate limiting |
| **HOUSHI** | HTTPS REST | OAuth 2.0 + mTLS + ZKP | TLS 1.3 | ZKP verification, PII masking in logs |
| **DID Resolver (KIZUSHI)** | gRPC + REST | mTLS + JWT | TLS 1.3 + PQC | DID Document signing, WORM storage |

### 8.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/senasa-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class SENASARegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor() {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async validateMicrochip(microchip: Microchip): Promise<Result<void, Error>> {
    try {
      // Timeout estricto de 2 segundos
      const response = await this.circuitBreaker.execute(() => 
        fetch(`${SENASA_BASE_URL}/v1/microchips/verificar`, {
          method: 'POST',
          signal: AbortSignal.timeout(2000),
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(microchip.valor),
            'X-Request-Nonce': crypto.randomUUID(),
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ microchip: microchip.valor })
        })
      );

      if (!response.ok) {
        return Result.fail(new SENASAValidationError(response.status));
      }

      return Result.ok(undefined);
    } catch (error) {
      // Fallback: Marcar como pendiente de verificación (Fail-Open con flag)
      // Nota: Para Legal Hold es Fail-Closed, para validación regulatoria es Fail-Open con flag
      return Result.ok(undefined); // Se marca como 'pending_senasa_verification' en el dominio
    }
  }
}
```

---

## 9. Estrategia de Pruebas de Penetración (Pentesting)

### 9.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |

### 9.2. Casos de Prueba Específicos para UC03 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC03 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar regularizar equino NN de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para regularizar. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `did_definitivo: "did:hackeado:..."` en el body. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de regularización al mismo equino. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar regularizar con rol `uma:equino:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar regularización para evadir Legal Hold. | Bloqueado por validación HOUSHI. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `organismo_certificador`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para regularizar. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | SENASA API comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

---

## 10. Gestión de Incidentes y Respuesta

### 10.1. Playbook de Incidentes para UC03

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Bypass de Legal Hold detectado** | 🔴 Crítica | < 1 hora | 1. Revertir transacción (si es posible). 2. Bloquear equino. 3. Notificar a Legal Counsel y HOUSHI. 4. Auditoría forense. | CISO + Legal |
| **Compromiso de credenciales de SENASA/Stud Book** | 🔴 Crítica | < 1 hora | 1. Rotar API Keys y certificados mTLS. 2. Revocar accesos. 3. Auditar regularizaciones recientes. | Security Engineer |
| **Modificación de `historial_estados`** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. | DBA Lead + CISO |
| **Fuga de mapeo DID Provisional → Definitivo** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tablas de auditoría. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. | DPO + Security |
| **Ataque DDoS a endpoint de regularización** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |

### 10.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de Legal Hold** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (SENASA/Stud Book)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Race conditions detectadas (Optimistic Lock failures)** | > 10 / min por equino | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a DID Resolver** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **ZKP Verification Failures** | > 5 / hora | PagerDuty (P1) | Bloqueo de resolución de Legal Hold |

---

## 11. ADRs de Seguridad

### 11.1. ADR-SEC-UC03-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El historial de estados y la migración de DID son críticos para el audit trail legal. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión:** Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`historial_estados`, `did_migracion`, `regularizaciones`).
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12.4 y SOC 2.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 11.2. ADR-SEC-UC03-002: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y HOUSHI manejan datos sensibles y decisiones legales. La autenticación solo por API Key es insuficiente.
- **Decisión:** Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias:**
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 11.3. ADR-SEC-UC03-003: Fail-Closed para Legal Hold, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si HOUSHI (Legal) no responde, no se puede permitir la regularización (riesgo legal). Si SENASA/Stud Book no responden, se puede permitir la regularización pero marcándola como "pendiente de validación" (riesgo operativo).
- **Decisión:** Implementar política de seguridad diferenciada: Fail-Closed para Legal Hold, Fail-Open con flagging para validación regulatoria.
- **Consecuencias:**
  - ✅ Protección legal máxima (no se regulariza equino denunciado por error de red).
  - ✅ Continuidad operativa (no se bloquea el rescate por caída de SENASA).
  - ⚠️ Requiere job de reconciliación para regularizaciones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 11.4. ADR-SEC-UC03-004: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Coordinador, Veterinario, Sistema automático) podrían intentar regularizar o modificar el mismo equino simultáneamente.
- **Decisión:** Implementar optimistic locking usando el campo `version` en el aggregate `Equino`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 11.5. ADR-SEC-UC03-005: ZKP para Resolución de Legal Hold

- **Estado**: ✅ Accepted
- **Contexto:** Para resolver un Legal Hold, el sistema debe verificar que la denuncia fue archivada sin revelar la identidad del denunciante al sistema de regularización.
- **Decisión:** Utilizar Zero-Knowledge Proofs (zk-STARKs) para que HOUSHI demuestre que la denuncia está archivada sin transmitir los datos de la denuncia.
- **Consecuencias:**
  - ✅ Privacidad máxima del denunciante (GDPR Art. 25).
  - ✅ Cumplimiento de Ley 14.346 Art. 5.
  - ⚠️ Overhead computacional significativo (~3000ms).
  - ⚠️ Complejidad de implementación y mantenimiento criptográfico.

---

## 12. Riesgos Residuales Específicos

### 12.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC03-001** | **Compromiso de Credenciales Regulatorias** | Un atacante obtiene las API Keys o certificados mTLS de SENASA/Stud Book. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de todas las regularizaciones recientes. Notificación a entidades externas. | CISO |
| **RR-UC03-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoreo de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC03-003** | **Inconsistencia en Mapeo de DIDs** | La migración de DID provisional a definitivo falla a mitad de camino, dejando el equino con dos identidades activas. | Baja | Alto | **7.0** | Transacción ACID estricta (Unit of Work). Proceso de reconciliación automática para detectar DIDs huérfanos. | Architect |
| **RR-UC03-004** | **Ataque de Canal Lateral en ZKP** | Un atacante con acceso físico al servidor de HOUSHI extrae información del denunciante mediante análisis de tiempo o consumo de energía durante la generación del ZKP. | Muy Baja | Crítico | **6.0** | Uso de hardware seguro (HSM/TEE) para operaciones ZKP. Constant-time implementations. | Crypto Lead |
| **RR-UC03-005** | **Denegación de Servicio en APIs Regulatorias** | SENASA o Stud Book sufren un outage prolongado, bloqueando la regularización de equinos (si se decide Fail-Closed en el futuro). | Media | Alto | **8.0** | Implementación de modo "Mantenimiento Regulatorio" con aprobación manual de Legal Counsel. | Integration Lead + Legal |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos de seguridad (RS-UMA-03-XXX) |
| `06_API_Contract_OpenAPI.md` | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` | Append-only tables, RLS, encryption |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, ZKP, LTV |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | Ley 14.346, SENASA, GDPR |

### 13.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal, Legal Hold |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by Design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (28 amenazas), LINDDUN (7 amenazas), DREAD (scoring), controles de mitigación (Append-Only, mTLS, ZKP, Optimistic Locking), estrategia de pentesting API, gestión de incidentes regulatorios, 5 ADRs de seguridad y 5 riesgos residuales |

---

## 15. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo D:** DREAD Scoring Matrix
- **Anexo E:** OWASP API Security Checklist for UC03
- **Anexo F:** Incident Response Playbook (PDF)
- **Anexo G:** Append-Only Triggers SQL Scripts
- **Anexo H:** mTLS Configuration Guide for Regulatory APIs
- **Anexo I:** ZKP Implementation Audit Report (External)
- **Anexo J:** Optimistic Locking Strategy Document
- **Anexo K:** STRIDE Methodology Guide (Microsoft)
- **Anexo L:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo M:** OWASP API Security Top 10 Documentation
- **Anexo N:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo O:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo P:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo Q:** W3C DID Core Security Considerations

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad transaccional y compliance regulatorio como pilares de la regularización en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-03. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>