# QR Scanner — Política de Privacidad

Última actualización: 9 de junio de 2026

🌐 [English version](./)

## 1. Introducción

QR Scanner es desarrollada por George Mathias, desarrollador individual. Esta política de privacidad se aplica a la aplicación móvil "QR Scanner" (application ID `dev.mathi031.qrscanner`), distribuida a través de Google Play Store.

QR Scanner está diseñada con la privacidad como prioridad. La aplicación funciona completamente sin conexión y no tiene permiso para acceder a internet. Ningún dato sale de tu dispositivo. No operamos ningún servidor y nunca vemos, recibimos ni almacenamos nada de lo que escaneas.

## 2. Resumen (TL;DR)

- No recolectamos ninguna información personal.
- La aplicación funciona totalmente sin conexión; no tiene permiso para acceder a internet.
- Los fotogramas de la cámara se procesan en tu dispositivo y se descartan de inmediato.
- El historial de escaneos se guarda localmente en tu dispositivo y puedes borrarlo en cualquier momento.
- Sin analíticas, sin publicidad, sin rastreadores de terceros.

## 3. Información que No Recolectamos

La aplicación no recolecta ninguna información personal. En concreto, no recolectamos:

- Ningún nombre, ningún correo electrónico, ninguna cuenta de ningún tipo.
- Ningún identificador de dispositivo (ni ID de publicidad, ni Android ID, ni IMEI).
- Ningún dato de ubicación.
- Ninguna analítica de uso.
- Ningún informe de errores.

No existe en la aplicación ningún mecanismo para enviar esta información a ninguna parte. La aplicación no puede acceder a internet.

## 4. Datos Almacenados Localmente en Tu Dispositivo

Algunos datos se almacenan localmente en tu dispositivo para que la aplicación pueda funcionar. Según las definiciones de Seguridad de los Datos de Google, esto no constituye "recolección", porque los datos nunca salen de tu dispositivo y nosotros nunca tenemos acceso a ellos. Los detallamos aquí por total transparencia.

- **Historial de escaneos**: el contenido de los códigos QR que escaneas, una marca de tiempo, el origen (cámara o galería) y un indicador de favorito. Se almacena en una base de datos SQLite local gestionada por Room.
- **Preferencias**: tus opciones para "Guardar historial" y "Excluir Wi-Fi del historial". Se almacenan en Android DataStore.

Estos datos solo son accesibles para la propia aplicación, dentro del sandbox de aplicaciones de Android. Se eliminan automáticamente cuando desinstalas la aplicación.

## 5. Permiso de Cámara

La aplicación solicita el permiso de cámara para poder detectar códigos QR en vivo desde el visor.

Cómo se usa la cámara: cada fotograma se analiza en memoria con el escáner de códigos de ML Kit en el dispositivo y luego se descarta de inmediato. No se graba video, no se guardan imágenes y no se transmite nada a ningún servidor.

Puedes revocar el permiso de cámara en cualquier momento desde los ajustes del sistema Android. Si lo haces, la aplicación aún podrá escanear códigos QR a partir de imágenes de tu galería.

## 6. Contenido Escaneado

Cuando escaneas un código QR:

- El código se decodifica en el dispositivo.
- Si "Guardar historial" está activado, el resultado se guarda localmente junto con su marca de tiempo.
- Si el código QR contiene credenciales de Wi-Fi y "Excluir Wi-Fi del historial" está activado (esta es la opción por defecto), el resultado **no** se guarda.
- Puedes borrar entradas individuales o todo tu historial en cualquier momento desde la pantalla de Historial o desde Ajustes.

## 7. Servicios de Terceros

La aplicación no utiliza ningún servicio de terceros que transmita datos. En concreto:

- **ML Kit Barcode Scanning** se usa en su variante "bundled". El modelo de detección está incrustado en el paquete de la aplicación (APK) y se ejecuta enteramente en tu dispositivo. No realiza ninguna llamada a servidores de Google.
- Ningún SDK de analíticas (ni Firebase Analytics, ni Mixpanel, ni Amplitude — ninguno).
- Ningún SDK de publicidad.
- Ningún SDK de informes de errores.

