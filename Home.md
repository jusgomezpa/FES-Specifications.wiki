# FES - Fish Emergency System
***
## Especificaciones

El diagrama de flujo que describe el comportamiento general del sistema es:
![](http://3.1m.yt/bHglFlg.png)
Como se puede ver en el diagrama general del funcionamiento de todo el sistema, el sistema siempre se está preguntando si el sistema tiene flujo eléctrico por parte de la red eléctrica, en caso de que no haya energía se activa el módulo de emergencia.

Por otra parte también tenemos que los módulos que se activan de acuerdo a cada modo de operación se muestran en la siguiente tabla
![](http://3.1m.yt/Sko4qQ.png)

En la que la X indica que ese módulo/funcionalidad se activa en ese caso. Como se puede observar la funcionalidad del control de la temperatura debe estar activa en cualquiera de los módulos pues una parte vital del ambiente de los peces.
También se puede detallar que en cuando está en modo “Emergencia” se activa “Temperatura” que se refiere al control de la temperatura, además se activa “Comunicación” que se refiere a que en este modo se envían mensajes de texto (SMS) al celular del dueño de la pecera. Y además se tiene la funcionalidad “Filtro químico” esto significa que se activa un filtro de reserva, más pequeño que el que funciona cuando está en modo normal y cuando quede poca batería de reserva se activa un filtro químico, como ultima opcion para mantener un adecuado ambiente para los peces.

### Diagrama del flujo del sistema
#### Temperatura

Para la sección de temperatura se tiene el siguiente diagrama de flujo

![](http://3.1m.yt/nT534gf.png)

En el que se tiene que primero se sensa la temperatura luego esta se revisa si está dentro del rango de temperatura configurado por el usuario o rango por defecto, luego si la temperatura está muy caliente por fuera del rango se activa la refrigeración y si por el contrario se encuentra muy fría se activa el calentador. Después del proceso de regulación de la temperatura o cuando esta no es necesario regular se envía la temperatura al procesador.

#### Módulo de emergencia

El diagrama de flujo que describe al módulo de emergencia es el siguiente

![](http://3.1m.yt/Blz-v4N.png)

La explicación es que siempre se tiene al sistema preguntando si tiene flujo de energía por parte de la red, en caso de que si tenga, el sistema hace lo que está haciendo y se mantiene preguntándose en todo momento si hay energía. En caso de que se vaya la energía, se activa el módulo de emergencia, está actuando como una interrupción y este tiene las funciones de encender la batería de reserva, activar un filtro más pequeño que el que actúa en situación normal y enviar un mensaje de texto de celular al dueño una única vez. Además, en caso de que quede poca batería se activa un filtro químico.


### Arquitectura del sistema
### Diagrama de bloques
### LM32 y periféricos
### Componentes utilizados

Para el desarrollo del módulo de emergencia, se requiere el uso de accesorios encargados de algunas funciones específicas.

#### Actuadores

Los siguientes son los actuadores utilizados en nuestro módulo

1. Módulo GSM: SIM800L con antena metálica 

<img src="http://www.antury.net/24-thickbox_default/modulo-gsm-gprs-sim800l.jpg" width="320">

Este módulo es el encargado de enviar el mensaje de texto (SMS) al celular del usuario.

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

2. Filtro cascada: 

<img src="http://i.ebayimg.com/00/s/MTAwNVgxMDA1/z/xGEAAOSwQTVV-QgO/$_1.JPG" width="320">

* Modelo: Sunsun JP-032F
* _**Voltaje:120V~**_
* _**Frecuencia: 60Hz**_
* **Potencia: 5W**
* Salida: 0,6 m / 23.7inch
* Flujo máximo: 350l/h
* Tamaño (aprox.): Largo: 40mm, ancho: 41mm, alto: 120mm

3. Ventilador

Pendiente de especificaciones

4. Resistencia

Pendiente de especificaciones

#### Sensores

Los siguientes son los sensores utilizados en nuestro módulo:

1. Sensor de temperatura: DS18B20 

<img src="https://electronilab.co/wp-content/uploads/2015/04/ds18b20-waterproof.jpg" width="320">

* **Longitud de cable : 1m**
* Punta de puerba de acero inoxdable: 6*30mm
* **Voltaje de alimentación: 3.0V to 5.5V**
* **Rango de temperatura: -55°C a +125°C**
* Temperatura de almacenamiento: -55°C a +125°C
* **Precisión: -10°C a +85°C: ±0.5°C.**
* Cables de salida: Rojo (VCC), Blanco (DATA), Negro (GND)
* A prueba de agua
* **Protocolo de comunicación: Onewire**


### Referencias
Módulos GSM y sensor de temperatura: 



