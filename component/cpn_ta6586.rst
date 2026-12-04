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

.. The photograph for this page is not in the image set yet; the truth table carries the page until it is.

The TA6586 is an **H-bridge** on a small carrier board. It sits between the board's GPIO pins and a DC
motor or a pump: the pins carry a few milliamps, the driver carries the motor current, and it can send
that current in **either direction** — which a single pin cannot.

**Pins**

.. list-table::
    :widths: 18 22 60
    :header-rows: 1

    *   - Pin
        - Name
        - Meaning
    *   - ``VCC``
        - logic supply
        - ``3V3`` or ``5V``; the inputs accept the board's 3.3 V, so no level shifter is needed
    *   - ``GND``
        - ground
        - must share ground with the board
    *   - ``FI``
        - forward input
        - ``HIGH`` turns the bridge on in one direction
    *   - ``BI``
        - backward input
        - ``HIGH`` turns it on in the other direction
    *   - ``F0``
        - one motor output
        - connect one motor or pump wire here
    *   - ``B0``
        - the other motor output
        - connect the other wire here

The motor hangs **between** ``F0`` and ``B0``. There is no "motor ground": the driver decides which of
the two outputs is positive, and that is what makes reversal possible.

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
        - **coasts** — nothing is driven, the motor freewheels. This is the safe state
    *   - ``HIGH``
        - ``HIGH``
        - brakes — both outputs short the motor, which is a hard stop and heats the driver

**Using it in a sketch**

- Put the driver in the **safe state before the pins become outputs**: write both inputs ``LOW``, then
  call ``pinMode(..., OUTPUT)``. The output latch is not guaranteed to be low after a reset, and a motor
  that starts by itself at power-up pulls its full inrush current.
- **Speed** comes from PWM on the active input (``analogWrite()``), while the other input stays ``LOW``.
  That is the same tool as a dimmed LED, with a motor instead of a lamp.
- **Do not leave both inputs high**: braking is meant for stopping quickly, not for standing still.
  Coasting draws no current at all.
- A pump or a fan belongs on the driver's **supply** pin, not on the board's 3.3 V regulator — the kit
  uses ``5V`` for that reason.

The course uses this driver in the watering lesson and in the fan lesson; the truth table above is all
either sketch needs.
