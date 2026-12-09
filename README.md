# Istmo SOC — Reto 1 "Código Rojo" (Clínica Santa Lucía)

![Estado](https://img.shields.io/badge/estado-alcance%20m%C3%ADnimo%20cumplido-brightgreen)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh%204.14.7-blue)
![Framework](https://img.shields.io/badge/marco-NIST%20SP%20800--61-informational)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1110%20%7C%20T1490%20%7C%20T1486-orange)

Examen final EID1067 — Técnicas de Seguridad Informática I.

Laboratorio de detección de ransomware sobre expedientes clínicos: FortiGate (perímetro) + Ubuntu/Docker/Wazuh (SOC) + Windows Server con Sysmon/FIM (activo protegido) + Kali Linux (atacante). Ver el detalle completo en [`docs/informe-ejecutivo.md`](./docs/informe-ejecutivo.md).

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
| [`docs/entregables-reto1.md`](./docs/entregables-reto1.md) | Índice de entregables y su estado |
| [`docs/ficha-reto1.md`](./docs/ficha-reto1.md) | Pregunta esencial, alcance y RACI |
| [`docs/diagrama-red-criticidad.md`](./docs/diagrama-red-criticidad.md) | Diagrama de red y matriz de criticidad |
| [`docs/repositorio-git.md`](./docs/repositorio-git.md) | Estructura del repo, reglas y respuesta activa |
| [`docs/justificacion-mitre.md`](./docs/justificacion-mitre.md) | Por qué cada regla corresponde a su técnica MITRE ATT&CK |
| [`docs/playbook.md`](./docs/playbook.md) | Playbook de respuesta a ransomware (NIST SP 800-61) |
| [`docs/informe-ejecutivo.md`](./docs/informe-ejecutivo.md) | Informe final con los 5 objetivos y evidencia |
| [`docs/defensa-en-vivo.md`](./docs/defensa-en-vivo.md) | Checklist de preparación y preguntas de la defensa, respondidas |

## Objetivos específicos y trazabilidad

| # | Objetivo | Evidencia |
|---|---|---|
| 1 | Clasificación de activos por criticidad | [`docs/diagrama-red-criticidad.md`](./docs/diagrama-red-criticidad.md) |
| 2 | Instrumentación con Sysmon y FIM | [`docs/informe-ejecutivo.md#objetivo-2`](./docs/informe-ejecutivo.md) |
| 3 | 5 reglas Wazuh (T1110, T1490, T1486), validadas con Hydra desde Kali | [`docs/justificacion-mitre.md`](./docs/justificacion-mitre.md) |
| 4 | Respuesta activa (`route-null`) + playbook NIST SP 800-61 | [`docs/playbook.md`](./docs/playbook.md) |
| 5 | Backup y RTO (2.886 s) | [`docs/informe-ejecutivo.md#objetivo-5`](./docs/informe-ejecutivo.md) |

## Nivel alcanzado

Se cumplió el **alcance mínimo** de la ficha del reto (FIM, 3+ reglas, 1 respuesta activa, playbook, restauración desde backup), superado en cantidad de reglas (5 en vez de 3). El alcance de excelencia (integración con Windows Defender, tablero propio en Wazuh Dashboard, prueba con Atomic Red Team) queda pendiente.

## Cómo usar este repo

```bash
cd ~/istmo-soc
git add .
git commit -m "mensaje describiendo el cambio"
git push
```
