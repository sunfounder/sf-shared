.. note::

    ¡Hola, bienvenido a la comunidad de entusiastas de SunFounder Raspberry Pi, Arduino y ESP32 en Facebook! Sumérgete más profundamente en Raspberry Pi, Arduino y ESP32 con otros entusiastas.

    **¿Por qué unirse?**

    - **Soporte experto**: Resuelve problemas postventa y desafíos técnicos con la ayuda de nuestra comunidad y equipo.
    - **Aprende y comparte**: Intercambia consejos y tutoriales para mejorar tus habilidades.
    - **Vistas previas exclusivas**: Obtén acceso anticipado a anuncios de nuevos productos y avances.
    - **Descuentos especiales**: Disfruta de descuentos exclusivos en nuestros productos más recientes.
    - **Promociones festivas y sorteos**: Participa en sorteos y promociones de temporada.

    👉 ¿Listo para explorar y crear con nosotros? Haz clic en [|link_sf_facebook|] y únete hoy mismo.

.. _cpn_soil_moisture:

Sensor capacitivo de humedad del suelo
=======================================

.. image:: img/soil_moisture_capacitive.png
    :width: 380
    :align: center
    :alt: Sensor capacitivo de humedad del suelo v1.2 con su cable de tres hilos

La placa lleva su propio nombre impreso: **Capacitive Soil Moisture Sensor v1.2**. Es una hoja larga con la zona sensora, un pequeño circuito en el extremo superior y un cable de tres hilos.

**Cómo funciona**

Dos zonas de cobre dentro de la hoja forman un condensador, y la tierra entre ellas es el dieléctrico. El agua aumenta la constante dieléctrica del suelo, así que la tierra húmeda da una **capacidad mayor**. Un temporizador 555 convierte esa capacidad en una frecuencia, el circuito convierte la frecuencia en una tensión y el hilo central lleva esa tensión al ADC de la placa.

La frase que hay que recordar al escribir el sketch: **la tierra húmeda da la lectura mayor.** Una hoja seca al aire da el número pequeño; una hoja en un vaso de agua, el grande. Calibra esos dos puntos con tu propio módulo y lleva el intervalo entre ambos a 0–100 %.

Como no hay electrodos al descubierto, nada se corroe en la hoja mientras está alimentada, y el módulo puede quedarse conectado meses.

**Conexiones**

.. list-table::
    :widths: 22 30 48
    :header-rows: 1

    *   - Hilo
        - Nombre
        - Conectar a
    *   - rojo
        - VCC
        - ``3V3`` o ``5V``; la salida sigue a la alimentación, así que calibra con la tensión que uses
    *   - negro
        - GND
        - ``GND``
    *   - amarillo
        - AOUT
        - una entrada analógica, ``A0`` a ``A3`` en una placa con Wi-Fi

**Lectura**

- **Aire**: la hoja seca y al descubierto da el extremo bajo. Con 3,3 V son unos 2000 a 2400 de 4095; mide tu propio módulo.
- **Agua**: un vaso de agua da el extremo alto, unos 3000 a 3300 con 3,3 V.
- **La tierra** queda en medio, y por eso los puntos de calibración se toman al aire y en agua, no en una maceta.
- Deja pasar unos segundos después de mover el módulo: la película de agua sobre la hoja se seca despacio y la lectura la sigue.
- No toques la hoja ni el cable mientras lees. La mano aporta capacidad propia y mueve el número.

**Cuidado**

Solo la hoja puede entrar en la tierra. Todo lo que está por encima de la línea del extremo superior es el circuito —el temporizador, el regulador y el conector— y el agua ahí destruye el módulo sin vuelta atrás. Insértalo hasta la línea marcada, riega la tierra alrededor de la hoja y no la placa, y seca la hoja antes de guardarlo.
