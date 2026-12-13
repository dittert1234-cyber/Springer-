# Springer-Zeit – Schichtdashboard

Eine einfache mobile Web-App zur Erfassung von Springer-Zeiten, Maschinenstillständen, Arbeitsplatzwechseln und Pausenübergaben.

## In GitHub Pages veröffentlichen

1. Erstelle auf GitHub ein Repository, z. B. `springer-zeit`.
2. Lade `index.html` und `README.md` in das Repository hoch.
3. Öffne **Settings → Pages**.
4. Bei **Build and deployment** `Deploy from a branch` wählen.
5. Als Branch `main` und Ordner `/ (root)` auswählen und speichern.
6. Nach der Veröffentlichung erreichst du die App über die angezeigte Pages-Adresse.

## Funktionen

- Schichtstart mit Datum, Schicht und Springer-Kürzel
- Maschinenstillstände je Maschinenbereich mit unabhängigen, parallelen Stoppuhren
- Pausenübergabe: Mitarbeiter und Maschine wählen, Start beim „In Pause schicken“, Ende bei „Zurückmelden“
- Arbeitsplatzwechsel mit Start und Stopp
- Live-Dashboard und Schichtauswertung mit Summen und Durchschnittszeiten
- CSV-Export sowie Druck/PDF der Schichtauswertung
- Speicherung im Browser auf dem jeweiligen Gerät

## Hinweis zur Speicherung

Die Daten werden im Browser lokal gespeichert (`localStorage`). Sie werden **nicht automatisch zwischen iPhone und PC synchronisiert**. Beim Löschen der Browserdaten können gespeicherte Schichtdaten verloren gehen. CSV regelmäßig exportieren und sichern.

## Nutzung

1. Schicht starten.
2. Maschinenstillstände, Pausenübergaben und Arbeitsplatzwechsel über die jeweiligen Bereiche erfassen.
3. Am Schichtende alle laufenden Zeitmessungen stoppen.
4. **Schicht abschließen & Auswertung** drücken oder CSV exportieren.
