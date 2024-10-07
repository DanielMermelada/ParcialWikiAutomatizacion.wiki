# Diseño
Para el diseño del OpenPLC, hicimos uso de una integración modular, definimos las entradas y salidas tomando de referencia lo visto en el CODESYS. Tenemos dos botones (Start y stop) y dos sensores (el del rio y el del zurco), además, de dos salidas, abiertas o cerradas las compuertas del agua. Comenzamos con la creación de la lógica de los botones y los sensores, estos deberían seguir los siguientes resultados de esta tabla de verdad:

Start | Stop | Rio | Zurco | Abierto | Cerrado
-- | -- | -- | -- | -- | --
0 | 0 | 0 | 0 | 0 | 1
0 | 0 | 0 | 1 | 0 | 1
0 | 0 | 1 | 0 | 0 | 1
0 | 0 | 1 | 1 | 0 | 1
0 | 1 | 0 | 0 | 0 | 1
0 | 1 | 0 | 1 | 0 | 1
0 | 1 | 1 | 0 | 0 | 1
0 | 1 | 1 | 1 | 0 | 1
1 | 0 | 0 | 0 | 0 | 1
1 | 0 | 0 | 1 | 0 | 1
1 | 0 | 1 | 0 | 1 | 0
1 | 0 | 1 | 1 | 0 | 1
1 | 1 | 0 | 0 | 0 | 1
1 | 1 | 0 | 1 | 0 | 1
1 | 1 | 1 | 0 | 0 | 1
1 | 1 | 1 | 1 | 0 | 1

Como vemos, solo hay una posible forma en que se abrán las compuertas, que el río y el boton de start esten encendidos. Con eso, comenzamos la creación del código. El primer reto es poder mover el servomotor, al buscar en el datasheet del servomotor, vimos que la señal que recibía era un PWM, buscando en el OpenPLC Editor, hay un bloque llamado PWM Controller, que recibe tres (3) inputs: Channel, se refiere a la salida análogica del arduino uno, toma valores SINT con el valor de la salida, siendo el 0 el %QW0 y el 2 %QW2; Frequency, la frecuencia del servomotor, que en este caso es de 50Hz; y Duty Cycle que es lo que logra que el servomotor gire, toma valores de 15-64, números mayores o menores hará que el motor no responda. Como salida da un booleano, siendo TRUE si funciono correctamente el bloque, y FALSE si es caso contrario. Con esta lógica, podemos mover el servomotor al cambiar los valores manualmente. Sin embargo, para objetivos del proyecto, necesitabamos que fuera automatico con las condiciones de la tabla de la verdad. Por eso, hicimos la lógica de condicionales, si el Start y el Rio es positivo, y el Zurco y el Rio es negativo, entrara a un MOVE (Si una señal entra por ahí, le dara el valor de la izquierda o IN, en la variable de la derecha o OUT