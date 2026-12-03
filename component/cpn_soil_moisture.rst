.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _cpn_soil_moisture:

Capacitive Soil Moisture Sensor
==================================

.. image:: img/soil_moisture_capacitive.png
    :width: 380
    :align: center
    :alt: Capacitive Soil Moisture Sensor v1.2 with its three-wire cable

The board prints its own name: **Capacitive Soil Moisture Sensor v1.2**. It is a long blade with the
sensing area printed on it, a small circuit at the top end, and a three-wire cable.

**How it works**

Two copper areas inside the blade form a capacitor, and the soil between them is the dielectric. Water
raises the dielectric constant of soil, so wet soil gives a **larger capacitance**. A 555 timer turns
that capacitance into a frequency, the circuit turns the frequency into a voltage, and the middle wire
carries that voltage to the board's ADC.

The consequence to remember when you write a sketch: **wet soil is the larger reading.** A dry blade in
air gives the smaller number, a blade in a glass of water the larger one. Calibrate those two points
with your own module and map everything in between onto 0–100 %.

Because there are no exposed electrodes, nothing on the blade corrodes while it is powered, and the
module can stay connected for months.

**Pins**

.. list-table::
    :widths: 22 30 48
    :header-rows: 1

    *   - Wire
        - Name
        - Connect to
    *   - red
        - VCC
        - ``3V3`` or ``5V``; the output scales with the supply, so calibrate at the voltage you use
    *   - black
        - GND
        - ``GND``
    *   - yellow
        - AOUT
        - an analog pin, ``A0`` to ``A3`` on a board with Wi-Fi, any analog pin otherwise

**Reading it**

- **Air**: the blade dry and in the open gives the low end of the range. On a 3.3 V supply that is
  roughly 2000 to 2400 counts out of 4095 — measure your own.
- **Water**: a glass of water gives the high end, roughly 3000 to 3300 counts at 3.3 V.
- **Soil** sits between the two, which is why the calibration points are taken in air and in water
  rather than in a pot.
- Give the module a few seconds after moving it: the film of water on the blade dries slowly, and the
  reading follows.
- Keep your fingers off the blade and the cable while reading. A hand adds capacitance of its own and
  moves the number.

**Care**

Only the blade may go into the soil. Everything above the line at the top of the board is the circuit —
the timer, the regulator and the connector — and water there destroys the module with no way back.
Insert it to the marked line, water the soil around it rather than the board, and wipe the blade dry
before you store it.
