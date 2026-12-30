# Rutas de Arequipa — Política de Privacidad

Última actualización: 30 de diciembre de 2026

[English version](./)

## Introducción

Rutas de Arequipa (`pe.rutasarequipa.app`) es una aplicación desarrollada por George Miguel Puma Salcedo. Para consultas o solicitudes sobre tus datos, escribe a [mathi0369@gmail.com](mailto:mathi0369@gmail.com) o usa el [sitio del desarrollador](https://georgepuma.dev).

## Ubicación

Si das permiso, la aplicación muestra tu ubicación en el mapa y la usa para orientar el viaje. Al iniciar la guía, Android permite que la ubicación siga actualizándose aunque cambies de aplicación o bloquees el teléfono. El seguimiento del viaje termina al pulsar «Finalizar». Puedes usar un origen manual y confirmar las etapas de la guía desde la aplicación. El historial completo del GPS del viaje se procesa en el dispositivo y no se envía a nuestro servidor.

## Mapa, búsqueda y caminatas

En las versiones posteriores a la 0.5.4, el mapa de calles va incluido en la aplicación, y verlo no envía datos a ningún proveedor de mapas. En la versión 0.5.4 y las anteriores, OpenFreeMap recibe solicitudes de teselas para cargar la zona visible. Photon recibe el texto que escribes y un área de referencia en Arequipa. La búsqueda también puede usar el geocodificador de Android como respaldo. OSRM/FOSSGIS recibe por HTTPS el inicio y fin de cada tramo a pie, que pueden incluir un punto derivado de tu ubicación. Estas consultas se usan para sugerir resultados o calcular indicaciones y, en la versión 0.5.4 y las anteriores, para mostrar el mapa.

El dispositivo conserva tu tema, tus lugares guardados y hasta quince lugares recientes. Puedes quitar los lugares guardados desde la app. Para borrar todo el almacenamiento local, usa los ajustes de Android o desinstala la aplicación.

## Reportes voluntarios

Si el envío de reportes está disponible, puedes aportar un comentario sobre una línea, su letrero o una zona de subida o bajada. El servicio Supabase recibe por HTTPS el comentario, la línea y el sentido, el punto del recorrido cuando corresponda y un identificador de sesión anónima. Cuando la verificación de la app está activa, el envío y el retiro pasan por nuestro servidor, que comprueba un token corto de la instalación. Los reportes incluyen fecha y estado de revisión. Esta versión no pide ni envía fotos. Evita escribir nombres, datos de contacto u otra información personal en tu comentario.

Usamos los reportes para corregir y corroborar información del transporte. Solo se muestran públicamente las observaciones aprobadas. Puedes retirar un reporte desde «Acerca de Rutas de Arequipa» → «Mis aportes». El retiro elimina la observación publicada y deja el reporte pendiente de purga. Los reportes pendientes caducan a los 30 días. Las observaciones aprobadas se conservan mientras respalden el catálogo o hasta que se retiren.

## Publicidad y compras

La aplicación puede mostrar un anuncio de apertura (App Open) al iniciar el proceso, no durante la guía de viaje. Los anuncios los sirve Google AdMob. AdMob puede tratar el identificador de publicidad del dispositivo, datos técnicos del aparato e interacciones con el anuncio, según las [políticas de Google](https://policies.google.com/privacy). Puedes desactivar los anuncios con una compra única in-app («Quitar anuncios») gestionada por Google Play Billing; el estado de la compra se restaura con tu cuenta de Google Play.

En algunos países, por ejemplo los del Espacio Económico Europeo, el Reino Unido y Suiza, Google puede pedirte al abrir la aplicación que elijas cómo se usan tus datos para los anuncios. Usamos la plataforma de mensajes para usuarios de Google (UMP) para mostrar ese formulario y consultar el estado de tu elección. En las versiones posteriores a la 0.5.4, la aplicación solo solicita anuncios cuando ese estado lo permite y, cuando corresponda, puedes cambiar tu elección en «Acerca de Rutas de Arequipa» → «Opciones de privacidad de anuncios». El mapa, los recorridos y la guía funcionan igual, elijas lo que elijas. Si compraste «Quitar anuncios», la aplicación no solicita anuncios ni muestra ese formulario al abrirse.

Cuando la compra se verifica en nuestro servidor, la app envía el token de compra de Google Play. El servidor consulta a Google el estado de ese pedido, guarda el token para reconocer la compra y los reembolsos, y devuelve un comprobante firmado que el teléfono guarda. Ese comprobante no incluye tu nombre ni tu correo.

## Integridad de la app y catálogo

La guía y el catálogo de recorridos funcionan sin conexión. El catálogo viaja cifrado dentro de la app y se descifra en el teléfono. Si hay red, la app puede preguntar a nuestro servidor si hay un catálogo más nuevo y, si lo hay, descargarlo por una URL temporal. Esa consulta no envía tu ubicación ni el destino.

Para proteger compras, aportes y actualizaciones de catálogo, la versión de tienda puede pedir a Google Play un token de integridad del dispositivo y de la instalación. El token se envía a nuestro servidor, que lo verifica con Google y emite un permiso de corta duración. Si esa comprobación falla o no hay red, el mapa y la guía siguen disponibles. No usamos esa comprobación para bloquear la consulta de buses.

No usamos un SDK propio de analítica de uso. Para solicitar el acceso, la corrección o la eliminación de los datos de un aporte, escribe a [mathi0369@gmail.com](mailto:mathi0369@gmail.com). Si conservas el código de aporte, inclúyelo para que podamos localizarlo. Conserva en privado tus credenciales y los códigos de sesión.
