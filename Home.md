Pathways... a restful API written in nodejs express which provides...

* A no frills, volatile pit stop for data between application instances.
* Absolute minimal security
* Use at your own risk: no guarantees of pretty much anything.

Competing products: RabbitMQ, Redis, Azure Service Bus

What it is NOT:
* A 1 to many (observers) mechanism.. look somewhere else.
* A long term storage service.
* Anything where the sending application assumes delivery to the (or any) receiver will occur.

