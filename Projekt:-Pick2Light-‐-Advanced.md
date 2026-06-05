# Zusatzaufgabe für fortgeschrittene Schülerinnen und Schüler

## Bestellungen aus einem File

Für die fortgeschrittenen Gruppen schlage ich eine Erweiterung des Projekts vor.

Bisher werden die Bestellungen direkt im Code gespeichert. In einem nächsten Schritt könnt ihr versuchen, die Bestellungen aus einer Datei zu laden.

Später könnte dieselbe Technik sogar verwendet werden, um Bestellungen direkt aus dem Internet abzurufen.

## Bestellungen aus einer Datei laden

Der folgende Code zeigt euch, wie eine Liste von Bestellungen aus einer Datei geladen werden kann.

```python
import json

# Datei (data.txt) öffnen und den Inhalt lesen
with open("data.txt", "r") as f:
    inhalt = f.read()

# JSON-Text in ein Python-Dictionary umwandeln
bestellungen = json.loads(inhalt)

# Typ und Inhalt ausgeben
print(type(bestellungen))
print(bestellungen)
```

data.txt
```
{"cmd1": [3,2,1,0,0,0], "cmd2": [0,0,0,5,0,0]}
```
Geht davon aus, dass die Datei jedes Mal neu eingelesen wird, wenn eine Bestellung geladen wird. Die Datei kann dabei mehrere Bestellungen enthalten.

Ziel ist es, euren Code so anzupassen, dass die Bestellungen aus einer Datei geladen werden. Verwendet dafür eine Funktion, damit die Quelle der Informationen später einfach ausgetauscht werden kann.