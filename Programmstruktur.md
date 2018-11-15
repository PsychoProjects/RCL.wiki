In diesem Artikel wird der Aufbau des Programms vom Groben ins Feine erläutert (top-down)

# Generelle Struktur
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/prog_structure_1.JPG)

Das Programm besteht grob gesehen aus drei Struktur-Teilen
* Vorbeitung
* Durchführung des Experiments
* Durchführung des Trainings

Hierbei wird das Experiment nur durchgeführt, wenn `[isTraining] = 0` und das Training nur im Fall `[isTraining] = 0`.

Das Versions-Skript dient lediglich der Dokumentation des Versionsverlaufs und das end_text-Skript informiert den Probanden, dass das Programm beendet wird.

# Vorbereitung
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/prog_structure_2.JPG)

Im Bereich der Vorbereitung finden sich Skripte für
* [Spracheinstellungen](Anlegen-einer-neuen-Sprache)
* [Globale Parameter](Zentrale-Steuerungsparameter)
* Die Auswahl des Programm-Modus (Experiment, Training mit salientem T2 und Training mit nicht-salientem T2)
* Ein paar Hilfsfunktionen, die im weiteren Verlauf des Programms benötigt werden

# Durchführung des Experiments
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/prog_structure_3.JPG)

Auch der Aufbau des Experiments selbst ist einfach gestaltet
1. Anzeigen der Anweisungen für den Probanden (`experiment_instructions`)
2. Zurücksetzen der Statistik-Werte, damit keine Werte von vorherigen Experimenten übernommen werden (`reset_statistics`, `reset_feedback`)
3. Ausführen der Experiment-Schleife `experiment_laps_loop` gemäß der in `var.num_of_laps` eingestellten Rundenzahl. Da die Steurung über eine Variable erfolgt, wird im Feld Repeat dort nichts angezeigt. Man muss in die Skripteinstellungen des Elementes gehen, um das zu sehen.
4. Feedback für den Probanden über seine Trefferquote

## Die Experiment-Schleife `experiment_laps_loop`
In dieser Schleife findet sich der eigentliche Programmcode zur Anzeige der Stimuli.
 
# Durchführung des Trainings

