# Paso a Paso de Validación — Reto 1 "Código Rojo"

Guía para reproducir y verificar, en el laboratorio Istmo SOC, que cada regla de detección dispara como se espera.

## Paso 01: Verificar el laboratorio en pie

- FortiGate: port1 (WAN, 192.168.171.148/DHCP) y port2 (LAN, 10.10.10.1/24) activos.
- Ubuntu (UBU-SOC, 10.10.10.20): `docker ps` muestra los 3 contenedores de Wazuh corriendo (manager, indexer, dashboard).
- Windows Server (WIN-SRV22, 10.10.10.10): agente Wazuh conectado, con Sysmon y FIM activos sobre `C:\Expedientes`.

Evidencia: `docs/images/02-docker-ps-wazuh.png`, `docs/images/03-api-connections-wazuh.png`, `docs/images/04-fim-agente-reconectado.png`

## Paso 02: Confirmar las reglas cargadas

Revisar que `config/local_rules.xml` tenga las 5 reglas personalizadas (100101-100105) activas en el manager. Detalle completo en [configuracion-reglas.md](./configuracion-reglas.md).

## Paso 03: Simular fuerza bruta RDP (T1110) y validar 100101/100102

Desde Kali Linux (192.168.171.143), lanzar múltiples intentos fallidos de login RDP contra el Windows Server. A partir de 5 fallos en 60 segundos debe dispararse la regla 100102 y activarse la respuesta activa (`route-null.exe`), bloqueando la IP de origen por 600 segundos.

Evidencia: `docs/images/06-document-details-kali.png`, `docs/images/13-extra-alertas-100102-zoom.png`, `docs/images/10-active-response-log.png`

## Paso 04: Simular inhibición de recuperación (T1490) y validar 100103

Ejecutar `vssadmin delete shadows /all /quiet` en el Windows Server para borrar las instantáneas de volumen. Debe dispararse la regla 100103.

Evidencia: `docs/images/07-alerta-100103-vssadmin.png`

## Paso 05: Simular cifrado de archivos (T1486) y validar 100104

Modificar o renombrar archivos dentro de `C:\Expedientes` (simulación de cifrado). El FIM debe detectar el cambio y disparar la regla 100104.

Evidencia: `docs/images/08-alerta-100104-fim.png`, `docs/images/09-archivos-cifrado-sim.png`

## Paso 06: Medir el tiempo de recuperación (RTO)

Con `Measure-Command { Expand-Archive ... }` en PowerShell, medir cuánto tarda restaurar los expedientes desde un respaldo. En el laboratorio se midió 2.886 segundos.

Evidencia: `docs/images/11-measure-command-rto.png`
