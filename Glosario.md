GLOSARIO DEL PROYECTO: S.I.G.S.M. (EQUIPO SONGBIRD)

--- 1. METODOLOGÍA Y GESTIÓN (GITHUB) ---

- SPRINT: Período de tiempo fijo (generalmente 1 semana) en el que el equipo completa un conjunto específico de tareas.
- ISSUE (TICKET): Una unidad de trabajo o tarea registrada en el tablero de GitHub (ej. una funcionalidad, un error o un documento).
- MILESTONE (HITO): Una meta importante que agrupa varios Issues, utilizada para marcar las entregas oficiales de la UTU.
- BRANCH (RAMA): Versión paralela del código. Se usa una rama distinta para cada tarea para no romper la versión principal (main).
- COMMIT: Punto de guardado de los cambios en el código, siempre acompañado de un mensaje descriptivo siguiendo la convención acordada.
- PULL REQUEST (PR): Solicitud formal para unir los cambios de una rama de trabajo a la rama principal, permitiendo la revisión del equipo.

--- 2. INFRAESTRUCTURA Y DESARROLLO (DOCKER/WEB) ---

- DOCKER: Plataforma que empaqueta el software en contenedores para que funcione igual en cualquier computadora.
- CONTENEDOR (CONTAINER): Instancia ligera y aislada donde corre un servicio específico (ej. el servidor web o la base de datos).
- IMAGEN (IMAGE): Plantilla base de solo lectura a partir de la cual se crean los contenedores (ej. php:8.2-apache).
- VOLUMEN (VOLUME): Mecanismo para persistir datos y sincronizar carpetas locales con el contenedor en tiempo real.
- DOCKER COMPOSE: Herramienta para definir y correr aplicaciones multi-contenedor usando un archivo YAML.
- NGINX: Servidor web de alto rendimiento que utilizamos para gestionar el tráfico de entrada.
- REVERSE PROXY (PROXY INVERSO): Configuración de Nginx que recibe las peticiones de los usuarios y las deriva internamente al servicio correcto.
- MARIADB: Motor de base de datos relacional donde se almacena toda la información del sistema.
- MAESTRO-ESCLAVO: Arquitectura de base de datos donde un nodo (maestro) recibe escrituras y otro (esclavo) las replica para respaldo.
- SSL / LET'S ENCRYPT: Protocolos de seguridad que cifran la comunicación (HTTPS). Let's Encrypt es nuestra entidad emisora gratuita.
- SSH (SECURE SHELL): Protocolo que nos permite conectarnos a la terminal de nuestro servidor remoto de forma segura y encriptada para realizar tareas de mantenimiento.

--- 3. TÉRMINOS DE NEGOCIO (S.I.G.S.M.) ---

- S.I.G.S.M.: Acrónimo de "Sistema Informático de Gestión de Servicios Médicos", nombre oficial de nuestro proyecto.
- TRASLADO: Proceso de mover a un paciente entre centros asistenciales o domicilios, que requiere coordinación y recursos.
- PACIENTE BIOLÓGICO: Término utilizado para referirse al paciente real que requiere la asistencia, diferenciándolo de registros administrativos.
- UNIDAD DE ENLACE: Oficina o rol encargado de coordinar la comunicación entre el hospital, las ambulancias y otros centros de salud.
- SAME (Sistema de Atención Médica de Emergencias): Servicio público de emergencias médicas que suele centralizar los despachos de ambulancias.
- HISTORIA CLÍNICA: Registro digital de los eventos médicos del paciente, que nuestro sistema debe alimentar o consultar.
- LOG: Registro histórico y secuencial de todas las acciones realizadas en el sistema por los usuarios (vital para auditoría).