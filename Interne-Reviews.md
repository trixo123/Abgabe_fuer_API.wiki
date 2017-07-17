* Form des Reviews:
Manuelles Testen der Kino.exe
* Name der Reviewer: Lars Müller
* Name des Entwickler: Lars Müller
* Datei: Kino.exe (c++ projekt/Kino.exe)
* git- Revision (git log): 24a577740772012b1f6678f4453712ebb5e52819
* Untersuchte Funktionalität:
* **1. Einschalten des Kinos durch Power-On Knopf (Testweise Leertaste)
* **2. Log-In Benutzer 1 (Vater mit Pin = 1234)
* **3. Aufruf der Filmliste durch Knopf (Entertaste)
* **4. Kino ausschalten (Leertaste) & erneut Anschalten des Kinos durch Power-On Knopf (Testweise Leertaste)
* **5. Log-In Benutzer 2 (Mutter mit Pin = 2345)
* **6. Aufruf der Filmliste durch Knopf (Entertaste)
* **7. Kino ausschalten (Leertaste) & erneut Einschalten des Kinos durch Power-On Knopf (Testweise Leertaste)
* **8. Log-In Benutzer 3 (Kind mit Pin = 3456)
* **9. Aufruf der Filmliste durch Knopf (Entertaste)
* **10. Kino ausschalten (Leertaste) & erneut Einschalten des Kinos durch Power-On Knopf (Testweise Leertaste)
* **11. Falsche Pin-Eingeabe testen

* Reviewergebnisse:
* **1. Einschalten - **Bestanden**
* **2. Login Vater - **Bestanden** _Anmerkung:(Pin wird nach Eingabe sichtbar ausgegeben)_
* **3. Filmliste - **Bestanden** _Anmerkung:(Unübersichtlich)_
* **4. Ausschalten & erneutes Einschalten - **Bestanden**
* **5. Login Mutter - **Bestanden** _Anmerkung:(Pin wird nach Eingabe sichtbar ausgegeben)_
* **6. Filmliste - **Bestanden** _Anmerkung:(Unübersichtlich)_
* **7. Ausschalten & erneutes Einschalten - **Bestanden**
* **8. Login Kind- **Bestanden** _Anmerkung:(Pin wird nach Eingabe sichtbar ausgegeben)_
* **9. Filmliste - **Bestanden** _Anmerkung:(Unübersichtlich)_
* **10. Ausschalten & erneutes Einschalten - **Bestanden**
* **11. Falsche Pineingabe - **Bestanden** _Anmerkung:(Pin wird nach Eingabe sichtbar ausgegeben)_

