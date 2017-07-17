Name des Reviewers: Lars Müller

Name des Entwicklers: Lars Harten

Team des Entwicklers: die-wahre-elite

Dateien: Klimaanlage.cp

git-Revision (gitlog): 1ceaf98f9bf40fe0da80ced7f2a651c9429038c4

Untersuchte Funktionalität: Syntaktische Korrektheit des Codes, Fehler und Nachvollziehbarkeit

Reviewergebnisse: Umlaute in den Kommentaren vermeiden, da es zu anzeigefehlern führt und die übersichtlichkeit bzw. eindeutigkeit einschränkt. Zeile 33 initialisierung der Wunschtemperatur kann auch an in Zeile 12, so gibt es nur einen Initialisierungsblock und der Wert geht nicht zwischen den Zeilen unter. Zeile 35 bei der if bedingung wird ein Integer mit einem Char verglichen (if(int == HIGH))

Sonst handelt es sich um einen übersichtlichen Code mit ordentlichen Einrückungen. Kommentare könnten sonst auch noch auf eine Linie eingerückt werden, was die eigentlichen codezeilen freistellen würde.