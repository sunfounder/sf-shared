.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _cpn_phototransistor:

Phototransistor
===============

.. image:: img/phototransistor.png
    :width: 110
    :align: center

A phototransistor is a transistor whose base current comes from light instead of from a wire. The
light that falls on the junction frees charge carriers there, and the transistor multiplies them by
its gain, so a small amount of light produces a current many times larger than the same amount of
light would produce in a plain photoresistor.

* `Phototransistor - Wikipedia <https://en.wikipedia.org/wiki/Phototransistor>`_

**Two legs, and a polarity.** Unlike a resistor, it has to go in the right way round. The **short**
leg is the **collector** and belongs on the supply side; the **long** leg is the **emitter**. In this
kit the collector goes to ``3V3``, the emitter feeds the analog input and a resistor to ``GND``, and
the resistor turns the emitter current into a voltage the board can read. Inserted backwards the
junction blocks, and the reading stays at zero however bright the room is.

**How it is used here.** The light-sensing projects put it between ``3V3`` and a **5.1 kohm**
resistor to ``GND``, with the point between them on ``A0``. More light means more current through
the transistor, so the voltage at ``A0`` rises and the value a sketch reads rises with it. The
projects explain the wiring, the resistor and the readings; this page is only here so the part has
a name in the kit.

**It is not the same part as the photoresistor.** The kit has both:

* the **photoresistor** is a resistor: its resistance falls as light rises, it has no polarity, and
  it needs an external resistor to make a voltage;
* the **phototransistor** has gain and a polarity, and the same light gives a much larger change,
  which is why the project that needs sensitivity uses it.

The gain is also why the resistor matters: with **5.1 kohm** the output sits in a range the board
can read across ordinary room light. A much larger resistor pushes the reading towards the top of
the range in daylight, a much smaller one flattens it.
