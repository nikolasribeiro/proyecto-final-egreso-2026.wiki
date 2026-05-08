### 1. `.env.example`
* **Descripción:** Es una plantilla de texto plano con variables de entorno.
* **Propósito:** Indicar qué parámetros (puertos, credenciales de MariaDB, variables de entorno de PHP) necesita la aplicación para funcionar.
* **Qué resuelve:** Previene que las contraseñas reales y datos sensibles se suban por accidente al repositorio público.
* **Por qué es necesario para este proyecto:** Permite que cada integrante del equipo clone el proyecto y configure su propio entorno local (creando su propio archivo `.env`) sin interferir con las contraseñas de los demás.
* **Explicación técnica:** Docker Compose y los contenedores leen el archivo `.env` definitivo para inyectar estos valores en tiempo de ejecución. Además, define si PHP corre en entorno de desarrollo (`development`) o producción.
* **Ejemplo cotidiano:** Es como un formulario en blanco de un contrato. Tiene los espacios (nombre, firma) listos para llenarse, pero se entrega vacío para que cada persona lo complete de forma privada en su casa.

### 2. `.gitignore`
* **Descripción:** Un archivo de configuración oculto para Git.
* **Propósito:** Decirle explícitamente a Git qué archivos o directorios no debe rastrear ni subir al repositorio (en este caso, ignora el archivo `.env` real).
* **Qué resuelve:** Evita la filtración de credenciales y archivos basura generados por el sistema operativo.
* **Por qué es necesario para este proyecto:** Es la primera y más importante barrera de ciberseguridad del repositorio para evitar que las claves de la base de datos terminen expuestas en GitHub.
* **Explicación técnica:** Cuando ejecutas `git add .`, el motor de Git lee este archivo y excluye automáticamente cualquier coincidencia exacta o patrón listado en él.
* **Ejemplo cotidiano:** Es como decirle al personal de limpieza: "Ordena todo el cuarto, pero ignora por completo lo que hay adentro de la caja fuerte".

### 3. `Dockerfile`
* **Descripción:** Un script con las instrucciones paso a paso para construir la imagen del contenedor web del proyecto.
* **Propósito:** Tomar una imagen base (`php:8.2-apache`) y personalizarla instalando las extensiones necesarias.
* **Qué resuelve:** Elimina el clásico problema de "en mi máquina sí funciona". 
* **Por qué es necesario para este proyecto:** Asegura que todos en el equipo tengan exactamente el mismo entorno, la misma versión de PHP y las mismas extensiones habilitadas, sin importar si usan Windows, Mac, o Linux con Podman.
* **Explicación técnica:** Utiliza directivas como `FROM` para la imagen base, y `RUN` para compilar e instalar la extensión `pdo_mysql` (vital para que PHP hable con MariaDB) y para activar el módulo `rewrite` de Apache (`a2enmod rewrite`), el cual es obligatorio para que funcione el enrutador.
* **Ejemplo cotidiano:** Es una receta de cocina automatizada. Le dice a la computadora: "Comprá una cocina pre-armada, instalale este horno específico y encendé el extractor de aire".

### 4. `README.md`
* **Descripción:** La portada principal y el manual de uso del repositorio.
* **Propósito:** Presentar el proyecto, listar a los integrantes y detallar los pasos para levantar la infraestructura.
* **Qué resuelve:** Evita que el resto del equipo o los profesores de UTU tengan que adivinar cómo ejecutar la aplicación.
* **Por qué es necesario para este proyecto:** Estandariza el proceso de "onboarding" al código, proporcionando los comandos exactos de terminal.
* **Explicación técnica:** Escrito en lenguaje de marcado Markdown, provee instrucciones claras sobre cómo clonar el repo y levantar los contenedores usando `docker-compose up -d` o su equivalente en Podman.
* **Ejemplo cotidiano:** Es el manual de instrucciones que viene cuando compras un mueble, que te dice exactamente qué herramientas necesitás y qué paso hacer primero para armarlo.

