Hier wird auf ein paar Besonderheiten im Programm eingegangen

# Backends
Aktuell hat das Programm eine gesonderte Unterstützung des Backends _psycho_. Deshalb gibt es zwei Methoden im Programm, wie die Stimuli auf den Bildschirm gebracht werden. Diese sind in den Skripten
* `show_stim_psycho_backend`
* `show_stim_any_backend`

Der Hintergrund dazu ist, dass `show_stim_psycho_backend` direkt Methoden aus der PsychoPy-Bibliothek nutzt, was ggf. auf einigen Geräten zu einer verlässlicheren Darstellung führt.

