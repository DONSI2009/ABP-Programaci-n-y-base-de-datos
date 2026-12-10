# ABP-Programación-y-base-de-datos
## INTEGRANTES: Dayanna Calle, Daniela Contreras, Isabella Manzo, Daniela Muñoz, Ariana Pérez.
## CURSO: 3ro Informática "A"
Contexto

En el comercio electrónico actual de productos de perfumería y cuidado personal, los consumidores demandan plataformas digitales ágiles, intuitivas y estructuradas que les permitan explorar catálogos de fragancias de manera rápida desde cualquier dispositivo. Sin embargo, muchos portales pequeños o en desarrollo presentan interfaces saturadas, listados sin jerarquía visual y procesos de navegación poco eficientes que dificultan la localización inmediata de un producto específico.

Problemática

La ausencia de una clasificación clara y segmentada en los catálogos digitales de perfumería genera fricción en la experiencia del usuario. Cuando las fragancias femeninas, masculinas y los artículos en oferta se muestran mezclados en un único listado genérico, el comprador invierte tiempo innecesario filtrando manualmente opciones que no corresponden a su perfil de búsqueda ni a su presupuesto, lo que incrementa la tasa de abandono antes de concretar la selección del producto.

Solución Propuesta

Se propone el desarrollo de una aplicación web en Django bajo el patrón arquitectónico MVT (Model–View–Template) que centraliza y optimiza la exploración y compra de fragancias mediante una arquitectura de navegación segmentada en tres módulos principales: Perfumes Femeninos, Perfumes Masculinos y Promociones. De este modo, el usuario accede directamente a la categoría de su interés desde el menú principal, consulta fichas técnicas detalladas de cada fragancia y agiliza su decisión de compra mediante consultas dinámicas a la base de datos relacional.

## Diagrama de arquitectura cliente-servidor (navegador ↔ Django ↔ BD)

```mermaid
flowchart TD
    A["Navegador (Cliente)"] -->|1. Petición HTTP| B["Servidor Django"]
    B -->|2. Consulta ORM| C[("Base de datos (API Perfumeria)")]
    C -->|3. Datos| B
    B -->|4. HTML + estáticos| A

```

## Características claves del sitio
* **Catálogo de perfumes:** Visualización general, vista detallada por fragancia y secciones filtradas por categoría (Perfumes Femeninos y Perfumes Masculinos).
* **Promociones:** Módulo dedicado a gestionar y mostrar ofertas activas.
* **Reseñas:** Módulo para almacenar y mostrar opiniones de los usuarios sobre las fragancias.
* **Persistencia de datos:** Gestión dinámica mediante el ORM de Django y base de datos SQLite (`db.sqlite3`).

## Diagrama del patrón MVT (Model-View-Template)

```mermaid
flowchart TD
    U["Usuario / Navegador"] -->|Petición HTTP / URL| URLs["urls.py (catalogo / promociones / reseñas)"]
    URLs -->|Enruta a| V["View (views.py)"]
    V -->|Solicita / guarda datos| M["Model (models.py)"]
    M <-->|Lee / escribe| DB[("Base de Datos")]
    M -->|Devuelve objetos| V
    V -->|Envía contexto| T["Template (*.html)"]
    T -->|Renderiza HTML final| V
    V -->|Respuesta HTTP| U
```

* **Flujo de una petición:** El navegador envía una solicitud HTTP a una URL (`urls.py`), que la redirige a su vista correspondiente (`views.py`). La vista consulta o guarda información en la base de datos mediante el modelo (`models.py`), inserta los datos en la plantilla HTML (`templates/*.html`) y devuelve la página final al navegador.

