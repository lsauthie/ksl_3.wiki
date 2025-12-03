# Zusatz
Wenn Sie Zeit haben.
## Aufgabe Z.1
* Schreibe ein Programm, das mithilfe des Moduls turtle diese optische Illusion zeichnet. Du kannst perfekte Quadrate verwenden.
* Kannst du die Illusion sehen?
<img width="281" height="281" alt="image" src="https://github.com/user-attachments/assets/489bfbf3-5a8b-41c7-a2dc-8d30648ca675" />

```python
from turtle import *

speed(100)

def quadrat(seite):
    pendown()
    fillcolor("black")
    begin_fill()
    for i in range(4):
        fd(seite)
        rt(90)
    end_fill()
    penup()
    
space = 10
seite = 50
number = 6

for i in range(number):
    for j in range(number):
        quadrat(seite)
        fd(seite+space)
    bk((seite+space)*number)
    rt(90)
    fd(seite+space)
    lt(90)
```

## Aufgabe Z.2
* Schreibe ein Programm, das mithilfe des Moduls turtle diese optische Illusion zeichnet.
* Kannst du die Illusion sehen?
<img width="571" height="459" alt="image" src="https://github.com/user-attachments/assets/ed66f2b1-c929-4c86-9017-4a6838979ed2" />

```python
from turtle import *

speed(100)

def crown(size, number):
    color("gray")
    d = (ss/2 + size/2)*1.4
    for i in range(number):
        penup()
        fd(d)
        pendown()
        dot(size)
        penup()
        bk(d)
        rt(360/number)

ss = 30 #size small
sb = 100 #size big
sx = 20 #size super small

#left
color("orange")
dot(ss)

crown(sb, 5)

#right
fd(200)
color("orange")
dot(ss)

crown(sx, 8)
hideturtle()
```

## Aufgabe Z.3
* Überlege, wie du die bisher gelernten Konzepte anwenden kannst, um diese Uhr grafisch darzustellen.
* Mit dem folgenden Code können die Stunden, Minuten und Sekunden ausgelesen und in Variablen gespeichert werden.
<img width="713" height="168" alt="image" src="https://github.com/user-attachments/assets/c15cb2f4-7985-4887-aeb1-a4dc4a619b91" />

* Mit dem folgenden Code wird eine Endlosschleife erstellt, die sich alle fünf Sekunden wiederholt.
<img width="478" height="178" alt="image" src="https://github.com/user-attachments/assets/893e2a4c-802e-4a49-8a2c-8b6a11524327" />

```python
from datetime import datetime
from turtle import *

speed(0)
hideturtle()

while(True):
    import time
    now_s = datetime.now().second #0-59 seconds
    now_m = datetime.now().minute #0-59 minutes
    now_h = datetime.now().hour%12 #0-11 hours
    print("Stunde:", now_h, " Minute:", now_m, "Sekunde:", now_s )
    clear()
    
    pensize(3)
    color("black")
    circle(100)
    left(90)
    
    penup()
    fd(100)
    pendown()
    
    color("red")
    right(now_s * 6)
    fd(80)
    dot(20)
    back(80)
    left(now_s * 6)
    
    color("black")
    right(now_m * 6)
    fd(80)
    back(80)
    left(now_m * 6)
    pensize(6)
    right(now_h * 30)
    fd(40)
    back(40)
    left(now_h * 30)
    
    penup()
    back(100)
    pendown()
    
    right(90)
    time.sleep(5)
    

```

## Aufgabe Z.4
* Wenn du alle Aufgaben beendet hast, arbeite am Uhrenprojekt weiter (siehe Lektion 6). Entwickle eine Uhr, die die aktuelle Zeit in binärer Form darstellt. Für die Stunden gibt es 24 mögliche Werte, weshalb 5 Binärziffern erforderlich sind. Die aktiven Ziffern sollen gelb, die inaktiven grau angezeigt werden. Entsprechend verfährst du mit den Minuten und Sekunden.
* Du kannst die Darstellung nach Belieben anpassen, sofern die Uhrzeit auf logische Weise abgelesen werden kann und das Design einen eleganten Eindruck vermittelt.

```python
Noch keine Lösung
```
