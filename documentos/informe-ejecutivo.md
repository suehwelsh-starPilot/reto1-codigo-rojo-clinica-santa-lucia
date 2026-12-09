# Informe Final — Reto 1 "Código Rojo" en la Clínica Santa Lucía


EID1067 – Técnicas de Seguridad Informática I

Reto 1: "Código Rojo" en la Clínica Santa Lucía

Detección y contención de ransomware — Istmo SOC

Informe técnico de implementación y evidencias

**Integrantes:** Sue Welsh (líder), Daniel Arias, Gabriela Fría

**Docente:** Juan Pablo Zelayandia

*Examen final EID1067, Técnicas de Seguridad Informática I*

## Resumen ejecutivo

El Reto 1 "Código Rojo" simula un ataque de ransomware contra la Clínica Santa Lucía, con el objetivo de detectar los precursores del ataque antes de que cifre los expedientes clínicos. El laboratorio (Istmo SOC) se construyó con cuatro máquinas virtuales: un firewall FortiGate como perímetro, un servidor Ubuntu con Docker y Wazuh (el SOC), un Windows Server con Sysmon y FIM (el activo protegido), y una Kali Linux como atacante externo.

Se cumplieron los 5 objetivos específicos del reto, cada uno con evidencia real capturada — no solo configuración en reposo:

1. Clasificación de activos por criticidad
2. Instrumentación con Sysmon y FIM
3. 5 reglas de detección Wazuh mapeadas a MITRE ATT&CK, validadas con un ataque real de fuerza bruta (Hydra) desde Kali a través del FortiGate
4. Respuesta activa automatizada (bloqueo de IP) y un playbook alineado a NIST SP 800-61
5. Backup y restauración con medición de RTO (2.886 segundos)

Se alcanzó el **alcance mínimo** exigido por la ficha del reto, superado en cantidad de reglas de detección (5 en vez de 3); no se abordó el alcance de excelencia (integración con Windows Defender, tablero propio en Wazuh Dashboard, prueba con Atomic Red Team).

## Arquitectura del laboratorio

Las 4 máquinas corren sobre dos redes de VMware: Kali y el puerto WAN del FortiGate comparten VMnet8 (NAT, 192.168.171.0/24), mientras que el FortiGate, Ubuntu y Windows comparten VMnet2 (host-only, 10.10.10.0/24). El ataque de fuerza bruta del Objetivo 3 entra por la VIP-RDP publicada en el FortiGate (192.168.171.148:3389 → 10.10.10.10:3389) hacia el Windows; el agente Wazuh del Windows reporta al manager alojado en el Ubuntu (10.10.10.20:1514). Ver el diagrama completo en [`diagrama-red-criticidad.md`](./diagrama-red-criticidad.md).

## Objetivo 1 — Clasificación de activos por criticidad

**Qué pedía:** identificar y priorizar los activos de la clínica según su impacto si se ven comprometidos (confidencialidad, integridad, disponibilidad).

**Cómo se hizo:** se construyó una matriz de criticidad con los activos del entorno — expedientes clínicos, servidor de archivos (WIN-SRV22), plataforma SIEM (Wazuh), firewall perimetral, estaciones de trabajo y respaldos — cada uno puntuado en Confidencialidad (C), Integridad (I) y Disponibilidad (D) en escala 1-5. El controlador de dominio se marcó explícitamente como "No aplica", documentando que el Active Directory queda fuera del alcance del Reto 1.

| ID | Activo | C | I | D | Criticidad |
|---|---|---|---|---|---|
| ACT-01 | Expedientes clínicos (`C:\Expedientes`) | 5 | 5 | 5 | **Crítica** |
| ACT-02 | Servidor de archivos / endpoints clínicos (WIN-SRV22) | 4 | 5 | 5 | **Crítica** |
| ACT-03 | Plataforma SIEM / monitoreo (UBU-SOC — Wazuh) | 4 | 5 | 4 | Alta |
| ACT-04 | Firewall perimetral (FortiGate-VM) | 3 | 5 | 5 | Alta |
| ACT-05 | Estaciones de trabajo / terminales clínicas | 3 | 4 | 4 | Media-Alta |
| ACT-06 | Respaldos / copias de seguridad de expedientes | 4 | 5 | 5 | **Crítica** |

**Resultado:** los expedientes clínicos, el servidor de archivos y los respaldos quedaron con la criticidad máxima, por tratarse de datos de salud protegidos por la Ley 81 de 2019 de Panamá. Esta clasificación orientó dónde concentrar el esfuerzo de detección en los objetivos siguientes.

![Matriz de criticidad de activos](./images/01-matriz-criticidad.jpg)
*Matriz de criticidad de activos — Clínica Santa Lucía*

## Objetivo 2 — Instrumentación con Sysmon y FIM

**Qué pedía:** instrumentar el servidor para tener visibilidad de lo que ocurre dentro del sistema en tiempo real.

