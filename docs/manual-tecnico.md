# Manual técnico y de configuración
**Proyecto:** Bordados de Huejutla — tienda en línea de camisas bordadas
**Materia:** Gestiones Tecnológicas Empresariales · ISC · IT Huejutla
**Integrantes / fecha:** _(completa)_

## 1. Resumen y decisión de plataforma
La plataforma se construyó en **PHP 8 + MySQL (PDO) + HTML/CSS/JS**, sin WordPress, porque el documento de requisitos permite "WordPress u otros según su conocimiento". Se cubren las mismas funciones que WordPress + WooCommerce con código propio:

| Función pedida | WordPress/WooCommerce | En este proyecto |
|---|---|---|
| CMS y blog | Entradas y páginas | `blog.php`, `entrada.php`, panel `admin/blog.php` |
| Tienda | WooCommerce | `catalogo.php`, `producto.php`, `carrito.php`, `checkout.php`, `pedidos` |
| Categorías de productos | Categorías WooCommerce | tabla `categorias` |
| Inventario | Gestión de existencias | tabla `producto_tallas`, `admin/productos.php` |
| Pasarela de pago | Plugin de pagos | `includes/pagos.php` (modo demo y Mercado Pago de prueba) |
| Plugin SEO | Yoast / Rank Math | `includes/header.php` (meta, Open Graph, canonical, JSON-LD) |
| Share social | Plugin | `botones_compartir()` en `includes/blog.php` |

## 2. Arquitectura
```
Navegador ──► Apache (.htaccess: URLs amigables) ──► PHP ──► MySQL
                                   │
                  GitHub ──(Actions: pruebas + FTP)──► InfinityFree (producción)
                                   │
        Google Analytics · Search Console · UptimeRobot / PageSpeed (métricas)
```
Capas: **presentación** (páginas PHP + `assets/`), **lógica** (`includes/*.php`), **datos** (MySQL). Es una aplicación de varios niveles; `includes/`, `database/`, `docs/`, `storage/` y `tests/` están bloqueados por `.htaccess`.

## 3. Instalación local (XAMPP)
Ver `README.md`. Resumen: copiar a `htdocs`, importar `database/camisas_huejutla.sql`, activar `mod_rewrite` y `AllowOverride All`, abrir `http://localhost/camisas-huejutla/`.

**Cuenta de administrador:** registra una cuenta en `/registro` y en phpMyAdmin ejecuta:
`UPDATE usuarios SET rol='admin' WHERE correo='tu@correo.com';` — luego entra a `/admin/`.

## 4. Despliegue en InfinityFree
1. Crea la cuenta de hosting y un sitio (subdominio `*.infinityfreeapp.com`). Anota usuario FTP, servidor FTP y datos de MySQL (panel → *MySQL Databases*).
2. En phpMyAdmin del hosting importa `database/camisas_huejutla_infinityfree.sql` (ya viene sin `CREATE DATABASE` ni `USE`, porque en InfinityFree la base se crea desde el panel con otro nombre).
3. Crea el archivo `includes/config.local.php` **directamente en el servidor** (no va a GitHub; hay una plantilla en `includes/config.local.php.ejemplo`):
```php
<?php
define('DB_HOST', 'sqlXXX.infinityfree.com');
define('DB_NAME', 'if0_XXXXXXX_camisas');
define('DB_USER', 'if0_XXXXXXX');
define('DB_PASS', 'tu-contraseña');
define('SITE_URL', 'https://tusitio.infinityfreeapp.com');
define('BASE_PATH', '');
define('CORREO_TIENDA', 'tienda@tusitio.infinityfreeapp.com');
define('GA_ID', 'G-XXXXXXXXXX');
define('GSC_VERIFICACION', 'codigo-de-search-console');
define('URL_FACEBOOK', 'https://www.facebook.com/tu-pagina');
define('URL_INSTAGRAM', 'https://www.instagram.com/tu-cuenta');
define('URL_VIDEOCONFERENCIA', 'https://meet.google.com/xxx-xxxx-xxx');
```
4. Sube los archivos a `htdocs/` por FTP (o deja que lo haga el pipeline, sección 7).
5. Prueba: `/salud` debe responder `{"status":"ok",...}`, `/robots.txt` y `/sitemap.xml` deben mostrar tu dominio.

> Limitaciones conocidas del hosting gratuito: sin SSH ni cron, límite de correos y de "hits" diarios. Si `mail()` no entrega, los correos igual quedan en `storage/correos.log`.

