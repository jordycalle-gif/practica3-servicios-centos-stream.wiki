# Runbook Técnico: Servidor Web Corporativo (HTTP / Apache)

**Responsable Técnico:** Jordy Rolando Calle Calderón  
**Servidor:** `srv-infra-ucuenca.local` (`192.168.100.42/24`)  

---

## 01 Arquitectura y Requisitos

* **Función Operativa:** Publicar un portal web institucional mediante Apache HTTP Server (`httpd`), sirviendo contenido HTML5 personalizado con la identificación del estudiante y recursos multimedia estáticos alojados en `/var/www/html/`.
* **Protocolos y Puertos:** TCP / 80 (HTTP) y TCP / 443 (HTTPS).
* **Demonio del Sistema:** `httpd`.

---

## 02 Despliegue y Configuración

Se instaló el servidor web Apache, se desplegó el recurso gráfico `evidencia.jpg` previamente cargado al servidor y se estructuró el documento raíz `/var/www/html/index.html`:

```bash
# Instalación e inicio del servicio Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# Traslado del recurso multimedia a la raíz documental
sudo mv /home/ftp_estudiante/evidencia_laboratorio.jpg /var/www/html/evidencia.jpg
```

Contenido desplegado en `/var/www/html/index.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Infraestructura Linux - Universidad de Cuenca</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, sans-serif; background-color: #f4f6f9; color: #1f2937; text-align: center; padding: 40px; }
        .card { background: #ffffff; max-width: 720px; margin: auto; padding: 30px; border-radius: 10px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        h1 { color: #003366; }
        img { max-width: 100%; border-radius: 6px; margin-top: 20px; border: 1px solid #d1d5db; }
    </style>
</head>
<body>
    <div class="card">
        <h1>Universidad de Cuenca — Facultad de Ingeniería</h1>
        <h2>Sistemas Operativos I (Linux) | Práctica N.° 3</h2>
        <p><strong>Estudiante:</strong> Jordy Rolando Calle Calderón</p>
        <p><strong>Servidor:</strong> srv-infra-ucuenca.local (192.168.100.42)</p>
        <p>Despliegue operativo bajo CentOS Stream 9 con Firewalld y SELinux en modo Enforcing.</p>
        <img src="evidencia.jpg" alt="Evidencia de despliegue en laboratorio C-007">
    </div>
</body>
</html>
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

Se establecieron los permisos discrecionales (`644`), la propiedad de archivos (`root:root`) y se restauraron las etiquetas de contexto obligatorio de SELinux (`httpd_sys_content_t`) para autorizar la lectura por parte del proceso `httpd`:

```bash
# Permisos de archivo y restauración de contexto SELinux
sudo chown root:root /var/www/html/index.html /var/www/html/evidencia.jpg
sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
sudo restorecon -Rv /var/www/html/

ls -Z /var/www/html/
# Salida:
# unconfined_u:object_r:httpd_sys_content_t:s0 evidencia.jpg
# unconfined_u:object_r:httpd_sys_content_t:s0 index.html

# Apertura de puertos HTTP y HTTPS en Firewalld
sudo firewall-cmd --zone=public --permanent --add-service=http
sudo firewall-cmd --zone=public --permanent --add-service=https
sudo firewall-cmd --reload
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación (QA)
1. **Validación de Cabeceras HTTP:** Ejecución de `curl -I http://192.168.100.42`, obteniendo respuesta `HTTP/1.1 200 OK` con cabecera `Content-Type: text/html; charset=UTF-8`.
2. **Renderizado en Navegador Cliente:** Acceso desde Google Chrome en el equipo anfitrión (`http://192.168.100.42`), verificando la correcta visualización de la página institucional con el nombre **Jordy Rolando Calle Calderón** y la carga íntegra de `evidencia.jpg`.

### Plan de Contingencia / Troubleshooting
* **Incidente:** Error `403 Forbidden` al intentar acceder al recurso multimedia `evidencia.jpg` desde el navegador web.
* **Diagnóstico:** Al trasladar la imagen desde `/home/ftp_estudiante/` mediante el comando `mv`, el archivo conservó su etiqueta SELinux de origen (`user_home_t`), la cual el proceso `httpd` (`httpd_t`) tiene prohibido leer.
* **Resolución Ejecutada:** Ejecución de `sudo restorecon -Rv /var/www/html/` para reasignar el contexto `httpd_sys_content_t` y verificación de permisos `644`, eliminando el error `403 Forbidden`.
