# Lektion 3 - Schleifen (for _ in range(x):)
## Aufgabe 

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
## Aufgaben 2.4
Zusatzaufgaben ohne Lösungen.

<img width="984" height="250" alt="image" src="https://github.com/user-attachments/assets/0483d2f4-f024-4c49-b4b3-e21a64c14f97" />


# Lektion 1
Keine Aufgaben.


