# Prototypen

## Version 1
### Zielsetzung
* Erster Testlauf des Kapazitiven und Visuellen Ansatzes
* Erprobung der Software zum Auslesen der Sensorwerte
* Genereller Proof-of-Concept

### Erkentnisse
* Der kapazitive Ansatz ist komplex und ohne weitere Nachforschung nicht umzusetzen (Er wird erstmal nicht weiter verfolgt)
* Der visuelle Ansatz funktioniert überraschend gut, selbst mit einem sehr simplen Aufbau können sehr genaue Signale erzeugt werden

## Version 2
### Zielsetzung
* Verfeinerung des visuellen Ansatz
* Herstellen eines funktions und testbaren Prototypen in Originalgröße

### Erkentnisse
* Die neuen, flachen Sensoren funktionieren genausogut wie die alten Sensoren
* Der hohe Energieverbrauch der Messpulse kann zu einem Spannungseinbruch führen. Dies führt zu ungenauen Messergebnissen
    * ==> Kondensator auf der Versorgunsspannung behebt das Problem
* Es ist möglich verschiedene Positionen (Stehend, Hockend, Springend etc.) zu erkennen
* Die Steuerung eines Spiels per Tastaturbefehle ist machbar (Feineinstellung der Sensitivität ist möglich)
* Das ganze Gewicht des Spielers mkuss auf einem komprimierbaren Schaumstoff liegen. Ein tragender Ramen verhindert gute Messwerte