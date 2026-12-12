# 16_Operations_and_Runbooks — Procedimientos Operativos Estándar

> **Proyecto:** HAYATE (疾風)  
> **Categoría:** Operaciones y Runbooks  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-08  

---

## 📖 Propósito

Esta carpeta contiene los **Procedimientos Operativos Estándar (SOP)** ejecutables paso a paso para situaciones críticas del sistema HAYATE.

Cuando el sistema está en producción y ocurre un incidente a las 3 AM, nadie lee un ADR o un Diagrama de Secuencia. Los SOPs son **manuales de emergencia** con checklists, comandos y procedimientos de rollback.

---

## 📂 Documentos en esta categoría

| Documento | Descripción | Severidad |
|-----------|-------------|-----------|
| [SOP_DR_Failover_Execution.md](./SOP_DR_Failover_Execution.md) | Conmutación a región secundaria | 🔴 Crítica |
| [SOP_Security_Incident_Response.md](./SOP_Security_Incident_Response.md) | Respuesta a incidentes de seguridad | 🔴 Crítica |
| [SOP_WORM_Storage_Restoration.md](./SOP_WORM_Storage_Restoration.md) | Restauración desde backups inmutables | 🟡 Alta |
| [SOP_Publication_Firewall_Breach.md](./SOP_Publication_Firewall_Breach.md) | Brecha en el firewall de publicación | 🔴 Crítica |
| [SOP_Data_Corruption_Recovery.md](./SOP_Data_Corruption_Recovery.md) | Recuperación de datos corruptos | 🟡 Alta |

---

## 🎯 Características de un SOP Premium

✅ **Ejecutable paso a paso**: No es teoría, es un procedimiento.
✅ **Checklists verificables**: Cada paso tiene un checkbox.
✅ **Roles y responsabilidades claros**: Quién hace qué.
✅ **Criterios de éxito**: Cómo saber si funcionó.
✅ **Procedimiento de rollback**: Qué hacer si algo sale mal.
✅ **Contactos de escalación**: A quién llamar en emergencia.

---

## 🔄 Relación con otros documentos

- Los SOPs **consumen** la información técnica de los EPICs (ej. KIDO para DR, OMOTE para Publication Firewall).
- Los SOPs **complementan** los ADRs (ADR-005 de KIDO define la estrategia, el SOP define cómo ejecutarla).
- Los SOPs **alimentan** los DR Drills (KID-10) con procedimientos reales.

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>