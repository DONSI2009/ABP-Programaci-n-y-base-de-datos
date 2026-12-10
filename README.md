# ABP-Programación-y-base-de-datos

Contexto

En el comercio electrónico actual de productos de perfumería y cuidado personal, los consumidores demandan plataformas digitales ágiles, intuitivas y estructuradas que les permitan explorar catálogos de fragancias de manera rápida desde cualquier dispositivo. Sin embargo, muchos portales pequeños o en desarrollo presentan interfaces saturadas, listados sin jerarquía visual y procesos de navegación poco eficientes que dificultan la localización inmediata de un producto específico.

Problemática

La ausencia de una clasificación clara y segmentada en los catálogos digitales de perfumería genera fricción en la experiencia del usuario. Cuando las fragancias femeninas, masculinas y los artículos en oferta se muestran mezclados en un único listado genérico, el comprador invierte tiempo innecesario filtrando manualmente opciones que no corresponden a su perfil de búsqueda ni a su presupuesto, lo que incrementa la tasa de abandono antes de concretar la selección del producto.

Solución Propuesta

Se propone el desarrollo de una aplicación web en Django bajo el patrón arquitectónico MVT (Model–View–Template) que centraliza y optimiza la exploración y compra de fragancias mediante una arquitectura de navegación segmentada en tres módulos principales: Perfumes Femeninos, Perfumes Masculinos y Promociones. De este modo, el usuario accede directamente a la categoría de su interés desde el menú principal, consulta fichas técnicas detalladas de cada fragancia y agiliza su decisión de compra mediante consultas dinámicas a la base de datos relacional.

## Diagrama de arquitectura cliente-servidor (navegador ↔ Django ↔ BD)

```mermaid
flowchart LR
    A["Navegador Web (Cliente)"] -->|1. Petición HTTP / Formularios| B["Servidor Django (Python / MVT)"]
    B -->|2. Consultas y escrituras ORM| C[("Base de Datos SQLite (db.sqlite3)")]
    C -->|3. Registros y datos| B
    B -->|4. Respuesta HTML + archivos estáticos| A

