# Manual de usuario — MercadoVecino

## Requisitos

La aplicación requiere conexión a internet para autenticarse y consultar o guardar pedidos en Firebase. El acceso depende de que la cuenta tenga un perfil configurado en la aplicación.

## Crear una cuenta de cliente

1. En la pantalla de acceso, selecciona **Regístrate**.
2. Escribe tu nombre completo, correo electrónico y una contraseña de al menos seis caracteres.
3. Pulsa **Crear cuenta**.
4. Si el registro es correcto, la aplicación inicia sesión y abre la pantalla de inicio.

El registro crea una cuenta de Firebase Authentication y un perfil con rol `cliente`. No se puede elegir el rol de comerciante desde el formulario de registro.

## Iniciar sesión

1. Escribe el correo electrónico y la contraseña de tu cuenta.
2. Pulsa **Entrar**.
3. Si los datos son correctos, se abrirá la pantalla de inicio o la ruta a la que intentabas acceder.

Si aparece un mensaje de error, comprueba los datos ingresados y vuelve a intentarlo. Si la cuenta no tiene un perfil configurado, solicita ayuda al administrador del proyecto.

## Navegar por la aplicación

Abre el menú lateral para acceder a las opciones disponibles para tu sesión. Las rutas y opciones dependen del rol asignado a tu perfil:

- **Cliente:** Inicio, Catálogo y Mis Pedidos.
- **Comerciante:** Inicio, Catálogo y Gestionar Pedidos.

Para volver al inicio, selecciona **Inicio** en el menú.

## Crear un pedido

1. Abre **Mis Pedidos**.
2. Selecciona la opción para crear un pedido.
3. Completa el nombre del producto, la cantidad y la dirección de entrega. Puedes añadir notas si es necesario.
4. Confirma el formulario para guardar el pedido.
5. Si se guarda correctamente, la aplicación muestra una confirmación y vuelve a la lista de pedidos.

Los pedidos nuevos comienzan con estado **Pendiente**.

## Consultar pedidos y su detalle

En **Mis Pedidos** puedes consultar los pedidos asociados a tu cuenta. La lista se actualiza en tiempo real cuando cambian los datos en Firestore.

Selecciona un pedido para abrir su detalle y revisar el producto, la cantidad, la dirección, las notas y el estado actual.

## Cancelar un pedido

Solo puedes cancelar un pedido que todavía esté **Pendiente**:

1. Abre el detalle del pedido.
2. Selecciona la opción para cancelar.
3. Lee el mensaje de confirmación y confirma la acción.

La cancelación cambia el estado a **Cancelado**; el pedido se conserva en el historial y no se elimina físicamente.

## Gestionar pedidos como comerciante

La opción **Gestionar Pedidos** requiere una cuenta cuyo perfil tenga el rol `comerciante`. Si tu cuenta tiene ese rol:

1. Abre **Gestionar Pedidos**.
2. Consulta los pedidos disponibles.
3. Selecciona el siguiente estado permitido para avanzar el pedido.

El flujo permitido es:

`Pendiente → Preparando → En camino → Entregado`

Los cambios se reflejan en tiempo real. La cuenta de comerciante debe ser habilitada por el equipo responsable; no se obtiene seleccionando un rol durante el registro.

## Cerrar sesión

Abre el menú lateral y selecciona **Cerrar sesión**. La aplicación cierra la sesión de Firebase y elimina la sesión local guardada en el dispositivo.

## Si ocurre un error

- Revisa que tengas conexión a internet.
- Verifica que el correo y la contraseña sean correctos.
- Si no puedes acceder a una ruta, confirma con el equipo que tu perfil tenga el rol requerido.
- Si una operación de Firestore es rechazada, contacta al equipo e indica qué acción estabas realizando. No compartas contraseñas ni claves privadas.

## Capturas de la aplicación

Agregar capturas reales de las pantallas de registro, inicio de sesión, lista y detalle de pedidos y gestión de pedidos. Las capturas deben corresponder a la versión entregada y no mostrar credenciales ni datos personales de usuarios reales.