# Manual técnico

## Configuración de Reverse Proxy IIS + ARR para integración con SAP Business One v10

**Service Layer** — Documentación de implementación paso a paso
Integración de sistema externo (Auto Venta) con SAP B1

Versión 2.0 — Junio 2026

---

## Tabla de contenidos

1. [Introducción](#1-introducción)
2. [Prerrequisitos](#2-prerrequisitos)
3. [Instalación de componentes](#3-instalación-de-componentes)
4. [Configuración de ARR](#4-configuración-de-arr)
5. [Certificado SSL del sitio](#5-certificado-ssl-del-sitio)
6. [Creación del sitio web](#6-creación-del-sitio-web)
7. [Configuración del web.config](#7-configuración-del-webconfig)
8. [Importar el certificado de SAP](#8-importar-el-certificado-de-sap)
9. [Configuración del subdominio](#9-configuración-del-subdominio)
10. [Firewall del DataCenter](#10-firewall-del-datacenter)
11. [Pruebas y verificación](#11-pruebas-y-verificación)
12. [Gestión de sesiones en Auto Venta](#12-gestión-de-sesiones-en-auto-venta)
13. [Seguridad y entrega](#13-seguridad-y-entrega)
14. [Solución de problemas comunes](#14-solución-de-problemas-comunes)
15. [Glosario de términos](#15-glosario-de-términos)

---

## 1. Introducción

### 1.1 Objetivo del manual

Este manual documenta el proceso completo de configuración de un servidor proxy reverso en IIS (Internet Information Services) usando los módulos Application Request Routing (ARR) y URL Rewrite, con el fin de permitir que un sistema externo denominado Auto Venta pueda consumir el Service Layer de SAP Business One versión 10 de forma controlada y segura a través del subdominio `autoventa.scanavini.com`.

El manual está pensado para un administrador de sistemas o desarrollador con conocimientos básicos en Windows Server y el uso de IIS o ARR, y cubre desde la instalación de los módulos hasta la verificación final de la integración.

### 1.2 Arquitectura objetivo

La solución implementada consta de los siguientes componentes:

- **Sistema Auto Venta:** cliente externo que consume datos de SAP.
- **Firewall del DataCenter:** restringe acceso solo a las IPs autorizadas de Auto Venta.
- **Servidor de facturación electrónica (HOST):** servidor Windows intermedio que actúa como proxy reverso.
- **Servidor SAP B1:** aloja el Service Layer en el puerto 50000.

El flujo de comunicación es:

```
Auto Venta (externo)
        │
        │ HTTPS → autoventa.scanavini.com:443
        ▼
Firewall DataCenter
   - Solo IPs de Auto Venta autorizadas
   - Solo Red Local Scanavini o con VPN fuera de ella
        │
        ▼
HOST - IIS + ARR (servidor de facturación)
   - Certificado SSL (OpenSSL o autofirmado)
   - Filtrado por IP (web.config)
   - Reglas de endpoints permitidos
   - Bloqueo de métodos HTTP no autorizados
        │
        │ HTTPS :50000 (red interna DataCenter)
        ▼
Service Layer SAP B1
        │
        ▼
     SAP B1
```

### 1.3 Beneficios de esta arquitectura

- **Seguridad multicapa:** firewall del DC + filtrado IP en IIS + endpoints restringidos.
- **Puerto 50000 oculto:** el Service Layer de SAP nunca queda expuesto a internet.
- **Control granular:** solo se permiten los endpoints estrictamente necesarios para Auto Venta.
- **Subdominio profesional:** Auto Venta accede vía `autoventa.scanavini.com`, sin conocer IPs internas.
- **Auditoría:** IIS registra todas las peticiones que recibe.
- **Mantenibilidad:** las reglas se pueden modificar en el `web.config` sin reiniciar SAP.
- **Aislamiento:** Auto Venta nunca conoce la IP real ni los detalles del servidor SAP.

---

## 2. Prerrequisitos

### 2.1 Software requerido

| Componente | Descripción | Estado |
|---|---|---|
| Windows Server | 2016/2019/2022 (o Windows 10/11 Pro para pruebas) | Requerido |
| IIS | Rol Web Server habilitado | Requerido |
| URL Rewrite Module 2.1 | Módulo de reescritura de URLs | Requerido |
| Application Request Routing 3.0 | Módulo de proxy reverso | Requerido |
| IP Security Module | Para filtrado por IP de Auto Venta | Requerido |
| OpenSSL (vía Git) | Para generar certificados SSL con CA propia | Recomendado |
| Certificado SSL | CA propia (OpenSSL) o autofirmado (IIS) | Requerido |

### 2.2 Información necesaria antes de empezar

Antes de iniciar la configuración, asegurarse siempre de tener a la mano:

- Hostname o IP del servidor SAP B1 dentro del datacenter.
- Credenciales de un usuario SAP con permisos limitados (solo ventas y clientes).
- Nombre de la base de datos SAP a la que conectarse (CompanyDB).
- Lista de IPs públicas desde donde se conectará Auto Venta.
- Lista de endpoints del Service Layer que Auto Venta necesita consumir.
- Subdominio asignado por el proveedor del DataCenter (ej: `autoventa.scanavini.com`).

> **ℹ Información importante:** Los módulos ARR y URL Rewrite se descargan gratuitamente desde el sitio oficial de IIS en iis.net. Pueden instalarse mediante el Web Platform Installer o descargando directamente los archivos `.msi`.

---

## 3. Instalación de componentes

### 3.1 Instalar IIS

Si el servidor no tiene IIS instalado, ejecute los siguientes comandos en PowerShell como Administrador:

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
Install-WindowsFeature -Name Web-Http-Redirect
Install-WindowsFeature -Name Web-Http-Logging
Install-WindowsFeature -Name Web-Request-Monitor
Install-WindowsFeature -Name Web-IP-Security
```

Explicación de cada comando:

- **Install-WindowsFeature Web-Server:** instala el rol principal de IIS junto con las herramientas de administración.
- **Web-Http-Redirect:** permite redirecciones HTTP necesarias para algunas reglas.
- **Web-Http-Logging:** habilita los logs de acceso, esenciales para auditoría.
- **Web-Request-Monitor:** permite monitorear las peticiones entrantes en tiempo real.
- **Web-IP-Security:** habilita el módulo de filtrado por IP (ipSecurity en web.config).

### 3.2 Descargar ARR y URL Rewrite

Hay dos formas de instalar estos módulos:

#### Opción A: Descarga directa desde el navegador

Ingrese al sitio oficial de IIS y descargue los archivos `.msi`:

- Application Request Routing 3.0 (`requestRouter_amd64.msi`)
- URL Rewrite Module 2.1 (`rewrite_amd64_en-US.msi`)

Ejecute primero URL Rewrite y luego ARR (en ese orden, ya que ARR depende de URL Rewrite).

#### Opción B: Instalación silenciosa por PowerShell

```powershell
$arr = "https://download.microsoft.com/download/E/9/8/E9849D6A-020E-47E4-9FD0-A023E99B54EB/requestRouter_amd64.msi"
$rw  = "https://download.microsoft.com/download/1/2/8/128E2E22-C1B9-44A4-BE2A-5859ED1D4592/rewrite_amd64_en-US.msi"

Invoke-WebRequest $arr -OutFile "$env:TEMP\arr.msi"
Invoke-WebRequest $rw  -OutFile "$env:TEMP\rewrite.msi"

Start-Process msiexec "/i $env:TEMP\rewrite.msi /quiet" -Wait
Start-Process msiexec "/i $env:TEMP\arr.msi /quiet" -Wait
```

> **⚠ Atención:** Después de instalar los módulos, ejecute `iisreset` en cmd como Administrador para que IIS reconozca los nuevos componentes.

### 3.3 Verificar la instalación

Para confirmar que los módulos quedaron correctamente instalados y registrados en IIS:

```powershell
# Verificar URL Rewrite
Get-WebGlobalModule | Where-Object { $_.Name -like "*rewrite*" }

# Verificar ARR
Get-WebGlobalModule | Where-Object { $_.Name -like "*routing*" }
```

La respuesta esperada debe mostrar:

```
Name                          Image
----                          -----
RewriteModule                 %SystemRoot%\system32\inetsrv\rewrite.dll
ApplicationRequestRouting     %ProgramFiles%\IIS\Application Request Routing\requestRouter.dll
```

> **ℹ Nota:** Si los módulos aparecen en este comando pero no se ven en IIS Manager, asegúrese de hacer clic en el nodo raíz del servidor (no en un sitio específico). Los íconos de ARR y URL Rewrite solo aparecen a nivel de servidor en la sección IIS del panel central.

### 3.4 Instalación de OpenSSL a través de Git

OpenSSL es necesario para generar certificados SSL con CA propia (ver capítulo 5, Opción B). Si se opta por certificado autofirmado de IIS, este paso puede omitirse.

1. Instalar Git desde la web oficial: https://git-scm.com/install/windows

2. Ejecuta el instalador. En las opciones del wizard:
```
1. Licencia                    → Next
2. Carpeta de instalación      → dejar default (C:\Program Files\Git)
3. Componentes                 → dejar default → Next
4. Editor por defecto          → cualquiera → Next
5. PATH environment            → seleccionar:
   "Git from the command line and also from 3rd-party software"
6. SSH executable              → Use bundled OpenSSH → Next
7. HTTPS transport backend     → Use the OpenSSL library → Next
8. Resto de opciones           → dejar default → Next → Install
```

> **ℹ Nota:** Lo importante es el paso 5 (agrega Git y OpenSSL al PATH del sistema) y el paso 7 (incluye OpenSSL).

3. Agregar OpenSSL al PATH del sistema:

```powershell
$gitSSL = "C:\Program Files\Git\usr\bin"
[Environment]::SetEnvironmentVariable(
  "Path",
  "$([Environment]::GetEnvironmentVariable('Path', 'Machine'));$gitSSL",
  "Machine"
)
```

4. Cerrar y abrir PowerShell de nuevo y verificar:

```powershell
# Verificar Git
git --version
# Respuesta esperada: git version 2.54.0.windows.1

# Verificar OpenSSL
openssl version
# Respuesta esperada: OpenSSL 3.5.6 7 Apr 2026
```

---

## 4. Configuración de ARR

### 4.1 Habilitar el modo Proxy

Por defecto, ARR no funciona como proxy. Hay que habilitarlo explícitamente. Esto puede hacerse de dos formas:

#### Desde IIS Manager

1. Abrir IIS Manager y hacer clic en el nodo raíz del servidor.
2. Hacer doble clic en el ícono "Application Request Routing Cache" en el panel central.
3. En el panel derecho de Acciones, marcar la opción "Enable proxy".
4. Hacer clic en "Aplicar".

#### Desde PowerShell

```powershell
Set-WebConfigurationProperty `
  -PSPath 'MACHINE/WEBROOT/APPHOST' `
  -Filter "system.webServer/proxy" `
  -Name "enabled" `
  -Value "True"

iisreset
```

### 4.2 Ajustes del formulario ARR

Dentro del formulario de ARR (al hacer doble clic en el ícono), se recomienda configurar los siguientes valores:

| Campo | Valor recomendado | Descripción |
|---|---|---|
| Enable proxy | Marcado | Habilita el modo proxy reverso |
| HTTP version | Pass through | Pasa la versión HTTP tal cual |
| Keep alive | Marcado | Mantiene conexiones persistentes |
| Time-out | 60 segundos | Tiempo máximo de espera al backend |
| Reverse rewrite host | Marcado | Reescribe el host en respuestas |
| Use URL Rewrite | Desmarcado | Se manejará por web.config |
| Enable SSL offloading | Marcado | Permite manejar SSL en IIS |

> **⚠ Aviso común:** Si al aplicar la configuración aparece un mensaje indicando que "reverse proxy value cannot be empty", simplemente desmarque la opción "Use URL Rewrite to inspect incoming requests". Las reglas se definirán en el `web.config` del sitio, lo cual da mayor control.

---

## 5. Certificado SSL del sitio

El sitio necesita un certificado SSL para que Auto Venta se conecte por HTTPS. Existen dos opciones según el nivel de profesionalismo y control deseado.

### 5.1 Comparativa de opciones

| Aspecto | Opción A: Autofirmado IIS | Opción B: CA propia con OpenSSL |
|---|---|---|
| Complejidad | Baja (3 clics en IIS) | Media (comandos OpenSSL) |
| Duración | 1 año por defecto | Configurable (hasta 10 años) |
| Advertencias SSL en Auto Venta | Sí, siempre | No (si importan la CA) |
| Profesionalismo | Bajo | Alto |
| Renovación futura | Reemplazar todo | Solo emitir nuevo, misma CA |
| Múltiples certificados futuros | Cada uno por separado | Todos firmados por la misma CA |
| Costo | $0 | $0 |
| Requiere OpenSSL | No | Sí |

### 5.2 Opción A: Certificado autofirmado desde IIS

Esta es la opción más rápida para entornos de prueba o cuando Auto Venta acepta desactivar la verificación SSL en su cliente.

#### Crear el certificado

Desde IIS Manager:

1. Hacer clic en el nodo raíz del servidor.
2. Doble clic en "Certificados de servidor".
3. En el panel derecho clic en "Crear certificado autofirmado".
4. Asignar como nombre descriptivo: `AutoVentaProxy`.
5. Seleccionar el almacén: "Hospedaje web personal".
6. Hacer clic en Aceptar.

#### Limitaciones del autofirmado

- El certificado se emite con el nombre genérico `AutoVentaProxy`, no con el subdominio.
- Auto Venta verá advertencias SSL al conectarse.
- Su equipo de desarrollo deberá desactivar la verificación SSL en su cliente HTTP.

#### Cómo desactiva Auto Venta la verificación SSL

Dependiendo del lenguaje de programación que usen:

**Node.js:**
```javascript
process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0';
```

**C# / .NET:**
```csharp
ServicePointManager.ServerCertificateValidationCallback =
  (sender, cert, chain, errors) => true;
```

**Python:**
```python
import requests
requests.get(url, verify=False)
```

**Postman:**
```
Settings > General > SSL certificate verification > OFF
```

### 5.3 Opción B: CA propia con OpenSSL (recomendada)

Esta opción crea una **Autoridad Certificadora (CA) propia** y emite un certificado firmado por ella para el subdominio `autoventa.scanavini.com`. Si Auto Venta agrega la CA a su almacén de confianza, no verán advertencias SSL.

> **Prerrequisito:** OpenSSL debe estar instalado (ver sección 3.4).

#### Paso 1: Crear carpeta de trabajo

```powershell
New-Item -Path "C:\certs" -ItemType Directory -Force
Set-Location C:\certs
```

#### Paso 2: Crear la CA raíz (válida 10 años)

```powershell
# Generar clave privada de la CA
openssl genrsa -out ca-key.pem 4096

# Crear certificado de la CA
openssl req -new -x509 -days 3650 -key ca-key.pem -out ca-cert.pem -subj "/C=CL/O=Scanavini/CN=Scanavini Root CA"
```

#### Paso 3: Crear archivo de configuración del certificado

```powershell
Set-Content -Path "C:\certs\cert.conf" -Encoding ASCII -Value @"
[req]
default_bits = 2048
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[dn]
C = CL
O = Scanavini
CN = autoventa.scanavini.com

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = autoventa.scanavini.com
"@
```

#### Paso 4: Crear la clave privada y solicitud (CSR)

```powershell
openssl genrsa -out server-key.pem 2048
openssl req -new -key server-key.pem -out server.csr -config cert.conf
```

#### Paso 5: Crear archivo de extensiones

```powershell
Set-Content -Path "C:\certs\cert-ext.conf" -Encoding ASCII -Value @"
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = autoventa.scanavini.com
"@
```

#### Paso 6: Firmar el certificado con la CA (válido 5 años)

```powershell
openssl x509 -req -in server.csr -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -days 1825 -sha256 -extfile cert-ext.conf
```

#### Paso 7: Convertir a formato PFX para IIS

```powershell
openssl pkcs12 -export -out autoventa-cert.pfx -inkey server-key.pem -in server-cert.pem -certfile ca-cert.pem
```

Se solicitará una contraseña. Escribir una segura y **recordarla** — se necesita en el siguiente paso.

#### Paso 8: Importar en Windows

```powershell
# Importar la CA como confiable en el servidor
Import-Certificate -FilePath "C:\certs\ca-cert.pem" -CertStoreLocation "Cert:\LocalMachine\Root"

# Importar el certificado del servidor (solicita la contraseña del paso 7)
$pass = Read-Host "Contraseña del PFX" -AsSecureString
Import-PfxCertificate -FilePath "C:\certs\autoventa-cert.pfx" -CertStoreLocation "Cert:\LocalMachine\My" -Password $pass
```

#### Archivos generados — qué guardar y qué proteger

```
C:\certs\
  ├── ca-key.pem          ← SECRETO - nunca compartir (clave privada de la CA)
  ├── ca-cert.pem         ← ENTREGAR a Auto Venta para que confíen en la CA
  ├── server-key.pem      ← SECRETO - nunca compartir (clave privada del servidor)
  ├── server-cert.pem     ← Certificado del servidor (referencia)
  ├── autoventa-cert.pfx  ← Backup del certificado para reimportar en IIS
  ├── cert.conf           ← Configuración del certificado (referencia)
  └── cert-ext.conf       ← Extensiones del certificado (referencia)
```

#### Cómo configura Auto Venta la confianza en la CA

Se les entrega el archivo `ca-cert.pem` y lo agregan a su almacén de confianza:

**En Windows (sus servidores):**
```powershell
Import-Certificate -FilePath "ca-cert.pem" -CertStoreLocation "Cert:\LocalMachine\Root"
```

**En Linux (sus servidores):**
```bash
sudo cp ca-cert.pem /usr/local/share/ca-certificates/scanavini-ca.crt
sudo update-ca-certificates
```

**En Node.js (sin tocar el SO):**
```javascript
const https = require('https');
const fs = require('fs');
const agent = new https.Agent({ ca: fs.readFileSync('ca-cert.pem') });
axios.get(url, { httpsAgent: agent });
```

**En Postman:**
```
Settings > Certificates > CA Certificates > ON > PEM file: ca-cert.pem
```

---

## 6. Creación del sitio web

### 6.1 Crear la carpeta física del sitio

Antes de crear el sitio en IIS, se debe crear la carpeta donde residirá el `web.config`. Ejecutar en PowerShell como Administrador:

```powershell
New-Item -Path "C:\inetpub\autoventa-proxy" -ItemType Directory -Force
```

### 6.2 Crear el sitio web en IIS

Desde IIS Manager:

1. Clic derecho sobre "Sitios" en el panel izquierdo.
2. Seleccionar "Agregar sitio web".

Llenar el formulario con estos valores:

| Campo | Valor |
|---|---|
| Nombre del sitio | AutoVentaProxy |
| Grupo de aplicaciones | DefaultAppPool |
| Ruta física | C:\inetpub\autoventa-proxy |
| Tipo | https |
| Dirección IP | Todas las no asignadas |
| Puerto | 443 |
| Nombre de host | autoventa.scanavini.com |
| Certificado SSL | autoventa.scanavini.com (OpenSSL) o AutoVentaProxy (autofirmado) |

### 6.3 Verificar que el sitio está corriendo

Ejecutar en PowerShell:

```powershell
Get-Website -Name "AutoVentaProxy"
```

La salida esperada debe mostrar el estado "Started" y el binding con el subdominio:

```
Name             ID   State      Physical Path                  Bindings
----             --   -----      -------------                  --------
AutoVentaProxy   2    Started    C:\inetpub\autoventa-proxy     https *:443:autoventa.scanavini.com sslFlags=0
```

> **⚠ Importante:** Si el puerto 443 ya está ocupado por otro sitio (por ejemplo el Default Web Site), puede usarse el puerto 8443 alternativamente. Verificar con: `netstat -ano | findstr "LISTENING" | findstr ":443"`

### 6.4 Asignar certificado al binding (si se creó por separado)

Si el certificado se creó después del sitio, o se necesita reasignar:

```powershell
# Buscar el certificado
$cert = Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.Subject -like "*autoventa.scanavini.com*" } |
  Select-Object -First 1

# Asignar al binding
$binding = Get-WebBinding -Name "AutoVentaProxy" -Protocol "https" -HostHeader "autoventa.scanavini.com"
$binding.RemoveSslCertificate()
$binding.AddSslCertificate($cert.Thumbprint, "My")

iisreset
```

---

## 7. Configuración del web.config

### 7.1 Concepto general

El archivo `web.config` es el corazón de la configuración del proxy. Define qué endpoints de SAP están permitidos para Auto Venta, hacia dónde se redirigen las peticiones, qué IPs pueden acceder y los headers de seguridad.

Su ubicación debe ser exactamente: `C:\inetpub\autoventa-proxy\web.config`

### 7.2 Estructura del archivo

El `web.config` se compone de las siguientes secciones principales:

- **rewrite/rules:** reglas que determinan qué peticiones se permiten y hacia dónde se reenvían, incluyendo el bloqueo de métodos HTTP no autorizados.
- **outboundRules:** modifican las respuestas que vienen de SAP antes de devolverlas al cliente.
- **httpProtocol/customHeaders:** agregan headers de seguridad a las respuestas.
- **security/requestFiltering:** limita el tamaño máximo de peticiones.
- **security/ipSecurity:** lista de IPs autorizadas a conectarse.
- **proxy:** configuración específica de ARR para el backend SAP.

### 7.3 web.config completo

A continuación se presenta el archivo completo con todas las protecciones y reglas. Reemplace `WIN-BBRFLMARMSS` por el hostname de su servidor SAP, y las IPs de ejemplo por las reales de Auto Venta:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>

    <rewrite>
      <rules>

        <!-- Bloquear métodos no permitidos con 405 - solo se acepta GET y POST -->
        <rule name="Block Unsupported Methods" stopProcessing="true">
          <match url=".*" />
          <conditions>
            <add input="{REQUEST_METHOD}" pattern="^(PATCH|DELETE|PUT|HEAD|OPTIONS)$" />
          </conditions>
          <action type="CustomResponse"
            statusCode="405"
            statusReason="Method Not Allowed"
            statusDescription="HTTP method not allowed for this integration" />
        </rule>

        <rule name="Allow Login" stopProcessing="true">
          <match url="^b1s/v1/Login$" />
          <action type="Rewrite"
            url="https://WIN-BBRFLMARMSS:50000/b1s/v1/Login" />
        </rule>

        <rule name="Allow Logout" stopProcessing="true">
          <match url="^b1s/v1/Logout$" />
          <action type="Rewrite"
            url="https://WIN-BBRFLMARMSS:50000/b1s/v1/Logout" />
        </rule>

        <rule name="Allow SAP Endpoints" stopProcessing="true">
          <match url="^b1s/v1/(Orders|Invoices|BusinessPartners|Items|PriceLists|ItemWarehouseInfo)(.*)" />
          <action type="Rewrite"
            url="https://WIN-BBRFLMARMSS:50000/b1s/v1/{R:1}{R:2}"
            appendQueryString="true" />
        </rule>

        <rule name="Block Everything Else" stopProcessing="true">
          <match url=".*" />
          <action type="CustomResponse"
            statusCode="403"
            statusReason="Forbidden"
            statusDescription="Endpoint not allowed" />
        </rule>

      </rules>

      <outboundRules>
        <rule name="Remove Server Header">
          <match serverVariable="RESPONSE_SERVER" pattern=".*" />
          <action type="Rewrite" value="WebServer" />
        </rule>
      </outboundRules>
    </rewrite>

    <httpProtocol>
      <customHeaders>
        <remove name="X-Powered-By" />
        <add name="X-Content-Type-Options" value="nosniff" />
        <add name="X-Frame-Options" value="DENY" />
        <add name="Strict-Transport-Security" value="max-age=31536000" />
      </customHeaders>
    </httpProtocol>

    <security>
      <requestFiltering>
        <verbs allowUnlisted="true" />
        <requestLimits maxAllowedContentLength="2097152" />
      </requestFiltering>

      <!-- Filtrado de IP - solo Auto Venta puede conectarse -->
      <!-- allowUnlisted="false" bloquea TODAS las IPs que no estén en la lista -->
      <ipSecurity allowUnlisted="false" denyAction="Forbidden">

        <!-- Lista de IPs de Auto Venta -->
        <add ipAddress="200.100.XX.XX" allowed="true" />
        <add ipAddress="200.100.XX.XY" allowed="true" />

        <!-- Subred interna del datacenter -->
        <add ipAddress="192.168.8.0" subnetMask="255.255.255.0" allowed="true" />

        <!-- Localhost para pruebas desde el servidor mismo -->
        <add ipAddress="127.0.0.1" allowed="true" />

      </ipSecurity>
    </security>

    <proxy
      enabled="true"
      preserveHostHeader="false"
      reverseRewriteHostInResponseHeaders="false"
      sslFlags="SslNegotiateCert" />

  </system.webServer>
</configuration>
```

### 7.4 Explicación de cada regla

#### Regla 1: Block Unsupported Methods

Bloquea los métodos HTTP que Auto Venta no necesita (PATCH, DELETE, PUT, HEAD, OPTIONS) con un error `405 Method Not Allowed`. Esta regla debe ser siempre la primera para que se evalúe antes que cualquier otra.

#### Regla 2: Allow Login

Permite que las peticiones a `/b1s/v1/Login` sean reenviadas al Service Layer de SAP. El patrón `^b1s/v1/Login$` debe coincidir exactamente con esa ruta.

#### Regla 3: Allow Logout

Idéntica a la anterior pero para cerrar sesiones.

#### Regla 4: Allow SAP Endpoints

Permite los endpoints de negocio. Los grupos en el patrón pueden ajustarse según las necesidades de Auto Venta. Los marcadores `{R:1}` y `{R:2}` capturan respectivamente el nombre del endpoint y el resto de la URL (parámetros, IDs, query strings).

#### Regla 5: Block Everything Else

Esta regla actúa como red de seguridad: cualquier petición que no haya sido capturada por las reglas anteriores devuelve un error 403 Forbidden. Es fundamental que esta regla siempre sea la última.

#### Outbound Rule: Remove Server Header

Reescribe el header "Server" de la respuesta para ocultar que el backend es SAP, evitando dar pistas sobre la infraestructura.

#### ipSecurity

Bloquea cualquier IP que no esté explícitamente en la lista. El atributo `allowUnlisted="false"` es clave: invierte la lógica para que solo lo listado sea permitido. Si la PC de administración tiene IP dinámica, se puede habilitar la subred interna completa con `subnetMask`.

#### Proxy con sslFlags="SslNegotiateCert"

Indica a ARR que negocie con certificados SSL del backend, lo cual es necesario porque SAP usa por defecto un certificado autofirmado.

#### Códigos de respuesta HTTP del proxy

| Situación | Código | Significado para Auto Venta |
|---|---|---|
| Endpoint y método válidos | 200/201 | OK, respuesta de SAP |
| Endpoint válido, método no permitido | 405 | "ese método HTTP no se soporta" |
| Endpoint no permitido | 403 | "no tienes acceso a ese recurso" |
| IP no autorizada | 403 | Bloqueado por ipSecurity |

> **⚠ Importante:** Guardar el archivo con codificación UTF-8 sin BOM. En Bloc de notas: Archivo > Guardar como > Tipo: Todos los archivos > Codificación: UTF-8.

---

## 8. Importar el certificado de SAP

### 8.1 Por qué es necesario

Cuando ARR intenta conectarse al Service Layer de SAP por HTTPS, valida el certificado del backend. Como SAP usa un certificado autofirmado, ARR lo rechaza por defecto y devuelve un error 502.3 Bad Gateway con código `0x80072f8f`.

La solución es importar el certificado de SAP en el almacén de Autoridades Confiables del servidor de facturación. Así Windows lo considera válido y ARR ya no lo rechaza.

### 8.2 Script de importación

Ejecutar en PowerShell como Administrador. Reemplazar `WIN-BBRFLMARMSS` por el hostname real del servidor SAP:

```powershell
# Paso 1: Descargar el certificado de SAP
$webRequest = [Net.WebRequest]::Create("https://WIN-BBRFLMARMSS:50000")
$webRequest.ServerCertificateValidationCallback = { $true }
try { $webRequest.GetResponse().Dispose() } catch {}

$cert = [Security.Cryptography.X509Certificates.X509Certificate2](
  $webRequest.ServicePoint.Certificate
)

# Paso 2: Guardar el certificado en un archivo
New-Item -Path "C:\temp" -ItemType Directory -Force
[System.IO.File]::WriteAllBytes(
  "C:\temp\sap-cert.cer",
  $cert.Export([Security.Cryptography.X509Certificates.X509ContentType]::Cert)
)

# Paso 3: Importar en los tres almacenes
Import-Certificate -FilePath "C:\temp\sap-cert.cer" `
  -CertStoreLocation "Cert:\LocalMachine\Root"

Import-Certificate -FilePath "C:\temp\sap-cert.cer" `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"

Import-Certificate -FilePath "C:\temp\sap-cert.cer" `
  -CertStoreLocation "Cert:\LocalMachine\CA"
```

### 8.3 Verificar la importación

```powershell
Get-ChildItem Cert:\LocalMachine\Root |
  Where-Object { $_.Subject -like "*WIN-BBRFLMARMSS*" } |
  Select-Object Subject, Thumbprint, NotAfter
```

Debe devolver el certificado importado con su Subject, Thumbprint y fecha de expiración. Si la respuesta está vacía, la importación falló y debe repetirse.

Después de importar, reiniciar IIS:

```powershell
iisreset
```

### 8.4 Script de monitoreo automático del certificado SAP

Para entornos de producción, se recomienda programar un script que verifique periódicamente si el certificado de SAP cambió o está por expirar. El script completo se encuentra en el archivo adjunto `actualizar-cert-sap.ps1`.

El script verifica periódicamente el certificado SSL del Service Layer de SAP y actúa según corresponda:

- Si el certificado **no cambió** y está vigente → registra en log y termina.
- Si el certificado **está por expirar** (menos de 60 días) → alerta vía log y opcionalmente email.
- Si el certificado **ya expiró** → alerta crítica.
- Si el certificado **cambió** (nuevo thumbprint) → lo reimporta automáticamente y reinicia IIS.

Todo queda registrado en `C:\temp\cert-sap-log.txt` con timestamp.

#### Programar como tarea automática

Ejecutar UNA SOLA VEZ en PowerShell como Administrador:

```powershell
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-ExecutionPolicy Bypass -NoProfile -File C:\scripts\actualizar-cert-sap.ps1"

$trigger = New-ScheduledTaskTrigger `
    -Weekly `
    -DaysOfWeek Sunday `
    -At "3:00AM"

$settings = New-ScheduledTaskSettingsSet `
    -StartWhenAvailable `
    -RunOnlyIfNetworkAvailable `
    -ExecutionTimeLimit (New-TimeSpan -Minutes 10)

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

Register-ScheduledTask `
    -TaskName "SAP-Cert-Monitor" `
    -Description "Monitorea y actualiza el certificado SSL del Service Layer SAP" `
    -Action $action `
    -Trigger $trigger `
    -Settings $settings `
    -Principal $principal
```

#### Comandos útiles para la tarea programada

```powershell
# Verificar que la tarea fue creada
Get-ScheduledTask -TaskName "SAP-Cert-Monitor"

# Ejecutar manualmente (sin esperar al domingo)
Start-ScheduledTask -TaskName "SAP-Cert-Monitor"

# Ver el log del script
Get-Content C:\temp\cert-sap-log.txt -Tail 50

# Eliminar la tarea si es necesario
Unregister-ScheduledTask -TaskName "SAP-Cert-Monitor" -Confirm:$false
```

---

## 9. Configuración del subdominio

### 9.1 Solicitar el subdominio al proveedor del DataCenter

El proveedor del DataCenter debe configurar un registro DNS que apunte el subdominio a la IP pública del servidor de facturación:

```
Tipo:   A
Nombre: autoventa.scanavini.com
Valor:  152.XXX.XXX.XXX (IP pública asignada por el DC)
```

### 9.2 Verificar la resolución DNS

Una vez configurado el DNS, verificar que resuelve correctamente:

```powershell
nslookup autoventa.scanavini.com
```

Respuesta esperada:

```
Nombre: autoventa.scanavini.com
Address: 152.XXX.XXX.XXX
```

### 9.3 Configurar archivo hosts en el servidor

Si el servidor de facturación no puede acceder a su propia IP pública (problema de hairpin NAT, común en DataCenters), agregar una entrada en el archivo hosts para pruebas locales:

```powershell
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" `
  -Value "`n127.0.0.1`tautoventa.scanavini.com"
```

Esto permite probar el sitio desde el propio servidor usando `https://autoventa.scanavini.com/...` sin depender del DNS externo.

### 9.4 Actualizar el binding del sitio en IIS

Si el sitio fue creado inicialmente sin hostname, actualizar el binding para que responda al subdominio:

```powershell
# Eliminar binding actual
Remove-WebBinding -Name "AutoVentaProxy" -Protocol "https" -Port 443

# Crear nuevo binding con el subdominio
New-WebBinding -Name "AutoVentaProxy" `
  -Protocol "https" `
  -Port 443 `
  -HostHeader "autoventa.scanavini.com"

# Asignar el certificado SSL
$cert = Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.Subject -like "*autoventa.scanavini.com*" } |
  Select-Object -First 1

$binding = Get-WebBinding -Name "AutoVentaProxy" `
  -Protocol "https" `
  -HostHeader "autoventa.scanavini.com"

$binding.AddSslCertificate($cert.Thumbprint, "My")

iisreset
```

---

## 10. Firewall del DataCenter

### 10.1 Configuración por parte del proveedor del DC

El acceso al servidor de facturación está controlado a nivel del firewall del DataCenter. El proveedor del DC configura reglas para permitir únicamente las IPs autorizadas de Auto Venta.

Solicitar al proveedor del DC:

```
1. Regla de firewall:
   Origen:  IPs públicas de Auto Venta (proporcionadas por ellos)
   Destino: IP pública 152.XXX.XXX.XXX (servidor de facturación)
   Puerto:  443 TCP
   Acción:  Permitir

2. NAT / Port Forwarding:
   IP pública: 152.XXX.XXX.XXX
   Puerto público: 443 TCP
   IP privada destino: 192.168.X.X (servidor de facturación)
   Puerto privado destino: 443 TCP
```

### 10.2 Verificar el firewall de Windows del servidor

Asegurarse de que el firewall de Windows también permite el tráfico en el puerto 443:

```powershell
# Verificar si existe regla para el puerto 443
Get-NetFirewallRule -Direction Inbound |
  Where-Object { $_.DisplayName -like "*443*" -or $_.DisplayName -like "*HTTPS*" } |
  Select-Object DisplayName, Enabled, Action

# Si no existe, crearla
New-NetFirewallRule `
  -DisplayName "AutoVentaProxy HTTPS 443" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 443 `
  -Action Allow `
  -Enabled True
```

### 10.3 Seguridad multicapa resultante

```
Capa 1 — Firewall del DataCenter
   Solo las IPs de Auto Venta llegan al servidor

Capa 2 — ipSecurity en web.config
   Segundo filtrado por IP dentro de IIS

Capa 3 — Reglas de endpoints en web.config
   Solo los endpoints autorizados pasan a SAP

Capa 4 — Bloqueo de métodos HTTP
   Solo GET y POST permitidos (405 para el resto)

Capa 5 — Usuario SAP limitado
   Aún si todo lo anterior falla, el usuario solo tiene
   permisos de ventas y clientes en SAP
```

### 10.4 Acceso VPN para administración

El acceso al servidor de facturación para administración y mantenimiento se realiza exclusivamente a través de la VPN proporcionada por el proveedor del DataCenter. Esta VPN asigna una IP dentro de la red privada del DC, lo que permite acceder a los recursos internos.

---

## 11. Pruebas y verificación

### 11.1 Preparación para PowerShell 5

Si el servidor usa PowerShell 5 (versión incluida con Windows), el parámetro `-SkipCertificateCheck` no existe. Para que las pruebas funcionen, ejecutar primero este bloque una sola vez por sesión:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
add-type @"
  using System.Net;
  using System.Security.Cryptography.X509Certificates;
  public class TrustAllCertsPolicy : ICertificatePolicy {
    public bool CheckValidationResult(
      ServicePoint srvPoint, X509Certificate certificate,
      WebRequest request, int certificateCheckResult) {
      return true;
    }
  }
"@
[System.Net.ServicePointManager]::CertificatePolicy = New-Object TrustAllCertsPolicy
```

### 11.2 Prueba 1: Verificar que SAP responde

Esta prueba confirma que el servidor SAP es alcanzable desde el servidor de facturación:

```powershell
Invoke-WebRequest -Uri "https://WIN-BBRFLMARMSS:50000/b1s/v1/" -Method GET -TimeoutSec 10
```

**Respuesta esperada:** error 401 No Autorizado. Esto es correcto y significa que SAP está vivo y exige autenticación.

### 11.3 Prueba 2: Verificar el proxy IIS

Esta prueba confirma que el proxy IIS reenvía correctamente las peticiones a SAP:

```powershell
Invoke-WebRequest -Uri "https://autoventa.scanavini.com/b1s/v1/Login" -Method GET -ErrorAction SilentlyContinue
```

**Respuesta esperada:** un JSON de error de SAP indicando "Authorization header not found". Esto significa que la petición llegó hasta SAP a través del proxy.

> **ℹ Nota:** Si esta prueba falla desde el servidor pero funciona desde Postman vía VPN, es posible que sea un problema de hairpin NAT. Agregar la entrada en el archivo hosts como se indica en la sección 9.3.

### 11.4 Prueba 3: Verificar el bloqueo de endpoints

Esta prueba confirma que las reglas de bloqueo funcionan:

```powershell
Invoke-WebRequest -Uri "https://autoventa.scanavini.com/b1s/v1/Users" -Method GET -ErrorAction SilentlyContinue
```

**Respuesta esperada:** error 403 Forbidden con la descripción "Endpoint not allowed". El módulo responsable debe ser `RewriteModule`, lo que confirma que la regla del web.config bloqueó la petición antes de llegar a SAP.

### 11.5 Prueba 4: Login real desde Postman

La prueba definitiva se hace desde Postman. Conectarse a la VPN del DataCenter y crear una petición con estos datos:

| Campo | Valor |
|---|---|
| Método | POST |
| URL | https://autoventa.scanavini.com/b1s/v1/Login |
| Header Content-Type | application/json |

En el Body (raw JSON):

```json
{
  "CompanyDB": "NOMBRE_DB_SAP",
  "UserName":  "usuario_autoventa",
  "Password":  "password"
}
```

**Configuración SSL en Postman:**

- Con certificado autofirmado: Settings > General > SSL certificate verification > OFF
- Con certificado OpenSSL: Settings > Certificates > CA Certificates > ON > PEM file: `ca-cert.pem`

**Respuesta esperada:** 200 OK con un JSON que contiene SessionId y un header `Set-Cookie` con `B1SESSION`. A partir de ese momento, esa cookie debe enviarse en todas las peticiones subsiguientes.

### 11.6 Prueba 5: Verificar bloqueo de métodos HTTP

```powershell
# PATCH debe dar 405
Invoke-WebRequest -Uri "https://autoventa.scanavini.com/b1s/v1/Orders(1)" -Method PATCH -ErrorAction SilentlyContinue
```

**Respuesta esperada:** error 405 Method Not Allowed.

### 11.7 Resumen de resultados esperados

| Prueba | Respuesta esperada |
|---|---|
| POST /Login con credenciales correctas | 200 OK + B1SESSION |
| GET /Items | 200 OK + datos JSON |
| GET /Users | 403 Forbidden |
| PATCH /Orders(1) | 405 Method Not Allowed |
| POST /Login con password incorrecto | 401 Unauthorized |
| Acceso desde IP no autorizada | 403 Forbidden |

---

## 12. Gestión de sesiones en Auto Venta

### 12.1 Funcionamiento del Service Layer

El Service Layer de SAP B1 maneja sesiones mediante cookies. Cuando un cliente hace Login exitoso, recibe una cookie `B1SESSION` que debe enviar en cada petición posterior.

Características importantes:

- **Timeout por defecto:** 30 minutos de inactividad.
- **Renovación automática:** cada petición exitosa renueva el timeout.
- **Expiración:** después del timeout sin actividad, devuelve 401.
- **Consumo de licencias:** cada sesión activa consume una licencia SAP.

### 12.2 Estrategias recomendadas

#### Estrategia 1: Una sesión por usuario (recomendada)

Cada vendedor tiene su propia sesión SAP. La aplicación de Auto Venta hace Login al iniciar y Logout al cerrar. Si recibe 401 durante la operación, hace Login automáticamente y reintenta la petición.

#### Estrategia 2: Sesión compartida con keepalive

El servidor de Auto Venta mantiene una sola sesión activa y hace ping cada 20 minutos para mantenerla viva. Todos los vendedores comparten esa sesión. Es más eficiente en consumo de licencias pero requiere más cuidado en el manejo de concurrencia.

#### Estrategia 3: Login por cada petición (no recomendada)

Hacer Login y Logout en cada operación. Es ineficiente, satura el Service Layer y consume licencias innecesariamente.

### 12.3 Indicaciones para Auto Venta

Comunicar a Auto Venta lo siguiente para su desarrollo:

- Timeout de sesión: 30 minutos de inactividad.
- La cookie `B1SESSION` debe enviarse en cada petición.
- Si reciben 401, deben renovar la sesión automáticamente.
- Hacer Logout cuando el vendedor cierra la aplicación.
- Implementar reintentos con backoff exponencial ante errores transitorios.

---

## 13. Seguridad y entrega

### 13.1 Capas de seguridad implementadas

| Capa | Componente | Función |
|---|---|---|
| 1 | Firewall del DataCenter | Solo las IPs de Auto Venta pasan al servidor |
| 2 | ipSecurity en web.config | Segundo filtrado por IP dentro de IIS |
| 3 | Reglas de endpoints | Solo los endpoints autorizados llegan a SAP |
| 4 | Bloqueo de métodos HTTP | Solo GET y POST permitidos |
| 5 | HTTPS + Certificado SSL | Todo el tráfico cifrado |
| 6 | Headers de seguridad | Ocultan información del servidor |
| 7 | Usuario SAP limitado | Permisos mínimos en SAP |

### 13.2 Información para entregar a Auto Venta

Una vez completada y validada la configuración, los datos a entregar a Auto Venta son:

| Dato | Valor |
|---|---|
| URL Base | https://autoventa.scanavini.com/b1s/v1/ |
| CompanyDB | Nombre de la base de datos SAP |
| Usuario SAP | usuario_autoventa (con permisos limitados) |
| Password | Contraseña asignada |
| Endpoints disponibles | Orders, Invoices, DeliveryNotes, Returns, BusinessPartners, IncomingPayments, Items, ItemGroups, Manufacturers, PriceLists, SpecialPrices, Activities, SalesPersons, Warehouses |
| Certificado CA (si OpenSSL) | Archivo ca-cert.pem para importar en sus servidores |

#### Casos de uso del sistema AutoVenta
##### Módulo Vendedores

| Caso de uso | Endpoint SL | Método | Para qué |
|---|---|:---:|---|
| Listado de clientes | BusinessPartners | GET | Consultar cartera comercial del vendedor |
| Info del cliente (Rut, teléfono, lista precio, direcciones) | BusinessPartners(CardCode) | GET | Detalle con direcciones de despacho (BPAddresses) |
| Crear clientes | BusinessPartners | POST | Crear nuevos clientes desde la app |
| Historial de pedidos | Orders | GET | Pedidos anteriores filtrados por cliente |
| Deuda del cliente | Invoices | GET | Facturas pendientes, montos cancelados y adeudados |
| Listado de productos | Items | GET | Catálogo por código, descripción |
| Categorías de productos | ItemGroups | GET | Buscar productos por categoría |
| Marcas | Manufacturers | GET | Buscar productos por marca |
| Listas de precio | PriceLists | GET | Listas de precio asociadas al cliente |
| Precios por producto | SpecialPrices | GET | Precios especiales por cliente |
| Generar pedidos | Orders | POST | Crear pedidos de venta |
| Stock (autoventistas) | Items + expand | GET | Stock asignado por producto |
| Stock (preventistas) | ItemWarehouseInfoCollection | GET | Stock disponible por bodega |
| Registrar pagos | IncomingPayments | POST | Registrar cobranzas (cheque, efectivo) |
| Consultar pagos | IncomingPayments | GET | Ver pagos asociados a facturas |
| Registro de visita | Activities | POST | Registrar visita/gestión comercial |
| Consultar visitas | Activities | GET | Ver actividades del vendedor |
| Vendedores | SalesPersons | GET | Identificar vendedor en la app |


##### Módulo Vendedores
| Caso de uso | Endpoint SL | Método | Para qué |
|---|---|:---:|---|
| Orden de despacho | DeliveryNotes | GET | Consultar entregas pendientes |
| Resultado de despacho | DeliveryNotes | POST | Registrar entrega realizada |
| Rechazo/Devolución | Returns | POST | Registrar devolución de productos |
| Consultar devoluciones | Returns | GET | Ver devoluciones registradas |
| Facturas (rendición) | Invoices | GET | Resumen de facturas entregadas/rechazadas |
| Bodegas | Warehouses | GET | Bodega destino para devoluciones |


##### Módulo Administración Web
| Caso de uso | Endpoint SL | Método | Para qué |
|---|---|:---:|---|
| Gestión de clientes | BusinessPartners | GET | Visualizar clientes |
| Gestión de productos | Items | GET | Visualizar productos y stock |
| Gestión de pedidos | Orders | GET | Visualizar pedidos generados |
| Gestión de facturas | Invoices | GET | Visualizar facturas |
| Reportes | Orders, Invoices, IncomingPayments | GET | Datos para reportes de ventas |

#### Lista consolidada de endpoints

| Endpoint | GET | POST | Descripción |
|---|:---:|:---:|---|
| Login | - | ✅ | Autenticación |
| Logout | - | ✅ | Cerrar sesión |
| BusinessPartners | ✅ | ✅ | Clientes (consulta y creación) |
| Orders | ✅ | ✅ | Pedidos de venta |
| Invoices | ✅ | - | Facturas (solo consulta) |
| DeliveryNotes | ✅ | ✅ | Notas de entrega / despacho |
| Returns | ✅ | ✅ | Devoluciones de mercadería |
| IncomingPayments | ✅ | ✅ | Pagos recibidos |
| Items | ✅ | - | Productos (solo consulta) |
| ItemGroups | ✅ | - | Categorías de productos |
| Manufacturers | ✅ | - | Marcas |
| PriceLists | ✅ | - | Listas de precio |
| SpecialPrices | ✅ | - | Precios especiales por cliente |
| Activities | ✅ | ✅ | Visitas / actividades comerciales |
| SalesPersons | ✅ | - | Vendedores |
| Warehouses | ✅ | - | Bodegas |

### 13.3 Información confidencial — nunca compartir

> **✓ Importante:** Nunca compartir con Auto Venta: la IP real del servidor SAP, el puerto 50000, el hostname del servidor SAP (WIN-BBRFLMARMSS), la estructura interna de la red, las credenciales de otros usuarios SAP, ni la clave privada de la CA (ca-key.pem).

---

## 14. Solución de problemas comunes

### 14.1 Error 502.3 Bad Gateway con código 0x80072f8f

**Causa:** ARR no puede validar el certificado SSL de SAP.

**Solución:** importar el certificado de SAP en el almacén de Autoridades Raíz Confiables (ver capítulo 8). Si el error persiste después de importar, verificar que el hostname usado en las URLs del `web.config` coincide con el CN del certificado de SAP.

### 14.2 Error 403 Forbidden en endpoints permitidos

**Causa:** la regla del `web.config` no captura correctamente la URL, o la IP desde la que se accede no está en la lista de `ipSecurity`.

**Solución:** verificar el patrón de la regla, la IP de origen y que el módulo responsable del error sea `RewriteModule` (bloqueo del web.config) y no otro módulo de IIS.

### 14.3 Error 401 No Autorizado al hacer Login

**Causa:** credenciales incorrectas o CompanyDB equivocado.

**Solución:** verificar usuario, password y nombre exacto de la base de datos. El nombre de la DB es case-sensitive.

### 14.4 Error 405 Method Not Allowed

**Causa:** se intentó usar un método HTTP no permitido (PATCH, DELETE, PUT, etc.).

**Solución:** este es el comportamiento esperado. Auto Venta solo debe usar GET y POST. Si necesitan PATCH o DELETE, modificar la regla "Block Unsupported Methods" en el `web.config`.

### 14.5 Sesión que expira frecuentemente

**Causa:** timeout de Service Layer demasiado bajo o falta de keep-alive.

**Solución:** implementar reintento automático con relogin en el cliente, o aumentar el timeout en la configuración de SAP Service Layer.

### 14.6 No se puede acceder desde Auto Venta pero sí desde localhost

**Causa:** la IP de Auto Venta no está en la lista `ipSecurity` del web.config, o el firewall del DataCenter no tiene configurada la regla de acceso para esa IP.

**Solución:** verificar las IPs en el web.config y solicitar al proveedor del DC confirmar que la regla de firewall está activa.

### 14.7 Error "No es posible conectar con el servidor remoto" al probar desde el servidor

**Causa:** problema de hairpin NAT — el servidor no puede acceder a su propia IP pública para resolver el subdominio.

**Solución:** agregar una entrada en el archivo hosts del servidor (ver sección 9.3):
```powershell
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" `
  -Value "`n127.0.0.1`tautoventa.scanavini.com"
```

### 14.8 Errores de codificación en el web.config

**Causa:** el archivo fue guardado en codificación incorrecta (ANSI en vez de UTF-8).

**Solución:** abrir en Bloc de notas, hacer Archivo > Guardar como, y seleccionar codificación UTF-8 explícitamente.

### 14.9 Certificado SSL no coincide con el subdominio

**Causa:** se usó un certificado autofirmado genérico en vez de uno emitido para `autoventa.scanavini.com`.

**Solución:** generar un nuevo certificado con OpenSSL especificando `autoventa.scanavini.com` como CN y SAN (ver sección 5.3), o regenerar el autofirmado de IIS con el nombre correcto.

---

## 15. Glosario de términos

| Término | Definición |
|---|---|
| ARR | Application Request Routing. Módulo de IIS que permite funcionar como proxy reverso. |
| B1SESSION | Cookie de sesión que entrega el Service Layer de SAP tras un Login exitoso. |
| CA | Certificate Authority. Entidad que emite y firma certificados digitales. |
| CompanyDB | Nombre de la base de datos SAP a la que se conecta el cliente. |
| CSR | Certificate Signing Request. Solicitud de firma de certificado enviada a una CA. |
| Hairpin NAT | Situación donde un servidor no puede acceder a su propia IP pública desde la red interna. |
| IIS | Internet Information Services. Servidor web de Microsoft incluido en Windows. |
| NAT | Network Address Translation. Técnica que mapea IPs públicas a privadas. |
| OData | Protocolo abierto para consumir y modificar datos vía HTTP. Service Layer lo usa. |
| OpenSSL | Herramienta de código abierto para gestionar certificados SSL/TLS. |
| PFX | Formato de archivo que contiene un certificado y su clave privada, protegido por contraseña. |
| Proxy reverso | Servidor intermedio que recibe peticiones y las reenvía a un backend. |
| SAN | Subject Alternative Name. Campo del certificado que lista nombres de dominio alternativos. |
| Service Layer | Componente de SAP B1 que expone los objetos de negocio como API REST. |
| SL | Acrónimo de Service Layer. |
| SSL Offloading | Técnica donde el SSL se termina en el proxy y no en el backend. |
| URL Rewrite | Módulo de IIS que reescribe URLs según reglas configurables. |
| VPN | Red privada virtual que permite acceder a recursos internos del datacenter desde el exterior. |
| web.config | Archivo XML de configuración por sitio en IIS. |

---

*Fin del manual — Versión 2.0 — Junio 2026*
