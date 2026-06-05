Diese Seite enthält alle Informationen zum Projekt, das uns im zweiten Semester beschäftigen wird.

# Schritt 4: Bestellungen verwalten

## Ziel

In der letzten Etappe habt ihr eine Funktion entwickelt, mit der Inventarwerte angepasst werden können.

In dieser neuen Etappe werdet ihr Funktionen entwickeln, um **Bestellungen zu verwalten**.

Die Bestellungen werden vom Lehrer bereitgestellt. Sie haben die Form einer **Liste von Listen**. Die Logik ist ähnlich wie bei den Inventarwerten.

```python
#Angaben von Lehrer
produkten = ['Candies', 'Drinks', 'Chips', 'Chocolate', 'News', 'Eletronic']
inventare = [5,6,7,8,9,10]
bestellungen = [[3,2,1,0,0,0],[0,0,0,5,0,0]] #2 Bestellungen werden bearbeitet
```
---

## Grundidee

Eine Bestellung enthält für jedes Produkt die Anzahl der Einheiten, die in die Bestellung aufgenommen werden sollen.

Die Bestellungen werden **eine nach der anderen** verarbeitet.

Dafür muss das Programm speichern, welche Bestellung zuletzt bearbeitet wurde. Dies kann zum Beispiel mit einer **globalen Variable** gemacht werden, die den aktuellen Index in der Bestellliste speichert.

Wenn der Benutzer auf **„Bestellung“** klickt, wird die nächste Bestellung geladen. Beachtet auch den Fall, wenn alle Bestellungen bereits verarbeitet wurden.

---

## Erwartetes Verhalten

### 1. Bestellung laden und anzeigen

Wenn der Benutzer auf **„Bestellung“** klickt:

* wird die nächste Bestellung geladen
* die Bestellung wird auf der Benutzeroberfläche angezeigt
* der Operator sieht für jedes Produkt, wie viele Einheiten in die Bestellung aufgenommen werden sollen

<img width="200" alt="image" src="https://github.com/user-attachments/assets/58519c0f-1e04-4197-93cc-d03a49e8eb8f" />


👉 Empfehlung:

Erstellt eine eigene Funktion, um die Bestellinformationen auf der Oberfläche anzuzeigen.

Ab diesem Punkt ist es auch sinnvoll, eine allgemeine Funktion (sieh das Beispiel unten) zu haben, mit der ihr Textinformationen auf die Benutzeroberfläche schreiben könnt.

---

### 2. Bestellung bearbeiten

Der Operator kann die Bestellung mit den roten und grünen Buttons bearbeiten.

Dabei gilt:

* Klick auf den **roten Button** → ein Produkt wird gepickt (-1)
* Klick auf den **grünen Button** → ein Produkt wird zurückgelegt (+1)
* Wenn ein Produkt gepickt wird, erscheint eine Informationszeile.

Ich empfehle euch, direkt mit den Daten zu arbeiten:

* Wenn ein Produkt gepickt wird, wird der Inventarwert reduziert
* Gleichzeitig wird die noch zu pickende Menge in der Bestellung reduziert

<img width="200" alt="image" src="https://github.com/user-attachments/assets/f7933a33-d33e-4b26-8c69-39153485f460" />

👉 Wichtig:

Speichert unbedingt den **ursprünglichen Zustand der Bestellung**. Dieser ursprüngliche Zustand wird später benötigt, um eine korrekte Zusammenfassung zu erstellen. Dafür müsst ihr mit einer **Kopie der Liste** arbeiten.

```python
neue_liste = originale_liste.copy()
```

---

### 3. Inventar berücksichtigen

Beim Bearbeiten einer Bestellung muss immer geprüft werden, ob genügend Inventar vorhanden ist. Verwendet if-else-Anweisungen mit den Inventarwerten und den Werten der Bestellung.

Wenn ein Kunde mehr Produkte bestellt, als im Lager vorhanden sind:

* können nicht alle Produkte geliefert werden
* die nicht gelieferten Produkte müssen im Bestellungsbericht sichtbar sein

---

### 4. Bestellung bestätigen

Wenn der Operator mit der Bestellung fertig ist und auf **„Bestätigung“** klickt:

