# Überblick
Das Programm versucht dem Versuchsaufbau von [Choi et. al.](Literaturverzeichnis-und-Links#choi-et-al) nahezukommen. Leider ist das Programm in deren Artikel nur sehr unzureichend beschrieben, so dass einige Annahmen gemacht werden müssen. Ansonsten wurde auf die Programmbeschreibung aus der Originalliteratur von [Raymond, Shapiro u. Arnell](Literaturverzeichnis-und-Links#raymond-shapiro-arnell) zurückgegriffen.

Im Kern geht es aber um die Anzeige einer Stimulus-Sequenz, die folgendem Aufbau entspricht:

![Abb: Schaubild](http://www.pnas.org/content/pnas/109/30/12242/F1.large.jpg)
> ©2012 by National Academy of Sciences [(source)](http://www.pnas.org/content/109/30/12242)

Es gibt also einen Test und ein Training. Das Programm kann sowohl den Test als auch das Training abbilden.

# Logischer Ablauf
## 1. Auswahl des Programm-Modus
![Abb: Auswahl](https://github.com/PsychoProjects/RCL/blob/master/Documentation/choice_of_mode.JPG)

Im Aufbau von Choi et. al. wird erst ein Vortest, dann Trainings mit salientem T2 und anschließend ein Nachtest durchgeführt. Vortest und Nachtest entsprechen dem (modifizierten) AB-Experiment. Diese drei Varianten werden bei der Auswahl des Programm-Modus angeboten.

Zusätzlich gibt es einen Übungsmodus, der dazu dienen soll, dass sich der Proband an das Experiment gewöhnt und die Bedienung erlernt, so dass Bedienungsfehler nicht das Ergebnis verzerren. Diese Übungen werden bei Choi et. al. zwar nicht erwähnt, sind aber bei [Raymond, Shapiro u. Arnell](Literaturverzeichnis-und-Links#raymond-shapiro-arnell) beschrieben.

* Für den _Pre-Test_ wählt der **Versuchsleiter** den Modus _Experiment (Vor-Test)_.
* Für den _Post-Test_ wählt der **Versuchsleiter** den Modus _Experiment (Nach-Test)_.
* Für die _Übung_ des Probanden wählt der **Versuchsleiter** den Modus _Übungsdurchlauf_.
* Für das _Training_ wählt der **Versuchsleiter** den Modus _Training mit hervorgehobener Ziffer_.

Der Programmablauf ist in allen Fällen derselbe. Nur die Positionierung von T2 und die Hervorhebung von T2 ist im Training anders als im Experiment. Außerdem kann sich die Anzahl der Runden unterscheiden.

## 2. Anleitung für den Probanden
![Abb: Anleitung](https://github.com/PsychoProjects/RCL/blob/master/Documentation/Instructions.JPG)

## 3. Anzeige der Rundeninformation
![Abb: Rundeninformation](https://github.com/PsychoProjects/RCL/blob/master/Documentation/lap_info.JPG)

## 4. Anzeige der Stimulus-Sequenzen
Die Stimulus-Sequenzen werden 10 mal angezeigt und anschließend die gesehenen Ziffern abgefragt.

### 4.a Abfrage der Ziffern
![Abb: Abfrage der Ziffern](https://github.com/PsychoProjects/RCL/blob/master/Documentation/ask_t1_t2.JPG)

## 5. Nächste Runde
Bis alle Runden durchlaufen sind, wiederholen sich die Schritte 3 und 4.

## 6. Feedback
Der Proband erfährt, wie hoch seine Trefferquote war.

## 7. Ende des Programms
