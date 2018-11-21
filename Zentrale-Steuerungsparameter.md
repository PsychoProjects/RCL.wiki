# global_settings
Die globalen Steuerungsparameter finden sich im Skript `global_settings`. Hier können alle Einstellungen des Experimentes vorgenommen werden.

## Wo finde ich die global_settings?
Das global_settings-Skript befindet sich im oberen Teil der Projektstruktur. Wenn man das dort anklickt, wird rechts davon der Inhalt des Skripts angezeigt:
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings.jpg)

Standardmäßg wird dort zunächst der Tab-Reiter `Run`angezeigt. Die Einstellungsparameter befinden sich aber im Tab-Reiter **`Prepare`**
<br>![](https://github.com/AchimImKaff/RCL/blob/master/Documentation/global_settings_prepare.jpg)

## Einstellungsmöglichkeiten
### Sprache der Dialoge
> **OBSOLET**
> Ab Version 1.3 wird die Sprache beim Programmstart ausgewählt.

Hier kann eingestellt werden, in welcher Sprache die Dialoge angezeigt werden. Standardmäßig ist dies Deutsch:
* `var.dialog_language = Languages.DE`

Um auf Englisch umzustellen ändert man den Parameter `DE` auf `EN`:
* `var.dialog_language = Languages.EN`

### Anzeigedauer und Abstand der Stimuli
Da diese Parameter für das Experiment sehr entscheidend sind, sollten diese nur im äußersten Notfall angepasst werden, damit alle Probanten dieselben Voraussetzungen haben.

Die Anzeigedauer der Stimuli wird in Millisekunden angegeben:
* `var.letter_dur = 33`

ebenso die Zeitspanne, die zwischen den Stimuli vergehen soll:
* `var.isi = 66`

### Anzahl der Versuchsdurchführungen
Ein Versuchsdurchlauf besteht aus einem Durchlauf der Zeichen mit den zwei Ziffern (Stimulus-Sequenz). Eine Runde besteht aus 10 Stimulus-Sequenzen. Vor jeder Runde wird dem Probanden angezeigt, in welcher Runde er sich gerade befindet und wie viele Runden noch vor ihm liegen.

90 Stimulus-Sequenzen entsprechen dem Aufbau bei Raymond & Shapiro, weshalb 9 Runden á 10 Sequenzen für das Experiment voreingestellt sind.

Über die Variablen `num_of_laps_<mode>` kann die Anzahl der Runden festgelegt werden:
* Vor- und Nachtest: `var.num_of_laps_experiment = 9` 	 
* Übungsrunden: `var.num_of_laps_excercise = 3` 
* Trainingsrunden: `var.num_of_laps_training = 5`  

### SOA
SOA = stimulus onset asynchrony.
Hier wird festgelegt in welchem Abstand T2 auf T1 folgen soll. Das Experiment kennt nur zwei Abstände, nämlich einen Kurzen und einen langen:
* `var.shortSOA = 2`
* `var.longSOA = 6`

# Schrifteinstellungen der Stimuli
Hier werden Farbe und Größe der angezeigten Stimuli festgelegt.
* Farbe der Stimuli
   * `var.standardColor = 'white'`
* Farbe des hervorgehobenen Stimulus
   * `var.salientColor = 'blue'`
* Größe der Stimuli
   * `var.fontSize = 54`

