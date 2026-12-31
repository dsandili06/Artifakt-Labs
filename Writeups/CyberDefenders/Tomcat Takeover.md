# 🔍 Tomcat Takeover Lab WriteUp – Network Forensics (CyberDefenders)

## 🧩 Escenario del Laboratorio

**Contexto**: El equipo del SOC detectó actividad sospechosa en un servidor web de la intranet de la empresa. Nos entregan un PCAP con el tráfico de red.

**Objetivo**: Analizar el PCAP con Wireshark para identificar accesos sospechosos a la administración del servidor web y ver si quedó comprometido.

**Herramientas**: Wireshark.

**Tácticas**: Reconnaissance | Execution | Persistence | Privilege Escalation | Credential Access | Discovery | Command and Control.

## 📋 Preguntas del Laboratorio & Respuestas

### 1. IP del atacante

**Q1.** Given the suspicious activity detected on the web server, the PCAP file reveals a series of requests across various ports, indicating potential scanning behavior. Can you identify the source IP address responsible for initiating these requests on our server?

Dado que se trata de un escaneo, damos por hecho que vamos a ver un gran volumen de paquetes provenientes de la IP maliciosa.

Nos vamos directamente a **Statistics** y luego a **Conversations** para ver el volumen de paquetes de cada IP en este PCAP. Encontramos así a nuestro claro candidato, **14.0.0.120**, con 19.607 paquetes.

<img width="1919" height="879" alt="Conversaciones IPv4 en Wireshark con 19.607 paquetes entre 14.0.0.120 y 10.0.0.112" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-conversaciones.webp" />

> **R:** `14.0.0.120`

### 2. País de origen

**Q2.** Based on the identified IP address associated with the attacker, can you identify the country from which the attacker's activities originated?

Acá basta con aplicar OSINT a la IP extraída. Al investigarla en **GeoIPLookup.io**, podemos ver que su origen se encuentra en el continente asiático, en **China**.

<img width="1120" height="766" alt="Resultado de GeoIPLookup.io para 14.0.0.120 con China como país" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-pais.webp" />

> **R:** `China`

### 3. Puerto del panel

**Q3.** From the PCAP file, multiple open ports were detected as a result of the attacker's active scan. Which of these ports provides access to the web server admin panel?

Lo más normal en estos casos es verificar los paquetes con los flags SYN y ACK de TCP. Con esto damos con los puertos que realmente tuvieron respuesta positiva al escaneo.  
Filtro utilizado:  
`tcp.flags.syn == 1 && tcp.flags.ack == 1`

Acá podemos ver que al escaneo respondieron los puertos 22, 8080 y 8009. Después, el servidor le sigue respondiendo al atacante desde el **8080**.

<img width="1911" height="878" alt="Paquetes SYN, ACK en Wireshark con las respuestas del servidor desde los puertos 22, 8080 y 8009" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-puertos.webp" />

> **R:** `8080`

### 4. Herramienta de enumeración

**Q4.** Following the discovery of open ports on our server, it appears that the attacker attempted to enumerate and uncover directories and files on our web server. Which tools can you identify from the analysis that assisted the attacker in this enumeration process?

Teniendo en cuenta que el atacante ya tiene noción de dónde consultar por archivos, vamos a filtrar por los GET provenientes de su IP.  
Filtro utilizado:  
`ip.src==14.0.0.120 && http.request.method==GET`

Con clickear en las primeras consultas, podemos ver en el **User-Agent** una herramienta conocida de enumeración de directorios, **gobuster**.

<img width="1914" height="879" alt="Petición GET del atacante con gobuster/3.6 en el User-Agent" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-gobuster.webp" />

> **R:** `gobuster`

### 5. Directorio del panel

**Q5.** After enumerating directories on our web server, the attacker made numerous requests to identify administrative interfaces. Which directory related to the admin panel did the attacker uncover? (Provide the path including the leading slash, e.g. /path)

Luego de un extenso ataque de enumeración, vemos que encontró un directorio relacionado al panel de administración del servidor. El servidor entregó el código de respuesta **302 (Found)**.

<img width="1916" height="878" alt="Peticiones GET a /manager en Wireshark con la respuesta 302 Found del servidor" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-manager.webp" />

> **R:** `/manager`

### 6. Credenciales del panel

**Q6.** After accessing the admin panel, the attacker brute-forced the login. What credentials did the attacker successfully use? (Provide them in username:password format)

Cuando encontró el panel, empezó a intentar loguearse con distintas credenciales. Después de varios intentos con respuesta `401 Unauthorized`, dio con las que le daban acceso directo al panel de administración.

Las vemos en el detalle del paquete en cuestión.

<img width="1913" height="881" alt="Intentos de acceso a /manager/html con respuesta 401 y el paquete con las credenciales admin:tomcat" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-credenciales.webp" />

> **R:** `admin:tomcat`

### 7. Archivo malicioso subido

**Q7.** Once inside the admin panel, the attacker attempted to upload a file with the intent of establishing a reverse shell. Can you identify the name of this malicious file from the captured data?

Acá simplemente filtramos por los POST.  
Filtro utilizado:  
`http.request.method==POST`

Encontramos un solo paquete, de la IP atacante. Si hacemos un **Follow TCP Stream**, podemos ver el nombre del archivo que se subió al servidor, con su respectiva extensión `.war`.

<img width="1914" height="878" alt="TCP Stream del POST a /manager/html/upload con el archivo JXQOZY.war" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-war.webp" />

> **R:** `JXQOZY.war`

### 8. Destino de la reverse shell

**Q8.** After the attacker established a reverse shell on our server, the payload connects back to the attacker's machine. From the analysis, what is the callback destination in IP:port format?

Después de que el atacante sube el payload al servidor, vemos cierta comunicación con su IP. Justo acá hacemos un **Follow TCP Stream** y podemos ver los comandos que ejecutó desde la reverse shell.

Vemos que crea un **cron** para generar persistencia en el sistema comprometido, que abre una reverse shell hacia su IP. La primera reverse shell sale por el puerto 80, y la del cron por el **443**.

<img width="1911" height="876" alt="TCP Stream de la reverse shell con el cron que se conecta a 14.0.0.120 por el puerto 443" src="https://dsandili06.github.io/investigations/tomcat-takeover/tomcat-takeover-cron.webp" />

> **R:** `14.0.0.120:443`

## 🔬 Herramientas Utilizadas

**Análisis de Red**

- **Wireshark**: Conversations, filtros, Follow TCP Stream
