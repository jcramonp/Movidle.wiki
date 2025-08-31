### 1. Principios de Ingeniería de Software
Seguiremos los principios fundamentales para construir un software robusto y sostenible.

* DRY (Don't Repeat Yourself): Evitaremos la duplicación de código a toda costa. Si una pieza de lógica se utiliza en más de un lugar, la encapsularemos en una función, un método o un manager de modelo para su reutilización. Esto reduce la complejidad y facilita las futuras modificaciones.

* ETC (Easy to Change): El código debe ser modular y fácil de modificar. Nos aseguraremos de que los cambios en una parte del sistema no causen efectos secundarios inesperados en otra.

* Simplicidad: Preferimos las soluciones simples y claras a las complejas. Un código sencillo es más fácil de entender, probar y depurar, y reduce la probabilidad de errores.

### 2. Reglas Específicas para la Arquitectura MVT de Django
Estas reglas definen el uso adecuado de cada capa de la arquitectura del proyecto.

* Modelos (Capa de Datos)
Nomenclatura: Los nombres de las clases de modelo deben ser en CamelCase y en singular (ej. Jugador, Pelicula, Partida).

Método __str__: Todos los modelos deben tener un método __str__ que retorne una representación legible de la instancia. Esto es crucial para el panel de administración de Django y la depuración.

Base de Datos: No se deben realizar consultas SQL directamente en las vistas o plantillas. Toda la interacción con la base de datos debe hacerse a través del ORM (Object-Relational Mapper) de Django, que se encuentra en los modelos.

* Vistas (Capa Lógica/Controladora)
Responsabilidad Única: Cada vista debe tener una sola responsabilidad. Por ejemplo, una vista puede procesar la adivinanza del usuario, y otra puede gestionar el registro de usuarios. No mezclarán lógicas.

Separación de Lógica: Las vistas deben contener la lógica de negocio, pero no la lógica de presentación. Todo el código que decida qué datos enviar a la plantilla debe estar aquí.

Funciones vs. Clases: Se preferirá el uso de vistas basadas en clases (CBV) para funcionalidades complejas (por ejemplo, ListView para las estadísticas del jugador), y las vistas basadas en funciones (FBV) para lógica simple.

* Plantillas (Capa de Presentación)
Herencia de Plantillas: Usaremos un archivo base.html que contendrá la estructura general de la página (barra de navegación, pie de página, etc.). Todas las demás plantillas extenderán de base.html para asegurar la consistencia del diseño.

Sin Lógica de Negocio: Las plantillas solo deben contener código de presentación (HTML, CSS y JavaScript) y lógica simple del motor de plantillas de Django. Cualquier cálculo o decisión de negocio debe realizarse en las vistas.

Archivos Estáticos: Todo el CSS y JavaScript externo debe estar en la carpeta static de la aplicación.

* URLs (Rutas)
Nombres de Rutas: Se utilizarán nombres descriptivos para las rutas (path). Por ejemplo, path('juego/', views.game, name='juego').

Organización: Se usará un archivo urls.py por cada aplicación de Django (user y movie) para mantener las rutas organizadas.