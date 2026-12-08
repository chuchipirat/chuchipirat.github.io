---
layout: default
title: Release Notes
nav_exclude: false
nav_order: 9
has_children: false
permalink: release_notes
---
# Release Notes
{: .no_toc }

[Alle Versionen mit Datum](#alle-versionen)

{: .note-title }
> Neu seit Version 2.1.0: Abrechnung
>
> Budgets, Ausgaben und Belege eures Anlasses an einem Ort, bis zur fertigen Abrechnung für die Kasse.
>
> - Alle Köch\*innen erfassen gleichzeitig Ausgaben mit Belegen
> - Übersicht, wem ihr wie viel zurückzahlen müsst
> - Abrechnung als PDF, Export als CSV oder ZIP
>
> [So funktioniert die Abrechnung]({% link docs/event/expensetracking.md %})

## 2.1 — Dezember 2026
{: #v2-1 }

Mit diesem Release bekommt der chuchipirat eine Abrechnung: Budgets, Ausgaben und Belege eures Anlasses an einem Ort, bis zur fertigen Abrechnung für die Kasse.

**Neu: Abrechnung**

- **Abrechnung:** Im neuen Tab «Abrechnung» legt ihr Budgets an, erfasst Ausgaben mit Belegen und seht jederzeit, wie viel noch übrig ist, inklusive Hochrechnung bis Anlassende. Alle Köch\*innen arbeiten gleichzeitig daran, Änderungen erscheinen sofort bei allen. 💸
- **Wer hat bezahlt?** Bei jeder Ausgabe haltet ihr fest, wer bezahlt hat, und seht in der Übersicht, wem ihr wie viel zurückzahlen müsst.
- **Auswertung:** Kennzahlen pro Person, pro Tag und pro Mahlzeit, der Verlauf der Ausgaben und die Verteilung auf die Budgets.
- **Abrechnung als PDF:** Mit einem Klick entsteht eine Abrechnung mit allen Ausgaben und Belegen, auf Wunsch mit Leerseiten zum Aufkleben von Papierquittungen.
- **Export:** Alle Ausgaben als Tabelle für Excel (CSV) oder zusammen mit allen Belegen als ZIP.
- **Zahlungsangaben im Profil:** Hinterlege Adresse und IBAN einmal, sie erscheinen dann direkt in deiner Abrechnung.
- **Belege werden ein Jahr nach Anlassende gelöscht:** 30 Tage vorher bekommt ihr eine E-Mail, damit ihr sie vorher sichern könnt. Die Ausgaben selbst bleiben erhalten.
- Die Abrechnung wird mit einer Spende für den Anlass freigeschaltet. Vorher zeigt eine Vorschau, was euch erwartet.

<details markdown="block">
<summary>Verbesserungen (5)</summary>

**Allgemein**

- Nach einem längeren Verbindungsunterbruch verbindet sich die Live-Aktualisierung wieder von selbst. Ein Klick auf «Erneut versuchen» ist nicht mehr nötig. (2.1.1)
- Sicherheitsupdates für die Bausteine, auf denen der chuchipirat läuft. (2.1.1)
- Bestätigungen zum Löschen sind rot markiert, und der Fokus liegt auf «Abbrechen». So löschst du nichts mehr aus Versehen mit Enter. (2.1.0)
- Technische Grundlagen aktualisiert: Wir haben alle Bausteine, auf denen der chuchipirat läuft, auf den neuesten Stand gebracht. Für dich sieht alles aus wie bisher, aber der chuchipirat bleibt so sicher und lässt sich weiterentwickeln. (2.1.0)

**Anlässe**

- Beim Löschen eines Anlasses sagt der Dialog, dass auch die Ausgaben und Belege der Abrechnung gelöscht werden. (2.1.0)

</details>

<details markdown="block">
<summary>Behobene Fehler (6)</summary>

**Anlässe**

- Hast du beim Erstellen eines Anlasses ein Datum von Hand eingetippt, das unvollständig oder ungültig war, scheiterte das Speichern erst ganz am Ende. Jetzt zeigt das Feld sofort «Von-Datum ist ungültig» bzw. «Bis-Datum ist ungültig». (2.1.1)
- Ein Titelbild, das der Browser nicht lesen kann, wird schon bei der Auswahl abgelehnt. Bisher brach es erst beim Speichern den neuen Anlass ab. (2.1.1)

**Abrechnung**

- Hat eine andere Köch\*in ein Budget gelöscht, während du eine Ausgabe dafür erfasst hast, erscheint jetzt ein verständlicher Hinweis statt einer englischen Fehlermeldung. (2.1.1)

**Materialliste**

- Hat eine andere Köch\*in eine Liste gelöscht, während du sie bearbeitet hast, erscheint keine Fehlermeldung mehr. (2.1.1)

**Einkaufsliste**

- Wenn du selbst einen Artikel abgehakt hast, leuchtete er manchmal auf, als hätte ihn jemand anderes geändert, auch noch bei der nächsten Änderung einer anderen Köch\*in. Jetzt leuchten nur noch Änderungen der anderen auf. (2.1.0)

**Einkaufsliste, Materialliste und Verwendete Rezepte**

- Wenn du nach dem Erstellen einer Liste ein Rezept daraus angepasst hast (z.B. eine Zutat ergänzt), fehlte der Hinweis, dass die Liste nicht mehr aktuell ist. Jetzt warnen die Listen auch bei geänderten Rezepten, nicht nur bei Änderungen am Menüplan. (2.1.0)

</details>

## 2.0 — August bis November 2026
{: #v2-0 }

Chuchipirat läuft neu auf einer komplett neuen Infrastruktur. Die Datenbank wurde von Firebase auf Supabase/PostgreSQL migriert — schneller, sicherer und zukunftsfähig. Neben dem technischen Umbau gibt es zahlreiche neue Funktionen und Verbesserungen.

**Neu: Anlass kopieren, Spenden, Feed und eine viel schnellere Rezeptübersicht**

<details markdown="block">
<summary>Neue Funktionen (18)</summary>

**Anlässe und Menüplan**

- Anlass kopieren: Anlässe lassen sich neu kopieren. So kannst du die Planung eines vergangenens Jahres kopieren und erneut verwenden. Siehe auch [Anlass-Übersicht]({% link docs/event/overview.md %}) {::comment}[[overview]]{:/comment} (2.0.0)
- Rezepte können im Menüplan mit mehreren Gruppen verknüpft werden. (2.0.0)
- Während eines Anlasses, werden auf dem Home-Bildschirm, die nächsten zu kochenden Rezepte angezeigt (Quicklink). (2.0.0)
- Menüplan: Die Tagesüberschriften bleiben beim Scrollen sichtbar. (2.0.0) [#180](https://github.com/chuchipirat/chuchipirat/issues/180)
- Menüplan: Unter gewissen Umständen kann der Menüplan inkonsistent werden. Mit einem Klick auf [Konsistenzcheck]({% link docs/event/event_settings.md%}#men%C3%BCplan-konsistenzcheck) können gewisse Fehler nun selbstständig behoben werden. (2.0.0) [#193](https://github.com/chuchipirat/chuchipirat/issues/193) {::comment}[[event_settings#Menüplan-Konsistenzcheck]]{:/comment}

**Einkaufs- und Materialliste**

- Koch-Zuweisung in der Materialliste: Materialien können nun einzelnen Köch*innen zugewiesen werden. (2.0.0)
- Einkaufsliste: Bei der Generierung können nun bestimmte Abteilungen ausgewählt werden. (2.0.0) [#176](https://github.com/chuchipirat/chuchipirat/issues/176)
- Einkaufsliste: Bei der Aktualisierung einer bestehenden Einkaufsliste werden die Markierungen der Checkboxen beibehalten. Abgeänderte Mengen werden angezeigt. (2.0.0) [#171](https://github.com/chuchipirat/chuchipirat/issues/171)
- Einkaufs- und Materialliste: Freitextfelder können erfasst werden, ohne dass dafür ein neues Produkt/Material angelegt werden muss. (2.0.0) [#174](https://github.com/chuchipirat/chuchipirat/issues/174)

**Rezepte**

- Bei öffentliche Rezepten können Kommentare hinterlassen werden. (2.0.0)
- Anfragen-System: Neues Anfragen-System für Rezeptveröffentlichungen und Fehlermeldungen mit Status-Stepper, Kommentaren und Changelog. (2.0.0)

**Allgemein**

- Gestaffelte Spenden-Meldungen im Feed: Spenden werden im Feed jetzt je nach Betrag mit einem passenden Text gefeiert — von der Schatztruhe bis zur Legende der sieben Meere. 🏴‍ (2.0.4)
- Klarer Hinweis bei Verbindungsproblemen: Bricht die Live-Verbindung ab (z.B. schwacher Empfang im Lager), zeigt die App neu einen Hinweis „Verbindung wird wiederhergestellt …". Gelingt die automatische Wiederverbindung nicht, erscheint „Live-Aktualisierung nicht möglich" mit einem Button „Erneut versuchen". (2.0.4)
- Möglichkeit für Opt-Out von Newsletter über da Profil und über Fusszeilenlink im Mail (2.0.2)
- Spenden-System: Komplett neues Spenden-Management mit Payrexx-Integration, Spendenquittung als PDF, Spendenziel-Widget und Spendenmöglichkeit nach Anlass-Abschluss. (2.0.0)
- Statistiken auf Startseite und Profil: Plattform-KPIs auf der Startseite und persönliche Statistiken (Anlassvarianten, Kommentare, Bewertungen) im Profil. (2.0.0)
- Feed-System: Aktivitäts-Feed mit automatischen Einträgen für Rezeptveröffentlichungen, Anlass-Erstellung, neue Produkte/Materialien, Bewertungen und mehr. (2.0.0)
- Impressum-Seite: Neue rechtliche Informationsseite. (2.0.0)

</details>

<details markdown="block">
<summary>Verbesserungen (14)</summary>

**Rezepte**

- **Rezeptübersicht und Rezeptsuche laden schneller:** Die Rezepte erscheinen jetzt sofort und laden beim Scrollen nach, statt dass du warten musst, bis alle geladen sind. Das merkst du vor allem bei schlechter Verbindung, zum Beispiel im Lager. Das gilt für die Rezeptübersicht und für die Rezeptsuche im Menüplan (dort wird erst geladen, wenn du die Suche öffnest). Auch die Suche selbst ist besser geworden: (2.0.6)

  * Sie findet Rezepte auch, wenn du Akzente weglässt («hornli» findet «Hörnli»).
  * Du kannst mehrere Wörter eingeben, die Reihenfolge spielt keine Rolle.
  * Suche und Filter gelten für alle Rezepte, nicht nur für die, die schon angezeigt werden.
  * Öffnest du ein Rezept und gehst zurück, sind Suche, Filter und deine Position in der Liste wieder da.

  Mehr dazu unter [Rezeptübersicht]({% link docs/recipe/recipes_overview.md %}).

**Allgemein**

- Kehrst du auf dem Handy nach längerer Zeit in den chuchipirat zurück, verbindet er sich jetzt automatisch neu. Änderungen der anderen Köch\*innen erscheinen wieder sofort, ohne dass du die Seite neu laden musst. (2.0.8)
- Erschien beim Öffnen der App vereinzelt eine englische Fehlermeldung, siehst du jetzt stattdessen den Hinweis, die Seite neu zu laden. (2.0.8)
- **Klare Rückmeldung bei Verbindungsproblemen:** An einigen Stellen passierte bisher einfach nichts, wenn die Verbindung kurz weg war. Jetzt zeigt dir die App eine Meldung: (2.0.7)

  * **Herkunft anzeigen** in der Einkaufs- und Materialliste: Konnten die Rezepte nicht geladen werden, öffnete sich der Dialog einfach nicht.

  * **Gruppenkonfiguration speichern:** Schlug das Speichern fehl, merkte man nichts davon. Jetzt erscheint eine Meldung, und deine Eingaben bleiben erhalten, damit du es nochmals versuchen kannst.

  * **Abmelden:** Ohne Verbindung klappt das Abmelden nicht. Bisher passierte dann einfach nichts, jetzt bekommst du einen Hinweis, dass du es mit Verbindung nochmals versuchen sollst.

  * **Produkt in Material umwandeln** (System-Admins): Ein Fehler wird jetzt angezeigt.
- **Startseite lädt schneller:** Die Vorschaubilder der heutigen Rezepte auf der Startseite werden jetzt in einer einzigen Abfrage statt einzeln nacheinander geladen. (2.0.6)
- **Automatische Wiederverbindung nach Unterbrechung:** Wenn du die App länger im Hintergrund hattest (z.B. Tab gewechselt, Laptop im Standby) oder die Internetverbindung kurz weg war, verbindet sich die Live-Synchronisation (Menüplan, Gruppenkonfiguration usw.) jetzt automatisch wieder. Bisher musste man dafür manuell auf "Erneut versuchen" klicken. (2.0.6)
- **Klarere Meldung bei abgelaufener Sitzung:** Läuft deine Anmeldung während der Nutzung ab (z.B. nach längerer Inaktivität), zeigt dir die App jetzt eine verständliche Meldung ("Deine Sitzung ist möglicherweise abgelaufen...") mit einem Button zum direkten Neuladen der Seite — statt einer unklaren technischen Fehlermeldung ohne Hinweis, was zu tun ist. (2.0.6)
- PDF-Exporte: Alle PDFs (Rezept, Menuplan, Materialliste, Einkaufsliste, Verwendete Rezepte) haben ein neues, einheitliches Design mit Theme-Akzentfarbe. (2.0.0)
- Spenden-UI: Dynamische Kostenaufschlüsselung, FAQ-Link und TWINT-Empfehlungsdialog vor der Zahlung. (2.0.0)
- Startseite: 2-Spalten-Layout mit Rezeptkarten-Grid, Stats-Sidebar und Leer-Zuständen für alle Sektionen. (2.0.0)
- Passwort-Sicherheit: Stärkere Validierung bei Registrierung und Passwort-Änderung. (2.0.0)
- Hilfe-Links: Alle Seiten haben nun einen direkten Link zum Helpcenter. (2.0.0)
- SEO: Open-Graph-Tags, Twitter-Cards, JSON-LD-Strukturdaten und Sitemap für öffentliche Seiten. (2.0.0)
- Google Analytics wurde entfernt. Neu wird [Umami](https://umami.is/) eingesetzt. Eine datenschutzorientierte, quelloffene (Open-Source) Alternative zu Google Analytics. (2.0.0)

</details>

<details markdown="block">
<summary>Behobene Fehler (48)</summary>

**Rezepte**

- Wenn du mehrere Rezepte nacheinander erstellt hast, waren beim neuen Rezept noch die Zutaten, Zubereitungsschritte und Materialien vom vorherigen eingetragen. Jedes neue Rezept startet jetzt leer. (2.0.8)
- Ein veralteter oder falsch kopierter Link auf ein Rezept zeigt jetzt einen verständlichen Hinweis statt einer Fehlermeldung. (2.0.8)
- **Rezept mit nicht mehr verfügbarem Produkt liess sich nicht speichern:** Beim Speichern eines solchen Rezepts erschien nur die Meldung "Produkt … ist unbekannt.", ohne Hinweis, was zu tun ist. Jetzt steht da, dass das Produkt nicht mehr verfügbar ist und du die Zutat durch ein anderes Produkt ersetzen sollst. (2.0.7)
- **Rezept bearbeiten konnte abstürzen:** Hat der Browser das Feld "Menütyp" automatisch ausgefüllt, stürzte die Rezeptbearbeitung ab. Dasselbe konnte beim Menütyp-Filter in der Rezeptübersicht passieren. Beides ist behoben. (2.0.7)
- **Unverständliche Fehlermeldung in der Rezeptliste:** Konnte die Rezeptliste nicht geladen werden, stand dort nur "[object Object]". Jetzt siehst du eine lesbare Meldung. (2.0.7)
- **Rezeptsuche fand Varianten nicht immer:** Eine Rezeptvariante ohne Tags liess sich in der Suche nicht über ihren Variantennamen finden. Jetzt wird der Variantenname immer mitgesucht. (2.0.6)
- Der Rezept-Editor konnte in seltenen Fällen mit einer weissen Seite abstürzen – beim Speichern oder während des Bearbeitens einer Zutat, wenn die Zutatenliste intern inkonsistent geworden war (auch beim Anlegen einer Variante). Behoben; die Liste wird jetzt beim Laden und Speichern automatisch bereinigt. (2.0.5)
- Der Rezept-Editor stürzte in seltenen Fällen ab, wenn Zutaten oder Zubereitungsschritte inkonsistent gespeichert waren – behoben. (2.0.4)
- Der Rezept-Editor konnte mit einer weissen Seite abstürzen – behoben. (2.0.3)
- Klarere Hinweise beim Speichern eines Rezepts, wenn Pflichtangaben fehlen (Portionen, Variantenname), statt einer allgemeinen Fehlermeldung. (2.0.3)

**Menüplan**

- **Rezept- und Menüplan-Ansicht konnte abstürzen:** Wenn eine Diät oder Intoleranz nachträglich aus der Gruppenkonfiguration eines Anlasses gelöscht wurde, konnte die Anzeige des Menüplans (z.B. in der Rezeptansicht) abstürzen, falls noch ein Menüplan-Eintrag auf diese gelöschte Diät/Intoleranz verwies. Die Stelle zeigt jetzt stattdessen "Diät gelöscht" bzw. "Intoleranz gelöscht" an. (2.0.6)
- **Menüplan speichern schlug selten fehl:** Wenn zwei Personen (oder zwei geöffnete Tabs) den Menüplan fast gleichzeitig speicherten, konnte das Speichern in seltenen Fällen mit einem Fehler abbrechen. Gleichzeitige Speicherungen werden jetzt korrekt nacheinander verarbeitet. (2.0.6)
- Der automatische Sprung zum heutigen Tag im Menüplan konnte in Einzelfällen zu einem Absturz führen – behoben. (2.0.4)
- Ein Menüplan liess sich in seltenen Fällen nicht speichern, wenn durch einen Doppelklick ein Mahlzeitentyp doppelt angelegt wurde – behoben, betroffene Pläne speichern jetzt wieder. (2.0.3)
- Fehler beim Speichern im Menüplan, falls mit halben Portionen gerechnet wurde. (2.0.2)
- Gelöschte Rezepte im Menuplan verursachen keinen Fehler mehr beim Klicken. (2.0.0)

**Einkaufs- und Materialliste**

- **Neue Einkaufsliste erstellen konnte abstürzen:** Enthielt ein Rezept im Menüplan ein Produkt, das inzwischen nicht mehr verfügbar ist, stürzte das Erstellen einer neuen Einkaufsliste ab. Solche Zutaten werden jetzt übersprungen, die Liste wird trotzdem erstellt. (2.0.7)
- **Einkaufs-, Material- oder Verwendete-Rezepte-Liste aktualisieren konnte abstürzen:** Wurde eine Mahlzeit aus dem Menüplan gelöscht, auf die eine bestehende Liste noch verwies, konnte das erneute Generieren dieser Liste abstürzen. Die gelöschte Mahlzeit wird jetzt einfach übersprungen. (2.0.6)
- Im PDF-Export waren die Artikel innerhalb einer Abteilung nicht alphabetisch sortiert wie in der App – behoben. (2.0.5)
- Ein neu hinzugefügter Artikel konnte sofort wieder verschwinden und war danach auf keinem Gerät sichtbar. Ursache war eine Kollision der internen Zeilen-Kennungen zwischen  verschiedenen Listen – behoben. (2.0.4)
- Beim Eintippen einer Menge und anschliessendem Tab (Wechsel ins nächste Feld) sprang der Cursor aus dem Feld – behoben, der Fokus bleibt jetzt erhalten. (2.0.4)
- Nach der Meldung «Artikel wurde automatisch in den Abschnitt … verschoben» erschien der Artikel kurzzeitig in zwei Abschnitten – behoben. (2.0.4)
- Positionen liessen sich nicht zuverlässig bearbeiten oder löschen und derselbe Artikel tauchte teils mehrfach auf, wenn zwei Personen dieselbe Liste offen hatten – behoben. Änderungen werden jetzt sofort und konfliktfrei gespeichert. (2.0.4)
- Eine laufende Eingabe wird nicht mehr überschrieben, wenn gleichzeitig jemand anderes die Liste ändert. (2.0.4)
- Darstellung im Bearbeitungsmodus auf dem Smartphone verbessert (Mengen- und Einheitenfeld waren zu schmal). (2.0.4)
- Änderungen anderer Köch\*innen (Menge, Koch-Zuweisung) werden jetzt live angezeigt – bisher erst nach einem Neuladen. (2.0.4)
- Editieren und Löschen von Positionen funktioniert jetzt zuverlässig (gleiche Verbesserung wie bei der Einkaufsliste). (2.0.4)
- Einen Artikel per Auswahlliste einer anderen Abteilung zuordnen führte zu einem Absturz – behoben. (2.0.3)
- Listen mit einer angefangenen, aber noch nicht fertig ausgefüllten Position (z.B. nur eine Menge eingetippt) liessen sich nicht speichern – behoben. (2.0.3)
- Das Kontextmenü («⋮») und das Löschen eines Artikels konnten abstürzen, wenn die Liste sich gleichzeitig durch eine andere Person änderte – behoben. (2.0.3)
- Bei hinzufügen von bestehenden Produkten in der Einkaufsliste wird nun gefragt ob der neue Eintrag hinzugefügt (Addition) oder Ersetzt werden soll. (2.0.2)
- Fehler bei hinzufügen von Materialien, wenn keine Menge gewählt. (2.0.2)
- Fehlerhafte Anzeige von PDF-Einkaufslisten, wenn nur ein Artikel in der Liste ist. (2.0.2)

**Anlässe, Profil und Anmeldung**

- Ein Tipp auf «Nutzungsbedingungen», «Datenschutzerklärung» oder «Passwort vergessen?» hat das Registrierungsformular abgeschickt und eine Fehlermeldung angezeigt. Die Links öffnen jetzt einfach die entsprechende Seite. (2.0.8)
- **Veralteter Anlass-Link zeigte eine technische Fehlermeldung:** Ein sehr alter, nicht mehr gültiger Link zu einem Anlass führte zu einer kryptischen Fehlermeldung statt der erwarteten "Anlass nicht gefunden"-Meldung. Behoben. (2.0.6)
- Einige Personen konnten ihre Anlässe, die Anlassübersicht oder ihr Profil nicht laden – behoben. (2.0.3)
- Beim Einladen einer Köchin/eines Kochs über eine unbekannte E-Mail-Adresse erscheint jetzt der konkrete Hinweis statt einer allgemeinen Fehlermeldung. (2.0.3)
- Läuft die Anmeldung während des mehrschrittigen «Neuer Anlass»-Assistenten ab, erscheint jetzt ein klarer Hinweis, sich neu anzumelden. (2.0.3)
- Hinweise wie «Das neue Passwort muss sich vom alten unterscheiden» werden jetzt sauber angezeigt. (2.0.3)
- Willkommens-E-Mail wird nun zuverlässig nach der E-Mail-Bestätigung versendet. (2.0.0)

**Produkte und Materialien**

- Beim Umwandeln eines Materials in ein Produkt wurden die im Dialog gewählten Eigenschaften (Fleisch / Vegetarisch / Vegan sowie Laktose / Gluten) nicht übernommen – alle so erstellten Produkte waren «Fleisch» ohne Unverträglichkeiten. Behoben. (2.0.5)
- Wird versucht, ein Produkt oder Material zu löschen, das noch in einem Menüplan verwendet wird, zeigt die App jetzt eine verständliche Fehlermeldung statt einer kryptischen Meldung. (2.0.4)

**Allgemein**

- **Seiten stürzten ab, wenn chuchipirat ohne "https" geöffnet wurde:** Wer die Adresse von Hand ohne "https://" eingab, landete auf einer unsicheren Verbindung, auf der manche Seiten (z.B. Rezepte) abstürzten. chuchipirat leitet jetzt immer automatisch auf die sichere Verbindung um. (2.0.7)
- Der Feedback-Knopf (rundes Symbol unten rechts) öffnete das Feedback-Formular nicht mehr – behoben. (2.0.4)
- Verbesserte Echtzeit-Aktualisierung bei schwankender Internetverbindung (Anlass, Menüplan, Einkaufs- und Materiallisten verbinden sich nach einem Unterbruch selbstständig neu). (2.0.3)
- Automatisches Re-Subscribe von Realtimelistener, bei Verlust der Verbindung. (2.0.2)
- Fehlerbehebung, wenn mit veraltetem Cache versucht wird auf die Datenbank zuzugreifen. (2.0.2)
- Portionenberechnung: Fix-Portionen werden korrekt in die Gesamtsumme eingerechnet, TOTAL-Modus und PER_PORTION-Modus berechnen Mengen richtig. (2.0.0)

</details>

<details markdown="block">
<summary>Für Admins (10)</summary>

- **Deploy-Check für System-Admins:** Unter System gibt es neu den Deploy-Check. Er zeigt, ob gerade ein Lager läuft und wer in den letzten Minuten etwas geändert hat, damit neue Versionen nicht mitten in der Arbeit veröffentlicht werden. Mehr dazu findest du im [Deploy-Check]({% link docs/admin/deploy_readiness.md %}). (2.0.6)
- **Mail-Konsole:** Der Abmelde-Footer lässt sich für Nachrichten an einzelne Personen ausschalten, zum Beispiel für eine persönliche Antwort. Bei einem Versand an eine Rolle bleibt er immer aktiv. Ausserdem ist der Titel der Mail neu optional. Mehr dazu in der [Mail-Konsole]({% link docs/admin/mailconsole.md %}). (2.0.6)
- **Datenintegrität:** Anlässe ohne Zeitscheibe lassen sich auf der Seite Datenintegrität jetzt löschen. Neu gibt es dort auch die Prüfung «Events ohne Köch:innen». Zu jedem Anlass siehst du vorher, was darin steckt, und «Alle löschen» erfasst nur leere Anlässe. Ausserdem zeigen die neuen Prüfungen «Rezept-Zutaten ohne Produkt» und «Rezept-Materialien ohne Material», welche Rezepte nachgebessert werden sollten. Mehr dazu unter [Datenintegrität]({% link docs/admin/data_integrity.md %}). (2.0.6)
- Administrator:innen können jetzt – z.B. für Support – die Einkaufsliste, die Materialliste und die «Verwendeten Rezepte» eines Anlasses einsehen und bearbeiten, auch ohne selbst als Koch/Köchin des Anlasses eingetragen zu sein (wie beim übrigen Anlass-Inhalt bereits der Fall). (2.0.5)
- Ein Material in ein Produkt umzuwandeln schlug komplett fehl, wenn das Material noch in einer Materialliste verwendet wurde – behoben. (Admin / Community Leader) (2.0.4)
- Rezept-Kommentare im Tages-Digest: Die tägliche Zusammenfassung enthält neu auch Rezeptkommentare. (Community Leader / Admin) (2.0.0)
- Rezept privat setzen: Veröffentlichte Rezepte können aus der Admin-Übersicht direkt wieder auf privat gesetzt werden. (Community Leader / Admin) (2.0.0)
- Qualitätssicherung für Produkte und Materialien: Neue QA-Seiten mit automatischer Erkennung von Duplikaten, verdächtigen Namen, fehlenden Typen und Plural/Singular-Varianten. Inklusive Zusammenführen, Konvertieren und Synonym-Verwaltung. (Community Leader / Admin) (2.0.0)
- Cron-Jobs: Automatische E-Mails für Tages-Digest, Anlass-Rückblick und Support-User-Bereinigung. (Admin) (2.0.0)
- Mail-Konsole: Bestätigungsdialog vor Massenversand, Empfänger-Chips, Editor/Vorschau nebeneinander, Entwurf-Speicherung und Template-Auswahl. (Community Leader / Admin) (2.0.0)

</details>

<details markdown="block">
<summary>Wartung und Technik (10)</summary>

- Datenbank-Migration: Kompletter Wechsel von Firebase/Firestore auf Supabase/PostgreSQL mit Row-Level Security, 44 Tabellen, 161 RLS-Policies und 36 Funktionen. (2.0.0)
- Sicherheits-Audit: Ownership/Rollen-Guards auf alle RPC-Funktionen, Rate-Limiting, XSS-Schutz via DOMPurify und gehärtete Input-Validierung. (2.0.0)
- Analytics: Wechsel von Firebase Analytics auf Umami — datenschutzfreundlich, cookie-frei, mit Core Web Vitals Monitoring. (2.0.0)
- Sentry-Upgrade: Aktualisierung auf die neueste Sentry-Version für verbessertes Fehler-Tracking. (2.0.0)
- Edge Functions: Alle serverseitigen Funktionen (E-Mail, Webhooks, Cron-Jobs) laufen neu als Supabase Edge Functions (Deno). (2.0.0)
- Code-Refactoring: Grosses Refactoring des gesamten Codes — Named Exports, TypeScript-Konvertierung, Sentry statt console.log, Clean-Code-Konventionen. (2.0.0)
- Hosting: Wechsel von Firebase Hosting auf Coolify (Self-Hosted auf Hetzner). 2 Umgebungen:  TEST / PROD. (2.0.0)
- Alle Referenzen zu Firebase entfernt (2.0.3)
- Sauberes Tracking der Unterseiten im Menüplan über Umami (2.0.2)
- Upgrade auf die neusten Stände: React 17 → 19, React Router 5 → 7, MUI Material v5 → v7, Firebase 10 → 12.9, CRA → Vite, Node.js 16 → 20 (2.0.0)

</details>

## Ältere Versionen
{: #aeltere-versionen }

<details markdown="block">
<summary>Versionen 1.0.0 bis 1.1.0 (März 2024 bis März 2026)</summary>

### 1.1.0 — 30.03.2026

**Fehlerbehebungen**

* Rezepte mit fix eingeplanten Portionen wurden in der Einkaufsliste unter gewissen Umständen nicht berücksichtigt. [#188](https://github.com/chuchipirat/chuchipirat/issues/188)

**Wartung**

Diverse technische Aktualisierungen für mehr Stabilität und Sicherheit.

<details markdown="block">
<summary>Technische Details</summary>

* Upgrade der Firebase-API auf Version 10.9.0. Der Wechsel erforderte einen kompletten Umbau der Kommunikation zwischen App und Datenbank. [#125](https://github.com/chuchipirat/chuchipirat/issues/125)
* Einbau von [Sentry](https://sentry.io/) für ein vereinfachtes Fehler-Monitoring. [#183](https://github.com/chuchipirat/chuchipirat/issues/183)
* Upgrade auf Material-UI Version 5. [#126](https://github.com/chuchipirat/chuchipirat/issues/126)
* Wechsel auf Pragmatic Drag and Drop. [#186](https://github.com/chuchipirat/chuchipirat/issues/186)
* Upgrade auf Latest Release-Stände: [#185](https://github.com/chuchipirat/chuchipirat/issues/185)
  * React: **17 → 18.2 → 19.2.x**
  * React Router: **5 → 6 → 7**
  * MUI Material: **v5 → v6 → v7.3.8**
  * Firebase: **10 → 12.9**
  * Tooling: **CRA → Vite**

</details>

---

### 1.0.4 — 24.11.2024

**Fehlerbehebungen**

* Navigationsmenü: Beim Eintrag «Anlässe» war nur das Icon als Link klickbar. Der Link wurde auf das ganze Listenelement erweitert. [#153](https://github.com/chuchipirat/chuchipirat/issues/153)
* Rezepte: Wurde nachträglich die Menge eines Materials gelöscht, führte dies unter Umständen zu einem Fehler. [#155](https://github.com/chuchipirat/chuchipirat/issues/155)
* Profil: Das Profil konnte ohne Anzeigenamen gespeichert werden, was beim Erstellen einer Rezeptvariante zu einem Fehler führte. [#156](https://github.com/chuchipirat/chuchipirat/issues/156)
* Skalierung: Fehler bei der Skalierung von Zutaten mit einem Skalierungsfaktor ungleich 1. Die Formel wurde angepasst. [#161](https://github.com/chuchipirat/chuchipirat/issues/161)
* Menüplan: Fehler bei der Anzeige der Total Portionen im Dialog _Für wen planst du das Rezept ein?_, falls eine Einplanung geändert wird und eine Ernährungsgruppe vorausgewählt ist. [#167](https://github.com/chuchipirat/chuchipirat/issues/167)
* Einheitenumrechnung: Bei erfolgloser Umrechnung wird nun zusätzlich versucht, über verwandte Einheiten umzurechnen. [#164](https://github.com/chuchipirat/chuchipirat/issues/164)
* Einkaufsliste: Der Seitenumbruch beim Export führte unter gewissen Umständen zu leeren Seiten. [#166](https://github.com/chuchipirat/chuchipirat/issues/166)
* Registrierung: Einstellungen und Statistikdaten werden erst erzeugt, wenn die E-Mail-Adresse bestätigt wurde. [#172](https://github.com/chuchipirat/chuchipirat/issues/172)
* Rezeptvarianten: Alle Crew-Mitglieder können Rezeptvarianten ändern, nicht nur die Autor\*innen. [#175](https://github.com/chuchipirat/chuchipirat/issues/175)
* Menüplan: Beim Hinzufügen von Produkten wurde teilweise die falsche Einheit übernommen. [#178](https://github.com/chuchipirat/chuchipirat/issues/178)
* Bilder: Beim Hochladen von Bildern wird nun eine Sanduhr angezeigt, bis das Hochladen erfolgreich war. [#181](https://github.com/chuchipirat/chuchipirat/issues/181)

---

### 1.0.3 — 04.05.2024

**Neue Funktionen**

* Neuer Menüeintrag `Spenden` — damit kann jederzeit der Twint-Code aufgerufen werden.
* Möglichkeit, Systemmeldungen zu setzen (Admin-Bereich).
* Beim Erfassen eines neuen Produktes wird geprüft, ob es ähnlich klingende Produkte gibt. Eine Liste mit möglichen Übereinstimmungen wird angezeigt, um Doubletten zu vermeiden.

**Verbesserungen**

* Passwort-vergessen-Link wird nun bei Falscheingabe des Passwortes angezeigt.
* Möglichkeit, eine Notiz in einem Menü über das Kontextmenü zu löschen.
* Bei der Abmeldung wird das Navigationsmenü nicht mehr angezeigt.
* Auf dem Startbildschirm werden nun mehr Feed-Einträge angezeigt.
* Links in der Fusszeile öffnen sich in einem neuen Tab.

**Fehlerbehebungen**

* Fehler im Menüplan beim Hinzufügen von Produkten/Materialien behoben.

---

### 1.0.2 — 15.04.2024

**Verbesserungen**

* Erweiterung des klickbaren Bereichs im Navigationsmenü.

**Fehlerbehebungen**

* Menüplan: Fehler behoben, bei dem ein Produkt als `undefined` angezeigt wurde.
* Korrektur, um den Text eines Produktes in allen Objekten nachzuziehen.
* Korrektur, um die Quittung einer Spende zu generieren.
* Neues Korrekturprogramm, um falsch erfasste Materialien in Produkte umzuwandeln.
* Neues Korrekturprogramm, um doppelte Materialien zusammenzuführen.

---

### 1.0.1 — 27.03.2024

* Diverse Bugfixes und Layout-Anpassungen.

---

### 1.0.0 — 25.03.2024

* Bereitstellung der App — Go-live!

</details>

## Alle Versionen

| Version | Datum | Das Wichtigste |
|:--------|:------|:---------------|
| [2.1.2](#v2-1) | 08.12.2026 | Sicherheitsupdates |
| [2.1.1](#v2-1) | 07.12.2026 | Fehler bei Anlässen und gemeinsamen Listen behoben |
| [2.1.0](#v2-1) | 07.12.2026 | **Abrechnung** |
| [2.0.8](#v2-0) | 04.11.2026 | Fehler beim Erfassen von Rezepten behoben |
| [2.0.7](#v2-0) | 28.09.2026 | Meldungen bei Verbindungsproblemen |
| [2.0.6](#v2-0) | 20.09.2026 | **Schnellere Rezeptsuche** |
| [2.0.5](#v2-0) | 07.09.2026 | Fehlerbehebungen |
| [2.0.4](#v2-0) | 06.09.2026 | Verbindungshinweis, Fehlerbehebungen |
| [2.0.3](#v2-0) | 30.08.2026 | Fehlerbehebungen |
| [2.0.2](#v2-0) | 26.08.2026 | Newsletter abbestellen, Fehlerbehebungen |
| [2.0.0](#v2-0) | 21.08.2026 | **Neue Infrastruktur, Spenden, Anlass kopieren** |
| [1.1.0](#aeltere-versionen) | 30.03.2026 | Technische Erneuerung |
| [1.0.4](#aeltere-versionen) | 24.11.2024 | Fehlerbehebungen |
| [1.0.3](#aeltere-versionen) | 04.05.2024 | Systemmeldungen, Prüfung auf Doubletten |
| [1.0.2](#aeltere-versionen) | 15.04.2024 | Verbesserungen, Fehlerbehebungen |
| [1.0.1](#aeltere-versionen) | 27.03.2024 | Fehlerbehebungen |
| [1.0.0](#aeltere-versionen) | 25.03.2024 | **Go-live** |
