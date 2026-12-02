# ![Nederlandse vlag](../../images/nl.gif)Nederlands

[Navigate to English version](#English)

### DCC commando centrale

Er is uitgegaan van de beschrijving zoals deze op [DCC-EX](https://dcc-ex.com/index.html) te vinden is. Er wordt een Arduino Mega in combinatie met een Arduino Motor Shield als DCC commando centrale gebruikt.

### Seinen en wissels
Voor de aansturing van seinen, wissels en het inlezen van de bezetmelders is gebruik gemaakt van de mogelijkheid van DCC-EX om I2C IO Expanders in de vorm van MCP23017 aan te sluiten.

De MCP23017 wordt via I2C connectoren met de TWI-connectoren op de motorshield verbonden. De uitgangen worden met 8-poorts buffers, de ULN2803, verbonden met seinen en wissels. Dit heeft twee redenen: ten eerste worden zeker wissels met 15V i.p.v. de op de Arduino beschikbare 5V aangestuurd; anders schakelen ze niet. Deze 15V is dodelijk voor een MCP23017. Ook kan de MCP23017 te weinig strrom voor de wisselspoel hanteren. Voor het gemak zijn de seinen ook via 15V met de buffers verbonden; de seinen worden met een 15V voorschakelweerstand geleverd.

### Bezetmelders

Voor het gemak zijn bezetmelders bij [Arcomra](https://www.arcomora.com/) gekocht; deze hebben 8 bezetmelders op basis van een gelijkrichter en opto-coupler en 8 digitale uitgangen. Deze worden op de MCP23017 aangesloten.

### Seinen

Bij ALiexpress zijn goedkope schaal N seinen met 3 LED's gekocht met een kleine behuizing, die op de grondplaat kan worden geplakt.



# ![English flag](../../images/gb.gif)English

This folder contains building instructions for a small portable model railroad controlled by an Arduino Mega, Motor Shield, some electronics and the DCC++ EX - software.
