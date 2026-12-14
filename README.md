# UNLOOP · Break the listening loop

Web de descubrimiento musical para salir de tu bucle de escucha.

**Web:** https://alejandraserra.github.io/Web-Tona-Unloop/

## Qué hace

- **Cuenta obligatoria al entrar**: con Spotify (inicio de sesión real) o con tu email.
- **Encuestas**: descubrimiento (5 preguntas), ¿Cuánto repites? (índice de bucle) y ¿Qué te apetece hoy? (playlist según tu mood).
- **Resultados en tres niveles**: Familiar Territory, Crossover y Out of Comfort.
- **Tocadiscos**: mezcla tus descubrimientos como un DJ (ritmo generado, no las canciones originales).
- **Novedades**: últimos lanzamientos de tus artistas (con Spotify) y enlaces a sus conciertos.
- **Artistas y Géneros**: artista del día, catálogo de unos 140 artistas y mapa de 30 géneros.
- **Registros (autora)**: tabla de personas registradas y descarga en Excel.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La web entera (HTML, CSS y JavaScript en un solo archivo) |
| `CHANGELOG.md` | Registro de cambios de la web |
| `README.md` | Este archivo |

## Spotify

El inicio de sesión real con Spotify necesita el Client ID de la app de Spotify for Developers en `index.html` (`SPOTIFY_CLIENT_ID`) y esta Redirect URI en el panel de Spotify:

```
https://alejandraserra.github.io/Web-Tona-Unloop/
```

La app está en modo desarrollo: solo pueden entrar las cuentas añadidas en *User Management* (máximo 5).

## Grafismo

- Fondo negro `#000`, grises `#1F1D1D` y `#302F2F`.
- Colores: naranja `#FF7D00`, amarillo `#EEC800`, rosa `#FF0EB8`, lila `#A43BF1`, azul `#2037DC`.
- Tipografías: Archivo Black (títulos) y TikTok Sans (texto).

Proyecto de clase de Diseño Gráfico · Elisava · 2026
