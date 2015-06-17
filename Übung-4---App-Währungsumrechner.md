# Aufgabe 1 - Wechselkurs abfragen

>
> **Achtung:** Siehe [Proxy-Konfiguration](https://github.com/scrobbleme/Uebung_OOP/wiki#proxy) auf der Startseite.
>

Schreiben Sie eine App "CurrencyConverter", welche als Parameter die Ausgangs- und Zielwährung, sowie den umzurechnenden Betrag entgegennimmt.

>
> **Achtung:** Die freecurrencyconverterapi.com API steht nicht mehr länger kostenlos zur Verfügung. Wir suchen nach Alternativen.
>

Der Betrag soll mit Hilfe der Online-Api von ~~http://www.freecurrencyconverterapi.com~~ umgerechnet werden.

**Neue API**:

http://freecurrencyrates.com

Beispielaufruf:

[http://freecurrencyrates.com/api/action.php?f=USD&iso=EUR&v=1&s=fcr&ln=de&do=cvals](http://freecurrencyrates.com/api/action.php?f=USD&iso=EUR&v=1&s=fcr&ln=de&do=cvals)


**Beispielablauf der App**

1. Frage den Nutzer nach den notwendigen Parameter
2. Lade den aktuellen Wechselkurs runter
3. Rechne den eingegeben Wert um
4. (optional) Ermögliche dem Nutzer weitere Umrechnungen

**Hinweise**

* Die Api liefert lediglich den aktuellen Wechselkurs
* Nützliche Java-Klassen:
  * java.util.Scanner
  * java.net.URL
  * http://stackoverflow.com/questions/4328711/read-url-to-string-in-few-lines-of-java-code

# Aufgabe 2 - Verfügbare Währungen

Stelle eine Methode bereit, mit der sich der Nutzer alle verfügbaren Währungen anzeigen lassen kann. 

Validiere die eingegebenen Werte des Nutzers.

**Hinweise**

* ~~http://www.freecurrencyconverterapi.com/api/v3/currencies~~
* http://freecurrencyrates.com/api/action.php?do=clist&lan=de
* Erst Zusatzaufgabe 1 lösen könnte helfen

# Aufgabe 3 - Caching

Da die API die Wechselkurse nicht ständig aktualisiert und um die Serverkapazitäten zu schonen, macht es Sinn die abgerufenen Werte lokal zwischenzuspeichern.

Schreibe eine weitere App, welche den aktuellen Umrechnungskurs in einer Datei abgespeichert. Diese Datei soll höchstens alle 30 Minuten aktualisiert werden.

Der Wechselkurs von Euro zu Dollar kann z.B. in einer Datei "EUR_USD.txt" abgelegt sein.

Erweitere die ursprüngliche App so, dass das Abfragen der Werte, sowie das Runterladen aus dem Internet nicht erneut implementiert werden muss.

![diagram](https://cloud.githubusercontent.com/assets/504835/7799984/8fa4fc90-030e-11e5-9312-452d368fbeea.png)

**Hinweise**

* System.getProperty("java.io.tmpdir")
* java.io.PrintWriter
* Scanner
* Schreibe dir zum Test ein App, welche den Cache leert

# Aufgabe 4 - GUI Na, Endlich!

Erweitere die App oder schreibe eine neue App, welche dem Nutzer eine einfache graphische Oberfläche zur Währungsumrechnung bietet.

![2015-05-28 13_37_43-currencyconverter](https://cloud.githubusercontent.com/assets/504835/7859201/f896a500-053e-11e5-8332-dbbc888465bf.png)

Die Oberfläche soll:

* 1 Auswahlfeld für die Ausgangswährung haben
* 1 Auswahlfeld für die Zielwährung haben
* 1 Textfeld für den Geldbetrag haben
* Den aktuellen Wechselkurs für 1 Geldeinheit anzeigen
* Das Ergebnis für den eingetragenen Geldwert anzeigen
* Wird in einem der drei Eingabefelder ein Wert geändert, soll das Ergebnis sofort aktualisiert werden
* Die Auswahllisten sollen dynamisch aus den verfügbaren Werten der API zusammengestellt werden

Optional:

* Ein Aktualisierenknopf ermöglicht das Neuladen der verfügbaren Währungen und Kurse
* Eine Tabelle zeigt alle aktuelle Werten an

# Zusatzaufgabe - Bibliothek: Jackson

Entwerfe für die APIs des Konverters eine Objektstruktur und nutze den Jackson-JSON-Parser, um die Ergebnisse direkt in Objekte umzuwandeln.

https://github.com/FasterXML/jackson-core

**Hinweis** Benötige Bibliothen liegen in der Lösung im Ordner "libs" 