# Campaña SEM simulada: Camisas bordadas de Huejutla de Reyes

Documento del punto 1.4 del Módulo 1 (simulación, no se invierte dinero real).

## 1. Objetivo y meta de conversión
- **Objetivo:** generar pedidos y mensajes de contacto desde Google Ads (Red de Búsqueda).
- **Conversiones a medir (GA4):** clic en "Pedir por WhatsApp", envío del formulario de contacto.
- **Meta simulada:** 40 conversiones en 30 días con un CPA máximo de $60 MXN.

## 2. Presupuesto y puja (supuestos)
| Concepto | Valor |
|---|---|
| Presupuesto diario | $150 MXN |
| Presupuesto mensual | $4,500 MXN |
| Estrategia de puja | CPC manual al inicio; luego "Maximizar conversiones" |
| CPC máximo inicial | $4.00 MXN |
| CTR esperado | 4% |
| Tasa de conversión esperada | 3% |

**Cálculo del ejemplo:** 4,500 / 4.00 = 1,125 clics → 1,125 × 3% = 33 conversiones → CPA ≈ $136 MXN. Para llegar al CPA de $60 hay que bajar el CPC a ~$1.80 con palabras negativas y mejores anuncios, o subir la conversión a 6%. Ajusta estos números con los datos reales del Planificador de palabras clave.

## 3. Estructura de la cuenta
```
Cuenta
└─ Campaña 1: Búsqueda – Camisas bordadas (CPC)
   ├─ Grupo A: Camisas bordadas hombre
   ├─ Grupo B: Blusas bordadas mujer
   └─ Grupo C: Camisas bordadas niños
└─ Campaña 2: Display / Remarketing (CPM)
   └─ Grupo D: Visitantes del catálogo que no compraron
```

## 4. Palabras clave y anuncios
| Grupo | Concordancia de frase / exacta | Negativas |
|---|---|---|
| A | "camisa bordada hombre", [camisa bordada hidalgo], "camisa huasteca" | gratis, patrón, molde, curso |
| B | "blusa bordada mujer", [blusa huasteca], "blusa bordada a mano" | gratis, patrón, molde, curso |
| C | "camisa bordada niño", "ropa típica huasteca niños" | gratis, patrón |

**Anuncio de búsqueda responsivo (Grupo A):**
- Títulos (máx. 30 caracteres): "Camisas bordadas a mano" / "Artesanía de Huejutla" / "Punto de cruz tradicional" / "Pide por WhatsApp"
- Descripciones (máx. 90 caracteres): "Camisas con flores y colibríes en manta de algodón. Envíos a todo México." / "Bordado huasteco hecho a mano. Hombre, mujer y niños."
- URL final: `/categoria/camisas-hombre`
- Extensiones: sitio vinculado (Catálogo, Historia), llamada, ubicación (Huejutla de Reyes).

## 5. Segmentación por audiencia
| Audiencia | Tipo | Ajuste de puja |
|---|---|---|
| Hidalgo, Veracruz (Huasteca), San Luis Potosí, CDMX | Ubicación | +20% en Hidalgo |
| 25–54 años | Demográfica | Sin ajuste |
| Interesados en artesanías, moda tradicional, bodas | Afinidad | +10% |
| Visitantes del sitio en los últimos 30 días | Remarketing | +30% |
| Dispositivos móviles | Dispositivo | +15% (el sitio es responsivo) |
| Horario 12:00–22:00 | Programación | +10% |

## 6. Modelos de pricing
- **CPC (costo por clic):** campaña de Búsqueda. Pagas solo cuando hacen clic. Ideal para captar a quien ya busca la prenda.
- **CPM (costo por mil impresiones):** campaña de Display/remarketing. Pagas por exposición. Ideal para recordar la marca (CPM simulado: $35 MXN).
- **Ejemplo CPM:** 20,000 impresiones × $35 / 1,000 = $700 MXN; con CTR de 0.5% = 100 clics → CPC efectivo $7.00 MXN.

## 7. Medición y optimización
1. Vincular Google Ads con GA4 y Search Console.
2. Revisar semanalmente: términos de búsqueda, CTR, CPC, tasa de conversión, CPA.
3. Agregar palabras negativas con base en los términos reales.
4. Probar dos versiones de título (prueba A/B) cada 15 días.
5. Pausar palabras con más de 50 clics y 0 conversiones.
