### 1\. **Sistema de intentos con feedback detallado**
Cada vez que el jugador propone una película, el sistema compara **7 categorías** (año, popularidad, géneros, duración, director, actores y rating IMDb) contra la película secreta del día.
-   Usa **colores** (verde, amarillo, gris) para mostrar cercanía.
-   En valores numéricos (año, votos, duración, rating) también aparecen **flechas** ▲▼ indicando si hay que subir o bajar.\
    Esto convierte el juego en un reto deductivo estilo *Wordle*, pero con cine.

**Back-end (reglas y estado):**

-   `moviegame/services/game_service.py`
    -   `registrar_intento(...)`: registra el intento, calcula colores/flechas, actualiza estado/racha.
    -   Comparadores por categoría:
        -   `_color_anio(...)`
        -   `_color_popularidad_por_votos(...)`
        -   `_color_generos(...)`
        -   `_color_duracion(...)`
        -   `_color_director(...)`
        -   `_color_actores(...)`
        -   `_color_rating(...)`

    -   Constantes de reglas: `MAX_INTENTOS`, `YEAR_DELTA`, `DUR_DELTA`, `VOTES_DELTA`, `RATING_DELTA`.
    -   `seleccionar_pelicula_diaria(...)`: obtiene la película secreta del día.

-   `moviegame/models.py`
    -   Enums: `ColorCategoria`, `DireccionFlecha`, `EstadoPartida`.
    -   Modelos: `Pelicula`, `Partida`, `Intento`, `Feedback` (campos `color_*`, `flecha_*`, `es_correcto`).
    -   Helpers de `Pelicula`: `lista_generos()`, `lista_actores()`.

-   `moviegame/views.py`

    -   `api_intentos(...)`: recibe el POST del intento, llama a `registrar_intento(...)`, y devuelve el **payload** con `colorAño`, `arrowAño`, `colorPopularidad`, etc., junto con los valores mostrados (`valAño`, `valDuración`, etc.) y la **revelación** cuando termina.

**Front-end (UI del juego):**

-   `templates/moviegame/game.html`
    -   JS: `enviarIntento(...)` hace `fetch` a `api_intentos`, arma la tarjeta con `addCard(...)`.
    -   `tile(...)` pinta cada bloque con color y flecha (▲/▼).
    -   Autocompletado: `autocomplete(...)` + `renderSuggest(...)`.
    -   Modal final: `openResult(...)` muestra título, año y póster cuando finaliza.

### 2\. **Película diaria fija por el administrador**
El administrador puede seleccionar la **película del día** desde un panel con buscador y autocompletado.
-   Si no hay selección, se usa la última elegida para no interrumpir el juego.
-   Esto permite que todos los jugadores jueguen el mismo reto diario, creando un efecto comunitario como en Wordle.

**Back-end:**
-   `moviegame/services/game_service.py`
    -   `seleccionar_pelicula_diaria(...)`: fuente de verdad para la secreta del día (usa `PeliculaDelDia` o la última disponible).

-   `moviegame/models.py`
    -   `PeliculaDelDia`: relación `fecha` → `pelicula` (selección del día).

-   `moviegame/views.py`
    -   `admin_dashboard(...)`: muestra la película del día y métricas del día (intentos, partidas, tasa acierto, top adivinadas).
    -   `admin_set_daily(...)` (POST): fija la película de **hoy** (crea/actualiza fila en `PeliculaDelDia`) y redirige al panel.

**Front-end (panel admin):**
-   `templates/moviegame/admin_dashboard.html`
    -   Input con **autocompletado** (`/api/autocomplete/`) para buscar el título a fijar.
    -   JS: `setDaily(id)` hace POST a `panel/set-daily/` con CSRF; `renderSuggest(...)` lista opciones.


3. Estadísticas y rachas de jugadore
Cada jugador tiene un perfil con:
Partidas ganadas y perdidas.
Racha actual y racha máxima.

Gráfica de distribución mostrando en qué intento suelen adivinar (similar al share de Wordle).
Esto motiva la competitividad y la constancia diaria.


**Back-end:**
-   `moviegame/models.py`
    -   `Jugador` con `racha_actual` y `racha_maxima`.
    -   Se actualizan en `services/game_service.py → registrar_intento(...)` al ganar o perder.

-   `moviegame/views.py`
    -   `stats_view(...)`:
        -   Cuenta `ganadas`/`perdidas` por `Partida`.
        -   Calcula **distribución de intentos** usando `Intento` + `feedback.es_correcto=True` (agrupado por `numero_intento`).

**Front-end:**
-   `templates/moviegame/stats.html`
    -   Muestra **ganadas/perdidas/rachas**.
    -   Lista de **distribución** con una barrita por intento (1..10).

### 4\. **Búsqueda inteligente y autocompletado de películas**
El buscador del juego ofrece **sugerencias rápidas** priorizando:
-   Títulos que empiezan con el texto buscado.
-   Luego los que lo contienen, ordenados por popularidad (votos IMDb).\
    De esta manera, es más fácil encontrar películas conocidas y se evitan títulos raros que no aportan al juego.

**Back-end (API de sugerencias):**
-   `moviegame/views.py`

    -   `api_autocomplete(...)`:
        -   Prioriza títulos que **empiezan** con `q`, luego los que **contienen** `q`.
        -   Filtra por películas "jugables" (con `imdb_votes` y `imdb_rating`).
        -   Orden por `imdb_votes` descendente (popularidad).
        -   Param `limit` (por defecto 20).

**Front-end (uso en juego y panel):**
-   `templates/moviegame/game.html`
    -   `autocomplete(q)` + `renderSuggest(...)`: muestra lista y permite clickear para enviar el intento.

-   `templates/moviegame/admin_dashboard.html`
    -   Igual patrón para fijar la secreta desde el panel.

**Datos/OMDb (seed y carga masiva opcional):**

-   `moviegame/services/omdb.py`: cliente OMDb + mapeo a `Pelicula` (campos `duracion_min`, `imdb_rating`, `imdb_votes`, `poster_url`, etc.).
-   **Management commands** (si estás poblando catálogo):
    -   `imdb_curated_seed.py`: genera CSV equilibrado por décadas/géneros/votos.
    -   `omdb_bulk_titles.py`: carga/actualiza películas desde CSV vía OMDb (con `--only-missing`, `--require-fields`, etc.).