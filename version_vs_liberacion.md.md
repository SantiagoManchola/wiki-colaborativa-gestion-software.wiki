# Diferencia entre una versión y una liberación del producto software

En el desarrollo de software, los términos **versión** y **liberación** son utilizados con frecuencia, pero tienen significados distintos. Entender la diferencia entre ambos es crucial para la correcta gestión de proyectos y la planificación de actualizaciones. A continuación, se exploran ambos conceptos y sus diferencias clave.

![imec](https://www.albaibs.es/wp-content/uploads/2020/11/dibujo-puntos-de-venta-fidelizacion.png)

## 1. **Versión del Software**

Una **versión** del software se refiere a un estado específico del producto en su ciclo de vida. Es el resultado de haber implementado un conjunto de cambios o mejoras al software existente. Las versiones están identificadas mediante un sistema de numeración que refleja el nivel de cambio aplicado.

### Características de una versión:

- **Numeración**: Las versiones se representan mediante números que siguen una convención estándar como `1.0.0`, donde:
  - El **primer número** indica una versión **mayor** (por ejemplo, cambios drásticos o una reescritura significativa del software).
  - El **segundo número** representa una versión **menor**, que incluye nuevas funcionalidades o mejoras sin cambiar la estructura principal.
  - El **tercer número** o **parche** (patch) señala correcciones de errores o actualizaciones menores.
  
  Por ejemplo, cambiar de la versión `1.0.0` a `1.1.0` sugiere una mejora significativa sin grandes cambios estructurales, mientras que un cambio de `1.0.0` a `2.0.0` implica una evolución mayor en el software.

- **Desarrollo interno**: Una versión puede ser creada dentro del equipo de desarrollo antes de ser liberada oficialmente. Es decir, una versión del software puede existir en forma de desarrollo continuo (development) o en un entorno de pruebas antes de ser puesta a disposición de los usuarios.
  
- **Cambios acumulativos**: Cada versión refleja el conjunto acumulado de cambios, ya sean nuevas funcionalidades, correcciones de errores, o mejoras de rendimiento.

- **Ciclo de vida interno**: Una versión puede pasar por distintas fases antes de estar lista para su uso final. Estas fases incluyen:
  - **Alpha**: Una versión preliminar con funcionalidades básicas, pero que aún no está completamente probada ni estable.
  - **Beta**: Una versión más cercana al producto final, disponible para pruebas más amplias, pero que puede tener errores.
  - **Release Candidate (RC)**: Una versión casi final que podría liberarse a los usuarios si no se encuentran problemas importantes.

## 2. **Liberación del Software**

La **liberación** de un software (también llamada **release**) es el acto de poner una versión particular del software a disposición de los usuarios o clientes. Esto significa que una liberación es una acción que ocurre una vez que una versión está lista para ser distribuida y utilizada en entornos de producción.

### Características de una liberación:

- **Entrega oficial**: La liberación marca el punto en el que una versión específica del software es oficialmente entregada o distribuida para su uso público o para los clientes de una organización.
  
- **Medio de distribución**: Las liberaciones pueden ser entregadas de diferentes maneras:
  - Como **descargas en línea** desde un sitio web o plataforma de distribución.
  - A través de **repositorios de software** en sistemas de control de versiones (como GitHub o GitLab).
  - Mediante **actualizaciones automáticas** en aplicaciones que ya están instaladas.
  
- **Estabilidad garantizada**: Las versiones liberadas suelen pasar por un proceso riguroso de pruebas, auditorías y revisiones para asegurar que estén listas para ser usadas en entornos reales. Mientras que una versión beta puede ser inestable, la liberación oficial debe cumplir con estándares de calidad y estabilidad.
  
- **Documentación**: Las liberaciones a menudo vienen acompañadas de documentación oficial, que incluye:
  - **Notas de liberación (Release Notes)**: Un resumen de las mejoras, funcionalidades nuevas, correcciones de errores y otros cambios incluidos en la versión liberada.
  - **Guías de instalación y actualización**: Instrucciones para los usuarios sobre cómo instalar o actualizar el software a la nueva liberación.

## 3. **Diferencias clave entre una versión y una liberación**

Aunque ambos términos están relacionados, se pueden destacar las siguientes diferencias:

- **Propósito**: 
  - Una **versión** es un estado específico del software, que puede ser interno y no necesariamente estar disponible para los usuarios finales.
  - Una **liberación** es el acto de hacer pública una versión para ser utilizada o implementada.

- **Accesibilidad**: 
  - Las versiones pueden ser muchas y desarrollarse internamente antes de una liberación. Por ejemplo, un equipo puede crear varias versiones (v1.0.0, v1.1.0, etc.) antes de decidir cuál de ellas se liberará oficialmente.
  - La liberación se refiere a una versión que se distribuye para su uso final.

- **Madurez**: 
  - Una versión puede estar en desarrollo, pruebas o ser una versión beta. No todas las versiones son estables ni están listas para el público.
  - La liberación, por otro lado, es una versión que ha sido probada y validada, y está lista para el entorno de producción.

- **Número de versiones por liberación**: 
  - Una liberación puede incluir una o varias versiones previas que han pasado por ajustes y pruebas. Por ejemplo, una empresa puede liberar el software en la versión `2.0.0`, pero esa liberación podría haber pasado por versiones de prueba internas `2.0.0-alpha`, `2.0.0-beta` y `2.0.0-rc1` antes de ser oficialmente liberada como `2.0.0`.

## 4. **Ejemplo práctico**

Imaginemos que una empresa de software está trabajando en un producto llamado "AppX":

- Durante el desarrollo, el equipo crea varias versiones del software:
  - **Versión 1.0.0**: La versión inicial con funcionalidades básicas.
  - **Versión 1.1.0**: Añade nuevas características.
  - **Versión 1.2.0-beta**: Versión en fase de pruebas internas.
  
- Después de una revisión final, deciden que la **versión 1.2.0** está lista para ser utilizada por los usuarios. Entonces, liberan esta versión al público como la **"Liberación 1.2.0"** de AppX.

Aquí, la versión 1.2.0 es la que ha pasado por varias fases de desarrollo y pruebas, mientras que la liberación se refiere al acto de hacerla disponible para los usuarios.

![fgr](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRjMsZoQOeGOqEvIIbziCNxgHVIhb9L8sQkPA&s)