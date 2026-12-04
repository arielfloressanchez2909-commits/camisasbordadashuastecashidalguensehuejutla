# Informe de migración — Camisas Bordadas de Huejutla

## Base analizada
- ZIP fuente: `camisas-huejutla-proyecto-completo (1).zip`
- Archivos dentro del ZIP: 82
- Archivos PHP detectados: 45
- Archivos SQL: 2 (`database/camisas_huejutla.sql` y `database/camisas_huejutla_infinityfree.sql`)
- Recursos WebP originales: 11
- CSS original: `assets/css/style.css`
- JavaScript original: `assets/js/main.js`

El ZIP original no fue modificado. La versión estática se construyó en una carpeta nueva.

## Páginas/endpoints PHP del origen

- `entrada.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `logout.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `carrito.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `salud.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `admin/productos.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/_inicio.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/index.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/blog.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/tickets.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/pedidos.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `admin/mensajes.php` — vista administrativa convertida a HTML informativo de demostración; sin privilegios ni persistencia en servidor.\n- `sitemap.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `checkout.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `catalogo.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `index.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `pedido.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `pago-resultado.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `soporte.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `404.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `notificacion.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `registro.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `contacto.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `robots.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `tests/revision.php` — prueba PHP de servidor; no se incluye en publicación estática.\n- `historia.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `includes/config.local.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/sesion.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/pagos.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/footer.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/db.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/carrito_fn.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/correo.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/blog.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/config.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/tickets.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/pedidos.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/tarjeta.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `includes/header.php` — componente/servicio PHP de backend; sustituido por estructura estática y/o lógica frontend equivalente cuando aplica.\n- `mis-compras.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `pagar.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `producto.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `blog.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `login.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `pago-demo.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n- `servicios.php` — endpoint público sustituido por página HTML equivalente o explicación estática.\n
## Datos recuperados del SQL
- 3 categorías.
- 8 productos, con nombres, descripciones, motivos, telas, precios, imágenes, textos ALT/TITLE y metadatos SEO.
- 3 artículos del blog, incluidos sus resúmenes y contenidos HTML.
- Las tallas por categoría y los dos ejemplos explícitos de stock bajo/agostado se trasladaron como datos de demostración.
- Las tarifas de envío configuradas en el PHP original: $99 y envío gratuito desde $1,500.

## Funcionalidades frontend implementadas
- Navegación responsive con menú móvil.
- Catálogo alimentado por `data/productos.json`.
- Filtro por categoría y búsqueda por nombre/motivo/descripción.
- Detalle de producto con selección de talla y cantidad.
- Carrito local con alta, eliminación, cantidad, subtotal y envío estimado.
- Flujo de checkout/pago de demostración, sin cobros.
- Registro e inicio de sesión local, no seguro.
- Contacto y tickets guardados solo en localStorage, sin envío a correo/servidor.
- Historial local de pedidos.
- Vista administrativa de consulta y contadores locales.
- Blog con contenidos extraídos de SQL.
- Consentimiento básico antes de cargar GA4.
- Eventos GA4 preparados para búsqueda, carrito, checkout y formularios.

## Funciones no conservadas como servicio real
- MySQL, PHP, sesiones seguras y roles.
- Autenticación y contraseñas seguras.
- Inventario transaccional, reservas y actualización compartida de existencias.
- Creación y seguimiento de pedidos en servidor.
- Mercado Pago, tarjetas, webhooks y notificaciones.
- Envío de correos.
- Consultas/gestión administrativa persistente.
- Consulta de tickets desde distintos dispositivos.
- Sitemap dinámico PHP.

GitHub Pages solo sirve archivos estáticos. Estas funciones requieren backend o proveedor externo; no se simulan como si fueran operaciones reales.

## Archivos y seguridad
- Se excluyeron de la publicación los PHP, SQL, `.htaccess`, `storage/` y archivos de configuración local/credenciales.
- Se conservó la carpeta de imágenes WebP y la hoja de estilos original sin sustituir las imágenes.
- Se mantuvieron documentos de referencia en `docs/`.
- Se reemplazó el workflow original de FTP/InfinityFree por un workflow de GitHub Pages.
- No se incluyó token de Google Search Console ni ID GA4 inventado.

## Validaciones realizadas
- Sintaxis de `js/app.js`: validada con `node --check`.
- Referencias `href`/`src` locales en páginas HTML: 0 rutas rotas en la revisión estática.
- Archivos PHP en la carpeta final: 0.
- Rutas e imágenes: comprobación estática; no equivale a prueba visual completa en navegadores ni a publicación en producción.
