_**CODESYS en AgroSurcos S.A.**_

El sistema actual, que se gestiona manualmente por operarios, será reemplazado por una solución automática que utilizará sensores, actuadores y temporizadores para regular el paso del agua en función de las necesidades específicas de cada parcela de cultivo. En CODESYS se facilita el diseño de esta automatización mediante lógica ladder, permitiendo controlar los niveles de agua en diferentes etapas del proceso de riego, por medio de una aproximación por **TIEMPO**. Este puede definir secuencias de operación y establecer tiempos de riego basados en condiciones que fueron establecidas en el enunciado, lo que reduce la intervención manual y optimiza el uso del agua. Además, la interfaz de CODESYS permite visualizar en tiempo real el estado de las compuertas, así como gestionar cualquier eventualidad, error o parada de emergencia del sistema.

El desarrollo de CODESYS se rige por el diagrama de lógica desarrollado que se muestra a continuación.

![imagen](https://github.com/user-attachments/assets/1e39f333-ed32-4c97-9b98-1184d08a7465)

_Para la explicación se dividirá en las distintas bobinas tipo set de salida y líneas que hay en la lógica._

Primera sección: Inicio del sistema (.GVL.Llena) [Linea 1]

**Condiciones de activación:** El proceso se iniciará cuando el interruptor .GVL.Rio y .GVL.Start están cerrados, lo que indica que hay suficiente nivel de recurso (como agua) disponible y que el operador da la orden de inicio de proceso. De esta forma la pausa está desactivada (.GVL.Comp cerrado), y el sistema no se encuentra en modo de drenado (.GVL.Stop cerrado).

Segunda sección: Control de "(.GVL.Low)" [Linea 2]

**Condiciones de activación:** Diferente a la primera sección, este nivel depende de que el interruptor .GVL.Rio y .GVL.Llena (que es el previo) estén activos, por lo que depende se que todas la variables estén en correcta función y el río no baje de los 80cm. Sumado a ello tanto .GVL.Stop como .GVL.Comp que son el drenado y la pausa respectivamente deben estar cerrados (botones sin oprimir) para que el sistema prosiga con normalidad, en caso de que el drenado se oprima se reinicia el proceso y el de la pausa lo mantiene en ese estado (por eso se ven estas condiciones en ambos lados del temporizador TON).
Temporizador: Se utiliza otro temporizador TON denominado .GVL.TimeUno, que regula el tiempo antes de avanzar a la siguiente etapa.
Condiciones finales: Cuando el temporizador concluye, la salida correspondiente a .GVL.Low se activa, lo que significa que el sistema ha pasado al nivel bajo de agua (5cm).

Tercera sección: Control de "(.GVL.Med)" [Linea 3]

**Condiciones de activación:** Es igual a la etapa previa, pero depende de que la bobina de set .GVL.Low ya esté activa para continuar. Tanto .GVL.Stop como .GVL.Comp que son el drenado y la pausa respectivamente deben estar cerrados (botones sin oprimir) para que el sistema prosiga con normalidad, en caso de que el drenado se oprima se reinicia el proceso y el de la pausa lo mantiene en ese estado (por eso se ven estas condiciones en ambos lados del temporizador TON).
Temporizador: El temporizador TON llamado .GVL.TimeDos controla el paso final.
Condiciones finales: Cuando el temporizador llega a su tiempo definido, la señal .GVL.Med se activa, lo que indica que el proceso ha completado la etapa media.


Cuarta sección: Control de "(.GVL.Todo)" [Linea 4]

**Condiciones de activación:** Es igual a la etapa previa, pero depende de que la bobina de set .GVL.Med ya esté activa para continuar. Tanto .GVL.Stop como .GVL.Comp que son el drenado y la pausa respectivamente deben estar cerrados (botones sin oprimir) para que el sistema prosiga con normalidad, en caso de que el drenado se oprima se reinicia el proceso y el de la pausa lo mantiene en ese estado (por eso se ven estas condiciones en ambos lados del temporizador TON).
Temporizador: El temporizador TON llamado .GVL.TimeTres controla el paso final.
Condiciones finales: Cuando el temporizador llega a su tiempo definido, la señal .GVL.Todo se activa, lo que indica que el proceso ha completado la etapa de llenado total.

Quinta sección: Reinicio de "(.GVL.Llena)" [Linea 4]

**Condiciones de activación:** Al igual que .GVL.Todo, pero en este caso este tiene la función de reiniciar las compuertas para que se cierren en el momento que se alcancen los 15cm.
Temporizador: El temporizador TON llamado .GVL.TimeTres controla el paso final.
Condiciones finales: Cuando el temporizador llega a su tiempo definido, la señal .GVL.Llena se reinicia cerrando las compuertas para no gasta agua.

Sexta sección: Circuito de Parada [Linea 5]

El penúltimo circuito asegura que el proceso pueda ser reiniciado en cualquier momento mediante el interruptor .GVL.Stop que hace la acción de drenado, sin importar en qué fase del proceso esté. Cuando este se activa, el sistema apaga todas las señales de salida asociadas a los niveles bajo, medio y alto.

Séptima sección: Circuito para HMI [Linea 6]

Este solo cumple la función de mostrar la señal opuesta al estado del río.

Octava sección: Errores y excepciones

El sistema maneja todo tipo de error para que no se afecte la lógica del mundo real, ej; si baja el rio en cualquier momento se interrumpe de forma automática para que no se siga llenando hasta que el rio vuelva a su estado ideal.
También se evita que se inicie el sistema si ya están llenos los surcos, lo qu evita cualquier tipo de overflow.

Sección adicional: Variable de pausa .GVL.Comp

La variable .GVL.Comp, presente en todas la linea de 1 a 4 (proceso principal) es una variable de pausa para pausar el circuito en cualquier momento sin reiniciar su estado o perder información.

**Uso de temporizadores TON:**

![imagen](https://github.com/user-attachments/assets/765d3d51-570d-4af3-9c8c-d276928cc219)

El uso de los temporizadores es haciendo que cuenten hasta 5 segundos (T#5S) para actualizar el estado, ya que hay 3 de ellos, se suma a 15 segundos totales, esto significa que los surcos se llenan a 1cm por segundo.

![imagen](https://github.com/user-attachments/assets/510ebe6c-6693-4735-b806-dff1fd06a830)

**En resumidas cuentas, esta es la lógica que explica el funcionamiento y la posterior aplicación al HMI.**
