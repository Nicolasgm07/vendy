# Definition of Done – Vendy

Este documento recoge lo que tiene que cumplir cualquier tarea para que la dé por terminada
y la mueva a la columna **Done** del tablero. Si falla algún punto, la tarea vuelve a
**In Progress**.

## 1. Criterios de aceptación
- [ ] Se cumplen todos los escenarios Gherkin de la historia (los de éxito y los de error).
- [ ] He probado cada escenario a mano y he dejado capturas en la Pull Request.

## 2. Estilo y limpieza del código
- [ ] El código pasa PHPCS (estándar PSR-12) sin errores.
- [ ] No hay `var_dump()`, `print_r()`, `die()` ni `console.log()` olvidados.
- [ ] El código respeta la estructura por capas: router → controlador → servicio → repositorio.

## 3. Arquitectura y seguridad
- [ ] Todas las entradas del usuario se validan en el servidor (tipos, longitudes y valores permitidos).
- [ ] Todas las consultas SQL usan sentencias preparadas con PDO. Nada de concatenar variables.
- [ ] Los errores se devuelven en formato RFC 7807 y con el código HTTP correcto (400, 401, 403, 404, 422…).
- [ ] Las contraseñas se guardan con `password_hash()`.

## 4. Pruebas
- [ ] La lógica nueva de los servicios tiene pruebas unitarias con PHPUnit.
- [ ] Toda la batería de pruebas pasa en local (`composer test` en verde).
- [ ] La interfaz se ve bien en 360 px (móvil) y en 1920 px (escritorio).

## 5. Control de versiones
- [ ] El trabajo está en su propia rama `feature/<nº-issue>-<descripcion>`.
- [ ] Los commits siguen el formato semántico (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`…).
- [ ] La rama está actualizada con los últimos cambios de `main`.
- [ ] Si la tarea cambia la base de datos, `database/schema.sql` está actualizado.

## 6. Revisión e integración
- [ ] He abierto una Pull Request con la plantilla del repositorio y `Closes #<nº>` en la descripción.
- [ ] El pipeline de GitHub Actions termina en verde.
- [ ] La PR está revisada con esta lista y aprobada antes del merge.
- [ ] Después del merge, la aplicación arranca bien con `docker compose up`.

---

**Firmado:** Nicolás González Muñoz – Responsable del proyecto (proyecto individual)