### 5. `docker-compose.yml`
* **Descripción:** Archivo de orquestación de servicios en formato YAML.
* **Propósito:** Definir toda la topología de la aplicación: el servidor Nginx (proxy), Apache+PHP (web), MariaDB (db) y phpMyAdmin.
* **Qué resuelve:** Automatiza la creación, conexión y arranque de múltiples contenedores de forma simultánea.
* **Por qué es necesario para este proyecto:** Permite levantar todo el ecosistema de desarrollo con un solo comando, mapeando los volúmenes para que los cambios en el código (`./src`) se vean reflejados en tiempo real sin tener que reconstruir la imagen constantemente.
* **Explicación técnica:** Define una red interna aislada. Establece jerarquías de arranque (`depends_on`), mapea los puertos del host hacia los contenedores e inyecta las variables de entorno de la base de datos persistiendo la información mediante volúmenes de Docker (`mariadb_data`).
* **Ejemplo cotidiano:** Es el director de una orquesta. Le indica a los violines (Nginx), a los vientos (PHP) y a la percusión (MariaDB) dónde sentarse, cómo comunicarse entre ellos y en qué momento empezar a tocar.

### 6. `nginx/default.conf`
* **Descripción:** Archivo de configuración del servidor Nginx actuando como Reverse Proxy (Proxy Inverso).
* **Propósito:** Recibir todo el tráfico entrante por el puerto 80 y derivarlo al contenedor correcto.
* **Qué resuelve:** Permite tener diferentes servicios (la web principal y el gestor de base de datos) corriendo simultáneamente y respondiendo en el mismo puerto según la URL que se pida.
* **Por qué es necesario para este proyecto:** Ordena el flujo de red. Aisla a Apache y a phpMyAdmin para que no queden expuestos directamente al exterior.
* **Explicación técnica:** Nginx escucha peticiones en `localhost`. Si la ruta es `/`, hace un `proxy_pass` hacia el contenedor de Apache. Si es `/phpmyadmin/`, lo deriva al contenedor de base de datos. Además, inyecta las cabeceras `X-Real-IP` y `X-Forwarded-For` para que PHP no pierda la dirección IP original del cliente final.
* **Ejemplo cotidiano:** Es el recepcionista de un hotel. Tú entrás por la puerta principal y, dependiendo de lo que busques, te deriva amablemente al restaurante (la app) o a la sala de administración (phpMyAdmin).

### 7. `src/.htaccess`
* **Descripción:** Archivo de configuración a nivel de directorio para el servidor web Apache.
* **Propósito:** Controlar el comportamiento de Apache para redirigir el tráfico y manejar URLs limpias.
* **Qué resuelve:** Permite implementar un sistema de "URLs amigables" ocultando la terminación `.php` y previniendo que los usuarios listen los directorios del servidor.
* **Por qué es necesario para este proyecto:** Es la pieza fundamental que hace posible el patrón arquitectónico "Front Controller", donde todo el tráfico debe pasar obligatoriamente por un único archivo.
* **Explicación técnica:** Apaga las firmas del servidor (`ServerSignature Off`) por seguridad. Activa el motor de reescritura (`RewriteEngine On`). Luego establece condiciones: si la URL solicitada no es un archivo físico existente (`!-f`) ni un directorio existente (`!-d`), redirige transparentemente esa petición hacia `index.php` (`RewriteRule ^ index.php [QSA,L]`) preservando la ruta original.
* **Ejemplo cotidiano:** Es el clasificador automático de una oficina de correos. Si llega un paquete con una dirección desconocida, en lugar de devolverlo, se lo manda directamente a la oficina del gerente principal (`index.php`) para que él resuelva qué hacer.

### 8. `src/index.php`
* **Descripción:** El "Front Controller" o Enrutador Central de la aplicación.
* **Propósito:** Ser el único punto de entrada de código PHP del sistema. Inicializa la sesión, la seguridad, las clases y enruta al usuario al controlador correcto.
* **Qué resuelve:** Centraliza la lógica. Evita tener que repetir código de seguridad, conexión a base de datos o sesiones en cada página individual.
* **Por qué es necesario para este proyecto:** Define la columna vertebral del micro-framework desarrollado desde cero para el proyecto.
* **Explicación técnica:** 1. Oculta errores en pantalla y establece cabeceras estrictas (CSP, X-Frame-Options) para evitar ataques como XSS o Clickjacking.
  2. Utiliza `spl_autoload_register` para cargar dinámicamente las clases (namespaces) sin necesidad de hacer cientos de `require_once`.
  3. Inicia las sesiones de forma segura y captura cualquier excepción global devolviendo un error 500 controlado.
  4. Lee la URL (`REQUEST_URI`) y el método (GET/POST), y mediante un `switch` decide qué clase Controlador debe instanciarse.
* **Ejemplo cotidiano:** Es la centralita telefónica inteligente de una gran empresa. Atiende todas las llamadas, aplica protocolos de seguridad básicos y, dependiendo del número que marcaste, te transfiere a la sección correspondiente.

