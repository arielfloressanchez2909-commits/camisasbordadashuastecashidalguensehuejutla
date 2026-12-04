# Gestión de servicios de TI (ITIL 4) — Bordados de Huejutla

## 1. Catálogo de servicios (Diseño del servicio)
| Servicio | Descripción | Nivel de servicio | Responsable |
|---|---|---|---|
| Venta en línea | Catálogo, carrito, cuenta y compra con tarjeta | Disponible 24/7 (meta de disponibilidad 99%) | Responsable de tienda |
| Envío a domicilio | Entrega en México; gratis desde $1,500 | Salida en 2 a 3 días hábiles | Responsable de logística |
| Pagos | Pago con tarjeta y confirmación por correo | Confirmación inmediata | Responsable de tienda |
| Atención y soporte | Mesa de ayuda, WhatsApp y videollamada | Según prioridad (sección 3) | Mesa de ayuda |
| Contenido y blog | Guías de tallas, cuidados e historia | Una entrada nueva al mes | Responsable de contenido |

**Alineación estrategia–experiencia:** el negocio busca vender artesanía con confianza; por eso el sitio muestra el proceso de pago seguro, tiempos de envío claros y un canal de ayuda visible en el menú y el pie de página.

## 2. Ciclo de vida del servicio aplicado
| Fase | Qué se hizo en el proyecto |
|---|---|
| Estrategia | Definir la oferta (camisas bordadas de Huejutla) y el público (compra en línea nacional) |
| Diseño | Catálogo de servicios, SLA, diseño de la tienda, SEO y flujo de compra |
| Transición | Repositorio con ramas, pruebas automáticas y despliegue con pipeline |
| Operación | Mesa de ayuda (`/soporte`), panel de administración, monitoreo `/salud` |
| Mejora continua | Reporte periódico con Analytics, Search Console y métricas DevOps |

## 3. Operación: gestión de incidentes y solicitudes
- **Incidente:** algo que dejó de funcionar (no puedo pagar, el sitio no abre).
- **Solicitud de servicio:** algo que se pide y está previsto (cambio de talla, factura, duda).

| Prioridad | Criterio | Respuesta objetivo (SLA) |
|---|---|---|
| Alta | No se puede comprar o pagar | 4 horas |
| Media | Pedido retrasado o dato incorrecto | 24 horas |
| Baja | Duda general | 72 horas |

**Flujo de resolución** (implementado en `soporte.php` y `admin/tickets.php`):
1. **Registro:** el usuario llena el formulario y recibe un folio (`T261201-AB12CD`) por correo.
2. **Clasificación:** tipo (incidente/solicitud), categoría y prioridad.
3. **Diagnóstico:** el administrador revisa el ticket y lo pasa a *En proceso*.
4. **Resolución:** escribe la respuesta/solución y pasa a *Resuelto*; el usuario recibe correo.
5. **Cierre:** *Cerrado* tras confirmar. El panel marca cada ticket como "dentro" o "fuera de SLA" y guarda la fecha de resolución.
6. **Consulta:** el usuario ve el estado en `/soporte` con folio y correo.

## 4. Mejora continua
Cada mes se llena `docs/reporte-mejora-continua.md` con datos de Analytics, Search Console, métricas DevOps y los tickets (cantidad, tiempo de resolución, % dentro de SLA). De ahí salen las iteraciones propuestas.
