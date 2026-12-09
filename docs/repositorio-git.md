# Repositorio Git — Istmo SOC

## Estructura de carpetas

```
~/istmo-soc/
├── README.md
├── docker01-dvwa/
│   └── docker-compose.yml
├── docker02-modsecurity/
│   └── docker-compose.yml        # owasp/modsecurity-crs:nginx, paranoia 1
├── docker03-wazuh/
│   └── docker-compose.yml        # Wazuh 4.14.7 single-node (manager, indexer, dashboard)
├── docker04-suricata/
│   └── docker-compose.yml
├── config/
│   └── local_rules.xml           # reglas 100101-100105
└── docs/
    ├── entregables-reto1.md
    ├── ficha-reto1.md
    ├── diagrama-red-criticidad.md
    ├── repositorio-git.md
    ├── justificacion-mitre.md
    ├── playbook.md
    ├── informe-ejecutivo.md
    ├── defensa-en-vivo.md
    └── images/
```

Red Docker compartida entre contenedores: `istmo-net`.

## Reglas de detección (`config/local_rules.xml`)

| ID | Nivel | Técnica MITRE | Qué detecta | Por qué (razonamiento corto) |
|---|---|---|---|---|
| 100101 | 5 | T1110 | Intento fallido de login RDP (evento 4625) | Un fallo aislado puede ser error humano; se registra como base de correlación para la 100102 |
| 100102 | 10 | T1110 | 5 fallos en 60s — fuerza bruta RDP confirmada | La frecuencia (no el evento individual) es la firma de una herramienta automatizada probando credenciales |
| 100103 | 12 | T1490 | Borrado de instantáneas de volumen (vssadmin) | Paso típico para impedir que la víctima restaure por su cuenta antes de cifrar — señal de ejecución activa, no solo intento |
| 100104 | 10 | T1486 | Cambio de integridad en `C:\Expedientes` (FIM) | Observa el efecto del cifrado/renombrado sobre el activo de mayor criticidad (Objetivo 1) |
| 100105 | 11 | T1486 | Comando PowerShell sospechoso (Base64/Rename-Item) | Busca el mecanismo (scripting) que produce el efecto que detecta la 100104 |

> El razonamiento completo de por qué cada técnica MITRE aplica a cada regla está en [`justificacion-mitre.md`](./justificacion-mitre.md).

## Respuesta activa

Configurada en `ossec.conf` del manager, vinculada a la regla 100102 (el punto más temprano de la cadena donde bloquear no arriesga falsos positivos excesivos):

```xml
<active-response>
  <command>win_route-null-ipv4</command>
  <location>agent</location>
  <rules_id>100102</rules_id>
  <timeout>600</timeout>
</active-response>
```

## Cómo subir el repositorio

```bash
cd ~/istmo-soc
git add .
git commit -m "Agrega documentación del Reto 1"
git push
```
