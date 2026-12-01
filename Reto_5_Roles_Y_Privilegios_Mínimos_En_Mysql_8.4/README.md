# Reto 5 · Roles y privilegios mínimos en MySQL 8.4

**0377 · ASGBD · 2.º ASIR**

## 1. Finalidad

El objetivo de este laboratorio es aplicar el principio de mínimo privilegio mediante roles de MySQL 8.4 en un entorno aislado (`biblioteca_lab`), sin modificar la base de datos `proyecto_udit`. Se crea `biblioteca_lab` con la tabla `materiales` para simular el catálogo de una biblioteca de aula, definiendo un rol exclusivamente de lectura y una cuenta de servicio limitada por IP, que solo podrá realizar consultas `SELECT` y no tendrá permisos de escritura.

### Datos del entorno

* **Servidor MySQL (VM):** `192.168.56.103` (MySQL 8.4)
* **Cliente DBeaver (equipo físico):** IP origen `192.168.56.1` (interfaz Host-Only)
* **Base de datos de laboratorio:** `biblioteca_lab`
* **Tabla:** `materiales` (`id`, `nombre`, `categoria`) con 4 registros iniciales (`Portátil de aula`, `Cable HDMI`, `Proyector`, `Ratón inalámbrico`)

![Tabla y datos iniciales en biblioteca_lab](img/01_biblioteca_lab.png)

## 2. Rol y privilegio concedido

* **Nombre del rol:** `rol_biblioteca_lectura`
* **Privilegio asignado:** Únicamente `SELECT` sobre la tabla `biblioteca_lab.materiales`.

```sql
CREATE ROLE 'rol_biblioteca_lectura';
GRANT SELECT ON biblioteca_lab.materiales TO 'rol_biblioteca_lectura';
SHOW GRANTS FOR 'rol_biblioteca_lectura';
```

Resultado obtenido en `SHOW GRANTS FOR 'rol_biblioteca_lectura'`:

```sql
GRANT USAGE ON *.* TO `rol_biblioteca_lectura`@`%`
GRANT SELECT ON `biblioteca_lab`.`materiales` TO `rol_biblioteca_lectura`@`%`
```

![Creación del rol y privilegios concedidos](img/02_rol_grants.png)

## 3. Usuario, host y asignación del rol

* **Usuario:** `biblioteca_app`
* **Host permitido:** `192.168.56.1` (IP del equipo cliente en la red de laboratorio; no se usa `%`)
* **Rol asignado:** `rol_biblioteca_lectura` concedido y establecido como rol por defecto (`SET DEFAULT ROLE`).

```sql
CREATE USER 'biblioteca_app'@'192.168.56.1' IDENTIFIED BY '********';
GRANT 'rol_biblioteca_lectura' TO 'biblioteca_app'@'192.168.56.1';
SET DEFAULT ROLE 'rol_biblioteca_lectura' TO 'biblioteca_app'@'192.168.56.1';
SHOW GRANTS FOR 'biblioteca_app'@'192.168.56.1';
```

![Creación del usuario y asignación del rol](img/03_usuario_rol.png)

## 4. Comprobación de la sesión con el usuario `biblioteca_app`

Conectado exclusivamente con la conexión DBeaver del usuario de servicio (`biblioteca_app@192.168.56.1`), separada de la sesión administrativa (`admin_udit@192.168.56.1`):

```sql
SELECT CURRENT_USER();
SELECT CURRENT_ROLE();
SHOW GRANTS;
```

![Conexión administrativa de referencia (admin_udit@192.168.56.1)](img/04_sesion_admin.png)

![alt text](img/05_current_role.png)

![alt text](img/06_show_grants.png)
### Resultados obtenidos

* **`CURRENT_USER()`:** `biblioteca_app@192.168.56.1`
* **`CURRENT_ROLE()`:** `` `rol_biblioteca_lectura`@`%` ``
* **`SHOW GRANTS`:** muestra la asignación del rol por defecto y el privilegio heredado sobre la tabla:

```sql
GRANT USAGE ON *.* TO `biblioteca_app`@`192.168.56.1`
GRANT SELECT ON `biblioteca_lab`.`materiales` TO `biblioteca_app`@`192.168.56.1`
GRANT `rol_biblioteca_lectura`@`%` TO `biblioteca_app`@`192.168.56.1`
```


## 5. Pruebas de permisos

### 5.1. Operación permitida (`SELECT`)

```sql
SELECT * FROM biblioteca_lab.materiales;
```

Funciona correctamente y devuelve los 4 registros de la tabla `materiales`.

![Consulta SELECT permitida](img/07_select_ok.png)

### 5.2. Operaciones denegadas (escritura)

1. **`INSERT`**

   ```sql
   INSERT INTO biblioteca_lab.materiales (nombre, categoria) VALUES ('Tablet', 'Informática');
   ```

   **Error:** `SQL Error [1142] [42000]: INSERT command denied to user 'biblioteca_app'@'192.168.56.1' for table 'materiales'`

   ![INSERT denegado](img/08_insert_denegado.png)

2. **`UPDATE`**

   ```sql
   UPDATE biblioteca_lab.materiales SET categoria='Prueba' WHERE id=1;
   ```

   **Error:** `SQL Error [1142] [42000]: UPDATE command denied to user 'biblioteca_app'@'192.168.56.1' for table 'materiales'`

   ![UPDATE denegado](img/09_update_denegado.png)

3. **`DELETE`**

   ```sql
   DELETE FROM biblioteca_lab.materiales WHERE id=1;
   ```

   **Error:** `SQL Error [1142] [42000]: DELETE command denied to user 'biblioteca_app'@'192.168.56.1' for table 'materiales'`

   ![DELETE denegado](img/10_delete_denegado.png)

## 6. Incidencias y soluciones

1. **Error de autenticación al conectar DBeaver**

   * **Causa:** MySQL 8.4 utiliza el plugin `caching_sha2_password` por defecto y el driver de DBeaver requiere un parámetro adicional para la recuperación de la clave pública.
   * **Solución:** En las propiedades del driver de la conexión en DBeaver se establece `allowPublicKeyRetrieval = true`, evitando recurrir a `mysql_native_password`.

2. **`CURRENT_ROLE()` devolvía `NONE` al iniciar sesión**

   * **Causa:** Aunque se ejecutó `SET DEFAULT ROLE`, una sesión abierta previamente mantenía el estado anterior.
   * **Solución:** Desconectar completamente la conexión de DBeaver y volver a conectar para cargar el rol por defecto en la nueva sesión.

3. **Error de acceso por IP incorrecta**

   * **Causa:** Inicialmente se utilizó la IP de la interfaz WLAN (`10.8.41.238`), pero la máquina virtual en red *Host-Only* (`192.168.56.103`) recibe la conexión con IP de origen `192.168.56.1`.
   * **Solución:** Recrear/configurar el usuario usando la IP real de salida hacia la VM (`'biblioteca_app'@'192.168.56.1'`).

## 7. Conclusión

Se cumple el principio de mínimo privilegio: el usuario de servicio `biblioteca_app` solamente dispone del permiso de lectura (`SELECT`) sobre `biblioteca_lab.materiales` mediante el rol asignado `rol_biblioteca_lectura`, quedando denegadas todas las operaciones de escritura (`INSERT`, `UPDATE` y `DELETE`). Además, la cuenta está restringida a una IP concreta de cliente (`192.168.56.1`), evitando accesos abiertos desde cualquier origen (`%`).