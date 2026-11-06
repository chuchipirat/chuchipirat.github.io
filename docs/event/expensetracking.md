---
layout: default
title: Abrechnung
nav_exclude: false
has_children: false
nav_order: 3
parent: Anlass
---
# Abrechnung
{: .no_toc }

<details markdown="block">
  <summary>
    Inhalt
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

Die Abrechnung hilft deiner Küchencrew, alle Ausgaben eines Anlasses zentral zu erfassen und daraus automatisch eine fixfertige Abrechnung zu generieren — inklusive Belegen, ganz ohne Excel oder aufgeklebte Quittungen. Du kannst beliebig viele Budgets pro Kategorie anlegen (z.B. Essen, Motto, Kiosk) und jede Ausgabe einer zahlenden Person zuordnen. Am Schluss wählst du, ob die Abrechnung nach Person oder nach Person und Budget aufgeschlüsselt wird.

{: .important-title }
> Wieso muss ich für diese Funktionalität zahlen?
>
> Der chuchipirat wird auf Spendenbasis betrieben – unser Ziel ist es, die App so lange wie möglich so zu finanzieren. Die Grundfunktionen zur Planung eures Anlasses bleiben deshalb kostenlos. Einige Zusatzfunktionen wie die Abrechnung sind für die eigentliche Planung nicht zwingend nötig, verursachen aber laufende Kosten im Betrieb. Mit deiner Spende hilfst du mit, diese Kosten zu decken, und schaltest gleichzeitig solche Zusatzfunktionen frei. Mehr dazu, wo genau Kosten entstehen, findest du unter [Kosten & Transparenz]({% link docs/others/cost_transparency.md %}). {::comment}[[cost_transparency]]{:/comment}

## Abrechnung freischalten

Die Abrechnung findest du im Anlass unter dem Reiter **Abrechnung**. Solange für den Anlass noch keine Spende eingegangen ist, siehst du dort eine kurze Erklärung und kannst direkt spenden. Sobald die Spende bestätigt ist, steht die Abrechnung der ganzen Küchencrew des Anlasses zur Verfügung. Wie das Spenden funktioniert, erfährst du unter [Spenden]({% link docs/event/donations.md %}). {::comment}[[donations]]{:/comment}

{: .note }
Die Abrechnung sehen nur die Köch\*innen des Anlasses. Andere Personen, auch wenn sie den Anlass kennen, haben keinen Zugriff auf Ausgaben und Belege.

Oben in der Abrechnung wechselst du zwischen drei Ansichten:

- **Übersicht**: deine Budgets mit dem aktuellen Stand und die ausgegebenen Beträge pro Person.
- **Ausgaben**: alle erfassten Ausgaben, nach Budget gruppiert.
- **Auswertung**: Kennzahlen und Diagramme zu euren Ausgaben.

![Übersicht Budgets](/docs/event/images/expense_tracking_budgets_overview.png)


## Budgets

Mit Budgets teilst du das Geld für den Anlass in Töpfe auf, zum Beispiel «Essen», «Motto» und «Material». Jede Ausgabe gehört später zu genau einem Budget. So siehst du jederzeit, wie viel in jedem Topf noch übrig ist.

### Budget anlegen

1. Wechsle in die Ansicht **Übersicht** und klicke auf `Neues Budget` (oder auf die leere Karte am Ende der Budgets).
2. Gib dem Budget einen **Namen** und wähle ein **Icon**. Das Icon hilft dir, das Budget in Listen schnell wiederzuerkennen.
3. Wähle den **Typ**:
   - **Fixbetrag**: Ein fester Betrag für den ganzen Anlass, z.B. CHF 300 für das Motto.
   - **Pro Person & Tag**: Ein Ansatz pro Person und Tag, z.B. CHF 9.50 fürs Essen. Der chuchipirat rechnet daraus den Betrag für den ganzen Anlass aus: Ansatz × Anzahl Teilnehmende × Anzahl Anlasstage.
