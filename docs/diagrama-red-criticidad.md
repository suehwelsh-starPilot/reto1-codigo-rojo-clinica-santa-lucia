# Diagrama de red y matriz de criticidad — Objetivo 1

## Diagrama de arquitectura

```mermaid
flowchart LR
    subgraph WAN["Red externa (atacante) — VMnet8, NAT, 192.168.171.0/24"]
        Kali["Kali Linux (atacante)\n192.168.171.143"]
    end

    subgraph FW["FortiGate (perímetro)"]
        P1["port1 — WAN\n192.168.171.148 (DHCP)"]
        P2["port2 — LAN\n10.10.10.1/24 (estática)"]
        P1 --- P2
    end

    subgraph LAN["Red interna (protegida) — VMnet2, host-only, 10.10.10.0/24"]
        Win["Windows Server (WIN-SRV22)\n10.10.10.10\nSysmon + FIM + agente Wazuh"]
        Ubu["Ubuntu (UBU-SOC)\n10.10.10.20\nDocker: Wazuh, DVWA, WAF"]
        Win -- "agente -> manager :1514" --> Ubu
    end

    Kali -- "ataque Hydra\n(fuerza bruta RDP)" --> P1
    P2 -- "VIP-RDP :3389" --> Win
```

*Nota: GitHub renderiza este diagrama Mermaid automáticamente al ver el archivo en el repo.*

## Matriz de criticidad de activos

| Activo | Confidencialidad | Integridad | Disponibilidad | Criticidad | Justificación |
|---|---|---|---|---|---|
| Expedientes clínicos | Alta | Alta | Alta | **Crítica** | Datos de salud protegidos por la Ley 81 de 2019 |
| Servidor de archivos (WIN-SRV22) | Alta | Alta | Alta | **Crítica** | Contiene directamente los expedientes |
| Backups de expedientes | Alta | Alta | Media | Alta | Garantiza la recuperación (Objetivo 5) |
| FortiGate (perímetro) | Media | Alta | Alta | Alta | Único punto de entrada/salida de la red |
| Wazuh Manager + Indexer | Media | Alta | Media | Alta | Fuente de verdad de la detección |
| Agente Wazuh + Sysmon | Baja | Media | Media | Media | Instrumentación, no almacena datos de pacientes |
| Controlador de dominio | — | — | — | **No aplica** | Fuera del alcance de este reto (ver ficha) |

> Para los valores exactos (escala 1-5) usados en la evaluación, revisa el artifact "Matriz de Criticidad de Activos" ya generado; esta tabla resume esa clasificación en términos cualitativos para el repositorio.
