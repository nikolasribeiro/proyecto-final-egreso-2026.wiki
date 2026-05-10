- **Backend & Servidores**
* **Lenguaje:** PHP 8.2.
* **Servidor Web (Aplicación):** Apache (integrado en la imagen base de PHP, con el módulo `rewrite` activado para el enrutamiento).
* **Proxy Inverso:** Nginx (versión Alpine, encargado de recibir el tráfico en el puerto 80 y derivarlo a Apache o a phpMyAdmin).

**Base de Datos**
* **Motor:** MariaDB 10.11.
* **Interfaz de Administración:** phpMyAdmin.
* **Driver de conexión:** PDO_MYSQL (instalado explícitamente en el contenedor de PHP).

- **Infraestructura & DevOps**
* **Contenerización:** Docker.
* **Orquestación local:** Docker Compose (con soporte previsto para Podman Compose).

- **Frontend**
* **Estructura:** HTML5 básico (presente en los archivos dentro de la carpeta `src/Views/`).
* **CSS:** 
* **JavaScript:** 