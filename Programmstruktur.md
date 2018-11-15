# Generelle Struktur
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/prog_structure_1.JPG)

Das Programm besteht grob gesehen aus drei Struktur-Teilen
* Vorbeitung
* Durchführung des Experiments
* Durchführung des Trainings

Hierbei wird das Experiment nur durchgeführt, wenn `[isTraining] = 0` und das Training nur im Fall `[isTraining] = 0`.

Das Versions-Skript dient lediglich der Dokumentation des Versionsverlaufs und das end_text-Skript informiert den Probanden, dass das Programm beendet wird.

## Vorbereitung
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/prog_structure_2.JPG)

Im Bereich der Vorbereitung finden sich Skripte für
* Die [Spracheinstellungen](Anlegen einer neuen Sprache)
* Die globalen Parameter (global_settings)
* Die Auswahl des Programm-Modus (Experiment, Training mit salientem T2 und Training mit nicht-salientem T2)
* Ein paar Hilfsfunktionen, die im weiteren Verlauf benötigt werden


## Durchführung des Experiments

## Durchführung des Trainings

