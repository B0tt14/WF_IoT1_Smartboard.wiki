Service-Design bezeichnet den Prozess der Gestaltung von Dienstleistungen. Es ist ein Teilgebiet des Design und wird von Designern normalerweise in enger Zusammenarbeit mit Unternehmen oder Organisationen ausgeführt, um methodisch kunden- und marktgerechte Dienstleistungen zu entwickeln. 

***

![Business Model Canvas](https://user-images.githubusercontent.com/39805907/51900855-9f96f000-23b6-11e9-9830-ff5a397dc560.PNG)
***
### Value Proposition Canvas

Die Value Proposition Canvas ist eine Ergänzung der Business Model Canvas, welche die beiden Komponenten Kundensegmente und Wertversprechen näher beleuchtet. Ziel des Value Proposition Canvas ist es, Produkte und Dienstleistungen anhand der zu bewältigenden Aufgaben mit Kundenbedürfnissen in Einklang zu bringen.

![Value Proposition Canvas](https://user-images.githubusercontent.com/39805907/51900089-b0466680-23b4-11e9-847c-8b3d24e7098e.PNG)

***
### Systemarchitektur

![](https://user-images.githubusercontent.com/23499283/51895333-301b0380-23aa-11e9-95bd-aa11066e702c.png)
* Reduktion von Medienbrüchen (economical principle of IoT)
* IoT-Value Driver = Integration mit dem Nutzern (Beeinflussung deren Nutzerverhalten + Abläufe und Zustände sichtbar machen + Feedback)
* Fleischformel zur Logik von IoT Geschäftsmodellen
***
### IoT Geschäftsmodell nach der Elgar Fleisch Formel
Im Folgenden wird die Projektidee mit Hilfe der E. Fleisch Formel näher betrachtet. 

![](https://user-images.githubusercontent.com/47110051/51909211-5782c800-23cc-11e9-9b5c-6dd4458db766.png)

Die Formel beschreibt auf eine abstrakte Ebene, wie physische Produkte und digitale Services zu einer hybriden Lösung verschmelzen. Ein klassisches Produkt, welches bisher nicht mit dem Internet verknüpft war, wird mit Hilfe von IT „veredelt“. 
Für das SMART kapp kann wie folgt die Formel aufgebaut werden:

![](https://user-images.githubusercontent.com/47110051/51909718-92d1c680-23cd-11e9-9f71-132a1eab24a1.png)

##### Medienbruch und das Verschwinden von Medienbrüchen <br>
Ein Medienbruch liegt vor, wenn innerhalb der Information-Übertragungskette ein Wechsel des Mediums notwendig ist. Dies bringt einige Gefahren und Fehlerquellen mit sich wie zum Beispiel die Verlangsamung des Prozesses aber auch sinkender Akzeptanz bei dem Anwender. <br>
In unserem Fall liegt der Medienbruch in dem folgenden Szenario vor: 
Snapshots müssen manuell erstellt werden --> Medienbruch
Diesen Medienbruch überwinden wir in dem eine Funktionalität ergänzt wird, für die automatische Snapshot Erstellung. 

##### High Resolution Sensing <br>
High Resolution Sensing bedeutet einfach ausgedrückt die lückenlose Überwachung aller Objekte in Echtzeit. 
In unserem Fall ist dies deutlich zu erkennen. Während der Arbeit an dem SMART kapp werden alle Änderungen in Echtzeit erfasst und an die Teilnehmer sowie an die Moderationsoberfläche gestreamt. Zudem werden in bestimmten Zeitabschnitten ein Snapshot automatisch erfasst und in die Historie aufgenommen. Eine manuelle Snapshot-Erfassung würde den Anwender bei seiner Arbeit ablenken und verzögern, zudem kann während der Diskussion die Snapshot Generierung schlicht einfach vergessen werden. Die Auswirkung von High Resolution Sensing ist damit die kontinuierliche Erfassung von Snapshots und Streaming in Realtime.

##### Machine-to-Machine (M2M) <br>
Die Machine-to-Machine Kommunikation steht für den automatischen Informationsaustausch zwischen Geräten. In unserem Fall findet der Informationsaustausch zwischen dem SMART kapp und dem Smartphone bzw. Tablet des Moderators. Dieser kann wiederrum den Inhalt an entsprechenden Endgeräten freigeben. 

##### Integration mit Nutzern <br>
Unter Integration mit Nutzern wird die Feedback Funktion der IoT Anwendung an den Benutzer aber auch die Beeinflussung und Veränderung des Verhaltens verstanden. Das SMART kapp hat keine aktive Feedbackfunktion für den Nutzer, jedoch ist in unserem Fall eine Verhaltensänderung erkennbar. Der Anwender muss manuell keine Snapshots mehr erstellen und die Ergebnisse werden automatisch dokumentiert. 

