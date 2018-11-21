Neben den standardmäßig durch OpenSesame erzeugten Werten, werden untenstehende programmspezifische Parameter und Werte protokolliert.

# Programmparameter
Grundeinstellungen, die das Verhalten des Programms steuern.

* Alle [[Zentrale-Steuerungsparameter]] werden protokolliert
** Bei `num_of_laps` wird nur die tatsächliche Rundenzahl protokolliert
* **chosen_mode**: vom Übungsleiter ausgewählter Programmmodus
* **T1**: Ziffer, die an T1 angezeigt wurde
* **T1_pos**: Position, an der T1 angezeigt wurde
* **T2**: Ziffer, die an T2 angezeigt wurde
* **T2_pos**: Position, an der T2 angezeigt wurde
* **T2_color**: Farbe von T2



# Durchführungswerte
Protokollierung der bei der Versuchsdurchführung gemessenen Werte.

* **acc**: accuracy, also Trefferquote, der Fälle, in denen T1 _und_ T2 korrekt erkannt wurden
* **actual_letter_duration**: Liste der Anzeigedauern, der einzelnen Zeichen der Stimulus-Sequenz
* **average_letter_duration**: Durchschnitt der Anzeigedauern, der Zeichen der Stimulus-Sequenz
* **correct_response**: _yes_ wenn T1 und T2 richtig erkannt wurden, sonst _no_

