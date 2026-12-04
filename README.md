# Bordados de Huejutla — versión estática para GitHub Pages

Esta carpeta es una **copia de migración** del proyecto PHP original. El ZIP de origen no se modifica. La versión publicada utiliza HTML5, CSS3, JavaScript puro, JSON y almacenamiento local del navegador.

## Publicar en GitHub Pages

1. Descomprime `bordados-github-pages.zip`.
2. Crea un repositorio público en GitHub.
3. Sube el contenido de esta carpeta a la raíz del repositorio (debe quedar `index.html` en la raíz).
4. Abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **GitHub Actions**.
6. En la pestaña **Actions**, espera a que termine el flujo **Publicar en GitHub Pages**.
7. GitHub mostrará la dirección pública del sitio.

## Configuración necesaria antes de indexar

Busca y reemplaza `TU-USUARIO` y `TU-REPOSITORIO` en:
- Los enlaces canonical y Open Graph de los HTML.
- `config.js` (`siteUrl`).
- `robots.txt`.
- `sitemap.xml`.

Después de conocer la URL definitiva, actualiza esos valores y vuelve a subir los cambios.

## Google Search Console

1. Añade la URL exacta de GitHub Pages como propiedad de prefijo de URL.
2. Elige el método de etiqueta HTML o archivo HTML.
3. Coloca el token/archivo que Google te proporcione; **no se ha inventado una verificación**.
4. Cuando la propiedad esté verificada, envía `https://TU-USUARIO.github.io/TU-REPOSITORIO/sitemap.xml`.
5. Revisa cobertura e indexación. Las páginas transaccionales y de acceso están marcadas `noindex`.

## Google Analytics 4

1. Crea una propiedad GA4 y una secuencia web para la URL publicada.
2. Copia el identificador real con formato `G-XXXXXXXXXX`.
3. Pégalo en `gaMeasurementId` dentro de `config.js`.
4. El script no se carga hasta que el visitante acepte analítica en el aviso de consentimiento.
5. Hay eventos preparados para búsqueda, agregar/quitar del carrito, iniciar compra y formularios.

No se incluye un ID de medición ficticio. Ajusta también los textos de privacidad/cookies según la política que corresponda a tu sitio.

## Funciones y límites de esta migración

- Catálogo, categorías, productos, búsqueda y precios: datos recuperados del SQL original.
- Carrito, cantidades y totales estimados: `localStorage`.
- Registro e inicio de sesión: demostración local insegura; no usar contraseñas reales.
- Contacto y tickets: se guardan solo en el navegador; **no se envían**.
- Pedidos y pago: simulación; no se cobra ni se conecta con Mercado Pago.
- Panel de administración: consulta datos y contadores locales; no modifica catálogo público.
- Inventario/stock: solo referencias de demostración derivadas de los valores iniciales SQL.

GitHub Pages no ejecuta PHP, MySQL, sesiones de servidor, correo, webhooks ni pagos. Para esas operaciones se requiere un backend o servicio externo, fuera del alcance de un sitio estático puro.

## Configuración comercial que debes revisar

En `config.js`, sustituye el número de WhatsApp y enlaces sociales por los oficiales. El número original de configuración era un valor de ejemplo. No se ha presentado como un contacto confirmado.

## Pruebas realizadas y pendientes

Se revisó la estructura de los archivos y se generaron páginas HTML sin código PHP. La sintaxis JavaScript y los enlaces/rutas locales se someten a validación estática antes de la entrega. No se puede afirmar que se hayan probado pagos, correos, base de datos, autenticación segura ni la publicación real en GitHub Pages.
