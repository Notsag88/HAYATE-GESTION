# 11_Import_Migration_Strategy — Estrategia de Importación y Migración del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estrategia de Migración — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, Migration Leads, DBAs, QA Leads y auditores de calidad de datos  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Migración](#2-principios-de-migración)
- [3. Fuentes de Datos Legacy](#3-fuentes-de-datos-legacy)
- [4. Estrategia de Importación Masiva](#4-estrategia-de-importación-masiva)
- [5. Estrategia de Migración de Sistemas Existentes](#5-estrategia-de-migración-de-sistemas-existentes)
- [6. Mapeo de Datos](#6-mapeo-de-datos)
- [7. Validación y Calidad de Datos](#7-validación-y-calidad-de-datos)
- [8. Manejo de Duplicados](#8-manejo-de-duplicados)
- [9. Cronograma y Fases de Migración](#9-cronograma-y-fases-de-migración)
- [10. Herramientas y Automatización](#10-herramientas-y-automatización)
- [11. Rollback y Contingencia](#11-rollback-y-contingencia)
- [12. Casos Especiales](#12-casos-especiales)
- [13. Métricas y Monitoreo](#13-métricas-y-monitoreo)
- [14. ADRs de Migración](#14-adrs-de-migración)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Import Migration Strategy** define la **estrategia completa para importar datos masivos y migrar sistemas legacy** al motor UMA (馬) en el ecosistema HAYATE. Establece los **procesos, herramientas, validaciones y cronogramas** para migrar equinos desde sistemas existentes (SENASA, Stud Books, FEI, sistemas internos de santuarios) manteniendo **integridad, calidad y trazabilidad** de los datos.

### 1.2. Propósito

1. **Definir estrategia** de importación masiva de equinos desde fuentes legacy
2. **Establecer procesos** de migración de sistemas existentes
3. **Mapear datos** entre sistemas legacy y HAYATE UMA
4. **Validar calidad** de datos durante y después de la migración
5. **Manejar duplicados** y conflictos de identidad
6. **Planificar cronograma** de migración por fases
7. **Automatizar procesos** con herramientas y scripts
8. **Definir rollback** y estrategias de contingencia
9. **Manejar casos especiales** (NN, datos incompletos, conflictos)
10. **Monitorear métricas** de calidad post-migración

### 1.3. Alcance

Este documento cubre:

- ✅ **Importación masiva** de equinos desde archivos CSV, Excel, JSON
- ✅ **Migración de SENASA** (registro oficial argentino)
- ✅ **Migración de Stud Books** (registros genealógicos)
- ✅ **Migración de FEI** (Federación Ecuestre Internacional)
- ✅ **Migración de sistemas internos** de santuarios
- ✅ **Mapeo de datos** entre sistemas legacy y HAYATE
- ✅ **Validación y calidad** de datos migrados
- ✅ **Detección y resolución** de duplicados
- ✅ **Cronograma** de migración en 4 fases
- ✅ **Herramientas** de automatización (ETL, scripts)
- ✅ **Rollback** y estrategias de contingencia
- ✅ **Casos especiales** (NN, datos incompletos, conflictos)
- ✅ **Métricas** de calidad post-migración

### 1.4. No Alcance

- ❌ Migración de datos clínicos (→ **VITA**)
- ❌ Migración de operativos de rescate (→ **RESCUE**)
- ❌ Migración de adopciones (→ **MATCH**)
- ❌ Migración de actores humanos (→ **HITO**)
- ❌ Migración de eventos sellados (→ **KIZUSHI**)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Identifier_Standards.md` | **Migra**: identificadores (microchip, UELN, DID) |
| `05_Data_Dictionary.md` | **Mapea**: estructura de datos destino |
| `01_EPIC_Domain_Model.md` | **Migra**: entidades del dominio |
| `03_Business_Rules_Catalog.md` | **Valida**: reglas de negocio durante migración |
| `Master_Data_Migration_Plan.md` (00_Global) | **Regido por**: plan maestro de migración |

---

## 2. Principios de Migración

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **MIG1** | **Data Integrity First** | Integridad de datos sobre velocidad | Validación exhaustiva |
| **MIG2** | **Zero Data Loss** | Ningún dato se pierde en migración | Backup + verification |
| **MIG3** | **Incremental Migration** | Migración en fases, no big bang | 4 fases planificadas |
| **MIG4** | **Validation at Every Step** | Validación continua durante migración | Automated checks |
| **MIG5** | **Deduplication** | Detectar y resolver duplicados | ML + reglas de negocio |
| **MIG6** | **Rollback Capability** | Capacidad de revertir migración | Snapshots + versioning |
| **MIG7** | **Traceability** | Trazabilidad completa de migración | Audit trail en KIZUSHI |
| **MIG8** | **Quality Gates** | Puertas de calidad entre fases | Metrics + approval |
| **MIG9** | **Automation** | Automatizar todo lo posible | ETL tools + scripts |
| **MIG10** | **Stakeholder Communication** | Comunicación constante con stakeholders | Reports + dashboards |

### 2.2. Comparación: Migración Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Enfoque** | Big bang | Incremental (4 fases) |
| **Validación** | Post-migración | Continua durante migración |
| **Duplicados** | Manual | ML + automated detection |
| **Rollback** | Complejo | Snapshots + versioning |
| **Trazabilidad** | Logs básicos | KIZUSHI WORM + PQC |
| **Calidad** | Muestras | 100% de datos validados |
| **Comunicación** | Informes finales | Dashboards en tiempo real |
| **Herramientas** | Scripts ad-hoc | ETL + automation framework |

---

## 3. Fuentes de Datos Legacy

### 3.1. Catálogo de Fuentes

| Fuente | Tipo | Formato | Volumen Estimado | Prioridad |
|--------|------|---------|------------------|-----------|
| **SENASA Argentina** | Registro oficial | API REST + CSV | 500,000 equinos | 🔴 Alta |
| **Stud Book Argentino** | Genealogía | API + Excel | 200,000 equinos | 🔴 Alta |
| **FEI Database** | Competiciones | API REST | 100,000 equinos | 🟡 Media |
| **Sistemas internos de santuarios** | Gestión local | CSV, Excel, SQL | 50,000 equinos | 🔴 Alta |
| **Haras privados** | Cría y genealogía | Excel, PDF | 30,000 equinos | 🟡 Media |
| **Federaciones provinciales** | Registros regionales | CSV, Excel | 20,000 equinos | 🟢 Baja |
| **Laboratorios de DNA** | Certificados genéticos | PDF, CSV | 10,000 certificados | 🟡 Media |
| **Veterinarias** | Historias clínicas | FHIR, HL7 | 100,000 registros | 🟡 Media (VITA) |

### 3.2. Análisis de Calidad de Fuentes

| Fuente | Completitud | Consistencia | Actualización | Confianza |
|--------|-------------|--------------|---------------|-----------|
| **SENASA** | 85% | 90% | Anual | Alta |
| **Stud Book** | 95% | 95% | Trimestral | Muy Alta |
| **FEI** | 90% | 95% | Mensual | Alta |
| **Sistemas internos** | 60-80% | 50-70% | Variable | Media |
| **Haras privados** | 70% | 60% | Anual | Media |
| **Federaciones** | 75% | 70% | Anual | Media |
| **Laboratorios DNA** | 95% | 95% | Por solicitud | Muy Alta |

### 3.3. Diagrama de Fuentes de Datos

```plantuml
@startuml Data_Sources
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Fuentes de Datos Legacy — UMA (疾風)

package "🏛️ Fuentes Oficiales" {
    rectangle "SENASA\n(Registro oficial)" as SENASA
    rectangle "Stud Book\n(Genealogía)" as StudBook
    rectangle "FEI\n(Competiciones)" as FEI
}

package "🏠 Fuentes Privadas" {
    rectangle "Sistemas de Santuarios" as Santuarios
    rectangle "Haras Privados" as Haras
    rectangle "Federaciones Provinciales" as Federaciones
}

package "🔬 Fuentes Especializadas" {
    rectangle "Laboratorios DNA" as DNA
    rectangle "Veterinarias" as Vets
}

package "🐎 HAYATE UMA" {
    rectangle "Import/ETL Layer" as ETL
    rectangle "Validation Layer" as Validation
    rectangle "Deduplication Layer" as Dedup
    rectangle "UMA Database" as UMA
}

SENASA --> ETL : "API + CSV"
StudBook --> ETL : "API + Excel"
FEI --> ETL : "API REST"
Santuarios --> ETL : "CSV/Excel/SQL"
Haras --> ETL : "Excel/PDF"
Federaciones --> ETL : "CSV/Excel"
DNA --> ETL : "PDF/CSV"
Vets --> ETL : "FHIR/HL7"

ETL --> Validation : "Datos crudos"
Validation --> Dedup : "Datos validados"
Dedup --> UMA : "Datos limpios"

note right of ETL
  **ETL Layer:**
  - Extract: Múltiples fuentes
  - Transform: Mapeo y validación
  - Load: Importación a UMA
end note

note right of Validation
  **Validation:**
  - Formato (microchip, UELN)
  - Integridad referencial
  - Reglas de negocio
end note

note right of Dedup
  **Deduplication:**
  - ML similarity detection
  - Rule-based matching
  - Manual review queue
end note

@enduml
```

---

## 4. Estrategia de Importación Masiva

### 4.1. Proceso de Importación

```plantuml
@startuml Import_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Importación Masiva — UMA (疾風)

start

:Recibir datos legacy\n(CSV, Excel, JSON, API);

:Validar formato y estructura;

if (¿Formato válido?) then (Sí)
    :Transformar a formato HAYATE;
else (No)
    :Rechazar archivo\n(notificar al usuario);
    stop
endif

:Validar reglas de negocio\n(BR-UMA-XXX);

if (¿Reglas cumplidas?) then (Sí)
    :Detectar duplicados\n(ML + reglas);
else (No)
    :Mover a cola de errores\n(notificar al usuario);
    stop
endif

:Resolver duplicados\n(automático o manual);

:Generar DIDs\npara nuevos equinos;

:Importar a UMA\ncon versionado;

:Log en KIZUSHI\n(PQC + LTV);

:Notificar éxito\nal usuario;

stop

@enduml
```

### 4.2. Formatos Soportados

| Formato | Extensión | Tamaño Máximo | Validación | Ejemplo |
|---------|-----------|---------------|------------|---------|
| **CSV** | .csv | 100 MB | Schema validation | `microchip,nombre,raza,sexo` |
| **Excel** | .xlsx, .xls | 50 MB | Schema validation | Hoja "Equinos" |
| **JSON** | .json | 200 MB | JSON Schema | Array de objetos |
| **XML** | .xml | 200 MB | XSD validation | FHIR XML |
| **API REST** | — | Sin límite | Contract testing | SENASA API |
| **FHIR** | JSON/XML | Sin límite | FHIR validation | Historias clínicas |

### 4.3. Template de Importación CSV

```csv
microchip,nombre,raza,sexo,fecha_nacimiento,capa,ueln,propietario_nombre,propietario_dni,tenant_id
032123456789012,Relámpago,Criollo,Macho,2020-05-15,Tordillo,ARG001234567890,Juan Pérez,12345678,tenant-123
032123456789013,Tormenta,Criollo,Hembra,2019-08-20,Alazán,ARG001234567891,María González,87654321,tenant-123
```

**Validación de CSV:**

```typescript
// csv-validator.ts
import { parse } from 'csv-parse';
import { z } from 'zod';

const EquinoSchema = z.object({
  microchip: z.string().regex(/^[0-9]{15}$/, 'Microchip debe tener 15 dígitos'),
  nombre: z.string().min(1).max(100),
  raza: z.string().max(100).optional(),
  sexo: z.enum(['Macho', 'Hembra', 'Capon']),
  fecha_nacimiento: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).optional(),
  capa: z.string().max(50).optional(),
  ueln: z.string().regex(/^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/).optional(),
  propietario_nombre: z.string().max(255).optional(),
  propietario_dni: z.string().max(20).optional(),
  tenant_id: z.string().uuid()
});

class CSVValidator {
  public async validate(filePath: string): Promise<ValidationResult> {
    const records: any[] = [];
    const errors: ValidationError[] = [];
    
    const parser = fs.createReadStream(filePath).pipe(parse({
      columns: true,
      skip_empty_lines: true
    }));
    
    let rowIndex = 0;
    
    for await (const record of parser) {
      rowIndex++;
      const result = EquinoSchema.safeParse(record);
      
      if (result.success) {
        records.push(result.data);
      } else {
        errors.push({
          row: rowIndex,
          field: result.error.issues[0].path[0] as string,
          message: result.error.issues[0].message,
          value: record[result.error.issues[0].path[0] as string]
        });
      }
    }
    
    return {
      valid: errors.length === 0,
      records,
      errors,
      totalRows: rowIndex,
      validRows: records.length,
      invalidRows: errors.length
    };
  }
}
```

### 4.4. Batch Processing

**Estrategia de lotes:**

```typescript
// batch-importer.ts
class BatchImporter {
  private batchSize = 1000; // Equinos por lote
  private parallelBatches = 5; // Lotes en paralelo
  
  public async importBatch(
    records: EquinoRecord[],
    tenantId: string
  ): Promise<ImportResult> {
    const results: ImportResult[] = [];
    
    // Dividir en lotes
    const batches = this.chunkArray(records, this.batchSize);
    
    // Procesar lotes en paralelo
    const promises = batches.map(batch =>
      this.processBatch(batch, tenantId)
    );
    
    const batchResults = await Promise.allSettled(promises);
    
    for (const result of batchResults) {
      if (result.status === 'fulfilled') {
        results.push(result.value);
      } else {
        results.push({
          success: false,
          imported: 0,
          failed: this.batchSize,
          errors: [result.reason]
        });
      }
    }
    
    return this.aggregateResults(results);
  }
  
  private async processBatch(
    batch: EquinoRecord[],
    tenantId: string
  ): Promise<ImportResult> {
    const imported: string[] = [];
    const failed: ImportError[] = [];
    
    for (const record of batch) {
      try {
        // 1. Validar reglas de negocio
        const validation = await this.validateRecord(record);
        if (!validation.valid) {
          failed.push({ record, errors: validation.errors });
          continue;
        }
        
        // 2. Detectar duplicados
        const duplicate = await this.detectDuplicate(record);
        if (duplicate) {
          failed.push({
            record,
            errors: [{ message: 'Duplicado detectado', field: 'microchip' }]
          });
          continue;
        }
        
        // 3. Generar DID
        const did = DID.create();
        
        // 4. Importar a UMA
        const equino = await umaService.create({
          did,
          ...record,
          tenant_id: tenantId
        });
        
        imported.push(equino.id);
        
      } catch (error) {
        failed.push({ record, errors: [{ message: error.message }] });
      }
    }
    
    return {
      success: failed.length === 0,
      imported: imported.length,
      failed: failed.length,
      errors: failed.map(f => f.errors).flat()
    };
  }
  
  private chunkArray<T>(array: T[], size: number): T[][] {
    const chunks: T[][] = [];
    for (let i = 0; i < array.length; i += size) {
      chunks.push(array.slice(i, i + size));
    }
    return chunks;
  }
  
  private aggregateResults(results: ImportResult[]): ImportResult {
    return {
      success: results.every(r => r.success),
      imported: results.reduce((sum, r) => sum + r.imported, 0),
      failed: results.reduce((sum, r) => sum + r.failed, 0),
      errors: results.flatMap(r => r.errors)
    };
  }
}
```

---

## 5. Estrategia de Migración de Sistemas Existentes

### 5.1. Migración de SENASA

**Proceso:**

```typescript
// senasa-migration.ts
class SENASAMigration {
  private senasaAPI: SENASA_API;
  private umaService: UMAService;
  
  constructor() {
    this.senasaAPI = new SENASA_API(process.env.SENASA_API_KEY);
    this.umaService = new UMAService();
  }
  
  public async migrateAll(): Promise<MigrationResult> {
    // 1. Obtener todos los equinos de SENASA
    const senasaEquinos = await this.senasaAPI.getAllEquinos();
    
    const results: MigrationResult = {
      total: senasaEquinos.length,
      migrated: 0,
      failed: 0,
      duplicates: 0,
      errors: []
    };
    
    // 2. Migrar en lotes
    const batches = this.chunkArray(senasaEquinos, 1000);
    
    for (const batch of batches) {
      const batchResult = await this.migrateBatch(batch);
      results.migrated += batchResult.migrated;
      results.failed += batchResult.failed;
      results.duplicates += batchResult.duplicates;
      results.errors.push(...batchResult.errors);
    }
    
    // 3. Log en KIZUSHI
    await kizushi.logEvent({
      type: 'SENASAMigrationCompleted',
      total: results.total,
      migrated: results.migrated,
      failed: results.failed,
      timestamp: new Date()
    });
    
    return results;
  }
  
  private async migrateBatch(
    batch: SENASAEquino[]
  ): Promise<MigrationResult> {
    const result: MigrationResult = {
      total: batch.length,
      migrated: 0,
      failed: 0,
      duplicates: 0,
      errors: []
    };
    
    for (const senasaEquino of batch) {
      try {
        // 1. Verificar si ya existe en HAYATE
        const existing = await this.umaService.findByMicrochip(
          senasaEquino.microchip
        );
        
        if (existing) {
          // 2. Actualizar datos si hay cambios
          await this.updateExistingEquino(existing, senasaEquino);
          result.duplicates++;
        } else {
          // 3. Crear nuevo equino
          await this.umaService.create({
            did: DID.create(),
            microchip: senasaEquino.microchip,
            nombre: senasaEquino.nombre,
            raza: senasaEquino.raza,
            sexo: senasaEquino.sexo,
            fecha_nacimiento: senasaEquino.fechaNacimiento,
            estado_vital: 'Activo',
            tenant_id: 'senasa-migration'
          });
          result.migrated++;
        }
      } catch (error) {
        result.failed++;
        result.errors.push({
          microchip: senasaEquino.microchip,
          error: error.message
        });
      }
    }
    
    return result;
  }
}
```

### 5.2. Migración de Stud Books

**Proceso similar a SENASA, con énfasis en genealogía:**

```typescript
// studbook-migration.ts
class StudBookMigration {
  public async migrateGenealogy(
    studBookData: StudBookRecord[]
  ): Promise<MigrationResult> {
    const results: MigrationResult = {
      total: studBookData.length,
      migrated: 0,
      failed: 0,
      duplicates: 0,
      errors: []
    };
    
    for (const record of studBookData) {
      try {
        // 1. Buscar equino por UELN
        const equino = await umaService.findByUELN(record.ueln);
        
        if (!equino) {
          results.failed++;
          results.errors.push({
            ueln: record.ueln,
            error: 'Equino no encontrado en HAYATE'
          });
          continue;
        }
        
        // 2. Migrar genealogía
        await umaService.updateGenealogy(equino.id, {
          padre_did: record.padreUELN ? await this.getDIDByUELN(record.padreUELN) : null,
          madre_did: record.madreUELN ? await this.getDIDByUELN(record.madreUELN) : null,
          stud_book: record.studBookName,
          numero_registro: record.registrationNumber,
          certificado_dna_id: record.dnaCertificateId
        });
        
        results.migrated++;
        
      } catch (error) {
        results.failed++;
        results.errors.push({
          ueln: record.ueln,
          error: error.message
        });
      }
    }
    
    return results;
  }
}
```

### 5.3. Migración de Sistemas Internos de Santuarios

**Adaptador genérico para múltiples formatos:**

```typescript
// sanctuary-migration.ts
class SanctuaryMigration {
  private adapters: Map<string, DataAdapter>;
  
  constructor() {
    this.adapters = new Map();
    this.adapters.set('csv', new CSVAdapter());
    this.adapters.set('excel', new ExcelAdapter());
    this.adapters.set('json', new JSONAdapter());
    this.adapters.set('sql', new SQLAdapter());
  }
  
  public async migrateFromSanctuary(
    sanctuaryId: string,
    sourceType: string,
    sourceData: any
  ): Promise<MigrationResult> {
    const adapter = this.adapters.get(sourceType);
    
    if (!adapter) {
      throw new Error(`Unsupported source type: ${sourceType}`);
    }
    
    // 1. Extraer datos usando adaptador
    const records = await adapter.extract(sourceData);
    
    // 2. Transformar a formato HAYATE
    const transformed = await adapter.transform(records, sanctuaryId);
    
    // 3. Validar datos
    const validation = await this.validateRecords(transformed);
    
    if (!validation.valid) {
      return {
        total: transformed.length,
        migrated: 0,
        failed: transformed.length,
        duplicates: 0,
        errors: validation.errors
      };
    }
    
    // 4. Importar a UMA
    const importer = new BatchImporter();
    return await importer.importBatch(validation.records, sanctuaryId);
  }
}
```

---

## 6. Mapeo de Datos

### 6.1. Mapeo SENASA → HAYATE UMA

| Campo SENASA | Campo HAYATE | Tipo | Transformación | Obligatorio |
|--------------|--------------|------|----------------|-------------|
| `numero_microchip` | `microchip` | VARCHAR(15) | Validar formato ISO 11784 | ✅ |
| `nombre_equino` | `nombre` | VARCHAR(100) | Trim + capitalize | ✅ |
| `raza` | `raza` | VARCHAR(100) | Mapear a catálogo de razas | ❌ |
| `sexo` | `sexo` | ENUM | Mapear: M/H/C → Macho/Hembra/Capon | ✅ |
| `fecha_nacimiento` | `fecha_nacimiento` | DATE | Formato ISO 8601 | ❌ |
| `color_pelaje` | `capa` | VARCHAR(50) | Mapear a catálogo de capas | ❌ |
| `numero_ueeln` | `ueln` | VARCHAR(15) | Validar formato UELN | ❌ |
| `propietario_nombre` | `propietario.nombre` | VARCHAR(255) | — | ❌ |
| `propietario_dni` | `propietario.documento` | VARCHAR(20) | — | ❌ |
| `establecimiento_id` | `tenant_id` | UUID | Mapear a tenant de HAYATE | ✅ |
| `fecha_registro` | `created_at` | TIMESTAMP | — | ✅ |
| `estado` | `estado_vital` | ENUM | Mapear: A/R/F → Activo/Retirado/Fallecido | ✅ |

### 6.2. Mapeo Stud Book → HAYATE UMA

| Campo Stud Book | Campo HAYATE | Tipo | Transformación |
|-----------------|--------------|------|----------------|
| `uehn` | `ueln` | VARCHAR(15) | Validar formato |
| `nombre` | `nombre` | VARCHAR(100) | — |
| `raza` | `raza` | VARCHAR(100) | Mapear a catálogo |
| `fecha_nacimiento` | `fecha_nacimiento` | DATE | — |
| `sexo` | `sexo` | ENUM | Mapear |
| `padre_uehn` | `genealogia.padre_did` | DID | Buscar DID por UELN |
| `madre_uehn` | `genealogia.madre_did` | DID | Buscar DID por UELN |
| `abuelo_paterno_uehn` | `genealogia.abuelo_paterno_did` | DID | Buscar DID por UELN |
| `abuela_paterna_uehn` | `genealogia.abuela_paterna_did` | DID | Buscar DID por UELN |
| `abuelo_materno_uehn` | `genealogia.abuelo_materno_did` | DID | Buscar DID por UELN |
| `abuela_materna_uehn` | `genealogia.abuela_materna_did` | DID | Buscar DID por UELN |
| `numero_registro` | `genealogia.numero_registro` | VARCHAR(100) | — |
| `libro_genealogico` | `genealogia.stud_book` | VARCHAR(255) | — |
| `certificado_dna` | `genealogia.certificado_dna_id` | UUID | Subir documento |

### 6.3. Mapeo FEI → HAYATE UMA

| Campo FEI | Campo HAYATE | Tipo | Transformación |
|-----------|--------------|------|----------------|
| `horse_id` | `identificadores[].valor` | VARCHAR(255) | Tipo: RegistroFEI |
| `horse_name` | `nombre` | VARCHAR(100) | — |
| `breed` | `raza` | VARCHAR(100) | Mapear a catálogo |
| `sex` | `sexo` | ENUM | Mapear: G/M/S → Macho/Hembra/Capon |
| `year_of_birth` | `fecha_nacimiento` | DATE | Convertir a ISO 8601 |
| `color` | `capa` | VARCHAR(50) | Mapear a catálogo |
| `owner_name` | `propietario.nombre` | VARCHAR(255) | — |
| `rider_name` | `jinete.nombre` | VARCHAR(255) | — |
| `competition_results` | `competiciones[]` | ARRAY | Migrar a VAL |

### 6.4. Transformaciones Comunes

```typescript
// data-transformations.ts
class DataTransformations {
  public static normalizeNombre(nombre: string): string {
    return nombre
      .trim()
      .split(' ')
      .map(word => word.charAt(0).toUpperCase() + word.slice(1).toLowerCase())
      .join(' ');
  }
  
  public static normalizeSexo(sexo: string): 'Macho' | 'Hembra' | 'Capon' {
    const sexoLower = sexo.toLowerCase();
    
    if (['m', 'macho', 'stallion', 's', 'semental'].includes(sexoLower)) {
      return 'Macho';
    }
    if (['h', 'hembra', 'mare', 'yegua'].includes(sexoLower)) {
      return 'Hembra';
    }
    if (['c', 'capon', 'gelding', 'capón'].includes(sexoLower)) {
      return 'Capon';
    }
    
    throw new Error(`Sexo inválido: ${sexo}`);
  }
  
  public static normalizeFechaNacimiento(fecha: string): string {
    // Aceptar múltiples formatos
    const formats = [
      'YYYY-MM-DD',
      'DD/MM/YYYY',
      'MM/DD/YYYY',
      'YYYY'
    ];
    
    for (const format of formats) {
      const parsed = dayjs(fecha, format, true);
      if (parsed.isValid()) {
        return parsed.format('YYYY-MM-DD');
      }
    }
    
    throw new Error(`Fecha inválida: ${fecha}`);
  }
  
  public static normalizeCapa(capa: string): string {
    const capaMap: Record<string, string> = {
      'tordillo': 'Tordillo',
      'alazán': 'Alazán',
      'alazan': 'Alazán',
      'negro': 'Negro',
      'overo': 'Overo',
      'blanco': 'Blanco',
      'colorado': 'Colorado',
      'gateado': 'Gateado'
    };
    
    return capaMap[capa.toLowerCase()] || capa;
  }
  
  public static normalizeRaza(raza: string): string {
    const razaMap: Record<string, string> = {
      'criollo': 'Criollo',
      'criollo argentino': 'Criollo',
      'arabe': 'Árabe',
      'árabe': 'Árabe',
      'pura sangre ingles': 'Pura Sangre Inglés',
      'psi': 'Pura Sangre Inglés',
      'cuarto de milla': 'Cuarto de Milla',
      'qm': 'Cuarto de Milla'
    };
    
    return razaMap[raza.toLowerCase()] || raza;
  }
}
```

---

## 7. Validación y Calidad de Datos

### 7.1. Reglas de Validación

| Regla | Descripción | Severidad | Acción |
|-------|-------------|-----------|--------|
| **V001** | Microchip debe tener 15 dígitos | 🔴 Crítica | Rechazar registro |
| **V002** | UELN debe tener formato válido | 🔴 Crítica | Rechazar registro |
| **V003** | Nombre no puede estar vacío | 🔴 Crítica | Rechazar registro |
| **V004** | Sexo debe ser Macho/Hembra/Capon | 🔴 Crítica | Rechazar registro |
| **V005** | Fecha de nacimiento no puede ser futura | 🟡 Alta | Corregir automáticamente |
| **V006** | Raza debe estar en catálogo | 🟡 Alta | Sugerir raza más cercana |
| **V007** | Capa debe estar en catálogo | 🟢 Media | Aceptar valor custom |
| **V008** | Propietario debe existir en HITO | 🟡 Alta | Crear propietario temporal |
| **V009** | Tenant debe existir en sistema | 🔴 Crítica | Rechazar registro |
| **V010** | No debe haber duplicados | 🔴 Crítica | Flag para revisión manual |

### 7.2. Implementación de Validación

```typescript
// data-validator.ts
class DataValidator {
  private rules: ValidationRule[];
  
  constructor() {
    this.rules = [
      new MicrochipValidation(),
      new UELNValidation(),
      new NombreValidation(),
      new SexoValidation(),
      new FechaNacimientoValidation(),
      new RazaValidation(),
      new TenantValidation(),
      new DuplicateValidation()
    ];
  }
  
  public async validateRecord(record: EquinoRecord): Promise<ValidationResult> {
    const errors: ValidationError[] = [];
    const warnings: ValidationWarning[] = [];
    
    for (const rule of this.rules) {
      const result = await rule.validate(record);
      
      if (!result.valid) {
        if (result.severity === 'critical') {
          errors.push(...result.errors);
        } else if (result.severity === 'high') {
          warnings.push(...result.warnings);
        }
      }
    }
    
    return {
      valid: errors.length === 0,
      errors,
      warnings,
      record
    };
  }
  
  public async validateBatch(records: EquinoRecord[]): Promise<BatchValidationResult> {
    const results = await Promise.all(
      records.map(record => this.validateRecord(record))
    );
    
    return {
      total: records.length,
      valid: results.filter(r => r.valid).length,
      invalid: results.filter(r => !r.valid).length,
      results
    };
  }
}

interface ValidationRule {
  validate(record: EquinoRecord): Promise<RuleResult>;
}

class MicrochipValidation implements ValidationRule {
  public async validate(record: EquinoRecord): Promise<RuleResult> {
    if (!record.microchip) {
      return {
        valid: false,
        severity: 'critical',
        errors: [{ field: 'microchip', message: 'Microchip es obligatorio' }]
      };
    }
    
    if (!/^[0-9]{15}$/.test(record.microchip)) {
      return {
        valid: false,
        severity: 'critical',
        errors: [{ field: 'microchip', message: 'Microchip debe tener 15 dígitos' }]
      };
    }
    
    return { valid: true, severity: 'critical', errors: [], warnings: [] };
  }
}
```

### 7.3. Quality Gates

**Criterios de aceptación por fase:**

| Fase | Criterio | Target | Acción si no se cumple |
|------|----------|--------|------------------------|
| **Fase 1** | % de registros válidos | > 95% | Revisar y corregir datos fuente |
| **Fase 2** | % de duplicados resueltos | 100% | Revisión manual de cola |
| **Fase 3** | % de genealogías completas | > 80% | Flag como incompleta |
| **Fase 4** | % de datos verificados | > 90% | Verificación manual |

---

## 8. Manejo de Duplicados

### 8.1. Estrategia de Detección

**Métodos de detección:**

1. **Exact Match**: Microchip o UELN idénticos
2. **Fuzzy Match**: Similitud de nombre + fecha de nacimiento + raza
3. **ML-based**: Modelo de machine learning para detectar duplicados probables

**Implementación:**

```typescript
// duplicate-detector.ts
class DuplicateDetector {
  private mlModel: DuplicateDetectionModel;
  
  constructor() {
    this.mlModel = new DuplicateDetectionModel();
  }
  
  public async detectDuplicates(
    newRecord: EquinoRecord,
    existingRecords: EquinoRecord[]
  ): Promise<DuplicateDetectionResult> {
    // 1. Exact match por microchip
    if (newRecord.microchip) {
      const exactMatch = existingRecords.find(
        r => r.microchip === newRecord.microchip
      );
      
      if (exactMatch) {
        return {
          isDuplicate: true,
          confidence: 1.0,
          type: 'exact_microchip',
          matchedRecord: exactMatch
        };
      }
    }
    
    // 2. Exact match por UELN
    if (newRecord.ueln) {
      const exactMatch = existingRecords.find(
        r => r.ueln === newRecord.ueln
      );
      
      if (exactMatch) {
        return {
          isDuplicate: true,
          confidence: 1.0,
          type: 'exact_ueln',
          matchedRecord: exactMatch
        };
      }
    }
    
    // 3. Fuzzy match
    const fuzzyMatches = existingRecords.filter(r => {
      const nameSimilarity = this.calculateNameSimilarity(
        newRecord.nombre,
        r.nombre
      );
      const birthDateMatch = newRecord.fecha_nacimiento === r.fecha_nacimiento;
      const breedMatch = newRecord.raza === r.raza;
      const sexMatch = newRecord.sexo === r.sexo;
      
      return nameSimilarity > 0.8 && birthDateMatch && breedMatch && sexMatch;
    });
    
    if (fuzzyMatches.length > 0) {
      return {
        isDuplicate: true,
        confidence: 0.85,
        type: 'fuzzy_match',
        matchedRecord: fuzzyMatches[0]
      };
    }
    
    // 4. ML-based detection
    const mlPrediction = await this.mlModel.predict(newRecord, existingRecords);
    
    if (mlPrediction.confidence > 0.9) {
      return {
        isDuplicate: true,
        confidence: mlPrediction.confidence,
        type: 'ml_prediction',
        matchedRecord: mlPrediction.matchedRecord
      };
    }
    
    return {
      isDuplicate: false,
      confidence: 0,
      type: 'no_match',
      matchedRecord: null
    };
  }
  
  private calculateNameSimilarity(name1: string, name2: string): number {
    // Implementar algoritmo de similitud (Levenshtein, Jaro-Winkler, etc.)
    const distance = this.levenshteinDistance(name1.toLowerCase(), name2.toLowerCase());
    const maxLength = Math.max(name1.length, name2.length);
    return 1 - distance / maxLength;
  }
  
  private levenshteinDistance(str1: string, str2: string): number {
    // Implementación del algoritmo de Levenshtein
    const matrix: number[][] = [];
    
    for (let i = 0; i <= str2.length; i++) {
      matrix[i] = [i];
    }
    
    for (let j = 0; j <= str1.length; j++) {
      matrix[0][j] = j;
    }
    
    for (let i = 1; i <= str2.length; i++) {
      for (let j = 1; j <= str1.length; j++) {
        if (str2.charAt(i - 1) === str1.charAt(j - 1)) {
          matrix[i][j] = matrix[i - 1][j - 1];
        } else {
          matrix[i][j] = Math.min(
            matrix[i - 1][j - 1] + 1,
            matrix[i][j - 1] + 1,
            matrix[i - 1][j] + 1
          );
        }
      }
    }
    
    return matrix[str2.length][str1.length];
  }
}
```

### 8.2. Resolución de Duplicados

**Estrategias:**

1. **Auto-merge**: Si confianza > 95%, fusionar automáticamente
2. **Manual review**: Si confianza 80-95%, enviar a cola de revisión
3. **Keep both**: Si confianza < 80%, mantener ambos registros

**Implementación:**

```typescript
// duplicate-resolver.ts
class DuplicateResolver {
  public async resolveDuplicate(
    existingRecord: EquinoRecord,
    newRecord: EquinoRecord,
    confidence: number
  ): Promise<ResolutionResult> {
    if (confidence > 0.95) {
      // Auto-merge
      return await this.autoMerge(existingRecord, newRecord);
    } else if (confidence > 0.80) {
      // Manual review
      return await this.flagForManualReview(existingRecord, newRecord);
    } else {
      // Keep both
      return {
        action: 'keep_both',
        existingRecord,
        newRecord
      };
    }
  }
  
  private async autoMerge(
    existing: EquinoRecord,
    newRecord: EquinoRecord
  ): Promise<ResolutionResult> {
    // Merge logic: keep most complete data
    const merged = {
      ...existing,
      ...newRecord,
      identificadores: [
        ...existing.identificadores,
        ...newRecord.identificadores
      ],
      documentos: [
        ...existing.documentos,
        ...newRecord.documentos
      ]
    };
    
    // Update existing record
    await umaService.update(existing.id, merged);
    
    // Log merge
    await kizushi.logEvent({
      type: 'DuplicateMerged',
      existingId: existing.id,
      mergedId: newRecord.id,
      confidence: 0.95,
      timestamp: new Date()
    });
    
    return {
      action: 'merged',
      existingRecord: merged,
      newRecord: null
    };
  }
  
  private async flagForManualReview(
    existing: EquinoRecord,
    newRecord: EquinoRecord
  ): Promise<ResolutionResult> {
    // Add to manual review queue
    await reviewQueue.add({
      type: 'duplicate_resolution',
      existingRecord: existing,
      newRecord: newRecord,
      priority: 'high'
    });
    
    return {
      action: 'manual_review',
      existingRecord: existing,
      newRecord: newRecord
    };
  }
}
```

---

## 9. Cronograma y Fases de Migración

### 9.1. Fases de Migración

| Fase | Duración | Alcance | Criterio de Éxito |
|------|----------|---------|-------------------|
| **Fase 1: Preparación** | 2 semanas | Setup de herramientas, mapeo de datos, pruebas piloto | Environment ready |
| **Fase 2: SENASA + Stud Books** | 4 semanas | Migración de registros oficiales | 95% de datos migrados |
| **Fase 3: Sistemas Internos** | 6 semanas | Migración de santuarios y haras | 90% de datos migrados |
| **Fase 4: FEI + Especializados** | 4 semanas | Migración de competiciones y DNA | 85% de datos migrados |
| **Fase 5: Validación Final** | 2 semanas | Quality gates, limpieza, reporting | 100% de quality gates passed |

**Total: 18 semanas (4.5 meses)**

### 9.2. Diagrama de Gantt

```plantuml
@startgantt Migration_Gantt
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Cronograma de Migración — UMA (疾風)

project starts 2026-12-14

[Fase 1: Preparación (Tools setup, Data mapping, Pilot test)] lasts 14 days
[Fase 2: SENASA + Stud Books (700K equinos, Genealogías)] starts after [Fase 1: Preparación (Tools setup, Data mapping, Pilot test)]'s end
[Fase 2: SENASA + Stud Books (700K equinos, Genealogías)] lasts 28 days
[Fase 3: Sistemas Internos (50K santuarios, 30K haras)] starts after [Fase 2: SENASA + Stud Books (700K equinos, Genealogías)]'s end
[Fase 3: Sistemas Internos (50K santuarios, 30K haras)] lasts 42 days
[Fase 4: FEI + Especializados (100K FEI, 10K certificados DNA)] starts after [Fase 3: Sistemas Internos (50K santuarios, 30K haras)]'s end
[Fase 4: FEI + Especializados (100K FEI, 10K certificados DNA)] lasts 28 days
[Fase 5: Validación Final (Quality report, Final cleanup, Sign-off)] starts after [Fase 4: FEI + Especializados (100K FEI, 10K certificados DNA)]'s end
[Fase 5: Validación Final (Quality report, Final cleanup, Sign-off)] lasts 14 days

@endgantt
```

### 9.3. Hitos Clave

| Hito | Semana | Descripción | Responsable |
|------|--------|-------------|-------------|
| **M1** | 2 | Environment ready + pilot test completado | Migration Lead |
| **M2** | 6 | SENASA + Stud Books migrados | Data Engineer |
| **M3** | 12 | Sistemas internos migrados | Data Engineer |
| **M4** | 16 | FEI + especializados migrados | Data Engineer |
| **M5** | 18 | Validación final completada | QA Lead |

---

## 10. Herramientas y Automatización

### 10.1. Stack de Herramientas

| Categoría | Herramienta | Uso | Justificación |
|-----------|-------------|-----|---------------|
| **ETL** | Apache NiFi, Airbyte | Extracción y transformación | Open source, scalable |
| **Orquestación** | Apache Airflow | Workflow management | DAG-based, monitoring |
| **Validación** | Great Expectations, Deequ | Data quality checks | Automated validation |
| **Deduplicación** | Custom ML model | Duplicate detection | TensorFlow/PyTorch |
| **Base de datos** | PostgreSQL | Staging area | ACID, JSONB support |
| **Cache** | Redis | Deduplication cache | Fast lookups |
| **Monitoring** | Grafana, Prometheus | Migration metrics | Real-time dashboards |
| **Logging** | ELK Stack | Audit trail | Searchable logs |
| **CI/CD** | GitHub Actions | Automated pipelines | Integration with Git |

### 10.2. Pipeline de Migración con Airflow

```python
# migration_dag.py
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'migration_team',
    'depends_on_past': False,
    'email_on_failure': True,
    'email_on_retry': False,
    'retries': 3,
    'retry_delay': timedelta(minutes=5)
}

dag = DAG(
    'uma_data_migration',
    default_args=default_args,
    description='Migración de datos a UMA',
    schedule_interval=None,  # Manual trigger
    start_date=datetime(2026, 12, 10),
    catchup=False,
    tags=['migration', 'uma']
)

def extract_senasa(**kwargs):
    """Extraer datos de SENASA"""
    senasa_api = SENASAAPI()
    data = senasa_api.get_all_equinos()
    kwargs['ti'].xcom_push(key='senasa_data', value=data)
    return f"Extracted {len(data)} records from SENASA"

def transform_data(**kwargs):
    """Transformar datos a formato HAYATE"""
    senasa_data = kwargs['ti'].xcom_pull(key='senasa_data', task_ids='extract_senasa')
    transformer = DataTransformer()
    transformed = transformer.transform(senasa_data)
    kwargs['ti'].xcom_push(key='transformed_data', value=transformed)
    return f"Transformed {len(transformed)} records"

def validate_data(**kwargs):
    """Validar calidad de datos"""
    transformed_data = kwargs['ti'].xcom_pull(key='transformed_data', task_ids='transform_data')
    validator = DataValidator()
    validation_result = validator.validate_batch(transformed_data)
    kwargs['ti'].xcom_push(key='validation_result', value=validation_result)
    return f"Validated {validation_result['valid']} records"

def detect_duplicates(**kwargs):
    """Detectar duplicados"""
    validation_result = kwargs['ti'].xcom_pull(key='validation_result', task_ids='validate_data')
    detector = DuplicateDetector()
    duplicates = detector.detect_batch(validation_result['records'])
    kwargs['ti'].xcom_push(key='duplicates', value=duplicates)
    return f"Found {len(duplicates)} duplicates"

def resolve_duplicates(**kwargs):
    """Resolver duplicados"""
    duplicates = kwargs['ti'].xcom_pull(key='duplicates', task_ids='detect_duplicates')
    resolver = DuplicateResolver()
    resolutions = resolver.resolve_batch(duplicates)
    kwargs['ti'].xcom_push(key='resolutions', value=resolutions)
    return f"Resolved {len(resolutions)} duplicates"

def import_to_uma(**kwargs):
    """Importar datos a UMA"""
    resolutions = kwargs['ti'].xcom_pull(key='resolutions', task_ids='resolve_duplicates')
    importer = BatchImporter()
    result = importer.import_batch(resolutions['records'])
    return f"Imported {result['imported']} records"

# Define tasks
extract_task = PythonOperator(
    task_id='extract_senasa',
    python_callable=extract_senasa,
    dag=dag
)

transform_task = PythonOperator(
    task_id='transform_data',
    python_callable=transform_data,
    dag=dag
)

validate_task = PythonOperator(
    task_id='validate_data',
    python_callable=validate_data,
    dag=dag
)

detect_duplicates_task = PythonOperator(
    task_id='detect_duplicates',
    python_callable=detect_duplicates,
    dag=dag
)

resolve_duplicates_task = PythonOperator(
    task_id='resolve_duplicates',
    python_callable=resolve_duplicates,
    dag=dag
)

import_task = PythonOperator(
    task_id='import_to_uma',
    python_callable=import_to_uma,
    dag=dag
)

# Define dependencies
extract_task >> transform_task >> validate_task >> detect_duplicates_task >> resolve_duplicates_task >> import_task
```

### 10.3. Scripts de Migración

**Script de migración de SENASA:**

```bash
#!/bin/bash
# migrate_senasa.sh

echo "Starting SENASA migration..."

# 1. Extract data from SENASA API
echo "Extracting data from SENASA..."
python3 scripts/extract_senasa.py --output data/senasa_raw.json

# 2. Transform data
echo "Transforming data..."
python3 scripts/transform_senasa.py --input data/senasa_raw.json --output data/senasa_transformed.json

# 3. Validate data
echo "Validating data..."
python3 scripts/validate_data.py --input data/senasa_transformed.json --output data/validation_report.json

# 4. Detect duplicates
echo "Detecting duplicates..."
python3 scripts/detect_duplicates.py --input data/senasa_transformed.json --output data/duplicates_report.json

# 5. Resolve duplicates
echo "Resolving duplicates..."
python3 scripts/resolve_duplicates.py --input data/duplicates_report.json --output data/resolutions.json

# 6. Import to UMA
echo "Importing to UMA..."
python3 scripts/import_to_uma.py --input data/resolutions.json --output data/import_report.json

echo "SENASA migration completed!"
echo "Check data/import_report.json for details"
```

---

## 11. Rollback y Contingencia

### 11.1. Estrategia de Rollback

**Niveles de rollback:**

| Nivel | Descripción | Tiempo de Ejecución | Impacto |
|-------|-------------|---------------------|---------|
| **L1: Record-level** | Revertir un registro específico | < 1 min | Mínimo |
| **L2: Batch-level** | Revertir un lote de importación | < 10 min | Bajo |
| **L3: Phase-level** | Revertir una fase completa | < 1 hora | Medio |
| **L4: Full rollback** | Revertir toda la migración | < 4 horas | Alto |

**Implementación:**

```typescript
// rollback-service.ts
class RollbackService {
  public async rollbackRecord(recordId: string): Promise<void> {
    // 1. Get current state
    const current = await umaRepository.findById(recordId);
    
    // 2. Get previous state from snapshot
    const previous = await snapshotRepository.getPreviousState(recordId);
    
    // 3. Restore previous state
    await umaRepository.update(recordId, previous);
    
    // 4. Log rollback
    await kizushi.logEvent({
      type: 'RecordRolledBack',
      recordId,
      from: current,
      to: previous,
      timestamp: new Date()
    });
  }
  
  public async rollbackBatch(batchId: string): Promise<void> {
    // 1. Get all records in batch
    const records = await batchRepository.getRecords(batchId);
    
    // 2. Rollback each record
    for (const record of records) {
      await this.rollbackRecord(record.id);
    }
    
    // 3. Mark batch as rolled back
    await batchRepository.markAsRolledBack(batchId);
  }
  
  public async rollbackPhase(phaseId: string): Promise<void> {
    // 1. Get all batches in phase
    const batches = await phaseRepository.getBatches(phaseId);
    
    // 2. Rollback each batch
    for (const batch of batches) {
      await this.rollbackBatch(batch.id);
    }
    
    // 3. Mark phase as rolled back
    await phaseRepository.markAsRolledBack(phaseId);
  }
}
```

### 11.2. Plan de Contingencia

**Escenarios de contingencia:**

| Escenario | Probabilidad | Impacto | Mitigación |
|-----------|--------------|---------|------------|
| **API de SENASA caída** | Media | Alto | Retry con backoff + cache local |
| **Datos corruptos en fuente** | Baja | Alto | Validación exhaustiva + reject |
| **Duplicados masivos** | Media | Medio | Manual review queue + ML detection |
| **Fallo de base de datos** | Baja | Crítico | Backups + replication |
| **Timeout en importación** | Media | Bajo | Batch processing + retry |
| **Pérdida de conectividad** | Baja | Medio | Offline mode + sync later |

### 11.3. Backup Strategy

**Antes de cada fase:**

1. **Snapshot de base de datos** completa
2. **Backup de archivos** de importación
3. **Backup de configuración** de herramientas
4. **Documentación** de estado actual

**Retención de backups:**

| Tipo de Backup | Retención | Storage |
|----------------|-----------|---------|
| **Database snapshot** | 30 días | S3 + Glacier |
| **Import files** | 90 días | S3 |
| **Configuration** | 1 año | S3 |
| **Logs** | 7 años | KIZUSHI WORM |

---

## 12. Casos Especiales

### 12.1. Equinos NN (No Identificados)

**Estrategia:**

1. **Crear registro temporal** con DID provisional
2. **Flag como NN** en estado_vital
3. **Regularización obligatoria** en 90 días
4. **Notificación automática** si no se regulariza

**Implementación:**

```typescript
// nn-handler.ts
class NNHandler {
  public async importNN(record: NNRecord): Promise<Equino> {
    // 1. Create provisional DID
    const did = DID.create();
    
    // 2. Create equino with NN status
    const equino = await umaService.create({
      did,
      nombre: record.nombre || `NN-${Date.now()}`,
      sexo: record.sexo || 'Macho',
      estado_vital: 'NN',
      tenant_id: record.tenant_id,
      metadata: {
        isNN: true,
        nnRegistrationDate: new Date(),
        regularizationDeadline: new Date(Date.now() + 90 * 24 * 60 * 60 * 1000)
      }
    });
    
    // 3. Schedule regularization reminder
    await scheduler.schedule({
      task: 'nnRegularizationReminder',
      data: { equinoId: equino.id },
      runAt: new Date(Date.now() + 60 * 24 * 60 * 60 * 1000) // 60 days
    });
    
    return equino;
  }
}
```

### 12.2. Datos Incompletos

**Estrategia:**

1. **Importar con campos obligatorios** mínimos
2. **Flag como incompleto**
3. **Notificar al propietario** para completar datos
4. **Deadline** para completar (30 días)

**Campos obligatorios mínimos:**

- `nombre` (o generar temporal)
- `sexo`
- `tenant_id`
- Al menos un identificador (microchip, UELN, o DID)

### 12.3. Conflictos de Datos

**Estrategia:**

1. **Detectar conflictos** durante validación
2. **Priorizar fuente** según confianza (SENASA > Stud Book > FEI > otros)
3. **Log de conflictos** para revisión manual
4. **Notificar al propietario** del conflicto

**Prioridad de fuentes:**

```typescript
const SOURCE_PRIORITY = {
  'SENASA': 100,
  'StudBook': 90,
  'FEI': 80,
  'Sanctuary': 70,
  'Haras': 60,
  'DNA_Lab': 95,
  'Veterinary': 85
};
```

---

## 13. Métricas y Monitoreo

### 13.1. KPIs de Migración

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **% de datos migrados** | > 95% | Migrated / Total source | Diario |
| **% de datos válidos** | > 98% | Valid / Migrated | Diario |
| **% de duplicados resueltos** | 100% | Resolved / Detected | Diario |
| **Tiempo promedio de migración** | < 100ms/record | Total time / Total records | Por lote |
| **Error rate** | < 2% | Errors / Total | Diario |
| **Rollback executions** | 0 | Count | Por fase |
| **Data quality score** | > 90/100 | Composite score | Por fase |

### 13.2. Dashboard de Migración

```typescript
// migration-dashboard.ts
interface MigrationDashboard {
  phase: string;
  progress: {
    total: number;
    migrated: number;
    failed: number;
    duplicates: number;
    pending: number;
  };
  quality: {
    validationRate: number; // percentage
    completenessRate: number;
    accuracyRate: number;
  };
  performance: {
    recordsPerSecond: number;
    averageLatency: number; // ms
    errorRate: number; // percentage
  };
  timeline: {
    startDate: Date;
    estimatedEndDate: Date;
    actualEndDate?: Date;
  };
  alerts: Array<{
    type: string;
    severity: 'low' | 'medium' | 'high' | 'critical';
    message: string;
    timestamp: Date;
  }>;
  lastUpdated: Date;
}
```

### 13.3. Alertas de Migración

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High error rate** | > 5% errores en lote | 🔴 Crítica | Pausar migración + investigar |
| **Duplicate spike** | > 20% duplicados en lote | 🟠 Alta | Revisar fuente de datos |
| **Slow performance** | < 10 records/second | 🟡 Media | Escalar recursos |
| **Validation failure** | < 90% válidos | 🟠 Alta | Revisar reglas de validación |
| **API timeout** | SENASA/FEI API timeout | 🟡 Media | Retry + cache |
| **Database full** | Storage > 90% | 🔴 Crítica | Expandir storage |

---

## 14. ADRs de Migración

### 14.1. ADR-MIG-UMA-001: Migración Incremental en 4 Fases

- **Estado**: Aceptado
- **Contexto:** Migrar 800,000+ equinos de una vez es riesgoso y difícil de debuggear.
- **Decisión:** Dividir migración en 4 fases: SENASA+StudBooks, Sistemas Internos, FEI+Especializados, Validación Final.
- **Consecuencias:**
  - ✅ Menor riesgo por fase
  - ✅ Debugging más fácil
  - ✅ Stakeholders pueden ver progreso
  - ⚠️ Migración toma más tiempo (18 semanas)
  - ⚠️ Requiere coordinación entre fases
  - ⚠️ Posibles dependencias entre fases

### 14.2. ADR-MIG-UMA-002: ML para Detección de Duplicados

- **Estado**: Aceptado
- **Contexto:** Reglas determinísticas no detectan todos los duplicados (nombres similares, fechas cercanas).
- **Decisión:** Implementar modelo de ML para detección de duplicados con confianza > 90%.
- **Consecuencias:**
  - ✅ Mejor detección de duplicados
  - ✅ Reduce revisión manual
  - ✅ Escalable a millones de registros
  - ⚠️ Requiere training data
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita mantenimiento del modelo

### 14.3. ADR-MIG-UMA-003: Crypto-Shredding para Rollback

- **Estado**: Aceptado
- **Contexto:** Rollback tradicional (DELETE + re-import) es lento y riesgoso.
- **Decisión:** Usar crypto-shredding (destrucción de claves) para rollback instantáneo.
- **Consecuencias:**
  - ✅ Rollback instantáneo
  - ✅ Datos técnicamente existen pero inaccesibles
  - ✅ Audit trail de rollback
  - ⚠️ Requiere gestión de claves
  - ⚠️ No aplicable si hay Legal Hold
  - ⚠️ Necesita backup de claves para recovery

### 14.4. ADR-MIG-UMA-004: Staging Database para Validación

- **Estado**: Aceptado
- **Contexto:** Validar datos directamente en producción es riesgoso.
- **Decisión:** Usar staging database para validación y testing antes de producción.
- **Consecuencias:**
  - ✅ Validación segura
  - ✅ Testing de migración
  - ✅ Rollback fácil en staging
  - ⚠️ Costo adicional de infraestructura
  - ⚠️ Requiere sync staging → production
  - ⚠️ Necesita datos de prueba realistas

### 14.5. ADR-MIG-UMA-005: Airflow para Orquestación de Pipelines

- **Estado**: Aceptado
- **Contexto:** Scripts ad-hoc son difíciles de mantener y monitorear.
- **Decisión:** Usar Apache Airflow para orquestar pipelines de migración con DAGs.
- **Consecuencias:**
  - ✅ Visualización de workflows
  - ✅ Retry automático
  - ✅ Monitoring integrado
  - ✅ Scheduling flexible
  - ⚠️ Curva de aprendizaje de Airflow
  - ⚠️ Overhead de infraestructura
  - ⚠️ Requiere mantenimiento de DAGs

### 14.6. ADR-MIG-UMA-006: Great Expectations para Validación de Calidad

- **Estado**: Aceptado
- **Contexto:** Validación manual de calidad de datos no escala.
- **Decisión:** Usar Great Expectations para validación automatizada de calidad de datos.
- **Consecuencias:**
  - ✅ Validación automatizada
  - ✅ Reports de calidad
  - ✅ Detección temprana de problemas
  - ⚠️ Requiere definir expectations
  - ⚠️ Overhead de configuración
  - ⚠️ Necesita mantenimiento de expectations

### 14.7. ADR-MIG-UMA-007: KIZUSHI para Audit Trail de Migración

- **Estado**: Aceptado
- **Contexto:** Migración de 800,000+ equinos requiere audit trail inmutable.
- **Decisión:** Loguear todos los eventos de migración en KIZUSHI con PQC + LTV.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Trazabilidad completa
  - ✅ Compliance con regulaciones
  - ⚠️ Costo de storage WORM
  - ⚠️ Overhead de firma PQC
  - ⚠️ Requiere gestión de LTV archives

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Identifier_Standards.md` | Migración de identificadores |
| `05_Data_Dictionary.md` | Mapeo de datos |
| `01_EPIC_Domain_Model.md` | Entidades a migrar |
| `03_Business_Rules_Catalog.md` | Validación durante migración |
| `10_Privacy_Retention_LegalHold.md` | Privacidad de datos migrados |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Master_Data_Migration_Plan.md` | Plan maestro de migración |
| `09_Cryptographic_Standards.md` | PQC para audit trail |
| `11_Privacy_Framework.md` | Privacidad en migración |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **FHIR** | HL7 | https://www.hl7.org/fhir/ | Migración de datos clínicos |
| **HL7 v2** | HL7 | https://www.hl7.org/ | Integración con veterinarias |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips |
| **UELN** | WAHO | https://www.waho.org/ | Números de vida |
| **SENASA Regulations** | SENASA | https://www.argentina.gob.ar/senasa | Registro oficial |
| **FEI Database** | FEI | https://inside.fei.org/ | Competiciones |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **ETL** | Apache NiFi, Airbyte | Data extraction and transformation |
| **Orchestration** | Apache Airflow | Workflow management |
| **Validation** | Great Expectations, Deequ | Data quality checks |
| **Deduplication** | Custom ML model | Duplicate detection |
| **Database** | PostgreSQL | Staging area |
| **Cache** | Redis | Deduplication cache |
| **Monitoring** | Grafana, Prometheus | Migration metrics |
| **Logging** | ELK Stack | Audit trail |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Import Migration Strategy con 10 principios, 8 fuentes de datos, estrategia de importación masiva, migración de SENASA/Stud Books/FEI, mapeo de datos, validación, manejo de duplicados, cronograma de 18 semanas, herramientas, rollback, casos especiales, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** SENASA API Documentation (`https://www.argentina.gob.ar/senasa/api`)
- **Anexo B:** Stud Book API Documentation (`https://www.studbook.org.ar/api`)
- **Anexo C:** FEI API Documentation (`https://inside.fei.org/api`)
- **Anexo D:** FHIR Specification (`https://www.hl7.org/fhir/`)
- **Anexo E:** Apache Airflow Documentation (`https://airflow.apache.org/docs/`)
- **Anexo F:** Great Expectations Documentation (`https://greatexpectations.io/docs/`)
- **Anexo G:** Migration Scripts Repository (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migration-scripts/`)
- **Anexo H:** Data Mapping Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/data-mapping/`)
- **Anexo I:** Validation Rules Catalog (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/validation-rules.json`)
- **Anexo J:** Duplicate Detection Model (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/ml-model/`)
- **Anexo K:** Migration Dashboard Template (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/dashboard/`)
- **Anexo L:** Rollback Procedures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rollback-procedures.md`)

---

<div align="center">
<i>馬 — "Caballo" — Migración de datos con integridad y trazabilidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📦 Este documento contiene la estrategia de importación y migración del motor UMA. Acceso obligatorio para Data Engineers, Migration Leads y DBAs.</i>
</div>