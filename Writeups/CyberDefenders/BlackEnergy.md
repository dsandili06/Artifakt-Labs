# 🔍 BlackEnergy Lab WriteUp – Endpoint Forensics (CyberDefenders)

## 🧩 Escenario del Laboratorio

**Contexto**: Una multinacional sufrió un ciberataque en el que le robaron datos sensibles. El ataque usó una variante no vista antes del malware **BlackEnergy v2**. El equipo de seguridad consiguió un dump de memoria de la máquina infectada.

**Objetivo**: Analizar el dump para entender el alcance y el impacto del ataque.

**Herramientas**: Volatility 3.

**Tácticas**: Privilege Escalation | Stealth.

## 📋 Preguntas del Laboratorio & Respuestas

### 1. Perfil de Volatility

**Q1.** Which volatility profile would be best for this machine?

El perfil le indica a **Volatility 2** de qué Windows es el dump. En este caso usamos **Volatility 3**, que lo detecta solo. En las rutas de las preguntas 6 y 7 podemos ver `x86` (32 bits) y la versión `6.0.2600.5512`, donde 2600 es el build de **Windows XP**.

> **R:** `WinXPSP2x86`

### 2. Procesos activos

**Q2.** How many processes were running when the image was acquired?

Para ver los procesos activos al momento de la adquisición usamos `windows.pslist`.  
Comando utilizado:  
`vol -f (path al dump) windows.pslist`

En la salida hay 19 procesos **activos**. Los PID 528, 964, 1432, 1444, 1880 y 1960 tienen su respectivo `ExitTime`, por lo que ya estaban finalizados.

<img width="1397" height="577" alt="Salida de windows.pslist con los procesos del dump y sus horas de inicio y de salida" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-pslist.webp" />

> **R:** `19`

### 3. PID de cmd.exe

**Q3.** What is the process ID of cmd.exe?

En la misma salida podemos ver el proceso `cmd.exe` con el PID **1960**.

<img width="1392" height="440" alt="Fila de cmd.exe en windows.pslist con el PID 1960 y el PPID 964" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-cmd.webp" />

> **R:** `1960`

### 4. Proceso más sospechoso

**Q4.** What is the name of the most suspicious process?

Hay un ejecutable con un nombre medio obvio, `rootkit.exe`. Además es el proceso padre de `cmd.exe` (PPID 964).

<img width="1387" height="441" alt="Fila de rootkit.exe en windows.pslist con el PID 964" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-rootkit.webp" />

> **R:** `rootkit.exe`

### 5. Proceso con código inyectado

**Q5.** Which process shows the highest likelihood of code injection?

Para esto usamos nuestro querido plugin `windows.malfind`, que busca regiones de memoria con posible código inyectado.  
Comando utilizado:  
`vol -f (path al dump) windows.malfind`

Vemos que `svchost.exe` (PID **880**) tiene una región con permisos `PAGE_EXECUTE_READWRITE`, y sus primeros 2 bytes (`4d 5a`) son los magic numbers de un ejecutable de Windows (**MZ**).

<img width="1568" height="673" alt="Salida de malfind con la región 0x980000 de svchost.exe, que empieza con los bytes 4d 5a" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-malfind.webp" />

> **R:** `svchost.exe`

### 6. Archivo raro del proceso

**Q6.** There is an odd file referenced in the recent process. Provide the full path of that file.

Aplicamos el plugin `windows.handles` sobre el PID 880 y filtramos los de tipo `File`.  
Comando utilizado:  
`vol -f (path al dump) windows.handles --pid 880 | grep -w "File"`

Ahí encontramos `str.sys`, que no forma parte de los archivos habituales de Windows.

<img width="1568" height="373" alt="Handles de tipo File del PID 880 con la ruta de str.sys" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-handles.webp" />

> **R:** `C:\Windows\system32\drivers\str.sys`

### 7. DLL fuera de las listas

**Q7.** Which DLL mapped in the process identified earlier is absent from all three loader lists?

Para revisar las 3 listas del loader usamos el plugin `windows.ldrmodules` y filtramos por el PID 880.  
Comando utilizado:  
`vol -f (path al dump) windows.ldrmodules | grep -w "880"`

La DLL que figura en **False** en las tres es `msxml3r.dll`. Justo arriba también figura en False la dirección `0x980000`, sin ruta. Es la región inyectada de la pregunta 5.

<img width="1568" height="713" alt="Salida de ldrmodules del PID 880 con msxml3r.dll en False en las tres listas" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-ldrmodules.webp" />

> **R:** `msxml3r.dll`

### 8. Dirección base del PE inyectado

**Q8.** In that same process, what is the base address of the private executable memory region containing a suspected PE image?

Volvemos a la salida de `windows.malfind`. La región inyectada de `svchost.exe` arranca en la dirección `0x980000`.

<img width="1114" height="196" alt="Región de svchost.exe en malfind con la dirección base 0x980000 y el MZ header" src="https://dsandili06.github.io/investigations/blackenergy/blackenergy-direccion-base.webp" />

> **R:** `0x980000`

## 🔬 Herramientas Utilizadas

**Forense de Memoria**

- **Volatility 3**: pslist, malfind, handles, ldrmodules
