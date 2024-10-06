**HMI para comprensión del cliente en CodeSYS.**

Para que el gerente pueda comprender el funcionamiento y revise el flujo del sistema se ha diseñado una interfaz gráfica interactiva utilizando el diagrama lógico ya explicado en la sección de CodeSYS (Lógica) de la WIKI.

_A continuación se muestra la imagen del sistema en estado neutro._

![imagen](https://github.com/user-attachments/assets/b078b0aa-a5bf-49ee-85a9-0857ceb7e9eb)

Para la explicación se mostrarán las distintas partes del sistema y como han sido asociadas a variables para sus animaciones.

**1. Animación de compuertas y LEDs:**
Para las compuertas se ha realizado una animación de apertura y cierre dependiente de las variables .GVL.Llena y .GVL.Rio, que aseguran que no estén abiertas por error en caso de que el río no cumpla con las condiciones y que no se mantengan abiertas tras estar lleno el surco.

**Animación de apertura:**

![imagen](https://github.com/user-attachments/assets/fe3266f7-2084-43a6-b7d4-a0cd620b3503)

**Variables:**

![imagen](https://github.com/user-attachments/assets/4ab9ce6b-9e11-452d-b003-bc39d10d1442)

**2. Animación de río:**
Para la condición de la altura del río (80cm) se ha creado una animación, medidor y LED de activación que se activan con la variable de .GVL.Rio, la animación muestra el estado del rio y da una representación clara de cuando supera el umbral mínimo.

**Animación de río seco:**

![imagen](https://github.com/user-attachments/assets/17f199f9-0fa2-4d2b-b02c-77f0cabba98a)

**Animación de río lleno:**

![imagen](https://github.com/user-attachments/assets/5e68d5d1-5f45-48d9-a373-f88be6846bcc)

**Variables:**

![imagen](https://github.com/user-attachments/assets/3a85ff1a-f83c-4b19-b952-419c67877bb4)

**3. Animaciones de llenado de surcos:**
Para mostrar al gerente el llenado de los surcos de diseñaron un total de 4 estados (vacio, 5cm, 10cm y 15cm) que muestran el llenado de forma comprensible a través del tiempo (1cm por segundo). Estas animaciones están acompañadas de LEDs con una respectiva leyenda que señala el nivel actual de agua. Las animaciones están asociadas cada una a los estados de salida de los temporizadores de la lógica (.GVL.Low, .GVL.Med y .GVL.Todo) y se encargan de mostrar y esconder los elementos gráficos de acuerdo al estado activo por medio de la función de color neutro y color de activación.

**Surco en 5cm:**

![imagen](https://github.com/user-attachments/assets/b77f95ae-c6b6-4b00-990d-6b3cf519edec)

**Surco en 10cm:**

![imagen](https://github.com/user-attachments/assets/1cca7bde-401d-4081-a93a-4d5be9bb86b6)

**Surco en 15cm:**

![imagen](https://github.com/user-attachments/assets/76ee05bb-3998-41e6-b806-855a6c62765c)

**Ejemplo de uso de variables para cambio de color:**

![imagen](https://github.com/user-attachments/assets/a4d68bdb-45fc-4f9e-90fa-707767a43e8f)

**4. Animación de drain (Reinicio):**
Para reiniciar el sistema se ha implementado el sistema de drenado que vuelve a iniciar el nivel de los surcos para permitir volver a iniciar, este sistema tiene una animación de drenado de agua y un LED que se activan al oprimir el botón de .GVL.Stop.

**Drenado apagado:**

![imagen](https://github.com/user-attachments/assets/90088cef-3736-4b1c-bbc1-68dbe3c2e1e4)

**Drenado encendido:**

![imagen](https://github.com/user-attachments/assets/b07394a3-b887-4af7-aea2-1db7add170b2)

**6. LEDs de errores:**
También se han definido dos LEDs rojos que notifican de comportamientos no deseados (que igualmente son controlados), estos corresponden a intentar llenar cuando río no tiene nivel suficiente (lo que cierra las compuertas en pleno proceso y notifica) y a intentar llenar los surcos sobre los 15cm máximos (cosa que no permite abrir las compuertas.

**Sin errores:**

![imagen](https://github.com/user-attachments/assets/b4c05ee2-3d48-4286-9bb0-6cd58e799e43)

**Error de río vacío:**

![imagen](https://github.com/user-attachments/assets/e9755cb9-fa4e-4993-b92d-1fc9f09c8e00)

**Error de sobrellenado:**

![imagen](https://github.com/user-attachments/assets/e86c7a70-25c3-4d82-bda7-7d3b7ccd01d9)

**7. Botón de pausa/stop:**
Para pausar el proceso se ha creado un botón de stop que modifica .GVL.Comp, esta se encuentra representada por una animación con el ícono de pausa y play.

**Corriendo:**

![imagen](https://github.com/user-attachments/assets/7ff3bc74-70bd-44b8-9aee-972a40bb03bc)

**En pausa:**

![imagen](https://github.com/user-attachments/assets/84f44525-38e0-4378-8ba1-b8d252f06378)

**8. Panel de control:**
Por último se tiene el panel de control del HMI que tiene el botón de un solo click de inicio .GVL.Start, el switch de pausa .GVL.Comp y el botón de drenado .GVL.Stop.

**Panel:**

![imagen](https://github.com/user-attachments/assets/83f8c09d-c1f7-4a7e-8ec7-edd8ba041c75)