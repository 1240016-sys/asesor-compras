# Seguridad

## Reportar una vulnerabilidad

Si encuentras un problema de seguridad, **no abras un issue público**. Escribe al mantenedor por los canales privados del repositorio (Security → *Report a vulnerability*, si está activado) con una descripción y pasos para reproducirlo.

## Buenas prácticas al usarlo

- **Nunca subas `.env`** (contiene tu key de RapidAPI y tu contraseña de aplicación de Gmail). Ya está en `.gitignore`.
- **Si una key o contraseña se filtra, revócala:** regenera la key en RapidAPI y borra la contraseña de aplicación en <https://myaccount.google.com/apppasswords>.
- Usa una *contraseña de aplicación* de Google, nunca tu contraseña normal.
- La interfaz web escucha solo en `127.0.0.1` y rechaza peticiones con un `Origin` distinto. No la expongas a internet ni cambies el host de escucha.
- Tu base de datos (`*.db`) contiene tus favoritos, historial y correo de avisos: tampoco la subas.

## Alcance

El proyecto no almacena contraseñas de tiendas ni datos de pago, y no realiza compras: solo busca, compara y avisa.
