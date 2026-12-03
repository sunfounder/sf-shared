.. note::

    Ciao, benvenuto nella community di SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts su Facebook! Approfondisci Raspberry Pi, Arduino ed ESP32 insieme ad altri appassionati.

    **Perché unirsi?**

    - **Supporto esperto**: Risolvi problemi post-vendita e sfide tecniche con l'aiuto della nostra community e del nostro team.
    - **Impara e Condividi**: Scambia consigli e tutorial per migliorare le tue competenze.
    - **Anteprime esclusive**: Accedi in anteprima a nuovi annunci di prodotti e anticipazioni.
    - **Sconti speciali**: Godi di sconti esclusivi sui nostri prodotti più recenti.
    - **Promozioni festive e omaggi**: Partecipa a omaggi e promozioni durante le festività.

    👉 Pronto a esplorare e creare con noi? Clicca su [|link_sf_facebook|] e unisciti oggi stesso!

.. _cpn_soil_moisture:

Sensore capacitivo di umidità del suolo
========================================

.. image:: img/soil_moisture_capacitive.png
    :width: 380
    :align: center
    :alt: Sensore capacitivo di umidità del suolo v1.2 con il suo cavo a tre fili

La scheda porta stampato il proprio nome: **Capacitive Soil Moisture Sensor v1.2**. È una lama lunga con l'area sensibile, un piccolo circuito all'estremità superiore e un cavo a tre fili.

**Come funziona**

Due aree di rame dentro la lama formano un condensatore, e il terreno tra loro è il dielettrico. L'acqua aumenta la costante dielettrica del terreno, quindi un terreno bagnato dà una **capacità maggiore**. Un timer 555 trasforma la capacità in frequenza, il circuito trasforma la frequenza in tensione e il filo centrale porta quella tensione all'ADC della scheda.

La frase da ricordare quando si scrive lo sketch: **il terreno bagnato dà la lettura più grande.** Una lama asciutta all'aria dà il numero piccolo, una lama in un bicchiere d'acqua quello grande. Calibra questi due punti con il tuo modulo e porta l'intervallo tra i due a 0–100 %.

Poiché non ci sono elettrodi scoperti, sulla lama non si corrode nulla finché è alimentata, e il modulo può restare collegato per mesi.

**Collegamenti**

.. list-table::
    :widths: 22 30 48
    :header-rows: 1

    *   - Filo
        - Nome
        - Collegare a
    *   - rosso
        - VCC
        - ``3V3`` o ``5V``; l'uscita segue l'alimentazione, quindi calibra alla tensione che usi
    *   - nero
        - GND
        - ``GND``
    *   - giallo
        - AOUT
        - un ingresso analogico, ``A0``-``A3`` su una scheda con Wi-Fi

**Lettura**

- **Aria**: la lama asciutta e scoperta dà l'estremo basso, con 3,3 V circa 2000-2400 su 4095; misura il tuo modulo.
- **Acqua**: un bicchiere d'acqua dà l'estremo alto, circa 3000-3300 con 3,3 V.
- **Il terreno** sta in mezzo, ed è per questo che i punti di calibrazione si prendono all'aria e in acqua, non in un vaso.
- Lascia passare qualche secondo dopo aver spostato il modulo: la pellicola d'acqua sulla lama si asciuga lentamente e la lettura la segue.
- Non toccare la lama né il cavo mentre leggi. La mano aggiunge capacità propria e sposta il valore.

**Cura**

Solo la lama può entrare nel terreno. Tutto ciò che sta sopra la linea, in cima alla scheda, è il circuito — timer, regolatore e connettore — e l'acqua lì distrugge il modulo senza ritorno. Inseriscilo fino alla linea segnata, annaffia il terreno attorno alla lama e non la scheda, e asciuga la lama prima di riporlo.
