# Funcionalidades destacadas

1) Motor del juego (adivinanza + feedback tipo Wordle)
======================================================

**Qué ve el jugador**

-   En la página de juego ingresa un título y, por cada intento, aparece una **tarjeta** con:
    -   Encabezado: nombre de la película que intentó.
    -   Bloques de feedback:
        1.  **Año**: verde si coincide; amarillo si la diferencia ≤ **5 años** (flecha ↑/↓ si es mayor/menor); gris si no.
        2.  **Popularidad (por votos IMDb)**: usamos el "ranking por votos" dentro del catálogo. Verde si coincide, amarillo si la diferencia de ranking ≤ **50 posiciones** (flecha ↑/↓ según esté por encima/por debajo), gris si no.
        3.  **Géneros (máx. 3)**: cada género que coincide con la objetivo se marca **verde**; si ninguno coincide, bloque gris.
        4.  **Duración**: verde si coincide; amarillo si la diferencia ≤ **30 min** (flecha ↑/↓); gris si no.
        5.  **Director**: verde si coincide exacto; gris si no.
        6.  **Actores (top 3)**: se listan; cada nombre que coincide se pinta **verde**, el resto **gris**.
        7.  **IMDb rating**: verde si coincide; amarillo si la diferencia ≤ **1.0**; gris si no.

-   **Contador de intentos** se actualiza arriba.
-   Ganas al acertar; si agotas intentos, aparece un **modal** final con el **título y poster** de la objetivo.

**Qué pasa en el servidor (MVT)**

-   `views.game_view` crea/recupera la **Partida** activa del usuario.
-   Cada POST a `/api/intentos/` llama a `game_service.evaluar_intento()`, que:
    -   Resuelve el título a una **Pelicula** del catálogo.
    -   Compara contra la **objetivo** (seleccionada por admin).
    -   Devuelve un **payload de feedback** (colores, flechas y textos).
-   Se guarda un **Intento** y sus **Feedback** asociados (para historial y estadísticas).
-   Se decide **win/lose** y se incluye la bandera para mostrar el **modal** final.

**Datos clave**

-   Modelos: `Pelicula`, `Partida`, `Intento`, `Feedback`, `PeliculaDelDia` (o config equivalente).
-   Reglas de color/flechas viven en `game_service.py` (comparadores por atributo):