* wird eine Zusammenfassung der Bestellung in der Konsole ausgegeben
* es wird angezeigt, wie viele Produkte bestellt wurden
* es wird angezeigt, wie viele Produkte tatsächlich geliefert wurden
* die Bestellung gilt als abgeschlossen
* die nächste Bestellung kann später geladen werden

<img width="200" alt="image" src="https://github.com/user-attachments/assets/e2149bc4-8fb0-4c96-9d45-8a44699d028f" />

Nach der Bestätigung muss die gesamte Benutzeroberfläche neu gezeichnet werden, weil sich die Inventarwerte verändert haben. Dasselbe Prinzip wie in Teil 3 der Inventarverwaltung. Die Funktion sollte deshalb wiederverwendet werden können.

---

## Aufgabe

Implementiert die Verwaltung von Bestellungen:

* Klick auf **„Bestellung“** lädt die nächste Bestellung
* die Bestellung wird auf der Benutzeroberfläche angezeigt
* der Operator bearbeitet die Bestellung mit den roten und grünen Buttons
* beim Picken wird das Inventar reduziert
* gleichzeitig wird die noch zu pickende Menge reduziert (muss nicht angezeigt werden)
* der ursprüngliche Zustand der Bestellung wird gespeichert
* Klick auf **„Bestätigung“** erstellt eine Zusammenfassung in der Konsole
* danach wird die Benutzeroberfläche mit den neuen Inventarwerten neu gezeichnet
* Das Zustandsdiagramm muss mit den neuen Funktionalitäten aktualisiert werden. Die Zustände, Übergänge und Abläufe müssen ebenfalls dokumentiert werden.
* Achtet darauf, die Zustandsübergänge korrekt zu kontrollieren. Es darf nicht möglich sein, vom Bestellungszustand direkt in den Inventarzustand zu wechseln – und umgekehrt.

---

## Tipps

* Verarbeitet immer nur **eine Bestellung auf einmal**
* Speichert den Index der aktuellen Bestellung
* Erstellt eine Kopie der Bestellung, bevor ihr sie verändert
* Achtet darauf, dass Inventarwerte nicht negativ werden
* Trennt die Logik klar:

  * Bestellung laden
  * Bestellung anzeigen
  * Bestellung bearbeiten
  * Bestellung bestätigen
  * Oberfläche aktualisieren

---

### Schreib Funktion

Diese Funktion ermöglicht es, Textinformationen in das Feld eines Produkts einzufügen.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/2493e6ab-6e57-4e40-bf67-acb5d183afae" />


```python
txt_line = [] #Enthält die Position des zuletzt geschriebenen Textes für jedes Produkt.

#Initialisiert txt_line mit 0 - Diese Funktion wird jedes Mal aufgerufen, wenn die Benutzeroberfläche gezeichnet wird.
def txt_line_init():
    global txt_line
    
    txt_line = []
    
    for i in produkten: #Produkten = Liste von Produkten
        txt_line.append(0)

#Der Text wird an einer bestimmten Position geschrieben.
def schreib_text(koordinaten, text, color="black"):
    x,y = koordinaten
    line = 12 #Abstand zwischen zwei Zeilen
    
    l_line = txt_line[aufstellung_position.index(koordinaten)]
    
    pencolor(color)
    
    text_y = y + aufstellung_grosse * 0.9 - l_line #aufstellung_grosse -> Es handelt sich um die Größe des Quadrats eines Produkts.
    
    goto(x+10, text_y) #Turtle Befehl
    
    if text_y > y:
        write(text)
    else:
        print("Der Text ragt über den Rand hinaus.")
        
    txt_line[aufstellung_position.index(koordinaten)] = l_line + line #Speichert die neue Position von Text

```

# Schritt 3 - Erste Funktionalität: Inventar aktualisieren (Deadline: 12.06.2026 inkl.)

## Ziel

In diesem Teil sollt ihr ein System entwickeln, mit dem ihr den Inventarwert der verschiedenen Produkte aktualisieren könnt.

In einem Kiosk oder Lager kommt es sehr häufig vor, dass Inventarwerte angepasst werden müssen, zum Beispiel:

- aufgrund von Diebstahl  
- wegen Fehlern bei der Eingabe  
- oder bei allgemeinen Korrekturen  

