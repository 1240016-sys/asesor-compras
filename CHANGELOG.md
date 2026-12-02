# Cambios

## 1.0.0

Primera versión pública.

- Asesoría de compra en Amazon México y Mercado Libre, con top 3, comparación y recomendación razonada (precio, reseñas con promedio bayesiano, características e índice de confianza).
- Reporte compacto: una tarjeta corta por opción, sin texto repetido.
- Soporte para cualquier producto: reglas finas para audífonos, laptop, celular, silla y teclado, e inferencia de la búsqueda para el resto.
- Chat en la consola y en el navegador (`--web`).
- Favoritos clasificados por categoría, con historial de precios, momento de compra y detector de descuentos inflados.
- Historial enviado por correo, agrupado por categoría, con página visual adjunta.
- Avisos de cambio de precio por correo (Gmail) o WhatsApp (CallMeBot).
- Resiliencia: caché, reserva de cuota, tiempo de espera y pausa automática de Mercado Libre, `USAR_MERCADOLIBRE=0`, y `--diagnostico`.