1. Gib den **Betrag** und die **Währung** ein.
2. Klicke auf `Speichern`.

![Neues Budget Anlegen](/docs/event/images/expensetracking_budget_dialog.png)


{: .highlight }
Ein Budget «Pro Person & Tag» passt sich automatisch an: Kommen in der [Gruppenkonfiguration]({% link docs/event/groupconfiguration.md %}) {::comment}[[groupconfiguration]]{:/comment} Teilnehmende dazu oder ändern sich die Daten des Anlasses, wird der Betrag neu berechnet.

### Budget-Karte lesen

Jedes Budget erscheint in der Übersicht als Karte. Sie zeigt, wie viel ihr schon ausgegeben habt und wie viel das Budget beträgt, dazu einen Balken:

- **grün**: Alles im grünen Bereich.
- **orange**: Ab 85 % des Budgets wird es langsam knapp.
- **rot**: Das Budget ist aufgebraucht oder überschritten.

Habt ihr für ein Budget auch Ausgaben in einer anderen Währung erfasst (z.B. EUR bei einem Lager im Ausland), stehen diese in einer eigenen Zeile unter dem Balken. Beträge werden nie umgerechnet; der Balken zeigt nur die Ausgaben in der Währung des Budgets.

### Hochrechnung bis Anlassende

Während des Anlasses zeigt jede Budget-Karte zusätzlich eine **Hochrechnung bis Anlassende**: So viel werdet ihr voraussichtlich ausgegeben haben, wenn es so weitergeht wie bisher. Darunter steht, auf welchem Stand die Rechnung beruht, z.B. «Stand Anlasstag 3 von 7».

Gerechnet wird so:

- **Ausgaben vor dem Anlass** (z.B. der Grosseinkauf) zählen einmal fest. Sie wiederholen sich ja nicht.
- **Ausgaben während des Anlasses** werden auf alle Anlasstage hochgerechnet.

Beispiel: Ein Anlass dauert 7 Tage, heute ist Tag 3. Vor dem Anlass habt ihr CHF 1'200 ausgegeben, seither CHF 300. Die Hochrechnung ist CHF 1'200 + CHF 300 ÷ 3 × 7 = **CHF 1'900**.

Liegt die Hochrechnung über dem Betrag des Budgets, erscheint der Hinweis **«Voraussichtlich über Budget»**. Dann lohnt es sich, die nächsten Einkäufe etwas genauer anzuschauen.

![Hochrechnung der Ausgaben](/docs/event/images/expensetracking_projection.png)

{: .note }
Die Hochrechnung erscheint nur, solange der Anlass läuft, also ab dem ersten und bis vor dem letzten Anlasstag. Vorher gibt es noch nichts hochzurechnen, und am letzten Tag zählen die tatsächlichen Ausgaben.

### Budget bearbeiten oder löschen

Klicke auf der Budget-Karte auf das Stift-Symbol. Im Dialog kannst du alles anpassen und mit `Speichern` übernehmen. Mit `Löschen` entfernst du das Budget, nachdem du die Rückfrage bestätigt hast.

{: .important }
Ein Budget, zu dem es noch Ausgaben gibt, lässt sich nicht löschen. So geht keine Ausgabe verloren. Verschiebe die Ausgaben zuerst in ein anderes Budget oder lösche sie, dann klappt auch das Löschen des Budgets.

## Ausgaben

### Ausgabe erfassen

1. Wechsle in die Ansicht **Ausgaben** und klicke auf `Neue Ausgabe`. Gibt es noch kein Budget, lege zuerst eines an.
2. Fülle die Angaben aus:
   - **Datum** der Ausgabe, z.B. das Datum auf der Quittung.
   - **Betrag** und **Währung**.
   - **Bezeichnung**, z.B. «Grosseinkauf Migros».
   - **Budget**, zu dem die Ausgabe gehört.
   - **Kommentar** (optional), z.B. was alles im Einkauf war.
