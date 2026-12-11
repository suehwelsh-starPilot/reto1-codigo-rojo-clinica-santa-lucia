# Istmo SOC — Reto 1 "Código Rojo" (Clínica Santa Lucía)

![Estado](https://img.shields.io/badge/estado-alcance%20m%C3%ADnimo%20cumplido-brightgreen)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh%204.14.7-blue)
![Framework](https://img.shields.io/badge/marco-NIST%20SP%20800--61-informational)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1110%20%7C%20T1490%20%7C%20T1486-orange)

Examen final EID1067 — Técnicas de Seguridad Informática I.

Laboratorio de detección de ransomware sobre expedientes clínicos: FortiGate (perímetro) + Ubuntu/Docker/Wazuh (SOC) + Windows Server con Sysmon/FIM (activo protegido) + Kali Linux (atacante). Ver el detalle completo en [`documentos/informe-ejecutivo.md`](./documentos/informe-ejecutivo.md).

## Comenzando

**Prerrequisitos:**
- VMware Workstation (o similar) con 4 VM: FortiGate, Ubuntu 22.04.5 (Docker), Windows Server 2022, Kali Linux
- Redes VMware: `VMnet2` (host-only, 10.10.10.0/24) y `VMnet8` (NAT, 192.168.171.0/24)
- Docker + Docker Compose en el Ubuntu

**Instalación del stack Wazuh:**
```bash
cd ~/istmo-soc/docker03-wazuh
docker compose up -d
docker ps   # confirmar wazuh-manager, wazuh-indexer, wazuh-dashboard "Up"
```

**Reglas de detección:** copiar `config/local_rules.xml` al manager y reiniciar:
```bash
docker exec -it docker03-wazuh-wazuh.manager-1 /var/ossec/bin/wazuh-analysisd -t
docker restart docker03-wazuh-wazuh.manager-1
```

## Documentación

| Documento | Contenido |
|---|---|
| [`documentos/ficha-reto1.md`](./documentos/ficha-reto1.md) | Pregunta esencial, alcance y RACI |
| [`documentos/diagrama-red-criticidad.md`](./documentos/diagrama-red-criticidad.md) | Diagrama de red y matriz de criticidad |
| [`documentos/configuracion-reglas.md`](./documentos/configuracion-reglas.md) | Estructura del repo, reglas y respuesta activa |
| [`documentos/justificacion-mitre.md`](./documentos/justificacion-mitre.md) | Por qué cada regla corresponde a su técnica MITRE ATT&CK |
| [`documentos/playbook.md`](./documentos/playbook.md) | Playbook de respuesta a ransomware (NIST SP 800-61) |
| [`documentos/informe-ejecutivo.md`](./documentos/informe-ejecutivo.md) | Informe final con los 5 objetivos y evidencia |
| [`documentos/preguntas.md`](./documentos/preguntas.md) | Checklist de preparación y preguntas de la defensa, respondidas |

## Objetivos específicos y trazabilidad

| # | Objetivo | Evidencia |
|---|---|---|
| 1 | Clasificación de activos por criticidad | [`documentos/diagrama-red-criticidad.md`](./documentos/diagrama-red-criticidad.md) |
| 2 | Instrumentación con Sysmon y FIM | [`documentos/informe-ejecutivo.md#objetivo-2`](./documentos/informe-ejecutivo.md) |
| 3 | 5 reglas Wazuh (T1110, T1490, T1486), validadas con Hydra desde Kali | [`documentos/justificacion-mitre.md`](./documentos/justificacion-mitre.md) |
| 4 | Respuesta activa (`route-null`) + playbook NIST SP 800-61 | [`documentos/playbook.md`](./documentos/playbook.md) |
| 5 | Backup y RTO (2.886 s) | [`documentos/informe-ejecutivo.md#objetivo-5`](./documentos/informe-ejecutivo.md) |

## Nivel alcanzado

Se cumplió el **alcance mínimo** de la ficha del reto (FIM, 3+ reglas, 1 respuesta activa, playbook, restauración desde backup), superado en cantidad de reglas (5 en vez de 3). El alcance de excelencia (integración con Windows Defender, tablero propio en Wazuh Dashboard, prueba con Atomic Red Team) queda pendiente.

## Cómo usar este repo

```bash
cd ~/istmo-soc
git add .
git commit -m "mensaje describiendo el cambio"
git push
```

## Ejecutando las Pruebas (Validación)

El paso a paso completo para reproducir cada detección, con los comandos reales usados en Kali y Windows Server, está en [documentos/validaciones-reto1.md](./documentos/validaciones-reto1.md):

1. **Paso 01:** Verificar el laboratorio en pie (contenedores Wazuh, agente conectado, Sysmon/FIM activos).
2. **Paso 02:** Confirmar que las 5 reglas (100101-100105) están cargadas en el manager.
3. **Paso 03:** Simular fuerza bruta RDP desde Kali y validar las reglas 100101/100102 + respuesta activa.
4. **Paso 04:** Simular borrado de instantáneas (`vssadmin`) y validar la regla 100103.
5. **Paso 05:** Simular cifrado de archivos en `C:\Expedientes` y validar la regla 100104 (FIM).
6. **Paso 06:** Medir el RTO de recuperación con `Measure-Command`. 