## 5. Módulos del curso y dónde están
### Módulo 1 — SEO/SEM
| Punto | Implementación |
|---|---|
| 1.1 Meta tags, H1–H3 | `includes/header.php` (title, description, canonical, Open Graph); un solo H1 por página (lo verifica `tests/revision.php`) |
| 1.1 URLs amigables | reglas `RewriteRule` en `.htaccess` + campo `slug` |
| 1.2 robots.txt y sitemap | `robots.php` (se sirve como `/robots.txt`) y `sitemap.php` (`/sitemap.xml`, dinámico desde MySQL con productos, categorías y blog) |
| 1.3 Imágenes y video | `alt` y `title` en todas las imágenes, WebP, `VideoObject` en `index.php` y `poster` en `<video>` (ambos aparecen cuando subes `assets/video/proceso-bordado.mp4`; sin el archivo no se declaran, para que Search Console no marque errores de video) |
| 1.4 Campaña SEM | `docs/campana-sem.md` |

### Módulo 2 — Productividad y gestión web
- **Blog activo** con 3 entradas optimizadas y botones de compartir (Facebook, X, WhatsApp).
- **Tienda:** categorías, inventario por talla, pasarela de pago simulada (y Mercado Pago de prueba), correos de confirmación.
- **Analytics:** se activa con `GA_ID`; el código gtag se inserta en `<head>` de las páginas públicas (no en las privadas).
- **Search Console:** se verifica con `GSC_VERIFICACION` (etiqueta meta) y se envía `/sitemap.xml`.
- **Comunicación:** enlaces a redes (Facebook, Instagram, WhatsApp) y a videollamada (`URL_VIDEOCONFERENCIA`) en el pie de página y en `/servicios`.

### Módulo 3 — DevOps
- **Repositorio y ramas:** `main` (producción), `develop` (integración), `feature/*` (cada función). Flujo: rama `feature/x` → Pull Request a `develop` → Pull Request a `main`.
- **Pipeline** (`.github/workflows/deploy.yml`): en cada push o PR corre `php -l` en todos los archivos y `php tests/revision.php`; al integrar en `main` despliega por FTP y comprueba `/salud`.
- **Secrets de GitHub:** `FTP_SERVER`, `FTP_USER`, `FTP_PASSWORD`, `SITE_URL`.
- **Métricas:** ver `docs/reporte-mejora-continua.md` (tiempos de carga con PageSpeed Insights, disponibilidad con UptimeRobot apuntando a `/salud`, errores HTTP desde el log de errores del hosting y el panel de Search Console).

### Módulo 4 — ITIL
Ver `docs/itil.md`: catálogo de servicios (`/servicios`), mesa de ayuda (`/soporte`, `admin/tickets.php`) y mejora continua.

## 6. Scripts de automatización
| Script | Qué hace |
|---|---|
| `tests/revision.php` | Verifica archivos obligatorios, alt/title en imágenes, WebP, un H1 por página, reglas de `.htaccess` y que no haya secretos |
| `.github/workflows/deploy.yml` | Pruebas + despliegue + verificación de salud |
| `salud.php` | Endpoint JSON de estado y tiempo de respuesta de MySQL |

## 7. Seguridad
Consultas preparadas (PDO), `password_hash`, token CSRF en formularios, cookies `HttpOnly`/`SameSite`, honeypot anti-spam en contacto y soporte, panel protegido por rol, carpetas internas bloqueadas, y los datos de tarjeta nunca se guardan (pago simulado).

## 8. Evidencias a adjuntar (capturas)
- [ ] Sitio publicado (URL) · [ ] `/robots.txt` y `/sitemap.xml` · [ ] Analytics en tiempo real · [ ] Search Console verificada y sitemap enviado
- [ ] Repositorio con ramas · [ ] Ejecución verde del pipeline · [ ] PageSpeed Insights · [ ] UptimeRobot
- [ ] Panel de administración · [ ] Ticket creado y resuelto · [ ] Correo de confirmación (`storage/correos.log` o bandeja)

## 9. Search Console: pasos de indexación
1. En search.google.com/search-console agrega una propiedad **Prefijo de URL** con `https://tusitio.infinityfreeapp.com`.
2. Elige verificación por **etiqueta HTML**, copia solo el valor de `content="..."` y ponlo en `GSC_VERIFICACION` (`includes/config.local.php`). Pulsa *Verificar*.
3. *Sitemaps* → escribe `sitemap.xml` → *Enviar*.
4. *Inspección de URL* → pega la página de inicio → *Solicitar indexación*. Repite con `/catalogo` y una entrada del blog.
5. Revisa que `/robots.txt` y `/sitemap.xml` muestren tu dominio (no `localhost`) y que `/salud` responda `ok`.
> Las páginas privadas (carrito, checkout, cuenta, admin, pedidos) llevan `noindex` y están bloqueadas en `robots.txt` a propósito.
