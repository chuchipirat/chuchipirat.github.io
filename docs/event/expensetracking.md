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
> chuchipirat wird auf Spendenbasis betrieben – unser Ziel ist es, die App so lange wie möglich so zu finanzieren. Die Grundfunktionen zur Planung eures Anlasses bleiben deshalb kostenlos. Einige Zusatzfunktionen wie die Abrechnung sind für die eigentliche Planung nicht zwingend nötig, verursachen aber laufende Kosten im Betrieb. Mit deiner Spende hilfst du mit, diese Kosten zu decken, und schaltest gleichzeitig solche Zusatzfunktionen frei. Mehr dazu, wo genau Kosten entstehen, findest du unter [Kosten & Transparenz]({% link docs/others/cost_transparency.md %}). {::comment}[[cost_transparency]]{:/comment}

## Abrechnung freischalten

Die Abrechnung findest du im Anlass unter dem Reiter **Abrechnung**. Solange für den Anlass noch keine Spende eingegangen ist, siehst du dort eine kurze Erklärung und kannst direkt spenden. Sobald die Spende bestätigt ist, steht die Abrechnung der ganzen Küchencrew des Anlasses zur Verfügung. Wie das Spenden funktioniert, erfährst du unter [Spenden]({% link docs/event/donations.md %}). {::comment}[[donations]]{:/comment}

{: .note }
Die Abrechnung sehen nur die Köch\*innen des Anlasses. Andere Personen, auch wenn sie den Anlass kennen, haben keinen Zugriff auf Ausgaben und Belege.

Oben in der Abrechnung wechselst du zwischen drei Ansichten:

- **Übersicht**: deine Budgets mit dem aktuellen Stand und die ausgegebenen Beträge pro Person.
- **Ausgaben**: alle erfassten Ausgaben, nach Budget gruppiert.
- **Auswertung**: Kennzahlen und Diagramme zu euren Ausgaben.

<!-- 📸 SCREENSHOT: Abrechnung, Ansicht «Übersicht» mit zwei, drei Budget-Karten und dem Umschalter Übersicht/Ausgaben/Auswertung → /docs/event/images/expensetracking_overview.png -->

## Budgets

Mit Budgets teilst du das Geld für den Anlass in Töpfe auf, zum Beispiel «Essen», «Motto» und «Material». Jede Ausgabe gehört später zu genau einem Budget. So siehst du jederzeit, wie viel in jedem Topf noch übrig ist.

### Budget anlegen

1. Wechsle in die Ansicht **Übersicht** und klicke auf `Neues Budget` (oder auf die leere Karte am Ende der Budgets).
2. Gib dem Budget einen **Namen** und wähle ein **Icon**. Das Icon hilft dir, das Budget in Listen schnell wiederzuerkennen.
3. Wähle den **Typ**:
   - **Fixbetrag**: Ein fester Betrag für den ganzen Anlass, z.B. CHF 300 für das Motto.
   - **Pro Person & Tag**: Ein Ansatz pro Person und Tag, z.B. CHF 9.50 fürs Essen. chuchipirat rechnet daraus den Betrag für den ganzen Anlass aus: Ansatz × Anzahl Teilnehmende × Anzahl Anlasstage.
4. Gib den **Betrag** und die **Währung** ein.
5. Klicke auf `Speichern`.

<!-- 📸 SCREENSHOT: Dialog «Neues Budget» mit Name, Icon, Typ, Betrag und Währung → /docs/event/images/expensetracking_budget_dialog.png -->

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

<!-- 📸 SCREENSHOT: Budget-Karte während des Anlasses mit Hochrechnung und Hinweis «Voraussichtlich über Budget» → /docs/event/images/expensetracking_projection.png -->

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

<!-- 📸 SCREENSHOT: Dialog «Ausgabe» mit ausgefüllten Feldern, «Wer hat bezahlt?» und Beleg-Feld → /docs/event/images/expensetracking_expense_dialog.png -->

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

<!-- 📸 SCREENSHOT: Ansicht «Ausgaben» mit zwei Budget-Gruppen, einer Ausgabe mit und einer ohne Beleg → /docs/event/images/expensetracking_expense_list.png -->

### Ausgabe bearbeiten oder löschen

Klicke in der Liste auf eine Ausgabe, um sie zu bearbeiten. Mit `Speichern` übernimmst du die Änderungen. Mit `Löschen` entfernst du die Ausgabe samt Beleg, nachdem du die Rückfrage bestätigt hast.

{: .warning }
Eine gelöschte Ausgabe und ihr Beleg lassen sich nicht wiederherstellen.

## Ausgegebene Beträge pro Person

In der Ansicht **Übersicht** steht unter den Budgets, wie viel jede Person bisher ausgelegt hat, getrennt nach Währung. Klappst du eine Person auf, siehst du die einzelnen Ausgaben. Ausgaben mit «Keine Rückerstattung nötig» zählen hier nicht.

So weisst du jederzeit, wem ihr am Schluss wie viel zurückzahlen müsst. Damit die Rückerstattung einfach geht, kann jede Person ihre Adresse und IBAN in ihrem [Profil]({% link docs/user/profile.md %}#zahlungsangaben) {::comment}[[profile]]{:/comment} hinterlegen.

<!-- 📸 SCREENSHOT: Abschnitt «Ausgegebene Beträge pro Person» mit einer aufgeklappten Person → /docs/event/images/expensetracking_per_person.png -->

## Gemeinsam an der Abrechnung arbeiten

Die ganze Küchencrew kann gleichzeitig Ausgaben erfassen, auch während des Lagers vom Handy aus. Änderungen der anderen erscheinen bei dir sofort, ohne dass du die Seite neu laden musst. Damit du sie bemerkst, leuchten neue oder geänderte Budgets und Ausgaben kurz auf.

## Auswertung

In der Ansicht **Auswertung** siehst du auf einen Blick, wo ihr steht: wie viel ihr ausgegeben habt, wie sich die Ausgaben über den Anlass entwickeln und wohin das Geld geht.

Alle Zahlen sind live: Erfasst jemand aus deiner Küchencrew eine Ausgabe oder ändert den Menüplan, passt sich die Auswertung sofort an.

<!-- 📸 SCREENSHOT: Ansicht «Auswertung» am Computer mit Kennzahlen, Ausgabenverlauf und Verteilung nach Budget → /docs/event/images/expensetracking_evaluation.png -->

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

<!-- 📸 SCREENSHOT: Kachel «Ø pro Mahlzeit» mit einem abgewählten Mahlzeitentyp → /docs/event/images/expensetracking_meal_average.png -->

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
