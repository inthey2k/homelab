# Wichtige Tasten-Kommandos zur Bedienung
Die im Header-Bereich verfügbaren Kommandos variieren je nach Auswahl der angezeigten Ressource.

> Anmerkung: k9s lässt sich übrigens mit den bekannten vi-Keybindings bedienen. Man kann also mit h, j, k und l in den 
> Zeilen und Spalten navigieren.

## Doppelpunkt für k9s-Kommandos
Wie gesagt, kann man k9s ähnlich wie vi bedienen. Die Eingabe von `:` öffnet analog zur Suche ein
Eingabefeld zwischen Header und Tabelle. Dort kann man unter anderem eingeben, welche Ressource man in der Tabelle sehen
möchte. Verfügbar sind alle Ressourcen, die auch mit `kubectl` ansprechbar sind. Gebe ich dort bspw. 'deployment' ein, 
zeigt mir k9s statt der Pods die aktuellen Deployments.
> INFO: Man kann in dieser Eingabezeile übrigens vorgeschlagene Kommandos mit der Tab-Taste vervollständigen.

Die wichtigsten Kommandos an dieser Stelle:
- `:ctx` - Kontext wechseln
- `:pod` - Liste der Pods
- `:deploy` - Liste der Deployments
- `:service` - Liste der Services
- `:namespace` - Namespace wechseln
## Hilfe
Wenn man nicht weiter weiß, kann man jederzeit `?` eingeben, und eine Liste von Kommandos anzeigen lassen, die im 
gewählten Kontext verfügbar sind.
![Liste der Kommandos für Pods](../images/k9s-Commands-help.png)

---

[Kapitelübersicht](00%20-%20Index.md) · [Kursübersicht](../00%20-%20Kubernetes%20Course%20Notes.md)

[← Vorherige Lektion](01%20-%20%C3%9Cbersicht.md) · [Nächste Lektion →](03%20-%20Pods%20mit%20K9s.md)

## Verwandte Notizen

- [01b - Installation und Command Completion](../01%20-%20Kubernetes/01b%20-%20Installation%20und%20Command%20Completion.md)
