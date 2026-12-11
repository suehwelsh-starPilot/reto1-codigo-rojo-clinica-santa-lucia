# Validaciones — Reto 1 "Código Rojo"

Guía para reproducir y verificar, en el laboratorio Istmo SOC, que cada regla de detección dispara como se espera. Cada paso indica qué objetivo del reto está comprobando.

## Paso 01: Verificar el laboratorio en pie

**Objetivos que valida:** Objetivo 1 (protección del activo crítico, `C:\Expedientes`, con el laboratorio operativo) y Objetivo 2 (Sysmon + FIM activos).

```bash
# En Ubuntu (UBU-SOC)
docker ps
# Debe mostrar los 3 contenedores de Wazuh (manager, indexer, dashboard) como "Up"

docker exec -it docker03-wazuh-wazuh.manager-1 /var/ossec/bin/agent_control -l
# Debe listar el agente de WIN-SRV22 como "Active"
```

Evidencia: `documentos/images/02-docker-ps-wazuh.png`, `documentos/images/03-api-connections-wazuh.png`, `documentos/images/04-fim-agente-reconectado.png`

## Paso 02: Confirmar las reglas cargadas

**Objetivo que valida:** Objetivo 3 (reglas de detección basadas en MITRE ATT&CK).

```bash
# En el contenedor del manager
docker exec -it docker03-wazuh-wazuh.manager-1 cat /var/ossec/etc/rules/local_rules.xml
# Debe mostrar las 3 reglas que exige el reto: 100102 (fuerza bruta RDP), 100103 (vssadmin/inhibicion de recuperacion), 100104 (cifrado de archivos via FIM). Las reglas 100101 y 100105 son de apoyo, no las exigidas por la ficha.

docker exec -it docker03-wazuh-wazuh.manager-1 /var/ossec/bin/wazuh-control status
# Confirma que wazuh-analysisd está corriendo (es el que aplica las reglas)
```

Detalle completo de cada regla en [configuracion-reglas.md](./configuracion-reglas.md).

## Paso 03: Simular fuerza bruta RDP (T1110) y validar 100101/100102

**Objetivos que valida:** Objetivo 3 (detección vía reglas 100101/100102) y Objetivo 4 (respuesta activa automática).

```bash
# En Kali Linux (192.168.171.143), contra el Windows Server (10.10.10.10)
hydra -l administrator -P /usr/share/wordlists/rockyou.txt rdp://192.168.171.148
```

A partir de 5 fallos en 60 segundos debe dispararse la regla 100102 y activarse la respuesta activa (`route-null.exe`), bloqueando la IP de origen por 600 segundos. Verificar en el dashboard de Wazuh (Security Events, filtrar por `rule.id: 100102`) y en el log de respuesta activa:

```powershell
# En el Windows Server
Get-Content "C:\Program Files (x86)\ossec-agent\active-response\active-responses.log" -Tail 20
```

Evidencia: `documentos/images/06-document-details-kali.png`, `documentos/images/13-extra-alertas-100102-zoom.png`, `documentos/images/10-active-response-log.png`

## Paso 04: Simular inhibición de recuperación (T1490) y validar 100103

**Objetivo que valida:** Objetivo 3 (detección del paso de la cadena de ataque que impide restaurar antes de cifrar).

```powershell
# En el Windows Server, como administrador
vssadmin delete shadows /all /quiet
```

Debe dispararse la regla 100103 (nivel 12). Verificar en el dashboard filtrando por `rule.id: 100103`.

Evidencia: `documentos/images/07-alerta-100103-vssadmin.png`

## Paso 05: Simular cifrado de archivos (T1486) y validar 100104

**Objetivos que valida:** Objetivo 1 (el activo protegido, `C:\Expedientes`, es el que se vigila) y Objetivo 3 (detección vía FIM, regla 100104).

```powershell
# En el Windows Server
Get-ChildItem "C:\Expedientes" -Recurse -File | Rename-Item -NewName { $_.Name + ".locked" }
```

El FIM debe detectar el cambio sobre `C:\Expedientes` y disparar la regla 100104 (nivel 10). Verificar en el dashboard filtrando por `rule.id: 100104`.

Evidencia: `documentos/images/08-alerta-100104-fim.png`, `documentos/images/09-archivos-cifrado-sim.png`

## Paso 06: Medir el tiempo de recuperación (RTO)

**Objetivo que valida:** Objetivo 5 (medición del tiempo de recuperación).

```powershell
# En el Windows Server, restaurando desde el respaldo
$backup = Get-ChildItem "C:\Backups\Expedientes_backup_*.zip" | Select-Object -First 1 -ExpandProperty FullName
Measure-Command { Expand-Archive -Path $backup -DestinationPath "C:\Expedientes" -Force }
```

En el laboratorio se midió un RTO de 1.28 segundos.

Evidencia: `documentos/images/11-measure-command-rto.png`

## Paso 07: Validar el Alcance de Excelencia

**Objetivo que valida:** Alcance de Excelencia (Windows Defender integrado con Wazuh, tablero personalizado, y validación con Atomic Red Team).

### Windows Defender integrado con Wazuh

```powershell
# En el Windows Server
Invoke-WebRequest -Uri "https://secure.eicar.org/eicar.com.txt" -OutFile "C:\Users\Public\eicar.com.txt"
```

Windows Defender debe bloquear el archivo de inmediato ("Threats found"). Verificar en el dashboard de Wazuh filtrando por:
