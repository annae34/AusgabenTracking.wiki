Folgende User Stroies konntent beim Projekt Kickoff zusammengetragen werden:
* Max möchte eine Ausgabe für Lebensmittel hinzufügen
* Max möchte eine Ausgabe korrigieren, weil er die falsche Kategorie ausgewählt hat
* Er möchte zwischen vier Kategorien wählen können: Freizeit, Lebensmittel, Sonstiges und Auto/Transport
* Er möchte sich die bisherigen Ausgaben anschauen
* Max möchte ein Ausgabe für Maria hinzufügen
* Er möchte in der Liste sehen wann welche Ausgabe hinzugefügt wurde, für welche Kategorie und welches Haushaltsmitglied hinterlegt wurde.
* Er möchte eine Einkaufliste auf erledigt setzen und nach dem Ausgegebenen betrag gefragt werden. Die Ausgabe soll automatisch hinzugefügt werden.
* Er möchte am Ende des Monats eine Auswertung erhalten, welches Mitglied wieviel für  Freizeit ausgegeben hat

Im folgenden sollen die Mockups der App vorgestellt werden
Die Startscene lässt sich wie folgt darstellen:
[[images/mockUp_Startscene.jpg]]

Die Übersicht der Ausgaben wird farblich nach den Kategroien unterschieden:
[[images/mockUp_AnsichtAusgaben.jpg]]

Die einzelnen Images können wie folgt beschrieben werden:
* [[images/edit.png]] Ermöglicht das editieren bereits eingegebener Daten: Betrag, Datum
* [[images/food.png]]Label: Lebensmittel. Auswahl durch Touch – wird hervorgehoben indem es Größer wird.  Betrag-Bar nimmt die entsprechende Farbe an. Durch Add wird die Eingabe bestätigt im unteren teil des Displays hinzugefügt
* [[images/freetime.jpg]] Label: Freizeit. Auswahl durch Touch – wird hervorgehoben indem es Größer wird.  Betrag-Bar nimmt die entsprechende Farbe an. Durch Add wird die Eingabe bestätigt im unteren teil des Displays hinzugefügt
* [[images/Transport.png]]Label: Tanken. Verhalten analog zu den anderen Labels
* [[images/miscellaneous.png]] Label: Sonstige Ausgaben. Verhalten analog zu den anderen Labels

***
Die Einkaufsliste wird separat Implementiert und stelllt einen eigenen Kontext dar. Sie kann über entsprechende APIs auf das Ausgabentracking zugreifen. Dadurch kann der Gesamtbetrag eines erledigten Einkaufs übermittelt werden.
--- Mockup folgt

***

Auch das Reporting wird separat implementiert und stellt einen eigenen Kontext dar. Die benötigten Informationen können über die API eingeholt werden. Bisher ist angedacht das Reporting als Web-Applikation zu implementieren.

Das Mockup der Startscene der Reporting-App sieht wie folgt aus:
[[images/mockUp_ReportingStartscene.jpg]]

Die Auswahl der einzelnen Kategorien könnte wie folgt dargestellt werden:
[[images/mockUp_ReportingCategory.jpg]]


blablabla




