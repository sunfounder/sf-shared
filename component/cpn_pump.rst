.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _cpn_pump:

Water Pump
============

.. image:: img/pump.png
    :width: 400
    :align: center
    :alt: The kit's small DC pump with two wires and its tube nozzle

The kit's pump is a **small DC pump**: a housing with an impeller inside, two wires already soldered on,
and a nozzle that takes the 6 mm tube. It is meant to sit at the bottom of a reservoir and push water up
through the tube.

**How it works**

A DC motor turns an impeller. The spinning blades throw water outwards, and the only way out of the
housing is the nozzle — a centrifugal pump. Two things follow from that design:

- it must be **in water** before it runs. The water is what the impeller pushes, and it is also what
  keeps the motor cool. Running dry spins the impeller against nothing, draws more current than a wet
  pump, and shortens its life;
- it pumps in **one direction**. Reverse the wires and it pushes water backwards down the tube, back
  into the reservoir.

**Pins**

Two wires, and no polarity marking to trust: either wire goes to one of the driver's outputs, the other
wire to the other output. The direction is decided by the driver, not by the wire order; the driver page has the
truth table.

**Running it**

- Put the pump in water **before** you power the board, then start the sketch.
- The tube goes on the **outlet**; the pump body stays at the bottom of the reservoir.
- Never drive it from a GPIO pin. It draws a few hundred milliamps while running and more at start-up,
  which is why it hangs on a driver and on the 5 V rail.
- Air in the tube means the first second of pumping only moves air. That is normal, and it is also why a
  pump that has just been refilled needs a moment before water arrives.
- Keep water away from the rest of the circuit: the pump is the only part of this kit that is meant to
  get wet.
