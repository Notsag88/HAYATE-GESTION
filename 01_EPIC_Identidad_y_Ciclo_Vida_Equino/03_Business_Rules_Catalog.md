# 03_Business_Rules_Catalog — Catálogo de Reglas de Negocio del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Catálogo de Reglas de Negocio — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Domain Experts, QA Leads, Legal Counsel y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de las Reglas de Negocio](#2-principios-de-las-reglas-de-negocio)
- [3. Clasificación de Reglas](#3-clasificación-de-reglas)
- [4. Catálogo Completo de Reglas](#4-catálogo-completo-de-reglas)
- [5. Matriz de Reglas por Caso de Uso](#5-matriz-de-reglas-por-caso-de-uso)
- [6. Implementación Técnica](#6-implementación-técnica)
- [7. Gobernanza de Reglas](#7-gobernanza-de-reglas)
- [8. Métricas y Monitoreo](#8-métricas-y-monitoreo)
- [9. Casos de Uso Complejos](#9-casos-de-uso-complejos)
- [10. ADRs de Reglas de Negocio](#10-adrs-de-reglas-de-negocio)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)
- [12. Historial de Cambios](#12-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Business Rules Catalog** es el **registro canónico y exhaustivo** de todas las reglas de negocio que gobiernan el motor UMA (馬) en el ecosistema HAYATE. Define las **validaciones, cálculos, transiciones de estado, restricciones de compliance y políticas de negocio** que deben cumplirse en cada operación sobre la identidad y ciclo de vida de un equino.

### 1.2. Propósito

1. **Fuente única de verdad** para reglas de negocio del dominio UMA
2. **Contrato entre negocio y tecnología** que garantiza implementación correcta
3. **Base para testing** (unit, integration, BDD) y validación de QA
4. **Referencia para auditores** de compliance (GDPR, SENASA, FEI, Stud Books)
5. **Documentación viva** que evoluciona con el producto
6. **Facilitar onboarding** de nuevos desarrolladores y domain experts

### 1.3. Alcance

Este catálogo cubre:

- ✅ **~50 reglas de negocio** organizadas por dominio
- ✅ **Validaciones de identificadores** (DID, microchip, UELN)
- ✅ **Reglas de ciclo de vida** (transiciones de estado)
- ✅ **Reglas de genealogía** (parentesco, DNA, consanguinidad)
- ✅ **Reglas de propiedad** (transferencias, titularidad)
- ✅ **Reglas de documentos** (firmas PQC, LTV, validez legal)
- ✅ **Reglas de privacidad** (Publication Firewall, ZKP, consentimiento)
- ✅ **Reglas de compliance** (SENASA, FEI, GDPR, Ley 25.326)
- ✅ **Reglas de integración** (con otros motores)
- ✅ **Matriz de aplicación** por caso de uso

### 1.4. No Alcance

- ❌ Reglas de otros motores (VITA, RESCUE, MATCH, etc.) — tienen sus propios catálogos
- ❌ Reglas técnicas de infraestructura (ver `Integration_Guide.md`)
- ❌ Reglas de seguridad criptográfica (ver `09_Cryptographic_Standards.md`)
- ❌ Reglas de ética en IA (ver `10_AI_Ethics_Standards.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Implementa**: las reglas validan el modelo de dominio |
| `02_Equine_Lifecycle_State_Model.md` | **Valida**: las reglas controlan transiciones de estado |
| `04_Identifier_Standards.md` | **Refina**: reglas específicas de identificadores |
| `06_API_Contract_OpenAPI.md` | **Expone**: reglas como validaciones de API |
| `13_Test_Strategy_and_Acceptance.md` | **Valida**: reglas como criterios de aceptación |
| `14_Traceability_Matrix.md` | **Trazabilidad**: reglas → UCs → tests |

---

## 2. Principios de las Reglas de Negocio

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BR1** | **Explicitas y Documentadas** | Toda regla está documentada con ID único | Catálogo centralizado |
| **BR2** | **Atómicas** | Cada regla hace una sola cosa | Single Responsibility |
| **BR3** | **Validables** | Toda regla es testeable automáticamente | Tests unitarios + BDD |
| **BR4** | **Versionadas** | Las reglas evolucionan con versionado | Git + changelog |
| **BR5** | **Trazables** | Cada regla se traza a UCs y requisitos | Traceability Matrix |
| **BR6** | **Consistentes** | Sin contradicciones entre reglas | Validación cruzada |
| **BR7** | **Compliance-First** | Reglas regulatorias tienen prioridad máxima | Legal Hold |
| **BR8** | **Ejecutables** | Las reglas se implementan como código | Rule engine o código |
| **BR9** | **Auditables** | Cada evaluación de regla se registra | KIZUSHI WORM |
| **BR10** | **Modificables sin Deploy** | Reglas de negocio se pueden cambiar sin redeploy | Rule engine externo |

### 2.2. Comparación: Reglas Tradicionales vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Documentación** | En wiki o Excel | En Git, versionado |
| **Implementación** | Hardcodeada | Rule engine + código |
| **Trazabilidad** | Manual | Automática (UC → regla → test) |
| **Modificación** | Requiere deploy | Hot-reload (rule engine) |
| **Audit** | Logs básicos | KIZUSHI WORM + PQC |
| **Testing** | Manual | BDD automatizado |
| **Compliance** | Reactivo | Proactivo (reglas regulatorias primero) |

---

## 3. Clasificación de Reglas

### 3.1. Tipos de Reglas

| Tipo | Descripción | Ejemplo | Prioridad Típica |
|------|-------------|---------|------------------|
| **Validación** | Verifica que datos cumplan formato/validez | Microchip debe tener 15 dígitos | 🔴 Crítica |
| **Cálculo** | Deriva un valor a partir de otros | Calcular edad del equino | 🟡 Alta |
| **Estado** | Controla transiciones de máquina de estados | No se puede ir de Fallecido a Activo | 🔴 Crítica |
| **Negocio** | Política de negocio específica | NN debe regularizarse en 90 días | 🔴 Crítica |
| **Compliance** | Requisito regulatorio | GDPR: derecho al olvido | 🔴 Crítica |
| **Integración** | Regla para interoperar con otros sistemas | SENASA: validar microchip | 🟡 Alta |
| **Seguridad** | Control de acceso o privacidad | Publication Firewall para PII | 🔴 Crítica |
| **Calidad** | Garantiza calidad de datos | Detección de duplicados | 🟡 Alta |

### 3.2. Niveles de Prioridad

| Nivel | Emoji | Descripción | SLA de Implementación |
|-------|-------|-------------|----------------------|
| **Crítica** | 🔴 | Bloquea operación o tiene implicaciones legales | Sprint actual |
| **Alta** | 🟡 | Afecta funcionalidad clave o calidad de datos | Próximo sprint |
| **Media** | 🟢 | Mejora experiencia o previene errores futuros | Backlog priorizado |
| **Baja** | ⚪ | Nice-to-have, optimización | Backlog |

---

## 4. Catálogo Completo de Reglas

### 4.1. Dominio: Identificación (BR-UMA-001 a BR-UMA-010)

#### **BR-UMA-001: Formato de Microchip ISO 11784/11785**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo microchip debe tener exactamente 15 dígitos numéricos según estándar ISO 11784/11785 |
| **Expresión** | `microchip.matches(/^[0-9]{15}$/)` |
| **UCs afectados** | UMA-01, UMA-02, UMA-04 |
| **Fuente regulatoria** | ISO 11784/11785 |
| **Mensaje de error** | "El microchip debe tener exactamente 15 dígitos numéricos" |

**Implementación:**

```typescript
class MicrochipValidator {
  private static readonly MICROCHIP_REGEX = /^[0-9]{15}$/;
  
  public static validar(microchip: string): Result<void, Error> {
    if (!MicrochipValidator.MICROCHIP_REGEX.test(microchip)) {
      return Result.fail(new ValidationError(
        'BR-UMA-001',
        'El microchip debe tener exactamente 15 dígitos numéricos'
      ));
    }
    return Result.ok(undefined);
  }
}
```

---

#### **BR-UMA-002: Unicidad de Microchip**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | No puede existir más de un equino con el mismo microchip en el sistema |
| **Expresión** | `!repositorio.existsByMicrochip(microchip)` |
| **UCs afectados** | UMA-01, UMA-05 |
| **Fuente regulatoria** | SENASA, FEI |
| **Mensaje de error** | "Ya existe un equino registrado con este microchip" |

---

#### **BR-UMA-003: Formato de DID W3C**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo DID debe seguir el formato `did:hayate:{uuid-v4}` según W3C DID Core |
| **Expresión** | `did.matches(/^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i)` |
| **UCs afectados** | UMA-01, UMA-02, UMA-03, UMA-04 |
| **Fuente regulatoria** | W3C DID Core Specification |

---

#### **BR-UMA-004: Formato de UELN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | UELN debe tener 15 caracteres alfanuméricos en formato `[País 3][Raza 3][Número 9]` |
| **Expresión** | `ueln.matches(/^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/)` |
| **UCs afectados** | UMA-01, UMA-04, UMA-11 |
| **Fuente regulatoria** | WAHO (World Arabian Horse Organization) |

---

#### **BR-UMA-005: Verificación de Microchip con SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Todo microchip debe verificarse contra la base de datos de SENASA antes de marcarse como verificado |
| **Expresión** | `senasaAPI.verificar(microchip) === true` |
| **UCs afectados** | UMA-04, UMA-17 |
| **Fuente regulatoria** | SENASA Argentina |
| **Fallback** | Si SENASA no responde, marcar como `pendiente_verificacion` |

---

#### **BR-UMA-006: Obligatoriedad de al menos un Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo equino debe tener al menos un identificador (DID es obligatorio, microchip/UELN son opcionales inicialmente) |
| **Expresión** | `equino.identificadores.length >= 1` |
| **UCs afectados** | UMA-01, UMA-02, UMA-03 |

---

#### **BR-UMA-007: Unicidad de UELN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | No puede existir más de un equino con el mismo UELN |
| **Expresión** | `!repositorio.existsByUELN(ueln)` |
| **UCs afectados** | UMA-01, UMA-05 |
| **Fuente regulatoria** | WAHO, Stud Books internacionales |

---

#### **BR-UMA-008: Formato de Nombres y Alias**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Los nombres deben tener entre 1 y 100 caracteres, sin caracteres especiales excepto espacios, guiones y apóstrofes |
| **Expresión** | `nombre.matches(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-']{1,100}$/)` |
| **UCs afectados** | UMA-01, UMA-09 |

---

#### **BR-UMA-009: Límite de Alias por Equino**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🟢 Media |
| **Descripción** | Un equino puede tener máximo 5 alias registrados simultáneamente |
| **Expresión** | `equino.alias.length <= 5` |
| **UCs afectados** | UMA-09 |

---

#### **BR-UMA-010: Obligatoriedad de Nombre para Equinos Identificados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Todo equino en estado Activo debe tener al menos un nombre registrado |
| **Expresión** | `equino.estadoVital === ACTIVO → equino.nombres.length >= 1` |
| **UCs afectados** | UMA-01, UMA-03, UMA-18 |

---

### 4.2. Dominio: Ciclo de Vida (BR-UMA-011 a BR-UMA-020)

#### **BR-UMA-011: Transiciones de Estado Válidas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Estado |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Las transiciones de estado vital deben seguir la máquina de estados definida en `02_Equine_Lifecycle_State_Model.md` |
| **Expresión** | `EstadoVitalTransiciones.esValida(estadoActual, nuevoEstado)` |
| **UCs afectados** | UMA-18 |
| **Mensaje de error** | "Transición de estado no permitida: {estadoActual} → {nuevoEstado}" |

---

#### **BR-UMA-012: Regularización de NN en 90 Días**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo equino en estado NN debe regularizarse (identificarse completamente) dentro de los 90 días posteriores al registro |
| **Expresión** | `equino.estadoVital === NN → (Date.now() - equino.fechaRegistro) < 90 días` |
| **UCs afectados** | UMA-02, UMA-03 |
| **Acción si se viola** | Escalar a autoridades (SENASA) y notificar al santuario |
| **Fuente regulatoria** | Ley 14.346 (Bienestar Animal Argentina) |

---

#### **BR-UMA-013: Certificado Veterinario para Fallecimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Toda transición a estado Fallecido requiere certificado veterinario firmado con PQC + LTV |
| **Expresión** | `nuevoEstado === FALLECIDO → certificado.firmaPQCValida() && certificado.ltvValido()` |
| **UCs afectados** | UMA-18, UMA-20 |
| **Fuente regulatoria** | SENASA, Código Civil y Comercial |

---

#### **BR-UMA-014: Eutanasia Requiere Aprobación de AI Ethics Board**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | La eutanasia de un equino requiere aprobación del AI Ethics Board si el QoL assessment fue asistido por IA |
| **Expresión** | `causaMuerte === EUTANASIA && qolUsóIA → ethicsBoard.aprobado === true` |
| **UCs afectados** | UMA-18 |
| **Fuente regulatoria** | AI Act (UE), Ley 14.346 |

---

#### **BR-UMA-015: Irreversibilidad del Estado Fallecido**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Estado |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | El estado Fallecido es terminal; no admite transiciones salientes bajo ninguna circunstancia |
| **Expresión** | `estadoActual === FALLECIDO → reject(todas las transiciones)` |
| **UCs afectados** | UMA-18, UMA-19 |

---

#### **BR-UMA-016: Período de Prueba en Adopción**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Toda adopción debe tener un período de prueba mínimo de 30 días y máximo de 90 días |
| **Expresión** | `30 <= contrato.periodoPruebaDias <= 90` |
| **UCs afectados** | UMA-18 |
| **Fuente regulatoria** | Código Civil y Comercial (contratos) |

---

#### **BR-UMA-017: Evaluación QoL antes de Retiro**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🟡 Alta |
| **Descripción** | La transición a estado Retirado requiere evaluación geriátrica completa con QoL score documentado |
| **Expresión** | `nuevoEstado === RETIRADO → evaluacionGeriátrica.completa && qolScore !== null` |
| **UCs afectados** | UMA-18 |

---

#### **BR-UMA-018: Notificación a Propietario en Cambios de Estado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Todo cambio de estado vital debe notificarse al propietario activo dentro de las 24 horas |
| **Expresión** | `estadoCambia → NOTIFY.enviar(propietarioActivo, dentro de 24h)` |
| **UCs afectados** | UMA-18 |

---

#### **BR-UMA-019: Triage Veterinario en Rescate**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo equino en estado En_Rescate debe recibir triage veterinario dentro de las 24 horas |
| **Expresión** | `estado === EN_RESCATE → (Date.now() - estado.fechaEntrada) < 24h → triage.completado` |
| **UCs afectados** | UMA-18 |
| **Fuente regulatoria** | Ley 14.346, protocolos SENASA |

---

#### **BR-UMA-020: Archivado de Equinos Fallecidos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🟢 Media |
| **Descripción** | Los equinos fallecidos deben archivarse automáticamente después de 5 años, manteniendo trazabilidad en KIZUSHI WORM |
| **Expresión** | `estado === FALLECIDO && (Date.now() - fechaFallecimiento) > 5 años → archivar()` |
| **UCs afectados** | UMA-19, UMA-20 |

---

### 4.3. Dominio: Genealogía (BR-UMA-021 a BR-UMA-025)

#### **BR-UMA-021: Validación de Parentesco por DNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🟡 Alta |
| **Descripción** | La genealogía certificada requiere certificado de DNA emitido por laboratorio acreditado |
| **Expresión** | `genealogia.certificada → certificadoDNA.laboratorioAcreditado === true` |
| **UCs afectados** | UMA-11 |
| **Fuente regulatoria** | Stud Books internacionales |

---

#### **BR-UMA-022: Coeficiente de Consanguinidad Máximo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | El coeficiente de consanguinidad entre padre y madre no debe superar 0.25 (25%) |
| **Expresión** | `genealogia.coeficienteConsanguinidad <= 0.25` |
| **UCs afectados** | UMA-11 |
| **Fuente regulatoria** | Estándares de cría responsables |
| **Acción si se viola** | Bloquear registro de nacimiento y alertar a criador |

---

#### **BR-UMA-023: Obligatoriedad de Madre en Registro de Nacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo registro de nacimiento debe incluir al menos la madre (el padre puede ser desconocido) |
| **Expresión** | `nacimiento.madre !== null` |
| **UCs afectados** | UMA-06 |

---

#### **BR-UMA-024: Validación de Stud Book**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Los registros de Stud Book deben validarse contra el organismo oficial correspondiente (FEI, libro genealógico nacional) |
| **Expresión** | `studBook.registro → organismoOficial.validar(registro) === true` |
| **UCs afectados** | UMA-11 |
| **Fuente regulatoria** | FEI, WAHO, libros genealógicos nacionales |

---

#### **BR-UMA-025: Profundidad Máxima de Genealogía**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Calidad |
| **Prioridad** | 🟢 Media |
| **Descripción** | La genealogía registrada debe tener profundidad máxima de 5 generaciones para mantener calidad de datos |
| **Expresión** | `genealogia.profundidad <= 5` |
| **UCs afectados** | UMA-11 |

---

### 4.4. Dominio: Propiedad (BR-UMA-026 a BR-UMA-030)

#### **BR-UMA-026: Unicidad de Propietario Activo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validación |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Solo puede haber un propietario activo por equino en un momento dado |
| **Expresión** | `equino.propietarios.filter(p => p.activo).length === 1` |
| **UCs afectados** | UMA-04, UMA-13 |

---

#### **BR-UMA-027: Documento Firmado para Transferencia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Toda transferencia de propiedad requiere documento firmado con PQC + LTV por ambas partes |
| **Expresión** | `transferencia.documento.firmaPQCValida() && transferencia.documento.firmas.length === 2` |
| **UCs afectados** | UMA-04, UMA-13 |
| **Fuente regulatoria** | Código Civil y Comercial |

---

#### **BR-UMA-028: Verificación KYC/KYB del Propietario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo propietario debe pasar verificación KYC (persona física) o KYB (persona jurídica) antes de registrar propiedad |
| **Expresión** | `propietario.kycCompletado === true` |
| **UCs afectados** | UMA-04, UMA-13 |
| **Fuente regulatoria** | Ley 25.326 (protección de datos), AML/KYB |

---

#### **BR-UMA-029: Historial de Propietarios Inmutable**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | El historial de propietarios es inmutable; no se pueden modificar registros pasados, solo agregar nuevos |
| **Expresión** | `propietarioHistorial.modificar() → reject()` |
| **UCs afectados** | UMA-04, UMA-13, UMA-20 |
| **Fuente regulatoria** | GDPR Art. 5 (integridad), Ley 25.326 |

---

#### **BR-UMA-030: Notificación a Propietario Anterior**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Negocio |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Cuando se transfiere la propiedad, el propietario anterior debe ser notificado dentro de las 48 horas |
| **Expresión** | `transferencia.completada → NOTIFY.enviar(propietarioAnterior, dentro de 48h)` |
| **UCs afectados** | UMA-04, UMA-13 |

---

### 4.5. Dominio: Documentos (BR-UMA-031 a BR-UMA-035)

#### **BR-UMA-031: Firma PQC para Documentos Legales**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo documento legal (certificados, contratos, actas) debe tener firma híbrida PQC (Ed25519 + ML-DSA-65) |
| **Expresión** | `documento.tipo === LEGAL → documento.firmaPQC.clasica !== null && documento.firmaPQC.pqc !== null` |
| **UCs afectados** | UMA-05, UMA-12, UMA-13, UMA-17 |
| **Fuente regulatoria** | NIST PQC (FIPS 203, 204, 205), eIDAS 2.0 |

---

#### **BR-UMA-032: LTV para Documentos con Validez > 10 Años**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Documentos con validez legal mayor a 10 años deben tener Long-Term Validation (LTV) según RFC 3126 |
| **Expresión** | `documento.validezLegal > 10 años → documento.ltvArchiveRef !== null` |
| **UCs afectados** | UMA-17, UMA-20 |
| **Fuente regulatoria** | RFC 3126, NIST PQC |

---

#### **BR-UMA-033: Hash SHA-512 para Integridad de Documentos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Seguridad |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Todo documento almacenado debe tener hash SHA-512 para verificar integridad |
| **Expresión** | `documento.hashSHA512 === calcularSHA512(documento.contenido)` |
| **UCs afectados** | UMA-12, UMA-13, UMA-17 |

---

#### **BR-UMA-034: Sanitización de Metadatos EXIF**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Privacidad |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Las imágenes publicadas en perfiles públicos deben tener metadatos EXIF sanitizados (ubicación, dispositivo, fecha exacta) |
| **Expresión** | `documento.tipo === IMAGEN && visibilidad === PUBLICO → exif.sanitizado === true` |
| **UCs afectados** | UMA-08, UMA-12, UMA-16 |
| **Fuente regulatoria** | GDPR Art. 25 (privacy by design) |

---

#### **BR-UMA-035: Retención Mínima de Documentos Legales**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Los documentos legales deben retenerse mínimo 20 años en storage WORM |
| **Expresión** | `documento.tipo === LEGAL → documento.retencion >= 20 años && documento.storage === WORM` |
| **UCs afectados** | UMA-12, UMA-13, UMA-17, UMA-20 |
| **Fuente regulatoria** | Ley 25.326, Código Civil |

---

### 4.6. Dominio: Privacidad (BR-UMA-036 a BR-UMA-040)

#### **BR-UMA-036: Publication Firewall para Perfiles Públicos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Privacidad |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Los perfiles públicos no deben revelar: ubicación exacta, identidad del propietario, datos de contacto, historial médico detallado |
| **Expresión** | `perfil.visibilidad === PUBLICO → !perfil.contienePII()` |
| **UCs afectados** | UMA-15, UMA-16 |
| **Fuente regulatoria** | GDPR Art. 25, Ley 25.326 |

---

#### **BR-UMA-037: Consentimiento Explícito para Datos Sensibles**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | El tratamiento de datos sensibles (salud, biométricos) requiere consentimiento explícito con ZKP proof |
| **Expresión** | `dato.tipo === SENSIBLE → consentimiento.zkpProofValido() === true` |
| **UCs afectados** | UMA-16 |
| **Fuente regulatoria** | GDPR Art. 9, Ley 25.326 Art. 7 |

---

#### **BR-UMA-038: Derecho al Olvido con Crypto-Shredding**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Cuando un usuario ejerce el derecho al olvido, sus datos personales deben destruirse mediante crypto-shredding (destrucción de claves) |
| **Expresión** | `solicitud.derechoAlOlvido → kms.destroyKeys(userId) && datos.anonimizar()` |
| **UCs afectados** | UMA-16, UMA-20 |
| **Fuente regulatoria** | GDPR Art. 17, Ley 25.326 Art. 16 |
| **Excepción** | No aplica si hay Legal Hold activo |

---

#### **BR-UMA-039: Portabilidad de Datos en Formatos Estándar**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Compliance |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Los usuarios pueden solicitar exportación de sus datos en formatos JSON, FHIR y Verifiable Credentials |
| **Expresión** | `solicitud.portabilidad → exportar(formatos: [JSON, FHIR, VC])` |
| **UCs afectados** | UMA-16 |
| **Fuente regulatoria** | GDPR Art. 20 |

---

#### **BR-UMA-040: Anonimato de Denunciantes con ZKP**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Privacidad |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | La identidad de denunciantes de maltrato debe protegerse con ZKP (zk-STARKs) para garantizar anonimato técnico |
| **Expresión** | `denuncia.denunciante → zkp.probar('esDenuncianteValido') sin revelar identidad` |
| **UCs afectados** | UMA-16 |
| **Fuente regulatoria** | Ley 14.346 (protección de denunciantes) |

---

### 4.7. Dominio: Integración (BR-UMA-041 a BR-UMA-045)

#### **BR-UMA-041: Validación de Estado antes de Integración con VITA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟡 Alta |
| **Descripción** | VITA solo puede acceder a historia clínica de equinos en estados Activo, En_Rehabilitacion, Adoptado o Retirado |
| **Expresión** | `vita.consultar(equino) → equino.estadoVital in [ACTIVO, EN_REHABILITACION, ADOPTADO, RETIRADO]` |
| **UCs afectados** | UMA-15 |

---

#### **BR-UMA-042: Sincronización con SENASA en 24 Horas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Los cambios de estado vital deben sincronizarse con SENASA dentro de las 24 horas |
| **Expresión** | `estadoCambia → senasaAPI.sincronizar(dentro de 24h)` |
| **UCs afectados** | UMA-18 |
| **Fuente regulatoria** | SENASA Argentina |

---

#### **BR-UMA-043: Validación de Competencias con FEI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟢 Media |
| **Descripción** | Los equinos en competiciones FEI deben tener identidad verificada contra la base de datos de FEI |
| **Expresión** | `equino.compiteEnFEI → feiAPI.verificar(equino) === true` |
| **UCs afectados** | UMA-04 |
| **Fuente regulatoria** | FEI Regulations |

---

#### **BR-UMA-044: Event Sourcing para Todas las Transiciones**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🔴 Crítica |
| **Descripción** | Toda transición de estado debe emitirse como evento de dominio y sellarse en KIZUSHI con PQC + LTV |
| **Expresión** | `estadoCambia → KIZUSHI.sellar(evento, PQC + LTV)` |
| **UCs afectados** | UMA-18, UMA-20 |

---

#### **BR-UMA-045: Circuit Breaker para Integraciones Externas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integración |
| **Prioridad** | 🟡 Alta |
| **Descripción** | Las integraciones con SENASA, FEI y Stud Books deben tener circuit breakers para evitar cascada de fallos |
| **Expresión** | `integracionExterna.falla > 5 veces en 5 min → circuitBreaker.open()` |
| **UCs afectados** | UMA-04, UMA-11 |

---

## 5. Matriz de Reglas por Caso de Uso

### 5.1. Tabla de Aplicación

| UC ID | Reglas Aplicables | Count |
|-------|-------------------|-------|
| **UMA-01** | BR-UMA-001, 002, 003, 004, 006, 008, 010, 027, 028, 031, 032, 033, 035, 041, 044 | 15 |
| **UMA-02** | BR-UMA-003, 006, 008, 012, 019, 044 | 6 |
| **UMA-03** | BR-UMA-001, 002, 003, 004, 005, 006, 007, 010, 012, 044 | 10 |
| **UMA-04** | BR-UMA-001, 002, 005, 007, 026, 027, 028, 029, 030, 031, 033, 043, 045 | 13 |
| **UMA-05** | BR-UMA-001, 002, 007, 008 | 4 |
| **UMA-06** | BR-UMA-001, 003, 004, 022, 023, 024, 025, 031, 032 | 9 |
| **UMA-07** | BR-UMA-001, 002, 003, 004, 005, 007, 031, 033, 044 | 9 |
| **UMA-08** | BR-UMA-008, 034 | 2 |
| **UMA-09** | BR-UMA-008, 009 | 2 |
| **UMA-10** | BR-UMA-008, 029, 044 | 3 |
| **UMA-11** | BR-UMA-004, 007, 021, 022, 023, 024, 025, 031, 032, 043, 045 | 11 |
| **UMA-12** | BR-UMA-031, 032, 033, 034, 035 | 5 |
| **UMA-13** | BR-UMA-026, 027, 028, 029, 030, 031, 032, 033, 035 | 9 |
| **UMA-14** | BR-UMA-036, 041 | 2 |
| **UMA-15** | BR-UMA-036, 041 | 2 |
| **UMA-16** | BR-UMA-036, 037, 038, 039, 040 | 5 |
| **UMA-17** | BR-UMA-031, 032, 033, 035 | 4 |
| **UMA-18** | BR-UMA-011, 012, 013, 014, 015, 016, 017, 018, 019, 042, 044 | 11 |
| **UMA-19** | BR-UMA-015, 020 | 2 |
| **UMA-20** | BR-UMA-013, 020, 029, 035, 038, 044 | 6 |

### 5.2. Diagrama de Cobertura

```plantuml
@startuml Rules_Coverage
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Cobertura de Reglas por UC — EPIC 01 UMA (疾風)

rectangle "🔴 Reglas Críticas (25)" as Criticas {
    rectangle "BR-UMA-001 a BR-UMA-045\n(filtradas por prioridad)" as CritList
}

rectangle "🟡 Reglas Altas (12)" as Altas {
    rectangle "BR-UMA-005, 008, 010, 017, 018, 021, 024, 028, 030, 039, 042, 045" as AltList
}

rectangle "🟢 Reglas Medias (5)" as Medias {
    rectangle "BR-UMA-009, 020, 025, 043" as MedList
}

rectangle "📊 UCs del EPIC" as UCs {
    rectangle "20 UCs totales" as TotalUCs
    rectangle "12 UCs MVP" as MVPUCs
}

Criticas --> UCs : "Aplican a"
Altas --> UCs : "Aplican a"
Medias --> UCs : "Aplican a"

note right of Criticas
  **25 reglas críticas**
  Deben implementarse
  en Fase 1 (MVP)
end note

@enduml
```

---

## 6. Implementación Técnica

### 6.1. Rule Engine Architecture

```plantuml
@startuml Rule_Engine_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Rule Engine — UMA (疾風)

package "📋 Business Rules Layer" {
    rectangle "Rule Registry\n(Catálogo de reglas)" as Registry
    rectangle "Rule Executor\n(Motor de ejecución)" as Executor
    rectangle "Rule Validator\n(Validador de reglas)" as Validator
}

package "🔧 Implementation Layer" {
    rectangle "In-Memory Rules\n(Código TypeScript)" as InMemory
    rectangle "External Rule Engine\n(Drools/OPA - opcional)" as External
    rectangle "Database Rules\n(Reglas configurables)" as Database
}

package "📊 Monitoring Layer" {
    rectangle "Rule Evaluation Logs\n(KIZUSHI WORM)" as Logs
    rectangle "Rule Performance Metrics" as Metrics
    rectangle "Rule Violation Alerts" as Alerts
}

Registry --> Executor : "Proporciona reglas"
Executor --> Validator : "Valida ejecución"
Validator --> InMemory : "Ejecuta"
Validator --> External : "Ejecuta (opcional)"
Validator --> Database : "Ejecuta (configurable)"
Executor --> Logs : "Registra evaluación"
Executor --> Metrics : "Reporta performance"
Executor --> Alerts : "Alerta violaciones"

note right of Registry
  **Rule Registry:**
  - Reglas versionadas
  - Hot-reload capability
  - Audit trail de cambios
end note

note right of Logs
  **KIZUSHI WORM:**
  - Cada evaluación se sella
  - Con firma PQC + LTV
  - Inmutable y auditable
end note

@enduml
```

### 6.2. Implementación con Pattern Matching

```typescript
// business-rules-engine.ts
import { Result } from '../shared/utils/result';

interface RuleContext {
  equino?: Equino;
  actor?: Actor;
  documento?: DocumentoEquino;
  estadoAnterior?: EstadoVital;
  estadoNuevo?: EstadoVital;
  metadata?: Record<string, any>;
}

interface BusinessRule {
  id: string;
  name: string;
  type: 'validation' | 'calculation' | 'state' | 'business' | 'compliance' | 'integration' | 'security' | 'quality';
  priority: 'critical' | 'high' | 'medium' | 'low';
  description: string;
  evaluate: (context: RuleContext) => Result<void, BusinessRuleError>;
  affectedUCs: string[];
  regulatorySource?: string;
}

class BusinessRulesEngine {
  private rules: Map<string, BusinessRule> = new Map();
  
  public register(rule: BusinessRule): void {
    this.rules.set(rule.id, rule);
  }
  
  public async evaluate(
    ruleId: string,
    context: RuleContext
  ): Promise<Result<void, BusinessRuleError>> {
    const rule = this.rules.get(ruleId);
    
    if (!rule) {
      return Result.fail(new RuleNotFoundError(ruleId));
    }
    
    try {
      const result = await rule.evaluate(context);
      
      // Log evaluation in KIZUSHI
      await this.logEvaluation(ruleId, context, result);
      
      return result;
    } catch (error) {
      return Result.fail(new RuleExecutionError(ruleId, error));
    }
  }
  
  public async evaluateMultiple(
    ruleIds: string[],
    context: RuleContext
  ): Promise<Result<void, BusinessRuleError[]>> {
    const errors: BusinessRuleError[] = [];
    
    for (const ruleId of ruleIds) {
      const result = await this.evaluate(ruleId, context);
      if (result.isFailure) {
        errors.push(result.error);
      }
    }
    
    if (errors.length > 0) {
      return Result.fail(errors);
    }
    
    return Result.ok(undefined);
  }
  
  private async logEvaluation(
    ruleId: string,
    context: RuleContext,
    result: Result<void, BusinessRuleError>
  ): Promise<void> {
    await kizushiService.logEvent({
      type: 'BusinessRuleEvaluated',
      ruleId,
      context: this.sanitizeContext(context),
      result: result.isSuccess ? 'passed' : 'failed',
      timestamp: new Date(),
      firmaPQC: await signWithPQC(ruleId)
    });
  }
  
  private sanitizeContext(context: RuleContext): Partial<RuleContext> {
    // Remove sensitive data before logging
    return {
      equino: context.equino ? { did: context.equino.did } : undefined,
      actor: context.actor ? { did: context.actor.did } : undefined,
      estadoAnterior: context.estadoAnterior,
      estadoNuevo: context.estadoNuevo
    };
  }
}

// Registration of rules
const rulesEngine = new BusinessRulesEngine();

rulesEngine.register({
  id: 'BR-UMA-001',
  name: 'Formato de Microchip ISO 11784/11785',
  type: 'validation',
  priority: 'critical',
  description: 'Todo microchip debe tener exactamente 15 dígitos numéricos',
  evaluate: (context) => MicrochipValidator.validar(context.metadata?.microchip),
  affectedUCs: ['UMA-01', 'UMA-02', 'UMA-04'],
  regulatorySource: 'ISO 11784/11785'
});

rulesEngine.register({
  id: 'BR-UMA-012',
  name: 'Regularización de NN en 90 Días',
  type: 'business',
  priority: 'critical',
  description: 'Todo equino NN debe regularizarse en 90 días',
  evaluate: (context) => {
    if (context.equino?.estadoVital !== EstadoVital.NN) {
      return Result.ok(undefined);
    }
    
    const diasTranscurridos = (Date.now() - context.equino.fechaRegistro.getTime()) / (1000 * 60 * 60 * 24);
    
    if (diasTranscurridos > 90) {
      return Result.fail(new BusinessRuleError(
        'BR-UMA-012',
        `Equino NN sin regularizar después de ${Math.floor(diasTranscurridos)} días`
      ));
    }
    
    return Result.ok(undefined);
  },
  affectedUCs: ['UMA-02', 'UMA-03'],
  regulatorySource: 'Ley 14.346'
});
```

### 6.3. Validación en API Layer

```typescript
// api-validation-middleware.ts
import { Request, Response, NextFunction } from 'express';

export function validateBusinessRules(ruleIds: string[]) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const context: RuleContext = {
      equino: req.body.equino,
      actor: req.user,
      estadoAnterior: req.body.estadoAnterior,
      estadoNuevo: req.body.estadoNuevo,
      metadata: req.body
    };
    
    const result = await rulesEngine.evaluateMultiple(ruleIds, context);
    
    if (result.isFailure) {
      return res.status(400).json({
        error: {
          code: 'BUSINESS_RULE_VIOLATION',
          message: 'Una o más reglas de negocio fueron violadas',
          details: result.error.map(err => ({
            ruleId: err.ruleId,
            message: err.message
          }))
        }
      });
    }
    
    next();
  };
}

// Usage in routes
router.post(
  '/v1/equinos',
  authenticate,
  validateBusinessRules(['BR-UMA-001', 'BR-UMA-002', 'BR-UMA-003', 'BR-UMA-006', 'BR-UMA-027', 'BR-UMA-028']),
  equinoController.create
);

router.patch(
  '/v1/equinos/:id/estado-vital',
  authenticate,
  validateBusinessRules(['BR-UMA-011', 'BR-UMA-013', 'BR-UMA-014', 'BR-UMA-015']),
  equinoController.cambiarEstadoVital
);
```

---

## 7. Gobernanza de Reglas

### 7.1. Ciclo de Vida de una Regla

```plantuml
@startuml Rule_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Ciclo de Vida de una Regla de Negocio — HAYATE (疾風)

[*] --> Propuesta : "Product Owner\no Domain Expert propone"

Propuesta --> Revision : "Review por\narquitectos y legal"

Revision --> Aprobada : "Aprobada por\nChief Architect + Legal"

Revision --> Rechazada : "Rechazada con\nretroalimentación"

Aprobada --> Implementada : "Implementada en\ncódigo + rule engine"

Implementada --> Publicada : "Deploy a\nproducción"

Publicada --> Monitoreada : "Monitoreo de\nevaluaciones"

Monitoreada --> Modificada : "Cambio regulatorio\no de negocio"

Monitoreada --> Deprecada : "Regla ya no\naplica"

Modificada --> Revision
Deprecada --> [*]

note right of Aprobada
  **Requisitos para aprobación:**
  - ID único asignado
  - UCs afectados identificados
  - Fuente regulatoria documentada
  - Tests BDD escritos
  - Impact analysis completado
end note

@enduml
```

### 7.2. Roles y Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Product Owner** | Proponer nuevas reglas, priorizar | Por sprint |
| **Domain Expert** | Validar reglas de dominio | Por regla nueva |
| **Legal Counsel** | Aprobar reglas de compliance | Por regla regulatoria |
| **Chief Architect** | Aprobar reglas técnicas | Por regla nueva |
| **Tech Lead** | Implementar reglas en código | Por sprint |
| **QA Lead** | Validar reglas con tests BDD | Por regla nueva |
| **DPO** | Aprobar reglas de privacidad | Por regla GDPR |
| **CISO** | Aprobar reglas de seguridad | Por regla seguridad |

### 7.3. Proceso de Cambio de Reglas

1. **Solicitud de cambio**: Ticket en Jira con justificación
2. **Impact analysis**: Identificar UCs, tests y documentos afectados
3. **Review**: Product Owner + Domain Expert + Legal (si aplica)
4. **Aprobación**: Chief Architect + stakeholders relevantes
5. **Implementación**: Código + tests BDD + documentación
6. **Deploy**: Canary deployment con feature flag
7. **Monitoreo**: 48 horas de observación intensiva
8. **Comunicación**: Notificar a equipos afectados

---

## 8. Métricas y Monitoreo

### 8.1. KPIs de Reglas de Negocio

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Reglas implementadas** | 100% del catálogo | Count(reglas) / Count(catálogo) | Mensual |
| **Reglas violadas** | < 1% de evaluaciones | Count(violaciones) / Count(evaluaciones) | Diario |
| **Tiempo de evaluación** | < 50ms por regla | P95 latency | Continuo |
| **Cobertura de tests BDD** | 100% de reglas críticas | Count(tests) / Count(reglas críticas) | Por release |
| **Reglas deprecadas activas** | 0 | Count(reglas deprecadas en prod) | Mensual |
| **Cambios de reglas sin approval** | 0 | Audit trail de cambios | Continuo |

### 8.2. Dashboard de Reglas

```typescript
// rules-dashboard.ts
interface RulesDashboard {
  totalRules: number;
  rulesByType: {
    validation: number;
    calculation: number;
    state: number;
    business: number;
    compliance: number;
    integration: number;
    security: number;
    quality: number;
  };
  rulesByPriority: {
    critical: number;
    high: number;
    medium: number;
    low: number;
  };
  evaluationMetrics: {
    totalEvaluations24h: number;
    violations24h: number;
    violationRate: number; // percentage
    averageEvaluationTime: number; // ms
    p95EvaluationTime: number; // ms
  };
  topViolatedRules: Array<{
    ruleId: string;
    ruleName: string;
    violationCount: number;
    trend: 'up' | 'down' | 'stable';
  }>;
  lastUpdated: Date;
}
```

---

## 9. Casos de Uso Complejos

### 9.1. Caso: Detección de Duplicados con ML

**Reglas involucradas:** BR-UMA-002, BR-UMA-007, BR-UMA-005

**Escenario:**

```typescript
// duplicate-detection.ts
class DuplicateDetector {
  public async detectarDuplicados(
    nuevoEquino: EquinoData
  ): Promise<Result<DuplicateDetectionResult, Error>> {
    // 1. Validar microchip único (BR-UMA-002)
    if (nuevoEquino.microchip) {
      const microchipValido = await rulesEngine.evaluate('BR-UMA-002', {
        metadata: { microchip: nuevoEquino.microchip }
      });
      
      if (microchipValido.isFailure) {
        return Result.fail(microchipValido.error);
      }
      
      const existente = await repositorio.findByMicrochip(nuevoEquino.microchip);
      if (existente) {
        return Result.ok({
          esDuplicado: true,
          tipo: 'microchip',
          equinoExistente: existente.did,
          confianza: 1.0 // 100%
        });
      }
    }
    
    // 2. Validar UELN único (BR-UMA-007)
    if (nuevoEquino.ueln) {
      const uelnValido = await rulesEngine.evaluate('BR-UMA-007', {
        metadata: { ueln: nuevoEquino.ueln }
      });
      
      if (uelnValido.isFailure) {
        return Result.fail(uelnValido.error);
      }
      
      const existente = await repositorio.findByUELN(nuevoEquino.ueln);
      if (existente) {
        return Result.ok({
          esDuplicado: true,
          tipo: 'ueln',
          equinoExistente: existente.did,
          confianza: 1.0
        });
      }
    }
    
    // 3. Detección ML de duplicados probables
    const similares = await mlService.buscarSimilares({
      nombre: nuevoEquino.nombre,
      fechaNacimiento: nuevoEquino.fechaNacimiento,
      raza: nuevoEquino.raza,
      capa: nuevoEquino.capa,
      sexo: nuevoEquino.sexo
    });
    
    if (similares.length > 0 && similares[0].score > 0.85) {
      return Result.ok({
        esDuplicado: true,
        tipo: 'ml_similarity',
        equinoExistente: similares[0].did,
        confianza: similares[0].score,
        requiereRevisionHumana: true
      });
    }
    
    return Result.ok({ esDuplicado: false });
  }
}
```

### 9.2. Caso: Eutanasia Ética Asistida por IA

**Reglas involucradas:** BR-UMA-013, BR-UMA-014, BR-UMA-015

**Escenario completo:**

1. **Detección**: IA detecta QoL < 4 por > 7 días (BR-UMA-014)
2. **Propuesta**: Veterinario propone eutanasia con documentación
3. **Validación de reglas**:
   - BR-UMA-014: AI Ethics Board aprueba (si IA fue usada)
   - BR-UMA-013: Certificado veterinario con PQC + LTV
   - BR-UMA-015: Confirmar que es transición irreversible
4. **Consentimiento**: Propietario otorga consentimiento con ZKP proof
5. **Ejecución**: Procedimiento de eutanasia
6. **Transición de estado**: Activo → Fallecido
7. **Audit trail**: Evento sellado en KIZUSHI con PQC + LTV
8. **Notificaciones**: NOTIFY envía a stakeholders
9. **Legal Hold**: Si hay investigación, HOUSHI activa Legal Hold

---

## 10. ADRs de Reglas de Negocio

### 10.1. ADR-BR-001: Catálogo Centralizado de Reglas en Git

- **Estado**: Aceptado
- **Contexto**: Reglas dispersas en código, documentos y heads de desarrolladores generan inconsistencias.
- **Decisión**: Mantener catálogo centralizado en Git con IDs únicos, versionado y trazabilidad.
- **Consecuencias**:
  - ✅ Single source of truth para reglas
  - ✅ Trazabilidad completa (regla → UC → test)
  - ✅ Versionado y audit trail
  - ⚠️ Requiere disciplina de equipo para mantener actualizado
  - ⚠️ Overhead de documentación
  - ⚠️ Necesita tooling para validación automática

### 10.2. ADR-BR-002: Rule Engine Externo para Reglas Configurables

- **Estado**: Aceptado
- **Contexto**: Algunas reglas cambian frecuentemente (ej: períodos de retención, umbrales de QoL) y requieren cambios sin deploy.
- **Decisión**: Usar rule engine externo (OPA/Drools) para reglas configurables, mantener reglas críticas en código.
- **Consecuencias**:
  - ✅ Cambios de reglas sin deploy
  - ✅ Separation of concerns
  - ✅ Hot-reload de reglas
  - ⚠️ Complejidad de infraestructura adicional
  - ⚠️ Curva de aprendizaje de rule engine
  - ⚠️ Posible performance overhead

### 10.3. ADR-BR-003: Reglas de Compliance con Priority Override

- **Estado**: Aceptado
- **Contexto**: Las reglas de compliance (GDPR, SENASA) pueden entrar en conflicto con reglas de negocio.
- **Decisión**: Las reglas de compliance tienen prioridad máxima y pueden overridear reglas de negocio.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio garantizado
  - ✅ Reducción de riesgo legal
  - ✅ Claridad en prioridades
  - ⚠️ Posible conflicto con objetivos de negocio
  - ⚠️ Requiere revisión legal frecuente
  - ⚠️ Necesita documentación clara de overrides

### 10.4. ADR-BR-004: BDD para Validación de Reglas Críticas

- **Estado**: Aceptado
- **Contexto**: Las reglas críticas deben tener validación exhaustiva con escenarios de negocio reales.
- **Decisión**: Implementar tests BDD (Gherkin) para todas las reglas de prioridad crítica y alta.
- **Consecuencias**:
  - ✅ Validación con lenguaje de negocio
  - ✅ Documentación viva de reglas
  - ✅ Facilita collaboration entre negocio y tech
  - ⚠️ Overhead de escribir escenarios BDD
  - ⚠️ Requiere mantenimiento de escenarios
  - ⚠️ Curva de aprendizaje de Gherkin

### 10.5. ADR-BR-005: Audit Trail de Evaluación de Reglas

- **Estado**: Aceptado
- **Contexto**: Para auditorías y debugging, necesitamos saber qué reglas se evaluaron y con qué resultado.
- **Decisión**: Toda evaluación de regla se registra en KIZUSHI con firma PQC + LTV.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Debugging de reglas más fácil
  - ✅ Compliance con auditorías
  - ⚠️ Overhead de storage en KIZUSHI
  - ⚠️ Performance impact en evaluaciones frecuentes
  - ⚠️ Costo de firmas PQC

### 10.6. ADR-BR-006: Feature Flags para Reglas Experimentales

- **Estado**: Aceptado
- **Contexto**: Algunas reglas nuevas necesitan validación en producción antes de activarse completamente.
- **Decisión**: Usar feature flags para activar/desactivar reglas experimentalmente.
- **Consecuencias**:
  - ✅ Rollback rápido de reglas problemáticas
  - ✅ A/B testing de reglas
  - ✅ Deploy gradual
  - ⚠️ Complejidad de gestión de flags
  - ⚠️ Posible confusión si hay muchas flags
  - ⚠️ Requiere cleanup periódico de flags

### 10.7. ADR-BR-007: Reglas de Negocio como Código (No DSL Externo)

- **Estado**: Aceptado
- **Contexto**: DSLs externos (como Drools DRL) agregan complejidad y dificultan debugging.
- **Decisión**: Implementar reglas como código TypeScript con pattern matching, manteniendo rule engine externo solo para reglas altamente configurables.
- **Consecuencias**:
  - ✅ Reglas versionadas con código
  - ✅ Debugging nativo con TypeScript
  - ✅ Type safety en reglas
  - ⚠️ Requiere deploy para cambiar reglas en código
  - ⚠️ Menos flexible para business users
  - ⚠️ Necesita good abstractions

---

## 11. Referencias Cruzadas

### 11.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Modelo de dominio que estas reglas validan |
| `02_Equine_Lifecycle_State_Model.md` | Máquina de estados controlada por reglas |
| `04_Identifier_Standards.md` | Reglas específicas de identificadores |
| `06_API_Contract_OpenAPI.md` | APIs que exponen validaciones de reglas |
| `13_Test_Strategy_and_Acceptance.md` | Tests BDD de reglas |
| `14_Traceability_Matrix.md` | Trazabilidad regla → UC → test |

### 11.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `03_Business_Rules_Catalog.md` (global) | Estándares de catalogación |
| `09_Cryptographic_Standards.md` | Reglas de firma PQC |
| `10_AI_Ethics_Standards.md` | Reglas de ética en IA |
| `11_Privacy_Framework.md` | Reglas de privacidad |
| `Compliance_Framework.md` (Categoría C) | Marco regulatorio |

### 11.3. Estándares y Regulaciones Externas

| Estándar/Regulación | Organización | URL | Reglas Relacionadas |
|---------------------|--------------|-----|---------------------|
| **ISO 11784/11785** | ISO | https://www.iso.org/ | BR-UMA-001 |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | BR-UMA-003 |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | BR-UMA-031, 032 |
| **GDPR** | UE | https://gdpr.eu/ | BR-UMA-036, 037, 038, 039 |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | BR-UMA-037, 038 |
| **Ley 14.346** | Argentina | Bienestar Animal | BR-UMA-012, 014, 019 |
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | BR-UMA-031, 032 |
| **RFC 3126 (LTV)** | IETF | https://tools.ietf.org/html/rfc3126 | BR-UMA-032 |
| **FEI Regulations** | FEI | https://inside.fei.org/ | BR-UMA-043 |
| **UELN Standard** | WAHO | https://www.waho.org/ | BR-UMA-004, 007 |
| **SENASA Regulations** | SENASA | https://www.argentina.gob.ar/senasa | BR-UMA-005, 042 |
| **AI Act** | UE | https://artificialintelligenceact.eu/ | BR-UMA-014 |

### 11.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Rule Engine** | OPA (Open Policy Agent), Drools | Reglas configurables |
| **BDD Testing** | Cucumber, Jest Cucumber | Tests de reglas |
| **Feature Flags** | LaunchDarkly, Unleash | Reglas experimentales |
| **Audit Trail** | KIZUSHI WORM | Log de evaluaciones |
| **Documentation** | Markdown, Git | Catálogo de reglas |
| **Monitoring** | Prometheus, Grafana | Métricas de reglas |
| **Alerting** | PagerDuty, Slack | Violaciones de reglas |

---

## 12. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del catálogo con 45 reglas de negocio organizadas en 7 dominios (identificación, ciclo de vida, genealogía, propiedad, documentos, privacidad, integración), matriz de aplicación por UC, implementación técnica, gobernanza, métricas, casos complejos y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Catálogo completo en formato machine-readable (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/business-rules.json`)
- **Anexo B:** Tests BDD de reglas críticas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/bdd-tests/`)
- **Anexo C:** Rule Engine Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rule-engine-config.yaml`)
- **Anexo D:** Feature Flags Registry (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/feature-flags.json`)
- **Anexo E:** Compliance Mapping (reglas → regulaciones) (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/compliance-mapping.xlsx`)
- **Anexo F:** ISO 11784/11785 Specification (`https://www.iso.org/standard/16416.html`)
- **Anexo G:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo H:** GDPR Full Text (`https://gdpr.eu/`)
- **Anexo I:** Ley 14.346 (Bienestar Animal Argentina) (`http://www.sai.gob.ar/`)
- **Anexo J:** NIST PQC Standards (`https://csrc.nist.gov/projects/post-quantum-cryptography`)
- **Anexo K:** OPA Documentation (`https://www.openpolicyagent.org/docs/latest/`)
- **Anexo L:** Cucumber BDD Framework (`https://cucumber.io/docs/`)

---

<div align="center">
<i>馬 — "Caballo" — Las reglas de negocio como garantía de calidad y compliance en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene el catálogo de reglas de negocio del motor UMA. Acceso obligatorio para desarrolladores, QA, Product Owners y auditores.</i>
</div>