3. Wähle unter **Wer hat bezahlt?**, wer das Geld ausgelegt hat (siehe unten).
4. Füge, wenn du ihn schon hast, den **Beleg** hinzu (siehe unten).
5. Klicke auf `Speichern`.

![Dialog Ausagabe](/docs/event/images/expensetracking_expense_dialog.png)

### Wer hat bezahlt?

Damit am Schluss klar ist, wem ihr wie viel zurückzahlen müsst, wählst du bei jeder Ausgabe eine von drei Möglichkeiten:

- **Bestehende Person**: Jemand aus der Küchencrew des Anlasses hat bezahlt. Wähle die Person aus der Liste.
- **Neue Person erfassen**: Jemand ohne chuchipirat-Konto hat bezahlt, z.B. die Lagerleitung. Gib den Namen ein. Verwende für dieselbe Person immer genau denselben Namen, dann werden ihre Ausgaben zusammengezählt.
- **Keine Rückerstattung nötig**: Niemand muss etwas zurückbekommen, z.B. weil direkt mit der Lagerkasse oder per Rechnung bezahlt wurde.

{: .note }
Wurde eine Person aus der Küchencrew des Anlasses entfernt, bleiben ihre Ausgaben erhalten. Sie erscheint dann als «Ehemalige Person».

### Belege hinzufügen

Zu jeder Ausgabe kannst du einen Beleg speichern, zum Beispiel ein Foto der Quittung oder die PDF-Rechnung. Klicke im Dialog auf das Beleg-Feld und wähle die Datei aus, oder zieh sie am Computer direkt hinein. Auf dem Handy kannst du die Quittung so auch gleich fotografieren.

- Erlaubt sind **PDF** und Bilder (**JPEG** oder **PNG**) bis **10 MB**.
- Mit dem Symbol neben dem Dateinamen öffnest du einen gespeicherten Beleg.
- Mit dem Löschen-Symbol entfernst du ihn. Bis du speicherst, kannst du das mit `Rückgängig` zurücknehmen.

