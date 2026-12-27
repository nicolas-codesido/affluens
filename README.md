# Affluens

Aplicación web para que una asesoría financiera con varias sucursales gestione usuarios, clientes y citas, y compare sus resultados en un panel de estadísticas.

Proyecto final del ciclo de Desarrollo de Aplicaciones Web (DAW).

[![Demostración de Affluens](https://img.youtube.com/vi/rj3bEmc5n8c/0.jpg)](https://www.youtube.com/watch?v=rj3bEmc5n8c)

*Pulsa en la imagen para ver la demostración en vídeo.*

## Problema

Muchas asesorías combinan hojas de cálculo, agendas y correo. Así es difícil coordinar a los asesores y comparar sucursales.

## Qué incluye

- **Roles jerárquicos** (super, manager y asesor), cada uno con su panel.
- **Activación de cuentas por correo**.
- **Calendario de citas** interactivo.
- **Estadísticas** de patrimonio, clientes y perfiles de riesgo por sucursal.

![Panel de estadísticas de Affluens](docs/estadisticas.png)

## Análisis de datos con SQL

El panel de estadísticas se calcula con consultas a MySQL. Por ejemplo, el patrimonio medio y el número de clientes por sucursal:

```sql
SELECT
    s.nombre AS sucursal,
    COALESCE(AVG(c.patrimonio), 0) AS patrimonio_medio,
    COUNT(c.id) AS total_clientes
FROM sucursales s
LEFT JOIN usuarios u ON s.id = u.sucursal_id AND u.rol IN ('asesor', 'manager')
LEFT JOIN clientes c ON u.id = c.usuario_id
GROUP BY s.id, s.nombre
ORDER BY patrimonio_medio DESC;
```

Se usa `LEFT JOIN` para que también aparezcan las sucursales que aún no tienen clientes.

## Tecnologías

- PHP y MySQL (PDO con consultas preparadas)
- JavaScript, jQuery, FullCalendar y Chart.js
- HTML5 y CSS3
- PHPMailer

## Instalación

1. Clonar el repositorio dentro de `htdocs/` (XAMPP) y arrancar Apache y MySQL.
2. Importar `database.sql` desde phpMyAdmin. Para tener datos de ejemplo, importar después `insertStats.sql`.
3. Revisar la conexión en `includes/database.php`.
4. Descargar [PHPMailer](https://github.com/PHPMailer/PHPMailer) y copiar `PHPMailer.php`, `SMTP.php` y `Exception.php` (carpeta `src/`) en `vendor/phpmailer/`. No está incluido en el repositorio.
5. Para probar los correos de activación hace falta un servidor SMTP local en el puerto 1025, como [Mailpit](https://mailpit.axllent.org/).
6. Abrir `http://localhost/<carpeta-del-proyecto>/index.php`.

El administrador inicial es `super` / `super`. Las cuentas de ejemplo de `insertStats.sql` usan la contraseña `password`. Son solo para uso local.

## Documentación

La memoria completa, con diagramas y manual de usuario, está en [ProyectoAffluens.pdf](ProyectoAffluens.pdf).
