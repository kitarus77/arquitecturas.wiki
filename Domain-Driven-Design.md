<img width="279" height="180" alt="image" src="https://github.com/user-attachments/assets/66a161ca-f5af-4a9d-86a1-ec2c825bfe99" />

# ¿Qué es DDD?

Domain-Driven Design (DDD) no es un framework ni un patrón como MVC o Hexagonal, sino una forma de pensar y estructurar software.
Su idea central es que el dominio (la lógica de negocio) es lo más importante y debe guiar el diseño del sistema. En otras palabras:

* No empiezas por las tablas de la base de datos ni por los controladores REST.
* Empiezas por el lenguaje y las reglas del negocio.

# Diferencias con Hexagonal y MVC

* MVC: organiza el código en capas técnicas (vista, controlador, modelo). Sirve para apps simples, pero a medida que crece la lógica, el “modelo” se convierte en un cajón de sastre.
* Hexagonal (Ports & Adapters): ya es más cercano a DDD, porque separa el núcleo (dominio + aplicación) de las infraestructuras (bases de datos, APIs externas, UI…).

DDD y Hexagonal se complementan:

* Hexagonal define cómo separar (con puertos y adaptadores).
* DDD define qué va dentro del dominio y cómo modelarlo.

# Capas típicas en DDD

Imagina una cebolla (Onion Architecture), que es muy parecida a la hexagonal:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/bb9b4db6-b5fe-4ddd-8a79-63b1bdab3a2e" />

1. Dominio (el corazón):

   * Entidades: objetos con identidad propia (ej: Pedido, Usuario).
   * Value Objects: objetos que representan conceptos sin identidad (ej: Email, Dinero).
   * Agregados: conjuntos de entidades y value objects que forman una unidad de consistencia.
   * Servicios de dominio: lógica que no encaja en una entidad concreta.
   * Eventos de dominio: cosas que suceden en el negocio (ej: PedidoCreado).

2. Aplicación (orquestador):

   * Casos de uso del negocio (ej: CrearPedidoHandler, ProcesarPagoHandler).
   * No tiene lógica de negocio compleja, solo coordina el dominio.

3. Infraestructura (afuera):

   * Adaptadores para bases de datos, APIs externas, colas, etc.
   * Implementaciones concretas de interfaces que el dominio o la aplicación necesitan.

## Analogía sencilla con un restaurante 🍽️

* Dominio: las recetas y la cocina. Aquí está el conocimiento real del negocio.
* Aplicación: el camarero que recibe tu pedido y se lo pasa a cocina. Orquesta, pero no cocina.
* Infraestructura: el menú impreso, la caja registradora, la nevera y las ollas. Son necesarias, pero el restaurante podría cambiar de impresora o nevera y la receta sigue igual.