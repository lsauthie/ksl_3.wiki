# Lektion 9 - Listen

## Aufgabe 9.1
Eine Liste ist von ihrem Design her iterierbar.
Erstelle eine Iteration mithilfe der Indizes der Liste, das heißt eine Schleife, die alle Elemente einer Liste über den Index auflistet.
Du kannst mit der folgenden Liste arbeiten.
```python
voegel = ["Spatz", "Amsel", "Adler", "Taube", "Eule", "Falke", "Kranich", "Storch", "Schwan", "Specht"]
```

<!--
```python
voegel = ["Spatz", "Amsel", "Adler", "Taube", "Eule", "Falke", "Kranich", "Storch", "Schwan", "Specht"]

for i in range(len(voegel)):
    print(voegel[i])
```
-->

## Aufgabe 9.2
Der Benutzer soll einen Vogelnamen eingeben können. Wenn dieser in der Liste 9.1 vorhanden ist, wird der Benutzer darüber informiert, dass dieser Vogel bekannt ist. Andernfalls soll der Vogel zur Liste hinzugefügt werden und die aktualisierte Liste wird dem Benutzer ausgegeben.

<!--
```python
voegel = ["Spatz", "Amsel", "Adler", "Taube", "Eule", "Falke", "Kranich", "Storch", "Schwan", "Specht"]

neue_name = input("Gib mir eine Vogel-Art: ")

if neue_name in voegel:
    print("Danke es existiert schon")
else:
    voegel.append(neue_name)
    print("Die Liste wurde aktualisiert")
    print(voegel)
```
-->

## Aufgabe 9.3
Erstelle ein Programm, das eine Liste mit allen Zahlen zwischen 0 und 1000 erzeugt, die weder Vielfache von 7 sind (verwende den Modulo-Operator „%“), noch die Ziffer 7 enthalten. Beachte, dass ein String eine Liste von Zeichen ist; du kannst daher das Zeichen „7“ und den Operator „in“ verwenden.

<!--
```python
zahlen = []

for i in range(1000):
    if not(i%7 == 0) and not('7' in str(i)):
        zahlen.append(i)
        
print(zahlen)
```
-->

## Aufgabe 9.4
Erstelle eine Funktion, die eine vom Benutzer eingegebene Binärzahl in eine Dezimalzahl umwandelt. Berücksichtige dabei, dass ein String (z. B. „100“) iterierbar ist. Du kannst daher eine Schleife verwenden, um alle Zeichen des Strings zu durchlaufen.

<!--
```python
bin_input = input("Was ist das Binär-Zahl: ")

exponent = len(bin_input)-1
summe = 0

for i in bin_input:
    summe += int(i) * 2**exponent
    exponent -= 1
    
print(summe)
```
-->

# Lektion 8 - Schleifen und Konditionen

## Aufgabe 8.1 
Erstelle eine Funktion, die es ermöglicht, eine quadratische Spirale von außen nach innen zu zeichnen. Die Anfangsgröße sowie die Verkleinerung sollen als Parameter übergeben werden. Sobald die Mindestgröße von 5 erreicht ist, wird das Programm beendet.

Ändere den Code so, dass die Anzahl der Seiten als Parameter angegeben wird.

```python
from turtle import *

def spiral(lange, verk):
    while(lange > 5):
        fd(lange)
        rt(90)
        lange -= verk

lange = int(input("was ist die Lange: "))
verkleinung = int(input("was ist die Verkleinung: "))
spiral(lange, verkleinung)
print("das spiel ist fertig")
```


## Aufgabe 8.2
Erstelle ein Programm, das für eine vom Benutzer eingegebene Quadratzahl die Quadratwurzel findet, ohne das Modul „math“ zu verwenden. Zum Beispiel: Wenn man 49 eingibt, testet das Programm alle Varianten von 1 bis 49 und stoppt, sobald die Lösung gefunden wurde.


```python
quadrat = int(input("was ist den quadrat: "))

for i in range(quadrat):
    print(i, end=" - ")
    
    if i*i == quadrat:
        print("Ja")
        break
    else:
        print("Nein")
```


