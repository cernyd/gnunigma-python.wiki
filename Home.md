# About the project
* This project tries to recreate the original *enigma* encryption machine used by germans from the end of ww1 to the end of ww2.
* Developers: David Černý

## Features
### Implemented features
* **GUI** ( written with the Tkinter library )
  * **Lightboard** - labels stylised to represent enigma lightboard ( for showing encryption output )
  * **Rotor indicators** - indicating current rotor positions and allow manual rotor adjustments
  * **I/O** - type in a message and encrypted output will be displayed below
  * **Rotor menu** - setting *rotor* and *reflector* order, setting *ring settings* for rotors.
  * **Plugboard menu** - changing plugboard pairs
    * Uhr pairs comming soon!
* **Semantics**
  * **Rotor (class)** - simulates enigma rotor ( used for encryption )
  * **Enigma (class)** - simulates the whole enigma machine ( can be used without the gui, automatization possible )
    * Utilizes rotors, the reflector and the plugboard

# Warning
* The project is work in progress, this means the program might (or might not) be buggy after cloning it, depends on the current developement phase.