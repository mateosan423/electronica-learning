# Mesa del kit Arduino

Página interactiva en español para aprender electrónica con un kit **Arduino UNO R3**: una mesa en 3D con 36 tipos de piezas y 47 proyectos con armado paso a paso.

## Qué se puede hacer

- **Explorar las piezas:** al tocar una, se levanta, se puede girar y muestra qué es, cuántas trae el kit y una idea para probar.
- **Filtrar por tipo** o elegir una pieza desde la lista "Ir a una pieza".
- **Ver proyectos:** con las piezas que usa cada uno, su nivel y cómo funciona. Se pueden filtrar por una pieza.
- **Armar paso a paso:** muestra dónde va cada pieza y cable en la protoboard y a qué pin de la placa. Al tocar una pieza del armado se ven sus lados (+ y −).
- **Controlar la vista:** girar, acercar y mover la cámara, y apagar la animación.

## Cómo abrirlo

No hay que instalar ni compilar nada: abrí `index.html` en un navegador con WebGL. Se necesita internet, porque Three.js y las fuentes se cargan desde internet.

También se puede servir localmente:

```bash
python3 -m http.server 8000
```

y entrar a `http://localhost:8000`.

## Pantalla LCD (adaptador I2C)

La pantalla 1602A del kit trae soldado atrás un adaptador I2C, así que todos los armados la conectan con 4 cables:

| Pin de la pantalla | Va a |
|---|---|
| GND | GND (línea azul de la protoboard) |
| VCC | 5V (línea roja de la protoboard) |
| SDA | A4 |
| SCL | A5 |

No necesita potenciómetro ni resistencia. Si prende pero no se ven letras, girá despacio el tornillo azul del adaptador (contraste).

## Programas y librerías

La página muestra cómo armar cada proyecto, pero no incluye el código de Arduino. Para programarlos con el Arduino IDE, según la pieza se usan estas librerías:

| Pieza | Librería |
|---|---|
| Sensor de temperatura y humedad DHT11 | `DHT sensor library` |
| Receptor infrarrojo | `IRremote` |
| Módulo lector RFID RC522 | `MFRC522` |
| Teclado matricial 4x4 | `Keypad` |
| Pantalla LCD 1602A | `LiquidCrystal I2C` |
| Servomotor SG90 | `Servo` |
| Motor paso a paso de 5 V | `Stepper` |
| Módulo reloj de tiempo real DS1302 | `Rtc by Makuna` |

## Piezas del kit

### Placa y conexiones

| Pieza | Cantidad |
|---|---|
| Placa UNO R3 compatible con Arduino | 1 unidad |
| Cable USB azul | 1 unidad |
| Protoboard MB-102 | 1 unidad |
| Cables jumper para protoboard | 65 unidades |
| Cables jumper macho-hembra | 1 paquete |
| Cable adaptador para batería de 9 V | 1 unidad (sin batería) |
| Caja organizadora | 1 unidad |
| Resistencias surtidas | 30 unidades |

### Sensores

| Pieza | Cantidad |
|---|---|
| Interruptores de inclinación tipo bola | 5 unidades |
| Sensor de temperatura y humedad DHT11 | 1 unidad |
| Sensor de nivel de agua | 1 unidad |
| Módulo sensor de sonido | 1 unidad |
| Módulo sensor de llama | 1 unidad |
| Termistor | 1 unidad |
| Fotorresistencias | 3 unidades |
| Receptor infrarrojo | 1 unidad |

### Luces, pantallas y sonido

| Pieza | Cantidad |
|---|---|
| LED de colores | 15 unidades: 5 rojos, 5 amarillos y 5 verdes |
| Buzzers | 2 unidades: 1 activo y 1 pasivo |
| Display de 7 segmentos de 4 dígitos | 1 unidad |
| Display de 7 segmentos de 1 dígito | 1 unidad |
| Matriz de LED 8x8 | 1 unidad (figura como «matriz de tubos») |
| Módulo LED RGB | 1 unidad |
| Pantalla LCD 1602A | 1 unidad |

### Motores

| Pieza | Cantidad |
|---|---|
| Servomotor SG90 | 1 unidad |
| Motor paso a paso de 5 V | 1 unidad |
| Módulo controlador ULN2003 | 1 unidad |

### Controles

| Pieza | Cantidad |
|---|---|
| Potenciómetro | 1 unidad |
| Teclado matricial 4x4 | 1 unidad |
| Control remoto infrarrojo | 1 unidad |
| Módulo joystick | 1 unidad |

