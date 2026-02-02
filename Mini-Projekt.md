# Teil 3
Beginne damit, in den ersten Zeilen deines Programms eine Liste zu definieren.
Erstelle drei Funktionen:

**Die erste Funktion** soll es dir ermöglichen, einen Artikel zur Liste hinzuzufügen.
Wenn der Benutzer (1) auswählt, soll er eine Zutat eingeben können, die der Liste hinzugefügt wird.

**Die zweite Funktion** soll es dem Benutzer ermöglichen, die Liste mit dem Index jeder Zutat anzuzeigen.
Diese Funktion wird aufgerufen, wenn der Benutzer (2) auswählt.

**Die dritte Funktion** soll eine Zutat mithilfe des Indexes aus der Liste entfernen.
Der Benutzer muss daher zuerst die Zutaten in der Liste sehen (zweite Funktion) und anschliessend den Index der Zutat auswählen, die entfernt werden soll.

Nimm die notwendigen Änderungen vor, damit dein Programm funktionsfähig ist.

<!--
Du wirst feststellen, dass dieser Code den vom Benutzer eingegebenen Wert nicht überprüft, wenn ein Artikel entfernt wird – kannst du es verbessern?
```python
print("\n=== EINKAUFSLISTE ===")
print("1. Einen Artikel hinzufügen")
print("2. Liste anzeigen")
print("3. Einen Artikel löschen")
print("4. Beenden")

liste = ["butter", "brot"]

def show():
    print("------------")
    print("Liste anzeigen: ")
    for i in liste:
        print(liste.index(i), ": ", i)
    print("------------")
        
def add_item():
    print("------------")
    item = input("Welecher Artikel willst du hinzufügen: ")
    if item not in liste:
        liste.append(item)
    print("------------")
        
def remove_item():
    show()
    item_id = int(input("Welcher Artikel willst du wegnehmen: "))
    liste.remove(liste[item_id])
    print("Artikel ist weg")

while(True):
    wahl = input("Bitte wählen Sie eine Option: ")

    if wahl == "1":
        add_item()
    elif wahl == "2":
        show()
    elif wahl == "3":
        remove_item()
    elif wahl == "4":
        print("4. Beenden")
        break
    else:
        print("Option ist nicht valid")
```
-->

# Teil 2
Ändere den Code so, dass das Programm nur beendet wird, wenn die Option 4 ausgewählt wird. Ändere außerdem den Code so, dass der Benutzer informiert wird, wenn eine ungültige Option ausgewählt wurde, zum Beispiel die 5.

```python
print("\n=== EINKAUFSLISTE ===")
print("1. Einen Artikel hinzufügen")
print("2. Liste anzeigen")
print("3. Einen Artikel löschen")
print("4. Beenden")

while(True):
    wahl = input("Bitte wählen Sie eine Option: ")

    if wahl == "1":
        print("1. Einen Artikel hinzufügen")
    elif wahl == "2":
        print("2. Liste anzeigen")
    elif wahl == "3":
        print("3. Einen Artikel löschen")
    elif wahl == "4":
        print("4. Beenden")
        break
    else:
        print("Option ist nicht valid")
```

# Teil 1
Entwickeln Sie eine Funktion, mit der der Benutzer eine der folgenden Optionen auswählen kann:
<img width="300" alt="image" src="https://github.com/user-attachments/assets/32430e10-fccf-4a1d-8be6-6b71f7c548df" />

Beim Start des Programms müssen dem Benutzer diese Optionen (als Menü) angezeigt werden. Seine Auswahl muss dann mithilfe von if/else angezeigt werden.

```python
print("\n=== EINKAUFSLISTE ===")
print("1. Einen Artikel hinzufügen")
print("2. Liste anzeigen")
print("3. Einen Artikel löschen")
print("4. Beenden")

wahl = input("Bitte wählen Sie eine Option: ")

if wahl == "1":
    print("1. Einen Artikel hinzufügen")
elif wahl == "2":
    print("2. Liste anzeigen")
elif wahl == "3":
    print("3. Einen Artikel löschen")
elif wahl == "4":
    print("4. Beenden")
```








