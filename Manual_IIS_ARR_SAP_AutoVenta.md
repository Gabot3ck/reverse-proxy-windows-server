# Manual técnico

## Configuración de Reverse Proxy IIS + ARR para integración con SAP Business One v10

**Service Layer** — Documentación de implementación paso a paso Integración de sistema externo (Auto Venta) con SAP B1

Versión 1.0 — Junio 2026

---

## Tabla de contenidos

1. [Introducción](#1-introducción)
2. [Prerrequisitos](#2-prerrequisitos)
3. [Instalación de componentes](#3-instalación-de-componentes)
4. [Configuración de ARR](#4-configuración-de-arr)
5. [Creación del sitio web](#5-creación-del-sitio-web)
6. [Configuración del web.config](#6-configuración-del-webconfig)
7. [Importar el certificado de SAP](#7-importar-el-certificado-de-sap)
8. [Pruebas y verificación](#8-pruebas-y-verificación)
9. [Gestión de sesiones en Auto Venta](#9-gestión-de-sesiones-en-auto-venta)
10. [Seguridad y entrega](#10-seguridad-y-entrega)
11. [Solución de problemas comunes](#11-solución-de-problemas-comunes)
12. [Glosario de términos](#12-glosario-de-términos)

---

## 1. Introducción

### 1.1 Objetivo del manual

Este manual documenta el proceso completo de configuración de un servidor proxy reverso en IIS (Internet Information Services) usando los módulos Application Request Routing (ARR) y URL Rewrite, con el fin de permitir que un sistema externo denominado Auto Venta pueda consumir el Service Layer de SAP Business One versión 10 de forma controlada y segura.

El manual está pensado para un administrador de sistemas o desarrollador con conocimientos básicos en Windows Server y el uso IIS o ARR, y cubre desde la instalación de los módulos hasta la verificación final de la integración.

### 1.2 Arquitectura objetivo

La solución implementada consta de los siguientes componentes:

- **Sistema Auto Venta:** cliente externo que consume datos de SAP.
- **Servidor de facturación electrónica (HOST):** servidor Windows intermedio que actúa como proxy reverso.
- **Servidor SAP B1:** aloja el Service Layer en el puerto 50000.

El flujo de comunicación es:

```
Auto Venta (externo)
        │
        │ HTTPS :443
        ▼
HOST - IIS + ARR
   - Filtrado por IP
   - Reglas de endpoints permitidos
   - Validación SSL
        │
        │ HTTPS :50000 (red interna)
        ▼
Service Layer SAP B1
        │
        ▼
     SAP B1
```

### 1.3 Beneficios de esta arquitectura

- **Seguridad:** el puerto 50000 del Service Layer de SAP nunca queda expuesto a internet.
- **Control granular:** solo se permiten los endpoints estrictamente necesarios para Auto Venta.
- **Auditoría:** IIS registra todas las peticiones que recibe.
- **Mantenibilidad:** las reglas se pueden modificar en el `web.config` sin reiniciar SAP.
- **Aislamiento:** Auto Venta nunca conoce la IP real ni los detalles del servidor SAP.

---

## 2. Prerrequisitos

### 2.1 Software requerido

| Componente                      | Descripción                                       | Estado    |
| ------------------------------- | ------------------------------------------------- | --------- |
| Windows Server                  | 2016/2019/2022 (o Windows 10/11 Pro para pruebas) | Requerido |
| IIS                             | Rol Web Server habilitado                         | Requerido |
| URL Rewrite Module 2.1          | Módulo de reescritura de URLs                     | Requerido |
| Application Request Routing 3.0 | Módulo de proxy reverso                           | Requerido |
| IP Security Module              | Para filtrado por IP de Auto Venta                | Requerido |
| Certificado SSL                 | CA confiable (OpenSSL con Git)                    | Requerido |

### 2.2 Información necesaria antes de empezar

Antes de iniciar la configuración, asegurarse siempre de tener a la mano:

- Hostname o IP del servidor SAP B1 dentro del datacenter.
- Credenciales de un usuario SAP con permisos limitados (solo ventas y clientes).
- Nombre de la base de datos SAP a la que conectarse (CompanyDB).
- Lista de IPs públicas desde donde se conectará Auto Venta.
- Lista de endpoints del Service Layer que Auto Venta necesita consumir.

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
```

Explicación de cada comando:

- **Install-WindowsFeature Web-Server:** instala el rol principal de IIS junto con las herramientas de administración.
- **Web-Http-Redirect:** permite redirecciones HTTP necesarias para algunas reglas.
- **Web-Http-Logging:** habilita los logs de acceso, esenciales para auditoría.
- **Web-Request-Monitor:** permite monitorear las peticiones entrantes en tiempo real.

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
1. Instalar Git desde la web oficial: https://git-scm.com/install/windows

2. Ejecuta el instalador. En las opciones del wizard:
```bash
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
3. Agregar Git al PATH
```powershell
#Script 1
$gitSSL = "C:\Program Files\Git\usr\bin"

#Script 2
[Environment]::SetEnvironmentVariable(
  "Path",
  "$([Environment]::GetEnvironmentVariable('Path', 'Machine'));$gitSSL",
  "Machine"
)
```
4. Cerrar y abrir PowerShell de nuevo y probar
```powershell
# Verificar Git
git --version

## Respuesta
git version 2.54.0.windows.1

# Verificar OpenSSL (viene incluido con Git)
openssl version

## Respuesta
OpenSSL 3.5.6 7 Apr 2026 (Library: OpenSSL 3.5.6 7 Apr 2026)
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

| Campo                 | Valor recomendado | Descripción                        |
| --------------------- | ----------------- | ---------------------------------- |
| Enable proxy          | Marcado           | Habilita el modo proxy reverso     |
| HTTP version          | Pass through      | Pasa la versión HTTP tal cual      |
| Keep alive            | Marcado           | Mantiene conexiones persistentes   |
| Time-out              | 60 segundos       | Tiempo máximo de espera al backend |
| Reverse rewrite host  | Marcado           | Reescribe el host en respuestas    |
| Use URL Rewrite       | Desmarcado        | Se manejará por web.config         |
| Enable SSL offloading | Marcado           | Permite manejar SSL en IIS         |

> **⚠ Aviso común:** Si al aplicar la configuración aparece un mensaje indicando que "reverse proxy value cannot be empty", simplemente desmarque la opción "Use URL Rewrite to inspect incoming requests". Las reglas se definirán en el `web.config` del sitio, lo cual da mayor control.

---

## 5. Creación del sitio web

### 5.1 Crear el certificado SSL autofirmado

Como solución inicial se usa un certificado autofirmado. Para crearlo desde IIS Manager:

1. Hacer clic en el nodo raíz del servidor.
2. Doble clic en "Certificados de servidor".
3. En el panel derecho clic en "Crear certificado autofirmado".
4. Asignar como nombre descriptivo: `AutoVentaProxy`.
5. Seleccionar el almacén: "Hospedaje web personal".
6. Hacer clic en Aceptar.

> **ℹ Recomendación:** En producción se recomienda usar un certificado emitido por una autoridad confiable como Let's Encrypt (gratuito) si el servidor tiene un dominio público asignado.

### 5.2 Crear la carpeta física del sitio

Antes de crear el sitio en IIS, se debe crear la carpeta donde residirá el `web.config`. Ejecutar en PowerShell como Administrador:

```powershell
New-Item -Path "C:\inetpub\autoventa-proxy" -ItemType Directory -Force
```

### 5.3 Crear el sitio web en IIS

Desde IIS Manager:

1. Clic derecho sobre "Sitios" en el panel izquierdo.
2. Seleccionar "Agregar sitio web".

Llenar el formulario con estos valores:

| Campo                 | Valor                      |
| --------------------- | -------------------------- |
| Nombre del sitio      | AutoVentaProxy             |
| Grupo de aplicaciones | DefaultAppPool             |
| Ruta física           | C:\inetpub\autoventa-proxy |
| Tipo                  | https                      |
| Dirección IP          | Todas las no asignadas     |
| Puerto                | 443                        |
| Nombre de host        | (vacío)                    |
| Certificado SSL       | AutoVentaProxy             |

### 5.4 Verificar que el sitio está corriendo

Ejecutar en PowerShell:

```powershell
Get-Website -Name "AutoVentaProxy"
```

La salida esperada debe mostrar el estado "Started" y el binding en https:443:

```
Name             ID   State      Physical Path                  Bindings
----             --   -----      -------------                  --------
AutoVentaProxy   2    Started    C:\inetpub\autoventa-proxy     https *:443: sslFlags=0
```

> **⚠ Importante:** Si el puerto 443 ya está ocupado por otro sitio (por ejemplo el Default Web Site), puede usarse el puerto 8443 alternativamente. Verificar con: `netstat -ano | findstr "LISTENING" | findstr ":443"`

---

## 6. Configuración del web.config

### 6.1 Concepto general

El archivo `web.config` es el corazón de la configuración del proxy. Define qué endpoints de SAP están permitidos para Auto Venta, hacia dónde se redirigen las peticiones, qué IPs pueden acceder y los headers de seguridad.

Su ubicación debe ser exactamente: `C:\inetpub\autoventa-proxy\web.config`

### 6.2 Estructura del archivo

El `web.config` se compone de las siguientes secciones principales:

- **rewrite/rules:** reglas que determinan qué peticiones se permiten y hacia dónde se reenvían.
- **outboundRules:** modifican las respuestas que vienen de SAP antes de devolverlas al cliente.
- **httpProtocol/customHeaders:** agregan headers de seguridad a las respuestas.
- **security/requestFiltering:** limita los métodos HTTP permitidos y el tamaño máximo de peticiones.
- **security/ipSecurity:** lista de IPs autorizadas a conectarse.
- **proxy:** configuración específica de ARR para el backend SAP.

### 6.3 web.config completo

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
          <match 
            url="^b1s/v1/(Orders|Invoices|DeliveryNotes|Returns|BusinessPartners|IncomingPayments|Items|ItemGroups|Manufacturers|PriceLists|SpecialPrices|Activities|SalesPersons|Warehouses)(.*)" />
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
        <verbs allowUnlisted="false" />
        <requestLimits maxAllowedContentLength="2097152" />
      </requestFiltering>

     <!-- Filtrado de IP - solo Auto Venta puede conectarse -->
      <!-- allowUnlisted="false" bloquea TODAS las IPs que no estén en la lista -->
      <ipSecurity allowUnlisted="false" denyAction="Forbidden">

        <!-- Lista de IPs de Auto Venta  -->
        <add ipAddress="200.100.XX.XX" allowed="true" />
        <add ipAddress="200.100.XX.XY" allowed="true" />
        <add ipAddress="192.168.8.9" allowed="true" />


        <!-- IP local para pruebas y administración BE-->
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

### 6.4 Explicación de cada regla

#### Regla 1: Allow Login

Permite que las peticiones a `/b1s/v1/Login` sean reenviadas al Service Layer de SAP. El patrón `^b1s/v1/Login$` debe coincidir exactamente con esa ruta.

#### Regla 2: Allow Logout

Idéntica a la anterior pero para cerrar sesiones.

#### Regla 3: Allow SAP Endpoints

Permite los endpoints de negocio. Los grupos en el patrón pueden ajustarse según las necesidades de Auto Venta. Los marcadores `{R:1}` y `{R:2}` capturan respectivamente el nombre del endpoint y el resto de la URL (parámetros, IDs, query strings).

#### Regla 4: Block Everything Else

Esta regla actúa como red de seguridad: cualquier petición que no haya sido capturada por las reglas anteriores devuelve un error 403 Forbidden. Es fundamental que esta regla siempre sea la última.

#### Outbound Rule: Remove Server Header

Reescribe el header "Server" de la respuesta para ocultar que el backend es SAP, evitando dar pistas sobre la infraestructura.

#### ipSecurity

Bloquea cualquier IP que no esté explícitamente en la lista. El atributo `allowUnlisted="false"` es clave: invierte la lógica para que solo lo listado sea permitido.

#### Proxy con sslFlags="SslNegotiateCert"

Indica a ARR que negocie con certificados SSL del backend, lo cual es necesario porque SAP usa por defecto un certificado autofirmado.

> **⚠ Importante:** Guardar el archivo con codificación UTF-8 sin BOM. En Bloc de notas: Archivo > Guardar como > Tipo: Todos los archivos > Codificación: UTF-8.

---

## 7. Importar el certificado de SAP

### 7.1 Por qué es necesario

Cuando ARR intenta conectarse al Service Layer de SAP por HTTPS, valida el certificado del backend. Como SAP usa un certificado autofirmado, ARR lo rechaza por defecto y devuelve un error 502.3 Bad Gateway con código `0x80072f8f`.

La solución es importar el certificado de SAP en el almacén de Autoridades Confiables del servidor de facturación. Así Windows lo considera válido y ARR ya no lo rechaza.

### 7.2 Script de importación

Ejecutar en PowerShell como Administrador. Reemplazar `WIN-BBRFLMARMSS` por el hostname real del servidor SAP:

```powershell
# =================================================================
# Script: actualizar-cert-sap.ps1
# Descripción: Monitorea el certificado SSL del Service Layer de SAP
#              y lo reimporta automáticamente si cambia o expira.
# Autor: Gabriel Castillo - Integración SAP B1 + AutoVenta
# Versión: 1.0
# =================================================================
#
# USO MANUAL:
#   PowerShell.exe -ExecutionPolicy Bypass -File C:\scripts\actualizar-cert-sap.ps1
#
# USO AUTOMÁTICO:
#   Se programa con el Programador de Tareas de Windows
#   (ver instrucciones al final del archivo)
# =================================================================

# ----------------------------------------
# CONFIGURACIÓN - Ajustar según el entorno
# ----------------------------------------

$sapHost      = "WIN-BBRFLMARMSS"            # Hostname del servidor SAP B1
$sapPort      = 50000                         # Puerto del Service Layer
$certPath     = "C:\temp\sap-cert.cer"       # Donde se guarda el certificado
$logPath      = "C:\temp\cert-sap-log.txt"   # Archivo de log
$daysWarning  = 60                            # Días antes de expiración para alertar

# Email de alerta (opcional - dejar en blanco si no se usa)
$emailEnabled = $true
$emailTo      = "informatica@scanavini.cl"
$emailFrom    = "gcastillo@scanavini.cl"
$smtpServer   = "mail2.afro.cl"
$smtpPort     = 587

# ----------------------------------------
# FUNCIONES AUXILIARES
# ----------------------------------------

function Write-Log {
    param([string]$msg, [string]$level = "INFO")
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $line = "$timestamp [$level] $msg"

    # Asegurar que existe el directorio del log
    $logDir = Split-Path $logPath -Parent
    if (-not (Test-Path $logDir)) {
        New-Item -Path $logDir -ItemType Directory -Force | Out-Null
    }

    $line | Out-File -FilePath $logPath -Append -Encoding UTF8
    Write-Host $line
}

function Send-AlertEmail {
    param([string]$subject, [string]$body)
    if (-not $emailEnabled) { return }
    try {
        Send-MailMessage `
            -To $emailTo `
            -From $emailFrom `
            -Subject "[SAP-Cert-Monitor] $subject" `
            -Body $body `
            -SmtpServer $smtpServer `
            -Port $smtpPort `
            -UseSsl
        Write-Log "Email de alerta enviado a $emailTo"
    } catch {
        Write-Log "Error enviando email: $($_.Exception.Message)" "ERROR"
    }
}

# ----------------------------------------
# LÓGICA PRINCIPAL
# ----------------------------------------

Write-Log "===== Inicio de verificación de certificado SAP ====="

try {
    # Paso 1: Descargar el certificado actual de SAP
    Write-Log "Conectando a https://${sapHost}:${sapPort} para obtener el certificado..."

    $webRequest = [Net.WebRequest]::Create("https://${sapHost}:${sapPort}")
    $webRequest.ServerCertificateValidationCallback = { $true }
    $webRequest.Timeout = 10000

    try { $webRequest.GetResponse().Dispose() } catch {}

    $currentCert = [Security.Cryptography.X509Certificates.X509Certificate2](
        $webRequest.ServicePoint.Certificate
    )

    if ($null -eq $currentCert) {
        throw "No se pudo obtener el certificado del servidor SAP"
    }

    $currentThumb  = $currentCert.Thumbprint
    $currentExpiry = $currentCert.NotAfter
    $currentSubj   = $currentCert.Subject

    Write-Log "Certificado obtenido:"
    Write-Log "  Subject:    $currentSubj"
    Write-Log "  Thumbprint: $currentThumb"
    Write-Log "  Expira:     $currentExpiry"

    # Paso 2: Verificar si ya está instalado en el almacén Root
    $installedCert = Get-ChildItem Cert:\LocalMachine\Root |
        Where-Object { $_.Thumbprint -eq $currentThumb }

    if ($installedCert) {
        Write-Log "El certificado YA está instalado correctamente"

        # Verificar proximidad de expiración
        $daysToExpiry = ($currentExpiry - (Get-Date)).Days

        if ($daysToExpiry -lt 0) {
            $msg = "CRITICO: El certificado SAP YA EXPIRO hace $([Math]::Abs($daysToExpiry)) dias"
            Write-Log $msg "ERROR"
            Send-AlertEmail "Certificado SAP EXPIRADO" $msg
        }
        elseif ($daysToExpiry -lt $daysWarning) {
            $msg = "ADVERTENCIA: El certificado SAP expira en $daysToExpiry dias ($currentExpiry)"
            Write-Log $msg "WARN"
            Send-AlertEmail "Certificado SAP por expirar" $msg
        }
        else {
            Write-Log "Certificado vigente. Dias hasta expiracion: $daysToExpiry"
        }

        Write-Log "===== Fin de verificacion - SIN CAMBIOS ====="
        exit 0
    }

    # Paso 3: El certificado es nuevo o cambió - importarlo
    Write-Log "El certificado es NUEVO o CAMBIO. Procediendo a importarlo..."

    # Crear carpeta temporal si no existe
    $tempDir = Split-Path $certPath -Parent
    if (-not (Test-Path $tempDir)) {
        New-Item -Path $tempDir -ItemType Directory -Force | Out-Null
    }

    # Guardar el certificado en archivo
    [System.IO.File]::WriteAllBytes(
        $certPath,
        $currentCert.Export([Security.Cryptography.X509Certificates.X509ContentType]::Cert)
    )
    Write-Log "Certificado guardado en $certPath"

    # Importar en los tres almacenes
    $stores = @(
        @{ Name = "Root";          Path = "Cert:\LocalMachine\Root" },
        @{ Name = "TrustedPeople"; Path = "Cert:\LocalMachine\TrustedPeople" },
        @{ Name = "CA";            Path = "Cert:\LocalMachine\CA" }
    )

    foreach ($store in $stores) {
        try {
            Import-Certificate -FilePath $certPath -CertStoreLocation $store.Path | Out-Null
            Write-Log "Importado en almacen: $($store.Name)"
        } catch {
            Write-Log "Error importando en $($store.Name): $($_.Exception.Message)" "ERROR"
        }
    }

    # Paso 4: Reiniciar IIS para que ARR tome el nuevo certificado
    Write-Log "Reiniciando IIS para aplicar el cambio..."
    iisreset /noforce

    Write-Log "===== Fin de verificacion - CERTIFICADO ACTUALIZADO ====="

    Send-AlertEmail "Certificado SAP actualizado" `
        "El certificado del Service Layer de SAP fue reimportado automaticamente.`n`nNuevo thumbprint: $currentThumb`nExpira: $currentExpiry"

    exit 0

} catch {
    $errorMsg = "Error en la verificacion: $($_.Exception.Message)"
    Write-Log $errorMsg "ERROR"
    Send-AlertEmail "Error en monitoreo de certificado SAP" $errorMsg
    exit 1
}

```

### 7.3 Script de monitoreo automático del certificado SAP

## Qué hace este script

Verifica periódicamente el certificado SSL del Service Layer de SAP y actúa según corresponda:

- Si el certificado **no cambió** y está vigente → registra en log y termina
- Si el certificado **está por expirar** (menos de 60 días) → alerta vía log y opcionalmente email
- Si el certificado **ya expiró** → alerta crítica
- Si el certificado **cambió** (nuevo thumbprint) → lo reimporta automáticamente y reinicia IIS
  Todo queda registrado en `C:\temp\cert-sap-log.txt` con timestamp.

---

## Instalación

### Paso 1: Copiar el script al servidor

```powershell
# Crear carpeta para scripts
New-Item -Path "C:\scripts" -ItemType Directory -Force

# Copiar el archivo actualizar-cert-sap.ps1 a C:\scripts\
```

### Paso 2: Ajustar la configuración del script

Abrir `C:\scripts\actualizar-cert-sap.ps1` y modificar la sección de configuración al inicio:

```powershell
$sapHost      = "WIN-BBRFLMARMSS"    # ← cambiar por tu hostname real
$sapPort      = 50000                # ← solo cambiar si usas otro puerto
$daysWarning  = 60                   # ← días antes de expirar para alertar
```

Si deseas recibir alertas por email cuando el certificado cambie o esté por expirar:

```powershell
$emailEnabled = $true                # ← cambiar a $true
$emailTo      = "admin@empresa.com"  # ← tu correo
$emailFrom    = "sistemas@empresa.com"
$smtpServer   = "smtp.empresa.com"
$smtpPort     = 587
```

### Paso 3: Probar el script manualmente

```powershell
PowerShell.exe -ExecutionPolicy Bypass -File C:\scripts\actualizar-cert-sap.ps1
```

Salida esperada en la primera ejecución (cuando el certificado ya está instalado):

```
2026-06-05 10:30:00 [INFO] ===== Inicio de verificación de certificado SAP =====
2026-06-05 10:30:00 [INFO] Conectando a https://WIN-BBRFLMARMSS:50000 para obtener el certificado...
2026-06-05 10:30:01 [INFO] Certificado obtenido:
2026-06-05 10:30:01 [INFO]   Subject:    CN=WIN-BBRFLMARMSS, OU=B1, O=SAP, C=CN
2026-06-05 10:30:01 [INFO]   Thumbprint: FE24D931E035D2E33B3F8E5593205566F5FC248E
2026-06-05 10:30:01 [INFO]   Expira:     04/18/2028 15:59:47
2026-06-05 10:30:01 [INFO] El certificado YA está instalado correctamente
2026-06-05 10:30:01 [INFO] Certificado vigente. Días hasta expiración: 683
2026-06-05 10:30:01 [INFO] ===== Fin de verificación - SIN CAMBIOS =====
```

---

## Programar como tarea automática

Ejecutar UNA SOLA VEZ en PowerShell como Administrador:

```powershell
# Crear la acción: ejecutar PowerShell con el script
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-ExecutionPolicy Bypass -NoProfile -File C:\scripts\actualizar-cert-sap.ps1"

# Crear el disparador: cada domingo a las 3:00 AM
$trigger = New-ScheduledTaskTrigger `
    -Weekly `
    -DaysOfWeek Sunday `
    -At "3:00AM"

# Configuración adicional
$settings = New-ScheduledTaskSettingsSet `
    -StartWhenAvailable `
    -RunOnlyIfNetworkAvailable `
    -ExecutionTimeLimit (New-TimeSpan -Minutes 10)

# Ejecutar como SYSTEM con privilegios elevados
$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

# Registrar la tarea
Register-ScheduledTask `
    -TaskName "SAP-Cert-Monitor" `
    -Description "Monitorea y actualiza el certificado SSL del Service Layer SAP" `
    -Action $action `
    -Trigger $trigger `
    -Settings $settings `
    -Principal $principal
```

---

## Comandos útiles

### Verificar que la tarea fue creada

```powershell
Get-ScheduledTask -TaskName "SAP-Cert-Monitor"
```

### Ejecutar la tarea manualmente (sin esperar al domingo)

```powershell
Start-ScheduledTask -TaskName "SAP-Cert-Monitor"
```

### Ver el log del script

```powershell
# Ver últimas 50 líneas
Get-Content C:\temp\cert-sap-log.txt -Tail 50

# Ver el log en tiempo real (útil para debug)
Get-Content C:\temp\cert-sap-log.txt -Tail 10 -Wait
```

### Ver historial de ejecuciones de la tarea

```powershell
Get-ScheduledTaskInfo -TaskName "SAP-Cert-Monitor"
```

### Eliminar la tarea programada

```powershell
Unregister-ScheduledTask -TaskName "SAP-Cert-Monitor" -Confirm:$false
```

---

## Frecuencia recomendada

- **Semanal (domingos 3 AM)** — recomendada para la mayoría de casos
- **Diaria** — si la criticidad de Auto Venta es muy alta
- **Mensual** — si la operación tolera detección tardía de cambios

---

## Comportamiento ante errores

Si el servidor SAP está caído cuando se ejecuta el script:

```
2026-06-05 03:00:00 [INFO] ===== Inicio de verificación de certificado SAP =====
2026-06-05 03:00:00 [INFO] Conectando a https://WIN-BBRFLMARMSS:50000 para obtener el certificado...
2026-06-05 03:00:10 [ERROR] Error en la verificación: Tiempo de espera agotado
```

El script termina con código de salida 1, lo que permite al Programador de Tareas marcarla como fallida y se podrá ver en el Visor de Eventos de Windows.

---

## Permisos necesarios

El script debe ejecutarse con permisos de Administrador porque:

- Importa certificados al almacén `LocalMachine` (requiere admin)
- Ejecuta `iisreset` (requiere admin)
- Escribe en `C:\temp` (puede ser cualquier usuario)
  La tarea programada se configura para ejecutarse como `SYSTEM`, que tiene los permisos necesarios automáticamente.

---

## Recordatorio importante

Aún con este script automático, es recomendable agregar al calendario corporativo un recordatorio para **6 meses antes de la expiración del certificado** (en este caso, octubre 2027) para evaluar si es momento de migrar a un certificado corporativo de larga duración en lugar de seguir con el autofirmado.

## 8. Pruebas y verificación

### 8.1 Preparación para PowerShell 5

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

### 8.2 Prueba 1: Verificar que SAP responde

Esta prueba confirma que el servidor SAP es alcanzable desde el servidor de facturación:

```powershell
Invoke-WebRequest -Uri "https://WIN-BBRFLMARMSS:50000/b1s/v1/" -Method GET -TimeoutSec 10
```

**Respuesta esperada:** error 401 No Autorizado. Esto es correcto y significa que SAP está vivo y exige autenticación.

### 8.3 Prueba 2: Verificar el proxy IIS

Esta prueba confirma que el proxy IIS reenvía correctamente las peticiones a SAP:

```powershell
Invoke-WebRequest -Uri "https://localhost/b1s/v1/Login" -Method GET -ErrorAction SilentlyContinue
```

**Respuesta esperada:** un JSON de error de SAP indicando "Authorization header not found". Esto significa que la petición llegó hasta SAP a través del proxy.

### 8.4 Prueba 3: Verificar el bloqueo de endpoints

Esta prueba confirma que las reglas de bloqueo funcionan:

```powershell
Invoke-WebRequest -Uri "https://localhost/b1s/v1/Users" -Method GET -ErrorAction SilentlyContinue
```

**Respuesta esperada:** error 403 Forbidden con la descripción "Endpoint not allowed". El módulo responsable debe ser `RewriteModule`, lo que confirma que la regla del web.config bloqueó la petición antes de llegar a SAP.

### 8.5 Prueba 4: Login real desde Postman

La prueba definitiva se hace desde Postman. Antes de empezar, desactivar la validación SSL en Postman:

- Settings > General > SSL certificate verification > OFF

Crear una petición con estos datos:

| Campo               | Valor                                        |
| ------------------- | -------------------------------------------- |
| Método              | POST                                         |
| URL                 | https://IP-SERVIDOR-FACTURACION/b1s/v1/Login |
| Header Content-Type | application/json                             |

En el Body (raw JSON):

```json
{
  "CompanyDB": "NOMBRE_DB_SAP",
  "UserName": "usuario_autoventa",
  "Password": "password"
}
```

**Respuesta esperada:** 200 OK con un JSON que contiene SessionId y un header `Set-Cookie` con `B1SESSION`. A partir de ese momento, esa cookie debe enviarse en todas las peticiones subsiguientes.

---

## 9. Gestión de sesiones en Auto Venta

### 9.1 Funcionamiento del Service Layer

El Service Layer de SAP B1 maneja sesiones mediante cookies. Cuando un cliente hace Login exitoso, recibe una cookie `B1SESSION` que debe enviar en cada petición posterior.

Características importantes:

- **Timeout por defecto:** 30 minutos de inactividad.
- **Renovación automática:** cada petición exitosa renueva el timeout.
- **Expiración:** después del timeout sin actividad, devuelve 401.
- **Consumo de licencias:** cada sesión activa consume una licencia SAP.

### 9.2 Estrategias recomendadas

#### Estrategia 1: Una sesión por usuario (recomendada)

Cada vendedor tiene su propia sesión SAP. La aplicación de Auto Venta hace Login al iniciar y Logout al cerrar. Si recibe 401 durante la operación, hace Login automáticamente y reintenta la petición.

#### Estrategia 2: Sesión compartida con keepalive

El servidor de Auto Venta mantiene una sola sesión activa y hace ping cada 20 minutos para mantenerla viva. Todos los vendedores comparten esa sesión. Es más eficiente en consumo de licencias pero requiere más cuidado en el manejo de concurrencia.

#### Estrategia 3: Login por cada petición (no recomendada)

Hacer Login y Logout en cada operación. Es ineficiente, satura el Service Layer y consume licencias innecesariamente.

### 9.3 Indicaciones para Auto Venta

Comunicar a Auto Venta lo siguiente para su desarrollo:

- Timeout de sesión: 30 minutos de inactividad.
- La cookie `B1SESSION` debe enviarse en cada petición.
- Si reciben 401, deben renovar la sesión automáticamente.
- Hacer Logout cuando el vendedor cierra la aplicación.
- Implementar reintentos con backoff exponencial ante errores transitorios.

---

## 10. Seguridad y entrega

### 10.1 Filtrado por IP

Las IPs autorizadas se configuran en la sección `ipSecurity` del `web.config`. Es fundamental incluir:

- Las IPs públicas de Auto Venta.
- La IP de administración del servidor de facturación (para pruebas internas).

Si Auto Venta usa rangos de IPs en vez de IPs fijas, se configura con `subnetMask`:

```xml
<add ipAddress="200.100.10.0" subnetMask="255.255.255.0" allowed="true" />
```

### 10.2 NAT y exposición a internet

Para que Auto Venta acceda desde internet, el proveedor del DataCenter debe configurar NAT/Port Forwarding del puerto 443 público hacia la IP privada del servidor de facturación.

Esta práctica es estándar en integraciones API B2B. Las capas de seguridad configuradas previamente (filtrado IP, endpoints restringidos, HTTPS, usuario SAP limitado) protegen el sistema sin necesidad de VPN.

### 10.3 Información para entregar a Auto Venta

Una vez completada y validada la configuración, los datos a entregar a Auto Venta son:

| Dato                  | Valor                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------- |
| URL Base              | https://IP-O-DOMINIO-PUBLICO/b1s/v1/                                                    |
| CompanyDB             | Nombre de la base de datos SAP                                                          |
| Usuario SAP           | usuario_autoventa (con permisos limitados)                                              |
| Password              | Contraseña asignada                                                                     |
| Endpoints disponibles | Login, Logout, Items, BusinessPartners, Orders, Invoices, PriceLists, ItemWarehouseInfo |

> **✓ Información confidencial:** Nunca compartir con Auto Venta: la IP real del servidor SAP, el puerto 50000, la estructura interna de la red ni credenciales de otros usuarios SAP.

---

## 11. Solución de problemas comunes

### 11.1 Error 502.3 Bad Gateway con código 0x80072f8f

**Causa:** ARR no puede validar el certificado SSL de SAP.

**Solución:** importar el certificado de SAP en el almacén de Autoridades Raíz Confiables (ver capítulo 7).

### 11.2 Error 403 Forbidden en endpoints permitidos

**Causa:** la regla del `web.config` no captura correctamente la URL.

**Solución:** revisar el patrón de la regla. Verificar que la URL no tenga slash inicial ni mayúsculas distintas a las del patrón. Verificar también el módulo responsable del error (debe ser `RewriteModule` si el bloqueo es del `web.config`).

### 11.3 Error 401 No Autorizado al hacer Login

**Causa:** credenciales incorrectas o CompanyDB equivocado.

**Solución:** verificar usuario, password y nombre exacto de la base de datos. El nombre de la DB es case-sensitive.

### 11.4 Sesión que expira frecuentemente

**Causa:** timeout de Service Layer demasiado bajo o falta de keep-alive.

**Solución:** implementar reintento automático con relogin en el cliente, o aumentar el timeout en la configuración de SAP Service Layer.

### 11.5 No se puede acceder desde Auto Venta pero sí desde localhost

**Causa:** la IP de Auto Venta no está en la lista `ipSecurity`, o el firewall del DataCenter no tiene abierto el puerto 443.

**Solución:** agregar la IP en el `web.config` y solicitar al proveedor del DC verificar el NAT.

### 11.6 Errores de codificación en el web.config

**Causa:** el archivo fue guardado en codificación incorrecta (ANSI en vez de UTF-8).

**Solución:** abrir en Bloc de notas, hacer Archivo > Guardar como, y seleccionar codificación UTF-8 explícitamente.

---

## 12. Glosario de términos

| Término        | Definición                                                                           |
| -------------- | ------------------------------------------------------------------------------------ |
| ARR            | Application Request Routing. Módulo de IIS que permite funcionar como proxy reverso. |
| B1SESSION      | Cookie de sesión que entrega el Service Layer de SAP tras un Login exitoso.          |
| CompanyDB      | Nombre de la base de datos SAP a la que se conecta el cliente.                       |
| IIS            | Internet Information Services. Servidor web de Microsoft incluido en Windows.        |
| NAT            | Network Address Translation. Técnica que mapea IPs públicas a privadas.              |
| OData          | Protocolo abierto para consumir y modificar datos vía HTTP. Service Layer lo usa.    |
| Proxy reverso  | Servidor intermedio que recibe peticiones y las reenvía a un backend.                |
| Service Layer  | Componente de SAP B1 que expone los objetos de negocio como API REST.                |
| SL             | Acrónimo de Service Layer.                                                           |
| SSL Offloading | Técnica donde el SSL se termina en el proxy y no en el backend.                      |
| URL Rewrite    | Módulo de IIS que reescribe URLs según reglas configurables.                         |
| web.config     | Archivo XML de configuración por sitio en IIS.                                       |

---

_Fin del manual — Versión 1.0 — Junio 2026_
