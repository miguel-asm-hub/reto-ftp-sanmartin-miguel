# UD4.03 – Reto de proyecto: Servidor FTP corporativo

## Datos del alumno

- **Alumno:** Miguel Ángel Sanmartín Montoya
- **Ciclo:** 2º de Sistemas Microinformáticos y Redes
- **Módulo:** Servicios en Red (MP0227)
- **Centro:** IES de Teis
- **Curso:** 2026/2027

## 1. Descripción del proyecto

El objetivo de esta práctica es implementar un servidor FTP corporativo para Estudio Creativo Galaxia, una empresa de fotografía y diseño situada en Vigo.

El servidor permite a los clientes descargar documentación pública y a los fotógrafos colaboradores entregar sus reportajes de forma segura, utilizando cuentas autenticadas y conexiones cifradas.

## 2. Entorno de trabajo

Para realizar esta práctica se ha utilizado Ubuntu Server con vsftpd como servidor FTP y VirtualBox como plataforma de virtualización.

| Equipo | Sistema operativo | Dirección IP |
|---|---|---|
| Servidor FTP | Ubuntu Server | 192.168.10.20 |
| Cliente FTP | Ubuntu Server | 192.168.10.100 |

**Nombre del servidor:** ficheros.empresa.test

**Puerto de control FTP/FTPS:** TCP 21.

**Rango de puertos pasivos:** TCP 50000-50100.

## 3. Requisitos implementados

### R1. Repositorio público anónimo

Se ha configurado un directorio público al que pueden acceder usuarios anónimos sin necesidad de autenticarse.

- Descarga de archivos permitida.
- Subida y eliminación de archivos denegadas.
- Usuario anónimo enjaulado en el directorio público.

### R2. Espacio de trabajo para colaboradores

Se ha creado el usuario local `fotografo` con un directorio de trabajo independiente.

- Acceso interactivo al sistema deshabilitado mediante `nologin`.
- Aislamiento mediante chroot.
- Permisos de lectura y escritura en el directorio de reportajes.
- Acceso restringido a los directorios del sistema y de otros usuarios.

### R3. Transferencia segura mediante FTPS

Se ha configurado FTPS explícito mediante un certificado digital autofirmado generado con OpenSSL.

- Cifrado TLS obligatorio para usuarios autenticados.
- Rechazo de conexiones no cifradas mediante el código 530.
- Protección de las credenciales y de las transferencias de archivos.
- Acceso anónimo de solo lectura disponible.

## 4. Procedimiento de despliegue

1. Preparar las máquinas virtuales y configurar la red interna.
2. Instalar el servidor vsftpd y OpenSSL.
3. Crear el directorio público y configurar sus permisos.
4. Habilitar el acceso anónimo de solo lectura.
5. Crear el usuario `fotografo` sin acceso interactivo.
6. Configurar el aislamiento del usuario mediante chroot y los permisos de su directorio de trabajo.
7. Generar el certificado digital autofirmado.
8. Aplicar los archivos de configuración incluidos en el directorio `configs/`.
9. Reiniciar el servicio vsftpd.
10. Comprobar el funcionamiento desde la máquina cliente.

Para instalar los paquetes necesarios:

```bash
sudo apt update
sudo apt install vsftpd openssl -y
```

Para aplicar los cambios de configuración:

```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```

La clave privada del certificado debe generarse en el propio servidor y no debe almacenarse en el repositorio.

## 5. Evidencias

Las capturas de pantalla se encuentran en el directorio `figuras/`.

| Figura | Descripción |
|---|---|
| 1 | Acceso anónimo, descarga permitida y subida denegada. |
| 2 | Usuario fotografo enjaulado y transferencia correcta. |
| 3 | Rechazo de una conexión FTP sin cifrado. |
| 4 | Conexión segura mediante FTPS. |
| 5 | Historial de commits del repositorio Git. |

La explicación del despliegue y la bitácora de incidencias se encuentran en el archivo [memoria.md](memoria.md).

## 6. Estructura del repositorio

```text
reto-ftp-sanmartin-miguel/
├── README.md
├── memoria.md
├── figuras/
│   ├── figura1_anonimo.png
│   ├── figura2_fotografo.png
│   ├── figura3_rechazo_plano.png
│   ├── figura4_tls.png
│   └── figura5_git_log.png
└── configs/
    ├── vsftpd.conf
    └── vsftpd.galaxia.users
```

## 7. Control de versiones

Se ha elegido GitHub como plataforma de alojamiento del repositorio por su facilidad de uso, integración con Git y posibilidad de consultar el historial de cambios.

Durante el desarrollo de la práctica se han realizado commits descriptivos correspondientes a las diferentes sesiones de trabajo.

El historial puede consultarse mediante:

```bash
git log --oneline
```

**Repositorio remoto:** https://github.com/miguel-asm-hub/reto-ftp-sanmartin-miguel

## 8. Conclusión

Con esta práctica se ha implementado un servidor FTP corporativo que permite ofrecer archivos públicos de solo lectura y recibir archivos de colaboradores mediante conexiones seguras. También se ha utilizado Git para documentar y mantener un control de versiones del proyecto.
