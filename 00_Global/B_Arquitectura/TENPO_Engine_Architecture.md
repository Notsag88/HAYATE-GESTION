# TENPO Engine Architecture — Motor de Instalaciones y Logística

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** TENPO (店舗) — Local/Establecimiento  
> **EPIC:** 09_EPIC_Instalaciones_Logistica_e_Inventario  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, gerentes de operaciones, auditores técnicos y de seguridad física  

---

## 📋 Tabla de Contenidos

- [1. Propósito del Motor](#1-propósito-del-motor)
- [2. Fronteras y Solapamientos Resueltos](#2-fronteras-y-solapamientos-resueltos)
- [3. Modelo de Dominio](#3-modelo-de-dominio)
- [4. APIs y Eventos Públicos](#4-apis-y-eventos-públicos)
- [5. Máquina de Estados](#5-máquina-de-estados)
- [6. Integración con SHUGO IAM](#6-integración-con-shugo-iam)
- [7. Consideraciones de Escalabilidad](#7-consideraciones-de-escalabilidad)
- [8. ADRs del Motor](#8-adrs-del-motor)
- [9. Referencias Cruzadas](#9-referencias-cruzadas)

---

## 1. Propósito del Motor

### 1.1. ¿Qué es el Motor TENPO?

**TENPO (店舗)** es el motor de **Instalaciones, Logística e Inventario** de HAYATE. Es el **motor físico y operativo** que gestiona DÓNDE está cada caballo, qué recursos tiene disponibles el santuario, cómo se mueven los equinos entre ubicaciones, y cómo se mantienen las instalaciones en condiciones óptimas. TENPO incorpora tecnologías de vanguardia como **IoT para monitoreo de instalaciones en tiempo real**, **Digital Twin de infraestructura**, **trazabilidad de lotes con blockchain-like audit trail**, **control de acceso físico integrado con SHUGO**, **mantenimiento predictivo con ML**, **GPS tracking para traslados**, **gestión de flota con telemetría**, **protocolos de emergencia automatizados** y **criptografía post-cuántica** para certificados de disposición ambiental y documentos legales.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Modelado Jerárquico de Instalaciones** | Organización → Sedes → Zonas → Ubicaciones específicas | 🔴 Crítica | Digital Twin de infraestructura |
| **Gestión de Inventario de Infraestructura** | Boxes, paddocks, bebederos, comederos, cercas, equipos | 🔴 Crítica | IoT sensors, mantenimiento predictivo |
| **Mapa y Capacidad de Instalaciones** | Dashboard de ocupación en tiempo real, alertas de saturación | 🔴 Crítica | Real-time monitoring, ML predictivo |
| **Asignación y Reubicación de Equinos** | Trazabilidad completa de ubicaciones históricas | 🔴 Crítica | GPS, RFID, IoT |
| **Cuarentena Física y Aislamiento Sanitario** | Zona exclusiva con acceso restringido | 🔴 Crítica | Control de acceso físico, IoT |
| **Compatibilidad de Convivencia en Paddocks** | Cruce de datos de comportamiento para evitar lesiones | 🔴 Crítica | ML de comportamiento, IoT |
| **Stock de Alimentos con Trazabilidad de Lotes** | Lote, fecha de vencimiento, cadena de frío, recall | 🔴 Crítica | Blockchain-like audit trail, IoT |
| **Inventario de Insumos Generales** | Materiales de cama, herraduras, herramientas, EPP | 🟡 Alta | RFID, automated reordering |
| **Farmacia (Inventario Físico)** | Stock físico de medicamentos, lotes, cadena de frío | 🔴 Crítica | Integración VITA, control de sustancias |
| **Flota de Vehículos y Transporte** | Camionetas, trailers, ambulancias equinas | 🔴 Crítica | GPS, telemetría, mantenimiento |
| **Traslados con Trazabilidad GPS** | Ruta, tiempos, responsable, documentación sanitaria | 🔴 Crítica | GPS tracking, PQC, APIs SENASA |
| **Proveedores y Órdenes de Compra** | Proveedores evaluados, órdenes, facturación | 🟡 Alta | ERP integration |
| **Mantenimiento Preventivo y Correctivo** | Plan de mantenimiento, órdenes de trabajo, historial | 🔴 Crítica | ML predictivo, IoT |
| **Control de Acceso Físico a Zonas Restringidas** | Farmacia, quirófano, cuarentena | 🔴 Crítica | SHUGO IAM, biometría, RFID |
| **Protocolos de Emergencia y Evacuación** | Planes de emergencia, simulacros, puntos de encuentro | 🔴 Crítica | Automated alerts, IoT |
| **Gestión de Residuos y Cumplimiento Ambiental** | Estiércol, aguas servidas, restos de medicamentos | 🟡 Alta | Certificados ambientales PQC |
| **Voluntarios en Sitio** | Turnos, asignación a áreas, registro de horas | 🟡 Alta | Integración HITO |
| **Planificación de Capacidad a Futuro** | Proyección de ocupación, necesidad de nuevas instalaciones | 🟡 Alta | ML predictivo, Digital Twin |

### 1.3. Principios de Diseño

1. **Seguridad Física Primero**: El bienestar del equino y del staff depende de instalaciones seguras.
2. **Trazabilidad Completa**: Cada movimiento de equino, cada lote de alimento, cada mantenimiento queda registrado.
3. **Monitoreo en Tiempo Real**: IoT proporciona visibilidad continua del estado de instalaciones y recursos.
4. **Mantenimiento Predictivo**: ML anticipa fallos antes de que ocurran, previniendo emergencias.
5. **Control de Acceso Granular**: Solo personal autorizado accede a zonas restringidas, con auditoría completa.
6. **Cumplimiento Ambiental**: Gestión de residuos y disposición final con certificación legal.
7. **Integración con SHUGO**: Control de acceso físico mapeado a roles lógicos de SHUGO IAM.
8. **Resiliencia Operativa**: Protocolos de emergencia automatizados para situaciones críticas.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor TENPO

**TENPO es dueño de:**
- Modelo jerárquico de instalaciones (organización → sedes → zonas → ubicaciones)
- Inventario de infraestructura (boxes, paddocks, equipos, vehículos)
- Mapa de capacidad y ocupación en tiempo real
- Asignación y reubicación física de equinos
- Cuarentena física y aislamiento sanitario (ejecución operativa)
- Compatibilidad de convivencia en paddocks compartidos
- Stock de alimentos con trazabilidad de lotes
- Inventario de insumos generales y materiales
- Farmacia (inventario físico, no prescripción clínica)
- Flota de vehículos y transporte especializado
- Traslados con trazabilidad GPS y logística
- Proveedores y órdenes de compra
- Mantenimiento preventivo y correctivo de instalaciones
- Control de acceso físico a zonas restringidas
- Protocolos de emergencia y evacuación
- Gestión de residuos y cumplimiento ambiental
- Voluntarios en sitio (turnos, asignación)
- Planificación de capacidad a futuro

**TENPO NO es dueño de:**
- Identidad y estado vital del equino (→ UMA)
- Prescripción de medicamentos (→ VITA, TENPO solo gestiona stock físico)
- Plan de rehabilitación (→ KAIFUKU)
- Plan de transición y retiro (→ SHŪTEN)
- Proceso de adopción (→ MATCH)
- Fallecimiento y necropsia (→ MEMORIA)
- Identidad de actores humanos y roles (→ HITO)
- Control de acceso lógico (→ SHUGO IAM, TENPO solo mapea a control físico)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Stock de farmacia vs. prescripción** | VITA (VIT-09) | **TENPO gestiona** inventario físico de medicamentos, lotes, cadena de frío; **VITA prescribe** y valida clínicamente el dispensado. Contrato: `SolicitudDispensado` → `ValidacionClinica` → `EntregaFisica`. |
| **Traslados vs. plan de transición** | SHŪTEN (SHU-09) | **SHŪTEN define** el plan de transición (qué equino, cuándo, a dónde); **TENPO ejecuta** la logística (vehículo, ruta, documentación sanitaria, GPS tracking). |
| **Cuarentena física vs. protocolo sanitario** | VITA (VIT-18), RESCUE (RES-14) | **VITA/RESCUE definen** el protocolo sanitario (duración, tests, criterios de alta); **TENPO ejecuta** el aislamiento físico y control de acceso. |
| **Control de acceso físico vs. roles SHUGO** | SHUGO IAM (HITO) | **SHUGO gestiona** identidad y roles lógicos; **TENPO mapea** roles a controles físicos (cerraduras electrónicas, biometría, RFID). |
| **Mantenimiento de instalaciones vs. operación** | Todos los motores | **TENPO gestiona** mantenimiento de infraestructura; otros motores solicitan intervenciones según necesidad operativa. |
| **Gestión de residuos vs. disposición final** | MEMORIA (MEM-06) | **TENPO gestiona** residuos operativos diarios (estiércol, aguas); **MEMORIA gestiona** disposición final de cadáveres con certificación ambiental. |
| **Voluntarios en sitio vs. identidad** | HITO (HIT-10) | **HITO gestiona** identidad y competencias del voluntario; **TENPO gestiona** turnos, asignación a áreas, registro de horas en sitio. |
| **Proveedores vs. compras** | OMOTE (OMOTE-12) | **TENPO gestiona** proveedores y órdenes de compra operativas; **OMOTE consolida** en contabilidad general y reportes financieros. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml TENPO_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor TENPO — HAYATE (疾風) v2.0

package "Motor TENPO (Límites del Motor)" {
    rectangle "Modelo Jerárquico\n(Org → Sedes → Zonas → Ubicaciones)" as Modelo
    rectangle "Inventario de Infraestructura\n(IoT + Mantenimiento)" as Infraestructura
    rectangle "Mapa de Capacidad\n(Real-time + ML)" as Capacidad
    rectangle "Asignación de Equinos\n(GPS + RFID)" as Asignacion
    rectangle "Cuarentena Física\n(Control de Acceso)" as Cuarentena
    rectangle "Compatibilidad de Convivencia\n(ML de Comportamiento)" as Convivencia
    rectangle "Stock de Alimentos\n(Trazabilidad de Lotes)" as Alimentos
    rectangle "Inventario de Insumos\n(RFID + Auto-reorder)" as Insumos
    rectangle "Farmacia Física\n(Integración VITA)" as Farmacia
    rectangle "Flota de Vehículos\n(GPS + Telemetría)" as Flota
    rectangle "Traslados\n(GPS + Documentación PQC)" as Traslados
    rectangle "Proveedores\n(Órdenes de Compra)" as Proveedores
    rectangle "Mantenimiento\n(ML Predictivo + IoT)" as Mantenimiento
    rectangle "Control de Acceso Físico\n(Biometría + RFID)" as Acceso
    rectangle "Protocolos de Emergencia\n(Automated Alerts)" as Emergencia
    rectangle "Gestión de Residuos\n(Certificados Ambientales)" as Residuos
}

package "Motores Externos (Fuera de TENPO)" {
    rectangle "UMA\n(Identidad del Equino)" as UMA
    rectangle "VITA\n(Prescripción + Farmacia Clínica)" as VITA
    rectangle "RESCUE\n(Cuarentena Sanitaria)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "SHŪTEN\n(Plan de Transición)" as SHUTEN
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Disposición Final)" as MEMORIA
    rectangle "HITO\n(Identidad de Actores)" as HITO
    rectangle "SHUGO IAM\n(Roles y Permisos)" as SHUGO
    rectangle "OMOTE\n(Contabilidad)" as OMOTE
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
    rectangle "AI Platform\n(ML Predictivo)" as AI
}

' Relaciones
UMA --> TENPO : "Consulta ubicación\nactual del equino"
TENPO --> UMA : "Notifica cambio\nde ubicación"
VITA --> TENPO : "Solicita dispensado\nde medicamentos"
TENPO --> VITA : "Confirma entrega\nfísica de medicamentos"
RESCUE --> TENPO : "Solicita cuarentena\nfísica para equino rescatado"
TENPO --> RESCUE : "Confirma aislamiento\nfísico ejecutado"
KAIFUKU --> TENPO : "Solicita instalaciones\nespecíficas para rehab"
TENPO --> KAIFUKU : "Confirma disponibilidad\nde instalaciones"
SHUTEN --> TENPO : "Solicita traslado\nde equino"
TENPO --> SHUTEN : "Ejecuta traslado\ncon GPS tracking"
MATCH --> TENPO : "Consulta disponibilidad\nde instalaciones"
TENPO --> MATCH : "Confirma instalaciones\npara visita pre-adopción"
MEMORIA --> TENPO : "Solicita disposición\nfinal de cadáver"
TENPO --> MEMORIA : "Ejecuta disposición\ncon certificado ambiental"
HITO --> TENPO : "Proporciona identidad\nde voluntarios"
TENPO --> HITO : "Registra horas\ny asignación de voluntarios"
SHUGO --> TENPO : "Proporciona roles\ny permisos lógicos"
TENPO --> SHUGO : "Mapea roles a\ncontrol de acceso físico"
OMOTE --> TENPO : "Consolida compras\nen contabilidad"
TENPO --> OMOTE : "Envía órdenes de compra\ny facturación"
KIZUSHI --> TENPO : "Sella eventos\ncon firma PQC"
AI --> TENPO : "Predice mantenimiento\ny capacidad futura"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml TENPO_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor TENPO (Instalaciones y Logística) v2.0

entity "Organizacion" as Org {
    * id: UUID
    --
    nombre: string
    tipo: enum(Santuario, Refugio, Hara, Clinica)
    sedes: JSONB (array de UUIDs de Sede)
    tenant_id: UUID
}

entity "Sede" as Sede {
    * id: UUID
    --
    organizacion_id: UUID
    nombre: string
    ubicacion: GeoJSON
    capacidad_total: integer
    capacidad_actual: integer
    zonas: JSONB (array de UUIDs de Zona)
    instalaciones: JSONB (array de UUIDs de Instalacion)
}

entity "Zona" as Zona {
    * id: UUID
    --
    sede_id: UUID
    nombre: string
    tipo: enum(Residencial, Cuarentena, Clinica, Administrativa, Almacenamiento)
    capacidad: integer
    ocupacion_actual: integer
    restricciones_acceso: JSONB (roles SHUGO requeridos)
    instalaciones: JSONB (array de UUIDs de Instalacion)
}

entity "Instalacion" as Instalacion {
    * id: UUID
    --
    zona_id: UUID
    tipo: enum(Box, Paddock, Pradera, Clinica, Quirófano, Farmacia, Almacen)
    nombre: string
    capacidad: integer
    ocupacion_actual: integer
    equipamiento: JSONB (bebederos, comederos, cercas, etc.)
    estado: enum(Operativa, Mantenimiento, FueraDeServicio)
    iot_sensors: JSONB (temperatura, humedad, movimiento)
    ultimo_mantenimiento: date
    proximo_mantenimiento: date
}

entity "EquinoUbicacion" as Ubicacion {
    * id: UUID
    --
    equino_id: UUID
    instalacion_id: UUID
    fecha_ingreso: datetime
    fecha_egreso: datetime
    motivo: string
    responsable: UUID
    firma_pqc: JSONB
}

entity "LoteAlimento" as Lote {
    * id: UUID
    --
    producto: string
    lote_numero: string
    fabricante: UUID
    fecha_produccion: date
    fecha_vencimiento: date
    cantidad_kg: decimal
    ubicacion_almacen: UUID
    cadena_frio: boolean
    trazabilidad_hash: string (SHA-512 encadenado)
    estado: enum(Disponible, Reservado, Usado, Vencido, Retirado)
}

entity "Insumo" as Insumo {
    * id: UUID
    --
    tipo: enum(Cama, Herradura, Herramienta, EPP, MaterialLimpieza)
    nombre: string
    stock_actual: integer
    stock_minimo: integer
    stock_maximo: integer
    ubicacion_almacen: UUID
    auto_reorder: boolean
    proveedor_preferido: UUID
}

entity "Medicamento" as Medicamento {
    * id: UUID
    --
    nombre: string
    principio_activo: string
    lote: string
    fabricante: UUID
    fecha_vencimiento: date
    stock_actual: integer
    cadena_frio: boolean
    sustancia_controlada: boolean
    ubicacion_farmacia: UUID
    trazabilidad_hash: string
}

entity "Vehiculo" as Vehiculo {
    * id: UUID
    --
    tipo: enum(Camioneta, Trailer, AmbulanciaEquina)
    marca: string
    modelo: string
    patente: string
    capacidad: integer
    estado: enum(Operativo, Mantenimiento, FueraDeServicio)
    gps_device_id: string
    ultimo_mantenimiento: date
    proximo_mantenimiento: date
    seguro_poliza: string
    seguro_vencimiento: date
}

entity "Traslado" as Traslado {
    * id: UUID
    --
    vehiculo_id: UUID
    equino_id: UUID
    origen: GeoJSON
    destino: GeoJSON
    fecha_salida: datetime
    fecha_llegada_estimada: datetime
    fecha_llegada_real: datetime
    responsable: UUID
    documentacion_sanitaria: JSONB (certificados PQC)
    gps_tracking: JSONB (array de coordenadas)
    estado: enum(Programado, EnCurso, Completado, Cancelado)
    incidencias: JSONB
}

entity "Proveedor" as Proveedor {
    * id: UUID
    --
    nombre: string
    tipo: enum(Alimento, Medicamento, Insumo, Servicio, Transporte)
    contacto: JSONB
    evaluacion: integer (0-100)
    certificaciones: JSONB
    contratos_activos: JSONB
}

entity "OrdenCompra" as Orden {
    * id: UUID
    --
    proveedor_id: UUID
    items: JSONB (array de productos, cantidades, precios)
    fecha_solicitud: datetime
    fecha_aprobacion: datetime
    fecha_entrega_estimada: datetime
    fecha_entrega_real: datetime
    estado: enum(Solicitada, Aprobada, EnTransito, Entregada, Cancelada)
    monto_total: decimal
    moneda: string
}

entity "Mantenimiento" as Mantenimiento {
    * id: UUID
    --
    instalacion_id: UUID
    tipo: enum(Preventivo, Correctivo, Predictivo)
    descripcion: string
    fecha_programada: date
    fecha_ejecucion: date
    responsable: UUID
    costo: decimal
    repuestos: JSONB
    estado: enum(Programado, EnCurso, Completado, Cancelado)
    firma_pqc: JSONB
}

entity "ControlAcceso" as Acceso {
    * id: UUID
    --
    zona_id: UUID
    actor_id: UUID
    rol_shugo: string
    tipo_acceso: enum(Biometria, RFID, Tarjeta, PIN)
    fecha_registro: datetime
    fecha_expiracion: datetime
    estado: enum(Activo, Suspendido, Expirado)
}

entity "Emergencia" as Emergencia {
    * id: UUID
    --
    tipo: enum(Incendio, Inundacion, EscapeEquinos, AccidentePersonal)
    sede_id: UUID
    fecha_activacion: datetime
    protocolo: string
    personal_evacuado: JSONB
    equinos_evacuados: JSONB
    punto_encuentro: GeoJSON
    estado: enum(Activada, EnCurso, Resuelta)
    firma_pqc: JSONB
}

' Relaciones
Org ||--o{ Sede : "contiene"
Sede ||--o{ Zona : "contiene"
Zona ||--o{ Instalacion : "contiene"
Instalacion ||--o{ Ubicacion : "alberga"
Sede ||--o{ Lote : "almacena"
Sede ||--o{ Insumo : "almacena"
Sede ||--o{ Medicamento : "almacena"
Sede ||--o{ Vehiculo : "opera"
Vehiculo ||--o{ Traslado : "ejecuta"
Proveedor ||--o{ Orden : "recibe"
Instalacion ||--o{ Mantenimiento : "requiere"
Zona ||--o{ ControlAcceso : "restringe"
Sede ||--o{ Emergencia : "gestiona"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **GeoJSON** | type (Point/Polygon), coordinates (lat, lng), accuracy (meters) | Coordenadas válidas, precisión < 10m |
| **IoT_Sensor** | tipo (temperatura, humedad, movimiento, puerta), valor, unidad, timestamp | Valor dentro de rango fisiológico/operativo |
| **Lote_Trazabilidad** | lote_numero, fecha_produccion, fecha_vencimiento, hash_encadenado (SHA-512) | Hash válido, fechas coherentes |
| **GPS_Tracking** | coordenadas (array de GeoJSON), timestamps, velocidad, ruta_optima | Ruta válida, timestamps ordenados |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas |
| **Stock_Niveles** | actual, minimo, maximo, unidad | actual >= 0, minimo < maximo |
| **Mantenimiento_Plan** | tipo, frecuencia, ultimo, proximo, responsable | Fechas coherentes, responsable válido |
| **ControlAcceso_Perfil** | rol_shugo, tipo_acceso, fecha_expiracion, zonas_permitidas | Expiración futura, zonas válidas |
| **Emergencia_Protocolo** | tipo, pasos (array), personal_responsable, punto_encuentro | Protocolo completo, personal asignado |

### 3.3. Agregados

**Aggregate Root: Sede**
- Controla todas las instalaciones, zonas, inventario y operaciones dentro de una sede.
- Valida que la capacidad no se exceda en ninguna zona o instalación.
- Emite eventos de dominio firmados con PQC.
- Coordina con IoT para monitoreo en tiempo real.
- Garantiza que los controles de acceso físico estén sincronizados con SHUGO IAM.

**Invariantes del Aggregate:**
1. Una sede no puede exceder su capacidad total de equinos.
2. Las zonas de cuarentena deben tener control de acceso restringido.
3. Los medicamentos con cadena de frío deben mantener temperatura entre 2-8°C.
4. Los vehículos deben tener seguro vigente y mantenimiento al día.
5. Las órdenes de compra deben estar aprobadas antes de ejecutarse.
6. Los protocolos de emergencia deben activarse automáticamente ante detectores IoT.
7. Todo traslado debe tener documentación sanitaria válida antes de salir.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: TENPO Engine API
  description: Motor de Instalaciones y Logística con IoT, ML Predictivo y PQC
  version: 2.0.0

paths:
  /api/v2/sedes:
    post:
      summary: Registrar nueva sede con modelo jerárquico
      operationId: registrarSede
      tags: [Sede]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarSedeDTO'
      responses:
        '201':
          description: Sede registrada con Digital Twin inicializado

  /api/v2/instalaciones/{id}/ocupacion:
    get:
      summary: Consultar ocupación en tiempo real con IoT
      operationId: consultarOcupacion
      tags: [Instalacion]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Ocupación actual con métricas IoT

  /api/v2/equinos/ubicacion:
    post:
      summary: Registrar cambio de ubicación de equino (GPS/RFID)
      operationId: registrarUbicacion
      tags: [Ubicacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarUbicacionDTO'
      responses:
        '201':
          description: Ubicación registrada con trazabilidad

  /api/v2/lotes-alimento:
    post:
      summary: Registrar lote de alimento con trazabilidad de cadena
      operationId: registrarLote
      tags: [Lote]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarLoteDTO'
      responses:
        '201':
          description: Lote registrado con hash de trazabilidad

  /api/v2/traslados:
    post:
      summary: Programar traslado con GPS tracking y documentación PQC
      operationId: programarTraslado
      tags: [Traslado]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProgramarTrasladoDTO'
      responses:
        '201':
          description: Traslado programado con documentación sanitaria

  /api/v2/mantenimiento/predictivo:
    get:
      summary: Consultar predicciones de mantenimiento con ML
      operationId: consultarMantenimientoPredictivo
      tags: [Mantenimiento]
      responses:
        '200':
          description: Predicciones de mantenimiento con priorización

  /api/v2/control-acceso/zonas-restringidas:
    post:
      summary: Configurar control de acceso físico a zona restringida
      operationId: configurarAcceso
      tags: [Acceso]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConfigurarAccesoDTO'
      responses:
        '201':
          description: Control de acceso configurado con SHUGO IAM

  /api/v2/emergencias/activar:
    post:
      summary: Activar protocolo de emergencia automatizado
      operationId: activarEmergencia
      tags: [Emergencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ActivarEmergenciaDTO'
      responses:
        '201':
          description: Emergencia activada con protocolo automatizado

components:
  schemas:
    RegistrarSedeDTO:
      type: object
      required: [nombre, ubicacion, capacidad_total]
      properties:
        nombre:
          type: string
        ubicacion:
          type: object
          properties:
            lat:
              type: number
            lng:
              type: number
        capacidad_total:
          type: integer
        zonas:
          type: array
          items:
            $ref: '#/components/schemas/ZonaDTO'

    ZonaDTO:
      type: object
      required: [nombre, tipo, capacidad]
      properties:
        nombre:
          type: string
        tipo:
          type: string
          enum: [Residencial, Cuarentena, Clinica, Administrativa, Almacenamiento]
        capacidad:
          type: integer
        restricciones_acceso:
          type: array
          items:
            type: string
            description: "Roles SHUGO requeridos"

    RegistrarUbicacionDTO:
      type: object
      required: [equino_id, instalacion_id, responsable]
      properties:
        equino_id:
          type: string
          format: uuid
        instalacion_id:
          type: string
          format: uuid
        responsable:
          type: string
          format: uuid
        motivo:
          type: string
        firma_pqc:
          type: object

    RegistrarLoteDTO:
      type: object
      required: [producto, lote_numero, fabricante, fecha_vencimiento, cantidad_kg]
      properties:
        producto:
          type: string
        lote_numero:
          type: string
        fabricante:
          type: string
          format: uuid
        fecha_produccion:
          type: string
          format: date
        fecha_vencimiento:
          type: string
          format: date
        cantidad_kg:
          type: number
        cadena_frio:
          type: boolean

    ProgramarTrasladoDTO:
      type: object
      required: [vehiculo_id, equino_id, origen, destino, responsable, documentacion_sanitaria]
      properties:
        vehiculo_id:
          type: string
          format: uuid
        equino_id:
          type: string
          format: uuid
        origen:
          type: object
        destino:
          type: object
        responsable:
          type: string
          format: uuid
        documentacion_sanitaria:
          type: array
          items:
            type: object
            description: "Certificados PQC de SENASA/Stud Book"

    ConfigurarAccesoDTO:
      type: object
      required: [zona_id, roles_shugo, tipo_acceso]
      properties:
        zona_id:
          type: string
          format: uuid
        roles_shugo:
          type: array
          items:
            type: string
        tipo_acceso:
          type: string
          enum: [Biometria, RFID, Tarjeta, PIN]
        fecha_expiracion:
          type: string
          format: date-time

    ActivarEmergenciaDTO:
      type: object
      required: [tipo, sede_id, protocolo]
      properties:
        tipo:
          type: string
          enum: [Incendio, Inundacion, EscapeEquinos, AccidentePersonal]
        sede_id:
          type: string
          format: uuid
        protocolo:
          type: string
        personal_responsable:
          type: array
          items:
            type: string
            format: uuid
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **SedeRegistrada** | `{sede_id, nombre, ubicacion, capacidad_total}` | Nueva sede registrada | KIZUSHI, AI Platform (Digital Twin) | SHA-512 + ML-DSA |
| **InstalacionOcupada** | `{instalacion_id, equino_id, fecha_ingreso}` | Equino asignado a instalación | KIZUSHI, UMA (actualiza ubicación) | SHA-512 + ML-DSA |
| **LoteRegistrado** | `{lote_id, producto, lote_numero, trazabilidad_hash}` | Lote de alimento registrado | KIZUSHI, VITA (si es medicamento) | SHA-512 + ML-DSA |
| **TrasladoIniciado** | `{traslado_id, vehiculo_id, equino_id, origen, destino}` | Traslado comienza con GPS activo | KIZUSHI, NOTIFY (monitoreo), SHŪTEN (si es transición) | SHA-512 + ML-DSA |
| **TrasladoCompletado** | `{traslado_id, fecha_llegada_real, incidencias}` | Traslado finalizado | KIZUSHI, UMA (actualiza ubicación), NOTIFY | SHA-512 + ML-DSA |
| **MantenimientoProgramado** | `{mantenimiento_id, instalacion_id, tipo, fecha_programada}` | Mantenimiento agendado | KIZUSHI, NOTIFY (recordatorio) | SHA-512 + ML-DSA |
| **MantenimientoPredictivo** | `{instalacion_id, prediccion_fallo, probabilidad, recomendacion}` | ML detecta posible fallo | KIZUSHI, NOTIFY (alerta preventiva), Mantenimiento | SHA-512 + ML-DSA |
| **AccesoFisicoRegistrado** | `{zona_id, actor_id, rol_shugo, fecha_acceso}` | Acceso físico a zona restringida | KIZUSHI, SHUGO (auditoría) | SHA-512 + ML-DSA |
| **EmergenciaActivada** | `{emergencia_id, tipo, sede_id, protocolo}` | Emergencia detectada/activada | KIZUSHI, NOTIFY (alertas masivas), HITO (personal) | SHA-512 + ML-DSA |
| **CapacidadSaturada** | `{sede_id, zona_id, ocupacion, capacidad}` | Ocupación excede 90% | KIZUSHI, NOTIFY (alerta), AI Platform (predicción) | SHA-512 + ML-DSA |
| **LoteVencido** | `{lote_id, producto, fecha_vencimiento}` | Lote próximo a vencer | KIZUSHI, NOTIFY (alerta), OMOTE (contabilidad) | SHA-512 + ML-DSA |
| **VehiculoMantenimientoRequerido** | `{vehiculo_id, tipo_mantenimiento, km_actual, proximo_servicio}` | ML predice mantenimiento | KIZUSHI, NOTIFY (alerta), Mantenimiento | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml TENPO_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor TENPO v2.0

actor OperadorLogistica
participant "TENPO Service" as TENPO
participant "IoT Platform\n(Sensores + GPS)" as IoT
participant "AI Platform\n(ML Predictivo)" as AI
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY
participant "SHUGO IAM" as SHUGO

OperadorLogistica -> TENPO : 1. POST /traslados\n(ProgramarTrasladoDTO)
TENPO -> TENPO : 2. Valida documentación\nsanitaria PQC
TENPO -> IoT : 3. Activa GPS tracking\nen vehículo
IoT --> TENPO : 4. GPS activo\n(coordenadas en tiempo real)
TENPO -> Crypto : 5. Firma documentación\n(Ed25519 + ML-DSA)
Crypto --> TENPO : 6. Firma híbrida PQC
TENPO -> KIZUSHI : 7. Persiste evento\n(TrasladoIniciado)
KIZUSHI -> KIZUSHI : 8. Sella con hash\n(SHA-512 encadenado)
TENPO -> MQ : 9. Publica evento
MQ -> NOTIFY : 10. Notifica a equipo\n"Traslado iniciado"
MQ -> SHUGO : 11. Valida permisos\ndel responsable
TENPO --> OperadorLogistica : 12. Response 201\n(Traslado programado)

IoT -> TENPO : 13. Sensor IoT detecta\ntemperatura fuera de rango
TENPO -> AI : 14. Analiza patrón\n(ML predictivo)
AI --> TENPO : 15. Predicción: fallo\nen 48h (95% confianza)
TENPO -> Crypto : 16. Firma alerta\n(PQC)
Crypto --> TENPO : 17. Firma válida
TENPO -> KIZUSHI : 18. Persiste evento\n(MantenimientoPredictivo)
TENPO -> MQ : 19. Publica alerta
MQ -> NOTIFY : 20. Alerta preventiva\n"Mantenimiento requerido"
MQ -> Mantenimiento : 21. Agenda intervención\npreventiva

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Ciclo de Vida de una Instalación

```plantuml
@startuml TENPO_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida de Instalación (TENPO) v2.0

[*] --> InstalacionOperativa : "Instalación registrada\n(IoT configurado)"

InstalacionOperativa --> Ocupada : "Equino asignado\n(GPS/RFID)"
Ocupada --> Disponible : "Equino desasignado\n(limpieza completada)"

InstalacionOperativa --> MantenimientoProgramado : "Mantenimiento preventivo\nagendado"
MantenimientoProgramado --> MantenimientoEnCurso : "Técnico asignado\n(repuestos disponibles)"
MantenimientoEnCurso --> InstalacionOperativa : "Mantenimiento completado\n(firma PQC)"

InstalacionOperativa --> FalloDetectado : "IoT/ML detecta anomalía\n(alerta automática)"
FalloDetectado --> MantenimientoCorrectivo : "Orden de trabajo creada\n(prioridad alta)"
MantenimientoCorrectivo --> InstalacionOperativa : "Reparación completada\n(firma PQC)"

InstalacionOperativa --> EmergenciaActivada : "Protocolo de emergencia\nactivado"
EmergenciaActivada --> EvaluacionDanios : "Emergencia resuelta\nevaluación de daños"
EvaluacionDanios --> MantenimientoCorrectivo : "Daños detectados\n(reparación requerida)"
EvaluacionDanios --> InstalacionOperativa : "Sin daños\n(operación normal)"

InstalacionOperativa --> FueraDeServicio : "Daño irreparable\no mantenimiento mayor"
FueraDeServicio --> [*] : "Instalación dada de baja\n(documentación PQC)"

Disponible --> Ocupada : "Nuevo equino asignado"
Disponible --> MantenimientoProgramado : "Mantenimiento preventivo"

note right of InstalacionOperativa
  IoT monitorea:
  temperatura, humedad,
  movimiento, puertas
end note

note right of MantenimientoEnCurso
  ML predictivo anticipa
  fallos antes de que ocurran
  Reducción de emergencias
end note

note right of EmergenciaActivada
  Protocolo automatizado
  Notificaciones masivas
  Evacuación guiada
end note

note right of FueraDeServicio
  Documentación legal
  Firma PQC
  Auditoría completa
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **InstalacionOperativa** | Ocupada | EquinoAsignado | Capacidad disponible, compatibilidad de convivencia | Ed25519 + ML-DSA |
| **Ocupada** | Disponible | EquinoDesasignado | Limpieza completada, inspección OK | Ed25519 + ML-DSA |
| **InstalacionOperativa** | MantenimientoProgramado | MantenimientoAgendado | Fecha programada válida, técnico disponible | Ed25519 + ML-DSA |
| **MantenimientoProgramado** | MantenimientoEnCurso | TecnicoAsignado | Repuestos disponibles, acceso autorizado | Ed25519 + ML-DSA |
| **MantenimientoEnCurso** | InstalacionOperativa | MantenimientoCompletado | Inspección post-mantenimiento OK, firma PQC | Ed25519 + ML-DSA |
| **InstalacionOperativa** | FalloDetectado | AnomaliaDetectada | IoT/ML detecta parámetros fuera de rango | Ed25519 + ML-DSA |
| **FalloDetectado** | MantenimientoCorrectivo | OrdenTrabajoCreada | Prioridad definida, técnico asignado | Ed25519 + ML-DSA |
| **MantenimientoCorrectivo** | InstalacionOperativa | ReparacionCompletada | Reparación verificada, firma PQC | Ed25519 + ML-DSA |
| **InstalacionOperativa** | EmergenciaActivada | EmergenciaDetectada | Sensor IoT activa protocolo (incendio, inundación) | Ed25519 + ML-DSA |
| **EmergenciaActivada** | EvaluacionDanios | EmergenciaResuelta | Personal evacuado, situación controlada | Ed25519 + ML-DSA |
| **EvaluacionDanios** | MantenimientoCorrectivo | DaniosDetectados | Inspección revela daños estructurales | Ed25519 + ML-DSA |
| **EvaluacionDanios** | InstalacionOperativa | SinDanios | Inspección confirma operación normal | Ed25519 + ML-DSA |
| **InstalacionOperativa** | FueraDeServicio | DanoIrreparable | Evaluación técnica determina irreparabilidad | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición InstalacionOperativa -> Ocupada con ML de compatibilidad
interface TransicionOcupacionContext {
  instalacion: {
    id: UUID;
    tipo: 'Box' | 'Paddock' | 'Pradera';
    capacidad: number;
    ocupacion_actual: number;
    equipamiento: string[];
  };
  equino: {
    id: UUID;
    comportamiento: {
      dominancia: number; // 0-100
      agresividad: number; // 0-100
      socializacion: number; // 0-100
    };
    compatibilidad_grupo: UUID[]; // IDs de equinos compatibles
  };
  grupo_actual: Array<{
    equino_id: UUID;
    comportamiento: {
      dominancia: number;
      agresividad: number;
      socializacion: number;
    };
  }>;
  prediccionML: {
    compatibilidad_score: number; // 0-100
    riesgo_lesiones: number; // 0-100
    recomendacion: 'Aprobado' | 'Condicionado' | 'Rechazado';
    modelo_version: string;
  };
  responsable: {
    id: UUID;
    rol: string;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeOcuparInstalacion(instalacion: Instalacion, contexto: TransicionOcupacionContext): boolean {
  // Guarda 1: Instalación debe tener capacidad disponible
  if (contexto.instalacion.ocupacion_actual >= contexto.instalacion.capacidad) {
    return false;
  }
  
  // Guarda 2: ML debe predecir compatibilidad > 70
  if (contexto.prediccionML.compatibilidad_score < 70) {
    return false;
  }
  
  // Guarda 3: Riesgo de lesiones debe ser < 20
  if (contexto.prediccionML.riesgo_lesiones >= 20) {
    return false;
  }
  
  // Guarda 4: Recomendación ML debe ser Aprobado o Condicionado
  if (contexto.prediccionML.recomendacion === 'Rechazado') {
    return false;
  }
  
  // Guarda 5: Equipamiento debe ser adecuado para el tipo de equino
  const equipamientoRequerido = obtenerEquipamientoRequerido(contexto.equino);
  const equipamientoDisponible = contexto.instalacion.equipamiento;
  
  if (!equipamientoRequerido.every(eq => equipamientoDisponible.includes(eq))) {
    return false;
  }
  
  // Guarda 6: Responsable debe tener rol autorizado
  const rolesAutorizados = ['Coordinador_Operaciones', 'Veterinario', 'Staff_Cuidados'];
  if (!rolesAutorizados.includes(contexto.responsable.rol)) {
    return false;
  }
  
  // Guarda 7: Firma PQC válida requerida
  if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml TENPO_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración TENPO ↔ SHUGO IAM v2.0

package "HAYATE - TENPO Engine" {
    rectangle "TENPO Service" as TENPO
    rectangle "Sede Aggregate" as Sede
    rectangle "IoT Platform\n(Sensores + GPS)" as IoT
    rectangle "Control Acceso Físico\n(Biometría + RFID)" as AccesoFisico
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
TENPO --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> TENPO : "2. Token válido + claims"

' Flujo de autorización
TENPO --> TORII : "3. Evalúa permiso\n(ej: 'instalacion:asignar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: staff → sede)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> TENPO : "6. Decisión de acceso"

' Flujo de control de acceso físico
TENPO --> AccesoFisico : "7. Solicita acceso\na zona restringida"
AccesoFisico --> KAGAMI : "8. Valida identidad\n(biometría/RFID)"
KAGAMI --> AccesoFisico : "9. Identidad confirmada"
AccesoFisico --> TORII : "10. Evalúa permiso físico\n(rol SHUGO → zona)"
TORII --> AccesoFisico : "11. Acceso permitido/denegado"
AccesoFisico --> TENPO : "12. Registro de acceso\n(firma PQC)"

' Flujo de firma PQC
TENPO --> Crypto : "13. Solicita firma\nhíbrida PQC"
Crypto --> Crypto : "14. Firma con\nEd25519 + ML-DSA"
Crypto --> TENPO : "15. Firma híbrida"

' Registro de eventos de auditoría
TENPO --> KIZUSHI : "16. Log de acción\n(staff + instalación\nequino + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en TENPO

| Rol SHUGO | Permisos en TENPO | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Gerente_Operaciones** | CRUD completo de sedes, instalaciones, traslados, emergencias | Tenant propio | OIDC + ReBAC |
| **Coordinador_Logistica** | Gestión de traslados, flota, proveedores, órdenes de compra | Tenant propio | OIDC + ABAC |
| **Staff_Mantenimiento** | Ejecución de mantenimientos, reportes de fallos | Instalaciones asignadas | OIDC + ABAC |
| **Veterinario** | Acceso a farmacia, solicitud de dispensado de medicamentos | Tenant propio | OIDC + Control Acceso Físico |
| **Rescatista** | Acceso a zonas de cuarentena, registro de ingresos | Tenant propio | OIDC + Control Acceso Físico |
| **Voluntario** | Acceso a zonas residenciales, registro de horas | Zonas autorizadas | OIDC + JIT + Control Acceso Físico |
| **Auditor_Externo** | Lectura completa de logs de acceso y mantenimiento | Tenant asignado | OIDC + WORM |
| **Seguridad_Fisica** | Gestión de controles de acceso, respuesta a emergencias | Tenant propio | OIDC + Biometría + RFID |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.instalaciones:leer`, `hayate.instalaciones:escribir`, `hayate.traslados:ejecutar`, `hayate.acceso:gestionar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `staff:tipo:id → sede:tipo:id` con relación `puede_operar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `zona.restricciones_acceso contains actor.rol_shugo`

**Control de Acceso Físico:**
- Integración: SHUGO IAM → TENPO → Sistema de control físico (biometría, RFID, cerraduras electrónicas)
- Mapeo: Roles SHUGO → Perfiles de acceso físico → Zonas permitidas
- Audit: Todo acceso físico se registra en KIZUSHI con firma PQC

**IoT Integration:**
- Protocolo: MQTT para sensores, HTTP/REST para GPS
- Autenticación: Certificados X.509 para dispositivos IoT
- Datos: Telemetría en tiempo real a TENPO, alertas automáticas

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de instalaciones, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **IoT Ingestion** | Time Series DB + Streaming | InfluxDB para métricas de sensores, Apache Kafka para streaming |
| **GPS Tracking** | Geospatial DB + Real-time | PostGIS para rutas, Redis para posiciones en tiempo real |
| **ML Predictivo** | Model serving escalable | TensorFlow Serving para mantenimiento predictivo y compatibilidad |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Control de Acceso** | Distributed access control | Sistema distribuido de biometría/RFID con sincronización |
| **Emergencias** | Real-time alerting | Sistema de alertas masivas con multi-canal (SMS, email, sirenas) |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura instalación)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (registro ubicación)** | < 200ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Latencia IoT data ingestion** | < 1s desde sensor a dashboard | Streaming metrics |
| **Latencia GPS tracking** | < 5s actualización en tiempo real | GPS metrics |
| **Latencia control de acceso físico** | < 500ms validación biométrica | Access control metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **ML mantenimiento predictivo** | < 2s por predicción | AI metrics |
| **Activación de emergencia** | < 10s desde detección a notificación masiva | Emergency metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Sedes activas** | 50 | 2,500 | Capacidad de gestión |
| **Instalaciones por sede** | 500 | 25,000 | Capacidad de monitoreo IoT |
| **Equinos por sede** | 1,000 | 50,000 | Capacidad operativa |
| **Sensores IoT por sede** | 2,000 | 100,000 | Ancho de banda de red |
| **Traslados activos/día** | 100 | 5,000 | Capacidad de flota |
| **Órdenes de compra/mes** | 500 | 25,000 | Capacidad de proveedores |
| **Mantenimientos programados/mes** | 200 | 10,000 | Capacidad de staff técnico |
| **Accesos físicos/hora** | 10,000 | 500,000 | Capacidad de sistemas de control |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |

---

## 8. ADRs del Motor

### 8.1. ADR-TEN-001: Digital Twin de Infraestructura para Monitoreo en Tiempo Real

- **Estado**: Aceptado
- **Contexto**: Las instalaciones requieren monitoreo continuo para prevenir fallos, optimizar uso y garantizar seguridad
- **Decisión**: Implementar Digital Twin de cada instalación con sensores IoT que monitorean temperatura, humedad, movimiento, puertas, y ML que predice fallos antes de que ocurran
- **Consecuencias**:
  - ✅ Monitoreo continuo sin intervención humana
  - ✅ Detección temprana de problemas
  - ✅ Optimización de uso de instalaciones
  - ⚠️ Requiere infraestructura IoT extensa
  - ⚠️ Costo de sensores y mantenimiento
  - ⚠️ Complejidad de integración de múltiples protocolos IoT

### 8.2. ADR-TEN-002: Trazabilidad de Lotes con Hash Encadenado (Blockchain-like)

- **Estado**: Aceptado
- **Contexto**: Los lotes de alimentos y medicamentos requieren trazabilidad completa para recalls y auditorías
- **Decisión**: Implementar trazabilidad de lotes con hash SHA-512 encadenado (cada lote referencia al anterior) para crear audit trail inmutable similar a blockchain
- **Consecuencias**:
  - ✅ Trazabilidad completa e inmutable de lotes
  - ✅ Recalls rápidos y precisos
  - ✅ Cumplimiento de normativas sanitarias
  - ⚠️ Complejidad de implementación de hash encadenado
  - ⚠️ Almacenamiento adicional para hashes
  - ⚠️ Requiere integración con proveedores para datos de origen

### 8.3. ADR-TEN-003: Control de Acceso Físico Integrado con SHUGO IAM

- **Estado**: Aceptado
- **Contexto**: Las zonas restringidas (farmacia, cuarentena, quirófano) requieren control de acceso físico granular
- **Decisión**: Integrar control de acceso físico (biometría, RFID, cerraduras electrónicas) con SHUGO IAM para mapear roles lógicos a permisos físicos
- **Consecuencias**:
  - ✅ Control de acceso granular y auditable
  - ✅ Sincronización automática entre roles lógicos y físicos
  - ✅ Cumplimiento de normativas de seguridad
  - ⚠️ Requiere infraestructura de control físico
  - ⚠️ Complejidad de integración con múltiples sistemas de biometría/RFID
  - ⚠️ Costo de hardware de control de acceso

### 8.4. ADR-TEN-004: Mantenimiento Predictivo con ML e IoT

- **Estado**: Aceptado
- **Contexto**: El mantenimiento reactivo es costoso y puede causar emergencias; se necesita anticipación
- **Decisión**: Implementar ML predictivo que analiza datos de sensores IoT para predecir fallos de instalaciones y vehículos antes de que ocurran
- **Consecuencias**:
  - ✅ Reducción de emergencias y costos de reparación
  - ✅ Optimización de schedule de mantenimiento
  - ✅ Extensión de vida útil de activos
  - ⚠️ Requiere dataset histórico de fallos para entrenamiento
  - ⚠️ Complejidad de modelos ML para diferentes tipos de activos
  - ⚠️ Falsos positivos pueden generar mantenimiento innecesario

### 8.5. ADR-TEN-005: Protocolos de Emergencia Automatizados con IoT

- **Estado**: Aceptado
- **Contexto**: Las emergencias (incendios, inundaciones, escapes) requieren respuesta inmediata y coordinada
- **Decisión**: Implementar protocolos de emergencia automatizados donde sensores IoT detectan situaciones críticas y activan respuestas automáticas (alertas masivas, evacuación guiada, bloqueo de zonas)
- **Consecuencias**:
  - ✅ Respuesta inmediata ante emergencias
  - ✅ Reducción de tiempo de evacuación
  - ✅ Coordinación automática de personal
  - ⚠️ Requiere sensores IoT confiables
  - ⚠️ Falsas alarmas pueden generar fatiga
  - ⚠️ Complejidad de integración con sistemas de seguridad externos

### 8.6. ADR-TEN-006: GPS Tracking para Traslados con Documentación PQC

- **Estado**: Aceptado
- **Contexto**: Los traslados de equinos requieren trazabilidad completa de ruta, tiempos y documentación sanitaria
- **Decisión**: Implementar GPS tracking en tiempo real para todos los vehículos de traslado, con documentación sanitaria firmada con PQC y notificaciones automáticas de incidencias
- **Consecuencias**:
  - ✅ Trazabilidad completa de traslados
  - ✅ Documentación legal inmutable
  - ✅ Respuesta rápida a incidencias en ruta
  - ⚠️ Requiere dispositivos GPS en todos los vehículos
  - ⚠️ Costo de conectividad móvil en rutas remotas
  - ⚠️ Privacidad de rutas (mitigado con cifrado)

### 8.7. ADR-TEN-007: ML de Compatibilidad de Convivencia para Paddocks Compartidos

- **Estado**: Aceptado
- **Contexto**: La convivencia de equinos en paddocks compartidos puede generar lesiones por incompatibilidad de comportamiento
- **Decisión**: Implementar ML que analiza comportamiento de equinos (dominancia, agresividad, socialización) y predice compatibilidad antes de asignar paddocks compartidos
- **Consecuencias**:
  - ✅ Reducción de lesiones por incompatibilidad
  - ✅ Mejor bienestar para equinos en grupo
  - ✅ Optimización de uso de paddocks
  - ⚠️ Requiere dataset de comportamiento equino
  - ⚠️ Complejidad de análisis de comportamiento
  - ⚠️ Dinámica social puede cambiar con el tiempo

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 09 README** | `09_EPIC_Instalaciones_Logistica_e_Inventario/00_README.md` | Índice del EPIC |
| **Domain Model** | `09_EPIC_Instalaciones_Logistica_e_Inventario/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Facility Model** | `09_EPIC_Instalaciones_Logistica_e_Inventario/02_TEN_Facility_Model.md` | Modelo jerárquico de instalaciones |
| **Business Rules** | `09_EPIC_Instalaciones_Logistica_e_Inventario/03_Business_Rules_Catalog.md` | Reglas BR-TEN-XXX |
| **Inventory and Stock Standards** | `09_EPIC_Instalaciones_Logistica_e_Inventario/04_Inventory_and_Stock_Standards.md` | Estándares de inventario y trazabilidad |
| **Data Dictionary** | `09_EPIC_Instalaciones_Logistica_e_Inventario/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `09_EPIC_Instalaciones_Logistica_e_Inventario/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Maintenance and Safety Strategy** | `09_EPIC_Instalaciones_Logistica_e_Inventario/11_Maintenance_and_Safety_Strategy.md` | Estrategia de mantenimiento y seguridad |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor TENPO

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **TEN-01** | Registrar y Configurar Santuario/Refugio con Multi-sede | 🔴 Sí | Digital Twin de infraestructura |
| **TEN-02** | Gestionar Inventario de Infraestructura (Boxes, Paddocks, Equipos) | 🔴 Sí | IoT sensors, mantenimiento predictivo |
| **TEN-03** | Gestionar Mapa y Capacidad de Instalaciones con Visualización | 🔴 Sí | Real-time monitoring, ML predictivo |
| **TEN-04** | Asignar y Reubicar Equinos en Instalaciones | 🔴 Sí | GPS, RFID, ML de compatibilidad |
| **TEN-05** | Gestionar Cuarentena Física y Aislamiento Sanitario | 🔴 Sí | Control de acceso físico, IoT |
| **TEN-06** | Gestionar Compatibilidad de Convivencia en Paddocks Compartidos | 🔴 Sí | ML de comportamiento, IoT |
| **TEN-07** | Gestionar Stock de Alimentos con Trazabilidad de Lotes | 🔴 Sí | Blockchain-like audit trail, IoT |
| **TEN-08** | Gestionar Inventario de Insumos Generales y Materiales | 🟡 Fase 2 | RFID, automated reordering |
| **TEN-09** | Gestionar Farmacia (Inventario Físico - Integración con VITA) | 🔴 Sí | Integración VITA, control de sustancias |
| **TEN-10** | Gestionar Flota de Vehículos y Transporte Especializado | 🔴 Sí | GPS, telemetría, mantenimiento |
| **TEN-11** | Gestionar Traslados con Trazabilidad GPS y Logística | 🔴 Sí | GPS tracking, PQC, APIs SENASA |
| **TEN-12** | Gestionar Proveedores y Órdenes de Compra | 🟡 Fase 2 | ERP integration |
| **TEN-13** | Gestionar Mantenimiento Preventivo y Correctivo de Instalaciones | 🔴 Sí | ML predictivo, IoT |
| **TEN-14** | Gestionar Control de Acceso Físico a Zonas Restringidas | 🔴 Sí | SHUGO IAM, biometría, RFID |
| **TEN-15** | Gestionar Protocolos de Emergencia y Evacuación de Instalaciones | 🔴 Sí | Automated alerts, IoT |

### 9.3. Motores Relacionados

| Motor | Relación con TENPO | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Consulta ubicación actual del equino | API REST (GET /equinos/{id}/ubicacion) | GPS, RFID |
| **VITA** | Solicita dispensado de medicamentos, consulta stock de farmacia | API REST (POST /farmacia/dispensar) | Control de sustancias |
| **RESCUE** | Solicita cuarentena física para equino rescatado | Event (CuarentenaSolicitada) | Control de acceso físico |
| **KAIFUKU** | Solicita instalaciones específicas para rehabilitación | API REST (POST /instalaciones/reservar) | IoT |
| **SHŪTEN** | Solicita traslado de equino para transición | Event (TrasladoSolicitado) | GPS tracking, PQC |
| **MATCH** | Consulta disponibilidad de instalaciones para visitas pre-adopción | API REST (GET /instalaciones/disponibilidad) | IoT |
| **MEMORIA** | Solicita disposición final de cadáver con certificado ambiental | API REST (POST /disposiciones) | Certificados PQC |
| **HITO** | Gestiona identidad de voluntarios y staff en sitio | SHUGO IAM (OIDC) | Control de acceso físico |
| **OMOTE** | Consolida compras en contabilidad general | API REST (POST /ordenes-compra) | ERP integration |
| **KIZUSHI** | Sella todos los eventos de TENPO | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **AI Platform** | Predice mantenimiento, capacidad futura, compatibilidad | gRPC / Event-driven | ML Predictivo, Digital Twin |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor TENPO |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Digital Twin de infraestructura para monitoreo en tiempo real, IoT para sensores y GPS tracking, trazabilidad de lotes con hash encadenado (blockchain-like), control de acceso físico integrado con SHUGO IAM (biometría, RFID), mantenimiento predictivo con ML e IoT, protocolos de emergencia automatizados, ML de compatibilidad de convivencia para paddocks compartidos, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA) para documentación de traslados y certificados ambientales. Actualización de API a v2, nuevos eventos de dominio (12 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`09_EPIC_Instalaciones_Logistica_e_Inventario/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`09_EPIC_Instalaciones_Logistica_e_Inventario/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo jerárquico de instalaciones (`09_EPIC_Instalaciones_Logistica_e_Inventario/02_TEN_Facility_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de inventario y trazabilidad (`09_EPIC_Instalaciones_Logistica_e_Inventario/04_Inventory_and_Stock_Standards.md`)
- **Anexo H:** Estrategia de mantenimiento y seguridad (`09_EPIC_Instalaciones_Logistica_e_Inventario/11_Maintenance_and_Safety_Strategy.md`)

---

<div align="center">
<i>店舗 — "Local/Establecimiento" — El motor físico y operativo de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>