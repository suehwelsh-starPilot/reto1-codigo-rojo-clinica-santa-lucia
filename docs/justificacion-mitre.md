# Justificación técnica — por qué cada regla corresponde a su técnica MITRE ATT&CK

Este documento explica el razonamiento detrás de cada regla de detección: qué comportamiento observa, por qué ese comportamiento corresponde a la técnica MITRE ATT&CK indicada, y en qué punto de la cadena de un ataque de ransomware se ubica.

## Cadena de ataque de un ransomware típico (resumen)

Un ransomware contra un servidor de archivos suele seguir esta secuencia: **(1)** obtener acceso a la máquina (credenciales robadas o fuerza bruta) → **(2)** eliminar o deshabilitar las copias de seguridad locales para que la víctima no pueda restaurar por su cuenta → **(3)** cifrar o destruir los archivos del objetivo. Las 5 reglas de este reto cubren justamente esos 3 momentos, con una regla adicional de refuerzo.

## Regla 100101 / 100102 — T1110 (Brute Force)

**Qué observa:** eventos de Windows Security ID 4625 (inicio de sesión fallido) sobre el servicio RDP. La regla 100101 dispara con un solo evento; la 100102 agrupa 5 eventos 4625 en una ventana de 60 segundos sobre la misma fuente.

**Por qué es T1110:** MITRE define Brute Force (T1110) como el intento de obtener acceso probando credenciales de forma repetida, sin conocerlas de antemano. Un solo 4625 puede ser un usuario que se equivocó de contraseña (no es un indicador fuerte por sí solo); **5 fallos en 60 segundos desde el mismo origen** ya no es un patrón humano normal — es la firma de una herramienta automatizada (en este caso, Hydra) probando credenciales en serie. Por eso la regla 100102 tiene nivel 10 (alto) y la 100101 nivel 5 (informativo): el valor real está en la correlación, no en el evento individual.

**Por qué importa para el reto:** es el primer eslabón de la cadena — si se detecta aquí, se puede contener el ataque antes de que el atacante llegue a tocar un solo archivo. Es también la regla que dispara la respuesta activa (Objetivo 4), porque es el punto más temprano donde bloquear tiene sentido sin arriesgar falsos positivos excesivos.

## Regla 100103 — T1490 (Inhibit System Recovery)

**Qué observa:** eventos de Sysmon (creación de proceso, Event ID 1) donde `image` es `vssadmin.exe` y `commandLine` contiene `delete shadows` o `resize shadowstorage`.

**Por qué es T1490:** MITRE describe T1490 como las acciones que un atacante toma para impedir que la víctima restaure el sistema por sus propios medios (eliminar copias de seguridad, deshabilitar la recuperación, etc.). `vssadmin delete shadows` elimina las instantáneas de volumen de Windows — el mecanismo nativo de "deshacer" de Windows. Ningún proceso administrativo legítimo de una clínica ejecuta este comando de forma rutinaria; su presencia es casi exclusivamente asociada a ransomware preparando el terreno antes de cifrar.

**Por qué el nivel es 12 (crítico, el más alto de las 5 reglas):** porque este paso es la señal de que el atacante ya tiene **ejecución de comandos en el sistema** (no solo intentos de acceso) y está a un paso de la etapa destructiva. Es la última ventana de oportunidad real para contener antes del daño irreversible a los expedientes.

## Regla 100104 — T1486 (Data Encrypted for Impact)

**Qué observa:** eventos de integridad de archivos (FIM, reglas base 550/553/554 de syscheck) sobre rutas que contienen "expedientes" — es decir, creación, modificación o renombrado de archivos dentro de la carpeta protegida.

**Por qué es T1486:** MITRE define T1486 como cifrar datos en los sistemas de la víctima para interrumpir la disponibilidad de los recursos. El indicador operativo de que "se está cifrando" no es ver el algoritmo de cifrado en sí (Wazuh no inspecciona el contenido de los archivos), sino observar el **efecto**: un volumen alto de archivos en la carpeta crítica cambiando de nombre o contenido en un lapso corto. Por eso la regla vigila la carpeta de expedientes específicamente — es el activo de criticidad máxima identificado en el Objetivo 1 — en vez de monitorear todo el disco.

**Relación con el Objetivo 1:** esta regla es la prueba de que la clasificación de activos (Objetivo 1) no fue un ejercicio aislado: el perímetro de vigilancia de FIM se definió directamente a partir de qué activo era más crítico.

## Regla 100105 — T1486 / comportamiento asociado a cifrado vía PowerShell

**Qué observa:** eventos de Sysmon donde la línea de comandos de PowerShell contiene referencias a la carpeta de expedientes junto con `FromBase64String`, `ToBase64String` o `Rename-Item`.

**Por qué se asocia a T1486:** un ransomware real rara vez usa un binario con el nombre "ransomware.exe"; muchas variantes (y el script de simulación de este reto) usan PowerShell para leer, codificar/cifrar y renombrar archivos sin depender de un ejecutable adicional. Esta regla busca ese patrón específico de "scripting como mecanismo de cifrado", complementando a la 100104 (que ve el resultado) con una señal más temprana (el comando que lo está causando).

**Nota de validación:** esta regla no se confirmó disparando en las pruebas — ejecutar los comandos sueltos en una consola interactiva de PowerShell no siempre genera un evento Sysmon ID 1 con el `commandLine` completo (eso ocurre de forma más confiable cuando el comando corre dentro de un script `.ps1` ejecutado como proceso nuevo). Se documenta aquí para que quede clara la lógica de diseño, aunque no forma parte de la evidencia validada del Objetivo 3 (que ya superaba el mínimo de 3 reglas con 100101-100104).

## Por qué 5 reglas y no solo las 3 mínimas

La ficha del reto pide un mínimo de 3 reglas. Se diseñaron 5 porque cada una cubre una etapa distinta e independiente de la cadena de ataque (acceso → inhibición de recuperación → impacto, más una señal temprana de impacto). Esto significa que, aunque un atacante evite o se salte una de las técnicas (por ejemplo, si ya tuviera credenciales válidas y no necesitara fuerza bruta), las reglas de las etapas siguientes igual lo detectarían — el diseño no depende de una sola regla como único punto de falla.
