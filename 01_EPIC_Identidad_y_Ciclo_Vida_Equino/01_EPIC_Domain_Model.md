# 01_EPIC_Domain_Model — Modelo de Dominio del EPIC 01: Identidad y Ciclo de Vida Equino (UMA)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads y auditores de trazabilidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios del Modelo de Dominio](#2-principios-del-modelo-de-dominio)
- [3. Diagrama de Clases del Dominio](#3-diagrama-de-clases-del-dominio)
- [4. Aggregate Roots](#4-aggregate-roots)
- [5. Entidades](#5-entidades)
- [6. Value Objects](#6-value-objects)
- [7. Relaciones y Cardinalidades](#7-relaciones-y-cardinalidades)
- [8. Invariantes de Dominio](#8-invariantes-de-dominio)
- [9. Reglas de Negocio Fundamentales](#9-reglas-de-negocio-fundamentales)
- [10. Ejemplos de Implementación](#10-ejemplos-de-implementación)
- [11. Integración con Estándares Externos](#11-integración-con-estándares-externos)
- [12. Evolución del Modelo (Versionado)](#12-evolución-del-modelo-versionado)
- [13. Consideraciones de Persistencia](#13-consideraciones-de-persistencia)
- [14. Consideraciones de Seguridad](#14-consideraciones-de-seguridad)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Domain Model** define la **estructura conceptual completa** del dominio de identidad y ciclo de vida equino en HAYATE. Establece las **entidades**, **value objects**, **agregados**, **relaciones** e **invariantes** que rigen el comportamiento del motor UMA, sirviendo como **fuente única de verdad** para el diseño técnico, la implementación y la validación de los 20 casos de uso del EPIC 01.

### 1.2. Propósito

1. **Definir el lenguaje ubicuo** (Ubiquitous Language) del dominio UMA
2. **Establecer boundaries claros** entre agregados y contextos delimitados
3. **Garantizar consistencia** a través de invariantes de dominio
4. **Facilitar la trazabilidad** desde requisitos (UCs) hasta implementación
5. **Servir de base** para el diseño de APIs, eventos, persistencia y tests

### 1.3. Alcance

Este modelo cubre:

- ✅ **Identidad del equino** (DID, microchip, UELN, nombres, alias)
- ✅ **Atributos físicos** (raza, sexo, fecha de nacimiento, capa, señas particulares)
- ✅ **Ciclo de vida** (estados y transiciones)
- ✅ **Genealogía** (padre, madre, abuelos, DNA)
- ✅ **Propiedad** (propietario actual, historial de propietarios)
- ✅ **Documentos** (certificados, contratos, imágenes)
- ✅ **Visibilidad y privacidad** (Publication Firewall)
- ✅ **Versionado** de atributos (audit trail)
- ✅ **Eventos de dominio** emitidos por cambios

### 1.4. No Alcance

- ❌ Historia clínica veterinaria (→ **VITA**)
- ❌ Operativos de rescate (→ **RESCUE**)
- ❌ Planes de rehabilitación (→ **KAIFUKU**)
- ❌ Proceso de adopción (→ **MATCH**)
- ❌ Evaluación geriátrica (→ **SHŪTEN**)
- ❌ Certificación de fallecimiento (→ **MEMORIA**)
- ❌ Identidad de actores humanos (→ **HITO**)
- ❌ Sellado de eventos (→ **KIZUSHI**)

---

## 2. Principios del Modelo de Dominio

### 2.1. Los 10 Principios de Diseño

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **DM1** | **Aggregate-Centric** | Equino es el aggregate root; todo cambio pasa por él | `Equino` aggregate |
| **DM2** | **Immutability by Default** | Los eventos son inmutables; los estados se reconstruyen | Event Sourcing |
| **DM3** | **Value Object Richness** | Conceptos del dominio son value objects, no primitivos | `DID`, `Microchip`, `UELN` |
| **DM4** | **Explicit Transitions** | Las transiciones de estado son explícitas y validadas | State Machine |
| **DM5** | **Multi-Identifier** | Un equino puede tener múltiples identificadores | `Identificador` entity |
| **DM6** | **Versioned Attributes** | Los cambios de atributos se versionan | `AtributoVersionado` |
| **DM7** | **Privacy-Aware** | La privacidad es parte del modelo, no un parche | `Visibilidad` VO |
| **DM8** | **Interoperable** | Compatible con estándares W3C, ISO, FEI | DIDs, VCs, UELN |
| **DM9** | **Event-Driven** | Los cambios emiten eventos de dominio | `DomainEvent` |
| **DM10** | **Long-Term Valid** | Validez legal 20+ años con PQC + LTV | Firmas híbridas |

### 2.2. Lenguaje Ubicuo (Ubiquitous Language)

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Equino** | Animal de la especie *Equus caballus* o *Equus asinus* | "Relámpago", criollo, 6 años |
| **DID** | Identificador Descentralizado (W3C) | `did:hayate:550e8400-e29b-41d4-a716-446655440000` |
| **Microchip** | Identificador físico ISO 11784/11785 (15 dígitos) | `012345678901234` |
| **UELN** | Universal Equine Life Number | `ARG00123456789` |
| **NN** | Equino No Identificado (sin microchip/UELN al ingreso) | "Caballo marrón rescatado en Ruta 5" |
| **Estado Vital** | Fase del ciclo de vida del equino | `Activo`, `En_Rescate`, `Fallecido` |
| **Propietario** | Actor humano con derecho legal sobre el equino | `did:hayate:user-123` |
| **Verifiable Credential (VC)** | Credencial verificable W3C con firma PQC | Pasaporte de Vida |
| **Pasaporte de Vida** | VC consolidado con toda la identidad del equino | Documento maestro |
| **Genealogía** | Árbol de ascendencia (padre, madre, abuelos) | Pedigree certificado |
| **Publication Firewall** | Sanitización de PII para perfiles públicos | Oculta ubicación exacta |
| **Legal Hold** | Suspensión de eliminación por requerimiento legal | Expediente judicial |

---

## 3. Diagrama de Clases del Dominio

### 3.1. Diagrama UML Completo

```plantuml
@startuml UMA_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0

title Modelo de Dominio — EPIC 01 UMA (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - did: DID
        - estadoVital: EstadoVital
        - fechaRegistro: DateTime
        - version: Integer
        - firmaPQC: FirmaHibrida
        + crear(command: CrearEquinoCommand): Equino
        + cambiarEstadoVital(nuevoEstado: EstadoVital, razon: String): void
        + agregarIdentificador(identificador: Identificador): void
        + actualizarAtributo(atributo: AtributoVersionado): void
        + asignarPropietario(propietario: Propietario): void
        + agregarDocumento(documento: DocumentoEquino): void
        + generarPasaporteVida(): VerifiableCredential
    }
    
    class EstadoVital <<Enumeration>> {
        NN
        Activo
        En_Rescate
        En_Rehabilitacion
        Adoptado
        Retirado
        Fallecido
    }
}

package "🔗 Entity: Identificador" {
    class Identificador <<Entity>> {
        - id: UUID
        - tipo: TipoIdentificador
        - valor: String
        - verificado: Boolean
        - fechaVinculacion: DateTime
        - organismoCertificador: String
        + verificar(): void
        + desvincular(): void
    }
    
    class TipoIdentificador <<Enumeration>> {
        Microchip
        UELN
        RegistroSENASA
        RegistroFEI
        RegistroStudBook
        NombreRegistrado
        Tattoo
        Otro
    }
}

package "👤 Entity: Propietario" {
    class Propietario <<Entity>> {
        - id: UUID
        - actorDID: DID
        - tipo: TipoPropietario
        - fechaAdquisicion: DateTime
        - fechaTransferencia: DateTime
        - documentoTransferencia: DocumentoEquino
        + transferir(nuevoPropietario: Propietario): void
    }
    
    class TipoPropietario <<Enumeration>> {
        Particular
        Santuario
        Haras
        Federacion
        Estado
        Otro
    }
}

package "🧬 Entity: Genealogia" {
    class Genealogia <<Entity>> {
        - id: UUID
        - padre: ReferenciaEquino
        - madre: ReferenciaEquino
        - abueloPaterno: ReferenciaEquino
        - abuelaPaterna: ReferenciaEquino
        - abueloMaterno: ReferenciaEquino
        - abuelaMaterna: ReferenciaEquino
        - certificadoDNA: DocumentoEquino
        - studBook: String
        + validarConsanguinidad(): Boolean
    }
    
    class ReferenciaEquino <<Value Object>> {
        - equinoDID: DID
        - nombre: String
        - registroStudBook: String
    }
}

package "📄 Entity: Documento" {
    class DocumentoEquino <<Entity>> {
        - id: UUID
        - tipo: TipoDocumento
        - url: URI
        - hashSHA512: String
        - firmaPQC: FirmaHibrida
        - fechaEmision: DateTime
        - organismoEmisor: String
        - ltvArchiveRef: String
        + verificarIntegridad(): Boolean
    }
    
    class TipoDocumento <<Enumeration>> {
        CertificadoNacimiento
        CertificadoDefuncion
        ContratoAdopcion
        ContratoTransferencia
        CertificadoSanitario
        CertificadoVacunacion
        CertificadoDNA
        CertificadoCompetencia
        PasaporteVida
        Foto
        Video
        Otro
    }
}

package "📊 Value Objects" {
    class DID <<Value Object>> {
        - method: String
        - identifier: String
        + toString(): String
        + validar(): Boolean
    }
    
    class Microchip <<Value Object>> {
        - numero: String
        + validar(): Boolean
        // ISO 11784/11785: 15 dígitos
    }
    
    class UELN <<Value Object>> {
        - codigo: String
        + validar(): Boolean
        // Formato: [País][Raza][Número]
    }
    
    class AtributoVersionado <<Value Object>> {
        - nombre: String
        - valor: Any
        - version: Integer
        - fechaCambio: DateTime
        - actorDID: DID
        - justificacion: String
    }
    
    class Visibilidad <<Value Object>> {
        - nivel: NivelVisibilidad
        - camposOcultos: List<String>
        - zkpProof: String
    }
    
    class NivelVisibilidad <<Enumeration>> {
        Publico
        Restringido
        Privado
        Anonimo
    }
    
    class FirmaHibrida <<Value Object>> {
        - clasica: String
        - pqc: String
        - timestamp: DateTime
        - ltvArchiveRef: String
    }
}

package "🎭 Domain Events" {
    class EquinoRegistrado <<Event>> {
        + equinoDID: DID
        + microchip: Microchip
        + timestamp: DateTime
    }
    
    class EstadoVitalCambiado <<Event>> {
        + equinoDID: DID
        + estadoAnterior: EstadoVital
        + estadoNuevo: EstadoVital
        + razon: String
        + actorDID: DID
    }
    
    class IdentificadorVinculado <<Event>> {
        + equinoDID: DID
        + identificador: Identificador
        + actorDID: DID
    }
    
    class PropietarioAsignado <<Event>> {
        + equinoDID: DID
        + propietario: Propietario
        + actorDID: DID
    }
    
    class PasaporteVidaEmitido <<Event>> {
        + equinoDID: DID
        + vcId: String
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "1..*" Identificador : tiene >
Equino "1" *-- "0..*" Propietario : historial >
Equino "1" *-- "0..1" Genealogia : tiene >
Equino "1" *-- "0..*" DocumentoEquino : tiene >
Equino "1" -- "1" EstadoVital : tiene >
Equino "1" -- "1" DID : identificado por >
Equino "1" -- "1" Visibilidad : tiene >

Equino ..> EquinoRegistrado : emite >
Equino ..> EstadoVitalCambiado : emite >
Equino ..> IdentificadorVinculado : emite >
Equino ..> PropietarioAsignado : emite >
Equino ..> PasaporteVidaEmitido : emite >

note right of Equino
  **Aggregate Root**
  - Controla todas las transacciones
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado de estado
end note

note right of DID
  **W3C DID Core**
  - Identidad soberana
  - Resoluble globalmente
  - Controlado por propietario
end note

note right of FirmaHibrida
  **PQC Hybrid**
  - Ed25519 (clásica)
  - ML-DSA-65 (post-cuántica)
  - Validez 20+ años
end note

@enduml
```

---

## 4. Aggregate Roots

### 4.1. Equino (Aggregate Root Principal)

**Responsabilidades:**

1. Gestionar la identidad única del equino (DID, identificadores)
2. Controlar transiciones de estado vital
3. Mantener historial de propietarios
4. Gestionar documentos asociados
5. Emitir eventos de dominio
6. Firmar cambios con PQC + LTV
7. Controlar visibilidad y privacidad

**Invariantes:**

1. Todo equino debe tener al menos un identificador (DID)
2. El estado vital debe seguir la máquina de estados definida
3. Solo puede haber un propietario activo a la vez
4. Los documentos deben tener firma PQC para ser válidos
5. Los cambios de atributos deben estar versionados

**Límites del Aggregate:**

- ✅ Puede modificar: identificadores, estado vital, propietario, documentos, visibilidad
- ❌ No puede modificar: datos clínicos (→ VITA), ubicación física (→ TENPO), historial de rescate (→ RESCUE)

### 4.2. Reglas de Consistencia

```typescript
// equino.aggregate.ts
class Equino extends AggregateRoot<EquinoProps> {
  // Invariante: al menos un identificador
  private ensureAtLeastOneIdentifier(): void {
    if (this.props.identificadores.length === 0) {
      throw new InvarianteVioladoError(
        'Equino debe tener al menos un identificador (DID)'
      );
    }
  }
  
  // Invariante: estado vital válido
  private ensureValidEstadoVital(estado: EstadoVital): void {
    if (!Object.values(EstadoVital).includes(estado)) {
      throw new EstadoVitalInvalidoError(estado);
    }
  }
  
  // Invariante: un solo propietario activo
  private ensureSingleActivePropietario(): void {
    const activos = this.props.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError(
        'Solo puede haber un propietario activo'
      );
    }
  }
  
  // Regla de negocio: transición de estado válida
  public cambiarEstadoVital(
    nuevoEstado: EstadoVital,
    razon: string,
    actorDID: DID
  ): Result<void, Error> {
    // Validar transición
    const transicionValida = EstadoVitalTransiciones.esValida(
      this.props.estadoVital,
      nuevoEstado
    );
    
    if (!transicionValida) {
      return Result.fail(
        new TransicionInvalidaError(this.props.estadoVital, nuevoEstado)
      );
    }
    
    const estadoAnterior = this.props.estadoVital;
    this.props.estadoVital = nuevoEstado;
    this.props.version += 1;
    
    // Emitir evento
    this.addEvent(new EstadoVitalCambiado({
      equinoDID: this.props.did,
      estadoAnterior,
      estadoNuevo: nuevoEstado,
      razon,
      actorDID,
      timestamp: new Date()
    }));
    
    return Result.ok(undefined);
  }
}
```

---

## 5. Entidades

### 5.1. Identificador

**Descripción:** Representa un identificador único vinculado al equino (microchip, UELN, registro SENASA, etc.).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| `id` | UUID | ✅ | Identificador único del registro |
| `tipo` | TipoIdentificador | ✅ | Tipo de identificador |
| `valor` | String | ✅ | Valor del identificador |
| `verificado` | Boolean | ✅ | Si fue verificado por organismo certificador |
| `fechaVinculacion` | DateTime | ✅ | Fecha en que se vinculó al equino |
| `organismoCertificador` | String | ❌ | Organismo que certificó el identificador |
| `fechaVerificacion` | DateTime | ❌ | Fecha de verificación |

**Reglas de Negocio:**

1. El valor debe ser único dentro del mismo tipo (no dos microchips iguales)
2. Microchip debe tener 15 dígitos numéricos (ISO 11784/11785)
3. UELN debe seguir formato `[País][Raza][Número]`
4. Solo identificadores verificados pueden usarse para trámites oficiales

**Métodos:**

```typescript
class Identificador extends Entity<IdentificadorProps> {
  public verificar(organismo: string): Result<void, Error> {
    if (this.props.verificado) {
      return Result.fail(new YaVerificadoError(this.props.id));
    }
    
    this.props.verificado = true;
    this.props.organismoCertificador = organismo;
    this.props.fechaVerificacion = new Date();
    
    this.addEvent(new IdentificadorVerificado({
      identificadorId: this.props.id,
      organismo,
      timestamp: new Date()
    }));
    
    return Result.ok(undefined);
  }
  
  public desvincular(actorDID: DID): Result<void, Error> {
    // Solo se puede desvincular si no es el DID principal
    if (this.props.tipo === TipoIdentificador.DID) {
      return Result.fail(new NoSePuedeDesvincularDIDError());
    }
    
    this.props.activo = false;
    
    this.addEvent(new IdentificadorDesvinculado({
      identificadorId: this.props.id,
      actorDID,
      timestamp: new Date()
    }));
    
    return Result.ok(undefined);
  }
}
```

### 5.2. Propietario

**Descripción:** Representa la relación de propiedad entre un actor humano (DID) y el equino, con historial de transferencias.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| `id` | UUID | ✅ | Identificador único del registro |
| `actorDID` | DID | ✅ | DID del propietario (referencia a HITO) |
| `tipo` | TipoPropietario | ✅ | Tipo de propietario |
| `fechaAdquisicion` | DateTime | ✅ | Fecha de inicio de propiedad |
| `fechaTransferencia` | DateTime | ❌ | Fecha de fin de propiedad (si aplica) |
| `activo` | Boolean | ✅ | Si es el propietario actual |
| `documentoTransferencia` | DocumentoEquino | ❌ | Contrato de transferencia firmado |

**Reglas de Negocio:**

1. Solo puede haber un propietario activo a la vez
2. La transferencia requiere documento firmado con PQC
3. El historial de propietarios es inmutable (audit trail)
4. Santuarios registrados deben tener validación de HITO

**Métodos:**

```typescript
class Propietario extends Entity<PropietarioProps> {
  public transferir(
    nuevoPropietario: Propietario,
    documento: DocumentoEquino,
    actorDID: DID
  ): Result<void, Error> {
    // Validar que este propietario está activo
    if (!this.props.activo) {
      return Result.fail(new PropietarioNoActivoError(this.props.id));
    }
    
    // Validar documento firmado
    if (!documento.firmaPQCValida()) {
      return Result.fail(new DocumentoNoFirmadoError(documento.id));
    }
    
    // Desactivar propietario actual
    this.props.activo = false;
    this.props.fechaTransferencia = new Date();
    this.props.documentoTransferencia = documento;
    
    // Activar nuevo propietario
    nuevoPropietario.props.activo = true;
    nuevoPropietario.props.fechaAdquisicion = new Date();
    
    this.addEvent(new PropietarioTransferido({
      equinoDID: this.equinoDID,
      propietarioAnterior: this.props.actorDID,
      propietarioNuevo: nuevoPropietario.props.actorDID,
      documentoId: documento.id,
      actorDID,
      timestamp: new Date()
    }));
    
    return Result.ok(undefined);
  }
}
```

### 5.3. Genealogía

**Descripción:** Representa el árbol genealógico del equino, con referencias a ascendientes y certificado de DNA.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| `id` | UUID | ✅ | Identificador único |
| `padre` | ReferenciaEquino | ❌ | DID del padre |
| `madre` | ReferenciaEquino | ❌ | DID de la madre |
| `abueloPaterno` | ReferenciaEquino | ❌ | DID del abuelo paterno |
| `abuelaPaterna` | ReferenciaEquino | ❌ | DID de la abuela paterna |
| `abueloMaterno` | ReferenciaEquino | ❌ | DID del abuelo materno |
| `abuelaMaterna` | ReferenciaEquino | ❌ | DID de la abuela materna |
| `certificadoDNA` | DocumentoEquino | ❌ | Certificado de parentesco por DNA |
| `studBook` | String | ❌ | Registro en Stud Book oficial |

**Reglas de Negocio:**

1. El padre y la madre no pueden ser el mismo equino (validación biológica)
2. Si hay certificado DNA, debe estar firmado por laboratorio acreditado
3. La genealogía puede estar incompleta (equinos rescatados sin historial)
4. Los Stud Books requieren validación con organismo oficial (FEI, etc.)

**Métodos:**

```typescript
class Genealogia extends Entity<GenealogiaProps> {
  public validarConsanguinidad(): Result<Boolean, Error> {
    // Validar que padre y madre no compartan ascendientes cercanos
    if (!this.props.padre || !this.props.madre) {
      return Result.ok(true); // No se puede validar sin datos
    }
    
    // Implementar algoritmo de detección de consanguinidad
    // (simplificado para este ejemplo)
    const coeficienteConsanguinidad = this.calcularCoeficiente();
    
    if (coeficienteConsanguinidad > 0.25) {
      return Result.fail(new ConsanguinidadAltaError(coeficienteConsanguinidad));
    }
    
    return Result.ok(true);
  }
  
  private calcularCoeficiente(): number {
    // Algoritmo de Wright para coeficiente de consanguinidad
    // Implementación completa requerida
    return 0.0; // Placeholder
  }
}
```

### 5.4. DocumentoEquino

**Descripción:** Representa un documento asociado al equino (certificados, contratos, imágenes), con firma PQC y LTV para validez legal.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción |
|----------|------|-------------|-------------|
| `id` | UUID | ✅ | Identificador único |
| `tipo` | TipoDocumento | ✅ | Tipo de documento |
| `url` | URI | ✅ | Ubicación del documento (S3 WORM) |
| `hashSHA512` | String | ✅ | Hash de integridad |
| `firmaPQC` | FirmaHibrida | ✅ | Firma criptográfica |
| `fechaEmision` | DateTime | ✅ | Fecha de emisión |
| `organismoEmisor` | String | ❌ | Organismo que emitió el documento |
| `ltvArchiveRef` | String | ❌ | Referencia al archivo LTV |
| `metadatos` | JSON | ❌ | Metadatos adicionales (EXIF, etc.) |

**Reglas de Negocio:**

1. Todo documento debe tener hash SHA-512 para verificar integridad
2. Documentos legales deben tener firma PQC + LTV
3. La URL debe apuntar a storage inmutable (S3 WORM)
4. Los metadatos EXIF de imágenes deben sanitizarse (Publication Firewall)

**Métodos:**

```typescript
class DocumentoEquino extends Entity<DocumentoEquinoProps> {
  public verificarIntegridad(): Result<Boolean, Error> {
    // Calcular hash del documento actual
    const documentoActual = await fetch(this.props.url);
    const hashActual = await calcularSHA512(documentoActual);
    
    if (hashActual !== this.props.hashSHA512) {
      return Result.fail(new IntegridadComprometidaError(this.props.id));
    }
    
    // Verificar firma PQC
    const firmaValida = await verificarFirmaPQC(
      documentoActual,
      this.props.firmaPQC
    );
    
    if (!firmaValida) {
      return Result.fail(new FirmaInvalidaError(this.props.id));
    }
    
    return Result.ok(true);
  }
}
```

---

## 6. Value Objects

### 6.1. DID (Decentralized Identifier)

**Descripción:** Identificador descentralizado según estándar W3C DID Core.

**Formato:** `did:hayate:{uuid}`

**Atributos:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| `method` | String | Método DID (`hayate`) |
| `identifier` | String | Identificador único (UUID) |

**Validaciones:**

1. Debe seguir formato `did:{method}:{identifier}`
2. El método debe ser `hayate` (para este sistema)
3. El identifier debe ser UUID v4 válido

**Ejemplo:**

```typescript
class DID extends ValueObject<DIDProps> {
  private static readonly METHOD = 'hayate';
  private static readonly DID_REGEX = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  
  public static crear(identifier: string): Result<DID, Error> {
    const did = `did:${DID.METHOD}:${identifier}`;
    
    if (!DID.DID_REGEX.test(did)) {
      return Result.fail(new DIDInvalidoError(did));
    }
    
    return Result.ok(new DID({ method: DID.METHOD, identifier }));
  }
  
  public toString(): string {
    return `did:${this.props.method}:${this.props.identifier}`;
  }
  
  public async resolver(): Promise<DIDDocument> {
    // Resolver DID a DID Document
    // Implementación con did:web o did:ion
  }
}
```

### 6.2. Microchip

**Descripción:** Identificador físico según ISO 11784/11785 (15 dígitos numéricos).

**Validaciones:**

1. Debe tener exactamente 15 dígitos numéricos
2. Debe ser único en el sistema
3. Debe seguir estructura ISO 11784 (código país + código fabricante + número serial)

**Ejemplo:**

```typescript
class Microchip extends ValueObject<MicrochipProps> {
  private static readonly MICROCHIP_REGEX = /^[0-9]{15}$/;
  
  public static crear(numero: string): Result<Microchip, Error> {
    if (!Microchip.MICROCHIP_REGEX.test(numero)) {
      return Result.fail(new MicrochipInvalidoError(numero));
    }
    
    return Result.ok(new Microchip({ numero }));
  }
  
  public getCodigoPais(): string {
    // ISO 11784: primeros 3 dígitos
    return this.props.numero.substring(0, 3);
  }
  
  public getCodigoFabricante(): string {
    // ISO 11784: dígitos 4-7
    return this.props.numero.substring(3, 7);
  }
  
  public getNumeroSerial(): string {
    // ISO 11784: dígitos 8-15
    return this.props.numero.substring(7, 15);
  }
}
```

### 6.3. UELN (Universal Equine Life Number)

**Descripción:** Número de vida universal para équidos, estándar internacional.

**Formato:** `[Código País 3][Código Raza 3][Número Secuencial 9]` = 15 caracteres

**Ejemplo:** `ARG001234567890` (Argentina, raza 001, número 234567890)

**Validaciones:**

1. Debe tener exactamente 15 caracteres alfanuméricos
2. Código de país debe ser ISO 3166-1 alpha-3
3. Código de raza debe estar registrado en base de datos de razas

### 6.4. EstadoVital

**Descripción:** Enumeración de estados del ciclo de vida del equino.

**Valores:**

| Estado | Descripción | Transiciones Válidas |
|--------|-------------|---------------------|
| **NN** | No Identificado (rescate inicial) | → Activo, → Fallecido |
| **Activo** | Identificado y operativo | → En_Rescate, → Retirado, → Fallecido |
| **En_Rescate** | En proceso de rescate | → En_Rehabilitacion, → Fallecido |
| **En_Rehabilitacion** | En rehabilitación | → Activo, → Retirado, → Fallecido |
| **Adoptado** | En adopción con familia | → Activo (si retorna), → Fallecido |
| **Retirado** | En retiro (santuario o particular) | → Fallecido |
| **Fallecido** | Fallecido | (estado final) |

**Máquina de Transiciones:**

```typescript
class EstadoVitalTransiciones {
  private static readonly TRANSICIONES_VALIDAS = {
    [EstadoVital.NN]: [EstadoVital.Activo, EstadoVital.Fallecido],
    [EstadoVital.Activo]: [EstadoVital.En_Rescate, EstadoVital.Retirado, EstadoVital.Fallecido],
    [EstadoVital.En_Rescate]: [EstadoVital.En_Rehabilitacion, EstadoVital.Fallecido],
    [EstadoVital.En_Rehabilitacion]: [EstadoVital.Activo, EstadoVital.Adoptado, EstadoVital.Retirado, EstadoVital.Fallecido],
    [EstadoVital.Adoptado]: [EstadoVital.Activo, EstadoVital.Fallecido],
    [EstadoVital.Retirado]: [EstadoVital.Fallecido],
    [EstadoVital.Fallecido]: [] // Estado final
  };
  
  public static esValida(estadoActual: EstadoVital, nuevoEstado: EstadoVital): boolean {
    const transicionesPermitidas = EstadoVitalTransiciones.TRANSICIONES_VALIDAS[estadoActual];
    return transicionesPermitidas.includes(nuevoEstado);
  }
}
```

### 6.5. AtributoVersionado

**Descripción:** Representa un cambio en un atributo del equino, con versionado y audit trail.

**Atributos:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| `nombre` | String | Nombre del atributo (ej: "peso", "capa") |
| `valor` | Any | Nuevo valor del atributo |
| `version` | Integer | Número de versión (incremental) |
| `fechaCambio` | DateTime | Fecha del cambio |
| `actorDID` | DID | DID del actor que realizó el cambio |
| `justificacion` | String | Razón del cambio |

**Ejemplo:**

```typescript
interface CambioPeso {
  nombre: 'peso';
  valor: 450; // kg
  version: 5;
  fechaCambio: '2026-12-10T14:30:00Z';
  actorDID: 'did:hayate:veterinario-123';
  justificacion: 'Control mensual de peso';
}
```

### 6.6. Visibilidad

**Descripción:** Controla qué campos del perfil del equino son visibles públicamente.

**Atributos:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| `nivel` | NivelVisibilidad | Nivel de visibilidad |
| `camposOcultos` | List<String> | Campos específicos a ocultar |
| `zkpProof` | String | ZKP para verificar sin revelar |

**Niveles:**

| Nivel | Descripción | Ejemplo |
|-------|-------------|---------|
| **Publico** | Visible para todos | Perfil en portal OMOTE |
| **Restringido** | Solo para usuarios autorizados | Historia clínica completa |
| **Privado** | Solo para propietario y autoridades | Documentos legales |
| **Anonimo** | Identidad protegida con ZKP | Denunciantes de maltrato |

### 6.7. FirmaHibrida

**Descripción:** Firma criptográfica híbrida (clásica + post-cuántica) con LTV.

**Atributos:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| `clasica` | String | Firma Ed25519 (base64) |
| `pqc` | String | Firma ML-DSA-65 (base64) |
| `timestamp` | DateTime | Timestamp RFC 3161 |
| `ltvArchiveRef` | String | Referencia al archivo LTV |

**Validaciones:**

1. Ambas firmas deben ser válidas
2. El timestamp debe ser de TSA confiable
3. El archivo LTV debe estar en WORM storage

---

## 7. Relaciones y Cardinalidades

### 7.1. Diagrama de Relaciones

```plantuml
@startuml UMA_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Dominio UMA — HAYATE (疾風)

entity "Equino" as Equino {
  * id: UUID
  * did: DID
  --
  estadoVital: EstadoVital
  fechaRegistro: DateTime
  version: Integer
}

entity "Identificador" as Identificador {
  * id: UUID
  --
  tipo: TipoIdentificador
  valor: String
  verificado: Boolean
}

entity "Propietario" as Propietario {
  * id: UUID
  --
  actorDID: DID
  tipo: TipoPropietario
  activo: Boolean
}

entity "Genealogia" as Genealogia {
  * id: UUID
  --
  padre: ReferenciaEquino
  madre: ReferenciaEquino
}

entity "DocumentoEquino" as Documento {
  * id: UUID
  --
  tipo: TipoDocumento
  url: URI
  hashSHA512: String
}

class "DID" as DID <<Value Object>>
class "Microchip" as Microchip <<Value Object>>
class "UELN" as UELN <<Value Object>>
class "EstadoVital" as EstadoVital <<Value Object>>
class "Visibilidad" as Visibilidad <<Value Object>>
class "FirmaHibrida" as Firma <<Value Object>>

Equino ||--o{ Identificador : "tiene 1..*"
Equino ||--o{ Propietario : "historial 0..*"
Equino ||--o| Genealogia : "tiene 0..1"
Equino ||--o{ Documento : "tiene 0..*"
Equino }o--|| DID : "identificado por"
Equino }o--|| EstadoVital : "tiene"
Equino }o--|| Visibilidad : "tiene"

Documento }o--|| Firma : "firmado con"
Identificador }o..|| Microchip : "puede ser"
Identificador }o..|| UELN : "puede ser"

note right of Equino
  **Aggregate Root**
  Controla todas las
  transacciones
end note

note right of DID
  **W3C Standard**
  Identidad soberana
  y descentralizada
end note

@enduml
```

### 7.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción |
|----------|------|--------------|-------------|
| **Equino → Identificador** | Composición | 1..* | Un equino tiene uno o más identificadores |
| **Equino → Propietario** | Agregación | 0..* | Historial de propietarios (solo uno activo) |
| **Equino → Genealogía** | Composición | 0..1 | Genealogía opcional |
| **Equino → Documento** | Agregación | 0..* | Documentos asociados |
| **Equino → DID** | Asociación | 1..1 | Identificado por un DID |
| **Equino → EstadoVital** | Asociación | 1..1 | Tiene un estado vital |
| **Equino → Visibilidad** | Composición | 1..1 | Tiene configuración de visibilidad |
| **Documento → FirmaHibrida** | Composición | 1..1 | Firmado con firma híbrida |

---

## 8. Invariantes de Dominio

### 8.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-001** | Unicidad de DID | Cada equino tiene un DID único | `DID` debe ser único en el sistema |
| **INV-002** | Unicidad de Microchip | No dos equinos con mismo microchip | `Microchip` debe ser único |
| **INV-003** | Al menos un identificador | Todo equino tiene al menos un identificador | `identificadores.length >= 1` |
| **INV-004** | Un solo propietario activo | Solo un propietario activo a la vez | `propietarios.filter(p => p.activo).length <= 1` |
| **INV-005** | Transición de estado válida | Estado vital sigue máquina de estados | `EstadoVitalTransiciones.esValida()` |
| **INV-006** | Documento firmado | Documentos legales tienen firma PQC | `documento.firmaPQCValida()` |
| **INV-007** | Hash de integridad | Documentos tienen hash SHA-512 | `documento.hashSHA512 !== null` |
| **INV-008** | Versionado de atributos | Cambios de atributos están versionados | `atributo.version > 0` |
| **INV-009** | Genealogía sin consanguinidad | Padre y madre no son parientes cercanos | `genealogia.validarConsanguinidad()` |
| **INV-010** | DID válido | DID sigue formato W3C | `DID.validar()` |

### 8.2. Implementación de Invariantes

```typescript
// invariantes.ts
class Invariante {
  public static asegurarUnicidadDID(did: DID, repositorio: EquinoRepository): void {
    const existente = repositorio.findByDID(did);
    if (existente) {
      throw new InvarianteVioladoError(`DID ${did} ya existe`);
    }
  }
  
  public static asegurarUnicidadMicrochip(
    microchip: Microchip,
    repositorio: EquinoRepository
  ): void {
    const existente = repositorio.findByMicrochip(microchip);
    if (existente) {
      throw new InvarianteVioladoError(`Microchip ${microchip} ya existe`);
    }
  }
  
  public static asegurarAlMenosUnIdentificador(equino: Equino): void {
    if (equino.identificadores.length === 0) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador');
    }
  }
  
  public static asegurarUnSoloPropietarioActivo(equino: Equino): void {
    const activos = equino.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError('Solo puede haber un propietario activo');
    }
  }
}
```

---

## 9. Reglas de Negocio Fundamentales

### 9.1. Catálogo de Reglas

| ID | Regla | Descripción | Prioridad |
|----|-------|-------------|-----------|
| **BR-UMA-001** | Registro obligatorio de microchip | Todo equino identificado debe tener microchip ISO 11784/11785 | 🔴 Crítica |
| **BR-UMA-002** | Validación de UELN | UELN debe seguir formato internacional | 🔴 Crítica |
| **BR-UMA-003** | Detección de duplicados | Sistema debe detectar posibles duplicados al registrar | 🔴 Crítica |
| **BR-UMA-004** | Regularización de NN | Equinos NN deben regularizarse en 90 días | 🟡 Alta |
| **BR-UMA-005** | Firma PQC para documentos legales | Contratos y certificados deben tener firma PQC + LTV | 🔴 Crítica |
| **BR-UMA-006** | Consentimiento para datos sensibles | Datos de salud requieren consentimiento explícito | 🔴 Crítica |
| **BR-UMA-007** | Retención mínima de 20 años | Documentos legales deben retenerse 20+ años | 🔴 Crítica |
| **BR-UMA-008** | Publication Firewall | Perfiles públicos no deben revelar PII | 🔴 Crítica |
| **BR-UMA-009** | Trazabilidad de propiedad | Historial de propietarios debe ser inmutable | 🟡 Alta |
| **BR-UMA-010** | Validación de genealogía | Genealogía debe validarse con certificado DNA | 🟡 Alta |

### 9.2. Implementación de Reglas

```typescript
// reglas-negocio.ts
class ReglasNegocio {
  // BR-UMA-001: Registro obligatorio de microchip
  public static validarMicrochipObligatorio(equino: Equino): Result<void, Error> {
    const tieneMicrochip = equino.identificadores.some(
      id => id.tipo === TipoIdentificador.Microchip && id.verificado
    );
    
    if (!tieneMicrochip) {
      return Result.fail(new MicrochipObligatorioError(equino.did));
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UMA-003: Detección de duplicados
  public static async detectarDuplicados(
    nuevoEquino: Equino,
    repositorio: EquinoRepository
  ): Promise<Result<DuplicadoDetectado | null, Error>> {
    // Buscar por microchip
    if (nuevoEquino.microchip) {
      const porMicrochip = await repositorio.findByMicrochip(nuevoEquino.microchip);
      if (porMicrochip) {
        return Result.ok(new DuplicadoDetectado(porMicrochip.did, 'microchip'));
      }
    }
    
    // Buscar por similitud de nombre + fecha nacimiento + raza
    const similares = await repositorio.findSimilares({
      nombre: nuevoEquino.nombre,
      fechaNacimiento: nuevoEquino.fechaNacimiento,
      raza: nuevoEquino.raza
    });
    
    if (similares.length > 0) {
      return Result.ok(new DuplicadoDetectado(similares[0].did, 'similitud'));
    }
    
    return Result.ok(null);
  }
  
  // BR-UMA-008: Publication Firewall
  public static sanitizarParaPublicacion(equino: Equino): EquinoPublico {
    return {
      did: equino.did,
      nombre: equino.nombre,
      raza: equino.raza,
      sexo: equino.sexo,
      edad: equino.calcularEdad(),
      // NO incluir: ubicación exacta, propietario, documentos legales
      regionGeneral: equino.ubicacion?.region, // Solo región, no coordenadas
      fotoPerfil: equino.fotos?.perfil?.urlSanitizada // Sin EXIF
    };
  }
}
```

---

## 10. Ejemplos de Implementación

### 10.1. Creación de Equino Identificado

```typescript
// crear-equino-identificado.ts
async function crearEquinoIdentificado(
  command: CrearEquinoIdentificadoCommand,
  repositorio: EquinoRepository,
  kizushi: KizushiService
): Promise<Result<Equino, Error>> {
  try {
    // 1. Validar invariantes
    Invariante.asegurarUnicidadDID(command.did, repositorio);
    Invariante.asegurarUnicidadMicrochip(command.microchip, repositorio);
    
    // 2. Crear value objects
    const did = DID.crear(command.did).value;
    const microchip = Microchip.crear(command.microchip).value;
    
    // 3. Crear aggregate
    const equino = Equino.crear({
      did,
      nombre: command.nombre,
      raza: command.raza,
      sexo: command.sexo,
      fechaNacimiento: command.fechaNacimiento,
      estadoVital: EstadoVital.Activo
    });
    
    // 4. Agregar identificador
    const identificador = Identificador.crear({
      tipo: TipoIdentificador.Microchip,
      valor: microchip.toString(),
      verificado: true,
      organismoCertificador: command.organismoCertificador
    });
    equino.agregarIdentificador(identificador);
    
    // 5. Guardar
    await repositorio.save(equino);
    
    // 6. Publicar eventos
    for (const event of equino.getEvents()) {
      await kizushi.publicarEvento(event);
    }
    
    return Result.ok(equino);
  } catch (error) {
    return Result.fail(error);
  }
}
```

### 10.2. Generación de Pasaporte de Vida (VC)

```typescript
// generar-pasaporte-vida.ts
async function generarPasaporteVida(
  equinoDID: DID,
  repositorio: EquinoRepository,
  vcService: VerifiableCredentialService
): Promise<Result<VerifiableCredential, Error>> {
  // 1. Obtener equino completo
  const equino = await repositorio.findByDID(equinoDID);
  if (!equino) {
    return Result.fail(new EquinoNoEncontradoError(equinoDID));
  }
  
  // 2. Construir VC
  const vc = await vcService.emitir({
    type: 'PasaporteVida',
    subject: equinoDID.toString(),
    claims: {
      nombre: equino.nombre,
      raza: equino.raza,
      sexo: equino.sexo,
      fechaNacimiento: equino.fechaNacimiento,
      microchip: equino.microchip?.toString(),
      ueln: equino.ueln?.toString(),
      estadoVital: equino.estadoVital,
      propietario: equino.propietarioActivo?.actorDID.toString(),
      genealogia: equino.genealogia?.resumen()
    },
    issuer: 'did:hayate:system-uma',
    validFrom: new Date(),
    validUntil: null // Válido indefinidamente
  });
  
  // 3. Firmar con PQC + LTV
  const vcFirmado = await vcService.firmarConPQC(vc);
  
  // 4. Guardar en WORM
  await repositorio.guardarDocumento({
    tipo: TipoDocumento.PasaporteVida,
    vc: vcFirmado
  });
  
  return Result.ok(vcFirmado);
}
```

---

## 11. Integración con Estándares Externos

### 11.1. Estándares Adoptados

| Estándar | Organización | Uso en UMA | Implementación |
|----------|--------------|-----------|----------------|
| **W3C DID Core** | W3C | Identidad descentralizada | `did:hayate:{uuid}` |
| **W3C Verifiable Credentials** | W3C | Pasaporte de Vida, certificados | VC con firma PQC |
| **ISO 11784/11785** | ISO | Microchips de animales | 15 dígitos numéricos |
| **UELN** | WAHO | Número de vida universal | `[País][Raza][Número]` |
| **FEI Database** | FEI | Registro de competiciones | Integración vía TSUNAGU |
| **Stud Book Standards** | Varios | Genealogía y pedigree | Validación con organismo oficial |
| **NIST PQC (FIPS 203, 204, 205)** | NIST | Firmas post-cuánticas | ML-DSA-65 + Ed25519 |
| **RFC 3126 (LTV)** | IETF | Validación a largo plazo | Archive con renovaciones |
| **RFC 3161 (Timestamp)** | IETF | Timestamps confiables | TSA integration |

### 11.2. Mapeo de Estándares a Value Objects

```typescript
// standards-mapping.ts
class StandardsMapping {
  // W3C DID → DID Value Object
  public static didToValueObject(didString: string): DID {
    const [method, identifier] = didString.replace('did:', '').split(':');
    return new DID({ method, identifier });
  }
  
  // ISO 11784 → Microchip Value Object
  public static iso11784ToValueObject(numero: string): Microchip {
    return new Microchip({ numero });
  }
  
  // UELN → UELN Value Object
  public static uelnToValueObject(codigo: string): UELN {
    const pais = codigo.substring(0, 3);
    const raza = codigo.substring(3, 6);
    const numero = codigo.substring(6, 15);
    return new UELN({ pais, raza, numero });
  }
  
  // W3C VC → DocumentoEquino Entity
  public static vcToDocumento(vc: VerifiableCredential): DocumentoEquino {
    return new DocumentoEquino({
      tipo: TipoDocumento.PasaporteVida,
      url: vc.proof.verificationMethod,
      hashSHA512: calcularSHA512(vc),
      firmaPQC: vc.proof.proofValue,
      fechaEmision: vc.issuanceDate,
      organismoEmisor: vc.issuer
    });
  }
}
```

---

## 12. Evolución del Modelo (Versionado)

### 12.1. Estrategia de Versionado

**Principios:**

1. **Schema Evolution**: Los cambios de schema son aditivos, no destructivos
2. **Backward Compatibility**: Nuevas versiones leen datos antiguos
3. **Forward Compatibility**: Versiones antiguas ignoran campos nuevos
4. **Migration Scripts**: Migraciones automáticas con rollback

### 12.2. Historial de Versiones

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-12-10 | Modelo inicial | — |
| **1.1** | 2027-03-01 | Agregar campo `capa` (color) | No (campo opcional) |
| **1.2** | 2027-06-01 | Agregar `certificadoDNA` a Genealogía | No (campo opcional) |
| **2.0** | 2027-12-01 | Cambiar `EstadoVital` enum (agregar `En_Adopcion`) | Sí (migration script) |

### 12.3. Migration Script Ejemplo

```typescript
// migrations/2027-12-01-v2.0.ts
export const migration = {
  version: '2.0',
  date: '2027-12-01',
  description: 'Agregar estado En_Adopcion',
  
  up: async (db: Database) => {
    // Agregar nuevo estado a enum
    await db.execute(`
      ALTER TYPE estado_vital ADD VALUE 'En_Adopcion'
    `);
    
    // Migrar datos existentes si es necesario
    await db.execute(`
      UPDATE equinos 
      SET estado_vital = 'En_Adopcion' 
      WHERE estado_vital = 'Activo' 
      AND id IN (SELECT equino_id FROM adopciones_en_proceso)
    `);
  },
  
  down: async (db: Database) => {
    // Rollback: no se puede remover valor de enum en PostgreSQL
    // Se requiere recrear el tipo
    await db.execute(`
      CREATE TYPE estado_vital_old AS ENUM (
        'NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion',
        'Adoptado', 'Retirado', 'Fallecido'
      );
      
      ALTER TABLE equinos 
      ALTER COLUMN estado_vital TYPE estado_vital_old 
      USING estado_vital::text::estado_vital_old;
      
      DROP TYPE estado_vital;
      ALTER TYPE estado_vital_old RENAME TO estado_vital;
    `);
  }
};
```

---

## 13. Consideraciones de Persistencia

### 13.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

```plantuml
@startuml Persistence_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Persistencia — UMA (疾風)

package "📝 Command Side (Write)" {
    rectangle "Equino Aggregate" as Aggregate
    rectangle "Event Store\n(KIZUSHI WORM)" as EventStore
    rectangle "Snapshots\n(PostgreSQL)" as Snapshots
}

package "📖 Query Side (Read)" {
    rectangle "Read Models\n(PostgreSQL)" as ReadModels
    rectangle "Elasticsearch\n(Búsqueda)" as Elastic
    rectangle "Cache\n(Redis)" as Cache
}

Aggregate --> EventStore : "1. Append events"
EventStore --> Snapshots : "2. Create snapshot\nevery N events"
EventStore --> ReadModels : "3. Project to read models"
ReadModels --> Elastic : "4. Index for search"
ReadModels --> Cache : "5. Cache frequent queries"

note right of EventStore
  **Event Store:**
  - Eventos inmutables
  - Firma PQC + LTV
  - Hash encadenado
  - WORM storage
end note

note right of ReadModels
  **Read Models:**
  - Optimizados para queries
  - Materialized views
  - Actualización asíncrona
end note

@enduml
```

### 13.2. Schema de Base de Datos (PostgreSQL)

```sql
-- Schema para Event Store (KIZUSHI)
CREATE TABLE equino_events (
    event_id UUID PRIMARY KEY,
    equino_did VARCHAR(255) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    version INTEGER NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    firma_pqc JSONB NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    previous_hash VARCHAR(128),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_equino_events_did ON equino_events(equino_did);
CREATE INDEX idx_equino_events_type ON equino_events(event_type);

-- Schema para Read Models
CREATE TABLE equinos (
    id UUID PRIMARY KEY,
    did VARCHAR(255) UNIQUE NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    raza VARCHAR(100),
    sexo VARCHAR(10),
    fecha_nacimiento DATE,
    estado_vital VARCHAR(50) NOT NULL,
    version INTEGER NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE identificadores (
    id UUID PRIMARY KEY,
    equino_id UUID REFERENCES equinos(id),
    tipo VARCHAR(50) NOT NULL,
    valor VARCHAR(255) NOT NULL,
    verificado BOOLEAN DEFAULT FALSE,
    fecha_vinculacion TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_certificador VARCHAR(255),
    UNIQUE(tipo, valor)
);

CREATE TABLE propietarios (
    id UUID PRIMARY KEY,
    equino_id UUID REFERENCES equinos(id),
    actor_did VARCHAR(255) NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    fecha_adquisicion TIMESTAMP WITH TIME ZONE NOT NULL,
    fecha_transferencia TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN DEFAULT TRUE,
    documento_transferencia_id UUID
);

CREATE TABLE genealogias (
    id UUID PRIMARY KEY,
    equino_id UUID REFERENCES equinos(id) UNIQUE,
    padre_did VARCHAR(255),
    madre_did VARCHAR(255),
    abuelo_paterno_did VARCHAR(255),
    abuela_paterna_did VARCHAR(255),
    abuelo_materno_did VARCHAR(255),
    abuela_materna_did VARCHAR(255),
    certificado_dna_id UUID,
    stud_book VARCHAR(255)
);

CREATE TABLE documentos (
    id UUID PRIMARY KEY,
    equino_id UUID REFERENCES equinos(id),
    tipo VARCHAR(100) NOT NULL,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_emision TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_emisor VARCHAR(255),
    ltv_archive_ref VARCHAR(255),
    metadatos JSONB
);
```

---

## 14. Consideraciones de Seguridad

### 14.1. Amenazas y Mitigaciones

| Amenaza | Impacto | Probabilidad | Mitigación |
|---------|---------|--------------|------------|
| **Suplantación de identidad** | Alto | Media | DID + ZKP + firma PQC |
| **Duplicación fraudulenta** | Alto | Media | ML detection + reglas de negocio |
| **Alteración de genealogía** | Alto | Baja | Firma PQC + WORM + LTV |
| **Exposición de PII** | Alto | Media | Publication Firewall + ZKP |
| **Acceso no autorizado** | Alto | Media | SHUGO IAM + ReBAC + ABAC |
| **Pérdida de datos** | Crítico | Baja | Multi-región + backups + WORM |

### 14.2. Controles de Seguridad

**Autenticación:**
- OAuth 2.0 + OIDC con SHUGO IAM
- MFA obligatorio para operaciones críticas
- Device certificates para APIs de integración

**Autorización:**
- RBAC + ReBAC (KIZUNA)
- ABAC para contexto (ubicación, horario)
- JIT access para operaciones sensibles

**Cifrado:**
- AES-256-GCM para datos en reposo
- TLS 1.3 + hybrid KEM para datos en tránsito
- TEE/Secure Enclave para claves

**Audit:**
- Event sourcing con hash encadenado
- Firmas PQC + LTV en todos los eventos
- WORM storage para inmutabilidad

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `02_Equine_Lifecycle_State_Model.md` | Máquina de estados detallada |
| `03_Business_Rules_Catalog.md` | Reglas de negocio completas |
| `04_Identifier_Standards.md` | Estándares de identificadores |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `06_API_Contract_OpenAPI.md` | APIs basadas en este modelo |
| `07_Domain_Events_Contract.md` | Eventos emitidos por este modelo |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `UMA_Engine_Architecture.md` | Arquitectura del motor |
| `09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `02_Naming_Conventions.md` | Convenciones de nombres |

### 15.3. Estándares Externos

| Estándar | URL | Aplicación |
|----------|-----|-----------|
| **W3C DID Core** | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C Verifiable Credentials** | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida |
| **ISO 11784/11785** | https://www.iso.org/ | Microchips |
| **UELN** | https://www.waho.org/ | Número de vida universal |
| **Domain-Driven Design** | https://domainlanguage.com/ | Patrones de diseño |
| **Event Sourcing** | https://martinfowler.com/eaaDev/EventSourcing.html | Persistencia |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de dominio con 4 entidades, 7 value objects, invariantes, reglas de negocio, ejemplos de implementación y consideraciones de persistencia y seguridad |

---

## 📎 Anexos

- **Anexo A:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo B:** W3C Verifiable Credentials Data Model (`https://www.w3.org/TR/vc-data-model-2.0/`)
- **Anexo C:** ISO 11784/11785 Animal Identification (`https://www.iso.org/`)
- **Anexo D:** UELN Standard (`https://www.waho.org/`)
- **Anexo E:** Domain-Driven Design Reference (`https://domainlanguage.com/`)
- **Anexo F:** Event Sourcing Pattern (`https://martinfowler.com/eaaDev/EventSourcing.html`)
- **Anexo G:** NIST PQC Standards (FIPS 203, 204, 205) (`https://csrc.nist.gov/pqc`)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio como corazón de la identidad equina en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🐎 Este documento contiene el modelo de dominio del EPIC 01. Acceso obligatorio para arquitectos y desarrolladores.</i>
</div>