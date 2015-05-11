# Aufgabe 1 - Als einzelne "Apps"

siehe UML-Diagram in Datei **[Übung 3 - Apps-UML-Diagramm.gif](https://cloud.githubusercontent.com/assets/504835/7564565/406b9962-f7e8-11e4-9e6b-3466e8767cbe.gif)**

Die Lösung des Problems soll durch eine Architektur gelöst werden, welche es erlaubt über eine gemeinsame Schnittstelle "App" weitere Anwendungen dem Hauptprogramm hinzuzufügen und diese mittels Kommadozeilen-Parameter aufzurufen.

Die einfachste Variante der App-Schnittstelle soll über einen Namen (welcher auch zur Identifikation verwendet wird) und eine kurze Beschreibung verfügen. 

Jede Grundrechenart soll als konkrete Implementierung von App oder durch eine einzige Implementierung mit unterschiedlichen Konfigurationen gelöst werden. Dabei kann jede Rechenart als einzelne App, z.B. AddApp, SubApp… oder durch geschickte Implementierung einer einzigen Klasse entwickelt werden.

Gibt der Nutzer keine Parameter ein oder versucht eine App aufzurufen, die es nicht gibt, dann soll eine kurze Hilfe ausgegeben werden, welche alle Apps mit ihrer Beschreibung anzeigt (Tipp: als HelpApp realisieren).

Die Schnittstelle App:

    public interface App {

	public String getName();

	public String getDescription();

	public void process(String[] args);

    }

**Hinweise**

* Konstruktor, Abstrakte Klassen

* "this", “super”

* java.util.Map<String, App>, HashMap, TreeMap

# Aufgabe 2 - AppApp

Schreibe eine App "AppApp", welche es ermöglicht die Anwendung beliebig laufen zu lassen und den Nutzer nach der Eingabe der zu startenden App und Parameter fragt oder ihm erlaubt das Programm zu beenden. 

Nach der Eingabe soll die App ausgeführt werden. Nach erfolgreicher Ausführung soll der Nutzer die Möglichkeit haben erneut eine App zu starten oder das Programm zu verlassen.

**Hinweise**

* java.util.Scanner#nextLine

* System.in

# Aufgabe 3 - Zahlenlos

Es soll ein beliebiges weiteres Programm entwickelt werden, welches als Parameter mindestens einen anderen Datentyp als Zahlen verwendet. 

Beispiele:

* Sortieren aller Parameter nach Alphabet

* Eingabe Datum -> Ausgabe Wochentag

* Eingabe Jahr -> Ausgabe Datum für Ostermontag in diesem Jahr

# Aufgabe 4 - AppStarter-GUI

Schreibe eine einfache GUI für den AppStarter, welche die möglichen Apps auflistet und ein Textfeld zur Eingabe der Parameter anzeigt. Nach Drücken eines Knopfs soll in einem weiteren Feld das Ergebnis angezeigt werden.

Nutze dafür die Swing-Bibliotheken

# Zusatzaufgabe 1 - Fakultät

Schreibe eine App, welche die Fakultät eines eingebenen Werts ausrechnet

# Zusatzaufgabe 2 - App-Aliase

Erweitere die App-Schnittstelle so, dass eine App auch über einen oder mehrere Aliase aufgerufen werden kann. Beispielsweise könnte ein Alias für die Addition das Plus-Symbol (+) sein. Die HelpApp könnte auch durch Eingabe des ? gestartet werden.

![ubung 3 - apps-uml-diagramm](https://cloud.githubusercontent.com/assets/504835/7564565/406b9962-f7e8-11e4-9e6b-3466e8767cbe.gif)