In der Ausgabenliste siehst du auf einen Blick, wo noch ein Beleg fehlt. In der [Auswertung](#fehlende-belege) kannst du dir alle Ausgaben ohne Beleg auf einmal anzeigen lassen.

{: .important }
Belege werden **ein Jahr nach Anlassende automatisch gelöscht**. Braucht ihr sie länger (z.B. für die Buchhaltung eures Vereins), speichert sie rechtzeitig selbst ab.

### Ausgabenliste

In der Ansicht **Ausgaben** sind alle Ausgaben nach Budget gruppiert, die neuesten zuerst. Pro Budget steht die Summe, bei mehreren Währungen je Währung. Jede Zeile zeigt Bezeichnung, Betrag, Datum, den Kommentar und ob ein Beleg vorhanden ist. Über das Beleg-Symbol öffnest du den Beleg direkt aus der Liste.

![Übersicht Ausgaben](/docs/event/images/expensetracking_expense_list.png)

### Ausgabe bearbeiten oder löschen

Klicke in der Liste auf eine Ausgabe, um sie zu bearbeiten. Mit `Speichern` übernimmst du die Änderungen. Mit `Löschen` entfernst du die Ausgabe samt Beleg, nachdem du die Rückfrage bestätigt hast.

{: .warning }
Eine gelöschte Ausgabe und ihr Beleg lassen sich nicht wiederherstellen.

## Ausgegebene Beträge pro Person

In der Ansicht **Übersicht** steht unter den Budgets, wie viel jede Person bisher ausgelegt hat, getrennt nach Währung. Klappst du eine Person auf, siehst du die einzelnen Ausgaben. Ausgaben mit «Keine Rückerstattung nötig» zählen hier nicht.

So weisst du jederzeit, wem ihr am Schluss wie viel zurückzahlen müsst. Damit die Rückerstattung einfach geht, kann jede Person ihre Adresse und IBAN in ihrem [Profil]({% link docs/user/profile.md %}#zahlungsangaben) {::comment}[[profile]]{:/comment} hinterlegen.

![Übersicht Ausgegebene Beträge pro Person](/docs/event/images/expensetracking_per_person.png)

## Gemeinsam an der Abrechnung arbeiten

Die ganze Küchencrew kann gleichzeitig Ausgaben erfassen, auch während des Lagers vom Handy aus. Änderungen der anderen erscheinen bei dir sofort, ohne dass du die Seite neu laden musst. Damit du sie bemerkst, leuchten neue oder geänderte Budgets und Ausgaben kurz auf.

## Auswertung

In der Ansicht **Auswertung** siehst du auf einen Blick, wo ihr steht: wie viel ihr ausgegeben habt, wie sich die Ausgaben über den Anlass entwickeln und wohin das Geld geht.

Alle Zahlen sind live: Erfasst jemand aus deiner Küchencrew eine Ausgabe oder ändert den Menüplan, passt sich die Auswertung sofort an.

![Übersicht Auswertung](/docs/event/images/expensetracking_evaluation.png)

### Budgets und Währung auswählen

Über den Knopf `Alle Budgets` wählst du, welche Budgets in die Auswertung einfliessen. Willst du zum Beispiel nur die Kosten fürs Essen sehen, wählst du Motto, Material und Kiosk ab. Der Knopf zeigt dann die aktuelle Auswahl, z.B. «2 von 4 Budgets», und darunter steht, welche Budgets gerade nicht berücksichtigt sind.

Hast du Ausgaben in mehreren Währungen erfasst, kannst du rechts zwischen den Währungen wechseln. Die Auswertung rechnet immer in **einer** Währung, Beträge werden nie umgerechnet. Vorausgewählt ist die Währung mit den meisten Ausgaben.

{: .highlight }
Deine Budget-Auswahl wird pro Anlass auf deinem Gerät gespeichert. Öffnest du die Auswertung später wieder, ist sie noch so eingestellt. Die anderen aus deiner Küchencrew sehen ihre eigene Auswahl.

### Kennzahlen

Oben stehen die wichtigsten Zahlen in Kacheln:

- **Gesamtausgaben**: Summe aller Ausgaben der ausgewählten Budgets, mit der Anzahl Ausgaben.
- **Ø pro Person**: Gesamtausgaben geteilt durch die Anzahl Teilnehmende. Darunter steht, was ihr **bisher pro Person und Tag** verbraucht habt. Diese Zahl ist geteilt durch **alle** Anlasstage, nicht nur die bisherigen. So kannst du sie direkt mit einem Budget «Pro Person & Tag» vergleichen, und der Grosseinkauf vor dem Anlass bläht sie nicht auf.
- **Ø pro Mahlzeit**: Gesamtausgaben geteilt durch die eingeplanten Mahlzeiten im Menüplan, darunter **bisher pro Person und Mahlzeit**. Diese Zahl eignet sich gut, um verschiedene Anlässe miteinander zu vergleichen.

Die Teilnehmenden kommen aus der [Gruppenkonfiguration]({% link docs/event/groupconfiguration.md %}). {::comment}[[groupconfiguration]]{:/comment} Hast du dort noch niemanden erfasst, zeigt die Kachel «Ø pro Person» einen Hinweis statt einer Zahl.

#### Welche Mahlzeiten zählen?

Als Mahlzeit zählt jeder Tag und Mahlzeitentyp (z.B. Zmittag am Dienstag), bei dem im [Menüplan]({% link docs/event/menueplan.md %}) {::comment}[[menueplan]]{:/comment} mindestens ein **Rezept oder ein Produkt** eingeplant ist. Leere Felder zählen nicht, und Material allein (z.B. nur Teller) auch nicht. Geteilt wird durch alle eingeplanten Mahlzeiten des Anlasses, nicht nur die bisherigen.

In der Kachel stehen die Mahlzeitentypen deines Menüplans als Knöpfe. Ein Zvieri oder Dessert kostet viel weniger als ein Znacht und drückt den Durchschnitt nach unten. Tippe deshalb auf die kleinen Mahlzeiten, um sie aus der Rechnung zu nehmen. Mindestens ein Mahlzeitentyp bleibt immer ausgewählt. Auch diese Auswahl wird pro Anlass auf deinem Gerät gespeichert.

![Kachel Ø pro Mahlzeit](/docs/event/images/expensetracking_meal_average.png)

{: .highlight }
Für einen aussagekräftigen Wert pro Mahlzeit wählst du oben am besten nur die Budgets fürs Essen aus. Sonst zählen auch Ausgaben für Material oder Motto mit.

### Ausgabenverlauf

Das Liniendiagramm zeigt, wie sich die Ausgaben über die Anlasstage aufsummieren (**Ist**). Haben die ausgewählten Budgets einen Betrag, ist dieser gestrichelt als **Soll** eingezeichnet, gleichmässig auf die Anlasstage verteilt. Die Fläche darunter ist euer Budgetraum: Solange die Ist-Linie darin bleibt, seid ihr im Plan.

Unter dem Diagramm steht der aktuelle Stand in Worten, z.B. «Stand Anlasstag 3 von 7: CHF 1'350.00 ausgegeben, Soll bis heute CHF 1'028.57.»

Gut zu wissen:

- Ausgaben **vor dem Anlass** zählen am ersten Anlasstag. Ein grosser Vorab-Einkauf lässt die Ist-Linie deshalb am ersten Tag über die Soll-Linie springen. Das ist richtig: Das Geld ist ja schon ausgegeben.
- Ausgaben **nach dem Anlass** zählen am letzten Anlasstag, Ausgaben mit einem Datum in der Zukunft am heutigen Tag.
- Vor dem ersten Anlasstag steht statt des Diagramms ein Hinweis. Der Verlauf beginnt mit dem Anlass.

### Verteilung nach Budget

Das Ringdiagramm zeigt, wie sich die Ausgaben auf die ausgewählten Budgets verteilen. Daneben steht jedes Budget mit Betrag und Anteil in Prozent. Fährst du mit der Maus über ein Stück (oder tippst darauf), wird es hervorgehoben.

- Jedes Budget behält seine Farbe, auch wenn du andere Budgets ab- oder anwählst.
- Haben mehr als fünf Budgets Ausgaben, werden die kleinsten grau als **«Übrige»** zusammengefasst. Welche Budgets dazugehören, steht in der Liste.
- Die Prozente sind gerundet und ergeben zusammen deshalb manchmal 99 oder 101 %. Ein sehr kleiner Anteil steht als «< 1 %».
- Das Diagramm erscheint erst ab zwei Budgets mit Ausgaben. Mit nur einem wäre es ein voller Ring ohne Aussage.

### Grösste Ausgaben

Die Liste zeigt die fünf grössten Ausgaben der Auswahl. Tippst du auf eine Zeile, öffnet sich die Ausgabe zum Bearbeiten. Praktisch, wenn ein Betrag verdächtig hoch aussieht, z.B. weil jemand CHF 1200 statt CHF 12.00 eingetippt hat.

### Fehlende Belege

Fehlen bei Ausgaben noch Belege, steht ganz oben ein Hinweis, z.B. «2 Ausgaben ohne Beleg». Dieser Hinweis zählt immer **alle** Budgets und Währungen, unabhängig von deiner Auswahl, denn für die Abrechnung braucht jede Ausgabe einen Beleg. Mit `Anzeigen` springst du in die Ausgabenliste, die dann nur noch die Ausgaben ohne Beleg zeigt (Filter «Nur ohne Beleg»). Tippe auf den Filter, um wieder alle Ausgaben zu sehen.

## Abrechnung erstellen

Sind die Ausgaben erfasst, erstellt der chuchipirat daraus mit ein paar Klicks eine fertige Abrechnung als PDF: mit allen Ausgaben, den Summen, den Angaben für die Rückerstattung und den Belegen im Anhang. Das PDF kannst du der Lagerleitung oder der Kasse schicken oder ausdrucken. Du kannst es beliebig oft neu erstellen, gespeichert oder abgeschlossen wird dabei nichts.

1. Klicke oben in der Abrechnung auf `Exportieren` und wähle **Abrechnung erstellen (PDF)**. Der Knopf ist aktiv, sobald es mindestens eine Ausgabe gibt.
2. Wähle unter **Für wen?** eine Person oder **Alle Personen** (siehe unten).
3. Wähle den **Aufbau**:
   - **Eine Tabelle**: Alle Ausgaben einer Person stehen in einer Tabelle, das Budget steht in jeder Zeile.
   - **Pro Budget**: Die Ausgaben sind nach Budget gruppiert, jedes Budget mit Zwischensumme.
4. Schalte bei Bedarf **Kommentare anzeigen** ein. Der Kommentar einer Ausgabe steht dann klein unter ihrer Bezeichnung.
5. Fehlen bei Ausgaben noch Belege, kannst du **Leerseiten für fehlende Belege einfügen** (siehe unten).
6. Prüfe unter **Rückerstattung an** die Adresse und die IBAN (siehe unten).
7. Klicke auf `Erstellen`. Der chuchipirat lädt zuerst die Belege, du siehst dabei den Fortschritt, z.B. «Belege werden geladen (7 von 23)». Danach wird das PDF heruntergeladen.

![Dialog Abrechnung erstellen](/docs/event/images/expensetracking_report_dialog.png)

### Für wen?

- **Eine Person**: Die Abrechnung enthält nur die Ausgaben dieser Person und ihre Belege, zum Beispiel für deine eigene Spesenabrechnung. Vorausgewählt bist du selbst, falls du Ausgaben hast.
- **Alle Personen**: Die Gesamtabrechnung der Küche für die Kasse, mit einem Block pro Person. Ausgaben mit «Keine Rückerstattung nötig» stehen am Schluss in einem eigenen Block «Ohne Rückerstattung».

### Rückerstattung an

Damit die Kasse weiss, wohin das Geld geht, stehen im PDF die Adresse und die IBAN der Person.

- **Deine eigene Abrechnung**: Hast du deine Angaben in deinem [Profil]({% link docs/user/profile.md %}#zahlungsangaben) {::comment}[[profile]]{:/comment} hinterlegt, sind sie schon ausgefüllt. Änderst du etwas oder hast du noch nichts hinterlegt, kannst du die Angaben mit **Angaben in meinem Profil speichern** gleich für das nächste Mal übernehmen. Das geht erst, wenn Strasse, PLZ, Ort und eine gültige IBAN ausgefüllt sind.
- **Eine andere Person**: Du kannst ihre Angaben eintippen. Sie landen nur im PDF und werden nirgends gespeichert.
- **Alle Personen**: Das Formular gilt für deinen eigenen Teil der Abrechnung.

Keines der Felder ist Pflicht. Fehlt etwas, steht im PDF bei dieser Person ein grauer Kasten mit Linien und Kästchen für die IBAN, den sie von Hand ausfüllen kann. Eine eingetippte IBAN muss aber gültig sein, sonst lässt sich die Abrechnung nicht erstellen.

{: .note }
Bankdaten anderer Personen sieht der chuchipirat nicht, auch wenn sie in ihrem Profil hinterlegt sind. Bei «Alle Personen» bekommen deshalb alle ausser dir den Kasten zum Ausfüllen.

### Was im PDF steht

- **Kopf**: Name des Anlasses und drei Kennzahlen. Bei «Alle Personen» sind das das Gesamttotal, der zurückzuerstattende Betrag und die Ausgaben ohne Rückerstattung. Bei einer Person sind es die Anzahl Ausgaben, der zurückzuerstattende Betrag und die Budgets.
- **Ein Block pro Person**: Name und Betrag, darunter Adresse und IBAN oder der Kasten zum Ausfüllen, danach die Ausgaben.
- **Beträge pro Währung**: Habt ihr in mehreren Währungen bezahlt, stehen die Summen pro Währung untereinander. Umgerechnet wird nie.
- **Spalten «Nr.» und «Beleg»**: Jede Ausgabe mit Beleg hat eine Nummer. In der Spalte «Beleg» steht, auf welcher Seite des PDFs der Beleg liegt, z.B. «S. 5».
- **Belege im Anhang**: Jeder Beleg beginnt auf einer neuen Seite. Oben stehen Nummer, Bezeichnung, Datum, Budget, Person und Betrag, so ist eine ausgedruckte Seite auch für sich verständlich. Fotos und PDF-Belege werden auf die Seite eingepasst, mehrseitige PDF-Belege behalten alle Seiten.

![Erste Seite einer Abrechnung mit Kennzahlen und einem Personenblock](/docs/event/images/expensetracking_report_pdf.png)

{: .important }
Die Nummern gelten nur für das jeweilige PDF. Erstellst du die Abrechnung nach einer Änderung neu, können sich Nummern und Seiten verschieben. Gib deshalb immer das neueste PDF ab.

{: .highlight }
Mit vielen Handyfotos wird das PDF gross. Am Computer erstellt, ist es meist nur etwa halb so gross wie auf dem Handy. Willst du es per E-Mail verschicken, erstelle es deshalb besser am Computer.

### Leerseiten für Papierquittungen

Viele Quittungen gibt es nur auf Papier. Ist **Leerseiten für fehlende Belege einfügen** eingeschaltet (das ist der Standard), bekommt jede Ausgabe ohne Beleg ebenfalls eine Nummer und im Anhang eine eigene Seite mit einem Feld «Beleg hier aufkleben». Drucke das PDF aus und klebe die Quittung auf die passende Seite. Die Nummer in der Tabelle stimmt dann mit der Seite überein.

Schaltest du die Leerseiten aus, steht bei Ausgaben ohne Beleg in der Spalte «Nr.» ein «–» und die Spalte «Beleg» bleibt leer.

{: .highlight }
Welche Ausgaben noch keinen Beleg haben, siehst du in der [Auswertung](#fehlende-belege). Am einfachsten lädst du die Belege vor dem Erstellen noch hoch.

### Wenn ein Beleg nicht geladen werden kann

Lässt sich ein Beleg nicht laden, zum Beispiel weil die Verbindung abbricht oder ein PDF mit einem Passwort geschützt ist, wird die Abrechnung trotzdem erstellt. An der Stelle des Belegs steht dann eine Seite «Beleg konnte nicht geladen werden», und nach dem Download erscheint ein Hinweis mit der Nummer des Belegs. Drucke den Beleg in diesem Fall aus und klebe ihn auf die Seite, oder reiche ihn separat ein.

## Ausgaben exportieren

Brauchst du die Ausgaben in Excel oder will eure Kasse die Belege als einzelne Dateien statt in einem PDF, kannst du sie exportieren. Klicke oben in der Abrechnung auf `Exportieren` und wähle:

- **Ausgaben als CSV**: Eine Tabelle mit allen Ausgaben des Anlasses, die du mit Excel, Numbers oder LibreOffice öffnen kannst.
- **Ausgaben mit Belegen (ZIP)**: Eine ZIP-Datei (komprimierter Ordner) mit derselben Tabelle und allen Belegen als Originaldateien. Ohne einen einzigen Beleg ist dieser Eintrag ausgegraut und zeigt «Keine Belege vorhanden».

Die Dateien heissen nach deinem Anlass, z.B. «Ausgaben Sommerlager.csv» bzw. «Ausgaben Sommerlager.zip». Wie beim PDF wird nichts gespeichert, du kannst beliebig oft neu exportieren.

### Was in der Tabelle steht

Die Tabelle enthält immer **alle** Ausgaben des Anlasses, eine pro Zeile, mit diesen Spalten:

| Spalte | Inhalt |
|--------|--------|
| Belegnummer | Nummer des Belegs, leer bei Ausgaben ohne Beleg |
| Datum | z.B. 14.07.2026 |
| Betrag | Mit Punkt als Dezimalzeichen, z.B. 125.50 |
| Währung | z.B. CHF |
| Budget | Name des Budgets |
| Zahlende Instanz | Wer bezahlt hat |
| Bezeichnung | z.B. Grosseinkauf Migros |
| Kommentar | Falls erfasst |
| Belegdatei | Name der Belegdatei im Ordner «Belege»; nur im ZIP ausgefüllt |

Die Reihenfolge und die Belegnummern sind dieselben wie in der Abrechnung (PDF) mit **Alle Personen**, Aufbau **Eine Tabelle** und **ohne** Leerseiten. Erstellst du das PDF mit diesen Einstellungen, findest du jeden Beleg in Tabelle, ZIP und PDF unter derselben Nummer. Bei anderen Einstellungen nummeriert das PDF anders.

{: .note }
Excel mit deutschen Einstellungen (Deutschland, Österreich) erwartet ein Komma als Dezimalzeichen und zeigt Beträge wie 125.50 deshalb als Text oder Datum an. Ersetze in diesem Fall in der Spalte «Betrag» den Punkt durch ein Komma (`Suchen und Ersetzen`). Mit Schweizer Einstellungen passt es ohne Anpassung.

### Was im ZIP steckt

- Die Tabelle als CSV-Datei, wie oben beschrieben.
- Ein Ordner **Belege** mit allen Belegen in Originalgrösse, also Fotos und PDFs genau so, wie sie hochgeladen wurden. Jede Datei beginnt mit ihrer Belegnummer, z.B. «001 Grosseinkauf Migros.jpg». So sind die Dateien gleich sortiert wie die Tabelle.

Während das ZIP erstellt wird, siehst du den Fortschritt, z.B. «Belege werden geladen (7 von 23)». Danach wird die Datei heruntergeladen. Auf dem Handy findest du sie je nach Gerät unter «Dateien» bzw. «Downloads».

{: .highlight }
Mit vielen Handyfotos wird das ZIP schnell gross, weil die Belege in Originalgrösse drin sind. Erstelle es deshalb besser am Computer, das Handy kann dabei an seine Grenzen kommen.

### Wenn ein Beleg nicht ins ZIP kommt

Lässt sich ein Beleg nicht laden, zum Beispiel weil die Verbindung abbricht, wird das ZIP trotzdem erstellt. Der Beleg fehlt dann im Ordner, in der Tabelle steht in seiner Spalte «Belegdatei» «Beleg konnte nicht geladen werden», und nach dem Download erscheint ein Hinweis mit seiner Nummer. Versuche es in diesem Fall nochmals, oder reiche den Beleg separat ein.

## Wie lange bleiben Belege gespeichert?

Belege bleiben **ein Jahr nach Anlassende** gespeichert, danach werden sie automatisch und endgültig gelöscht. Sie lassen sich nicht wiederherstellen. Die Ausgaben selbst bleiben erhalten, nur der Beleg fehlt dann.

**30 Tage vorher** bekommst du eine E-Mail mit dem Löschdatum, der Anzahl Belege und einem Link zur Abrechnung. Die E-Mail geht an:

- **die Personen, die bezahlt haben**, wenn alle Belege zu Ausgaben von Personen aus der aktuellen Küchencrew gehören;
- **die ganze Küchencrew**, wenn mindestens ein Beleg zu einer Ausgabe mit «Neue Person erfassen» oder «Keine Rückerstattung nötig» gehört oder die Person nicht mehr in der Küchencrew ist.

Brauchst du die Belege länger, zum Beispiel für die Kasse oder die Revision? Dann sichere sie vor dem Löschdatum: Erstelle die [Abrechnung als PDF](#abrechnung-erstellen) oder [exportiere alle Belege als ZIP](#ausgaben-exportieren). Brauchst du sie nicht mehr, musst du nichts tun.

{: .note }
Verschiebt ihr das Enddatum des Anlasses, verschiebt sich auch das Löschdatum.
