# Práctica 3.1: Instalación nativa de Nginx

**Módulo:** Despregamento de Aplicacións Web (Curso 2026-27)  
**Repositorio:** `despr3_instalacion_nativa`  
**Archivo:** `practica1_nginx.md`

---

## Parte 1: Preparar la máquina virtual

### Órdenes ejecutadas en el anfitrión
```bash
# Crear instantánea y clon enlazado
VBoxManage snapshot "Ubuntu-Server-Base" take "base-ud3"
VBoxManage clonevm "Ubuntu-Server-Base" --snapshot "base-ud3" --options link --name "Ubuntu-Server-UD3-Nativo" --register

# Añadir regla de redirección HTTP (8081 -> 80)
VBoxManage modifyvm "Ubuntu-Server-UD3-Nativo" --natpf1 "http-nativo,tcp,,8081,,80"

# Conexión SSH
ssh dawserver@localhost -p 2222
```

### Evidencia: Reglas de redirección de puertos del clon
> *Añade aquí la captura de las reglas de redirección de puertos en VirtualBox (donde se vean SSH `2222 -> 22` y HTTP `8081 -> 80`).*

![Reglas de redirección de puertos](capturas/parte1_redireccion_puertos.png)

### Evidencia: `hostname` y `whoami` en la sesión SSH
```text
# Pega aquí la salida de:
# hostname
# whoami
```

---

## Parte 2: Instalar Nginx

### Instalación y comprobaciones
```bash
sudo apt update
sudo apt install -y nginx
```

### Evidencia: Salida de las órdenes de comprobación
```text
# Pega aquí la salida de:
# nginx -v
# systemctl status nginx --no-pager
# systemctl is-enabled nginx
# sudo ss -tlnp | grep ':80'
# ps -C nginx -o user,pid,cmd
# curl -I http://localhost/
```

### Evidencia: Página *Welcome to nginx!* en el navegador del anfitrión
> *Añade aquí la captura de `http://localhost:8081/` en el navegador.*

![Welcome to nginx](capturas/parte2_welcome_nginx.png)

---

## Parte 3: Dónde está cada cosa

### Evidencia: Exploración de archivos y directorios
```text
# Pega aquí la salida de:
# ls /etc/nginx/
# ls -l /etc/nginx/sites-available/ /etc/nginx/sites-enabled/
# grep -n "include\|^user" /etc/nginx/nginx.conf
# ls -l /var/www/html/
# ls -l /var/log/nginx/
```

### Respuestas
1. **¿Qué líneas de `nginx.conf` hacen que Nginx lea los sitios?**
   > *Escribe aquí tu respuesta.*

2. **¿Qué usuario indica la directiva `user`, y cuál indicaba en la imagen de Docker?**
   > *Escribe aquí tu respuesta.*

---

## Parte 4: El cortafuegos (UFW)

### Órdenes ejecutadas
```bash
sudo ufw status
sudo ufw app list
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

### Prueba con el puerto 80 cerrado
```text
# Pega aquí la salida de:
# curl -I http://localhost/
```

### Apertura del puerto HTTP y nueva comprobación
```bash
sudo ufw allow 'Nginx HTTP'
sudo ufw status verbose
```

### Evidencia: Salida de `ufw status verbose`
```text
# Pega aquí la salida de sudo ufw status verbose
```

### Explicación de qué ocurre en cada prueba
* **Con el puerto 80 cerrado (desde dentro de la VM con `curl` vs. desde el anfitrión en `http://localhost:8081/` con `Ctrl+Shift+R`):**
  > *Escribe aquí tu explicación.*

* **Con el puerto 80 abierto (`sudo ufw allow 'Nginx HTTP'`):**
  > *Escribe aquí tu explicación.*

---

## Parte 5: Subir el sitio al servidor

### Órdenes ejecutadas
```bash
# Desde el anfitrión (en la carpeta padre de sitio):
scp -P 2222 -r sitio dawserver@localhost:~/

# En la VM:
ls -lR ~/sitio
sudo mkdir -p /var/www/sitio
sudo cp -r ~/sitio/. /var/www/sitio/
sudo chown -R root:root /var/www/sitio
sudo find /var/www/sitio -type d -exec chmod 755 {} \;
sudo find /var/www/sitio -type f -exec chmod 644 {} \;
rm -rf ~/sitio
```

### Evidencia: Salida de `ls -lR /var/www/sitio`
```text
# Pega aquí la salida de ls -lR /var/www/sitio
```