**Cómo se hizo:** se instaló Sysmon (v15.22) con la configuración pública de SwiftOnSecurity sobre el Windows Server, y se configuró FIM (File Integrity Monitoring) en el agente de Wazuh apuntando a la carpeta `C:\Expedientes`, en modo tiempo real (realtime, check_all, report_changes).

**Resultado:** el stack de Wazuh (manager, indexer, dashboard) corrió en Docker con la API en estado Online; el agente apareció como Active en el dashboard de Wazuh (10.10.10.10), y una prueba de creación/renombrado de archivos en la carpeta confirmó eventos de FIM llegando correctamente al manager.

![Contenedores Docker de Wazuh activos](./images/02-docker-ps-wazuh.png)
*Contenedores Docker de Wazuh (manager, indexer, dashboard) activos*

![Conexión API de Wazuh](./images/03-api-connections-wazuh.png)
*Conexión API de Wazuh Manager — estado Online, v4.14.7*

![FIM y agente reconectado](./images/04-fim-agente-reconectado.png)
*Configuración de FIM sobre `C:\Expedientes` y agente reconectado ("Agent is now online")*

## Objetivo 3 — Reglas de detección mapeadas a MITRE ATT&CK

**Qué pedía:** crear un mínimo de 3 reglas personalizadas en Wazuh que detecten precursores de un ataque de ransomware.

**Cómo se hizo:** se crearon 5 reglas, 2 más del mínimo:

- 100101 / 100102 — fuerza bruta por RDP (T1110): una regla por intento fallido y otra que agrupa 5 intentos en 60 segundos.
- 100103 — borrado de instantáneas de volumen con vssadmin (T1490).
- 100104 — renombrado/cifrado de archivos en la carpeta de expedientes (T1486).
- 100105 — comandos PowerShell sospechosos de exfiltración o cifrado.

La validación no se quedó en pruebas locales: se publicó el RDP del Windows a través de una VIP en el FortiGate (192.168.171.148:3389 → 10.10.10.10:3389) y se lanzó un ataque real de fuerza bruta con Hydra desde una Kali Linux externa, simulando a un atacante real.

**Resultado:** las reglas 100101, 100102, 100103 y 100104 dispararon correctamente, con la IP real del atacante (192.168.171.143, workstation "kali") registrada en cada alerta — evidencia de una detección de extremo a extremo, no solo de una configuración en reposo.

![Reglas 100101/100102 disparando](./images/05-alertas-100101-100102.png)
*Reglas 100101/100102 disparando — 705 hits de fuerza bruta RDP*

![Document Details con IP de Kali](./images/06-document-details-kali.png)
*Document Details del evento 4625: ipAddress 192.168.171.143, workstationName "kali"*

![Regla 100103 vssadmin](./images/07-alerta-100103-vssadmin.png)
*Regla 100103 — ejecución de vssadmin para eliminar copias de sombra (T1490)*

![Regla 100104 FIM](./images/08-alerta-100104-fim.png)
*Regla 100104 — cambio de integridad (posible renombrado) en `C:\Expedientes`*

![Archivos cifrado_sim](./images/09-archivos-cifrado-sim.png)
*Carpeta señuelo Simulacro_Ransomware con archivos `.cifrado_sim` generados por el script de prueba*

## Objetivo 4 — Respuesta activa y playbook de ransomware

**Qué pedía:** configurar una respuesta automatizada (bloqueo de IP o cuenta) y documentar un playbook de respuesta a incidentes de ransomware.

**Cómo se hizo:** se configuró en Wazuh una respuesta activa (route-null, vía el ejecutable `route-null.exe` del agente) vinculada a la regla 100102, con un timeout de 600 segundos. Además se redactó un playbook alineado a NIST SP 800-61 (ver [`playbook.md`](./playbook.md)), con sus 6 fases, roles y responsabilidades, y los criterios de escalamiento bajo la Ley 81 de 2019.

**Resultado:** el log `active-responses.log` confirmó la ejecución automática del bloqueo (`route-null.exe: Starting`) inmediatamente después de disparar la regla 100102, sin intervención manual.

![Log de active-response](./images/10-active-response-log.png)
*`active-responses.log` — `route-null.exe: Starting` (bloqueo automático tras fuerza bruta confirmada)*

## Objetivo 5 — Backup y recuperación con medición de RTO

**Qué pedía:** demostrar que, incluso si el ataque tiene éxito, los datos pueden recuperarse, y medir cuánto toma.

**Cómo se hizo:** se realizó un backup real de la carpeta de expedientes, se simuló el incidente eliminándola por completo, y se restauró desde el backup cronometrando el proceso con `Measure-Command` en PowerShell.

**Resultado:** la restauración tomó **2.886 segundos** en el laboratorio — la métrica de RTO (Recovery Time Objective): el tiempo que la clínica estaría sin acceso a los expedientes en un incidente real. En un entorno de producción con volúmenes de datos mayores el tiempo sería más alto, aunque la metodología de medición es la misma.