## Aufgabe 8.3
Erstelle eine Funktion, die die Fibonacci-Reihe bis zum angegebenen Parameter ausgibt, zum Beispiel fib(6) = 1 1 2 3 5 8.


```python
def fib(n):

    n_2 = 1
    n_1 = 1

    #1,1,2,3,5,8 - 6 Iterationen
    
    index = 3
    fib = 1
    
    while(index <= n):
        fib = n_2 + n_1
        n_2 = n_1
        n_1 = fib
    
        index += 1
        
    print(n, ': ', fib)

fib(100)
```

## Aufgabe 8.4
Schreibe ein Programm, welches mittels einer while-Schleife Punkte zeichnet, die immer kleiner werden (siehe Bild). Verwende dazu eine Variable radius, welche fortlaufend verkleinert wird (z.B. in jedem Durchgang halbiert). Die Schleife soll erst dann beenden, wenn der Wert von radius kleiner als 1 ist. 
 
Hinweis: Der Befehl dot(durchmesser) zeichnet einen ausgefüllten Punkt mit dem angegebenen Durchmesser um den Ort, wo die Turtle steht. Überlege dir genau, wie du von einem Mittelpunkt zum nächsten kommen kannst. 

<img width="632" height="179" alt="image" src="https://github.com/user-attachments/assets/8ca2874f-bfbf-4eda-9aad-be3d17fc23e5" />

```python
from turtle import *

rad = int(input("was ist den Radius: "))
hideturtle()

while(rad >= 1):
    dot(rad)
    penup()
    fd(rad/2+rad*0.75/2)
    rad = rad*0.75 # -75%
```

## Aufgabe 8.5
Schreibe einen Befehl divisionMitRest(a, b). Dieser Befehl erhält als Eingabe zwei Zahlen a und b. Der Befehl soll den ganzzahligen Rest der Division a:b berechnen. Dabei steht dir nur die Operation Addition resp. Subtraktion zur Verfügung. 

Beispiel: divisionMitRest(19, 4) soll als Resultat den Rest 3 ausgeben. (19 : 4 gibt 4 Rest 3)  

Vorgehen: Benutze eine while-Schleife. In der Schleife subtrahierst du b von a solange dies möglich ist. Falls diese Subtraktion ein Resultat kleiner als Null ergibt, bist du zu weit gegangen. Gib den verbleibenden Rest mit dem print()-Befehl aus. 
 
Erweiterung: Kannst du mit wenig Erweiterungen auch das Resultat der ganzzahligen Division ausgeben? Zähle dazu einfach mit, wie viele Male eine Subtraktion möglich war.

```python
def divisionMitRest(a,b):
    c = 0
    
    while(a>=b):
        a = a-b
        c += 1 #gleich wie c = c+1
        
    print("Ganzzahl Division ist: ", c)
    print("Rest ist: ", a)
    
    
divisionMitRest(19, 4)
```

## Aufgabe 8.6
Verwende dein bisheriges Wissen, um Quadrate ineinander zu verschachteln. Definiere dazu zuerst einen Befehl quadrat(laenge), der dir ein Quadrat mit beliebiger Seitenlänge zeichnet. Benutze anschliessend eine while-Schleife, in welcher in jedem Durchgang ein Quadrat gezeichnet wird und sich die Turtle dann für das nächste, kleinere Quadrat ausrichtet. Die Quadrate sind jeweils um 45° verdreht, die Seitenlänge des nächsten Quadrats erhälst du, indem du durch 1.41 dividierst (genau: durch Wurzel 2 - warum ist das so?). Beende die Schleife, sobald die neue Seitenlänge zu klein ist, um sinnvoll gezeichnet zu werden.

`Warum ist das so => Pythagoras`

<img width="214" height="211" alt="image" src="https://github.com/user-attachments/assets/62c9d7f9-8107-486f-8db8-2ea5009b4a12" />

```python
from turtle import *
speed(100)
hideturtle()

def quadrat(lange):
    for i in range(4):
        fd(lange)
        rt(90)
        
lange = 300
while(lange>5):
    quadrat(lange)
    fd(lange/2)
    rt(45)
    lange = lange / 1.41
```