👉 Genau das ist das Ziel dieser Etappe.

Dazu verwendet ihr die Buttons, die ihr bereits in **Teil 1** erstellt habt.

---

## Zentrale Idee: Zustände (States)

In diesem Teil wird der Zustand des Programms **über das Menü gesteuert**.

### Verhalten

- Klick auf **„Inventar“** → Programm wechselt in den **Inventar-Zustand (State 1)**  
- Klick auf **„Bestätigung“** → Programm verlässt den Inventar-Zustand und kehrt zurück in den **Standardzustand (State 0)**  

### Bedeutung der Zustände

- **State 0 (Standardzustand):**
  - Es passiert nichts, wenn auf Buttons geklickt wird  
  - Optional: Es kann einfach die Klickposition in der Konsole ausgegeben werden (wie in Teil 2)  

- **State 1 (Inventar-Zustand):**
  - Änderungen am Inventar sind möglich  
  - Klick auf grüne/rote Buttons verändert die Werte  

👉 Wichtig:  
Nur im **Inventar-Zustand** dürfen Änderungen durchgeführt werden.

---

## Lernziele

Nach dieser Etappe sollt ihr:

- verstehen, wie ein **State** im Programm verwendet wird  
- den Zustand des Programms gezielt ändern können  
- erkennen, welches Produkt angeklickt wurde  
- den Inventarwert eines Produkts mit den Buttons verändern  
- eine Liste im Code aktualisieren  
- die Benutzeroberfläche neu zeichnen (wie in Teil 1)

---

## Was ihr bereits könnt

Dank **Teil 2** seid ihr bereits in der Lage:

- Mausklicks des Benutzers zu erkennen  
- festzustellen, ob auf **„Inventar“** geklickt wurde  
- festzustellen, ob ein **roter** oder **grüner Button** angeklickt wurde  
- zu erkennen, **welches Produkt** betroffen ist  

👉 Diese Informationen reichen aus, um nun die erste Funktionalität zu implementieren.

---

## Erwartetes Verhalten

### 1. In den Inventar-Zustand wechseln

Wenn der Benutzer auf den Menüpunkt **„Inventar“** klickt:

- wechselt das Programm in den Inventar-Zustand  

---

### 2. Inventar ändern

Nur wenn sich das Programm im Inventar-Zustand befindet, dürfen Änderungen vorgenommen werden.

Dann gilt:

- Klick auf den **grünen Button** → Inventar wird erhöht (+1)
- Klick auf den **roten Button** → Inventar wird reduziert (-1)

Sobald ihr erkannt habt, **welches Produkt** angeklickt wurde, könnt ihr den passenden Wert in der Inventarliste anpassen.

Dazu verwendet ihr die Listen-Techniken, die wir bereits im ersten Semester kennengelernt haben.

👉 Wichtig:  
Die Änderungen werden **nur in der Liste gespeichert**, die Benutzeroberfläche wird **noch nicht aktualisiert**.

---

### ⭐ Bonus (optional)

Als Zusatzaufgabe könnt ihr versuchen, die Änderungen **direkt sichtbar (live)** anzuzeigen.

Zum Beispiel:

- Anzeige eines Textes **unter dem Produkttitel**  
- Anzeige **unterhalb des aktuellen Inventarwerts**  
- Darstellung der letzten Änderung (z. B. „+1“ oder „-1“)  

👉 Ziel:

- Der Benutzer sieht sofort, welche Änderungen vorgenommen wurden  
- Die endgültige Aktualisierung erfolgt weiterhin erst bei **„Bestätigung“**

👉 Hinweis:

- Die Änderungen werden weiterhin in der Liste gespeichert  
- Die Live-Anzeige ist nur eine **zusätzliche visuelle Hilfe**

---

### 3. Bestätigung und Anzeige aktualisieren

Erst wenn der Benutzer auf **„Bestätigung“** klickt:

- werden alle Änderungen sichtbar  
- wird die Benutzeroberfläche vollständig neu gezeichnet  

Der Ablauf ist dann:

1. Mit `clear()` (Turtle Befehl) wird die aktuelle Anzeige gelöscht  
2. Die Benutzeroberfläche wird **neu gezeichnet**, wie in **Teil 1**, aber mit den **aktualisierten Inventarwerten**  
3. Mit `update()` (Turtle Befehl) wird das neue Bild von Turtle angezeigt  