![Measure-Command del RTO](./images/11-measure-command-rto.png)
*`Measure-Command` sobre `Expand-Archive` — RTO de 2.886 segundos*

## Incidentes y lecciones aprendidas

- **NLA bloqueando el ataque:** Hydra no podía completar el handshake RDP por la Autenticación a Nivel de Red (NLA) de Windows; se resolvió deshabilitándola vía Directiva de grupo local.
- **Corrupción de explorer.exe:** al suspender la laptop con el Windows corriendo durante el ataque de Hydra, la VM sufrió un fault de CPU que corrompió el Explorer; se resolvió restaurando un snapshot previo (con Sysmon/FIM ya configurados) en lugar de reparar la instalación.
- **Saturación de RAM:** correr las 4 VM a la vez en una laptop de 16 GB saturó la memoria y provocó que VMware Workstation se cerrara por completo; se resolvió reabriendo las VM una a una y manteniendo Kali apagada cuando no se estaba atacando.
- **Regla 100104 no disparaba:** un bug de escape de barras invertidas en el XML/PCRE2 del campo `syscheck.path` impedía el match; se resolvió reescribiendo la regla sobre el campo `file` con un patrón más simple.
- **Active response con el ejecutable equivocado:** la configuración apuntaba a `route-null.cmd`, que no existe en el agente (solo `route-null.exe`); se corrigió y se confirmó el disparo en el log.

## Alcance de Excelencia

Ademas de cumplir el alcance minimo exigido por la ficha del reto, el equipo implemento los tres elementos adicionales del nivel de excelencia.

### Integracion de Windows Defender con Wazuh

Se agrego el canal de eventos `Microsoft-Windows-Windows Defender/Operational` a la configuracion del agente de Wazuh en el Windows Server, de forma que las detecciones del antivirus nativo de Windows tambien lleguen al SIEM. Para validarlo, se descargo el archivo de prueba EICAR (una cadena estandar de la industria para probar antivirus, no es malware real), que Windows Defender bloqueo de inmediato.

![Windows Defender detecta el EICAR](./images/14-defender-eicar-threat-found.png)

El mismo evento quedo registrado en el Visor de Eventos de Windows (Event ID 1116) y llego a Wazuh clasificado como la alerta `rule.id 62123`, nivel 12 ("Antimalware platform detected potentially unwanted software").

![Evento 1116 en el Visor de Eventos](./images/15-defender-event-viewer-1116.png)
![Detalle de la alerta 62123 en Wazuh](./images/16-defender-document-details-62123.png)
![Alerta 62123 en la lista de eventos de Wazuh](./images/17-defender-wazuh-hit-62123.png)

### Tablero personalizado en el Dashboard de Wazuh

Se construyo un tablero propio en el Dashboard de Wazuh con tres visualizaciones: un grafico de barras con las 10 reglas mas frecuentes, un grafico de pastel con la distribucion de alertas por categoria (`rule.groups`), y una linea de tiempo que muestra el pico de alertas durante el ataque simulado.

![Barras: Top 10 alertas por regla](./images/18-tablero-barras-top10.png)
![Pastel: alertas por categoria](./images/19-tablero-pastel-categorias.png)
![Linea de tiempo del ataque](./images/20-tablero-linea-tiempo.png)
![Tablero completo](./images/21-tablero-completo.png)

### Validacion con Atomic Red Team

Para confirmar que la deteccion no depende unicamente de los comandos manuales usados durante las pruebas, se instalo el framework Invoke-AtomicRedTeam y se ejecuto la prueba estandarizada T1490-1 "Windows - Delete Volume Shadow Copies", correspondiente a la misma tecnica MITRE ATT&CK (T1490) que ya cubre la regla 100103.

![Lista de pruebas disponibles para T1490](./images/22-atomicredteam-lista-tests-t1490.png)
![Instalacion de Invoke-AtomicRedTeam completada](./images/23-atomicredteam-instalacion.png)
![Ejecucion de la prueba T1490-1](./images/24-atomicredteam-t1490-1-ejecutado.png)

La ejecucion estandarizada disparo la misma regla, confirmando la deteccion:

![Regla 100103 disparada por Atomic Red Team](./images/25-atomicredteam-100103-detectado.png)

## Conclusión

Los 5 objetivos específicos del Reto 1 se cumplieron con evidencia real capturada en cada etapa: clasificación de activos, instrumentación, detección validada con un ataque externo genuino, respuesta automatizada documentada en un playbook, y una recuperación medida. El laboratorio Istmo SOC demuestra el ciclo completo de un caso de ransomware — desde el reconocimiento del activo crítico hasta la recuperación — sobre una arquitectura de cuatro máquinas separadas por un perímetro FortiGate.
