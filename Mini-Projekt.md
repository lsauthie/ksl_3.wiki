# Teil 1
Entwickeln Sie eine Funktion, mit der der Benutzer eine der folgenden Optionen auswählen kann:
<img width="300" alt="image" src="https://github.com/user-attachments/assets/32430e10-fccf-4a1d-8be6-6b71f7c548df" />

Beim Start des Programms müssen dem Benutzer diese Optionen (als Menü) angezeigt werden. Seine Auswahl muss dann mithilfe von if/else angezeigt werden.

```python
def main():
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
        artikel_loeschen(einkaufsliste)
    elif wahl == "4":
        print("3. Einen Artikel löschen")
    else:
        print("4. Beenden")

main()
```








