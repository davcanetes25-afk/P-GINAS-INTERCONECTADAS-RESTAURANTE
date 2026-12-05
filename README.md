# Lunch Go

Aplicación web de demostración para reservar almuerzos y registrar su entrega.
Está construida con HTML, CSS y JavaScript, y usa Bootstrap 5.3.9 para el diseño
adaptable. No requiere servidor propio.

## Ejecutar el proyecto

Abre `index.html` en un navegador o inicia un servidor estático desde la carpeta
del proyecto (por ejemplo, con la extensión Live Server de VS Code). Los datos
se guardan en el `LocalStorage` del navegador; por eso, cada navegador mantiene
su propio conjunto de usuarios, menú y reservas.

Bootstrap se carga desde jsDelivr, por lo que se necesita conexión a internet
para descargar sus estilos y componentes.

### Cuentas de demostración

| Rol | Correo | Contraseña | Cédula |
| --- | --- | --- | --- |
| Empleado | `empleado@lunchgo.com` | `Empleado123` | `1-0123-4567` |
| Empleado | `maria@lunchgo.com` | `Empleado123` | `2-0234-5678` |
| Empleado | `jose@lunchgo.com` | `Empleado123` | `3-0345-6789` |
| Administrador | `admin@lunchgo.com` | `Admin123` | `9-0000-0001` |

Para confirmar una recogida, el empleado debe tener una reserva activa para el
día actual. La página **Recogida** busca al usuario por su cédula y cambia el
estado de su reserva de `reservada` a `entregada`.

## Estructura del proyecto

| Archivo | Responsabilidad |
| --- | --- |
| `index.html` | Inicio de sesión y simulación de recuperación de contraseña. |
| `empleado.html` | Menú diario, selección y reserva de almuerzo; muestra las reservas del empleado. |
| `administrador.html` | Estadísticas, configuración de proteína, administración del menú y control de entregas. |
| `qr.html` | Confirmación de recogida mediante cédula; el lector QR no está implementado. |
| `historial.html` | Historial de reservas y filtros; el contenido depende del rol. |
| `css/estilos.css` | Variables visuales, componentes, diseño adaptable y estilos compartidos. |
| `js/auth.js` | Datos iniciales, sesión, control de acceso, almacenamiento y utilidades compartidas. |
| `js/empleado.js` | Comportamiento de la página del empleado y ciclo de reserva/cancelación. |
| `js/administrador.js` | Comportamiento del panel administrativo. |
| `js/qr.js` | Validación de cédula y registro de recogidas. |
| `js/historial.js` | Visibilidad, filtrado y representación del historial. |
| `js/nav.js` | Menú hamburguesa compartido para pantallas pequeñas. |
| `assets/almuerzos/` | Imágenes locales utilizadas por el menú y la interfaz. |

Los scripts de cada página usan los elementos HTML identificados por sus
atributos `id`. Carga `js/auth.js` antes de los scripts de página: inicializa
los datos y define las funciones compartidas que estos utilizan.

## Datos y almacenamiento

`js/auth.js` guarda los datos en estas claves de `LocalStorage`:

| Clave | Contenido |
| --- | --- |
| `lg_usuarios` | Usuarios y credenciales de demostración. |
| `lg_menu` | Platos disponibles, incluidos categoría, descripción, acompañamientos y estado activo. |
| `lg_reservas` | Reservas y su estado de entrega. |
| `lg_proteina_dia` | Nombre, descripción y emoji de la proteína del día. |
| `lg_sesion` | Datos del usuario autenticado, sin contraseña. |

Una reserva incluye su identificador, el empleado, el plato, la fecha, la hora
de creación, el estado y, si fue entregada, la fecha y hora de entrega. Los
estados utilizados por la aplicación son `reservada`, `entregada` y
`cancelada` (también se contempla `pendiente` en las vistas).

Las funciones compartidas de `auth.js` inicializan y leen/escriben estos datos,
autentican usuarios, verifican roles, formatean fechas y generan identificadores.
Las páginas usan dichas funciones para mantener el mismo formato de datos.

## Flujo principal

1. El usuario inicia sesión y es dirigido al panel que corresponde a su rol.
2. El empleado selecciona un plato y confirma una reserva dentro del horario
   de 08:00 a 10:00. Solo se permite una reserva activa por empleado y día.
3. La reserva puede cancelarse hasta las 10:30.
4. En **Recogida**, se valida la cédula y la reserva del día. Una reserva
   entregada no puede confirmarse por segunda vez.
5. El administrador puede gestionar platos y proteína, consultar estadísticas
   del día y revisar las entregas. El historial permite filtrar por fecha,
   estado y nombre del almuerzo.

## Alcance de la demostración

La autenticación, las credenciales y las reservas se simulan en el navegador.
`LocalStorage` no es una base de datos compartida ni un mecanismo seguro de
autenticación; los datos pueden ser modificados por el usuario del navegador.
La recuperación de contraseña también es solo una simulación. Para un entorno
real se requiere un servidor, autenticación segura y almacenamiento centralizado.
