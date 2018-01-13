# Inhaltverzeichnis
- [Einleitung](#einleitung)
  * [Motivation](#motivation)
  * [Idee](#idee)
  * [Anforderungen](#Anforderungen)

# Einleitung

## Motivation
[Teufel](https://www.teufel.de) ist ein deutscher Hersteller von Lautsprechern, Hi-Fi- und Heimkinosystemen. Ein Produktbereich von Teufel ist [Raumfeld](https://www.teufel.de/raumfeld.html), ein Multiroom-Streamingsystem. Teufel bietet hierzu mehrere Lautsprecher an, welche per LAN oder WLAN in das heimische Netzwerk eingebunden werden können, um per Smartphone oder Tablet Musik abzuspielen.
Eine Komponente des Raumfeldsystems ist der [Raumfeld Connector](https://www.teufel.de/wlan/raumfeld-connector-p9527.html). Dieser bietet die Möglichkeit bestehende traditionelle HIFI-Systeme in das Netzwerk von Raumfeld zu integrieren. Dadurch kann die Musik, sowie die Lautstärke per Smartphone bzw. Tablet gesteuert werden. Die Musik wird per LAN/WLAN an den Raumfeld Connector übertragen und anschließend per analogen Chinch-Kabel oder digitalem, optischen TOSLINK-Kabel an die HIFI-Anlage übertragen.
[[https://github.com/Wodkalemon/RaumfeldSwitch/raw/master/wiki/Connector_setup.png]]
Um die Musikwiedergabe per Tablet zu starten, muss hierzu zuvor die HIFI-Anlage eingeschaltet werden. In manchen Fällen ist der Verstärker nicht in der Nähe der Lautsprecher und somit nicht in der Nähe des Zuhörers positioniert. Beispielsweise beim Einsatz von Außenlautsprechern kann der Verstärker im Keller des Hauses positioniert sein. Durch das manuelle Einschalten der HIFI-Anlage, verliert das System den Komfort, das heimische Musiksystem komplett per Smartphone bedienen zu können.

## Idee
Der RaumfeldSwitch soll dabei helfen einen Vertärker, welcher an ein Raumfeldsystem angeschlossen ist, automatisch ein bzw. auszuschalten. Hierzu soll das Ausgangssignal des Raumfeld Connector überwacht werden, ob eine Musikausgabe vorliegt oder nicht. Zusätzlich soll der RaumfeldSwitch per WLAN an eine Cloudinfrastruktur angebunden werden, um Konfigurationen abzurufen, sowie Statistiken zu übertragen.
[[https://github.com/Wodkalemon/RaumfeldSwitch/raw/master/wiki/Connector_setup_with_Switch.png]]

## Anforderungen
A1. Verstärker ein- /ausschalten

    Der RaumfeldSwitch soll in der Lage sein, die Stromzufuhr des HIFI-Verstärkers zu unterbrechen und wieder herzustellen.

2. Audiosignal auswerten

3. Initialskonfigurations mittels Hotspot

4. Konfiguration über die Cloud

5. Status/Statistik in die Cloud 
