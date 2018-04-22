Ein [Potentiometer](https://en.wikipedia.org/wiki/Potentiometer) ist ein elektrisches Widerstandsbauelement, dessen Widerstand durch mechanische Drehung verändet werden kann. Ein Potentiometer funktioniert nach dem Prinzip des [Spannungsteilers](https://en.wikipedia.org/wiki/Voltage_divider). Durch die mechanische Drehung ändert sich die Spannung, die zwischen (hier) dem mittleren Pin und einer Referenzspannung gemessen werden kann. Dies kann zur Steuerung von unterschiedlichen Geräten genutzt werden.<br />
### Potentiometer mit Teensy(/Arduino)
Ein Teensy kann in Kombination mit einem Potentiometer genutzt werden, um während der Laufzeit Parameter zu ändern (z.B. Schwellwerte, Faktoren, Parameter von Funktionen, etc...). Dazu wird ein Potentiometer wie folgt an den Teensy angeschlossen:<br />
![potentiometer-circuit.png](images/potentiometer/potentiometer-circuit.png)
![potentiometer.jpg](images/potentiometer/potentiometer.jpg)<br />
### Code
In der setup() Funktion, wird der Pin über `pinMode(pinNr, INPUT)`(z.B. `int pinNr = A14`) als Eingang definiert. Mit der Funktion `analogRead(pinNr)` wird der aktuelle Wert ausgelesen (Wertebereich 0 bis 1023).<br />
[https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/)