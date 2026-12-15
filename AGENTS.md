# AGENTS.md — block_validacursos

Guía corta para agentes (y personas) que trabajan en este plugin. CLAUDE.md apunta aquí.

## Qué es
Bloque que valida los cursos contra las normas de UDIMA (fechas, foros, bloque cero, categorías del calificador), permite crear lo que falta con un clic y registra incidencias.

## Dónde vive
- Repo standalone en `~/moodles/plugins/block_validacursos` (GitHub SergioComeron/block_validacursos).
- Enlazado por symlink en `stable_405/moodle/blocks/validacursos` y `stable_502/moodle/public/blocks/validacursos`.
- En Moodle 5.x el código va bajo `public/` y `admin/cli` sigue en la raíz.
- Por el symlink, los endpoints web cargan `config.php` con `require_once(dirname($_SERVER['SCRIPT_FILENAME'], 3) . '/config.php');` (no con `__DIR__` ni `../../config.php`).

## Ramas
- No hay `dev`: ramas de trabajo → PR hacia `master` (rama por defecto y de release, con release-please).
- Commits convencionales (`feat:`, `fix:`…).

## Lint
```bash
cd ~/moodles/plugins/block_validacursos
composer install                         # si falta vendor/
vendor/bin/phpcs --standard=phpcs.xml
vendor/bin/phpcbf --standard=phpcs.xml   # autocorrección
```

## Tests
**No hay tests todavía** (`tests/` no existe). Cuando se añadan:

```bash
# Moodle 5.2 (el init está bajo public/)
cd ~/moodles/stable_502/moodle
php public/admin/tool/phpunit/cli/init.php     # solo si cambia version.php o no aparece la testsuite
vendor/bin/phpunit --testsuite block_validacursos_testsuite
# Moodle 4.5
cd ~/moodles/stable_405/moodle
php admin/tool/phpunit/cli/init.php
vendor/bin/phpunit --testsuite block_validacursos_testsuite
```

Hook pre-push (`bash scripts/install-hooks.sh`): phpcs obligatorio y PHPUnit si encuentra un Moodle con PHPUnit (override de la raíz con variable de entorno, ver `scripts/pre-push`).

Purgar cachés tras cambiar cadenas, plantillas o callbacks: `php admin/cli/purge_caches.php` (en la raíz del Moodle).

## Compilar
No hay AMD.

## Probar en un Moodle y sacar la prueba
- Moodle local: `~/moodles/stable_502/moodle` (5.2, como producción) y `~/moodles/stable_405/moodle` (4.5).
- Los despliegues en los Moodle de pruebas compartidos los hace Sergio; los agentes no entran en servidores.
- **Cada PR lleva una prueba visible** en el apartado «Prueba» de la plantilla: la salida de PHPUnit (y de Behat si lo hay) y, si cambia la interfaz, una captura del Moodle de pruebas con el antes y el después. Que los tests pasen no basta.
- Mientras no haya tests: captura del bloque en un curso y del informe `/blocks/validacursos/report.php`.

## CI
`ci.yml`: push y PR hacia `master`. Sintaxis PHP, phplint, phpcs, phpcpd, validate, savepoints y PHPUnit en 4.5 y 5.2. `release.yml` (release-please) no se toca.

## Qué no se toca
- Todo va por PR hacia la rama de trabajo, con el CI en verde. Nada de merge ni push directo a `dev`, `main` o `master` sin el OK de Sergio.
- No subir `$plugin->version`, ni crear tags o releases, sin el OK de Sergio (dispara el upgrade y los workflows de release).
- Nada de servidores ni producción.
- Sin `Co-Authored-By` en los commits.
- No versionar un `phpunit.xml` propio si el repo no lo tiene ya (moodle-plugin-ci genera el suyo).

## Notas que no se deducen del código
- Namespaces `block_validacursos\local\*` para la lógica y `block_validacursos\output\*` para el renderizado.
- Para comparar nombres, usar `normalizar_para_comparar()` (sin mayúsculas, tildes ni puntos finales).
- SQL compatible con PostgreSQL y MySQL (`$DB->sql_concat()`).
- Cada validación devuelve `[nombre, estado (bool), mensaje, detalle]`.
- Las acciones del bloque usan `optional_param()` + `require_sesskey()` y redirigen tras ejecutarse.
- Tarea programada diaria `validate_all_courses` (cursos visibles y ocultos de las categorías permitidas, sin hijos de metaenlace).
