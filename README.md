# Interfaces extendidas y conflictos de métodos

## Descripción
Ejercicio de Java para practicar la herencia entre interfaces, la implementación de varias interfaces y la resolución de conflictos entre métodos `default`.

## Parte A: Interfaces extendidas
- `Reproducible` define el método `reproducir()`.
- `Grabable` define el método `grabar()`.
- `Multimedia` extiende ambas interfaces.
- `Cancion` implementa `Multimedia`.
- Se utiliza una misma instancia de `Cancion` mediante referencias de tipo `Reproducible`, `Grabable` y `Multimedia`.

Se incluye un comentario explicando que cada variable solo permite llamar a los métodos declarados en su tipo de referencia y sus interfaces heredadas.

## Parte B: Conflicto de métodos default
- `Wifi` y `Bluetooth` incluyen un método `default conectar()`.
- `Telefono` implementa ambas interfaces y sobrescribe `conectar()` para resolver el conflicto.
- Dentro del método sobrescrito se llama a `Wifi.super.conectar()` y después se muestra un mensaje propio.
- Se añade un comentario explicando que, sin sobrescribir `conectar()`, el compilador produce un error por heredar dos implementaciones `default` con la misma firma.

## Conceptos importantes
Interfaces, herencia múltiple de interfaces, polimorfismo, métodos `default`, sobrescritura y resolución de conflictos.

## Conclusión
El ejercicio permite comprender cómo extender interfaces, utilizar distintas referencias para un mismo objeto y resolver conflictos cuando varias interfaces proporcionan métodos por defecto.
