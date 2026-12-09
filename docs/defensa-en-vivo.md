# Defensa en vivo — Reto 1 (20 min + preguntas individuales)

Estado: ⬜ Pendiente (semana de examen).

## Checklist de preparación

- [ ] Confirmar fecha/hora exacta de la defensa con el profesor.
- [ ] Todas las VM encendidas y estables antes de empezar (evitar correr Kali junto con las otras 3 si la RAM es ajustada).
- [ ] Tener el video de respaldo listo por si la demo en vivo falla.
- [ ] Repasar cada objetivo individualmente — la defensa incluye preguntas por integrante, no solo grupales.
- [ ] Tener a mano: dashboard de Wazuh abierto, `active-responses.log`, y la carpeta `C:\Expedientes` restaurada (no borrada) antes de empezar.
- [ ] Revisar las desviaciones conocidas para poder explicarlas si preguntan (ej. Ubuntu 22.04.5 en vez de 24.04).

## Preguntas que podrían hacer (por objetivo), con respuesta

### Objetivo 1: ¿por qué el controlador de dominio no aplica a este reto?

Porque el alcance del reto se definió explícitamente sin Active Directory: al equipo se le indicó que no era necesario, y el Windows se usa únicamente como host del agente Wazuh y del activo a proteger (los expedientes), no como controlador de dominio. Incluir un DC habría agregado una capa de infraestructura de identidad (autenticación, políticas de grupo centralizadas) que no aporta al objetivo real del reto: detectar precursores de ransomware sobre un servidor de archivos. Se documentó como "No aplica" en la matriz de criticidad para dejar claro que fue una decisión de alcance, no un olvido.

### Objetivo 2: ¿qué diferencia hay entre lo que ve Sysmon y lo que ve el FIM?

Son complementarios, no el mismo tipo de visibilidad:
- **Sysmon** registra eventos de comportamiento del sistema operativo en general: creación de procesos (con su línea de comandos completa), conexiones de red, carga de drivers/DLLs, etc. Responde a la pregunta "¿qué proceso hizo qué, y con qué comando?" — pero solo para los tipos de evento que Sysmon está configurado para capturar.
- **FIM (File Integrity Monitoring)** vigila una ruta específica (`C:\Expedientes`) y dispara ante cualquier creación, modificación, renombrado o eliminación de archivo ahí dentro, **sin importar qué proceso lo haya causado**. Responde a la pregunta "¿cambió algo en la carpeta que más me importa?"

En la práctica: Sysmon es la visibilidad amplia pero genérica sobre todo el sistema; FIM es la alarma estrecha pero garantizada sobre el activo crítico específico. Si un ataque usa una técnica que Sysmon no captura bien, FIM igual lo detecta porque vigila el resultado, no el método.

### Objetivo 3: ¿por qué 5 reglas y no solo las 3 mínimas? ¿Qué pasa si el atacante evita una de las técnicas?

Se diseñaron 5 porque cada una cubre una etapa distinta e independiente de la cadena de un ataque de ransomware (acceso → inhibición de recuperación → impacto), no porque "más reglas sea mejor" por sí solo. Esto significa que las reglas no dependen unas de otras para que el ataque se note: si el atacante ya tuviera credenciales válidas y se saltara la fuerza bruta (evitando disparar 100101/100102), el intento de borrar las instantáneas de volumen (100103) o el cambio masivo de archivos en la carpeta de expedientes (100104) igual se detectarían, porque son señales independientes de etapas posteriores de la cadena. El detalle completo de cada mapeo MITRE está en `justificacion-mitre.md`.

### Objetivo 4: ¿qué pasa si la IP bloqueada es la de un usuario legítimo (falso positivo)?

El bloqueo no es permanente: la respuesta activa (`route-null`) se configuró con un `timeout` de 600 segundos (10 minutos), después de los cuales el acceso se restaura automáticamente sin intervención manual. Además, la regla que dispara el bloqueo (100102) requiere 5 intentos fallidos de RDP en 60 segundos desde el mismo origen — un patrón que un usuario legítimo rara vez genera por error (serían 5 contraseñas equivocadas en un minuto). Si ocurriera, el analista también puede remover el bloqueo manualmente antes de que expire el timeout, y a futuro se podría agregar una lista blanca de IPs administrativas conocidas para excluirlas de esta regla.

### Objetivo 5: ¿el RTO medido (2.886 s) sería igual en producción? ¿Por qué no?

No sería igual. El RTO de 2.886 segundos se midió sobre un conjunto de prueba de pocos archivos pequeños, restaurados localmente con `Expand-Archive` en la misma máquina. En un entorno de producción real el volumen de datos sería mucho mayor (gigabytes en vez de kilobytes), probablemente habría que restaurar desde un almacenamiento de respaldo remoto (más latencia de red), y se sumarían pasos adicionales que el laboratorio no mide: validar la integridad de los datos restaurados, reiniciar servicios dependientes, y obtener aprobación antes de reconectar el servidor a la red. El número en sí no es extrapolable directamente, pero la **metodología** de medirlo con `Measure-Command` (o su equivalente en producción) sí es la misma y es la que se reutilizaría.