👉 Wichtig:  

- Änderungen passieren zuerst **im Hintergrund (Liste)**  
- Die Anzeige wird **erst bei „Bestätigung“** aktualisiert  

---

## Wichtige Hinweise

- Änderungen am Inventar sind **nur im Inventar-Zustand** erlaubt  
- Außerhalb dieses Zustands dürfen Klicks auf die Produktbuttons **keine Änderung** auslösen  
- Die Daten in der Liste und die Anzeige müssen konsistent bleiben  
- Im Standardzustand kann optional weiterhin nur die Klickposition ausgegeben werden  

---

## Code

Der untenstehende Code zeigt euch, wie eine Liste aktualisiert werden kann.

👉 Verwendet dieses Beispiel als Grundlage und Inspiration für eure eigene Lösung.

```python
#Angaben von Lehrer
produkten = ['Candies', 'Drinks', 'Chips', 'Chocolate', 'News', 'Eletronic']
inventare = [5,6,7,8,9,10]

print(inventare) #alter Inventar

# Ich möchte den Inventarwert des Produkts 'Chips' um eine Einheit erhöhen.
#Ich beginne damit, den Index zu bestimmen, das heißt die Position von X in der entsprechenden Liste.
produkt_index = produkten.index('Chips') 

#Anschließend aktualisiere ich den Inventarwert an diesem Index in der Inventarliste.
inventare[produkt_index] = inventare[produkt_index] + 1

print(inventare) #neuer Inventar
```

# Schritt 2 (17.04.2026 Noch offen) - Interaktion mit der Benutzeroberfläche

In diesem Teil des Projekts werden wir lernen, wie wir mit der Benutzeroberfläche interagieren können, die wir im ersten Teil erstellt haben.

## Ziel

Das Hauptziel ist es, **Mausklicks zu erkennen**, insbesondere:

- die Position eines Mausklicks (x- und y-Koordinaten)
- zu verstehen, wo der Benutzer auf die Oberfläche klickt

Dies ist ein wichtiger Schritt, um unsere Anwendung interaktiv zu machen.

## Lernziele

Die Ziele dieser Etappe sind die folgenden:

Bei jedem Mausklick in der Benutzeroberfläche sollt ihr:

- erkennen, **ob der Klick auf einen roten Button** erfolgt ist  
- erkennen, **ob der Klick auf einen grünen Button** erfolgt ist  
- bestimmen, **zu welchem Produkt** der Klick gehört  
- erkennen, ob der Klick **auf einen Bereich des Menüs** erfolgt ist  

## Erwartetes Verhalten

Für jeden Klick soll das Programm:

- die entsprechende Information **in der Konsole ausgeben** (`print`)
- klar anzeigen, **was angeklickt wurde**

👉 Wichtig:  
Aktuell wird **noch keine Funktion ausgelöst** (z. B. kein Button-Verhalten). Dies wird erst im **Teil 3** des Projekts umgesetzt.

## Neue Konzepte

Um die Interaktion mit der Benutzeroberfläche zu ermöglichen, müssen zwei neue Konzepte eingeführt werden:

👉 Hinweis:  
Diese beiden Funktionen sind an das Objekt `sc` gebunden. `sc` entspricht dem Fenster, das wir zuvor erstellt haben. Schau dir das Beispiel im Code an.

### 1. Die Funktion `onClick`

Die Funktion `onClick` wird jedes Mal aufgerufen, wenn der Benutzer mit der Maus klickt.

Sie ermöglicht es uns:

- einen Mausklick zu **erkennen**
- die **Position des Klicks (x, y)** zu erhalten
- auf diesen Klick zu reagieren

👉 Diese Funktion ist zentral für die Interaktivität unserer Anwendung.

---

### 2. Die Funktion `mainLoop`

Die Funktion `mainLoop` sorgt dafür, dass unser Programm ständig läuft und auf Ereignisse wartet.

Sie:

- hält das Fenster offen  
- wartet auf Benutzeraktionen (z. B. Mausklicks)  
- ermöglicht es, dass `onClick` überhaupt ausgelöst werden kann  

