## Guía de Estilo de Programación
Para mantener la consistencia del código, nuestro equipo utilizará Black, un formateador de código Python, que aplica automáticamente un estilo estándar y uniforme. Esto elimina la necesidad de discutir las reglas de formato, permitiéndonos enfocarnos en la lógica del negocio.

**Cómo Usar Black**

**1. Instalación:** Primero, asegúrate de que Black esté instalado en tu entorno virtual. Si aún no lo está, usa el siguiente comando en tu terminal:
`pip install black`

**2. Integración en PyCharm:** Para usar Black directamente en PyCharm, ve a File > Settings (o PyCharm > Preferences en macOS).

* Ve a Tools > External Tools.

* Haz clic en el signo + para agregar una nueva herramienta.

* Completa los campos de la siguiente manera:

* Name: Black

* Program: La ruta a tu ejecutable de Black.

* Arguments: $FilePath$

* Working directory: $ProjectFileDir$

* Ahora, para formatear un archivo, haz clic derecho y selecciona External Tools > Black. Para mayor comodidad, puedes asignar un atajo de teclado en Settings > Keymap.


### Qué hace
- **Límites de línea**: ajusta a **88 caracteres** por defecto; rompe líneas antes de operadores binarios.
- **Comillas**: normaliza a **dobles** (`"..."`) salvo que introduciría más escapes.
- **Espacios**: aplica PEP 8 (tras comas, alrededor de `:` en dicts y `->` en type hints, etc.).
- **Estructuras largas**: divide llamadas/listas/dicts en varias líneas con **coma final** para diffs limpios.
- **Saltos de línea e indentación**: 4 espacios; **2** entre funciones top-level, **1** entre métodos; **newline final**.
- **Limpieza**: elimina `;`, paréntesis innecesarios y separa múltiples sentencias en una misma línea.
- **Literales**: ordena prefijos de strings (p. ej., `rf""`) y estandariza algunos literales sin cambiar el significado.

> **Lo que NO hace**: no reordena imports, no borra código muerto ni “optimiza” (eso es cosa de `isort`, `ruff`, etc.).



***
## Flujo de Trabajo y Ramas
* **main:** Esta es nuestra rama de producción. El código aquí siempre debe estar funcional. No trabajaremos directamente en ella.

* **develop:** Esta rama es para el desarrollo. Todas las nuevas funcionalidades se fusionarán aquí.

* **Ramas de funcionalidad (feature):** Cada uno de nosotros creará una rama a partir de develop para cada tarea que realicemos. Nombra tus ramas de forma descriptiva, como feature/user-login o feature/movie-logic.

**Flujo de Trabajo del Equipo**
1. Crea tu rama de trabajo: Antes de empezar una tarea, haz `checkout `a `develop `y crea una nueva rama: `git checkout -b feature/nombre-de-la-tarea.`

2. Haz commits en tu rama: Trabaja y realiza `commits `en tu rama de `feature`.

3. Abre un "pull request" (PR): Cuando termines una tarea, sube tu rama y abre un PR a la rama `develop`.

4. Revisa y fusiona: Tu compañero revisa el código en el PR. Una vez aprobado, se fusiona en `develop`.

Al seguir esta guía, nos aseguramos de que el código sea consistente y que la colaboración sea fluida.