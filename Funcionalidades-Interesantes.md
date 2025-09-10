# 1) Motor del juego (adivinanza + feedback tipo Wordle)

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

Archivos implicados

1) Rutas

**`moviegame/urls.py`**
-   Ruta de juego (página): **línea 10** → `path("", views.game_view, name="game")`
-   Endpoint para registrar intentos (JSON): **línea 17** → `path("api/intentos/", views.api_registrar_intento, name="api_intentos")`
-   Autocompletado de títulos (JSON): **línea 18** → `path("api/autocomplete/", views.api_autocomplete, name="api_autocomplete")`

* * * * *

2) Vistas (controlador)

**`moviegame/views.py`**

-   **`game_view`** (prepara partida del día, intentos y revelación cuando termina):
    -   Definición y cuerpo: **líneas 37--65**
    -   Selección de "secreta": **línea 46** (llama a `seleccionar_pelicula_diaria`)
    -   Cálculo de intentos restantes y envío al template: **líneas 43--48**

-   **`api_registrar_intento`** (recibe un intento por POST y responde JSON con colores/estado):
    -   Decoradores y firma: **líneas 89--91**
    -   Si la partida ya terminó → devolver revelación: **líneas 95--105**
    -   Resolver película recibida (`pelicula_id` o `titulo`): **líneas 106--117**
    -   Registrar intento (llama a servicio) y manejar errores: **líneas 119--135**
    -   Si terminó (ganó/perdió), incluir revelación en la respuesta: **líneas 136--141**
    -   Respuesta JSON (número de intento, colores, estado, restantes...): **líneas 143--154**

-   **`api_autocomplete`** (sugerencias para el buscador):
    -   Firma y docstring: **líneas 158--166**
    -   Parseo de `q` y `limit`: **líneas 167--171**
    -   Sin query → vacío: **líneas 173--175**
    -   Prioriza `istartswith` y luego `icontains` sin duplicar: **líneas 176--188**

    -   Retorno JSON: **línea 189**

* * * * *

3) Servicios (lógica de dominio / comparadores)
===============================================

**`moviegame/services/game_service.py`**

-   Normalizaciones auxiliares:

    -   `_norm`: **líneas 26--30**

    -   `_apellido`: **líneas 31--35**

-   Selección determinística de "película del día" (si no usas selección manual):

    -   `seleccionar_pelicula_diaria`: **líneas 36--45**

-   **Comparadores (colores) por atributo**:

    -   **Año** (`VERDE` exacto, `AMARILLO` ±2, `GRIS` resto):\
        `_color_anio`: **líneas 46--52**

    -   **Género** (principal igual → `VERDE`; comparten alguno → `AMARILLO`; si no → `GRIS`):\
        `_color_genero`: **líneas 53--61** (devuelve `GRIS` si faltan datos: **líneas 56--57**)

    -   **Director** (igual → `VERDE`; mismo apellido → `AMARILLO`; si no → `GRIS`):\
        `_color_director`: **líneas 64--69**

    -   **Actores** (≥2 en común → `VERDE`; 1 en común → `AMARILLO`; 0 → `GRIS`):\
        `_color_actores`: **líneas 71--79**

-   **Registro del intento** (crea `Intento`, calcula colores, guarda `Feedback`, actualiza estado/racha):

    -   Firma: **línea 82**

    -   Obtener/crear partida del día: **líneas 84--89**

    -   Cortar si ya terminó: **líneas 90--93**

    -   Número de intento y tope: **líneas 94--100**

    -   Crear `Intento`: **líneas 101--103**

    -   Calcular colores por atributo: **líneas 105--108**

    -   Determinar acierto total (todos verdes): **líneas 110--115**

    -   Crear **`Feedback`**: **líneas 117--122**

    -   Actualizar estado y rachas: **líneas 124--135**

    -   Guardar estado de partida y **retorno estructurado**: **líneas 136--146**

* * * * *

4) Modelos (persistencia intento/feedback)
==========================================

**`moviegame/models.py`**

-   **Enums** (colores y estado):

    -   `ColorCategoria`: **líneas 8--11**

    -   `EstadoPartida`: **líneas 13--15**

-   **Pelicula** (datos base y helpers `lista_generos` / `lista_actores`):\
    **líneas 19--39**

-   **Partida** (una por jugador y día):\
    **líneas 51--66**\
    (unicidad por jugador+fecha: **línea 60**, intentos máximos: **línea 56**)

-   **Intento** (N por partida, numerados):\
    **líneas 67--79**

-   **Feedback** (1 a 1 con Intento; colores por atributo + `es_correcto`):\
    **líneas 81--90**

    -   Campos de color: **líneas 83--86**

    -   Flag de acierto: **línea 87**

> Estas clases son las que el servicio crea/lee para registrar los intentos y devolver los colores al front.

* * * * *

5) Template del juego (UI + llamadas AJAX)
==========================================

**`moviegame/templates/moviegame/game.html`**

-   **Fetch al endpoint de intentos** (`POST` a `api_intentos` con CSRF): **líneas 21--31**\
    (URL resolvida por `{% url 'moviegame:api_intentos' %}` en **línea 25**)

-   **Form del intento** (input + botón) y contenedor de sugerencias:

    -   Formulario: **líneas 84--88**

    -   Input texto: **línea 86**

    -   Contenedor de sugerencias: **línea 89**

-   **Eventos JS**:

    -   `DOMContentLoaded` + listeners: **líneas 53--77**

    -   Input con debounce y render de sugerencias: **líneas 56--70**

    -   Submit del form → llama `enviar(...)`: **líneas 71--75**

-   **Grilla de intentos con colores** (render server-side para historial inicial):\
    **líneas 91--103** (otra repetición 105--111 en tu archivo actual)

-   **Revelación del objetivo** (solo si terminó):

    -   Función JS `mostrarRevelacion(...)`: **líneas 11--18**

    -   Caja de revelación (card) con título/poster: **líneas 119--124**