### 9. `src/Controllers/IndexController.php` & `ErrorsController.php`
* **Descripción:** Clases que actúan como Controladores dentro del patrón MVC (Modelo-Vista-Controlador).
* **Propósito:** Contener la lógica de qué hacer cuando el usuario visita la página de inicio o cuando se genera un error (como un 404 No Encontrado o 500 Error de Servidor).
* **Qué resuelve:** Separa estrictamente la lógica de la aplicación (el cerebro) del diseño visual (el HTML).
* **Por qué es necesario para este proyecto:** Permite un código mucho más ordenado, mantenible y escalable.
* **Explicación técnica:** El `IndexController` tiene un método `index()` que llama a la clase estática `View::render()`. Si algo falla, el bloque `try/catch` lo captura e invoca internamente a la vista de error. `ErrorsController` cumple la misma función pero dedicada exclusivamente a renderizar excepciones.
* **Ejemplo cotidiano:** Son los mozos del restaurante. Toman el pedido que entró por la puerta principal (Enrutador), buscan los ingredientes (Modelos, si los hubiera) y le entregan el plato preparado al cliente (Vista).

### 10. `src/Core/Session.php`
* **Descripción:** Una clase centralizada enfocada en la seguridad de las sesiones de PHP.
* **Propósito:** Fortalecer las cookies de sesión y manejar la autenticación previniendo vulnerabilidades comunes.
* **Qué resuelve:** Las sesiones por defecto de PHP son vulnerables a robos. Esta clase cierra esas brechas de seguridad.
* **Por qué es necesario para este proyecto:** Es crítico para cualquier sistema que maneje inicio de sesión o protección de rutas privadas, garantizando una postura de ciberseguridad profesional.
* **Explicación técnica:** Obliga el uso exclusivo de cookies (`session.use_only_cookies`). Configura parámetros estrictos (`httponly`, `samesite=Strict`, y `secure` si la variable de entorno detecta producción). Además, implementa la regeneración del ID de sesión cada 15 minutos para evitar ataques de fijación de sesión (Session Fixation) y provee métodos para generar/validar tokens CSRF para los formularios.
* **Ejemplo cotidiano:** Es el departamento de seguridad del casino. No solo te da una ficha al entrar (la cookie), sino que te la cambia de color cada 15 minutos por si alguien te la copió, y los guardias evitan que cualquiera pueda sacar la mano y tocar tus fichas.

### 11. `src/Core/View.php`
* **Descripción:** Un renderizador básico de vistas.
* **Propósito:** Encargarse de incluir los archivos HTML correspondientes y pasarles variables desde los Controladores.
* **Qué resuelve:** Evita escribir rutas físicas relativas y complejas a lo largo de toda la aplicación.
* **Por qué es necesario para este proyecto:** Estandariza la forma en que el back-end le habla al front-end.
* **Explicación técnica:** Es una clase con un método estático `render($template, $args)`. Toma el arreglo de variables `$args` y usa la función nativa `extract()` de PHP para convertirlas en variables locales disponibles para el archivo `.php` que luego es requerido utilizando una ruta absoluta dinámica.
* **Ejemplo cotidiano:** Es el proyector de un cine. El Controlador le indica "reproducí la película de inicio", y este componente sabe exactamente en qué estante de la sala de proyección buscar la cinta y mostrarla en la pantalla.

### 12. `src/Views/` (Carpeta de vistas: `index.php`, `errors/not_found.php`, `errors/server_error.php`)
* **Descripción:** Son los archivos de la capa de Presentación.
* **Propósito:** Contener exclusivamente la estructura HTML, CSS y el texto que el usuario visualizará.
* **Qué resuelve:** Mantiene el HTML limpio y separado de la lógica dura de PHP.
* **Por qué es necesario para este proyecto:** Es la interfaz gráfica que evaluarán los docentes y con la que interactuarán los usuarios finales.
* **Explicación técnica:** Son archivos que mezclan HTML5 semántico con pequeñas inserciones de código `<?php ?>` solo para imprimir variables o realizar bucles básicos. Tienen etiquetas meta para garantizar responsividad (`viewport`).
* **Ejemplo cotidiano:** Es la fachada, la pintura, los cuadros y los sillones de una casa. Toda la infraestructura anterior eran caños, cimientos y cables eléctricos; esto es lo que la gente finalmente ve y disfruta.