# Ficha del Reto 1 — "Código Rojo" en la Clínica Santa Lucía

## Pregunta esencial

¿Cómo puede el equipo de seguridad de la Clínica Santa Lucía detectar y contener un ataque de ransomware sobre los expedientes clínicos antes de que complete el cifrado, y garantizar la recuperación de la información en el menor tiempo posible?

## Alcance

**Dentro del alcance:**
- Clasificación de activos críticos del entorno (expedientes clínicos, servidor de archivos, agente de monitoreo, backups).
- Instrumentación del servidor de archivos (Sysmon + FIM) para visibilidad en tiempo real.
- Creación y validación de reglas de detección en Wazuh mapeadas a MITRE ATT&CK (T1110, T1490, T1486), validadas con un ataque real de fuerza bruta RDP desde una máquina atacante externa (Kali) a través del perímetro (FortiGate).
- Respuesta activa automatizada (bloqueo de IP) ante la detección de fuerza bruta.
- Playbook de respuesta a incidentes de ransomware alineado a NIST SP 800-61.
- Medición de tiempo de recuperación (RTO) mediante backup y restauración de los expedientes.

**Fuera del alcance:**
- Implementación de Active Directory / controlador de dominio (el Windows se usa únicamente como host del agente, no como DC).
- Análisis forense de memoria volátil (no se usó FTK Imager / DumpIt en este reto).
- Publicación de todos los servicios internos a Internet — solo se publicó RDP (VIP) para la validación del Objetivo 3.

## RACI

| Actividad | Integrante 1 (Analista SOC) | Integrante 2 (Infraestructura defensiva) | Integrante 3 (Líder de respuesta y GRC) |
|---|---|---|---|
| Objetivo 1 — Clasificación de activos por criticidad | **R/A** | C | I |
| Objetivo 2 — Instrumentación (Sysmon + FIM) | **R/A** | C | I |
| Objetivo 3 — Reglas de detección y validación con Hydra | C | **R/A** | I |
| Objetivo 4 — Respuesta activa y playbook | I | C | **R/A** |
| Objetivo 5 — Backup y RTO | I | C | **R/A** |
| Informe final / README en GitHub | C | C | **R/A** |
| Presentación y defensa | **R** | **R** | **R** |

*R = Responsable (ejecuta) · A = Aprueba (rinde cuentas) · C = Consultado · I = Informado*

> Reemplaza "Integrante 1/2/3" por los nombres reales del equipo.