## 8. Acciones Activadas por el Contenido Escaneado

Cuando tocas una acción contextual en la pantalla de resultado, la aplicación cede el control a tu sistema operativo mediante un Intent de Android:

- **Abrir enlace** lanza un Intent `ACTION_VIEW` a tu navegador del sistema.
- **Llamar** lanza un Intent `ACTION_DIAL` al marcador del teléfono.
- **Enviar correo** lanza un Intent `ACTION_SENDTO` a tu cliente de correo.
- **Conectar a Wi-Fi** usa la API de Android para sugerir redes.
- **Compartir** lanza un Intent `ACTION_SEND` al menú de compartir del sistema.

Importante: una vez que el control pasa a otra aplicación (tu navegador, marcador, cliente de correo o destino de compartir), esa aplicación opera bajo **su propia** política de privacidad, no bajo la de QR Scanner.

## 9. Seguridad de los Datos

Todos los datos generados por QR Scanner — el historial de escaneos y las preferencias del usuario — se almacenan exclusivamente en el almacenamiento interno privado de la aplicación en tu dispositivo, protegidos por el sandbox por aplicación de Android a nivel del sistema operativo. Ninguna otra aplicación instalada en tu dispositivo puede acceder a estos datos.

QR Scanner está configurada para **excluir todos sus datos del sistema de respaldo en la nube de Android** y de la **transferencia entre dispositivos**. Esta es una decisión de diseño explícita: tu historial de escaneos y tus preferencias nunca se copian a los servidores de Google, nunca se incluyen en el respaldo de tu cuenta Google, y nunca se transfieren a un dispositivo nuevo durante su configuración.

La implicación práctica es que si desinstalas QR Scanner, o restableces de fábrica tu dispositivo, todos los datos almacenados localmente se pierden de forma permanente. Si cambias de teléfono, tu historial de escaneos no se traspasa. Esto es intencional — creemos que la garantía más fuerte que podemos ofrecer es que tus datos existen en un único lugar bajo tu control físico directo.

Si quieres preservar escaneos específicos antes de desinstalar, usa la acción "Compartir" en cada entrada para enviar el contenido a otra app de tu elección (notas, correo, etc.).

## 10. Privacidad de los Menores

La aplicación está clasificada para todas las edades. Como no recolectamos ninguna información personal, no existen implicaciones específicas bajo COPPA, GDPR-K u otras regulaciones que protegen a los menores. Si una persona menor de 13 años usa la aplicación, no se recolecta más información sobre ella que sobre cualquier otro usuario; es decir, ninguna.

## 11. Tus Derechos (GDPR, CCPA y Leyes Similares)

Aunque la aplicación no recolecta datos personales según la definición de estas leyes, así es como se aplican tus derechos:

- **Derecho de acceso**: no aplicable — no tenemos ningún dato sobre ti.
- **Derecho de eliminación**: implementado por diseño. Al desinstalar la aplicación se eliminan todos los datos locales. Dentro de la aplicación, puedes borrar entradas individuales del historial de escaneos o eliminar todo el historial desde Ajustes.
- **Derecho a oponerte a la venta**: no aplicable — no vendemos datos.
- **Derecho a la no discriminación**: garantizado por defecto.

## 12. Usuarios Internacionales

La aplicación está disponible globalmente. Como no hay servidores ni transferencias internacionales de datos, no aplica ninguna regulación sobre transferencias transfronterizas de datos.

## 13. Cambios en Esta Política

Nos reservamos el derecho de actualizar esta política. Los cambios materiales se reflejarán en la fecha de "Última actualización" en la parte superior de esta página. Te recomendamos revisar esta política periódicamente. Los cambios significativos —por ejemplo, si una versión futura llegara a incorporar un SDK que transmita datos— requerirán un aviso destacado dentro de la aplicación antes de entrar en vigor.

## 14. Contacto

Para preguntas o solicitudes sobre esta política o sobre la aplicación:

- Correo electrónico: mathi031@hotmail.com
- GitHub: [https://github.com/Mathi031](https://github.com/Mathi031)

---

Última actualización: 9 de junio de 2026
