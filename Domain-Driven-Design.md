# ¿Qué es DDD?

**Domain-Driven Design (DDD)** no es un framework ni un patrón como MVC o Hexagonal, sino una forma de pensar y estructurar software.
Su idea central es que el dominio (la lógica de negocio) es lo más importante y debe guiar el diseño del sistema. En otras palabras:

* No empiezas por las tablas de la base de datos ni por los controladores REST.
* Empiezas por el lenguaje y las reglas del negocio.

# Diferencias con Hexagonal y MVC

* **MVC** : organiza el código en capas técnicas (vista, controlador, modelo). Sirve para apps simples, pero a medida que crece la lógica, el “modelo” se convierte en un cajón de sastre.
* **Hexagonal (Ports & Adapters)** : ya es más cercano a DDD, porque separa el núcleo (dominio + aplicación) de las infraestructuras (bases de datos, APIs externas, UI…).

DDD y Hexagonal **se complementan** :

* **Hexagonal** define cómo separar (con puertos y adaptadores).
* **DDD** define qué va dentro del dominio y cómo modelarlo.

# Capas típicas en DDD

Imagina una cebolla (Onion Architecture), que es muy parecida a la hexagonal:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/bb9b4db6-b5fe-4ddd-8a79-63b1bdab3a2e" />

1. **Dominio (el corazón)** :

   * Entidades: objetos con identidad propia (ej: Pedido, Usuario).
   * Value Objects: objetos que representan conceptos sin identidad (ej: Email, Dinero).
   * Agregados: conjuntos de entidades y value objects que forman una unidad de consistencia.
   * Servicios de dominio: lógica que no encaja en una entidad concreta.
   * Eventos de dominio: cosas que suceden en el negocio (ej: PedidoCreado).

2. **Aplicación (orquestador)** :

   * Casos de uso del negocio (ej: CrearPedidoHandler, ProcesarPagoHandler).
   * No tiene lógica de negocio compleja, solo coordina el dominio.

3. **Infraestructura (tecnologías)** :

   * Adaptadores para bases de datos, APIs externas, colas, etc.
   * Implementaciones concretas de interfaces que el dominio o la aplicación necesitan.

Podemos realizar una simple analogía con un restaurante, por ejemplo:

* **Dominio** : serían las recetas y la cocina. Aquí es donde reside el conocimiento real del negocio.
* **Aplicación** : sería el camarero que recibe tu pedido y se lo pasa a cocina. Orquesta, pero no cocina.
* **Infraestructura** : sería el menú impreso, la caja registradora, la nevera y las ollas. Son necesarias, pero el restaurante podría cambiar de impresora o nevera y la receta sigue igual.

## Dominio
### Entidades
Tienen identidad única (normalmente un id). Aunque cambien sus atributos, siguen siendo la misma. Piensa en ello por ejemplo como personas, pedidos, usuarios…

```java
// Aunque cambie el estado, el Pedido con id 123 (por ejemplo) sigue siendo el mismo.
class Pedido {
    private final UUID id;        // Identidad
    private Estado estado;        // Pendiente, Pagado, Enviado...
    private List<LineaPedido> lineas;

    // getters, lógica de negocio...
}
```

### Value Objects

No tienen identidad propia, importan sus atributos. Son **inmutables** (si cambias algo, creas uno nuevo). Ejemplos: dinero, email, dirección, coordenadas…

```java
// Dos Dinero(10, "EUR") son iguales, aunque estén en objetos distintos en memoria.
// Si necesitas cambiar la cantidad, no la modificas, sino que creas otro Dinero, por eso no hay setters.
class Dinero {
    private final BigDecimal cantidad;
    private final String moneda;

    public Dinero(BigDecimal cantidad, String moneda) {
        if (cantidad.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("El dinero no puede ser negativo");
        }
        this.cantidad = cantidad;
        this.moneda = moneda;
    }

    // equals y hashCode comparan por valor, no por referencia
}
```

⚠️ Error común: querer envolver todo atributo en VO.

* No necesitas un VO para un simple String nombre si no hay reglas asociadas.
* No conviertas LocalDate en FechaNacimiento a menos que quieras validar (ej: "no puede ser futura").
* No conviertas int cantidad en Cantidad a menos que haya reglas (ej: "no puede ser negativa").

Regla práctica para identificar elementos DDD:

* ¿Tiene identidad propia? → Entidad.
* ¿Es solo un valor con reglas/validación? → Value Object.
* ¿Es un dato trivial (sin reglas)? → atributo simple.

### Agregados

Son agrupaciones de entidades y value objects que forman una unidad de consistencia. Tienen una raíz de agregado (Aggregate Root) que:

* Expone el acceso al resto.
* Garantiza las invariantes (reglas del negocio que deben cumplirse siempre).
* Se identifica por su id.

```java
// Este sería el agregado raíz (root)
class Pedido {
    private final UUID id;
    private final List<LineaPedido> lineas = new ArrayList<>();
    private Estado estado; // Enum, no hace falta VO

    // Mediante este método permitimos agregar lineas de pedido, no se permite hacer la operación desde fuera
    public void agregarLinea(ProductoId productoId, int cantidad, Dinero precioUnitario) {
        if (estado != Estado.PENDIENTE) {
            throw new IllegalStateException("No se pueden agregar líneas a un pedido confirmado");
        }
        lineas.add(new LineaPedido(productoId, cantidad, precioUnitario));
    }
}
```

```java
class LineaPedido {
    private final ProductoId productoId; // Value Object
    private final int cantidad;
    private final Dinero precioUnitario; // Value Object

    // getters...
}
```

### Ejemplo práctico con Pedido
He subido un ejemplo muy básico con un agregado llamado Pedido, lo podéis encontrar en el siguiente [enlace](https://github.com/kitarus77/arquitecturas/tree/ddd)