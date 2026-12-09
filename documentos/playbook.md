# Playbook de Respuesta a Ransomware — Reto 1 Clínica Santa Lucía

*Alineado a NIST SP 800-61. Resumen operativo; el documento completo con evidencia detallada está en el artifact "Playbook de Respuesta a Ransomware".*

## Propósito y alcance

Guiar la respuesta del equipo SOC ante un incidente de ransomware sobre el servidor de archivos de expedientes clínicos (WIN-SRV22), desde la detección hasta la recuperación del servicio.

## Precursores monitoreados

| Regla Wazuh | Técnica MITRE | Precursor |
|---|---|---|
| 100101/100102 | T1110 | Fuerza bruta por RDP |
| 100103 | T1490 | Borrado de instantáneas de volumen |
| 100104 | T1486 | Renombrado/cifrado masivo de archivos |
| 100105 | T1486 | Comando PowerShell sospechoso |

## Fases (NIST SP 800-61)

1. **Preparación** — FortiGate como perímetro, Sysmon + FIM activos, reglas y respuesta activa configuradas, backups vigentes.
2. **Detección y análisis** — alertas de Wazuh correlacionan los eventos (login fallido → fuerza bruta → vssadmin/renombrado) y los asocian a la IP origen.
3. **Contención** — respuesta activa automática (`route-null`) bloquea la IP atacante en cuanto se confirma la fuerza bruta (regla 100102).
4. **Erradicación** — aislar la cuenta/host comprometido, revisar persistencia.
5. **Recuperación** — restauración de los expedientes desde backup (ver Objetivo 5, RTO medido en 2.886 s en el laboratorio).
6. **Lecciones aprendidas** — retroalimentar reglas y controles con lo observado en el incidente.

## Comunicación y escalamiento

Por tratarse de datos de salud, un incidente confirmado se evalúa contra los criterios de notificación de la Ley 81 de 2019 de Panamá; se informa a la dirección médica en lenguaje no técnico (ver `informe-ejecutivo.md`).

## Métricas de referencia

- **RTO (Recovery Time Objective):** 2.886 segundos, medido con `Measure-Command` al restaurar desde backup.
- Tiempo de detección: inmediato tras 5 intentos fallidos en 60 segundos (regla 100102).
- Tiempo de contención: automático, sin intervención manual (respuesta activa).