👉 Ohne `mainLoop` würde das Programm sofort stoppen und keine Interaktion wäre möglich.

## Beispielcode

Der untenstehende Code kann als Beispiel verwendet werden.

- Er kann **direkt kopiert und eingefügt** werden  
- Er ist **vollständig funktionsfähig**  

👉 Nutzt diesen Code als Grundlage, um zu verstehen, wie die Klick-Erkennung funktioniert.

```python
from turtle import *

#Init
win_s = 600
tracer(0, 0)
penup()
hideturtle()
sc = Screen()
sc.setup(width=win_s+200, height=win_s+200)
sc.bgcolor("pink")

#------------------------
# Neuer Code

goto(-100,100)
pendown()
for i in range(4):
    fd(200)
    rt(90)
penup()

def fxn(x,y):  
    
    if(x > -100 and x < 100 and y > -100 and y < 100):
        print(x,y,end=" ")
        print("im Zentrum")
    else:
        print(x,y,end=" ")
        print("nicht im Zentrum")
    

sc.onclick(fxn)
sc.mainloop()

#------------------------

done()
```

<img width="356" height="215" alt="image" src="https://github.com/user-attachments/assets/e337d29c-b698-4518-9227-6a70f326501a" />


# Schritt 1 (20.03.2026) - Die Benutzeroberfläche

Der erste Schritt des Projekts wurde vereinfacht.

## Ziele

Mit dem untenstehenden Code solltet ihr in der Lage sein, folgende Ziele zu erreichen:

1. Kopiert den untenstehenden Code. Stellt sicher, dass er korrekt funktioniert.
1. Lies den Code aufmerksam durch und versuche, ihn zu verstehen.
1. Ziel ist es, den Code so zu verändern, dass das gleiche Ergebnis wie im Bild erreicht wird.
1. Das Raster muss dynamisch sein und sich an die Anzahl der Produkte anpassen (im aktuellen Code sind es 6 Produkte).
1. Fügt einen Titel sowie eine Menüleiste mit folgenden Einträgen hinzu: **Bestellung**, **Inventar**, **Bestätigung**.
1. Fügt einen grünen Button hinzu (ähnlich wie der rote Button).
1. Alle textuellen Informationen innerhalb der einzelnen Produktfelder müssen korrekt angezeigt werden.
1. Speichert die Koordinaten jedes Produkts in einer globalen Liste (siehe Code).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2c5e257d-ad00-40b0-94a0-92f3d110a5b2" />

## Die neuen zu berücksichtigenden Konzepte
- globale Variablen
- ein neuer Datentyp: Tupel
- neue Turtle‑Funktionen:
  - `turtle.tracer(0, 0)`
  - `turtle.goto(x, y)`
  - `turtle.setheading()`
  - `turtle.write(t)`
  - `turtle.done()`
- Listen miteinander verknüpfen, indem man denselben Index verwendet
- die Bedeutung von Koordinaten

## Den Code

```python
from turtle import *

#Init
win_s = 600
tracer(0, 0)
penup()
hideturtle()
sc = Screen()
sc.setup(width=win_s+200, height=win_s+200)
sc.bgcolor("pink")

#Angaben von Lehrer
produkten = ['Candies', 'Drinks', 'Chips', 'Chocolate', 'News', 'Eletronic']
inventare = [5,6,7,8,9,10]

#Global Variablen
aufstellung_position = []       #Enthält die Koordinaten für jedes Produkt.
aufstellung_grosse = 0          #Die Größe eines Platzhalters wird dynamisch berechnet.

def zeichne_aufstellung(x,y,size):
    goto(x,y)
    setheading(0)
    pencolor("black")
    pendown()
    for i in range(4):
        fd(size)
        lt(90)
    penup()


def zeichne_raster():
    square_size = 1
    global aufstellung_grosse
    global inventare

    aufstellung_grosse = win_s/square_size
    
    x_pos = int(0-win_s/2)
    y_pos = int(0-win_s/2)
    
    #Schreibe die Menüleiste
        
    #Schreibe den Titel
    
    #Zeichne den Platz für jedes Produkt
    for i in range(square_size):
        for j in range(square_size):
            if (x_pos,y_pos) not in aufstellung_position:
                aufstellung_position.append((x_pos,y_pos))
            zeichne_aufstellung(x_pos,y_pos,aufstellung_grosse)
            y_pos = y_pos + aufstellung_grosse
        x_pos = x_pos+aufstellung_grosse
        y_pos = int(0-win_s/2)
        
    #Für jedes vorhandene Produkt schreibe den Titel und den Inventarwert und zeichne die zwei Buttons in einem Platz
    i = 0
    title = produkten[i]
    x,y = aufstellung_position[i]
    print(x,y)
    
    #zeichne rot
    goto(x+aufstellung_grosse/3,y+40)
    pencolor("red")
    dot(25)
    
    #zeichne grun
    
    #title
    pencolor("black")
    goto(x+10,y+aufstellung_grosse-15)
    write(title, )
    
    #inventar 
    prod_inv = inventare[produkten.index(title)]
    goto(x+10,y+aufstellung_grosse-2*15)
    write("Total: " + str(prod_inv))
            
zeichne_raster()
done()
```
Wenn ihr den folgenden Code ausführt, solltet ihr das untenstehende Bild erhalten.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/8d1873bc-dc97-4da6-ad03-5e0938f2032c" />

