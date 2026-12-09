# Preguntas que podrían hacer (por objetivo), con respuesta

## Objetivo 1: ¿por qué el controlador de dominio no aplica a este reto?

Porque el alcance del reto se definió explícitamente sin Active Directory: al equipo se le indicó que no era necesario, y el Windows se usa únicamente como host del agente Wazuh y del activo a proteger (los expedientes), no como controlador de dominio. Incluir un DC habría agregado una capa de infraestructura de identidad (autenticación, políticas de grupo centralizadas) que no aporta al objetivo real del reto: detectar precursores de ransomware sobre un servidor de archivos. Se documentó como "No aplica" en la matriz de criticidad para dejar claro que fue una decisión de alcance, no un olvido.

## Objetivo 2: ¿qué diferencia hay entre lo que ve Sysmon y lo que ve el FIM?

Son complementarios, no el mismo tipo de visibilidad:

- **Sysmon** registra eventos de comportamiento del sistema operativo en general: creación de procesos (con su línea de comandos completa), conexiones de red, carga de drivers/DLLs, etc. Responde a la pregunta "¿qué proceso hizo qué, y con qué comando?" — pero solo para los tipos de evento que Sysmon está configurado para capturar.
- **FIM (File Integrity Monitoring)** vigila una ruta específica (`C:\Expedientes`) y dispara ante cualquier creación, modificación, renombrado o eliminación de archivo ahí dentro, **sin importar qué proceso lo haya causado**. Responde a la pregunta "¿cambió algo en la carpeta que más me importa?"

En la práctica: Sysmon es la visibilidad amplia pero genérica sobre todo el sistema; FIM es la alarma estrecha pero garantizada sobre el activo crítico.

## Objetivo 3: ¿por qué 5 reglas y no solo las 3 mínimas? ¿qué pasa si el atacante evita una técnica?

Cada regla cubre una etapa independiente de la cadena de ataque del ransomware (fuerza bruta inicial, inhibición de recuperación, cifrado de archivos, y comportamiento sospechoso de PowerShell). Que el atacante evite una técnica no anula la detección del resto, porque no dependen entre sí: si evade la fuerza bruta usando credenciales robadas, igual dispara la regla de `vssadmin` al intentar borrar las copias de sombra, o la de FIM al cifrar los expedientes. Es defensa en profundidad: más puntos de detección a lo largo de la cadena, no un solo punto de falla.

## Objetivo 4: ¿qué pasa si el IP bloqueada por la respuesta activa es un falso positivo?

El bloqueo con `route-null.exe` tiene un timeout de 600 segundos (10 minutos), así que se levanta automáticamente — no es permanente. Además, el umbral de la regla (5 intentos fallidos en 60 segundos) hace poco probable un falso positivo real en tráfico normal. Y si de todas formas ocurriera, el bloqueo se puede revertir manualmente antes de que expire el timeout.

## Objetivo 5: ¿el RTO medido sería el mismo en producción?

No necesariamente. El laboratorio midió un conjunto de datos pequeño en un entorno local con `Measure-Command`; en producción el RTO dependería del volumen real de datos, la latencia de red, y pasos adicionales de validación que no estaban en el laboratorio. La metodología de medición es reutilizable (se puede aplicar igual en producción), pero el número exacto (2.886 segundos) no es directamente extrapolable a un entorno real.
