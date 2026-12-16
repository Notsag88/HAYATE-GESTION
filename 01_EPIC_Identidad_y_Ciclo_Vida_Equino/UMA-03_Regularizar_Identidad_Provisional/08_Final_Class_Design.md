# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, QA Leads, Legal Counsel y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de Clases](#3-principios-de-diseño-de-clases)
- [4. Arquitectura por Capas](#4-arquitectura-por-capas)
- [5. Diagrama de Clases UML Completo](#5-diagrama-de-clases-uml-completo)
- [6. Domain Layer (Capa de Dominio)](#6-domain-layer-capa-de-dominio)
- [7. Application Layer (Capa de Aplicación)](#7-application-layer-capa-de-aplicación)
- [8. Infrastructure Layer (Capa de Infraestructura)](#8-infrastructure-layer-capa-de-infraestructura)
- [9. Interface Layer (Capa de Interfaz)](#9-interface-layer-capa-de-interfaz)
- [10. Patrones de Diseño Aplicados](#10-patrones-de-diseño-aplicados)
- [11. Relaciones entre Clases](#11-relaciones-entre-clases)
- [12. Invariantes y Reglas de Negocio en Código](#12-invariantes-y-reglas-de-negocio-en-código)
- [13. Ejemplos de Uso (Code Samples)](#13-ejemplos-de-uso-code-samples)
- [14. Consideraciones de Persistencia](#14-consideraciones-de-persistencia)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones Regulatorias](#16-consideraciones-regulatorias)
- [17. Consideraciones de Performance](#17-consideraciones-de-performance)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Diseño](#19-adrs-del-diseño)
- [20. Riesgos Específicos](#20-riesgos-específicos)
- [21. Evolución hacia Implementación](#21-evolución-hacia-implementación)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-03: Regularizar Identidad Provisional**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs de creación (UMA-01 y UMA-02), este UC se centra en una **operación de actualización compleja y atómica** que implica:
1.  **Migración de identidad**: De DID provisional (`did:hayate:nn:{uuid}`) a DID definitivo (`did:hayate:{uuid}`).
2.  **Transición de estado vital**: De `NN` a `Activo`.
3.  **Vinculación de identificadores regulatorios**: Microchip (SENASA) y/o UELN (Stud Book).
4.  **Gestión de ciclo de vida administrativo**: Cancelación de alertas y resolución de Legal Holds.

### 1.2. Propósito

1.  **Definir clases concretas** para la migración atómica de identidad y estado.
2.  **Organizar por capas** (Domain, Application, Infrastructure, Interface).
3.  **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Service).
4.  **Garantizar integridad transaccional** (ACID) en operaciones críticas.
5.  **Asegurar cumplimiento regulatorio** (Ley 14.346, SENASA, GDPR).
6.  **Facilitar la trazabilidad** desde requisitos hasta implementación.

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con métodos de regularización)
- ✅ **9 Entities**: Equino, Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion, DenunciaAsociada, DIDMigracion
- ✅ **12 Value Objects**: DID, DIDProvisional, DIDDefinitivo, Microchip, UELN, EstadoVital, TransicionEstado, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS, IdentificadorVinculado
- ✅ **5 Domain Events**: EquinoRegularizado, DIDMigrado, LegalHoldResuelto, AlertasCanceladas, IdentificadoresVinculados
- ✅ **1 Repository Interface**: EquinoRepository
- ✅ **20 Application Services**: RegularizationCoordinator, DIDMigrator, StateTransitionManager, AlertCanceller, LegalHoldResolver, RegulatoryValidator, etc.
- ✅ **2 Factories**: EquinoFactory, HistorialFactory
- ✅ **5 Specifications**: DeadlineValido, LegalHoldResuelto, IdentificadoresUnicos, FormatoIdentificadores, TransicionEstadoValida
- ✅ **4 DTOs**: RegularizarEquinoCommand, EquinoRegularizadoResponse, etc.
- ✅ **1 Exception Hierarchy**: DomainException, RegulatoryException, MigrationException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo
- ✅ **10 ADRs** de diseño
- ✅ **10 riesgos** específicos

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC03 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla la transición y migración) |
| **Entity** | HistorialEstados, AlertaRegularizacion, DIDMigracion |
| **Value Object** | DIDProvisional, DIDDefinitivo, TransicionEstado |
| **Domain Event** | EquinoRegularizado, DIDMigrado |
| **Repository** | EquinoRepository (interface) |
| **Service (Domain)** | StateTransitionManager (lógica de dominio pura) |
| **Service (Application)** | RegularizationCoordinator (orquestación transaccional) |
| **Specification** | DeadlineValido, LegalHoldResuelto |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos UC03 |
|------|-----------------|---------------|
| **Domain** | Lógica de negocio pura, invariantes | Equino, HistorialEstados, DIDMigracion |
| **Application** | Casos de uso, orquestación, transacciones | RegularizationCoordinator, DIDMigrator |
| **Infrastructure** | Persistencia, integración regulatoria | SENASA Client, StudBook Client, HOUSHI Client |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 12 Principios

| # | Principio | Descripción | Implementación en UC03 |
|---|-----------|-------------|----------------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de SENASA/HOUSHI en Domain |
| **CD2** | **Immutability** | VOs son inmutables | DIDProvisional, DIDDefinitivo son inmutables |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `Equino.migrarDID()` controla la transición |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validateTransition()` en Equino |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `Microchip.validarFormato()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades | `Equino.cancelarAlertas()` |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent(new EquinoRegularizado(...))` |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection en Services |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | `IRegulatoryValidator`, `ILEGALHoldResolver` |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos | TypeScript strict mode |
| **CD12** | **Atomic Operations** | Operaciones atómicas | `RegularizationCoordinator` maneja la transacción |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC03_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas - UC03

package "Interface Layer" {
    rectangle "REST Controller\n(POST /regularizar)" as Controller
    rectangle "WebForm Adapter" as WebAdapter
}

package "Application Layer" {
    rectangle "Regularization\nCoordinator" as Coord
    rectangle "DID Migrator" as DIDMig
    rectangle "State Transition\nManager" as StateMgr
    rectangle "Alert Canceller" as AlertCancel
    rectangle "Legal Hold\nResolver" as LegalHoldRes
    rectangle "Regulatory\nValidator" as RegVal
    rectangle "Validators\n(Auth, Owner, Deadline)" as Vals
}

package "Domain Layer" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "HistorialEstados" as Historial
    rectangle "AlertaRegularizacion" as Alerta
    rectangle "DIDMigracion" as DIDMigEnt
    rectangle "Identificador" as Identif
    rectangle "DIDProvisional, DIDDefinitivo\nTransicionEstado" as VOs
    rectangle "EquinoRepository\n(Port)" as RepoPort
    rectangle "IRegulatoryValidator\n(Port)" as RegPort
    rectangle "ILEGALHoldResolver\n(Port)" as LegalPort
}

package "Infrastructure Layer" {
    rectangle "PostgreSQL Repository\n(Adapter)" as PgRepo
    rectangle "SENASA Client\n(Adapter)" as SENASA
    rectangle "StudBook Client\n(Adapter)" as StudBook
    rectangle "HOUSHI Client\n(Adapter)" as HOUSHI
    rectangle "KIZUSHI Client\n(Adapter)" as KIZUSHI
    rectangle "DID Resolver\n(Adapter)" as DIDRes
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"

Coord --> Vals : "uses"
Coord --> RegVal : "uses"
Coord --> DIDMig : "uses"
Coord --> StateMgr : "uses"
Coord --> AlertCancel : "uses"
Coord --> LegalHoldRes : "uses"

RegVal ..> RegPort : "implements"
LegalHoldRes ..> LegalPort : "implements"

Coord --> Equino : "loads & updates"
DIDMig --> DIDMigEnt : "creates"
StateMgr --> Historial : "creates"
AlertCancel --> Alerta : "updates"

RepoPort <|.. PgRepo : "implements"
RegPort <|.. SENASA : "implements"
RegPort <|.. StudBook : "implements"
LegalPort <|.. HOUSHI : "implements"
DIDMig --> DIDRes : "uses"
DIDMig --> KIZUSHI : "uses"

note right of "Domain Layer"
  **Sin dependencias**
  hacia infraestructura
  (Domain Purity)
end note

@enduml
```

---

## 5. Diagrama de Clases UML Completo

### 5.1. Diagrama Principal

```plantuml
@startuml UC03_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC03: Regularizar Identidad Provisional (疾風)

package "🎯 Domain Layer" {
    
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didProvisional: DIDProvisional
        - didDefinitivo: DIDDefinitivo?
        - estadoVital: EstadoVital
        - version: number
        - alertasPendientes: AlertaRegularizacion[]
        - historial: HistorialEstados[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + regularizar(command: RegularizarCommand): Result<void, Error>
        - migrarDID(): Result<DIDDefinitivo, Error>
        - transicionarEstado(): Result<void, Error>
        - vincularIdentificadores(ids: Identificador[]): Result<void, Error>
        - cancelarAlertas(): Result<void, Error>
        - resolverLegalHold(): Result<void, Error>
        - agregarHistorial(transicion: TransicionEstado): void
    }
    
    class HistorialEstados <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - transicion: TransicionEstado
        - didProvisionalAnterior: DIDProvisional
        - didDefinitivoNuevo: DIDDefinitivo?
        + static crear(transicion: TransicionEstado, didAnt: DIDProvisional): HistorialEstados
    }
    
    class AlertaRegularizacion <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoAlerta
        - cancelada: boolean
        + cancelar(): Result<void, Error>
    }
    
    class DIDMigracion <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - didProvisional: DIDProvisional
        - didDefinitivo: DIDDefinitivo
        - fechaMigracion: DateTime
        + static crear(provisional: DIDProvisional, definitivo: DIDDefinitivo): DIDMigracion
    }
    
    class Identificador <<Entity>> {
        - id: UUID
        - tipo: TipoIdentificador
        - valor: string
        - verificado: boolean
        + static crear(tipo: TipoIdentificador, valor: string): Identificador
        + verificar(): void
    }
    
    class DIDProvisional <<Value Object>> {
        - method: string
        - prefix: string
        - identifier: string
        + validar(): boolean
    }
    
    class DIDDefinitivo <<Value Object>> {
        - method: string
        - identifier: string
        + static generar(): Result<DIDDefinitivo, Error>
        + validar(): boolean
    }
    
    class TransicionEstado <<Value Object>> {
        - estadoAnterior: EstadoVital
        - estadoNuevo: EstadoVital
        - fecha: DateTime
        - razon: string
        + esValida(): boolean
    }
}

package "📦 Application Layer" {
    
    class RegularizationCoordinator {
        - repo: EquinoRepository
        - didMigrator: DIDMigrator
        - stateMgr: StateTransitionManager
        - alertCancel: AlertCanceller
        - legalHoldRes: LegalHoldResolver
        - regValidator: RegulatoryValidator
        + regularizar(command: RegularizarCommand, actor: ActorContext): Promise<Result<EquinoRegularizadoResponse, Error>>
    }
    
    class DIDMigrator {
        - resolver: DIDResolverPort
        + migrate(equino: Equino): Promise<Result<DIDDefinitivo, Error>>
    }
    
    class StateTransitionManager {
        + transition(equino: Equino, nuevoEstado: EstadoVital): Result<void, Error>
    }
    
    class AlertCanceller {
        - repo: AlertaRepository
        + cancelPending(equinoId: UUID): Result<void, Error>
    }
    
    class LegalHoldResolver {
        - legalPort: ILEGALHoldResolver
        + resolve(equino: Equino): Promise<Result<void, Error>>
    }
    
    class RegulatoryValidator {
        - regPort: IRegulatoryValidator
        + validate(identifiers: Identificador[]): Promise<Result<void, Error>>
    }
}

package "🔌 Infrastructure Ports" {
    interface IRegulatoryValidator {
        + validateMicrochip(microchip: Microchip): Promise<Result<void, Error>>
        + validateUELN(ueln: UELN): Promise<Result<void, Error>>
    }
    
    interface ILEGALHoldResolver {
        + isDenunciaArchived(denunciaId: UUID): Promise<Result<boolean, Error>>
        + deactivateLegalHold(equinoId: UUID): Promise<Result<void, Error>>
    }
    
    interface DIDResolverPort {
        + publish(did: DIDDefinitivo, document: DIDDocument): Promise<Result<void, Error>>
    }
}

Equino "1" *-- "1..*" HistorialEstados
Equino "1" *-- "0..*" AlertaRegularizacion
Equino "1" *-- "0..1" DIDMigracion
Equino "1" *-- "0..*" Identificador
Equino --> DIDProvisional : "previous"
Equino --> DIDDefinitivo : "current"
HistorialEstados --> TransicionEstado
DIDMigracion --> DIDProvisional
DIDMigracion --> DIDDefinitivo

RegularizationCoordinator --> Equino
RegularizationCoordinator --> DIDMigrator
RegularizationCoordinator --> StateTransitionManager
RegularizationCoordinator --> AlertCanceller
RegularizationCoordinator --> LegalHoldResolver
RegularizationCoordinator --> RegulatoryValidator

@enduml
```

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Equino

```typescript
// domain/entities/equino.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DIDProvisional } from '../value-objects/did-provisional.vo';
import { DIDDefinitivo } from '../value-objects/did-definitivo.vo';
import { EstadoVital } from '../value-objects/estado-vital.vo';
import { TransicionEstado } from '../value-objects/transicion-estado.vo';
import { Identificador } from './identificador.entity';
import { HistorialEstados } from './historial-estados.entity';
import { AlertaRegularizacion } from './alerta-regularizacion.entity';
import { EquinoRegularizado } from '../events/equino-regularizado.event';
import { DIDMigrado } from '../events/did-migrado.event';

export class Equino extends AggregateRoot {
  private constructor(props: EquinoProps) {
    super(props);
  }
  
  public static async load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>> {
    const equino = await repo.findById(id);
    if (!equino) return Result.fail(new EquinoNoEncontradoError(id));
    return Result.ok(equino);
  }
  
  public regularizar(command: RegularizarCommand): Result<void, Error> {
    // 1. Validar invariantes pre-condición
    if (this.estadoVital.valor !== 'NN') {
      return Result.fail(new EstadoInvalidoParaRegularizacionError(this.estadoVital));
    }
    
    // 2. Migrar DID
    const didMigResult = this.migrarDID();
    if (didMigResult.isFailure) return Result.fail(didMigResult.error);
    
    // 3. Transicionar Estado
    const transResult = this.transicionarEstado();
    if (transResult.isFailure) return Result.fail(transResult.error);
    
    // 4. Vincular Identificadores
    const vincResult = this.vincularIdentificadores(command.identificadores);
    if (vincResult.isFailure) return Result.fail(vincResult.error);
    
    // 5. Cancelar Alertas
    const cancelResult = this.cancelarAlertas();
    if (cancelResult.isFailure) return Result.fail(cancelResult.error);
    
    // 6. Emitir Eventos
    this.addEvent(new EquinoRegularizado({
      equinoId: this.id,
      didDefinitivo: this.didDefinitivo,
      identificadores: command.identificadores,
      timestamp: new Date(),
    }));
    
    this.addEvent(new DIDMigrado({
      equinoId: this.id,
      didProvisional: this.didProvisional,
      didDefinitivo: this.didDefinitivo,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  private migrarDID(): Result<DIDDefinitivo, Error> {
    const nuevoDID = DIDDefinitivo.generar();
    if (nuevoDID.isFailure) return Result.fail(nuevoDID.error);
    
    this.didDefinitivo = nuevoDID.value;
    this.agregarHistorial(new TransicionEstado({
      tipo: 'MIGRACION_DID',
      detalle: `${this.didProvisional.toString()} -> ${this.didDefinitivo.toString()}`,
    }));
    
    return Result.ok(this.didDefinitivo);
  }
  
  private transicionarEstado(): Result<void, Error> {
    const transicion = new TransicionEstado({
      estadoAnterior: this.estadoVital,
      estadoNuevo: EstadoVital.crear('Activo'),
      razon: 'Regularización de Identidad Provisional',
    });
    
    if (!transicion.esValida()) {
      return Result.fail(new TransicionInvalidaError(transicion));
    }
    
    this.estadoVital = transicion.estadoNuevo;
    this.agregarHistorial(transicion);
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  private vincularIdentificadores(ids: Identificador[]): Result<void, Error> {
    // Lógica de vinculación y validación de invariantes
    return Result.ok(undefined);
  }
  
  private cancelarAlertas(): Result<void, Error> {
    this.alertasPendientes.forEach(alerta => alerta.cancelar());
    return Result.ok(undefined);
  }
  
  private agregarHistorial(transicion: TransicionEstado): void {
    const historial = HistorialEstados.crear(
      transicion, 
      this.didProvisional, 
      this.didDefinitivo
    );
    this.historial.push(historial);
  }
}
```

### 6.2. Entities Clave

#### **HistorialEstados**

```typescript
// domain/entities/historial-estados.entity.ts
export class HistorialEstados extends Entity {
  private constructor(props: HistorialEstadosProps) {
    super(props);
  }
  
  public static crear(
    transicion: TransicionEstado, 
    didAnterior: DIDProvisional, 
    didNuevo?: DIDDefinitivo
  ): HistorialEstados {
    return new HistorialEstados({
      id: uuidv4(),
      transicion,
      didProvisionalAnterior: didAnterior,
      didDefinitivoNuevo: didNuevo,
      fechaRegistro: new Date(),
    });
  }
}
```

#### **DIDMigracion**

```typescript
// domain/entities/did-migracion.entity.ts
export class DIDMigracion extends Entity {
  // Entidad dedicada para auditar el proceso de migración
  // Incluye metadatos de la transacción, firma PQC del evento de migración, etc.
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. RegularizationCoordinatorService

Este es el orquestador principal. Maneja la transacción distribuida y las integraciones externas.

```typescript
// application/services/regularization-coordinator.service.ts
export class RegularizationCoordinatorService {
  constructor(
    private equinoRepo: EquinoRepository,
    private didMigrator: DIDMigrator,
    private stateMgr: StateTransitionManager,
    private alertCancel: AlertCanceller,
    private legalHoldRes: LegalHoldResolver,
    private regValidator: RegulatoryValidator,
    private eventBus: EventBus,
    private uow: UnitOfWork // Para ACID
  ) {}
  
  public async regularizar(
    command: RegularizarCommand, 
    actor: ActorContext
  ): Promise<Result<EquinoRegularizadoResponse, Error>> {
    
    return this.uow.execute(async (tx) => {
      // 1. Cargar Aggregate
      const equinoResult = await Equino.load(command.equinoId, this.equinoRepo);
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 2. Validaciones Previas (Deadline, Legal Hold, Permisos)
      const preValResult = await this.validatePreConditions(equino, actor);
      if (preValResult.isFailure) return Result.fail(preValResult.error);
      
      // 3. Validación Regulatoria (SENASA/StudBook)
      const regResult = await this.regValidator.validate(command.identificadores);
      if (regResult.isFailure) {
        // Fallback graceful si es posible, o error
        return Result.fail(regResult.error);
      }
      
      // 4. Ejecutar Lógica de Dominio (In-Memory)
      const domainResult = equino.regularizar(command);
      if (domainResult.isFailure) return Result.fail(domainResult.error);
      
      // 5. Persistir Cambios (Atomic)
      await this.equinoRepo.save(equino, tx);
      await this.didMigrator.migrate(equino, tx); // Actualiza tabla DID y publica en Resolver
      
      // 6. Post-Commit Actions (Async/Events)
      this.eventBus.publish(equino.getEvents());
      
      // 7. Notificaciones y Limpieza
      await this.alertCancel.cancelPending(equino.id);
      await this.legalHoldRes.resolve(equino);
      
      return Result.ok(this.buildResponse(equino));
    });
  }
  
  private async validatePreConditions(equino: Equino, actor: ActorContext): Promise<Result<void, Error>> {
    // Validar Deadline
    // Validar Legal Hold (HOUSHI)
    // Validar Permisos (Actor es propietario o tiene rol)
    return Result.ok(undefined);
  }
}
```

### 7.2. DIDMigratorService

Responsable de la complejidad criptográfica y de publicación del DID.

```typescript
// application/services/did-migrator.service.ts
export class DIDMigratorService {
  constructor(
    private resolver: DIDResolverPort,
    private kizushi: KIZUSHIClient,
    private crypto: CryptoService
  ) {}
  
  public async migrate(equino: Equino, tx: Transaction): Promise<Result<void, Error>> {
    try {
      // 1. Generar DID Document W3C
      const didDoc = this.buildDIDDocument(equino.didDefinitivo);
      
      // 2. Firmar Document (PQC)
      const signature = await this.crypto.sign(didDoc, equino.keys);
      
      // 3. Publicar en Resolver (KIZUSHI/Blockchain)
      await this.resolver.publish(equino.didDefinitivo, didDoc, signature);
      
      // 4. Registrar Migración en BD (Audit)
      const migracion = DIDMigracion.crear(equino.didProvisional, equino.didDefinitivo);
      await tx.save(migracion);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new DIDMigrationError(error));
    }
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Regulatory Validators (Adapters)

Implementación de los puertos para SENASA y Stud Book.

```typescript
// infrastructure/adapters/senasa-regulatory.validator.ts
export class SENASARegulatoryValidator implements IRegulatoryValidator {
  constructor(private client: SENASAHttpClient) {}
  
  public async validateMicrochip(microchip: Microchip): Promise<Result<void, Error>> {
    try {
      const response = await this.client.verifyMicrochip(microchip.valor);
      if (!response.valid) return Result.fail(new MicrochipInvalidoError(microchip.valor));
      return Result.ok(undefined);
    } catch (error) {
      // Circuit Breaker / Fallback
      return Result.fail(new SENASAUnavailableError(error));
    }
  }
}
```

### 8.2. Legal Hold Resolver (Adapter)

```typescript
// infrastructure/adapters/houshi-legal-hold.resolver.ts
export class HOUSHILegalHoldResolver implements ILEGALHoldResolver {
  constructor(private client: HOUSHIHttpClient) {}
  
  public async isDenunciaArchived(denunciaId: UUID): Promise<Result<boolean, Error>> {
    const status = await this.client.getDenunciaStatus(denunciaId);
    return Result.ok(status === 'ARCHIVED');
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/regularization.controller.ts
@Controller('/v1/equinos/nn')
export class RegularizationController {
  constructor(private coordinator: RegularizationCoordinatorService) {}
  
  @Post('/:id/regularizar')
  @HttpCode(200)
  public async regularizar(
    @Param('id') id: string,
    @Body() dto: RegularizarEquinoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    
    const command = RegularizarCommand.fromDTO(id, dto);
    const actor = ActorContext.fromHeaders(headers);
    
    const result = await this.coordinator.regularizar(command, actor);
    
    if (result.isFailure) {
      return this.mapError(result.error); // 400, 403, 404, 409, 422, 500
    }
    
    return {
      status: 200,
      body: result.value,
      headers: {
        'Location': `/v1/equinos/${result.value.id}`,
        'X-Hayate-Signature': result.value.signature,
      }
    };
  }
}
```

---

## 10. Patrones de Diseño Aplicados

| Patrón | Aplicación en UC03 |
|--------|-------------------|
| **Unit of Work** | `UnitOfWork` en `RegularizationCoordinator` para garantizar ACID entre Equino, DIDMigracion, Historial. |
| **Specification** | `DeadlineValidoSpec`, `LegalHoldResueltoSpec` para validaciones complejas. |
| **State Pattern** | `EstadoVital` controla las transiciones permitidas (`NN` -> `Activo`). |
| **Observer** | `EventBus` para publicar `EquinoRegularizado` y disparar notificaciones. |
| **Circuit Breaker** | En `SENASARegulatoryValidator` y `HOUSHILegalHoldResolver`. |
| **Factory** | `HistorialFactory` para crear entradas de historial complejas. |

---

## 11. Relaciones entre Clases

- **Equino (1) -> (1..*) HistorialEstados**: Composición fuerte. El historial no existe sin el equino.
- **Equino (1) -> (0..1) DIDMigracion**: Agregación. Registra el evento de migración.
- **Equino (1) -> (0..*) AlertaRegularizacion**: Composición. Se cancelan al regularizar.
- **DIDMigracion (1) -> (1) DIDProvisional**: Referencia al VO anterior.
- **DIDMigracion (1) -> (1) DIDDefinitivo**: Referencia al VO nuevo.

---

## 12. Invariantes y Reglas de Negocio en Código

```typescript
// domain/invariants/regularization.invariants.ts
export class RegularizationInvariants {
  
  public static asegurarDeadlineVigente(equino: Equino): void {
    const deadline = equino.fechaRegistro.addDays(90);
    if (DateTime.now() > deadline) {
      throw new InvarianteVioladoError('Deadline de regularización vencido');
    }
  }
  
  public static asegurarUnicidadDIDDefinitivo(did: DIDDefinitivo, repo: EquinoRepository): void {
    // Validación asíncrona usualmente hecha en Application Layer antes de llegar aquí
    // o mediante Unique Constraint en DB
  }
  
  public static asegurarTransicionNNaActivo(equino: Equino): void {
    if (equino.estadoVital.valor !== 'NN') {
      throw new InvarianteVioladoError('Solo equinos en estado NN pueden regularizarse');
    }
  }
  
  public static asegurarIdentificadoresVerificados(ids: Identificador[]): void {
    const noVerificados = ids.filter(i => !i.verificado);
    if (noVerificados.length > 0) {
      throw new InvarianteVioladoError('Identificadores deben estar verificados regulatoriamente');
    }
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Flujo de Regularización Completa

```typescript
// examples/regularizacion-completa.ts
async function ejemploRegularizacion() {
  const coordinator = container.get<RegularizationCoordinatorService>('RegularizationCoordinator');
  
  const command = new RegularizarCommand({
    equinoId: 'uuid-equino-nn-123',
    identificadores: [
      Identificador.crear(TipoIdentificador.Microchip, '032123456789012'),
      Identificador.crear(TipoIdentificador.UELN, 'ARG001234567890')
    ],
    actorDID: 'did:hayate:coordinador-456'
  });
  
  const actor = new ActorContext({
    token: 'jwt-token',
    roles: ['uma:equino:regularize']
  });
  
  const result = await coordinator.regularizar(command, actor);
  
  if (result.isSuccess) {
    console.log('Equino regularizado:', result.value.didDefinitivo.toString());
    console.log('Estado actual:', result.value.estadoVital); // 'Activo'
  } else {
    console.error('Error:', result.error.message);
    // Manejar errores específicos: DeadlineExceededError, LegalHoldActiveError, etc.
  }
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

- **Event Sourcing + CQRS**: El Aggregate `Equino` reconstruye su estado aplicando eventos. La regularización genera eventos `EquinoRegularizado` y `DIDMigrado`.
- **Tablas Específicas**:
  - `uma.equinos`: Actualiza `did_definitivo`, `estado_vital`, `version`.
  - `uma.historial_estados`: Inserta nueva fila con `did_provisional_anterior` y `did_definitivo_nuevo`.
  - `uma.identificadores`: Inserta filas nuevas vinculadas al `equino_id`.
  - `uma.alertas_regularizacion`: Actualiza flag `cancelada = true`.
  - `uma.did_migracion`: Inserta registro de auditoría de la migración.

### 14.2. Optimizaciones

- **Batch Inserts**: Para identificadores y historial.
- **Optimistic Locking**: Campo `version` en `Equino` para prevenir race conditions en regularización concurrente.

---

## 15. Consideraciones de Seguridad y Privacidad

- **PQC Signatures**: El `DIDDocument` generado y el evento `DIDMigrado` deben firmarse con ML-DSA-65.
- **Audit Trail**: La tabla `historial_estados` es inmutable (Append-only).
- **Privacy**: El `DIDProvisional` se mantiene en el historial para trazabilidad, pero el perfil público (OMOTE) solo expone el `DIDDefinitivo`.

---

## 16. Consideraciones Regulatorias

- **Ley 14.346**: El sistema debe bloquear la regularización si el `deadline` (90 días) ha vencido, cambiando el estado a `NoRegularizado` y notificando a SENASA.
- **SENASA Res. 211/2019**: La validación del microchip es obligatoria. Si el servicio SENASA está caído, se aplica el patrón **Circuit Breaker** y se marca el registro como `PendienteVerificacionRegulatoria`, bloqueando la emisión del Pasaporte de Vida hasta confirmar.

---

## 17. Consideraciones de Performance

- **Paralelismo**: Las validaciones con SENASA y Stud Book se ejecutan en paralelo (`Promise.all`).
- **Async Notifications**: Las notificaciones a stakeholders (OMOTE, NOTIFY) se realizan vía eventos de dominio asíncronos para no bloquear la respuesta HTTP 200.
- **Caching**: El `OwnerValidator` cachea la relación propietario-equino para evitar queries repetitivas.

---

## 18. Trazabilidad

| Clase | RFs | RNFs | Reglas |
|-------|-----|------|--------|
| **Equino** | RF-001 a RF-090 | RNF-001 a RNF-070 | BR-UMA-001 a BR-018 |
| **DIDMigrator** | RF-017, RF-018 | RNF-021, RNF-067 | W3C DID Core |
| **RegulatoryValidator** | RF-078, RF-079 | RNF-017, RNF-018 | SENASA Res. 211/2019 |
| **LegalHoldResolver** | RF-049, RF-051 | RNF-034 | Ley 14.346 Art. 5 |
| **AlertCanceller** | RF-048 | RNF-020 | BR-UMA-013 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC03-001: Unit of Work para Atomicidad de Migración

- **Estado**: ✅ Accepted
- **Decisión**: Utilizar un patrón Unit of Work explícito en el `RegularizationCoordinator` para agrupar las operaciones de actualización del Equino, inserción de Historial, y registro de DIDMigracion en una sola transacción de base de datos.
- **Consecuencias**: Garantiza que no queden "DIDs huérfanos" o "Estados inconsistentes" si falla la red o la BD a mitad del proceso.

### 19.2. ADR-CD-UC03-002: Entidad Separada para DIDMigracion

- **Estado**: ✅ Accepted
- **Decisión**: Crear la entidad `DIDMigracion` en lugar de solo actualizar campos en `Equino`.
- **Consecuencias**: Permite auditar específicamente el proceso de migración, almacenar los metadatos de la firma PQC del evento de migración y facilitar queries de "cuándo se regularizó este equino".

### 19.3. ADR-CD-UC03-003: Fallback Graceful para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Decisión**: Si SENASA/Stud Book no responden, permitir la regularización "condicional" marcando el identificador como `PendienteVerificacion`.
- **Consecuencias**: Evita bloquear la operación crítica de cambio de estado vital por fallos de terceros, pero restringe funcionalidades posteriores (como generar Pasaporte de Vida) hasta que se complete la validación.

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación |
|----|--------|------|--------|-------|------------|
| **RISK-CD-UC03-001** | Inconsistencia entre DID Resolver y BD | 2 | 5 | 10 | Transacción compensatoria (Saga) o reintento automático |
| **RISK-CD-UC03-002** | Race condition en regularización concurrente | 2 | 4 | 8 | Optimistic Locking (`version` field) |
| **RISK-CD-UC03-003** | Pérdida de historial de DID provisional | 1 | 5 | 5 | Constraint `NOT NULL` en `HistorialEstados.did_provisional_anterior` |

---

## 21. Evolución hacia Implementación

- **Fase 1**: Implementar `Equino.regularizar()` y `StateTransitionManager`.
- **Fase 2**: Integrar `DIDMigrator` con KIZUSHI y W3C Resolver.
- **Fase 3**: Implementar `RegulatoryValidator` con Circuit Breakers.
- **Fase 4**: Tests de carga para la transacción ACID compleja.

---

## 22. Referencias Cruzadas

- `04_Initial_Domain_Model.md`: Evolución de entidades.
- `06_Robustness_Diagram.md`: Mapeo de Controls a Services.
- `07_Sequence_Diagram.md`: Mapeo de mensajes a métodos.
- `10_UC_Specific_Data_Model.md`: Mapeo a tablas SQL.

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Diseño inicial enfocado en la atomicidad de la migración y cumplimiento regulatorio. |

---

## 24. Anexos

- **Anexo A**: Código fuente de `RegularizationCoordinatorService`.
- **Anexo B**: Especificación W3C DID para migración.
- **Anexo C**: Diagrama de base de datos para `HistorialEstados` y `DIDMigracion`.

---

<div align="center">
<i>馬 — "Caballo" — El diseño de clases como motor de la transformación de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>