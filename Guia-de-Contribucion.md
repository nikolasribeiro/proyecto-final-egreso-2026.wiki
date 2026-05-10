# Guía de Contribución (Equipo Songbird)

Para mantener el orden en el código y asegurar que todos sepamos en qué está trabajando el resto del equipo, hemos establecido las siguientes convenciones obligatorias para trabajar con Git y GitHub.

## 1. Flujo de Trabajo (Ramas)

Nunca trabajaremos directamente sobre la rama `main`. Cada nueva funcionalidad, arreglo o documento debe hacerse en una rama independiente.

**Nomenclatura de ramas:**
`tipo/numero-issue-descripcion-corta`

*Ejemplos:*
* `feat/12-login-pacientes`
* `docs/22-manual-instalacion`

## 2. Convención de Commits

Todos los commits deben estar asociados a un Issue (Ticket) del tablero de GitHub Projects. Utilizaremos la convención estándar adaptada para nuestro equipo.

**Formato obligatorio:**
`tipo(#numero_issue): Mensaje descriptivo del cambio`

### Tipos de Commits permitidos:
* **feat**: (Feature) Una nueva funcionalidad para el usuario (ej. crear el stepper de ambulancias).
* **fix**: (Bug Fix) Solución a un error o bug en el código.
* **docs**: (Documentation) Cambios exclusivos en la documentación (README, manuales, PDF, actas).
* **style**: (Style) Cambios de formato que no afectan la lógica (espacios, punto y coma, indentación en HTML/CSS).
* **refactor**: (Refactor) Cambio en el código que no corrige un bug ni añade una funcionalidad (ej. optimizar una función en PHP).
* **chore**: (Chore) Tareas de mantenimiento, actualización de dependencias o configuraciones del entorno (ej. modificar el `docker-compose.yml`).

### Ejemplos de Commits válidos:
- `feat(#14): Agrega vista mobile-first para escaneo de QR`
- `docs(#22): Actualiza diagrama Gantt de la primera entrega`
- `fix(#8): Corrige error de conexión a MariaDB en desarrollo`
- `chore(#2): Añade variable de entorno para phpMyAdmin`

*(Nota: Evitar mensajes vagos como "arregla cosas" o "commit final").*

## 3. Pasos para enviar tu trabajo
1. Asignate el Issue en el tablero de GitHub (Ejemplo: un Issue con ID 12). 
2. Actualiza tu rama principal: `git pull origin main`
3. Crea tu rama de trabajo: `git checkout -B feat/12-mi-tarea`
4. Realiza tus cambios en el código o documentos.
5. Una vez finalizado, guarda tus cambios con `git add -A`
5. Haz tus commits siguiendo la convención: `git commit -m "feat(#12): Agrega formulario"`
6. Sube tus cambios al repositorio: `git push --set-upstream origin feat/12-mi-tarea`
7. Abre un PR (Pull Request) en GitHub para que el equipo lo revise.