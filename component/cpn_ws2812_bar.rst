.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _cpn_ws2812_bar:

WS2812 LED Bar
================

.. The photograph for this page is not in the image set yet; the pin table carries the page until it is.

Eight **individually addressable** RGB LEDs on one small board, with three wires: power, data and ground.
Every LED carries its own driver chip, so a single data wire decides the colour and brightness of each
one separately — a bar of eight colours from one pin.

**Pins**

.. list-table::
    :widths: 18 22 60
    :header-rows: 1

    *   - Pin
        - Name
        - Meaning
    *   - ``VCC``
        - power
        - the LEDs' supply; 5 V is nominal, and 3.3 V works with slightly dimmer output and a data level the LEDs are happy with
    *   - ``DIN``
        - data in
        - the one signal wire, from a GPIO pin of the board
    *   - ``GND``
        - ground
        - must share ground with the board, or the data line has no reference
    *   - ``DOUT``
        - data out
        - only on some boards: the signal to the next bar, which is how several can be chained

**How the data reaches eight LEDs through one wire**

The first LED takes the **first 24 bits** of the stream, sets its three colours to those bits, and then
repeats everything that arrives after them on its output. The second LED does the same with the next 24
bits, and so on. That chaining is why one pin is enough, and it is also why a data break in the middle
leaves the LEDs behind it dark or stuck on their last colour.

**Colour order is GRB, not RGB.** Each 24-bit group is green first, then red, then blue. Send red,
green, blue and a red bar glows green — the most common surprise with this part.

**Timing is part of the protocol.** The high and low times of every bit are measured in **hundreds of
nanoseconds**, which no loop of ``digitalWrite()`` can hold reliably. Use a library that knows the
protocol: with the Arduino IDE that is **Adafruit NeoPixel**, which also takes care of the colour order
and the brightness scaling.

**Using it**

- One data pin drives the whole bar. Pick any GPIO; keep the wire short, because a long unshielded data
  wire picks up noise and the bar starts flickering.
- **Current adds up.** Every LED draws up to about 60 mA at full white, so eight of them are close to half
  an amp. Run the bar at a modest brightness while it is powered from the board's 3.3 V regulator, and
  expect a reset if you do not.
- Nothing in the bar needs calibrating or addressing: the first LED is simply the one nearest ``DIN``.
