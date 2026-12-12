# 04_Identifier_Standards — Estándares de Identificadores del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares Técnicos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Security Engineers, Integration Specialists y auditores de interoperabilidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Identificación](#2-principios-de-identificación)
- [3. Estándar DID (Decentralized Identifier)](#3-estándar-did-decentralized-identifier)
- [4. Estándar Microchip (ISO 11784/11785)](#4-estándar-microchip-iso-1178411785)
- [5. Estándar UELN (Universal Equine Life Number)](#5-estándar-ueln-universal-equine-life-number)
- [6. Nombres y Alias](#6-nombres-y-alias)
- [7. Validaciones Técnicas](#7-validaciones-técnicas)
- [8. Resolución de Identificadores](#8-resolución-de-identificadores)
- [9. Interoperabilidad con Sistemas Externos](#9-interoperabilidad-con-sistemas-externos)
- [10. Seguridad y Privacidad](#10-seguridad-y-privacidad)
- [11. Migración y Legacy](#11-migración-y-legacy)
- [12. ADRs de Identificadores](#12-adrs-de-identificadores)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Identifier Standards** establece los **estándares técnicos completos** para todos los tipos de identificadores utilizados en el motor UMA de HAYATE. Define los **formatos, validaciones, métodos de resolución, interoperabilidad y consideraciones de seguridad** para cada tipo de identificador, garantizando consistencia, unicidad y compatibilidad con estándares internacionales.

### 1.2. Propósito

1. **Definir formatos estándar** para cada tipo de identificador (DID, microchip, UELN, nombres)
2. **Establecer reglas de validación** técnicas y de negocio
3. **Especificar métodos de resolución** para identificadores descentralizados
4. **Garantizar interoperabilidad** con sistemas externos (SENASA, FEI, Stud Books)
5. **Proteger privacidad** mediante técnicas criptográficas (ZKP, hashing)
6. **Facilitar migración** desde sistemas legacy
7. **Servir como referencia** para desarrolladores, integradores y auditores

### 1.3. Alcance

Este estándar cubre:

- ✅ **DID (Decentralized Identifier)** — Identidad soberana W3C
- ✅ **Microchip** — Identificación física ISO 11784/11785
- ✅ **UELN** — Universal Equine Life Number
- ✅ **Nombres y alias** — Identificadores legibles por humanos
- ✅ **UUID v4** — Identificadores internos del sistema
- ✅ **Validaciones técnicas** — Regex, checksums, unicidad
- ✅ **Resolución** — Métodos para resolver DIDs a DID Documents
- ✅ **Interoperabilidad** — Integración con SENASA, FEI, Stud Books
- ✅ **Seguridad** — Protección contra suplantación y fraude
- ✅ **Privacidad** — ZKP, hashing, Publication Firewall

### 1.4. No Alcance

- ❌ Identidad de actores humanos (→ **HITO**)
- ❌ Identificadores de instalaciones (→ **TENPO**)
- ❌ Identificadores de documentos legales (→ **HOUSHI**)
- ❌ Identificadores de eventos (→ **KIZUSHI**)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Implementa**: identificadores como value objects |
| `03_Business_Rules_Catalog.md` | **Valida**: reglas BR-UMA-001 a BR-UMA-010 |
| `06_API_Contract_OpenAPI.md` | **Expone**: validaciones en APIs |
| `09_Cryptographic_Standards.md` (Global) | **Complementa**: firmas PQC para DIDs |
| `11_Privacy_Framework.md` (Global) | **Complementa**: ZKP para privacidad |

---

## 2. Principios de Identificación

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **ID1** | **Unicidad Global** | Cada identificador es único en todo el sistema | UUIDs, DIDs, microchips únicos |
| **ID2** | **Persistencia** | Los identificadores no cambian una vez asignados | Inmutabilidad en modelo |
| **ID3** | **Resolubilidad** | Los identificadores pueden resolverse a información | DID resolution, API lookups |
| **ID4** | **Verificabilidad** | Los identificadores pueden verificarse criptográficamente | Firmas PQC, ZKP proofs |
| **ID5** | **Interoperabilidad** | Compatibles con estándares internacionales | W3C, ISO, FEI |
| **ID6** | **Privacidad** | No revelan información sensible sin consentimiento | ZKP, hashing, Publication Firewall |
| **ID7** | **Multi-Identifier** | Un equino puede tener múltiples identificadores | Entity-identifier relationship |
| **ID8** | **Human-Readable** | Algunos identificadores son legibles por humanos | Nombres, alias |
| **ID9** | **Machine-Readable** | Todos los identificadores son procesables por máquinas | Formatos estandarizados |
| **ID10** | **Future-Proof** | Diseñados para durar 20+ años | PQC, LTV, versionado |

### 2.2. Comparación: Identificadores Tradicionales vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | IDs auto-incrementales | DIDs, UUIDs, estándares internacionales |
| **Unicidad** | Por base de datos | Global (DID, microchip, UELN) |
| **Resolución** | Query a BD | DID resolution, APIs federadas |
| **Verificación** | Confianza en BD | Firmas criptográficas PQC |
| **Privacidad** | Expone datos | ZKP, hashing selectivo |
| **Interoperabilidad** | Propietario | Estándares W3C, ISO, FEI |
| **Persistencia** | Puede cambiar | Inmutable por diseño |
| **Legibilidad** | Solo máquinas | Nombres + alias para humanos |

---

## 3. Estándar DID (Decentralized Identifier)

### 3.1. Especificación W3C DID Core

**Referencia:** https://www.w3.org/TR/did-core/

**Formato:**

```
did:<method>:<method-specific-id>
```

**Para HAYATE:**

```
did:hayate:<uuid-v4>
```

**Ejemplo:**

```
did:hayate:550e8400-e29b-41d4-a716-446655440000
```

### 3.2. Estructura del DID

| Componente | Descripción | Ejemplo |
|------------|-------------|---------|
| **Scheme** | Siempre `did` | `did` |
| **Method** | Método de resolución | `hayate` |
| **Method-Specific-ID** | Identificador único | `550e8400-e29b-41d4-a716-446655440000` |

### 3.3. DID Document

**Estructura:**

```json
{
  "@context": "https://www.w3.org/ns/did/v1",
  "id": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
  "controller": "did:hayate:user-123",
  "verificationMethod": [
    {
      "id": "did:hayate:550e8400-e29b-41d4-a716-446655440000#keys-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
      "publicKeyMultibase": "z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"
    },
    {
      "id": "did:hayate:550e8400-e29b-41d4-a716-446655440000#keys-2",
      "type": "MLDSA65VerificationKey2024",
      "controller": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
      "publicKeyMultibase": "z6Mk..."
    }
  ],
  "authentication": [
    "did:hayate:550e8400-e29b-41d4-a716-446655440000#keys-1",
    "did:hayate:550e8400-e29b-41d4-a716-446655440000#keys-2"
  ],
  "service": [
    {
      "id": "did:hayate:550e8400-e29b-41d4-a716-446655440000#profile",
      "type": "EquinoProfile",
      "serviceEndpoint": "https://api.hayate.io/v1/equinos/550e8400-e29b-41d4-a716-446655440000"
    }
  ]
}
```

### 3.4. Método de Resolución `did:hayate`

**Endpoint de resolución:**

```
GET https://resolver.hayate.io/1.0/identifiers/{did}
```

**Ejemplo:**

```bash
curl https://resolver.hayate.io/1.0/identifiers/did:hayate:550e8400-e29b-41d4-a716-446655440000
```

**Respuesta:**

```json
{
  "didDocument": { ... },
  "didDocumentMetadata": {
    "created": "2026-12-10T14:30:00Z",
    "updated": "2026-12-10T14:30:00Z",
    "versionId": "1"
  },
  "didResolutionMetadata": {
    "contentType": "application/did+ld+json",
    "retrieved": "2026-12-10T15:00:00Z"
  }
}
```

### 3.5. Implementación en TypeScript

```typescript
// did.ts
import { v4 as uuidv4 } from 'uuid';

class DID {
  private static readonly METHOD = 'hayate';
  private static readonly DID_REGEX = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  
  constructor(private readonly identifier: string) {
    if (!DID.DID_REGEX.test(`did:${DID.METHOD}:${identifier}`)) {
      throw new Error(`Invalid DID identifier: ${identifier}`);
    }
  }
  
  public static create(): DID {
    return new DID(uuidv4());
  }
  
  public static parse(didString: string): DID {
    if (!didString.startsWith(`did:${DID.METHOD}:`)) {
      throw new Error(`Invalid DID scheme: ${didString}`);
    }
    
    const identifier = didString.replace(`did:${DID.METHOD}:`, '');
    return new DID(identifier);
  }
  
  public toString(): string {
    return `did:${DID.METHOD}:${this.identifier}`;
  }
  
  public getIdentifier(): string {
    return this.identifier;
  }
  
  public async resolve(): Promise<DIDDocument> {
    const response = await fetch(`https://resolver.hayate.io/1.0/identifiers/${this.toString()}`);
    
    if (!response.ok) {
      throw new Error(`DID resolution failed: ${response.statusText}`);
    }
    
    return response.json();
  }
  
  public equals(other: DID): boolean {
    return this.identifier === other.identifier;
  }
}

// Usage
const did = DID.create();
console.log(did.toString()); // "did:hayate:550e8400-e29b-41d4-a716-446655440000"

const resolved = await did.resolve();
console.log(resolved.didDocument);
```

### 3.6. Validaciones

| Validación | Regla | Implementación |
|------------|-------|----------------|
| **Formato** | `did:hayate:{uuid-v4}` | Regex validation |
| **Unicidad** | No duplicados en sistema | Database unique constraint |
| **Inmutabilidad** | No se puede cambiar | Immutable value object |
| **Resolución** | Debe resolverse a DID Document | HTTP resolver endpoint |
| **Firma** | DID Document firmado con PQC | Ed25519 + ML-DSA-65 |

---

## 4. Estándar Microchip (ISO 11784/11785)

### 4.1. Especificación ISO

**Referencia:** ISO 11784/11785 — Radio frequency identification of animals

**Formato:** 15 dígitos numéricos

**Estructura:**

```
[Country Code 3][Manufacturer Code 4][Serial Number 8]
```

**Ejemplo:**

```
032 1234 56789012
```

- **Country Code:** `032` (Argentina)
- **Manufacturer Code:** `1234` (fabricante del microchip)
- **Serial Number:** `56789012` (número único)

### 4.2. Códigos de País (ISO 3166-1 numeric)

| País | Código | Ejemplo |
|------|--------|---------|
| **Argentina** | 032 | `032...` |
| **Brasil** | 076 | `076...` |
| **Chile** | 152 | `152...` |
| **Uruguay** | 858 | `858...` |
| **Estados Unidos** | 840 | `840...` |
| **Unión Europea** | Varios | Depende del país |

### 4.3. Validación de Microchip

**Regex:**

```typescript
const MICROCHIP_REGEX = /^[0-9]{15}$/;
```

**Checksum (Luhn Algorithm):**

```typescript
class MicrochipValidator {
  private static readonly MICROCHIP_REGEX = /^[0-9]{15}$/;
  
  public static validar(microchip: string): Result<void, Error> {
    // 1. Validar formato
    if (!MicrochipValidator.MICROCHIP_REGEX.test(microchip)) {
      return Result.fail(new ValidationError(
        'BR-UMA-001',
        'El microchip debe tener exactamente 15 dígitos numéricos'
      ));
    }
    
    // 2. Validar checksum (Luhn)
    if (!MicrochipValidator.validarChecksum(microchip)) {
      return Result.fail(new ValidationError(
        'BR-UMA-001-CHECKSUM',
        'El microchip tiene un checksum inválido'
      ));
    }
    
    // 3. Validar código de país
    const countryCode = microchip.substring(0, 3);
    if (!MicrochipValidator.esCodigoPaisValido(countryCode)) {
      return Result.fail(new ValidationError(
        'BR-UMA-001-COUNTRY',
        `Código de país inválido: ${countryCode}`
      ));
    }
    
    return Result.ok(undefined);
  }
  
  private static validarChecksum(microchip: string): boolean {
    // Implementación del algoritmo de Luhn
    let sum = 0;
    let isEven = false;
    
    for (let i = microchip.length - 1; i >= 0; i--) {
      let digit = parseInt(microchip[i], 10);
      
      if (isEven) {
        digit *= 2;
        if (digit > 9) {
          digit -= 9;
        }
      }
      
      sum += digit;
      isEven = !isEven;
    }
    
    return sum % 10 === 0;
  }
  
  private static esCodigoPaisValido(countryCode: string): boolean {
    const codigosValidos = ['032', '076', '152', '858', '840']; // Ejemplo
    return codigosValidos.includes(countryCode);
  }
  
  public static getCodigoPais(microchip: string): string {
    return microchip.substring(0, 3);
  }
  
  public static getCodigoFabricante(microchip: string): string {
    return microchip.substring(3, 7);
  }
  
  public static getNumeroSerial(microchip: string): string {
    return microchip.substring(7, 15);
  }
}
```

### 4.4. Verificación con SENASA

**Endpoint:**

```
POST https://api.senasa.gob.ar/v1/microchips/verificar
```

**Request:**

```json
{
  "microchip": "032123456789012"
}
```

**Response:**

```json
{
  "valido": true,
  "registrado": true,
  "propietario": {
    "nombre": "Juan Pérez",
    "documento": "12345678"
  },
  "equino": {
    "nombre": "Relámpago",
    "raza": "Criollo",
    "fechaNacimiento": "2020-05-15"
  },
  "fechaRegistro": "2020-06-01"
}
```

**Implementación:**

```typescript
// senasa-integration.ts
class SENASAIntegration {
  private static readonly API_URL = 'https://api.senasa.gob.ar/v1';
  
  public static async verificarMicrochip(microchip: string): Promise<Result<SENASAResponse, Error>> {
    try {
      const response = await fetch(`${SENASAIntegration.API_URL}/microchips/verificar`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${SENASA_API_KEY}`
        },
        body: JSON.stringify({ microchip })
      });
      
      if (!response.ok) {
        return Result.fail(new SENASAError(`SENASA API error: ${response.statusText}`));
      }
      
      const data = await response.json();
      return Result.ok(data);
    } catch (error) {
      return Result.fail(new SENASAError(`SENASA integration failed: ${error.message}`));
    }
  }
}
```

### 4.5. Consideraciones de Privacidad

**Problema:** El microchip puede usarse para rastrear ubicación del equino y propietario.

**Solución:**

1. **Hashing para búsquedas públicas:**

```typescript
const microchipHash = await calcularSHA512(microchip);
// Usar hash en lugar de microchip plano en APIs públicas
```

2. **ZKP para verificación sin revelar:**

```typescript
// Probar que se posee el microchip sin revelarlo
const zkpProof = await generarZKP({
  statement: 'Poseo el microchip registrado para este equino',
  privateInput: microchip,
  publicInput: microchipHash
});
```

3. **Publication Firewall:**

```typescript
// En perfiles públicos, nunca mostrar microchip completo
const microchipPublico = `${microchip.substring(0, 3)}****${microchip.substring(12, 15)}`;
// Ejemplo: "032****012"
```

---

## 5. Estándar UELN (Universal Equine Life Number)

### 5.1. Especificación WAHO

**Referencia:** World Arabian Horse Organization (WAHO) — UELN Standard

**Formato:** 15 caracteres alfanuméricos

**Estructura:**

```
[Country Code 3][Breed Code 3][Serial Number 9]
```

**Ejemplo:**

```
ARG001234567890
```

- **Country Code:** `ARG` (Argentina)
- **Breed Code:** `001` (Criollo)
- **Serial Number:** `234567890`

### 5.2. Códigos de País (ISO 3166-1 alpha-3)

| País | Código | Ejemplo |
|------|--------|---------|
| **Argentina** | ARG | `ARG...` |
| **Brasil** | BRA | `BRA...` |
| **Chile** | CHL | `CHL...` |
| **Uruguay** | URY | `URY...` |
| **Estados Unidos** | USA | `USA...` |
| **Reino Unido** | GBR | `GBR...` |

### 5.3. Códigos de Raza (Ejemplo)

| Raza | Código | Organización |
|------|--------|--------------|
| **Criollo** | 001 | Federación Gaucha Argentina |
| **Árabe** | 002 | WAHO |
| **Pura Sangre Inglés** | 003 | Stud Book Argentino |
| **Cuarto de Milla** | 004 | AQHA Argentina |
| **Appaloosa** | 005 | ApHC Argentina |

### 5.4. Validación de UELN

**Regex:**

```typescript
const UELN_REGEX = /^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/;
```

**Implementación:**

```typescript
class UELNValidator {
  private static readonly UELN_REGEX = /^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/;
  private static readonly COUNTRY_CODES = ['ARG', 'BRA', 'CHL', 'URY', 'USA', 'GBR'];
  
  public static validar(ueln: string): Result<void, Error> {
    // 1. Validar formato
    if (!UELNValidator.UELN_REGEX.test(ueln)) {
      return Result.fail(new ValidationError(
        'BR-UMA-004',
        'UELN debe tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial)'
      ));
    }
    
    // 2. Validar código de país
    const countryCode = ueln.substring(0, 3);
    if (!UELNValidator.COUNTRY_CODES.includes(countryCode)) {
      return Result.fail(new ValidationError(
        'BR-UMA-004-COUNTRY',
        `Código de país inválido: ${countryCode}`
      ));
    }
    
    // 3. Validar código de raza
    const breedCode = ueln.substring(3, 6);
    if (!UELNValidator.esCodigoRazaValido(countryCode, breedCode)) {
      return Result.fail(new ValidationError(
        'BR-UMA-004-BREED',
        `Código de raza inválido para ${countryCode}: ${breedCode}`
      ));
    }
    
    return Result.ok(undefined);
  }
  
  private static esCodigoRazaValido(countryCode: string, breedCode: string): boolean {
    // Consultar base de datos de razas registradas por país
    // Implementación simplificada
    return true; // Placeholder
  }
  
  public static getCodigoPais(ueln: string): string {
    return ueln.substring(0, 3);
  }
  
  public static getCodigoRaza(ueln: string): string {
    return ueln.substring(3, 6);
  }
  
  public static getNumeroSerial(ueln: string): string {
    return ueln.substring(6, 15);
  }
}
```

### 5.5. Registro en Stud Books

**Proceso de registro:**

1. **Solicitud:** Criador solicita UELN a Stud Book oficial
2. **Validación:** Stud Book verifica genealogía y documentos
3. **Asignación:** Stud Book asigna UELN único
4. **Registro en HAYATE:** UELN se vincula al DID del equino
5. **Sincronización:** HAYATE sincroniza con Stud Book vía TSUNAGU

**API de registro:**

```typescript
// studbook-integration.ts
class StudBookIntegration {
  public static async registrarUELN(
    equinoDID: DID,
    genealogia: Genealogia,
    documentos: DocumentoEquino[]
  ): Promise<Result<string, Error>> {
    // 1. Validar genealogía
    const genealogiaValida = await StudBookIntegration.validarGenealogia(genealogia);
    if (genealogiaValida.isFailure) {
      return Result.fail(genealogiaValida.error);
    }
    
    // 2. Enviar solicitud a Stud Book
    const response = await fetch('https://api.studbook.org.ar/v1/ueln/registrar', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${STUDBOOK_API_KEY}`
      },
      body: JSON.stringify({
        equinoDID: equinoDID.toString(),
        genealogia: genealogia.toStudBookFormat(),
        documentos: documentos.map(d => d.toStudBookFormat())
      })
    });
    
    if (!response.ok) {
      return Result.fail(new StudBookError(`Registration failed: ${response.statusText}`));
    }
    
    const data = await response.json();
    return Result.ok(data.ueln);
  }
}
```

---

## 6. Nombres y Alias

### 6.1. Nombres Oficiales

**Reglas:**

1. **Longitud:** 1-100 caracteres
2. **Caracteres permitidos:** Letras (a-z, A-Z, áéíóúñ), espacios, guiones, apóstrofes
3. **Unicidad:** No es obligatoria (puede haber equinos con mismo nombre)
4. **Obligatoriedad:** Requerido para equinos en estado Activo

**Regex:**

```typescript
const NOMBRE_REGEX = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-']{1,100}$/;
```

**Validación:**

```typescript
class NombreValidator {
  private static readonly NOMBRE_REGEX = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-']{1,100}$/;
  
  public static validar(nombre: string): Result<void, Error> {
    if (!NombreValidator.NOMBRE_REGEX.test(nombre)) {
      return Result.fail(new ValidationError(
        'BR-UMA-008',
        'Nombre debe tener 1-100 caracteres, solo letras, espacios, guiones y apóstrofes'
      ));
    }
    
    // Validar que no sea solo espacios
    if (nombre.trim().length === 0) {
      return Result.fail(new ValidationError(
        'BR-UMA-008-EMPTY',
        'Nombre no puede ser solo espacios'
      ));
    }
    
    return Result.ok(undefined);
  }
}
```

### 6.2. Alias

**Propósito:** Nombres alternativos por los que se conoce al equino (apodos, nombres de competición, etc.)

**Reglas:**

1. **Cantidad máxima:** 5 alias simultáneos
2. **Formato:** Mismo que nombres oficiales
3. **Unicidad:** No requerida
4. **Visibilidad:** Controlada por propietario

**Implementación:**

```typescript
class AliasManager {
  private static readonly MAX_ALIAS = 5;
  
  public static async agregarAlias(
    equinoDID: DID,
    alias: string,
    actorDID: DID
  ): Promise<Result<void, Error>> {
    // 1. Validar formato
    const validacion = NombreValidator.validar(alias);
    if (validacion.isFailure) {
      return Result.fail(validacion.error);
    }
    
    // 2. Verificar límite
    const equino = await equinoRepository.findByDID(equinoDID);
    if (equino.alias.length >= AliasManager.MAX_ALIAS) {
      return Result.fail(new ValidationError(
        'BR-UMA-009',
        `Máximo ${AliasManager.MAX_ALIAS} alias permitidos`
      ));
    }
    
    // 3. Verificar que no existe
    const existe = equino.alias.some(a => a.valor.toLowerCase() === alias.toLowerCase());
    if (existe) {
      return Result.fail(new ValidationError(
        'BR-UMA-009-DUPLICATE',
        'Este alias ya está registrado'
      ));
    }
    
    // 4. Agregar alias
    equino.agregarAlias({
      valor: alias,
      fechaCreacion: new Date(),
      creadoPor: actorDID
    });
    
    await equinoRepository.save(equino);
    
    return Result.ok(undefined);
  }
  
  public static async eliminarAlias(
    equinoDID: DID,
    aliasId: string,
    actorDID: DID
  ): Promise<Result<void, Error>> {
    const equino = await equinoRepository.findByDID(equinoDID);
    
    // Verificar permisos
    if (!equino.esPropietario(actorDID)) {
      return Result.fail(new AuthorizationError('Solo el propietario puede eliminar alias'));
    }
    
    equino.eliminarAlias(aliasId);
    await equinoRepository.save(equino);
    
    return Result.ok(undefined);
  }
}
```

### 6.3. Nombres de Competición (FEI)

**Formato específico para competiciones FEI:**

```
[NOMBRE OFICIAL] [AÑO NACIMIENTO] [PAÍS]
```

**Ejemplo:**

```
RELÁMPAGO 2020 ARG
```

**Validación:**

```typescript
class FEINameValidator {
  public static validarFEIName(nombre: string, anioNacimiento: number, pais: string): Result<void, Error> {
    // Formato: NOMBRE AÑO PAÍS
    const regex = /^[A-ZÁÉÍÓÚÑ\s]+ \d{4} [A-Z]{3}$/;
    
    if (!regex.test(nombre)) {
      return Result.fail(new ValidationError(
        'FEI-NAME-FORMAT',
        'Nombre FEI debe tener formato: NOMBRE AÑO PAÍS'
      ));
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 7. Validaciones Técnicas

### 7.1. Tabla de Validaciones

| Identificador | Formato | Longitud | Regex | Checksum | Unicidad |
|---------------|---------|----------|-------|----------|----------|
| **DID** | `did:hayate:{uuid}` | 45 chars | `^did:hayate:[0-9a-f-]{36}$` | N/A | Global |
| **Microchip** | 15 dígitos | 15 chars | `^[0-9]{15}$` | Luhn | Global |
| **UELN** | 3 letras + 3 alfanum + 9 dígitos | 15 chars | `^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$` | N/A | Global |
| **Nombre** | Texto legible | 1-100 chars | `^[a-zA-Záéíóúñ\s\-']{1,100}$` | N/A | No requerida |
| **Alias** | Texto legible | 1-100 chars | Mismo que nombre | N/A | No requerida |
| **UUID v4** | Hex con guiones | 36 chars | `^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$` | N/A | Global |

### 7.2. Validación Compuesta

```typescript
// identifier-validator.ts
class IdentifierValidator {
  public static async validarIdentificador(
    tipo: TipoIdentificador,
    valor: string,
    equinoDID?: DID
  ): Promise<Result<void, Error>> {
    switch (tipo) {
      case TipoIdentificador.DID:
        return DIDValidator.validar(valor);
      
      case TipoIdentificador.Microchip:
        const microchipValido = MicrochipValidator.validar(valor);
        if (microchipValido.isFailure) {
          return microchipValido;
        }
        
        // Verificar unicidad
        const existe = await equinoRepository.existsByMicrochip(valor);
        if (existe && (!equinoDID || !(await equinoRepository.esMismoEquino(equinoDID, valor)))) {
          return Result.fail(new ValidationError('BR-UMA-002', 'Microchip ya registrado en otro equino'));
        }
        
        return Result.ok(undefined);
      
      case TipoIdentificador.UELN:
        const uelnValido = UELNValidator.validar(valor);
        if (uelnValido.isFailure) {
          return uelnValido;
        }
        
        // Verificar unicidad
        const existeUELN = await equinoRepository.existsByUELN(valor);
        if (existeUELN && (!equinoDID || !(await equinoRepository.esMismoEquino(equinoDID, valor)))) {
          return Result.fail(new ValidationError('BR-UMA-007', 'UELN ya registrado en otro equino'));
        }
        
        return Result.ok(undefined);
      
      case TipoIdentificador.Nombre:
        return NombreValidator.validar(valor);
      
      default:
        return Result.fail(new ValidationError('UNKNOWN_TYPE', `Tipo de identificador desconocido: ${tipo}`));
    }
  }
}
```

### 7.3. Validación en API Layer

```typescript
// api-validation.ts
import { Request, Response, NextFunction } from 'express';

export function validateIdentifier(tipo: TipoIdentificador, campo: string) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const valor = req.body[campo];
    
    if (!valor) {
      return res.status(400).json({
        error: {
          code: 'MISSING_IDENTIFIER',
          message: `Campo ${campo} es obligatorio`
        }
      });
    }
    
    const result = await IdentifierValidator.validarIdentificador(tipo, valor);
    
    if (result.isFailure) {
      return res.status(400).json({
        error: {
          code: 'INVALID_IDENTIFIER',
          message: result.error.message,
          field: campo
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
  validateIdentifier(TipoIdentificador.Microchip, 'microchip'),
  validateIdentifier(TipoIdentificador.Nombre, 'nombre'),
  equinoController.create
);
```

---

## 8. Resolución de Identificadores

### 8.1. Métodos de Resolución

| Identificador | Método de Resolución | Endpoint | Protocolo |
|---------------|---------------------|----------|-----------|
| **DID** | DID Resolution | `https://resolver.hayate.io/1.0/identifiers/{did}` | HTTPS + JSON-LD |
| **Microchip** | API Lookup | `https://api.hayate.io/v1/equinos/microchip/{microchip}` | HTTPS + JSON |
| **UELN** | API Lookup | `https://api.hayate.io/v1/equinos/ueln/{ueln}` | HTTPS + JSON |
| **Nombre** | Search API | `https://api.hayate.io/v1/equinos/search?nombre={nombre}` | HTTPS + JSON |

### 8.2. DID Resolution Protocol

**Flujo:**

```plantuml
@startuml DID_Resolution
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title DID Resolution Protocol — HAYATE (疾風)

actor "Client" as Client
participant "DID Resolver" as Resolver
participant "UMA Database" as Database
participant "KIZUSHI" as KIZUSHI

Client -> Resolver : "1. GET /1.0/identifiers/{did}"
Resolver -> Resolver : "2. Parse DID"
Resolver -> Database : "3. Query DID Document"
Database --> Resolver : "4. Return DID Document"
Resolver -> KIZUSHI : "5. Verify signature (PQC)"
KIZUSHI --> Resolver : "6. Signature valid"
Resolver -> Resolver : "7. Add metadata"
Resolver --> Client : "8. Return DID Document + metadata"

note right of Resolver
  **DID Resolver:**
  - Cache de 5 minutos
  - Rate limiting: 100 req/min
  - Authentication optional
end note

@enduml
```

**Implementación:**

```typescript
// did-resolver.ts
class DIDResolver {
  private static readonly CACHE_TTL = 5 * 60 * 1000; // 5 minutos
  private static readonly RATE_LIMIT = 100; // requests per minute
  private cache: Map<string, { document: DIDDocument; timestamp: number }> = new Map();
  
  public async resolve(did: DID): Promise<Result<DIDResolutionResult, Error>> {
    // 1. Check cache
    const cached = this.cache.get(did.toString());
    if (cached && Date.now() - cached.timestamp < DIDResolver.CACHE_TTL) {
      return Result.ok({
        didDocument: cached.document,
        didDocumentMetadata: { retrieved: new Date() },
        didResolutionMetadata: { contentType: 'application/did+ld+json', cached: true }
      });
    }
    
    // 2. Query database
    const equino = await equinoRepository.findByDID(did);
    if (!equino) {
      return Result.fail(new DIDNotFoundError(did));
    }
    
    // 3. Build DID Document
    const didDocument = equino.toDIDDocument();
    
    // 4. Verify signature
    const signatureValid = await this.verifySignature(didDocument);
    if (!signatureValid) {
      return Result.fail(new DIDSignatureInvalidError(did));
    }
    
    // 5. Cache result
    this.cache.set(did.toString(), { document: didDocument, timestamp: Date.now() });
    
    return Result.ok({
      didDocument,
      didDocumentMetadata: {
        created: equino.fechaRegistro,
        updated: equino.fechaActualizacion,
        versionId: equino.version.toString()
      },
      didResolutionMetadata: {
        contentType: 'application/did+ld+json',
        retrieved: new Date(),
        cached: false
      }
    });
  }
  
  private async verifySignature(didDocument: DIDDocument): Promise<boolean> {
    // Verify PQC signature on DID Document
    const signature = didDocument.proof;
    if (!signature) {
      return false;
    }
    
    return await verificarFirmaPQC(signature, didDocument);
  }
}
```

### 8.3. Rate Limiting y Cache

**Configuración:**

```yaml
# did-resolver-config.yaml
resolver:
  cache:
    enabled: true
    ttl: 300 # seconds
    max_size: 10000
  
  rate_limiting:
    enabled: true
    requests_per_minute: 100
    burst_size: 20
  
  authentication:
    required: false
    api_key_header: "X-API-Key"
  
  logging:
    level: "info"
    include_resolved_documents: false
```

---

## 9. Interoperabilidad con Sistemas Externos

### 9.1. Matriz de Interoperabilidad

| Sistema Externo | Identificador Usado | Método de Integración | Frecuencia |
|-----------------|---------------------|----------------------|------------|
| **SENASA** | Microchip | API REST | Real-time |
| **FEI** | UELN + Nombre FEI | API REST + Webhooks | Por competición |
| **Stud Books** | UELN | API REST | Por registro |
| **Laboratorios DNA** | Microchip + UELN | API REST + File upload | Por análisis |
| **Aseguradoras** | DID + Microchip | API REST | Por póliza |
| **Veterinarias** | DID | FHIR API | Por consulta |

### 9.2. Mapeo de Identificadores

```typescript
// identifier-mapping.ts
class IdentifierMapping {
  public static async mapearASenasa(equinoDID: DID): Promise<Result<string, Error>> {
    const equino = await equinoRepository.findByDID(equinoDID);
    const microchip = equino.obtenerMicrochip();
    
    if (!microchip) {
      return Result.fail(new IdentifierNotFoundError('Microchip no encontrado'));
    }
    
    return Result.ok(microchip.valor);
  }
  
  public static async mapearAFEI(equinoDID: DID): Promise<Result<FEIIdentifier, Error>> {
    const equino = await equinoRepository.findByDID(equinoDID);
    
    const feiIdentifier: FEIIdentifier = {
      ueln: equino.obtenerUELN()?.valor,
      nombreFEI: `${equino.nombre.toUpperCase()} ${equino.fechaNacimiento.getFullYear()} ${equino.pais}`,
      did: equinoDID.toString()
    };
    
    return Result.ok(feiIdentifier);
  }
  
  public static async mapearAStudBook(equinoDID: DID): Promise<Result<StudBookIdentifier, Error>> {
    const equino = await equinoRepository.findByDID(equinoDID);
    
    return Result.ok({
      ueln: equino.obtenerUELN()?.valor,
      studBook: equino.genealogia?.studBook,
      numeroRegistro: equino.genealogia?.numeroRegistro
    });
  }
}
```

### 9.3. Sincronización Bidireccional

**Flujo de sincronización:**

```plantuml
@startuml Identifier_Sync
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Sincronización de Identificadores — HAYATE (疾風)

participant "HAYATE UMA" as HAYATE
participant "SENASA" as SENASA
participant "FEI" as FEI
participant "Stud Book" as StudBook

HAYATE -> SENASA : "1. Registrar microchip"
SENASA --> HAYATE : "2. Confirmación + código SENASA"

HAYATE -> FEI : "3. Registrar para competición"
FEI --> HAYATE : "4. FEI ID + nombre FEI"

HAYATE -> StudBook : "5. Registrar genealogía"
StudBook --> HAYATE : "6. UELN + número registro"

note right of HAYATE
  **Sincronización:**
  - Bidireccional
  - Event-driven
  - Con retry logic
  - Audit trail en KIZUSHI
end note

@enduml
```

---

## 10. Seguridad y Privacidad

### 10.1. Amenazas y Mitigaciones

| Amenaza | Impacto | Probabilidad | Mitigación |
|---------|---------|--------------|------------|
| **Suplantación de DID** | Alto | Media | Firmas PQC + DID Document verification |
| **Clonación de microchip** | Alto | Baja | Checksum Luhn + verificación SENASA |
| **Falsificación de UELN** | Alto | Baja | Validación con Stud Book oficial |
| **Exposición de PII** | Alto | Media | ZKP, hashing, Publication Firewall |
| **Enumeración de identificadores** | Medio | Alta | Rate limiting, no sequential IDs |
| **Ataque de resolución DID** | Medio | Baja | Cache, rate limiting, WAF |

### 10.2. Protección de Identificadores en APIs Públicas

**Reglas:**

1. **Nunca exponer microchip completo** en perfiles públicos
2. **Usar hashing SHA-512** para búsquedas públicas
3. **ZKP para verificaciones** sin revelar identificador
4. **Rate limiting** en endpoints de resolución

**Implementación:**

```typescript
// privacy-protection.ts
class IdentifierPrivacy {
  public static sanitizarMicrochip(microchip: string): string {
    // Mostrar solo primeros 3 y últimos 3 dígitos
    return `${microchip.substring(0, 3)}****${microchip.substring(12, 15)}`;
  }
  
  public static sanitizarUELN(ueln: string): string {
    // Mostrar solo código de país
    return `${ueln.substring(0, 3)}************`;
  }
  
  public static hashParaBusquedaPublica(identificador: string): string {
    return calcularSHA512(identificador);
  }
  
  public static async generarZKPVerificacion(
    identificador: string,
    statement: string
  ): Promise<string> {
    const zkp = await generarZKP({
      statement,
      privateInput: identificador,
      publicInput: this.hashParaBusquedaPublica(identificador)
    });
    
    return zkp.proof;
  }
}
```

### 10.3. Audit Trail de Acceso a Identificadores

**Registro en KIZUSHI:**

```typescript
// identifier-audit.ts
class IdentifierAudit {
  public static async logAcceso(
    identificador: string,
    tipo: TipoIdentificador,
    actorDID: DID,
    proposito: string
  ): Promise<void> {
    await kizushiService.logEvent({
      type: 'IdentifierAccessed',
      identifier: this.hashParaBusquedaPublica(identificador),
      identifierType: tipo,
      actorDID: actorDID.toString(),
      purpose: proposito,
      timestamp: new Date(),
      firmaPQC: await signWithPQC(identificador)
    });
  }
}
```

---

## 11. Migración y Legacy

### 11.1. Estrategia de Migración

**De sistemas legacy a HAYATE:**

1. **Extracción:** Exportar datos de sistema legacy
2. **Transformación:** Mapear identificadores legacy a estándares HAYATE
3. **Validación:** Verificar unicidad y formato
4. **Carga:** Importar a HAYATE con DID generation
5. **Verificación:** Validar integridad post-migración

### 11.2. Mapeo de Identificadores Legacy

```typescript
// legacy-migration.ts
class LegacyMigration {
  public static async migrarEquinoLegacy(legacyData: LegacyEquinoData): Promise<Result<DID, Error>> {
    // 1. Generar DID
    const did = DID.create();
    
    // 2. Migrar microchip
    let microchip: Microchip | null = null;
    if (legacyData.microchip) {
      const validacion = MicrochipValidator.validar(legacyData.microchip);
      if (validacion.isFailure) {
        return Result.fail(validacion.error);
      }
      microchip = Microchip.crear(legacyData.microchip).value;
    }
    
    // 3. Migrar UELN
    let ueln: UELN | null = null;
    if (legacyData.ueln) {
      const validacion = UELNValidator.validar(legacyData.ueln);
      if (validacion.isFailure) {
        return Result.fail(validacion.error);
      }
      ueln = UELN.crear(legacyData.ueln).value;
    }
    
    // 4. Crear equino en HAYATE
    const equino = Equino.crear({
      did,
      nombre: legacyData.nombre,
      microchip,
      ueln,
      fechaNacimiento: legacyData.fechaNacimiento,
      estadoVital: EstadoVital.Activo
    });
    
    await equinoRepository.save(equino);
    
    // 5. Log migración
    await kizushiService.logEvent({
      type: 'EquinoMigradoDesdeLegacy',
      legacyId: legacyData.id,
      nuevoDID: did.toString(),
      timestamp: new Date()
    });
    
    return Result.ok(did);
  }
}
```

### 11.3. Coexistencia de Identificadores

**Durante migración, el sistema soporta:**

- ✅ Identificadores legacy (solo lectura)
- ✅ Identificadores HAYATE (lectura/escritura)
- ✅ Mapeo bidireccional entre legacy y HAYATE

**Deprecación:**

- Legacy IDs se marcan como `deprecated` después de 12 meses
- Se notifican a usuarios para actualizar referencias
- Después de 24 meses, legacy IDs se archivan (solo consulta histórica)

---

## 12. ADRs de Identificadores

### 12.1. ADR-ID-001: DID como Identificador Primario

- **Estado**: Aceptado
- **Contexto:** Necesidad de identidad soberana, descentralizada y verificable criptográficamente.
- **Decisión:** Usar W3C DID (`did:hayate:{uuid}`) como identificador primario del equino.
- **Consecuencias:**
  - ✅ Identidad soberana controlada por propietario
  - ✅ Verificación criptográfica con PQC
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Complejidad de implementación de DID resolution
  - ⚠️ Requiere infraestructura de resolver
  - ⚠️ Curva de aprendizaje para desarrolladores

### 12.2. ADR-ID-002: Multi-Identifier Strategy

- **Estado**: Aceptado
- **Contexto:** Diferentes contextos requieren diferentes identificadores (microchip para campo, DID para digital, UELN para genealogía).
- **Decisión:** Soportar múltiples identificadores por equino con DID como primario.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes casos de uso
  - ✅ Interoperabilidad con sistemas legacy
  - ✅ Resiliencia (si un identificador falla, otros funcionan)
  - ⚠️ Complejidad de validación y sincronización
  - ⚠️ Riesgo de inconsistencias entre identificadores
  - ⚠️ Requiere lógica de resolución más compleja

### 12.3. ADR-ID-003: Microchip ISO 11784/11785 con Checksum Luhn

- **Estado**: Aceptado
- **Contexto:** Necesidad de validación robusta de microchips para prevenir errores de entrada.
- **Decisión:** Implementar checksum Luhn además de validación de formato.
- **Consecuencias:**
  - ✅ Detección de errores de entrada (90%+ de errores detectados)
  - ✅ Compatibilidad con estándares ISO
  - ✅ Validación en cliente y servidor
  - ⚠️ Requiere implementación de algoritmo Luhn
  - ⚠️ Microchips legacy pueden no tener checksum válido
  - ⚠️ Necesita documentación clara para usuarios

### 12.4. ADR-ID-004: ZKP para Verificación sin Revelación

- **Estado**: Aceptado
- **Contexto:** Necesidad de verificar posesión de identificador sin revelarlo (privacidad).
- **Decisión:** Implementar zk-STARKs para verificación de identificadores.
- **Consecuencias:**
  - ✅ Privacidad máxima del identificador
  - ✅ Verificación criptográficamente segura
  - ✅ Cumplimiento de GDPR y Ley 25.326
  - ⚠️ Overhead computacional de ZKP generation
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 12.5. ADR-ID-005: Publication Firewall para Identificadores

- **Estado**: Aceptado
- **Contexto:** Los identificadores completos pueden usarse para rastrear equinos y propietarios.
- **Decisión:** Sanitizar identificadores en perfiles públicos (mostrar solo parciales).
- **Consecuencias:**
  - ✅ Protección de privacidad
  - ✅ Prevención de rastreo no autorizado
  - ✅ Cumplimiento de privacy by design
  - ⚠️ Limita funcionalidad de búsqueda pública
  - ⚠️ Requiere lógica de sanitización por tipo
  - ⚠️ Puede confundir a usuarios no técnicos

### 12.6. ADR-ID-006: DID Resolver con Cache y Rate Limiting

- **Estado**: Aceptado
- **Contexto:** DID resolution puede ser costoso y vulnerable a ataques de denegación de servicio.
- **Decisión:** Implementar cache (5 min TTL) y rate limiting (100 req/min).
- **Consecuencias:**
  - ✅ Mejor performance (cache hits < 10ms)
  - ✅ Protección contra DoS attacks
  - ✅ Reducción de carga en base de datos
  - ⚠️ Datos en cache pueden estar desactualizados (5 min)
  - ⚠️ Rate limiting puede afectar usuarios legítimos
  - ⚠️ Requiere infraestructura de cache distribuido

### 12.7. ADR-ID-007: Migración Gradual desde Legacy

- **Estado**: Aceptado
- **Contexto:** Sistemas legacy tienen identificadores propios que no pueden migrarse instantáneamente.
- **Decisión:** Soportar coexistencia de identificadores legacy y HAYATE por 24 meses.
- **Consecuencias:**
  - ✅ Migración sin downtime
  - ✅ Usuarios pueden migrar a su ritmo
  - ✅ Backward compatibility garantizada
  - ⚠️ Complejidad de mantener dos sistemas
  - ⚠️ Requiere mapeo bidireccional
  - ⚠️ Necesita cleanup después de 24 meses

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (DID, Microchip, UELN como VOs) |
| `03_Business_Rules_Catalog.md` | Reglas BR-UMA-001 a BR-UMA-010 |
| `05_Data_Dictionary.md` | Diccionario de datos de identificadores |
| `06_API_Contract_OpenAPI.md` | APIs de validación y resolución |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | Firmas PQC para DIDs |
| `11_Privacy_Framework.md` | ZKP y Publication Firewall |
| `02_Naming_Conventions.md` | Convenciones de nombres |

### 13.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C DID Resolution** | W3C | https://www.w3.org/TR/did-resolution/ | Resolución de DIDs |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | Estructura de microchip |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | Protocolo de comunicación |
| **UELN Standard** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Luhn Algorithm** | IBM | https://en.wikipedia.org/wiki/Luhn_algorithm | Checksum validation |
| **UUID v4** | IETF | https://tools.ietf.org/html/rfc4122 | Identificadores únicos |
| **SHA-512** | NIST | https://csrc.nist.gov/publications/detail/fips/180/4/final | Hashing |

### 13.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **DID Libraries** | Veramo, Sphereon SSI | DID creation y resolution |
| **UUID Generation** | uuid (npm), uuid (Python) | Generación de UUIDs |
| **Validation** | Joi, Zod, Yup | Validación de formatos |
| **Hashing** | Node.js crypto, libsodium | SHA-512 hashing |
| **ZKP Frameworks** | Circom, SnarkJS, StarkWare | Zero-knowledge proofs |
| **Caching** | Redis, Memcached | DID resolution cache |
| **Rate Limiting** | Express-rate-limit, NGINX | API protection |
| **API Documentation** | OpenAPI 3.0, Swagger | API specs |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Identifier Standards con DID (W3C), Microchip (ISO 11784/11785), UELN (WAHO), nombres/alias, validaciones técnicas, resolución, interoperabilidad, seguridad/privacidad, migración legacy y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo B:** W3C DID Resolution Specification (`https://www.w3.org/TR/did-resolution/`)
- **Anexo C:** ISO 11784/11785 Standard (`https://www.iso.org/standard/16416.html`)
- **Anexo D:** UELN Standard Documentation (`https://www.waho.org/`)
- **Anexo E:** Luhn Algorithm Implementation (`https://en.wikipedia.org/wiki/Luhn_algorithm`)
- **Anexo F:** UUID v4 Specification (RFC 4122) (`https://tools.ietf.org/html/rfc4122`)
- **Anexo G:** DID Method Specification for HAYATE (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/did-method-spec.md`)
- **Anexo H:** Microchip Manufacturer Codes (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/microchip-manufacturers.json`)
- **Anexo I:** Country Codes (ISO 3166) (`https://www.iso.org/iso-3166-country-codes.html`)
- **Anexo J:** Breed Codes Registry (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/breed-codes.json`)
- **Anexo K:** ZKP Circuit for Identifier Verification (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/zkp-identifier-circuit.circom`)
- **Anexo L:** Legacy Migration Guide (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/legacy-migration-guide.md`)

---

<div align="center">
<i>馬 — "Caballo" — Identificadores estándar como base de la identidad digital equina</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene los estándares de identificadores del motor UMA. Acceso obligatorio para desarrolladores, integradores y arquitectos.</i>
</div>