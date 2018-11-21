Neben den standardmäßig durch OpenSesame erzeugten Werten, werden untenstehende programmspezifische Parameter und Werte protokolliert.

# Programmparameter
Grundeinstellungen, die das Verhalten des Programms steuern.

* Alle [[Zentrale-Steuerungsparameter]] werden protokolliert.
  * Bei `num_of_laps` wird nur die tatsächliche Rundenzahl protokolliert
* `chosen_mode`: vom Übungsleiter ausgewählter Programmmodus
* `T1`: Ziffer, die als T1 angezeigt wurde
* `T1_pos`: Position, an der T1 angezeigt wurde
* `T2`: Ziffer, die als T2 angezeigt wurde
* `T2_pos`: Position, an der T2 angezeigt wurde
* `T2_color`: Farbe von T2
* `background`: Farbe des Hintergrunds der Stimuli
* `canvas_backend`: Verwendetes OpenSesame-Backend
* `dialog_language`: Verwendete Anzeigesprache
* `fontSize`: Größe der angezeigten Stimuli
* `isExcercise`: 1, wenn es sich um den Übungsmodus handelt, sonst 0
* `isPreTest`: 1, wenn es sich um den Vortest handelt, sonst 0
* `isTraining`: 1, wenn es sich um das Training handelt, sonst 0
* `isPostTest`: 1, wenn es sich um den Nachtesthandelt, sonst 0
* `isPsychoBackend`: 1, wenn es das Psycho-Backend gewählt wurde, sonst 0
* `isSalient`: 1, wenn T2 hervorgehoben angezeigt wurde, sonst 0
* `isi`: Inter-Stimulus-Interval
* `letter_dur`: theoretische Anzeigedauer des Stimulus 
  * Die tatsächliche Anzeigedauer wird in `actual_letter_duration` und `average_letter_duration` protokolliert
* `longSOA`: Abstand zwischen T1 und T2 im longSOA-Fall
* `shortSOA`: Abstand zwischen T1 und T2 im shortSOA-Fall
* `num_of_laps`: Anzahl der durchzuführenden Runden
* `salientColor`: Farbe, die für die Hervorhebung von T2 verwendet wurde
* `standardColor`: Farbe der nicht hervorgehobenen Stimuli
* `stream_len`: Gesamtlänge der Stimulus-Sequenz

# Durchführungswerte
Protokollierung der bei der Versuchsdurchführung gemessenen Werte.

* `acc`: accuracy, also Trefferquote, der Fälle, in denen T1 _und_ T2 korrekt erkannt wurden
* `actual_letter_duration`: Liste der tatsächlichen Anzeigedauern, der einzelnen Zeichen der Stimulus-Sequenz
* `average_letter_duration`: Durchschnitt der tatsächlichen Anzeigedauern, der Zeichen der Stimulus-Sequenz
* `correct_response`: _yes_ wenn T1 **und** T2 richtig erkannt wurden, sonst _no_. 
  * **ACHTUNG:** Da die Reihenfolge der Eingabe nicht ausgewertet wird, kann `correct_response` auch dann _no_ sein, wenn `correct_user_input1` und `correct_user_input2` beide auf _yes_ stehen. 
<br>**Bsp.:** T1=4, T2=7, user_input1=4, user_input2=4: beide Eingaben werden als korrekt angesehen, da 4 in (4,7) enthalten ist. Das Tupel der Eingabe (4,4) unterscheidet sich aber von (4,7), weshalb die Eingabe nicht korrekt ist.
* `correct_user_input1`: _yes_, wenn die eingegebene Ziffer im Tupel (T1,T2) enthalten ist
* `correct_user_input2`: _yes_, wenn die eingegebene Ziffer im Tupel (T1,T2) enthalten ist
* `count_loops`: Zähler der durchgeführten Stimulus-Sequenzen
* `lag`: Verwendete Distanz von T1 und T2; [longSOA] oder [shortSOA]
* `lap_counter`: Rundenzähler, Nummer der aktuellen Runde
* `max_lag`: Anzahl der nach T1 angezeigten Stimuli
* `user_input1`: Ziffer, die der Proband zuerst eingetippt hat
* `user_input2`: Ziffer, die der Proband als zweites eingetippt hat
