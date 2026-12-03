.. note::

    Hallo und willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasten-Gemeinschaft auf Facebook! Tauchen Sie tiefer ein in die Welt von Raspberry Pi, Arduino und ESP32 mit anderen Enthusiasten.

    **Warum beitreten?**

    - **Expertenunterstützung**: Lösen Sie Nachverkaufsprobleme und technische Herausforderungen mit Hilfe unserer Gemeinschaft und unseres Teams.
    - **Lernen & Teilen**: Tauschen Sie Tipps und Anleitungen aus, um Ihre Fähigkeiten zu verbessern.
    - **Exklusive Vorschauen**: Erhalten Sie frühzeitigen Zugang zu neuen Produktankündigungen und exklusiven Einblicken.
    - **Spezialrabatte**: Genießen Sie exklusive Rabatte auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nehmen Sie an Gewinnspielen und Feiertagsaktionen teil.

    👉 Sind Sie bereit, mit uns zu erkunden und zu erschaffen? Klicken Sie auf [|link_sf_facebook|] und treten Sie heute bei!

.. _cpn_soil_moisture:

Kapazitiver Bodenfeuchtesensor
================================

.. image:: img/soil_moisture_capacitive.png
    :width: 380
    :align: center
    :alt: Kapazitiver Bodenfeuchtesensor v1.2 mit seinem dreiadrigen Kabel

Das Board trägt seinen Namen aufgedruckt: **Capacitive Soil Moisture Sensor v1.2**. Es ist eine lange Klinge mit der Sensorfläche, einer kleinen Schaltung am oberen Ende und einem dreiadrigen Kabel.

**So funktioniert es**

Zwei Kupferflächen in der Klinge bilden einen Kondensator, und der Boden dazwischen ist das Dielektrikum. Wasser erhöht die Dielektrizitätszahl des Bodens, feuchter Boden ergibt also eine **größere Kapazität**. Ein 555-Timer wandelt die Kapazität in eine Frequenz, die Schaltung wandelt die Frequenz in eine Spannung, und die mittlere Ader führt diese Spannung zum ADC des Boards.

Der Satz, den man beim Schreiben des Sketches braucht: **feuchter Boden ergibt den größeren Messwert.** Eine trockene Klinge in Luft liefert den kleineren Wert, eine Klinge in einem Glas Wasser den größeren. Kalibrieren Sie diese beiden Punkte mit Ihrem eigenen Modul und bilden Sie den Bereich dazwischen auf 0–100 % ab.

Da keine Elektroden freiliegen, korrodiert an der Klinge nichts, solange sie versorgt wird, und das Modul kann monatelang angeschlossen bleiben.

**Anschlüsse**

.. list-table::
    :widths: 22 30 48
    :header-rows: 1

    *   - Ader
        - Name
        - Anschluss
    *   - rot
        - VCC
        - ``3V3`` oder ``5V``; der Ausgang folgt der Versorgung, kalibrieren Sie bei der Spannung, die Sie verwenden
    *   - schwarz
        - GND
        - ``GND``
    *   - gelb
        - AOUT
        - ein Analogeingang, auf einem Board mit WLAN ``A0`` bis ``A3``

**Ablesen**

- **Luft**: die trockene Klinge im Freien liefert das untere Ende des Bereichs, bei 3,3 V etwa 2000 bis 2400 von 4095 — messen Sie Ihr eigenes Modul.
- **Wasser**: ein Glas Wasser liefert das obere Ende, bei 3,3 V etwa 3000 bis 3300.
- **Boden** liegt dazwischen; deshalb werden die Kalibrierpunkte in Luft und in Wasser genommen und nicht im Blumentopf.
- Geben Sie dem Modul nach dem Umsetzen einige Sekunden: der Wasserfilm auf der Klinge trocknet langsam, und der Messwert folgt ihm.
- Finger weg von Klinge und Kabel beim Ablesen. Eine Hand bringt eigene Kapazität ein und verschiebt den Wert.

**Pflege**

Nur die Klinge darf in den Boden. Alles oberhalb der Linie am oberen Ende des Boards ist die Schaltung — Timer, Regler und Stecker — und Wasser dort zerstört das Modul ohne Rückweg. Bis zur markierten Linie einstecken, den Boden um die Klinge gießen und nicht das Board, und die Klinge vor dem Verstauen trocken wischen.
