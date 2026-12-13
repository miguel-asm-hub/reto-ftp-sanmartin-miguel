# UD4.03 — Reto de proyecto: Servidor FTP corporativo

**Alumno:** Miguel Ángel Sanmartín Montoya  
**Módulo:** Servicios en Red (MP0227)  
**Ciclo:** 2º SMR  
**Centro:** IES de Teis  
**Curso:** 2026/2027

## 1. Introducción

En esta práctica se ha configurado un servidor FTP corporativo para Estudio Creativo Galaxia utilizando Ubuntu Server y vsftpd.

## 2. Entorno de trabajo

| Máquina | Dirección IP | Función |
|---|---|---|
| ficheros | 192.168.10.20 | Servidor FTP |
| cliente-ftp | 192.168.10.100 | Cliente FTP |

Las máquinas virtuales están conectadas mediante una red interna de VirtualBox.

## 3. R1 — Repositorio público anónimo

Se ha creado un directorio público en `/srv/ftp/galaxia/publico` que permite a los usuarios anónimos descargar archivos sin autenticarse.

Se han restringido los permisos de escritura, borrado y acceso a directorios superiores.

### Figura 1. Acceso anónimo

![Acceso anónimo](figuras/figura1_anonimo.png)

Comprobación de la descarga permitida y la subida denegada de archivos.

## 4. R2 — Usuario autenticado y enjaulado

Se ha creado el usuario `fotografo` sin acceso interactivo al sistema mediante `/usr/sbin/nologin`.

El usuario está enjaulado en su directorio personal y dispone de una carpeta llamada `reportajes` con permisos de lectura y escritura.

### Figura 2. Usuario fotógrafo

![Usuario fotógrafo](figuras/figura2_fotografo.png)

Comprobación del aislamiento del usuario y de la transferencia correcta de archivos.

## 5. R3 — Transferencia segura mediante FTPS

Se ha generado un certificado digital autofirmado mediante OpenSSL y se ha configurado vsftpd para exigir el cifrado TLS en las conexiones de usuarios locales.

El acceso anónimo de solo lectura se mantiene disponible para la descarga del catálogo público.

### Figura 3. Rechazo de FTP sin cifrado

![Rechazo de FTP sin cifrado](figuras/figura3_rechazo_plano.png)

El servidor rechaza la autenticación del usuario fotografo mediante una conexión sin cifrar.

### Figura 4. Conexión FTPS

![Conexión FTPS](figuras/figura4_tls.png)

Comprobación del establecimiento de una conexión protegida mediante TLS.

## Bitácora de incidencias

Durante el desarrollo de esta práctica no se han producido incidencias técnicas que hayan requerido modificar el procedimiento de despliegue.

La reutilización del entorno de trabajo de las prácticas anteriores ha facilitado la configuración del servicio.

## Conclusión

Se han configurado los tres requisitos del servidor FTP corporativo: acceso público de solo lectura, aislamiento del usuario colaborador y transferencia segura mediante FTPS.
