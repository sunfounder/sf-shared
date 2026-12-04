.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _cpn_ta6586:

TA6586 Motor Driver
=====================

.. image:: img/ta6586.png
    :width: 300
    :align: center
    :alt: The TA6586, a black eight-pin DIP integrated circuit

The TA6586 is an **H-bridge in an eight-pin DIP package** - a bare chip, not a board. It sits between
the GPIO pins and a DC motor or a pump: the pins carry a few milliamps, the chip carries the motor
current, and it can send that current in **either direction**, which a single pin cannot.

Like any DIP chip it straddles the centre channel of the breadboard, with pins 1 to 4 on one side and
pins 5 to 8 on the other.

**Pinout**

.. image:: img/ta6586_pinout.png
    :width: 340
    :align: center
    :alt: TA6586 pinout: pin 1 BI, pin 2 FI, pin 3 GND, pin 4 VCC on one side; pins 5 and 6 FO, pins 7 and 8 BO on the other

.. list-table::
    :widths: 10 14 76
    :header-rows: 1

    *   - Pin
        - Name
        - What it is
    *   - 1
        - ``BI``
        - backward input - ``HIGH`` turns the bridge on in one direction
    *   - 2
        - ``FI``
        - forward input - ``HIGH`` turns it on in the other direction
    *   - 3
        - ``GND``
        - ground; must share ground with the board
    *   - 4
        - ``VCC``
        - the supply for both the logic and the motor, ``5V`` in this kit
    *   - 5, 6
        - ``FO``
        - **both** are the forward output - one node inside the chip
    *   - 7, 8
        - ``BO``
        - **both** are the backward output, likewise one node

The motor hangs **between** ``FO`` and ``BO``; there is no "motor ground", and that is what makes
reversal possible. Since 5 and 6 are the same output, and so are 7 and 8, wire the two together for the
lowest resistance - or use one of each pair and leave the other unconnected.

**Truth table**

.. list-table::
    :widths: 16 16 68
    :header-rows: 1

    *   - ``FI``
        - ``BI``
        - What the motor does
    *   - ``HIGH``
        - ``LOW``
        - turns forward
    *   - ``LOW``
        - ``HIGH``
        - turns backward
    *   - ``LOW``
        - ``LOW``
        - **coasts** - nothing is driven, the motor freewheels. This is the safe state
    *   - ``HIGH``
        - ``HIGH``
        - brakes - both outputs short the motor, which is a hard stop and heats the chip

**Using it in a sketch**

- Put the chip in the **safe state before the pins become outputs**: write ``FI`` and ``BI`` ``LOW``,
  then call ``pinMode(..., OUTPUT)``. The output latch is not guaranteed to be low after a reset, and a
  motor that starts by itself at power-up pulls its full inrush current.
- **Speed** comes from PWM on the active input (``analogWrite()``) while the other stays ``LOW``. That is
  the same tool as a dimmed LED, with a motor instead of a lamp.
- **Do not leave both inputs high**: braking is meant for stopping quickly, not for standing still.
  Coasting draws no current at all.
- A pump or a fan takes its current from pin 4, **not** from the board's 3.3 V regulator - which is why
  the kit supplies pin 4 from ``5V``.

The course uses this chip in the watering lesson and in the fan lesson; the truth table above is all
either sketch needs.
