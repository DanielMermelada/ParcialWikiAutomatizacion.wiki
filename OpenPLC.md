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


