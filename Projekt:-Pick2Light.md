Diese Seite enthält alle Informationen zum Projekt, das uns im zweiten Semester beschäftigen wird.

# Projekt – Schritt 1 (20.03.2026)

Der erste Schritt des Projekts wurde vereinfacht.

## Ziele

Mit dem untenstehenden Code solltet ihr in der Lage sein, folgende Ziele zu erreichen:

1. Kopiert den untenstehenden Code. Stellt sicher, dass er korrekt funktioniert.
2. Ziel ist es, den Code so zu verändern, dass das gleiche Ergebnis wie im Bild erreicht wird.
3. Das Raster muss dynamisch sein und sich an die Anzahl der Produkte anpassen (im aktuellen Code sind es 6 Produkte).
4. Fügt einen Titel sowie eine Menüleiste mit folgenden Einträgen hinzu: **Bestellung**, **Inventar**, **Bestätigung**.
5. Fügt einen grünen Button hinzu (ähnlich wie der rote Button).
6. Alle textuellen Informationen innerhalb der einzelnen Produktfelder müssen korrekt angezeigt werden.
7. Speichert die Koordinaten jedes Produkts in einer globalen Liste (siehe Code).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2c5e257d-ad00-40b0-94a0-92f3d110a5b2" />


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

# Projekt - Teil 1 (13.03.2026 inkl.)
In diesem ersten Teil erhalten Sie eine Liste von **Artikeln** sowie deren **Mengen** in Form einer Liste. Anschliessend müssen Sie die Benutzeroberfläche erstellen und die Anzeigen initialisieren, das heißt den Produktnamen sowie die verfügbaren Lagerbestände darstellen.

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

## Ziele:
- Zeichnen Sie einen Kiosk (ein Gitter) mit einem Platz pro Produkt – das Gitter hat eine Größe von 600x600. Die Felder des Gitters müssen quadratisch sein, d. h. 2x2, 3x3, 4x4 usw. Daher muss zuerst die Anzahl der Artikel überprüft und die passende Gittergröße berechnet werden, bevor es gezeichnet wird.
- Die Koordinaten jedes Feldes (Quadrats) müssen in einer globalen Liste gespeichert werden.
- Erstellen Sie eine Funktion, mit der textuelle Informationen zeilenweise in die Felder eingetragen werden können. Die aktuelle Zeile muss für ein gegebenes Feld gespeichert werden – dafür kann eine zweite globale Liste verwendet werden.
- Für jedes Feld soll der Titel, also der Produktname, hinzugefügt werden. Verwenden Sie dafür die oben erstellte Schreibfunktion.
- Für jeden Artikel soll der Anfangsbestand hinzugefügt werden. Nutzen Sie auch hierfür die Schreibfunktion.
- Erstellen Sie für jedes Feld einen roten (-) und einen grünen (+) Knopf.
- Nur existierende Artikel sollen ein Feld erhalten.
- Erstellen Sie die Menüleiste mit drei Texten: Bestellungen, Inventar, Bestätigen, unterhalb der Felder.

## Der folgende Code kann verwendet und angepasst werden.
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
products =      ['Candies', 'Drinks', 'Chips', 'Chocolate', 'News', 'Eletronic']
inventories =   [5,5,5,5,5]


def write_text():

def draw_square():

def draw_array():

        
draw_array()
done()
```
## Abbildung der Benutzeroberfläche
<img width="694" height="672" alt="image" src="https://github.com/user-attachments/assets/c2db30f9-61bf-43d0-801c-bf0ddfb21b45" />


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