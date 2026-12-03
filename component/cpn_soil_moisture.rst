.. note::

    Bonjour et bienvenue dans la Communauté Facebook des passionnés de Raspberry Pi, Arduino et ESP32 de SunFounder ! Plongez plus profondément dans l'univers des Raspberry Pi, Arduino et ESP32 avec d'autres passionnés.

    **Pourquoi rejoindre ?**

    - **Support d'experts** : Résolvez les problèmes après-vente et les défis techniques avec l'aide de notre communauté et de notre équipe.
    - **Apprendre et partager** : Échangez des astuces et des tutoriels pour améliorer vos compétences.
    - **Aperçus exclusifs** : Accédez en avant-première aux annonces de nouveaux produits et aux aperçus.
    - **Réductions spéciales** : Profitez de réductions exclusives sur nos produits les plus récents.
    - **Promotions festives et cadeaux** : Participez à des cadeaux et des promotions de vacances.

    👉 Prêt à explorer et à créer avec nous ? Cliquez [|link_sf_facebook|] et rejoignez-nous aujourd'hui !

.. _cpn_soil_moisture:

Capteur capacitif d'humidité du sol
====================================

.. image:: img/soil_moisture_capacitive.png
    :width: 380
    :align: center
    :alt: Capteur capacitif d'humidité du sol v1.2 et son câble à trois fils

La carte porte son propre nom imprimé : **Capacitive Soil Moisture Sensor v1.2**. C'est une longue lame avec la zone de mesure, un petit circuit à l'extrémité supérieure et un câble à trois fils.

**Fonctionnement**

Deux surfaces de cuivre à l'intérieur de la lame forment un condensateur, et la terre entre elles est le diélectrique. L'eau augmente la constante diélectrique du sol : une terre humide donne donc une **capacité plus grande**. Un temporisateur 555 transforme cette capacité en fréquence, le circuit transforme la fréquence en tension, et le fil central amène cette tension à l'ADC de la carte.

La phrase à retenir quand on écrit le sketch : **une terre humide donne la mesure la plus grande.** Une lame sèche à l'air donne le petit nombre, une lame dans un verre d'eau le grand. Calibrez ces deux points avec votre propre module et ramenez l'intervalle entre les deux à 0–100 %.

Comme aucune électrode n'est nue, rien ne se corrode sur la lame tant qu'elle est alimentée, et le module peut rester branché des mois.

**Connexions**

.. list-table::
    :widths: 22 30 48
    :header-rows: 1

    *   - Fil
        - Nom
        - À connecter à
    *   - rouge
        - VCC
        - ``3V3`` ou ``5V`` ; la sortie suit l'alimentation, calibrez à la tension que vous utilisez
    *   - noir
        - GND
        - ``GND``
    *   - jaune
        - AOUT
        - une entrée analogique, ``A0`` à ``A3`` sur une carte avec Wi-Fi

**Lecture**

- **Air** : la lame sèche à l'air libre donne le bas de la plage ; sous 3,3 V, environ 2000 à 2400 sur 4095 — mesurez votre propre module.
- **Eau** : un verre d'eau donne le haut de la plage, environ 3000 à 3300 sous 3,3 V.
- **La terre** se situe entre les deux, et c'est pourquoi les points de calibrage se prennent à l'air et dans l'eau, pas dans un pot.
- Laissez passer quelques secondes après avoir déplacé le module : le film d'eau sur la lame sèche lentement et la mesure le suit.
- Ne touchez pas la lame ni le câble pendant la lecture. La main apporte sa propre capacité et déplace la valeur.

**Entretien**

Seule la lame peut aller dans la terre. Tout ce qui se trouve au-dessus de la ligne, en haut de la carte, est le circuit — temporisateur, régulateur et connecteur — et l'eau à cet endroit détruit le module sans retour. Enfoncez-le jusqu'à la ligne marquée, arrosez la terre autour de la lame et non la carte, et essuyez la lame avant de la ranger.
