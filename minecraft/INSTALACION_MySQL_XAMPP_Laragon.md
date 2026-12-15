# Instalación de la base de datos · MinecrEFT

La app usa **una sola base**: `aldea_eft`, con **una sola tabla**: `contratos`.
La clase `config/ConexionBD.java` ya viene configurada para `localhost:3306`, con usuario `root` y sin contraseña.

## Opción A · XAMPP (MariaDB)
1. Abre **XAMPP Control Panel**. En Windows, usa clic derecho → *Ejecutar como administrador*.
2. Pulsa **Start** en **Apache** y en **MySQL**. MySQL debe quedar en verde, en el puerto **3306**.
3. Entra a `http://localhost/phpmyadmin` y abre la pestaña **SQL**, sin elegir ninguna base.
4. Abre `scripts/aldea_eft.sql`, copia **todo** su contenido, pégalo y pulsa **Continuar**.
5. Verifica que existe la base `aldea_eft` con la tabla `contratos` (8 columnas, vacía).

## Opción B · Laragon (MySQL 8)
1. Abre **Laragon** y pulsa **Iniciar todo** (*Start All*).
2. Pulsa **Base de datos** (*Database*) para abrir HeidiSQL y conéctate a la sesión local (root, sin clave).
3. Ve a **Archivo → Cargar archivo SQL…**, elige `scripts/aldea_eft.sql` y ejecuta con **F9**.
4. Pulsa **F5** para refrescar. Debe aparecer la base `aldea_eft` con la tabla `contratos`.

## Comprobar desde Java (Misión 1)
Ejecuta `config/PruebaConexion.java` (clic derecho → *Run*). Debes ver:
`✔ Portal abierto: conectado a la base 'aldea_eft'.`

| Mensaje | Qué hacer |
|---|---|
| `No suitable driver` | Falta `mysql-connector-j` en `pom.xml` o `requires mysql.connector.j;` en `module-info.java`. Recarga Maven. |
| `Communications link failure` | MySQL está apagado: inícialo en XAMPP o Laragon. |
| `Unknown database 'aldea_eft'` | Ejecuta el script `aldea_eft.sql`. |
| `Access denied for user 'root'` | Cambia `USUARIO` o `CLAVE` en `ConexionBD` según tu laboratorio. |
| Otro puerto (ej. 3307) | Cambia `PUERTO` en `ConexionBD`. |

## Consultas útiles para verificar
```sql
USE aldea_eft;
SELECT * FROM contratos ORDER BY id;
SELECT tipo, COUNT(*) FROM contratos GROUP BY tipo;
```
