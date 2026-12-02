# 🛒 Asesor de compras

**Un agente personal que compara Amazon México y Mercado Libre, te dice cuál opción conviene (por precio, reseñas y características) y vigila los precios de tus favoritos.**

Corre en tu computadora con un modelo local ([Ollama](https://ollama.com)), guarda todo en SQLite y te avisa por correo cuando algo cambia de precio. Sin servidores propios, sin suscripciones.

[Inicio rápido](#-inicio-rápido) · [Ejemplos](docs/EJEMPLOS.md) · [Arquitectura](docs/ARQUITECTURA.md) · [Configuración](docs/CONFIGURACION.md) · [Contribuir](CONTRIBUTING.md)

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![LLM](https://img.shields.io/badge/LLM-Ollama%20(local)-black)
![Tiendas](https://img.shields.io/badge/tiendas-Amazon%20MX%20%2B%20Mercado%20Libre-orange)

---

## ✨ Qué hace

| | |
|---|---|
| 🔎 **Busca en dos tiendas** | Consulta Amazon México y Mercado Libre en paralelo (vía RapidAPI) y empareja la misma publicación entre tiendas. |
| 🏆 **Recomienda con criterio** | Puntúa por precio, reseñas (promedio bayesiano), características confirmadas y un índice de confianza. Te dice cuál elegir y qué sacrificas. |
| 🧩 **Sirve para cualquier producto** | Reglas finas para audífonos, laptop, celular, silla y teclado; para lo demás (licuadora, lámpara, aspiradora…) infiere la búsqueda de lo que escribes. |
| 💬 **Chat en el navegador** | Interfaz local con modo claro/oscuro, o chat en consola. |
| ⭐ **Favoritos por categoría** | Guarda tu elección con un "la 2" y la clasifica sola (Tecnología, Hogar, Escolar…). |
| 📉 **Seguimiento de precios** | Historial, momento de compra ("comprar o esperar"), detector de descuentos inflados y avisos por correo (o WhatsApp). |
| 📧 **Historial por correo** | Pídelo y te llega agrupado por categoría, con una página visual con gráficas adjunta. |
| 🛡️ **Honesto con los datos** | Solo usa lo que dicen las tiendas; si algo no se puede confirmar, lo marca como "sin confirmar" en lugar de inventarlo. |

## 👀 Cómo se ve una respuesta

> Ejemplo ilustrativo (los productos y precios cambian en cada búsqueda).

```text
📋 Audífonos · máx. $800 · 24 publicaciones → 17 productos distintos
🎯 Pediste: diseño deportivo; ajuste seguro (gancho/aleta); resistencia al sudor (IPX4 o superior)

🏆 MI RECOMENDACIÓN: La opción 1 (Amazon, $699) es la que mejor te conviene: es la mejor en
   reseñas y características. A cambio de eso: la opción 2 cuesta $120 menos.

1) Audífonos deportivos Bluetooth 5.3 con gancho IPX7 ...
   🏪 Amazon · $699 · 4.5★ con 2,310 reseñas (muy fiable) · Confianza 82/100
   ✔ Cumple 3/3 de lo que pediste · Tipo: in-ear con gancho, Resistencia (IP): IPX7
   🔗 https://www.amazon.com.mx/dp/...

2) ...
❓ ¿Cuál te gustó? Dime el número (1 a 3) y la guardo en tus favoritos con seguimiento de precio.
```

## 🚀 Inicio rápido

**Requisitos:** Python 3.10+, [Ollama](https://ollama.com) y una cuenta gratuita de [RapidAPI](https://rapidapi.com) suscrita a *Real-Time Amazon Data* y *Mercado Libre* (planes gratis).

```bash
git clone https://github.com/TU_USUARIO/asesor-compras.git
cd asesor-compras

python -m venv .venv
.venv\Scripts\activate            # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt

ollama pull qwen2.5:3b            # o qwen2.5:7b si tu equipo lo aguanta

cp .env.example .env              # Windows: copy .env.example .env
# edita .env y pega tu RAPIDAPI_KEY (o deja que el asistente te la pida)

python agente_compras.py --web    # abre http://127.0.0.1:8000
```

La primera vez, el asistente te pide tu RapidAPI key y (opcional) tu Gmail con una *contraseña de aplicación* para los avisos, y los guarda en `.env`.

### Comandos

| Comando | Qué hace |
|---|---|
| `python agente_compras.py` | Chat en la consola |
| `python agente_compras.py --web` | Chat en el navegador (`127.0.0.1:8000`) |
| `python agente_compras.py --diagnostico` | Prueba cada API y muestra el motivo exacto de un error (403, 429…) |
| `python agente_compras.py --seguimiento` | Revisa una vez los precios de tus favoritos y avisa si cambiaron |
| `python agente_compras.py --seguimiento-continuo` | Lo repite cada `SEGUIMIENTO_HORAS` horas |
| `python agente_compras.py --enviar-historial` | Manda tu historial por correo (útil como resumen semanal) |
| `python agente_compras.py --probar-aviso [correo]` | Correo de prueba |
| `python agente_compras.py --configurar-correo` | Registra tu Gmail y tu contraseña de aplicación |

## 💡 Qué puedes pedirle

```text
Quiero unos audífonos bluetooth para correr, máximo 800 pesos
Necesito una laptop para ingeniería en sistemas, máximo 15000 pesos
Busco una licuadora potente para smoothies, menos de 1500
Recomiéndame una lámpara de escritorio para estudiar
la 2                                   ← guarda la opción 2 en favoritos
Mándame mi historial                   ← te lo envía por correo, por categoría
Revisa si cambiaron los precios de mis favoritos
Mueve el favorito 3 a Escolar
¿El descuento de la opción 1 es real?
```

Más ejemplos en [docs/EJEMPLOS.md](docs/EJEMPLOS.md).

## 🧠 Cómo funciona

El trabajo se reparte a propósito: **el LLM decide, Python calcula.** Los modelos locales pequeños fallan en cuentas y tienden a inventar especificaciones, así que todo lo numérico es determinista.

```text
mensaje ─► controlador ─┬─► atajos deterministas (elegir opción, historial, compra)
                        └─► LLM (Ollama, JSON) elige herramienta ─► Python la ejecuta
                                                                     │
        tiendas (RapidAPI) ─► extraer características ─► emparejar ─► puntuar ─► top 3
                                                                     │
                                  SQLite: favoritos · historial · caché · cuota · perfil
```

1. **Buscar** en Amazon y Mercado Libre en paralelo, con caché y reserva de cuota.
2. **Filtrar** accesorios, reacondicionados y lo que excede tu presupuesto.
3. **Extraer** características solo del título (reglas, sin inventar).
4. **Emparejar** la misma publicación entre tiendas.
5. **Puntuar** con pesos según tu prioridad (`barato`, `calidad`, `equilibrado`).
6. **Explicar** quién gana en cada criterio y qué cedes al elegirlo.

Detalles en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## ⚙️ Configuración

Todo se controla desde `.env` (ver [.env.example](.env.example) y [docs/CONFIGURACION.md](docs/CONFIGURACION.md)). Lo más útil:

| Variable | Para qué |
|---|---|
| `RAPIDAPI_KEY` | Tu llave de RapidAPI (obligatoria) |
| `OLLAMA_MODEL` | Modelo local, p. ej. `qwen2.5:3b` |
| `USAR_MERCADOLIBRE=0` | Buscar solo en Amazon si Mercado Libre va lento |
| `ML_TIMEOUT` | Segundos de espera a Mercado Libre (por defecto 20) |
| `NOTIFICAR_CANALES` | `correo`, `whatsapp` o `correo,whatsapp` |
| `UMBRAL_AVISO_PCT` | % mínimo de cambio de precio para avisarte |

## 📁 Estructura

```text
agente_compras.py        punto de entrada (consola, web, seguimiento, diagnóstico)
asesor/
├── controlador.py       LLM + atajos deterministas
├── recomendador.py      top 3, puntuación y reporte
├── tiendas.py           Amazon + Mercado Libre, caché, cuota, diagnóstico
├── catalogo.py          categorías, requisitos y clasificación de favoritos
├── extraccion.py        características desde el título
├── analisis.py          confianza y emparejamiento entre tiendas
├── favoritos.py         favoritos, historial y momento de compra
├── avisos.py            correo/WhatsApp e historial por correo
├── reporte_html.py      página visual con tarjetas y gráficas
├── web.py               interfaz de chat local
└── config.py · basedatos.py · preferencias.py · seguimiento.py · utilidades.py
docs/                    arquitectura, configuración y ejemplos
tests/                   pruebas sin red ni Ollama
```

## 🔒 Privacidad y seguridad

- La interfaz web escucha **solo en `127.0.0.1`** y valida el origen de cada petición.
- Tus claves viven en `.env`, que **está en `.gitignore`**. Nunca lo subas.
- Los avisos los envía **tu** Gmail a **tu** correo; nadie más participa.
- Usa una *contraseña de aplicación* de Google, no tu contraseña normal.
- El índice de confianza es una orientación, no una garantía de calidad.

Más en [SECURITY.md](SECURITY.md).

## 🧪 Pruebas

```bash
python -m unittest discover -s tests -v
```

No necesitan red, Ollama ni claves.

## 🤝 Contribuir

Las ideas y los PR son bienvenidos: lee [CONTRIBUTING.md](CONTRIBUTING.md). Hay ideas pendientes en [el roadmap](CONTRIBUTING.md#ideas-para-contribuir).

## 📄 Licencia

[MIT](LICENSE). Los nombres de Amazon, Mercado Libre, RapidAPI y Ollama pertenecen a sus dueños; este proyecto no está afiliado a ellos.