### Módulos y chips

| Pieza | Cantidad |
|---|---|
| Circuito integrado 74HC595N | 1 unidad |
| Módulo relé de 5 V | 1 unidad |
| Módulo lector RFID RC522 | 1 unidad |
| Llavero RFID | 1 unidad |
| Tarjeta RFID | 1 unidad |
| Módulo reloj de tiempo real DS1302 | 1 unidad |

## Proyectos

Además de las piezas de cada fila, los armados usan la base: Placa UNO R3 compatible con Arduino, Cable USB azul, Protoboard MB-102, Cables jumper para protoboard.

### Fácil (15)

| Proyecto | Piezas |
|---|---|
| Semáforo | LED de colores, Resistencias surtidas |
| Luces del carro fantástico | LED de colores, Resistencias surtidas |
| Luz nocturna automática | Fotorresistencias, Resistencias surtidas, LED de colores |
| Regulador de brillo | Potenciómetro, LED de colores, Resistencias surtidas |
| Lámpara de colores | Módulo LED RGB, Potenciómetro, Resistencias surtidas, Cables jumper macho-hembra |
| Dado electrónico | Display de 7 segmentos de 1 dígito, Interruptores de inclinación tipo bola, Resistencias surtidas |
| Alarma de movimiento | Interruptores de inclinación tipo bola, Buzzers |
| Detector de fuego | Módulo sensor de llama, Buzzers, LED de colores, Resistencias surtidas, Cables jumper macho-hembra |
| Aviso de nivel de agua | Sensor de nivel de agua, Buzzers, LED de colores, Resistencias surtidas, Cables jumper macho-hembra |
| Luz con aplausos | Módulo sensor de sonido, LED de colores, Resistencias surtidas, Cables jumper macho-hembra |
| Caja de música | Buzzers |
| Theremin de luz | Fotorresistencias, Resistencias surtidas, Buzzers |
| Mensajes en código Morse | LED de colores, Resistencias surtidas, Buzzers |
| Barrera con perilla | Potenciómetro, Servomotor SG90 |
| Contador binario | Circuito integrado 74HC595N, LED de colores, Resistencias surtidas |

### Intermedio (20)

| Proyecto | Piezas |
|---|---|
| Semáforo con cuenta regresiva | LED de colores, Display de 7 segmentos de 1 dígito, Buzzers, Resistencias surtidas |
| Termómetro de colores | Termistor, Resistencias surtidas, Módulo LED RGB, Cables jumper macho-hembra |
| Mini estación del clima | Sensor de temperatura y humedad DHT11, Pantalla LCD 1602A, Cables jumper macho-hembra |
| Reloj digital | Módulo reloj de tiempo real DS1302, Display de 7 segmentos de 4 dígitos, Circuito integrado 74HC595N, Resistencias surtidas, Cables jumper macho-hembra |
| Cronómetro | Display de 7 segmentos de 4 dígitos, Circuito integrado 74HC595N, Módulo joystick, Resistencias surtidas, Cables jumper macho-hembra |
| Luces a control remoto | Receptor infrarrojo, Control remoto infrarrojo, LED de colores, Resistencias surtidas |
| Barrera de parqueadero | Receptor infrarrojo, Control remoto infrarrojo, Servomotor SG90 |
| Persiana automática | Fotorresistencias, Motor paso a paso de 5 V, Módulo controlador ULN2003, Resistencias surtidas, Cables jumper macho-hembra |
| Medidor de ruido | Módulo sensor de sonido, LED de colores, Resistencias surtidas, Cables jumper macho-hembra |
| Juego de reflejos | LED de colores, Módulo joystick, Buzzers, Resistencias surtidas, Cables jumper macho-hembra |
| Piano de 16 teclas | Teclado matricial 4x4, Buzzers, Cables jumper macho-hembra |
| Simón dice | Teclado matricial 4x4, LED de colores, Buzzers, Resistencias surtidas, Cables jumper macho-hembra |
| Cartel luminoso | Matriz de LED 8x8, Circuito integrado 74HC595N, Resistencias surtidas, Cables jumper macho-hembra |
| Calculadora | Teclado matricial 4x4, Pantalla LCD 1602A, Cables jumper macho-hembra |
| Temporizador de cocina | Teclado matricial 4x4, Pantalla LCD 1602A, Buzzers, Cables jumper macho-hembra |
| Lector de tarjetas | Módulo lector RFID RC522, Llavero RFID, Tarjeta RFID, Pantalla LCD 1602A, Cables jumper macho-hembra |
| Apuntador con joystick | Módulo joystick, Servomotor SG90, Cables jumper macho-hembra |
| Seguidor de luz | Fotorresistencias, Servomotor SG90, Resistencias surtidas |
| Base giratoria para fotos | Motor paso a paso de 5 V, Módulo controlador ULN2003, Módulo joystick, Cables jumper macho-hembra |
| Reloj de aguja | Módulo reloj de tiempo real DS1302, Motor paso a paso de 5 V, Módulo controlador ULN2003, Cables jumper macho-hembra |