## Aufgabe 8.7

Schwierig: Schreibe eine Funktion istPrim(n), welche mit einer while-Schleife überprüft, ob n eine Primzahl ist. Du kannst dazu den Ganzzahl-Divisions-Operator // verwenden - er liefert dir das Resultat einer Division ohne Dezimalstellen resp. ohne den Rest: 13//4=3

```python
def prime(n):
    gefunden = 0
    
    for i in range(2,n):
        check = n/i - n//i
        if check == 0:
            gefunden = i
            break
        
    if gefunden == 0:
        print(str(number), " is prime")
    else:
        print(str(number), " can be devided by ", str(yes))

number = 7
prime(number)
```

# Lektion 7 - if / else

## Aufgabe 7.1
Entwickeln Sie einen Befehl quadrat(seite) zum Zeichnen von Quadraten. Der Befehl soll aber nur etwas zeichnen, wenn die Seitenlänge mindestens 40 ist.

```python
from turtle import *

def quadrat(seite):
    for i in range(4):
        fd(seite)
        rt(90)
        
seite = int(input("Was ist die Länge: "))

if seite >= 40:
    quadrat(seite)

print("Fertig")
```


## Aufgabe 7.2
Entwickeln Sie einen Befehl vielecke_sicher(anzahl, seite) zum Zeichnen von regelmässigen Vielecken mit wählbarer Anzahl Ecken und wählbarer Seitenlänge. Wenn Anzahl kleiner als 1 ist soll das Programm nichts tun. Wenn anzahl == 1 ist, soll das Programm "Nicht möglich" ausgeben. Wenn anzahl == 2 ist, soll das Programm "Nicht möglich" ausgeben. Wen anzahl >= 3 ist, das das Programm etwas zeichnen.

```python
from turtle import *

speed(100)

def vielecke_sicher(anzahl, seite):
    for i in range(anzahl):
        fd(seite)
        rt(360/anzahl)
        
seite = 100
anz = int(input("Wieviel Ecken: "))

if anz == 1:
    print("Nicht möglich")
elif anz == 2:
    print("Nicht möglich")
elif anz >= 3:
    vielecke_sicher(anz, seite)
else:
    print("Nichts tun")
    
print("Fertig")
```

## Aufgabe 7.3
Schreibe ein Programm für ein Würfelspiel, in dem der Benutzer eine Zahl zwischen 1 und 6 erraten soll. Verwende den untenstehenden Code, mit dem Python eine Zufallszahl zwischen 1 und 6 generieren kann. Das Programm soll den Benutzer darüber informieren, ob er gewonnen oder verloren hat.
<img width="200" alt="image" src="https://github.com/user-attachments/assets/46cafcae-0469-4929-95ea-29918f40a929" />

```python
import random

dice = random.randint(1,6)

wahl = int(input("Was ist dein Wahl: "))

if wahl == dice:
    print("Du hast gewonnen!")
elif wahl > 6 or wahl == 0:
    print("Kann nicht sein")
else:
    print("Verloren, das Ergebnis war: ", dice)
```

## Aufgabe 7.4
Erstelle ein Programm, das den Benutzer darüber informiert, ob eine Person – anhand ihres Vornamens – der Lehrer („Ludovic“), der Direktor („Andrea“) oder ein Schüler ist.
```python
name = input("Was ist deine Name: ")

if name == "Ludovic":
    print("Du bist der Lehrer")
elif name == "Andrea":
    print("Du bist der Rektor")
else:
    print("Du bist ein Student")
```

## Aufgabe 7.5
* Schreiben Sie ein Programm, mit dem festgestellt werden kann, ob eine Zahl zwischen 25 und 100 (einschliesslich) liegt.
* Schreib eine zweite Variant.
```python
zahl = int(input("Gib mir eine Zahl: "))

#Variant 1
if zahl < 25:
    print("Kleiner als 25")
elif zahl > 100:
    print("Gösser als 100")
else:
    print("Zwischen 25 und 100")
    
#Variant 2
if zahl >= 25:
    if zahl <= 100:
        print("Zwischen 25 und 100")
    else:
        print("Ausserhalb")
else:
    print("Ausserhalb")
    
#Variant 3
if zahl >= 25 and zahl <= 100:
    print("Zwischen 25 und 100")
else:
    print("Ausserhabl")
```

