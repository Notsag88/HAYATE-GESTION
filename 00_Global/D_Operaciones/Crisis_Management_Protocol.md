# Crisis Management Protocol — Protocolo de Gestión de Crisis e Incidentes Críticos

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** D_Operaciones  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Operaciones Críticas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CTOs, CISOs, SREs, auditores de continuidad de negocio y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Clasificación de Incidentes](#2-clasificación-de-incidentes)
- [3. Equipo de Respuesta a Crisis (CIRT)](#3-equipo-de-respuesta-a-crisis-cirt)
- [4. Procedimiento de Gestión de Incidentes](#4-procedimiento-de-gestión-de-incidentes)
- [5. War Room y Comunicación Durante Crisis](#5-war-room-y-comunicación-durante-crisis)
- [6. Escalación y Notificaciones](#6-escalación-y-notificaciones)
- [7. Contención y Erradicación](#7-contención-y-erradicación)
- [8. Recuperación y Restauración](#8-recuperación-y-restauración)
- [9. Post-Mortem y Mejora Continua](#9-post-mortem-y-mejora-continua)
- [10. Plantillas y Checklists](#10-plantillas-y-checklists)
- [11. ADRs de Gestión de Crisis](#11-adrs-de-gestión-de-crisis)
- [12. Referencias Cruzadas](#12-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Crisis Management Protocol** define el procedimiento formal para gestionar incidentes críticos que amenazan la operación, seguridad o reputación de HAYATE. Es el documento que guía al equipo desde la detección inicial hasta la resolución completa y el aprendizaje post-incidente, asegurando una respuesta coordinada, rápida y efectiva ante cualquier crisis.

### 1.2. Alcance

Este protocolo aplica a:

- ✅ **Incidentes de seguridad**: Brechas de datos, ataques cibernéticos, compromisos de credenciales
- ✅ **Incidentes de disponibilidad**: Caídas de servicio, fallos de infraestructura, desastres naturales
- ✅ **Incidentes de integridad**: Corrupción de datos, falsificación de documentos, manipulación de registros
- ✅ **Incidentes operacionales**: Errores en producción, despliegues fallidos, configuraciones incorrectas
- ✅ **Incidentes de compliance**: Violaciones de GDPR, AI Act, PCI-DSS, regulaciones sanitarias
- ✅ **Incidentes reputacionales**: Crisis en redes sociales, cobertura negativa en medios, denuncias públicas

### 1.3. Principios del Protocolo

1. **Vidas primero**: La seguridad de equinos y personas tiene prioridad absoluta sobre cualquier otra consideración.
2. **Transparencia radical**: Comunicación honesta y oportuna con todos los stakeholders afectados.
3. **Respuesta coordinada**: Un solo Incident Commander lidera; no hay decisiones fragmentadas.
4. **Documentación completa**: Todo se registra en tiempo real para post-mortem y auditoría.
5. **Mejora continua**: Cada incidente genera aprendizajes que mejoran el sistema.
6. **Blameless culture**: El foco está en el sistema, no en culpar individuos.
7. **Preparación constante**: DR drills y simulacros regulares mantienen al equipo preparado.

---

## 2. Clasificación de Incidentes

### 2.1. Niveles de Severidad

```plantuml
@startuml Incident_Severity_Levels
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Niveles de Severidad de Incidentes — HAYATE (疾風)

rectangle "🔴 P0 - CRÍTICO\n(RTO: < 1 hora)" as P0 {
    rectangle "Caída total de servicio" as P0_1
    rectangle "Brecha de datos sensibles" as P0_2
    rectangle "Compromiso de claves PQC" as P0_3
    rectangle "Ataque ransomware activo" as P0_4
    rectangle "Exposición de denunciantes" as P0_5
}

rectangle "🟠 P1 - ALTO\n(RTO: < 4 horas)" as P1 {
    rectangle "Degradación severa (> 50% usuarios)" as P1_1
    rectangle "Pérdida de datos no críticos" as P1_2
    rectangle "Fallo de integraciones clave" as P1_3
    rectangle "Vulnerabilidad crítica explotada" as P1_4
    rectangle "Incumplimiento regulatorio" as P1_5
}

rectangle "🟡 P2 - MEDIO\n(RTO: < 24 horas)" as P2 {
    rectangle "Degradación moderada (10-50% usuarios)" as P2_1
    rectangle "Fallo de feature no crítica" as P2_2
    rectangle "Vulnerabilidad alta no explotada" as P2_3
    rectangle "Error en reportes regulatorios" as P2_4
}

rectangle "🟢 P3 - BAJO\n(RTO: < 72 horas)" as P3 {
    rectangle "Degradación menor (< 10% usuarios)" as P3_1
    rectangle "Bug funcional sin impacto crítico" as P3_2
    rectangle "Vulnerabilidad media" as P3_3
    rectangle "Solicitud de mejora urgente" as P3_4
}

rectangle "⚪ P4 - INFO\n(RTO: 1 semana)" as P4 {
    rectangle "Cosméticos, typos" as P4_1
    rectangle "Mejoras de performance menores" as P4_2
    rectangle "Vulnerabilidades bajas" as P4_3
    rectangle "Documentación desactualizada" as P4_4
}

@enduml
```

### 2.2. Matriz de Clasificación

| Criterio | P0 - Crítico | P1 - Alto | P2 - Medio | P3 - Bajo | P4 - Info |
|----------|--------------|-----------|------------|-----------|-----------|
| **Usuarios afectados** | > 50% | 20-50% | 5-20% | < 5% | 0 (interno) |
| **Impacto financiero** | > USD 100K/hora | USD 10-100K/hora | USD 1-10K/hora | < USD 1K/hora | Sin impacto |
| **Datos comprometidos** | PII sensible, claves PQC | PII estándar | Datos operacionales | Datos públicos | Ninguno |
| **Disponibilidad** | 0% (caída total) | < 50% | 50-90% | > 90% | 100% |
| **Integridad** | Datos críticos corruptos | Datos importantes afectados | Datos menores afectados | Sin impacto | Sin impacto |
| **Confidencialidad** | Brecha masiva confirmada | Brecha potencial | Acceso no autorizado menor | Sin brecha | Sin riesgo |
| **Regulatorio** | Violación GDPR/AI Act | Incumplimiento menor | Riesgo de incumplimiento | Sin impacto | Sin impacto |
| **Reputacional** | Crisis en medios nacionales | Cobertura negativa local | Quejas en redes sociales | Sin impacto | Sin impacto |
| **Bienestar animal** | Vidas en riesgo inmediato | Sufrimiento animal | Riesgo potencial | Sin impacto | Sin impacto |
| **Tiempo de respuesta** | < 15 minutos | < 30 minutos | < 2 horas | < 8 horas | < 24 horas |

### 2.3. Ejemplos de Clasificación

| Escenario | Severidad | Justificación |
|-----------|-----------|---------------|
| **Caída de RESCUE durante operativo de rescate** | P0 | Vidas animales en riesgo, RTO < 1h |
| **Brecha de datos de denunciantes de maltrato** | P0 | Exposición de identidad protegida por ZKP, riesgo legal y ético |
| **Compromiso de claves PQC de KIZUSHI** | P0 | Validez legal de 20+ años comprometida |
| **Ransomware cifrando base de datos de VITA** | P0 | Historias clínicas inaccesibles, riesgo para salud animal |
| **Caída de OMOTE (portal público)** | P1 | Impacto en donaciones y adopciones, pero no crítico |
| **Fallo en integración con SENASA** | P1 | Incumplimiento regulatorio, pero operaciones continúan |
| **Degradación de performance en MATCH** | P2 | Adopciones más lentas, pero no bloqueadas |
| **Bug en cálculo de tiempos de retiro (VAL)** | P2 | Riesgo de antidoping, pero detectable |
| **Error cosmético en perfil de equino** | P3 | Sin impacto funcional |
| **Typo en documentación interna** | P4 | Sin impacto en usuarios |

---

## 3. Equipo de Respuesta a Crisis (CIRT)

### 3.1. Estructura del Equipo

```plantuml
@startuml CIRT_Structure
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estructura del Equipo de Respuesta a Crisis (CIRT) — HAYATE (疾風)

rectangle "🎯 Incident Commander\n(CTO o VP Engineering)" as IC {
    rectangle "Liderazgo de respuesta" as IC1
    rectangle "Decisiones críticas" as IC2
    rectangle "Comunicación ejecutiva" as IC3
}

rectangle "🔧 Technical Lead\n(SRE Manager)" as TL {
    rectangle "Diagnóstico técnico" as TL1
    rectangle "Ejecución de mitigaciones" as TL2
    rectangle "Coordinación de ingeniería" as TL3
}

rectangle "🛡️ Security Lead\n(CISO)" as SL {
    rectangle "Análisis de amenaza" as SL1
    rectangle "Contención de ataque" as SL2
    rectangle "Forensics digital" as SL3
}

rectangle "📢 Communications Lead\n(PR Manager)" as CL {
    rectangle "Comunicación externa" as CL1
    rectangle "Gestión de medios" as CL2
    rectangle "Status page updates" as CL3
}

rectangle "⚖️ Legal Counsel\n(General Counsel)" as LC {
    rectangle "Implicaciones legales" as LC1
    rectangle "Notificaciones regulatorias" as LC2
    rectangle "Gestión de litigios" as LC3
}

rectangle "👥 Customer Success Lead\n(CS Manager)" as CS {
    rectangle "Comunicación con clientes" as CS1
    rectangle "Workarounds y soporte" as CS2
    rectangle "Gestión de expectativas" as CS3
}

rectangle "🔍 Motor Owners\n(Leads de cada motor)" as MO {
    rectangle "Recuperación de motores específicos" as MO1
    rectangle "Validación de datos" as MO2
    rectangle "Testing post-recuperación" as MO3
}

IC --> TL : "Coordina"
IC --> SL : "Coordina"
IC --> CL : "Coordina"
IC --> LC : "Coordina"
IC --> CS : "Coordina"
TL --> MO : "Dirige"
SL --> MO : "Asesora"

note right of IC
  **Autoridad absoluta**
  durante la crisis.
  Decisiones finales
  sin necesidad de
  consenso.
end note

note right of TL
  **Manos en el teclado**
  ejecutando runbooks,
  diagnosticando,
  mitigando.
end note

note right of SL
  **Contención de ataque**
  si es incidente de
  seguridad. Forensics
  para post-mortem.
end note

@enduml
```

### 3.2. Roles y Responsabilidades

| Rol | Responsabilidades Clave | Autoridad | Disponibilidad | Contacto |
|-----|------------------------|-----------|----------------|----------|
| **Incident Commander (IC)** | Liderazgo de respuesta, decisiones críticas, comunicación ejecutiva, escalación a Board | **Absoluta** durante crisis | 24/7/365 | CTO: +54-11-XXXX-XXXX |
| **Technical Lead (TL)** | Diagnóstico técnico, ejecución de mitigaciones, coordinación de ingenieros, validación de fix | Técnica sobre infraestructura | 24/7/365 | SRE Manager: +54-11-XXXX-XXXX |
| **Security Lead (SL)** | Análisis de amenaza, contención de ataque, forensics digital, coordinación con autoridades | Seguridad sobre sistemas | 24/7/365 | CISO: +54-11-XXXX-XXXX |
| **Communications Lead (CL)** | Comunicación externa, gestión de medios, status page, redes sociales | Comunicaciones externas | Business hours + on-call | PR Manager: +54-11-XXXX-XXXX |
| **Legal Counsel (LC)** | Implicaciones legales, notificaciones regulatorias (GDPR 72h), gestión de litigios | Legal y compliance | Business hours + on-call | General Counsel: +54-11-XXXX-XXXX |
| **Customer Success Lead (CS)** | Comunicación con clientes, workarounds, soporte, gestión de expectativas | Relación con clientes | Business hours + on-call | CS Manager: +54-11-XXXX-XXXX |
| **Motor Owners** | Recuperación de motores específicos, validación de datos, testing post-recuperación | Técnica sobre su motor | Business hours + on-call | Por motor |

### 3.3. Activación del CIRT

**Trigger de activación:**
- Alerta automática de sistema (Prometheus, PagerDuty)
- Reporte de usuario o cliente
- Detección de equipo de seguridad
- Notificación de tercero (SENASA, FEI, autoridades)
- Cobertura en medios de comunicación

**Proceso de activación:**

```plantuml
@startuml CIRT_Activation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Activación del CIRT — HAYATE (疾風)

start

:Detección de incidente\n(alerta, reporte, monitoreo);

:Clasificación inicial\n(P0, P1, P2, P3, P4);

if (¿Severidad P0 o P1?) then (Sí)
    :Activar CIRT completo;
    :Notificar a Incident Commander;
    :Convocar war room\n(Slack #war-room + Zoom);
    :Iniciar timeline de incidente;
else (No - P2, P3, P4)
    :Asignar a equipo\nresponsable según motor;
    :Seguir procedimiento\nestándar de incidentes;
    :Escalar si no se resuelve\nen SLA;
endif

:Incident Commander\nasume liderazgo;

:Technical Lead inicia\ndiagnóstico;

:Security Lead evalúa\nsi es ataque;

:Communications Lead\nprepara status page;

:Legal Counsel evalúa\nimplicaciones regulatorias;

stop

@enduml
```

---

## 4. Procedimiento de Gestión de Incidentes

### 4.1. Fases del Incidente

```plantuml
@startuml Incident_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Ciclo de Vida de un Incidente — HAYATE (疾風)

[*] --> Detección : "Alerta o reporte"

Detección --> Clasificación : "Evaluar severidad\n(P0-P4)"

Clasificación --> Activación : "Activar CIRT\n(si P0/P1)"

Activación --> Contención : "Aislar el problema\n(evitar propagación)"

Contención --> Erradicación : "Eliminar causa raíz\n(fix, patch, rollback)"

Erradicación --> Recuperación : "Restaurar servicio\n(failover, restore)"

Recuperación --> Validación : "Verificar servicio\noperativo (health checks)"

Validación --> Cierre : "Confirmar resolución\ncon stakeholders"

Cierre --> PostMortem : "Análisis de causa raíz\n(48-72 horas)"

PostMortem --> Mejora : "Action items\ny seguimiento"

Mejora --> [*] : "Sistema mejorado\n(lecciones aprendidas)"

note right of Contención
  **Objetivo**: Evitar que\nel problema crezca
  **Tiempo**: < 30 min (P0)
end note

note right of Erradicación
  **Objetivo**: Eliminar\nla causa raíz
  **Tiempo**: < 2 horas (P0)
end note

note right of Recuperación
  **Objetivo**: Servicio\noperativo nuevamente
  **Tiempo**: < 1 hora (P0)
end note

note right of PostMortem
  **Objetivo**: Aprender\ny mejorar
  **Tiempo**: 48-72 horas
end note

@enduml
```

### 4.2. Procedimiento Paso a Paso

#### Fase 1: Detección y Clasificación (0-15 minutos)

**Responsable**: Cualquier miembro del equipo que detecte el incidente

**Acciones:**
1. Identificar el problema (alerta, reporte, monitoreo)
2. Clasificar severidad inicial (P0-P4) usando matriz de clasificación
3. Crear ticket en Jira/ServiceNow con etiqueta `incident`
4. Notificar a canal Slack `#incidents` con formato:
   ```
   🚨 INCIDENTE [P0/P1/P2/P3] - [Título breve]
   **Impacto**: [Descripción del impacto]
   **Servicios afectados**: [Lista de motores/servicios]
   **Detectado por**: [Nombre]
   **Hora**: [HH:MM UTC]
   ```
5. Si es P0/P1, activar CIRT completo (ver sección 3.3)

#### Fase 2: Activación y Diagnóstico (15-30 minutos)

**Responsable**: Incident Commander + Technical Lead

**Acciones:**
1. Incident Commander asume liderazgo y convoca war room
2. Technical Lead inicia diagnóstico técnico:
   - Revisar dashboards de monitoreo (Grafana, Datadog)
   - Analizar logs recientes (ELK, CloudWatch)
   - Verificar métricas clave (latencia, error rate, throughput)
   - Identificar componente(s) afectado(s)
3. Security Lead evalúa si es incidente de seguridad:
   - Revisar alertas de seguridad (WAF, IDS/IPS)
   - Analizar logs de acceso (SHUGO IAM, API Gateway)
   - Verificar si hay indicadores de compromiso (IoC)
4. Communications Lead actualiza status page con estado inicial
5. Legal Counsel evalúa implicaciones regulatorias (GDPR, AI Act, etc.)

#### Fase 3: Contención (30-60 minutos)

**Responsable**: Technical Lead + Security Lead

**Acciones:**
1. **Aislar el problema** para evitar propagación:
   - Circuit breakers en servicios afectados
   - Block de tráfico malicioso (WAF rules)
   - Desconexión de componentes comprometidos
   - Rate limiting en APIs afectadas
2. **Preservar evidencia** si es incidente de seguridad:
   - Snapshots de sistemas afectados
   - Logs de seguridad (no rotar)
   - Memory dumps si es necesario
   - Network captures
3. **Comunicar contención** a stakeholders:
   - Actualizar status page
   - Notificar a clientes afectados
   - Informar a equipo interno

#### Fase 4: Erradicación (1-4 horas)

**Responsable**: Technical Lead + Motor Owners

**Acciones:**
1. **Identificar causa raíz**:
   - Análisis de logs y métricas
   - Revisión de cambios recientes (deploys, configs)
   - Correlación de eventos
2. **Implementar fix**:
   - Patch de seguridad si es vulnerabilidad
   - Rollback de deploy si es error de código
   - Corrección de configuración si es misconfiguration
   - Restore de backup si es corrupción de datos
3. **Validar fix** en entorno de staging:
   - Tests automatizados
   - Smoke tests manuales
   - Performance tests
4. **Desplegar fix** en producción:
   - Canary deployment (10% → 25% → 50% → 100%)
   - Monitoreo intensivo durante despliegue
   - Rollback plan listo si algo falla

#### Fase 5: Recuperación (4-8 horas)

**Responsable**: Technical Lead + SRE Team

**Acciones:**
1. **Restaurar servicio completo**:
   - Failover si es necesario (ver Disaster Recovery Plan)
   - Restore de datos desde backups
   - Reconciliación de datos si hay inconsistencias
2. **Validar recuperación**:
   - Health checks pasando en todos los servicios
   - Métricas dentro de rangos normales
   - Tests E2E pasando
   - Validación de datos críticos
3. **Monitoreo post-recuperación**:
   - Observación intensiva por 2-4 horas
   - Alertas configuradas para detectar regresiones
   - Standby del equipo de respuesta

#### Fase 6: Cierre y Comunicación (8-24 horas)

**Responsable**: Incident Commander + Communications Lead

**Acciones:**
1. **Confirmar resolución** con stakeholders:
   - Validación de Motor Owners
   - Confirmación de clientes afectados
   - Aprobación de Legal si hay implicaciones regulatorias
2. **Comunicación final**:
   - Status page actualizada a "Operational"
   - Email a clientes afectados con resumen
   - Post en redes sociales si fue incidente público
   - Notificación a reguladores si aplica (GDPR 72h)
3. **Cerrar ticket** de incidente con:
   - Resumen ejecutivo
   - Timeline completo
   - Causa raíz identificada
   - Action items para post-mortem

---

## 5. War Room y Comunicación Durante Crisis

### 5.1. Configuración del War Room

**Canal de comunicación principal:**
- **Slack**: `#war-room-[YYYY-MM-DD]-[incidente]` (ej: `#war-room-2026-12-10-rds-failure`)
- **Video**: Zoom meeting con grabación habilitada
- **Documentación**: Notion page o Google Doc compartido en tiempo real
- **Telefonía**: Conference call de respaldo si falla internet

**Participantes obligatorios:**
- Incident Commander
- Technical Lead
- Security Lead (si es incidente de seguridad)
- Motor Owners afectados
- SRE on-call

**Participantes según necesidad:**
- Communications Lead
- Legal Counsel
- Customer Success Lead
- Executive sponsor (CEO, Board)

### 5.2. Agenda del War Room

**Reunión inicial (15 minutos):**
1. Incident Commander presenta situación actual
2. Technical Lead comparte diagnóstico inicial
3. Security Lead comparte evaluación de seguridad (si aplica)
4. Se asignan roles y responsabilidades
5. Se establece cadencia de updates (cada 30 min para P0)

**Updates periódicos (cada 30 minutos para P0):**
1. Estado actual del incidente
2. Acciones tomadas desde último update
3. Próximos pasos planificados
4. Bloqueadores o necesidades
5. ETA estimado de resolución

**Reunión de cierre (30 minutos):**
1. Confirmación de resolución
2. Resumen de acciones tomadas
3. Próximos pasos (post-mortem, action items)
4. Agradecimientos al equipo
5. Cierre formal del war room

### 5.3. Comunicación Externa

**Status Page (`status.hayate.io`):**

| Estado | Descripción | Cuándo Usar |
|--------|-------------|-------------|
| 🟢 **Operational** | Todo funcionando normalmente | Estado normal |
| 🟡 **Degraded Performance** | Lentitud o errores intermitentes | Impacto < 20% usuarios |
| 🟠 **Partial Outage** | Algunos componentes caídos | Impacto 20-50% usuarios |
| 🔴 **Major Outage** | Servicio principal caído | Impacto > 50% usuarios |
| ⚫ **Maintenance** | Mantenimiento programado | Con 48h de anticipación |

**Templates de comunicación:**

**Template 1: Detección inicial**
```
🔴 INCIDENTE DETECTADO - [Servicio]
**Hora**: [HH:MM UTC]
**Impacto**: [Descripción breve]
**Acción**: Investigando
**Próximo update**: [HH:MM UTC]
```

**Template 2: Actualización de progreso**
```
🟠 ACTUALIZACIÓN - [Servicio]
**Hora**: [HH:MM UTC]
**Diagnóstico**: [Causa identificada]
**Acción tomada**: [Mitigación aplicada]
**ETA resolución**: [HH:MM UTC]
**Próximo update**: [HH:MM UTC]
```

**Template 3: Resolución**
```
🟢 RESUELTO - [Servicio]
**Hora**: [HH:MM UTC]
**Duración total**: [X horas Y minutos]
**Causa raíz**: [Descripción técnica]
**Acción correctiva**: [Fix implementado]
**Prevención**: [Medidas para evitar recurrencia]
**Post-mortem**: [Fecha programada]
```

### 5.4. Comunicación con Stakeholders

| Stakeholder | Canal | Frecuencia | Responsable |
|-------------|-------|------------|-------------|
| **Equipo interno** | Slack #war-room | Cada 30 min (P0) | Incident Commander |
| **Clientes enterprise** | Email + llamada | Cada 1 hora (P0) | Customer Success |
| **Clientes SMB** | Email + status page | Cada 2 horas (P0) | Communications |
| **Adoptantes/Donantes** | Email + redes sociales | Cada 4 horas (P0) | Communications |
| **Reguladores (SENASA)** | Email certificado + teléfono | Según requerimiento legal | Legal Counsel |
| **Medios de comunicación** | Press release + vocero | Según severidad | PR Manager |
| **Board of Directors** | Email ejecutivo + llamada | Inmediato (P0) | CEO + Incident Commander |

---

## 6. Escalación y Notificaciones

### 6.1. Matriz de Escalación

| Tiempo sin resolución | P0 - Crítico | P1 - Alto | P2 - Medio | P3 - Bajo |
|----------------------|--------------|-----------|------------|-----------|
| **15 minutos** | CIRT completo activado | Technical Lead asignado | Motor Owner notificado | Ticket creado |
| **30 minutos** | CEO notificado | CIRT parcial activado | Escalación a manager | Sin cambio |
| **1 hora** | Board notificado | CEO notificado | Escalación a director | Sin cambio |
| **2 horas** | Regulatorios notificados | Board notificado | Plan de mitigación | Escalación a manager |
| **4 horas** | Medios preparados | Regulatorios evaluados | Escalación a director | Sin cambio |
| **8 horas** | War room ejecutivo | War room técnico | Revisión diaria | Sin cambio |
| **24 horas** | Revisión de estrategia | Revisión de recursos | Escalación a VP | Escalación a manager |

### 6.2. Notificaciones Automáticas

**Herramientas:**
- **PagerDuty**: On-call rotation + escalación automática
- **Slack**: Canales `#incidents`, `#war-room`, `#status-updates`
- **Email**: Listas de distribución por severidad
- **SMS**: Para P0 críticos (Incident Commander, CTO, CEO)
- **Status Page**: `status.hayate.io` (pública)

**Reglas de escalación en PagerDuty:**

```yaml
# PagerDuty Escalation Policy - P0 Incidents
escalation_policy:
  name: "P0 Critical Incident"
  levels:
    - delay_minutes: 0
      targets:
        - type: schedule
          name: "SRE On-Call Primary"
    - delay_minutes: 15
      targets:
        - type: schedule
          name: "SRE On-Call Secondary"
    - delay_minutes: 30
      targets:
        - type: user
          name: "SRE Manager"
    - delay_minutes: 45
      targets:
        - type: user
          name: "CTO"
    - delay_minutes: 60
      targets:
        - type: user
          name: "CEO"
```

### 6.3. Notificaciones Regulatorias

| Regulación | Plazo | Autoridad | Tipo de Incidente | Responsable |
|------------|-------|-----------|-------------------|-------------|
| **GDPR** | 72 horas | Autoridad de protección de datos | Brecha de datos personales | DPO + Legal |
| **AI Act** | Según severidad | Autoridad nacional de IA | Incidentes de IA de alto riesgo | CTO + Legal |
| **Ley 25.326 (Argentina)** | 72 horas | AAIP | Brecha de datos personales | DPO + Legal |
| **LGPD (Brasil)** | Plazo razonable | ANPD | Brecha de datos personales | DPO + Legal |
| **PCI-DSS** | Inmediato | Adquirente/Payment brand | Brecha de datos de tarjetas | CISO + Legal |
| **SENASA** | Inmediato | SENASA | Brecha de datos sanitarios | Compliance + Legal |

---

## 7. Contención y Erradicación

### 7.1. Estrategias de Contención

**Por tipo de incidente:**

| Tipo de Incidente | Estrategia de Contención | Herramientas | Tiempo Objetivo |
|-------------------|-------------------------|--------------|-----------------|
| **DDoS Attack** | Rate limiting + WAF rules + CDN | AWS WAF, CloudFront | < 15 min |
| **Ransomware** | Aislar sistemas + bloquear C2 | Firewall, EDR | < 30 min |
| **Data Breach** | Revocar accesos + rotar credenciales | IAM, Vault | < 30 min |
| **Database Corruption** | Switch to replica + block writes | RDS, PostgreSQL | < 15 min |
| **Application Bug** | Rollback deploy + feature flags | ArgoCD, LaunchDarkly | < 30 min |
| **Infrastructure Failure** | Failover to secondary region | Route 53, ArgoCD | < 1 hora |
| **Insider Threat** | Suspender cuenta + audit logs | SHUGO IAM, KIZUSHI | < 15 min |
| **Supply Chain Attack** | Block compromised dependency + scan | Snyk, Dependabot | < 30 min |

### 7.2. Procedimientos de Contención

**Ejemplo: Contención de Data Breach**

```plantuml
@startuml Data_Breach_Containment
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contención de Data Breach — HAYATE (疾風)

start

:Detección de acceso\nno autorizado a datos;

:Security Lead confirma\nbreach en < 15 min;

if (¿Datos sensibles\ncomprometidos?) then (Sí)
    :Revocar credenciales\ncomprometidas;
    :Suspender cuentas\nafectadas;
    :Activar MFA forzado\npara todos los usuarios;
    :Bloquear IPs\nsospechosas (WAF);
else (No)
    :Monitorear acceso\nsospechoso;
    :Reforzar autenticación;
endif

:Preservar evidencia\nforense (logs, snapshots);

:Notificar a Legal Counsel\npara evaluación regulatoria;

:Security Lead inicia\ninvestigación forense;

:Incident Commander\ndecide si notificar afectados;

stop

@enduml
```

### 7.3. Erradicación de Causa Raíz

**Proceso de erradicación:**

1. **Identificar causa raíz**:
   - Análisis de logs y métricas
   - Revisión de cambios recientes (deploys, configs)
   - Correlación de eventos
   - Entrevistas con equipo técnico

2. **Implementar fix**:
   - Patch de seguridad (si es vulnerabilidad)
   - Rollback de deploy (si es error de código)
   - Corrección de configuración (si es misconfiguration)
   - Restore de backup (si es corrupción de datos)
   - Rotación de credenciales (si es compromiso)

3. **Validar fix**:
   - Tests automatizados en staging
   - Smoke tests manuales
   - Performance tests
   - Security scan (si es vulnerabilidad)

4. **Desplegar fix**:
   - Canary deployment (10% → 25% → 50% → 100%)
   - Monitoreo intensivo durante despliegue
   - Rollback plan listo si algo falla

5. **Verificar erradicación**:
   - Monitoreo por 2-4 horas post-fix
   - Validación de métricas clave
   - Confirmación de Motor Owners
   - Cierre formal de incidente

---

## 8. Recuperación y Restauración

### 8.1. Estrategias de Recuperación

**Por tipo de componente:**

| Componente | Estrategia de Recuperación | RTO Objetivo | RPO Objetivo |
|------------|---------------------------|--------------|--------------|
| **EKS Cluster** | Failover a cluster secundario (ArgoCD sync) | < 30 min | 0 (stateless) |
| **RDS PostgreSQL** | Promover Read Replica a Primary | < 15 min | < 1 min |
| **ElastiCache Redis** | Promover replica a Primary | < 10 min | < 5 min |
| **S3 (WORM)** | Cross-Region Replication ya activa | < 1 hora | 0 (versioning) |
| **KIZUSHI (Event Store)** | Triple replicación + restore de WORM | < 1 hora | 0 (inmutable) |
| **Kafka/Event Streaming** | MirrorMaker 2.0 + consumer rewind | < 30 min | < 1 min |
| **Backups locales (KIDŌ)** | Sync desde dispositivo cuando hay conectividad | < 2 horas | 0 (local) |
| **Modelos ML** | Model registry + retrain si es necesario | < 4 horas | Última versión |

### 8.2. Procedimiento de Recuperación

**Checklist de recuperación:**

```markdown
# Checklist de Recuperación Post-Incidente

## Pre-Recuperación
- [ ] Causa raíz identificada y documentada
- [ ] Fix validado en entorno de staging
- [ ] Rollback plan documentado y probado
- [ ] Equipo de respuesta autorizado para proceder
- [ ] Stakeholders informados de plan de recuperación

## Ejecución de Recuperación
- [ ] Backup actual verificado (si aplica restore)
- [ ] Failover ejecutado (si aplica)
- [ ] Fix desplegado en producción (canary → full)
- [ ] Health checks pasando en todos los servicios
- [ ] Métricas dentro de rangos normales (latencia, error rate)
- [ ] Tests E2E pasando
- [ ] Validación de datos críticos (integridad)

## Validación Post-Recuperación
- [ ] Motor Owners confirman servicio operativo
- [ ] Clientes afectados validan funcionalidad
- [ ] Monitoreo intensivo por 2-4 horas
- [ ] Alertas configuradas para detectar regresiones
- [ ] Documentación actualizada (runbooks, configs)

## Comunicación Post-Recuperación
- [ ] Status page actualizada a "Operational"
- [ ] Email a clientes afectados con resumen
- [ ] Post en redes sociales si fue incidente público
- [ ] Notificación a reguladores si aplica
- [ ] Post-mortem programado (48-72 horas)
```

### 8.3. Validación de Integridad de Datos

**Post-recuperación, validar:**

1. **Integridad de datos críticos**:
   - Hash SHA-512 de eventos en KIZUSHI
   - Firmas PQC de documentos legales
   - Consistencia de CRDTs en KIDŌ
   - Integridad de backups restaurados

2. **Consistencia de estado**:
   - Event sourcing replay para verificar estado
   - Reconciliación de datos entre servicios
   - Validación de transacciones financieras
   - Verificación de consentimientos y preferencias

3. **Funcionalidad completa**:
   - Tests E2E de flujos críticos
   - Validación de integraciones externas
   - Testing de performance bajo carga
   - Verificación de backups y DR

---

## 9. Post-Mortem y Mejora Continua

### 9.1. Formato de Post-Mortem

```markdown
# Post-Mortem: [Título del Incidente]

**Fecha**: YYYY-MM-DD  
**Duración**: X horas Y minutos  
**Severidad**: P0/P1/P2/P3  
**Incident Commander**: [Nombre]  
**Technical Lead**: [Nombre]  
**Security Lead**: [Nombre] (si aplica)  

## Resumen Ejecutivo
[Breve descripción del incidente, impacto y resolución en 3-5 oraciones]

## Timeline Detallado
| Hora (UTC) | Evento | Responsable |
|------------|--------|-------------|
| HH:MM | Detección de anomalía | [Nombre/Sistema] |
| HH:MM | Clasificación como P0 | [Nombre] |
| HH:MM | Activación de CIRT | [Nombre] |
| HH:MM | Inicio de diagnóstico | [Nombre] |
| HH:MM | Causa raíz identificada | [Nombre] |
| HH:MM | Contención aplicada | [Nombre] |
| HH:MM | Fix implementado | [Nombre] |
| HH:MM | Servicio restaurado | [Nombre] |
| HH:MM | Incidente cerrado | [Nombre] |

## Causa Raíz
[Análisis técnico detallado de qué falló y por qué. Incluir diagramas si es necesario]

## Impacto Cuantificado
- **Usuarios afectados**: [Número]
- **Datos comprometidos**: [Descripción]
- **Tiempo de indisponibilidad**: [X horas Y minutos]
- **Impacto financiero**: [USD estimado]
- **Impacto reputacional**: [Descripción]
- **Impacto regulatorio**: [Descripción]

## Qué Funcionó Bien
- [Lista de aspectos positivos de la respuesta]
- [Herramientas que ayudaron]
- [Procesos que funcionaron]

## Qué Podría Mejorar
- [Lista de aspectos a mejorar]
- [Herramientas que fallaron]
- [Procesos que no funcionaron]

## Action Items
| # | Acción | Responsable | Fecha Límite | Estado | Prioridad |
|---|--------|-------------|--------------|--------|-----------|
| 1 | [Acción específica] | [Nombre] | YYYY-MM-DD | [Open/In Progress/Done] | [Alta/Media/Baja] |
| 2 | [Acción específica] | [Nombre] | YYYY-MM-DD | [Open/In Progress/Done] | [Alta/Media/Baja] |

## Lecciones Aprendidas
- [Lista de aprendizajes clave]
- [Cambios en procesos recomendados]
- [Mejoras en herramientas necesarias]

## Métricas de Respuesta
- **MTTD (Mean Time to Detect)**: X minutos
- **MTTA (Mean Time to Acknowledge)**: X minutos
- **MTTR (Mean Time to Resolve)**: X horas
- **RTO real**: X minutos (objetivo: Y minutos)
- **RPO real**: X minutos (objetivo: Y minutos)

## Anexos
- [Links a logs relevantes]
- [Links a dashboards]
- [Links a runbooks utilizados]
- [Links a documentación relacionada]
```

### 9.2. Seguimiento de Action Items

**Herramienta**: Jira/ServiceNow con proyecto `INCIDENT-LEARNING`

**Campos obligatorios:**
- Título descriptivo
- Descripción detallada
- Responsable asignado
- Fecha límite
- Prioridad (Alta/Media/Baja)
- Estado (Open/In Progress/Done/Blocked)
- Incidente relacionado (link)
- Tipo de mejora (Proceso/Herramienta/Documentación/Capacitación)

**Revisión de action items:**
- **Semanal**: Revisión en meeting de SRE
- **Mensual**: Reporte a CTO de action items cerrados/abiertos
- **Trimestral**: Revisión de tendencias y mejoras sistémicas

### 9.3. Métricas de Mejora Continua

| Métrica | Objetivo | Medición | Frecuencia |
|---------|----------|----------|------------|
| **MTTD (Mean Time to Detect)** | < 5 minutos | Desde incidente hasta alerta | Por incidente |
| **MTTA (Mean Time to Acknowledge)** | < 15 minutos | Desde alerta hasta respuesta | Por incidente |
| **MTTR (Mean Time to Resolve)** | < 1 hora (P0) | Desde detección hasta resolución | Por incidente |
| **% Action items cerrados en plazo** | > 90% | Action items / total | Mensual |
| **% Incidentes con post-mortem** | 100% (P0/P1) | Post-mortems / incidentes | Mensual |
| **% Mejoras implementadas** | > 80% | Mejoras / action items | Trimestral |
| **Reducción de incidentes recurrentes** | > 50% | Incidentes similares / total | Semestral |
| **Satisfacción de equipo con respuesta** | > 4.5/5 | Survey post-incidente | Por incidente |

---

## 10. Plantillas y Checklists

### 10.1. Template de Ticket de Incidente

```markdown
# INCIDENTE [P0/P1/P2/P3/P4] - [Título Breve]

**ID**: INC-[YYYY]-[NNNN]  
**Fecha**: YYYY-MM-DD HH:MM UTC  
**Reportado por**: [Nombre]  
**Severidad**: [P0/P1/P2/P3/P4]  
**Estado**: [Nuevo/Investigando/Contenido/Resuelto/Cerrado]  

## Descripción
[Descripción detallada del problema]

## Impacto
- **Servicios afectados**: [Lista]
- **Usuarios afectados**: [Número/Descripción]
- **Impacto financiero**: [USD estimado]
- **Impacto reputacional**: [Descripción]

## Evidencia
- [Links a logs]
- [Links a dashboards]
- [Screenshots]
- [Capturas de métricas]

## Acciones Tomadas
1. [Acción 1] - [Hora] - [Responsable]
2. [Acción 2] - [Hora] - [Responsable]

## Próximos Pasos
1. [Paso 1] - [Responsable] - [ETA]
2. [Paso 2] - [Responsable] - [ETA]

## Notas Adicionales
[Información relevante adicional]
```

### 10.2. Checklist de Incidente P0

```markdown
# Checklist de Incidente P0

## Detección y Clasificación (0-15 min)
- [ ] Incidente detectado y reportado
- [ ] Severidad clasificada como P0
- [ ] Ticket creado en Jira/ServiceNow
- [ ] Notificación en Slack #incidents
- [ ] Incident Commander asignado

## Activación CIRT (15-30 min)
- [ ] War room convocado (Slack + Zoom)
- [ ] Technical Lead asignado
- [ ] Security Lead asignado (si aplica)
- [ ] Communications Lead asignado
- [ ] Legal Counsel notificado (si aplica)
- [ ] Status page actualizada

## Diagnóstico (30-60 min)
- [ ] Dashboards de monitoreo revisados
- [ ] Logs analizados
- [ ] Métricas clave verificadas
- [ ] Componente(s) afectado(s) identificado(s)
- [ ] Causa raíz hipotética documentada

## Contención (1-2 horas)
- [ ] Aislamiento del problema ejecutado
- [ ] Propagación detenida
- [ ] Evidencia preservada (si es seguridad)
- [ ] Stakeholders informados de contención

## Erradicación (2-4 horas)
- [ ] Causa raíz confirmada
- [ ] Fix implementado y validado
- [ ] Fix desplegado en producción
- [ ] Monitoreo intensivo activado

## Recuperación (4-8 horas)
- [ ] Servicio restaurado completamente
- [ ] Health checks pasando
- [ ] Métricas dentro de rangos normales
- [ ] Tests E2E pasando
- [ ] Validación de datos críticos

## Cierre (8-24 horas)
- [ ] Resolución confirmada con stakeholders
- [ ] Status page actualizada a "Operational"
- [ ] Comunicación final enviada
- [ ] Ticket cerrado
- [ ] Post-mortem programado (48-72h)
```

### 10.3. Template de Comunicación a Clientes

```markdown
Asunto: [URGENTE/IMPORTANTE/INFORMATIVO] - [Título del Incidente]

Estimado/a [Cliente],

Le informamos sobre un incidente que está afectando [servicio/funcionalidad] de HAYATE.

**Estado actual**: [Investigando/Contenido/Resuelto]
**Impacto**: [Descripción del impacto en el cliente]
**Acciones tomadas**: [Descripción de acciones]
**ETA de resolución**: [TBD/HH:MM UTC]

**Próximos pasos**:
- [Acción 1]
- [Acción 2]

**Workaround disponible**: [Si aplica]

**Status page**: status.hayate.io
**Contacto de emergencia**: incidents@hayate.io | +54-11-XXXX-XXXX

Próxima actualización: [HH:MM UTC]

Disculpas por las molestias.

Saludos cordiales,
Equipo de Operaciones HAYATE
```

---

## 11. ADRs de Gestión de Crisis

### 11.1. ADR-CRISIS-001: Incident Commander con Autoridad Absoluta

- **Estado**: Aceptado
- **Contexto**: Durante una crisis, las decisiones deben ser rápidas y no pueden requerir consenso.
- **Decisión**: El Incident Commander tiene autoridad absoluta para tomar decisiones durante la crisis, incluyendo despliegues, rollbacks, failovers y comunicaciones.
- **Consecuencias**:
  - ✅ Decisiones rápidas sin burocracia
  - ✅ Responsabilidad clara y única
  - ✅ Coordinación eficiente del equipo
  - ⚠️ Requiere confianza en el IC
  - ⚠️ Posibles decisiones subóptimas bajo presión
  - ⚠️ Necesita post-mortem para validar decisiones

### 11.2. ADR-CRISIS-002: Blameless Post-Mortem Culture

- **Estado**: Aceptado
- **Contexto**: La cultura de culpa inhibe la transparencia y el aprendizaje; se necesita un enfoque de mejora sistémica.
- **Decisión**: Todos los post-mortems son blameless; el foco está en el sistema y los procesos, no en individuos.
- **Consecuencias**:
  - ✅ Mayor transparencia en reportes de incidentes
  - ✅ Aprendizaje organizacional efectivo
  - ✅ Cultura de confianza y colaboración
  - ⚠️ Requiere cambio cultural significativo
  - ⚠️ Puede ser malinterpretado como falta de accountability
  - ⚠️ Necesita liderazgo que modele el comportamiento

### 11.3. ADR-CRISIS-003: War Room Virtual con Documentación en Tiempo Real

- **Estado**: Aceptado
- **Contexto**: Las crisis requieren coordinación rápida de equipos distribuidos; las reuniones presenciales no escalan.
- **Decisión**: War room virtual con Slack + Zoom + documentación en tiempo real (Notion/Google Docs) para todos los incidentes P0/P1.
- **Consecuencias**:
  - ✅ Coordinación rápida de equipos distribuidos
  - ✅ Documentación automática para post-mortem
  - ✅ Participación de expertos remotos
  - ⚠️ Requiere disciplina de documentación
  - ⚠️ Posible fatiga de reuniones largas
  - ⚠️ Dependencia de herramientas de comunicación

### 11.4. ADR-CRISIS-004: Transparencia Radical con Stakeholders

- **Estado**: Aceptado
- **Contexto**: Ocultar información durante una crisis genera desconfianza y especulación; la transparencia construye confianza.
- **Decisión**: Comunicación proactiva y honesta con todos los stakeholders afectados, incluso cuando la información es incompleta.
- **Consecuencias**:
  - ✅ Confianza de clientes y usuarios
  - ✅ Reducción de especulación y rumores
  - ✅ Cumplimiento regulatorio (GDPR 72h)
  - ⚠️ Requiere habilidad de comunicación bajo presión
  - ⚠️ Posible exposición de debilidades
  - ⚠️ Necesita aprobación legal para ciertas comunicaciones

### 11.5. ADR-CRISIS-005: DR Drills Semestrales con Escenarios Realistas

- **Estado**: Aceptado
- **Contexto**: Un plan de crisis no probado es un plan que fallará; se necesitan simulacros regulares.
- **Decisión**: DR drills semestrales con escenarios realistas (ransomware, región caída, data breach) y medición de RTO/RPO real.
- **Consecuencias**:
  - ✅ Validación real de planes de crisis
  - ✅ Identificación de gaps antes de incidentes reales
  - ✅ Equipo entrenado y preparado
  - ⚠️ Costo de tiempo de engineering (8 horas/drill)
  - ⚠️ Posible impacto en producción (mitigado con blast radius control)
  - ⚠️ Requiere coordinación multi-equipo

### 11.6. ADR-CRISIS-006: Automatización de Respuesta a Incidentes Comunes

- **Estado**: Aceptado
- **Contexto**: Los incidentes comunes (deploys fallidos, picos de tráfico) no deben requerir intervención manual.
- **Decisión**: Implementar runbooks automatizados con AWS Systems Manager, ArgoCD rollbacks automáticos, y circuit breakers para incidentes comunes.
- **Consecuencias**:
  - ✅ Respuesta más rápida a incidentes comunes
  - ✅ Reducción de carga en equipo de SRE
  - ✅ Consistencia en respuesta
  - ⚠️ Complejidad de implementar automatización
  - ⚠️ Riesgo de automatización incorrecta
  - ⚠️ Requiere mantenimiento de runbooks

### 11.7. ADR-CRISIS-007: Comunicación Multicanal Redundante

- **Estado**: Aceptado
- **Contexto**: Durante una crisis, los canales de comunicación pueden fallar; se necesita redundancia.
- **Decisión**: Implementar comunicación multicanal (Slack + Zoom + SMS + Email + Status Page) con fallback automático si un canal falla.
- **Consecuencias**:
  - ✅ Resiliencia de comunicación
  - ✅ Alcance a todos los stakeholders
  - ✅ Redundancia ante fallos de canales
  - ⚠️ Complejidad de gestión multicanal
  - ⚠️ Costo de herramientas adicionales
  - ⚠️ Requiere coordinación de mensajes

---

## 12. Referencias Cruzadas

### 12.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Disaster Recovery Plan** | `00_Global/D_Operaciones/Disaster_Recovery_Plan.md` | Plan de recuperación técnica |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD, observabilidad |
| **Offline First Strategy** | `00_Global/D_Operaciones/Offline_First_Strategy.md` | Operaciones offline |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas y controles |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Requisitos regulatorios |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Audit trail |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Offline-first |

### 12.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ITIL 4** | Axelos | https://www.axelos.com/ | Incident management |
| **NIST SP 800-61** | NIST | https://csrc.nist.gov/ | Computer security incident handling |
| **SRE Book** | Google | https://sre.google/ | Incident response |
| **ISO 22301** | ISO | https://www.iso.org/ | Business continuity |
| **ISO 27035** | ISO | https://www.iso.org/ | Information security incident management |
| **PagerDuty Incident Response** | PagerDuty | https://response.pagerduty.com/ | Incident response framework |
| **Blameless Post-Mortem** | Various | https://landing.google.com/sre/ | Post-mortem culture |

### 12.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Incident Management** | PagerDuty, Opsgenie, Jira Service Management | Alerting + on-call |
| **War Room** | Slack, Microsoft Teams, Zoom | Comunicación durante crisis |
| **Status Page** | Atlassian Statuspage, Instatus, PagerDuty Status | Comunicación pública |
| **Post-Mortem** | Jira, Notion, Blameless, FireHydrant | Incident learning |
| **Runbooks** | Confluence, Notion, GitHub Wiki | Procedimientos documentados |
| **Monitoring** | Prometheus, Grafana, Datadog, New Relic | Detección de incidentes |
| **Logging** | ELK Stack, Datadog, Splunk | Análisis de logs |
| **Tracing** | Jaeger, Tempo, Datadog APM | Distributed tracing |
| **Chaos Engineering** | Gremlin, Chaos Toolkit, Litmus | Resilience testing |
| **Communication** | Slack, Email, SMS, Phone | Stakeholder notification |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Crisis Management Protocol con clasificación de incidentes, CIRT, procedimiento de gestión, war room, escalación, contención, erradicación, recuperación, post-mortem, plantillas y ADRs |

---

## 📎 Anexos

- **Anexo A:** Runbooks de incidentes por tipo (`00_Global/D_Operaciones/Runbooks/Incident_Runbooks/`)
- **Anexo B:** Templates de comunicación de crisis (`00_Global/D_Operaciones/Crisis_Communication_Templates.md`)
- **Anexo C:** Formato de post-mortem (`00_Global/D_Operaciones/Post_Mortem_Template.md`)
- **Anexo D:** Matriz de contactos de emergencia (`00_Global/D_Operaciones/Emergency_Contacts.xlsx`)
- **Anexo E:** Checklist de incidente P0 (`00_Global/D_Operaciones/P0_Incident_Checklist.md`)
- **Anexo F:** Procedimientos manuales de contingencia (`00_Global/D_Operaciones/Manual_Procedures/`)
- **Anexo G:** Reportes de incidentes históricos (`00_Global/D_Operaciones/Incident_Reports/`)
- **Anexo H:** ITIL 4 Incident Management Guide (`https://www.axelos.com/certifications/itil-service-management/itil-4-foundation`)
- **Anexo I:** NIST SP 800-61 Computer Security Incident Handling Guide (`https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La preparación ante crisis como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene información sensible de operaciones. Acceso restringido.</i>
</div>