# Projekt – Einführung

In diesem Projekt entwickeln Sie ein *Pick‑to‑Light*-System, wie es in großen Distributionszentren eingesetzt wird. Dabei handelt es sich um ein halbautomatisiertes System, das eine Bedienperson bei der effizienten Zusammenstellung von Bestellungen unterstützt.

![alt](https://github.com/user-attachments/assets/0f587c61-a78b-4957-a835-f6b236bb1208)

Das System zeigt der Bedienperson an, welche Produkte auszuwählen (*pick*) sind und in welcher Anzahl diese zu einer bestimmten Bestellung hinzugefügt werden müssen. Dieses System wird beispielsweise von Nespresso in seinem Distributionszentrum in Avenches eingesetzt, für den Fall, dass der zentrale Roboter ausfallen sollte.

Das Projekt wird in Python umgesetzt, unter Verwendung des Moduls **Turtle**, das im vorherigen Semester behandelt wurde, sowie unter Anwendung aller bisher gelernten Konzepte. Falls notwendig, werden während des Projekts zusätzliche Inhalte eingeführt.

# Bewertung

Reihum werdet ihr euren Code präsentieren. Diese Präsentationen führen jeweils zu einer Bewertung.  
Die Schlussnote ergibt sich aus dem Durchschnitt aller erhaltenen Bewertungen.

> **Wichtig:** Für eine gute oder sehr gute Bewertung wird erwartet, dass ihr nicht nur funktionierenden Code vorzeigt, sondern auch zeigen könnt, dass ihr die Konzepte verstanden habt und euren Lösungsweg erklären könnt.

## Wichtige Bedingungen

Folgende Bedingungen müssen zwingend erfüllt sein:

- Alle Gruppenmitglieder müssen den gesamten produzierten Code verstehen und erklären können.
- Der Code muss lauffähig sein, d. h. er darf keine schwerwiegenden Fehler enthalten und muss ohne Probleme ausgeführt werden können.
- Der Code muss sauber und gut lesbar sein. Beispielsweise sollen Variablen- und Funktionsnamen sinnvoll und verständlich gewählt werden.
- Die im jeweiligen Modul definierten Ziele müssen erreicht werden.
- Rückmeldungen und Korrekturen des Lehrers aus früheren Präsentationen müssen sichtbar berücksichtigt und umgesetzt werden.

## Referenz

Als Orientierung für einen sauberen Programmierstil kann folgender Leitfaden verwendet werden:

🔗 https://docs.software-challenge.de/entwicklung/python/python-programmierstil

## Bewertungsraster – Projekt Python

Dieses Bewertungsraster dient als Richtlinie.

| Kriterium | Excellent | Gut | Genügend | Ungenügend |
|-----------|-----------|-----|----------|------------|
| **Fachliches Verständnis & Präsentation** | Alle Gruppenmitglieder erklären den gesamten Code sicher, klar und strukturiert. Konzepte und Lösungswege werden korrekt begründet. Fragen werden selbstständig beantwortet. | Der Code wird grösstenteils sicher erklärt. Kleinere Unsicherheiten sind vorhanden. | Grundlegende Teile werden verstanden, Erklärungen sind teilweise unklar oder lückenhaft. | Wesentliche Teile des Codes werden nicht verstanden oder falsch erklärt. |
| **Funktionalität des Codes** | Der Code läuft fehlerfrei und erfüllt alle Anforderungen vollständig. | Der Code funktioniert weitgehend, kleinere Fehler beeinträchtigen das Resultat kaum. | Der Code funktioniert teilweise, enthält jedoch mehrere Fehler. | Der Code ist nicht lauffähig oder erfüllt die Anforderungen nicht. |
| **Codequalität & Struktur** | Sehr gut strukturierter Code, sinnvolle Variablen- und Funktionsnamen, saubere Einrückung, logische Aufteilung in Funktionen, hohe Lesbarkeit. | Insgesamt übersichtlich, kleinere Schwächen in Struktur oder Benennung. | Verständlich, aber unübersichtlich oder inkonsequent strukturiert. | Schwer lesbar, schlechte Struktur, unklare oder ungeeignete Benennungen. |
| **Zielerreichung & Umsetzung von Feedback** | Alle Modulziele vollständig erreicht. Feedback wurde konsequent und sichtbar umgesetzt. | Ziele grösstenteils erreicht. Feedback weitgehend berücksichtigt. | Teilziele erreicht. Feedback nur teilweise umgesetzt. | Ziele nicht erreicht. Feedback nicht berücksichtigt. |

## Gesamtbewertung

Die Schlussnote ergibt sich aus der Gesamteinschätzung aller Kriterien:

- **Excellent**
- **Gut**
- **Genügend**
- **Ungenügend**
- **Nicht beurteilbar**

# Ablauf 

Das Projekt besteht **aus sechs verschiedenen, aufeinander abgestimmten Modulen**. Zu jedem Modul erhaltet ihr eine Einführung sowie ergänzende theoretische Grundlagen. Die gesamte Dokumentation wird an dieser Stelle zur Verfügung gestellt. 

Jedes Modul muss **bis zu einem festgelegten Termin abgeschlossen werden**. Die entsprechenden Termine werden euch im Verlauf des Projekts bekannt gegeben. Je nach Komplexität des Moduls stehen euch eine bestimmte Anzahl von Unterrichtslektionen zur Verfügung, um daran zu arbeiten. Es ist jedoch wichtig, dass die definierten Ziele bis zu den vorgegebenen Terminen erreicht werden. 

Reihum werdet ihr außerdem den aktuellen Stand eures Projekts präsentieren. Weitere Informationen dazu findet ihr im Abschnitt Bewertung.

# Voraussetzungen

Es ist wichtig, dass ihr die grundlegenden Konzepte beherrscht, die wir im Herbstsemester behandelt haben, insbesondere:

* das Modul „turtle“ - [CheatSheet](https://eduzh.sharepoint.com/:b:/r/teams/2080AAD-365-M-COU-EBI2080-M25Inf002/Freigegebene%20Dokumente/General/python/[Turtle-Graphics-Cheat-Sheet.pdf](https://eduzh.sharepoint.com/:b:/r/teams/2080AAD-365-M-COU-EBI2080-M25Inf002/Freigegebene%20Dokumente/General/python/Turtle-Graphics-Cheat-Sheet.pdf?csf=1&web=1&e=i1sEbW)?csf=1&web=1&e=i1sEbW)
* Schleifen
* Funktionen
* Variablen
* Bedingungen (if / else)
* den Umgang mit Listen

Ihr solltet in der Lage sein, die meisten Übungen aus dem Unterricht mit mehr oder weniger Leichtigkeit zu lösen. Falls das nicht der Fall ist, empfehle ich euch, diese Konzepte noch einmal zu wiederholen. Nutzt dazu die untenstehenden Referenzen sowie die vielen Übungen, die euch während des Semesters zur Verfügung gestellt wurden.

* https://www.w3schools.com/python/default.asp (Englisch)
* https://www.python-kurs.eu/python3_entstehung_python.php (Deutsch)

Die Liste der Hausaufgaben ist hier verfügbar.

* https://github.com/lsauthie/ksl_3/wiki/Aufgaben