## Aufgabe 7.6
Entwickle ein Spiel, das drei Fragen mit zwei möglichen Antworten stellt. Das Programm zählt die Anzahl der richtigen Antworten in einer Variablen. Nach Beendigung des Spiels erhält der Spieler seine Punktzahl.
```python
punkt = 0

frage1 = input("Wo Leben Schweizer: [0] Schweiz oder [1] Frankreisch? ")

if int(frage1) == 0:
    punkt = punkt + 1
    
frage2 = input("Die Erde ist Flach: [0] ja oder [1] nein? ")

if int(frage2) == 1:
    punkt = punkt + 1
    
frage3 = input("Zürich hat mehr als 2*10^6 Einwohnern: [0] Richtig oder [1] Falsch? ")

if int(frage2) == 1:
    punkt = punkt + 1
    
print("Du hast so viel Punbten gemacht: ", punkt)
```

# Lektion 6 - Dynamische Variablen
## Aufgabe 6.1
Schreibe ein Programm, welches die ersten 16 Zahlen der Zweier-Exponentialreihe auf dem Bildschirm ausgibt: 2, 4, 8, 16, 32, 64, …

```python
a = 1
b = 1

for i in range(16):
    print(b, end=": ")
    print(a*a)
    a = a*2
    b = b+1
```

## Aufgabe 6.2
Benutze eine Schleife, um die ersten 20 Quadratzahlen (1,4,9,16, ...) auf dem Bildschirm auszugeben. Verwende dazu eine Variable welche ihren Wert jeweils um 1 erhöht. Berechne daraus dann in jedem Schleifendurchgang die entsprechende Quadratzahl und gib diese mit print() aus
```python
a = 1

for i in range(20):
    print(a, end=": ")
    print(a*a)
    a = a+1
```

## Aufgabe 6.3
* Die Anfangslänge beträgt 30; bei jeder Drehung wird die Länge um 30 erhöht.
* Verwende eine Schleife und einen Faktor der Schleifenvariablen als Länge.
* Beachte, dass range(1,20) auch geschrieben werden kann.
* Spiele mit anderen Formen.
<img width="543" height="167" alt="image" src="https://github.com/user-attachments/assets/b49e9d78-b8f5-47f6-a101-5a04a502fac8" />


```python
from turtle import *

speed(100)

#option 1
l = 30
for i in range(20):
    fd(l)
    rt(90)
    l = l + 30
    
#option 2
for i in range(1, 21):
    fd(i*30)
    rt(90)
```

## Aufgabe 6.4
* Erstelle ein Programm, welches die Summe 1+2+3+4+…+99+100 berechnet. Benutze hierzu eine Schleife und zwei Variablen: summe und summand. 
* Innerhalb der Schleife wird der summand jeweils um 1 erhöht und anschliessend die summe um den summand erhöht. Am Ende soll das korrekte Resulat 5050 resultieren. 
* Verbessere das Programm, sodass der Benutzer die maximale Zahl eingeben kann – im obigen Beispiel ist dies 100.
```python
a =  int(input("Was ist die Maximal Zahl: "))

#option 1
summe = 0
summand = 0

for i in range(a+1):
    summe = summe + summand
    summand = summand + 1
    
print(summe)

#option 2
summe = 0
for i in range(a+1):
    summe = summe + i
    
print(summe)
```

