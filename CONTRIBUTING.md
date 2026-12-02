# Contribuir

¡Gracias por querer mejorar el Asesor de compras! Este proyecto es pequeño a propósito: pocas dependencias, código legible y sin servicios propios.

## Preparar el entorno

```bash
git clone https://github.com/TU_USUARIO/asesor-compras.git
cd asesor-compras
python -m venv .venv && .venv\Scripts\activate     # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Las pruebas no usan red, Ollama ni claves. **No subas tu `.env` ni tu `.db`** (están en `.gitignore`).

## Reglas del proyecto

1. **El LLM decide, Python calcula.** Nada numérico (precios, puntajes, historial) debe depender del modelo.
2. **No inventar datos.** Si una característica no aparece en el título, se marca como no confirmada.
3. **Las herramientas devuelven un `dict`** con `reporte` (texto listo para mostrar) y/o `error`.
4. **Respuestas cortas.** Evita texto repetido en los reportes; si un dato ya está en la recomendación, no lo repitas en cada opción.
5. **Cuota ante todo.** Las APIs gratuitas son limitadas: usa la caché y no repitas búsquedas.
6. **Español claro** en mensajes al usuario; código y nombres internos como ya están en el proyecto.

## Flujo de trabajo

1. Abre un *issue* si el cambio es grande, para comentarlo antes.
2. Crea una rama: `git checkout -b mejora/lo-que-sea`.
3. Escribe o ajusta pruebas en `tests/`.
4. Verifica: `python -m unittest discover -s tests -v`.
5. Abre el *pull request* explicando **qué** cambia y **por qué**.

## Ideas para contribuir

- Más categorías con reglas finas en `asesor/catalogo.py` (`CATEGORIAS`): requisitos, guía de compra, exclusiones.
- Más marcas en `asesor/extraccion.py` (`MARCAS`) y más características extraíbles.
- Otras tiendas (cualquier API que devuelva título, precio, enlace y reseñas).
- Más países (hoy: México).
- Gráficas de precio más ricas en `asesor/reporte_html.py`.
- Resumen semanal programado del historial.
- Soporte para otros LLM locales además de Ollama.

## Reportar un problema

Usa la plantilla de *Bug* e incluye: la consulta exacta, el resultado de `python agente_compras.py --diagnostico` y tu modelo de Ollama. **Quita tu key y tu correo antes de pegar nada.**
