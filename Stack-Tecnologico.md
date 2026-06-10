# Documento de Justificación Tecnológica - S.I.G.S.M. (Hospital de Clínicas)

Este documento detalla y fundamenta las decisiones tecnológicas tomadas para el desarrollo de los módulos de gestión documental y trazabilidad de ambulancias del Hospital de Clínicas, conectando cada herramienta con las necesidades operativas y de infraestructura de la institución. 

A diferencia de entornos genéricos locales, nuestro equipo ha optado por una arquitectura 100% contenerizada basada en Docker Compose para garantizar la paridad absoluta entre los entornos de desarrollo y el futuro despliegue en producción.

### 1. PHP como lenguaje de backend
Para la lógica del servidor, hemos implementado **PHP 8.2** ejecutado sobre un servidor Apache (imagen `php:8.2-apache`). La elección de PHP se fundamenta en las siguientes ventajas estratégicas para el sistema institucional:
* **Compatibilidad y Estandarización:** PHP ofrece una amplia compatibilidad con los servidores GNU/Linux que utiliza el Departamento Técnico de Informática (DTI) del hospital.
* **Madurez y Estabilidad:** Es una tecnología con más de 30 años de uso en sistemas web, lo que garantiza un soporte robusto y gran disponibilidad de recursos documentales.
* **Integración Nativa:** Posee integración directa y nativa con motores de bases de datos como MySQL y MariaDB, simplificando drásticamente el desarrollo y la gestión de conexiones.
* **Arquitectura Modular (Micro Framework Propio):** En nuestro código base hemos diseñado un enrutador y sistema de vistas nativo (patrón MVC en la carpeta `src/Nucleo`), lo que demuestra la capacidad de PHP para integrarse al sistema centralizado existente mediante módulos independientes, ligeros y sin la sobrecarga de frameworks externos.

### 2. MariaDB / MySQL como motor de base de datos
Para el almacenamiento, el proyecto utiliza **MariaDB 10.11** (un fork compatible con MySQL). Esta elección responde a las estrictas exigencias de manejo de datos médicos y logísticos:
* **Persistencia Confiable:** Permite guardar de forma permanente y segura los datos operativos, como la trazabilidad de los traslados, los documentos cargados y las encuestas de pacientes.
* **Integridad y Consistencia:** Al ser una base de datos relacional estricta, garantiza que la información sensible (datos de pacientes, choferes y estados de traslado en tiempo real) mantenga su integridad sin permitir duplicados o inconsistencias.
* **Alineación con Infraestructura:** MariaDB es el motor de base de datos estándar en los entornos de infraestructura Linux, cumpliendo directamente con los requerimientos del DTI.
* **Ecosistema Estable:** La combinación de PHP con MySQL/MariaDB es uno de los *stacks* tecnológicos más establecidos y documentados para el desarrollo web institucional.

### 3. CSS Flexbox y Grid como solución de Frontend (Diseño Responsivo)
Aunque la guía inicial sugiere Bootstrap, nuestro equipo ha optado por implementar un sistema de diseño propio basado en **CSS Flexbox y CSS Grid** (evidenciado en nuestros archivos `globals.app.css` y las plantillas base como `admin.php`). Esta decisión técnica elimina dependencias externas pesadas y aporta las siguientes soluciones:
* **Interfaces para Pacientes (Mobile-first):** Los pacientes acceden a sus documentos y encuestas escaneando un código QR desde sus teléfonos móviles. Utilizando Flexbox, garantizamos interfaces fluidas que se adaptan automáticamente a pantallas pequeñas sin desbordamientos.
* **Interfaces Administrativas (Escritorio):** Para el panel administrativo (ej. vistas de `traslados/inicio.php`), hemos utilizado CSS Grid (clase `.card-grid`) para organizar las tarjetas de traslados activos y listados de documentos, optimizando el espacio visual en monitores de escritorio.
* **Coherencia Visual Personalizada:** Al usar variables CSS nativas (como `--primary-blue`), mantenemos una identidad visual coherente en todo el sistema sin estar atados a los estilos genéricos de frameworks de terceros.

### 4. Control de Versiones y Entorno de Desarrollo
Para garantizar la calidad del código y el trabajo colaborativo fluido:
* **Git y GitHub:** Utilizamos Git para el control de versiones, alojando el código en un repositorio estructurado en GitHub. Esto permite el trabajo en equipo en paralelo, manteniendo un historial claro de los cambios (con autor y fecha) mediante el uso de convenciones de commits (ej: `feat:`, `fix:`).
* **Visual Studio Code (IDE):** Es el entorno recomendado para todo el equipo debido a su extensibilidad. Para mantener la estandarización, exigimos el uso de extensiones clave como **PHP Intelephense** (para autocompletado y detección de errores en el backend), **Docker** (para la gestión rápida de nuestros contenedores locales) y **Prettier** (para unificar el estilo del código frontend).

### 5. Relación explícita entre las tecnologías y las necesidades del sistema
En resumen, nuestro stack tecnológico no fue elegido al azar, sino que cada capa resuelve un requerimiento específico del Hospital de Clínicas:
* **Acceso desde móviles vía QR:** Resuelto mediante nuestro diseño responsivo CSS (Flexbox) con filosofía *mobile-first*, servido dinámicamente por PHP.
* **Gestión administrativa:** Soportada por el backend en PHP y una interfaz de escritorio estructurada con CSS Grid para procesar y mostrar los paneles de control de forma clara y rápida.
* **Persistencia de traslados y documentos:** Garantizada por MariaDB/MySQL mediante una estructura relacional normalizada que asegura que el hospital nunca pierda o duplique un registro clínico o logístico.
* **Trabajo colaborativo profesional:** Posibilitado por la combinación de Docker (entornos idénticos para todo el equipo) y Git/GitHub (historial inmutable y trabajo en ramas).