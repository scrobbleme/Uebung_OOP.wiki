Es soll ein so genannter “AppStarter” entwickelt werden, welcher über die Kommandozeile aufgerufen wird und verschiedene Parameter annimmt.

**Aufruf**

AppStarter APPLICATION [PARAMETER]*

* APPLICATION 	Name des Programms, welches ausgeführt werden soll
* [PARAMETER]* 	Eine beliebige Anzahl von Parametern, welche zur 
			Abarbeitung des Programms notwendig sind

**Sonstige Anforderungen**

Wird ein falsches Programm angeben, dann soll eine Fehlermeldung und eine Übersicht aller Programme mit kurzer Beschreibung ausgeben werden
Wird einem Programm ein falscher Parameter oder eine falsche Anzahl Parameter übergeben, soll eine entsprechende Fehlermeldung ausgegeben werden

### Aufgabe 1 - Addition

Schreibe ein Programm, welches die Summe aller Eingabeparameter ausgibt
Es müssen mindestens 2 Werte angegeben werden, sonst Meldung: „Bitte mindestens 2 Werte angeben“
Es dürfen nur Zahlen angegeben werden, sonst Meldung: „Parameter X ist kein Zahl“

### Aufgabe 2 - Grundrechenarten

In der ersten Version sollen 4 Programme für die Grundrechenarten Addition, Subtraktion, Division und Multiplikation zur Verfügung stehen.

**Beispielaufrufe**

AppStarter add 2 2
→ 4

AppStarter sub 2 2 2
→ -2

AppStarter mult 2 2 2 2
→ 16

AppStarter div 2 2 2 2 2
→ 0.125

### Aufgabe 3 - Grundrechenarten mit Hilfe von Enum

Die Lösung soll mit Enum „MathOperations“ gelöst werden

**Hinweise**

* public enum MathOperations
* Enums unterstützen ebenfalls Konstruktoren und abstrakte Methoden
* java.util.function.BinaryOperator<T>


### Aufgabe 4 - MathOperation als abstrakte Klasse

Bilde die Grundrechenarten mit Hilfe einer abstrakten Klasse "MathOperation" ab, deren konkrete Implementierungen die einzelnen Grundrechnenarten darstellen. 

### Aufgabe 5 - MathOperation mit Hilfe von BinaryOperator und Lambda-Ausdruck

Nutze die Schnittstelle BinaryOperator aus Java 8, um die Implementierung der Grundrechenarten zu vereinfachen.