## Aufgabe 6.5
Schreibe ein Programm, das die ersten 100 Zahlen der Fibonacci-Folge ausgibt. (Die Fibonacci-Folge ist: 1, 1, 2, 3, 5, … wobei die nächste Zahl immer die Summe der beiden vorangegangenen Zahlen.
```python
n_2 = 1
n_1 = 1

#1,1,2,3,5,8 - 5 Iterationen

for i in range(3,101):
    n = n_2 + n_1
    n_2 = n_1
    n_1 = n
    print(i, end=": ")
    print(n)
```

# Lektion 5 - Variablen / input()
## Aufgabe 5.1
* Verwende diese neue Funktion, um die Werte von a und b im Pythagoras-Problem zu erfassen.
* Kopiere den Code, der zur Lösung des Pythagoras-Problems verwendet wird.
* Wahrscheinlich wirst du auf ein Typisierungsproblem stoßen; versuche, dieses Problem zu beheben.

```python
a = int(input("Gib eine Wert für a: "))
b = int(input("Gib eine Wert für b: "))

a_2 = a*a
b_2 = b*b

c_2 = a_2 + b_2

import math as m
c = m.sqrt(c_2)

print("Die Wert von c ist: ", end="")
print(str(c))
```

## Aufgabe 5.2
Erstelle eine Funktion, die es ermöglicht, den Satz des Pythagoras zu berechnen; die Definition sieht folgendermassen aus:
<img width="150" alt="image" src="https://github.com/user-attachments/assets/201035eb-4e0a-45be-bdca-9902a3bbcb30" />

```python
import math as m

def pythagoras(a,b):
    c = m.sqrt(a*a+b*b)
    print("Die Wert von c ist: ", end="")
    print(str(c))

a = int(input("Gib eine Wert für a: "))
b = int(input("Gib eine Wert für b: "))

pythagoras(a,b)
```

## Aufgabe 5.3
* Schreibe ein Programm, das den Benutzer auffordert, drei Zahlen einzugeben, und anschließend den Durchschnitt dieser Zahlen berechnet und ausgibt.
* Erstelle eine Funktion, die den Durchschnitt berechnet, und verwende sie im Programm.
* Das Ergebnis wird mit dem Befehl print() ausgegeben.
```python
def durchschnitt(a,b,c):
    print("Der Durchschnitt ist: ", end="")
    print(str((a+b+c)/3))

a = int(input("Gib eine Wert für a: "))
b = int(input("Gib eine Wert für b: "))
c = int(input("Gib eine Wert für c: "))

durchschnitt(a,b,c)
```

## Aufgabe 5.4
* Schreibe ein Programm mit dem Modul turtle, das den Benutzer auffordert, die Länge und die Breite einzugeben, und anschließend die entsprechende Figur zeichnet.
* Nutze den gegebenen Code zur Berechnung des Winkels x.
<img width="200" alt="image" src="https://github.com/user-attachments/assets/de3c7f65-6639-42e1-9c2a-f437e620a413" />

* Erweitere das Programm um einen Parameter, mit dem der Benutzer die Orientierung der Figur bestimmen kann – zum Beispiel 90 Grad, damit sie aufrecht steht.
* Ergänze dein Programm um eine print()-Anweisung, mit der die Fläche des Rechtecks berechnet und angezeigt wird.
<img width="402" height="367" alt="image" src="https://github.com/user-attachments/assets/3e3982bd-5ce9-461e-862d-82cc8fc894a5" />

```python
import math
from turtle import *

speed(100)

def pyt(a,b,pos=0):
    c = math.sqrt(a*a+b*b)
    print(c)
    print(a)
    print(b)
    x = math.degrees(math.asin(a/c))
    print(x)
    
    setheading(270+pos)
    fillcolor("orange")
    begin_fill()
    
    fd(a)
    lt(90)
    fd(b)
    lt(180-x)
    fd(c)
    end_fill()
    
    setheading(pos)
    fillcolor("yellow")
    begin_fill()
    fd(b)
    rt(90)
    fd(a)
    rt(180-90+x)
    fd(c)
    end_fill()
    
a = int(input("Gib eine Wert für a: "))
b = int(input("Gib eine Wert für b: "))
w = int(input("Was ist die Orientierung: "))
pyt(a,b,w)
print(a*b)
```

# Lektion 4 - Befehle
## Aufgabe 4.1
Definiere zwei Befehle dreieck() und viereck() und verwende diese, um folgendes Haus zu zeichnen.
<img width="190" height="311" alt="image" src="https://github.com/user-attachments/assets/bbb8e389-4e43-46bb-b386-e2d4e119652f" />

```python
from turtle import *

speed(100)

def dreieck():
    for i in range(3):
        fd(100)
        lt(120)
        
def viereck():
    for i in range(4):
        fd(100)
        rt(90)

dreieck()
viereck()
```
## Aufgabe 4.2
Definiere einen Befehl sechseck() und benutze ihn, um folgendes Muster zu zeichnen:
<img width="355" height="311" alt="image" src="https://github.com/user-attachments/assets/09b151bb-efc6-423b-9099-3923ec922aa7" />

```python
from turtle import *

speed(100)

def sechseck():
    for i in range(6):
        fd(100)
        rt(360/6)
        
for i in range(6):
    sechseck()
    fd(200)
    rt(360/6)
```
## Aufgabe 4.3
Definiere einen Befehl quadrat(seite) und benutze diesen Befehl innerhalb einer Schleife, um mehrere Quadrate zu zeichnen. Nach jedem Quadrat soll sich die Turtle um einen kleinen Winkel drehen bevor das nächste Quadrat gezeichnet wird. Du kannst auch mehrere Schleifen nacheinander ausführen und dazwischen die Farbe ändern - sei kreativ!
<img width="1029" height="370" alt="image" src="https://github.com/user-attachments/assets/18e218e7-985f-4446-92fb-f74d7afd1fb3" />

```python
from turtle import *

speed(100)

def quadrat(seite):
    for i in range(4):
        fd(seite)
        rt(90)
        
for i in range(10):
    quadrat(100)
    rt(360/10)
    
color("red")
rt(25)

for i in range(10):
    quadrat(50)
    rt(360/10)
```
## Aufgabe 4.4
Definiere einen Befehl rechteck(grundseite), mit dem die Turtle ein Rechteck zeichnet, das doppelt so hoch wie breit ist.
```python
from turtle import *

speed(100)

def rechteck(seite):
    for i in range(2):
        fd(seite)
        rt(90)
        fd(seite/2)
        rt(90)
        
rechteck(100)
```
## Aufgabe 4.5
1. Definiere einen Befehl quadrat(seite, farbe)und benutze diesen Befehl, um eine Zeile eines Schachbretts zu zeichnen. Beachte: Beim Aufruf des Befehls gibst du für die Farbe einen Text in Anführungszeichen an, z.B. quadrat(20, "black").
2. Freiwillig und schwierig! Kannst du dein Programm so ergänzen, dass ein ganzes Schachbrett (8x8 Quadrate) zeichnet?

```python
from turtle import *

speed(100)

def quadrat(seite, color="black"):
    fillcolor(color)
    begin_fill()
    for i in range(4):
        fd(seite)
        rt(90)
    end_fill()

def reihe(color1, color2):
    for i in range(4):
        quadrat(20, color1)
        fd(20)
        quadrat(20, color2)
        fd(20)
    bk(8*20)

for i in range(4):
    reihe("black", "white")
    rt(90)
    fd(20)
    lt(90)
    reihe("white", "black")
    rt(90)
    fd(20)
    lt(90)
    
lt(90)
fd(8*20)
rt(90)
```
## Aufgabe 4.6
Verwende deine Lösung aus Aufgabe 1, um einen neuen Befehl haus() zu erstellen, und zeichne damit ein kleines Dorf:
<img width="1028" height="353" alt="image" src="https://github.com/user-attachments/assets/9b2b1210-afce-4e77-a9c0-5061f4f386a8" />

```python
from turtle import *

speed(100)

def dreieck():
    for i in range(3):
        fd(100)
        lt(120)
        
def viereck():
    for i in range(4):
        fd(100)
        rt(90)

for i in range(5):
    dreieck()
    viereck()
    penup()
    fd(150)
    pendown()
```
## Aufgabe 4.7
Erstelle einen Befehl quadrat(farbe), welcher ein Quadrat mit Seitenlänge 50 in der gewünschten Farbe zeichnet. Zeichne damit verschiedenfarbige Tetris-Blöcke:
<img width="942" height="225" alt="image" src="https://github.com/user-attachments/assets/64fc6a67-e605-4a72-9c85-8981aae38164" />

```python
from turtle import *

speed(100)

def quadrat(seite, c="black"):
    color(c)
    for i in range(4):
        fd(seite)
        rt(90)


for i in range(3):
    quadrat(20, "pink")
    fd(20)
bk(20)

rt(90)
fd(20)
lt(90)

quadrat(20, "pink")
```

# Lektion 3 - Schleifen
## Aufgabe 3.1
Zeichne einen Stern mit 6 Strahlen.
<img width="139" height="138" alt="image" src="https://github.com/user-attachments/assets/9ae78af1-d1be-4c33-9729-5ac20240a365" />

```python
from turtle import *

speed(100)
color("orange")

for i in range(6):
    fd(200)
    bk(200)
    rt(60)
```

## Aufgabe 3.2
Zeichne eine Treppe mit 5 Stufen und einem Podest oben und unten.
<img width="321" height="113" alt="image" src="https://github.com/user-attachments/assets/3e7c43f3-4c5c-4101-8bf3-ffe5577ce1b4" />

```python
from turtle import *

speed(100)
color("blue")

fd(200)
for i in range(5):
    lt(90)
    fd(30)
    rt(90)
    fd(30)
fd(200)
```

## Aufgabe 3.3
Zeichne eine Perlenkette, die aus 18 Perlen besteht.
<img width="206" height="188" alt="image" src="https://github.com/user-attachments/assets/b6ac7397-41c6-4b7e-8cf4-c12014d8df71" />

```python
from turtle import *

speed(100)
color("blue")

for i in range(18):
    circle(200, 360/18)
    dot(30)
```

## Aufgabe 3.4
Zeichne eine Blume mit 6 Blättern. Überlege dir, was vor und was nach der Schleife gezeichnet werden muss.
<img width="102" height="196" alt="image" src="https://github.com/user-attachments/assets/698864d7-2d30-45d3-a3f9-5d436d1f34d3" />

```python
from turtle import *

setheading(30)

#Teil 1 - Blättern
for i in range(6):
    penup()
    fd(100)
    pendown()
    dot(100, "blue")
    right(60)

#Teil 2 - Center
penup()
right(60)
fd(100)
pendown()
dot(200, "yellow")

#Teil 3 - Stiel
penup()
right(60)
fd(160)
pendown()
color("green")
width(20)
fd(200)
```

## Aufgabe 3.5
Zeichne ein regelmässig Neun-Eck. Ändere anschliessend das Programm so ab, dass du ein regelmässiges Sechseck erhältst. Kannst du ein beliebiges n-Eck zeichnen. 

```python
from turtle import *

for i in range(9):
    fd(100)
    rt(360/9)
```

## Aufgabe 3.6
Zeichne diese Schneeflocke mit 20 Zeilen oder weniger. (Die Winkel sind alles 60 Grad Winkel oder Vielfache davon, die Schneeflocke ist 200 Pixeln breit, 60 Pixeln bis zur ersten Verzweigung, dann 25 Pixels bis zur zweiten Verzweigung und dann 15 bis zur Spitze. Der Befehl back(zahl) könnte hier nützlich sein.)
<img width="232" height="208" alt="image" src="https://github.com/user-attachments/assets/059ebdd3-f57d-4628-862b-65ba01fe6938" />

```python
from turtle import *

speed(100)
color("green")

for i in range(6):
    fd(60)
    
    lt(60)
    for j in range(3):
        fd(25)
        
        lt(60)
        for x in range(3):
            fd(15)
            bk(15)
            rt(60)
        lt(120)
        
        bk(25)
        rt(60)
    lt(120)
    bk(60)
    rt(60)
```


# Lektion 2 - turtle basics
## Aufgabe 2.1
1. Zeichne mit der Turtle ein Quadrat mit der Seitenlänge 200 Pixeln.
2. Zeichne mit der Turtle ein Rechteck mit Längen deiner Wahl.
3. Zeichne mit der Turtle ein regelmässiges Fünfeck (Pentagon) mit der Seitenlänge von
150 Pixeln.
4. Zeichne mit der Turtle zwei Quadrate ineinander wie in der folgenden Abbildung.
Du kannst die Länge des einen Quadrats frei wählen. Mit Pythagoras kannst du dir
dann die notwendige Länge des anderen Quadrats berechnen.
5. Das Haus des Nikolaus ist ein beliebtes Zeichenspiel bei Kindern. Dabei soll die Figur
in einem Zug – ohne Absetzen des Stifts – gezeichnet werden. Zeichne mit der
Turtle das Haus des Nikolaus. Verwende eine Seitenlänge von 120 Pixeln und nimm
an, dass der Dachgiebel einen rechten Winkel macht.
6. Zusatzaufgabe für Schnelle: Zeichne mit der Turtle eine Schneeflocke.
<img width="193" height="190" alt="image" src="https://github.com/user-attachments/assets/e2e025bb-ff26-4f00-bf5d-1936f8feb15f" />
<img width="183" height="269" alt="image" src="https://github.com/user-attachments/assets/73003dec-1b2d-4641-a929-33dd5ab50b5f" />
<img width="190" height="178" alt="image" src="https://github.com/user-attachments/assets/d12bafdd-c5c4-4d3f-98d7-a28706ebe279" />

```python
from turtle import *

speed(200)
penup()
bk(600)
pendown()

#1
fd(200)
rt(90)
fd(200)
rt(90)
fd(200)
rt(90)
fd(200)
rt(90)

#2
penup()
fd(250)
pendown()

rt(90)
fd(200)
lt(90)
fd(200)
lt(180-45)
fd(282.843)

#3
rt(45+90)
penup()
fd(250)
pendown()

fd(150)
rt(360/5)
fd(150)
rt(360/5)
fd(150)
rt(360/5)
fd(150)
rt(360/5)
fd(150)
rt(360/5)

#4
penup()
fd(250)
pendown()

fd(200)
rt(90)
fd(200)
rt(90)
fd(200)
rt(90)
fd(200)
rt(90)

fd(100)
rt(45)
fd(141.421)
rt(45+45)
fd(141.421)
rt(45+45)
fd(141.421)
rt(45+45)
fd(141.421)
rt(45)

#5
penup()
fd(250)
pendown()

fd(120)
rt(90)
fd(120)
rt(90)
fd(120)
rt(90)
fd(120)
rt(90)

lt(45)
fd(84.8528)
rt(90)
fd(84.8528)
rt(45+45)
fd(169.705)
rt(180-45)
fd(120)
rt(180-45)
fd(169.705)
```
## Aufgabe 2.2
Probiere mal das Haus hier zu zeichnen.
<img width="202" height="330" alt="image" src="https://github.com/user-attachments/assets/5c2fd947-c309-45c3-aff9-34c8644ce5df" />

```python
import turtle as t

t.forward(100)
t.right(90)
t.forward(100)
t.right(90)
t.forward(100)
t.right(90)
t.forward(100)
# Dach
t.color("red")
t.right(30)
t.forward(100)
t.right(120)
t.forward(100)
t.color("black")
#Tür
t.right(30)
t.forward(100)
t.right(90)
t.forward(45)
t.right(90)
t.width(20)
t.penup()
t.forward(10) #width/2 um am Rand zu sein
t.pendown()
t.color("red")
t.forward(30)
```
## Aufgabe 2.3
Probiere mal den Stern hier zu zeichnen.
<img width="416" height="420" alt="image" src="https://github.com/user-attachments/assets/005d6f89-d34a-4eac-bc3a-8711ca3120bb" />

```python
import turtle as t
t.fillcolor("yellow")
t.begin_fill()
t.forward(79)
t.right(36)
t.forward(79)
t.left(108)
t.forward(79)
t.right(36)
t.forward(79)
t.left(108)
t.forward(79)
t.right(36)
t.forward(79)
t.left(108)
t.forward(79)
t.right(36)
t.forward(79)
t.left(108)
t.forward(79)
t.end_fill()
```
## Aufgabe 2.4
Zusatzaufgaben ohne Lösungen.

<img width="984" height="250" alt="image" src="https://github.com/user-attachments/assets/0483d2f4-f024-4c49-b4b3-e21a64c14f97" />


# Lektion 1
Keine Aufgaben.


