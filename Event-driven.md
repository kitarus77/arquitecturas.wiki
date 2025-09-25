# ¿Qué es Event driven?
Un sistema Event-Driven es aquel que reacciona a eventos.

* Un evento es cualquier suceso relevante que ocurre en el sistema, por ejemplo:

    * “Usuario creado”
    * “Pago completado”
    * “Producto agotado”

En lugar de que un componente llame directamente a otro (modelo clásico de llamada a método), en un sistema ED los componentes emiten eventos y otros componentes los escuchan para reaccionar.

Se basa en dos roles principales:

1. Emisor de eventos (Publisher/Producer) → Genera el evento.
2. Consumidor de eventos (Subscriber/Consumer) → Escucha y actúa cuando ocurre el evento.

# ¿Cómo funciona?
Ejemplo conceptual:
1. Usuario se registra en la app.
2. El servicio de usuarios publica un evento `UsuarioCreado`.
3. Otros servicios reaccionan:

    * Servicio email -> envía correo de bienvenida.
    * Servicio analítica -> Registra nueva cuenta.
    * Servicio recomendaciones-> actualiza sugerencias personalizadas.

Lo importante y la potencia de este tipo de sistema es que todo esto sucede sin la necesidad de que el servicio de usuarios llame directamente a todos esos servicios, únicamente publica el evento y el resto de servicios reaccionan a ese evento en paralelo.

# Principales ventajas
1. Desacoplamiento de componentes

    * Cada servicio emite y escucha eventos, pero no sabe absolutamente nada del resto de servicios.

2. Escalabilidad y resiliencia

    * Se pueden ir agregando consumidores sin necesidad de modificar el productor.
    * Si un consumidor falla, no bloquea al productor.

3. Facilita sistemas distribuidos

    * Ideal para microservicios.
    * Los eventos viajan mediante colas o brokers (Kafka, RabitMQ...).

4. Reactividad

    * Los sistemas reaccionan en tiempo real a lo que sucede.
    * Ejemplo: actualizar dashboards al instante cuando cambia un dato.

5. Auditoría y trazabilidad

    * Los eventos pueden guardarse y reproducirse para reconstruir el estado del sistema (Event Sourcing).

## Comparativa modelo tradicional
| Característica | Sin eventos | Event-Driven |
| -------------- | ----------- | ------------ |
| Comunicación | Sincrónica, llamada directa | Asincrónica, basada en eventos |
| Acoplamiento | Alto, conoce a otros servicios | Bajo, solo emite y escucha |
| Escalabilidad | Limitada | Muy escalable |
| Trazabilidad | Limitada | Fácil (event log) |

# Detalle técnico
## Conceptos clave
* **Eventos de dominio**: hechos que ocurrieron y que otros sistemas podrían necesitar conocer (`PlayerAppliedTeam`, `LineupClosed`).

* **Comandos vs Eventos**:

    * **Comando **= “haz algo” (imperativo, enviado a un micro específico).
    * **Evento **= “algo ha ocurrido” (informativo, broadcast a quien esté interesado).

* **Event Sourcing** (opcional): guardar cada cambio como un evento.
* **Pub/Sub**: patrón donde los productores publican eventos y los consumidores se suscriben sin conocer al productor.
* **CQRS**: separar lectura y escritura, ideal cuando combinas REST con event-driven.

## Patrones y buenas prácticas
* **Idempotencia**: un evento puede llegar varias veces, los consumidores deben manejarlo sin efectos negativos.
* **Filtrado por contexto**: un micro solo procesa los eventos que le interesan (p. ej., `teamId`).
* **Eventos ricos en información**: enviar toda la info relevante para no hacer queries innecesarias a otro micro.
* **Auditoría y trazabilidad**: guarda logs o usa un “event store” para debug y reproducir flujos.

## Herramientas y tecnología

Depende de tu stack:

* **Kafka**: estándar para pub/sub y event streaming.
* **RabbitMQ**: colas más tradicionales, fácil de entender.
* **Spring Cloud Stream**: abstrae Kafka/RabbitMQ, muy fácil de integrar en microservicios.
* **Debezium**: captura cambios de DB y los publica como eventos (opcional).

### Resumen
Event-Driven es un patrón donde los sistemas reaccionan a sucesos en lugar de llamarse directamente, lo que permite desacoplar componentes, escalar mejor y reaccionar en tiempo real a los cambios.

### Implementación de ejemplo
Si quieres un ejemplo de implementación con SpringBoot, puedes dirigirte a la Wiki de mis implementaciones haciendo click en el siguiente enlace
<br> [Kafka - SpringBoot implementation](https://github.com/kitarus77/implementaciones/wiki/Kafka-%E2%80%90-SpringBoot)