### Avanzado (12)

| Proyecto | Piezas |
|---|---|
| Despertador | Módulo reloj de tiempo real DS1302, Display de 7 segmentos de 4 dígitos, Circuito integrado 74HC595N, Buzzers, Módulo joystick, Resistencias surtidas, Cables jumper macho-hembra |
| Cerradura con clave | Teclado matricial 4x4, Servomotor SG90, Pantalla LCD 1602A, Buzzers, Cables jumper macho-hembra |
| Cerradura con tarjeta | Módulo lector RFID RC522, Llavero RFID, Tarjeta RFID, Servomotor SG90, Buzzers, LED de colores, Resistencias surtidas, Cables jumper macho-hembra |
| Caja fuerte de doble seguridad | Módulo lector RFID RC522, Llavero RFID, Tarjeta RFID, Teclado matricial 4x4, Servomotor SG90, Buzzers, Cables jumper macho-hembra |
| Control de asistencia | Módulo lector RFID RC522, Llavero RFID, Tarjeta RFID, Módulo reloj de tiempo real DS1302, Pantalla LCD 1602A, Cables jumper macho-hembra |
| Culebrita | Matriz de LED 8x8, Circuito integrado 74HC595N, Módulo joystick, Resistencias surtidas, Cables jumper macho-hembra |
| Pong de un jugador | Matriz de LED 8x8, Circuito integrado 74HC595N, Potenciómetro, Resistencias surtidas, Cables jumper macho-hembra |
| Comedero para mascotas | Módulo reloj de tiempo real DS1302, Servomotor SG90, Pantalla LCD 1602A, Cables jumper macho-hembra |
| Termostato | Sensor de temperatura y humedad DHT11, Módulo relé de 5 V, Pantalla LCD 1602A, Buzzers, Cables jumper macho-hembra |
| Central de alarma | Módulo sensor de llama, Sensor de nivel de agua, Interruptores de inclinación tipo bola, Módulo sensor de sonido, Pantalla LCD 1602A, Buzzers, Cables jumper macho-hembra |
| Casa inteligente en maqueta | Sensor de temperatura y humedad DHT11, Fotorresistencias, Receptor infrarrojo, Control remoto infrarrojo, Módulo relé de 5 V, Pantalla LCD 1602A, Resistencias surtidas, Cables jumper macho-hembra |
| Ascensor en maqueta | Motor paso a paso de 5 V, Módulo controlador ULN2003, Receptor infrarrojo, Control remoto infrarrojo, Display de 7 segmentos de 1 dígito, Resistencias surtidas, Cables jumper macho-hembra |

## Cómo está hecho

Todo está en `index.html`: HTML, estilos y JavaScript, con [Three.js](https://threejs.org/) r128 y `OrbitControls` desde CDN. Los modelos 3D se generan por código.

| Parte | Qué contiene |
|---|---|
| `DATA` | Nombre, categoría, cantidad y textos de cada pieza |
| `PROY` | Proyectos: nombre, nivel, piezas, descripción y cómo funciona |
| `BIB` y `OJO` | Librería y advertencia de cada pieza |
| `BUILD` | Modelo 3D de cada pieza, en el mismo orden que `DATA` |
| `ARM` | Qué se conecta en cada proyecto y a qué pin, en el mismo orden que `PROY` |
| `planArm()` | Ubica piezas y cables en la protoboard y arma los pasos |
| `MINI` y `makeBench()` | Piezas y cables del banco de armado |

## Cómo agregar un proyecto

1. Sumá una entrada en `PROY`: nombre, nivel (1 a 3), índices de las piezas en `DATA` (desde 0), descripción y explicaciones separadas por `|`.
2. Sumá su conexión en `ARM`, en la misma posición. Por ejemplo, `dht:7 lcdi:A4,A5` conecta el DHT11 al pin 7 y la pantalla por I2C.
3. Abrí el proyecto en la página y recorré el armado completo.
