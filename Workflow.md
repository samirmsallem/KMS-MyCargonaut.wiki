# Issues anlegen

Beschreibung auf deutsch, kurzer Titel und passende Label vergeben.
Formatierung ist wichtig für die Lesbarkeit, passende Screenshots bei Bugs sind auch sehr hilfreich.
Die Issues kann man auch zur Diskussion nutzen falls auf dem Weg Fragen enstehen.


## Code

### Bugs
1. Fehler beschreiben
2. Reproduktion
3. Möglicher Fix oder zusätzliche Information falls vorhanden

### Features

1. Userstory
2. Technischere Beschreibung was zu tun ist
3. Implementationsvorschlag falls vorhanden

## Nocode

1. Userstory
2. Beschreibung was zu tun ist
3. Welche Dokumente etc werden benötigt

# Issues bearbeiten

## Code

1. Das Issue auswählen und sich als Asignee eintragen
2. Unter Development neue Branch anlegen, als source `development`-branch auswählen 
3. Lokal Änderungen durchführen 
4. Lokale Änderungen commiten und pushen, commit-Message bitte kurz und sinnvoll mit issue Nummmer und Bindestrich im Titel
   Mit `git commit --amend` kann man Änderungen auf den momentanen Commit hinzufügen man muss jedoch `git push -f` benutzen um es aufs Repo zu pushen
5. Warten bis Pipeline erfolgreich ist, wenn nicht fixen
6. Trage einen Reviewer ein
7. Beseitigen der Mängel und bei Schritt 5 weiter machen, neben dem Name des Reviewers ist ein Refresh-Button der ein erneutes Review auslöst
8. Wenn alle Mängel beseitigt sind auf `development`-branch mergen

## Nocode

Wie bei Code nur das falls keine Dokumente erzeugt werden die im Repo landen folgendes :

1. Das Issue auswählen und sich als Asignee eintragen
2. Arbeit erledigen
3. Um ein "Review" zu beantragen einen Kommentar verfassen mit Informationen wo und was getan wurde, mit @ gewünschten Reviewer taggen. Bsp : " @Artorin bitte reviewen"
4. Mängel beseitigen und erneutes Review anfordern 
5. Wenn der Reviewer zufrieden ist schreibt er das und das Issue kann vom Bearbeiter geschlossen werden

## Common-Conventions:

- Für jeden Issue sollte es **maximal einen** Branch geben (Zuordenbarkeit)
- Der Branchname muss dem Namen im Issue entsprechen (z.B Issue: User einfügen, Branch: user-einfuegen, feature-user-einfuegen, etc.)
