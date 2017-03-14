# FES - Fish Emergency System
***
## Especificaciones

El diagrama de flujo que describe el comportamiento general del sistema es:
![](http://3.1m.yt/bHglFlg.png)
Como se puede ver en el diagrama general del funcionamiento de todo el sistema, el sistema siempre se está preguntando si el sistema tiene flujo eléctrico por parte de la red eléctrica, en caso de que no haya energía se activa el módulo de emergencia.

Por otra parte también tenemos que los módulos que se activan de acuerdo a cada modo de operación se muestran en la siguiente tabla
![](http://3.1m.yt/Sko4qQ.png)

En la que la X indica que ese módulo/funcionalidad se activa en ese caso. Como se puede observar la funcionalidad del control de la temperatura debe estar activa en cualquiera de los módulos pues una parte vital del ambiente de los peces.
También se puede detallar que en cuando está en modo “Emergencia” se activa “Temperatura” que se refiere al control de la temperatura, además se activa “Comunicación” que se refiere a que en este modo se envían mensajes de texto (SMS) al celular del dueño de la pecera. Y además se tiene la funcionalidad “Filtro químico” esto significa que se activa un filtro de reserva, más pequeño que el que funciona cuando está en modo normal y cuando quede poca batería de reserva se activa un filtro químico, como ultima opcion.

### Arquitectura del sistema
### Diagrama del sistema
### Diagrama de bloques
### LM32 y periféricos
### Componentes utilizados
Para el desarrollo del módulo de emergencia, se requiere el uso de módulos encargados de algunas funciones específicas. Entre ellos se tienen: 

1. Módulo GSM: SIM800L con antena metálica

* **Voltaje de Operación: 3.4V ~ 4.4V**
* **Consumo de corriente (sleep): 0.7 mA**
* **Interfaz: Serial UART**
* **Quad-band 850/900/1800/1900MHz – se conectan a cualquier red mundial GSM con cualquier SIM 2G**
* Hacer y recibir llamadas de voz usando un auricular o un altavoz de 8Ω externo + micrófono electret.
* **Enviar y recibir mensajes SMS**
* Enviar y recibir datos GPRS (TCP/IP, http, etc)
* Receptor FM
* Controlado por Comandos AT (3GPP TS 27.007, 27.005 y SIMCOM enhanced AT Commands)
* Interfaz de comandos AT con detección “automática” de velocidad de transmisión
* Soporta A-GPS
* Datos GPRS:Nivel Lógico de 3V a 5V 
* Velocidad máxima de transmisión 85.6 Kbps
* Protocolo TCP/IP en chip
* Codificacion: CS-1, CS-2, CS-3 y CS-4
* Soporta USSD
* Soporta Reloj en tiempo real (RTC)
* Velocidades de transmisión serial desde 1200bps hasta 115200bps


### * Referencias