---

## Parte 6: Crear y activar el sitio

### Evidencia: Archivo de configuración `/etc/nginx/sites-available/sitio`
```nginx
# Pega aquí el contenido de /etc/nginx/sites-available/sitio
```

### Activación, desactivación de `default` y recarga
```bash
sudo ln -s /etc/nginx/sites-available/sitio /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
curl -s http://localhost/ | grep -i "<title>"
```

### Evidencia: Listado de `/etc/nginx/sites-enabled/`
```text
# Pega aquí la salida de ls -l /etc/nginx/sites-enabled/
```

### Evidencia: Pestaña Red (`F12`) en el navegador
> *Añade aquí la captura de la pestaña Red de las herramientas de desarrollo mostrando códigos de estado y tipos MIME.*

![Pestaña Red](capturas/parte6_devtools_red.png)

### Respuestas
* **¿Se ha borrado la configuración del sitio por defecto?**
  > *Escribe aquí tu respuesta.*

* **¿Cómo lo volverías a activar?**
  > *Escribe aquí tu respuesta.*

---

## Parte 7: Provocar errores y diagnosticarlos

### 1. Recargar frente a reiniciar (error de sintaxis)
```text
# Pega aquí las salidas de:
# sudo nginx -t
# sudo systemctl reload nginx
# curl -I http://localhost/
# sudo systemctl restart nginx
# systemctl status nginx --no-pager
# curl -I http://localhost/
# sudo journalctl -u nginx -n 10 --no-pager
```

**Explicación de la causa:**
> *Explica por qué con `reload` el sitio sigue funcionando pero con `restart` cae.*

*(Recuerda corregir el error de sintaxis y arrancar Nginx con `sudo systemctl start nginx`.)*

---

### 2. Error de permisos (`chmod 600` en `style.css`)
```text
# Pega aquí las salidas de:
# sudo chmod 600 /var/www/sitio/css/style.css
# curl -I http://localhost/css/style.css
# sudo tail -n 3 /var/log/nginx/error.log
```

**Línea del log de errores:**
```text
# Pega aquí la línea concreta de /var/log/nginx/error.log
```

**Explicación de la causa:**
> *Explica por qué falla la carga de la hoja de estilos y qué indica el error.*

*(Recuerda restaurar el permiso con `sudo chmod 644 /var/www/sitio/css/style.css`.)*

---

### 3. Seguimiento de logs en directo
```text
# Pega aquí una muestra de la salida de:
# sudo tail -f /var/log/nginx/sitio.access.log
```

**Explicación:**
> *Explica qué has observado al navegar mientras seguías el log y cómo gestiona el sistema el tamaño de los archivos de log.*

---

## Parte 8: Reinicio de la máquina

### Evidencia: Comprobación tras `sudo reboot`
```text
# Pega aquí la salida de:
# systemctl is-active nginx
# curl -I http://localhost/
```

### Respuesta
* **¿Qué es lo que hace que Nginx vuelva a arrancar?**
  > *Escribe aquí tu respuesta.*

---

## Parte 9: Comparar con los contenedores

### Tabla comparativa

| Aspecto | Instalación nativa | Contenedor |
| :--- | :--- | :--- |
| Orden de instalación | | |
| Versión de Nginx instalada y quién decide cuál es | | |
| Arrancar, detener y recargar | | |
| Arranque automático con el sistema | | |
| Archivo de configuración del sitio | | |
| Raíz de documentos | | |
| Usuario de los procesos trabajadores | | |
| Ubicación de los logs | | |
| Cómo se abre el puerto | | |
| Cómo se actualiza a una versión nueva | | |
| Cómo se deja todo como estaba | | |

### Preguntas de reflexión

1. **¿Qué pasos has tenido que hacer aquí que el contenedor te daba resueltos?**
   > *Escribe aquí tu respuesta razonada.*

2. **Un compañero necesita tener exactamente el mismo servidor. ¿Qué tendría que hacer en cada caso?**
   > *Escribe aquí tu respuesta razonada.*

3. **¿En qué situación elegirías una instalación nativa y en cuál, contenedores?**
   > *Escribe aquí tu respuesta razonada.*

---

## Incidencias encontradas y soluciones

* **Incidencia 1:** *(Describe si tuviste algún problema, por ejemplo con el proxy del instituto, permisos, caché, etc., y cómo lo resolviste. Si no hubo incidencias, indícalo.)*
