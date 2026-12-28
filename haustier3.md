# Mein digitales Haustier – Teil 3

## Dein Haustier bekommt Hunger
Schlafen allein reicht deinem Haustier nicht. Es braucht auch regelmäßig etwas zu essen.

Je länger dein Haustier nichts gegessen hat, desto hungriger wird es.

Aber wie kann sich der micro:bit merken, wie hungrig dein Haustier gerade ist?

## Der micro:bit kann sich etwas merken
Stell dir vor, der micro:bit hat einen kleinen Merkzettel.

Oben auf dem Merkzettel steht „Hunger“. Darunter notiert der micro:bit eine Zahl, die angibt, wie hungrig dein Haustier gerade ist.

Wird dein Haustier hungriger, radiert der micro:bit die alte Zahl aus und schreibt eine größere Zahl auf. 
Fütterst du dein Haustier, schreibt er eine kleinere Zahl auf.

## Der micro:bit kann sich etwas merken
Der micro:bit kann jederzeit auf dem Merkzettel nachschauen, wie hungrig dein Haustier gerade ist.

Beim Programmieren nennt man einen solchen Speicher für einen Wert eine **Variable**.

Eine Variable hat einen Namen und speichert einen Wert. 
Der Name bleibt gleich, aber der gespeicherte Wert kann sich während des Programms verändern.

## Programmieren: Eine Variable erstellen
Damit sich der micro:bit den Hungerwert merken kann, benötigt er zunächst einen Merkzettel.

Öffne ``||variables:Variablen||`` und klicke auf „Erstelle eine Variable“.

Gib deiner Variable den Namen „Hunger“. Das ist so, als würdest du einen neuen Merkzettel mit der Überschrift „Hunger“ anlegen.

Jetzt findest du unter ``||variables:Variablen||`` neue Blöcke, mit denen du den Wert auf deinem Merkzettel speichern, verändern und abfragen kannst.

## Programmieren: Kein Hunger beim Start
Wenn du dein Haustier anschaltest, soll es zunächst keinen Hunger haben.

Der micro:bit soll deshalb zu Beginn die Zahl 0 auf seinem Merkzettel notieren.

Suche unter ``||variables:Variablen||`` den Block ``||variables:setze Hunger auf 0||``.

Ziehe diesen Block in die Kiste ``||basic:beim Start||``.

```blocks
let Hunger = 0
Hunger = 0
```

## Programmieren: Dein Haustier zeigt dir seinen Hunger
Dein Haustier soll dir mitteilen können, wie hungrig es gerade ist.

Wenn du den Knopf B drückst, soll der micro:bit auf seinem Merkzettel nachschauen und dir die dort notierte Zahl anzeigen.

Versuch es erst allein. Setze die richtigen Blöcke in die passende Kiste.
Wenn du auf weiter klickst, siehst du eine Anleitung.

## Programmieren: Dein Haustier zeigt dir seinen Hunger  
Öffne ``||input:Eingabe||`` und suche die Kiste ``||input:wenn Knopf A geklickt||``. Ändere im Auswahlmenü den Knopf A zu Knopf B.

Ziehe den Block ``||basic:zeige Zahl||`` in diese Auftragskiste.

Unter ``||variables:Variablen||`` findest du den kleinen Block ``||variables:Hunger||``. Mit diesem Block kannst du den aktuell gespeicherten Hungerwert abfragen.

Setze diesen Block an die Stelle der Zahl.

```blocks
let Hunger = 0
input.onButtonPressed(Button.B, function () {
    basic.showNumber(Hunger)
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

Drücke den Knopf B.

Welche Zahl zeigt dir dein Haustier an? Kannst du erklären, warum?

## Dein Haustier wird immer hungriger
Wenn dein Haustier längere Zeit nichts isst, bekommt es immer mehr Hunger.

Der micro:bit soll deshalb alle 10 Sekunden die Zahl auf seinem Merkzettel um 1 vergrößern.

Dazu muss er:

- nachschauen, welche Zahl gerade auf dem Merkzettel steht.
- die Zahl um 1 vergrößern.
- die alte Zahl durch die neue Zahl ersetzen.

Zum Glück gibt es dafür einen einzigen Block!

## Programmieren: Hungriger werden

Öffne ``||variables:Variablen||`` und suche den Block ``||variables:ändere Hunger um 1||``.

Nutze außerdem die Blöcke ``||basic:dauerhaft||`` und ``||basic:pausiere (ms)||``.

Erstelle dafür eine neue Kiste ``||basic:dauerhaft||``. So kann dein Haustier unabhängig davon, ob es gerade schläft oder wach ist, immer hungriger werden.

Überlege: Wie viele Millisekunden entsprechen 10 Sekunden?

```blocks
let Hunger = 0
basic.forever(function () {
    basic.pause(10000)
    Hunger += 1
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

Drücke die Knopf B, um den Hungerwert anzuzeigen.

- Welche Zahl steht direkt nach dem Anschalten auf dem Merkzettel?
- Welche Zahl steht nach 10 Sekunden auf dem Merkzettel?
- Welche Zahl steht nach 30 Sekunden auf dem Merkzettel?
- Welche Zahl steht nach einer Minute auf dem Merkzettel?
- Was musst du verändern, damit dein Haustier langsamer hungrig wird?

Überlege zuerst und überprüfe anschließend deine Vermutungen.

## Setzen oder verändern?
Du hast zwei unterschiedliche Blöcke kennengelernt, mit denen der micro:bit eine Zahl auf seinem Merkzettel verändern kann.

Mit dem Block ``||variables:setze Hunger auf 1||`` radiert der micro:bit die alte Zahl aus und schreibt die Zahl 1 auf den Merkzettel. Dabei spielt es keine Rolle, welche Zahl vorher dort stand.

## Setzen oder verändern?
Mit dem Block ``||variables:ändere Hunger um 1||`` schaut der micro:bit zuerst nach, welche Zahl auf dem Merkzettel steht. Anschließend vergrößert er diese Zahl um 1 und notiert das Ergebnis.

## Setzen oder verändern?
Manchmal soll die Zahl auf dem Merkzettel aber auch kleiner werden, zum Beispiel wenn du dein Haustier fütterst.

Dafür muss der micro:bit nicht plus, sondern minus rechnen.

Wenn du eine Zahl verkleinern möchtest, musst du im Block ein Minuszeichen vor die Zahl schreiben.

Mit dem Block ``||variables:ändere Hunger um -1||`` verkleinert der micro:bit den bisherigen Hungerwert um 1 und notiert das Ergebnis auf seinem Merkzettel.

## Setzen oder verändern?
Stell dir vor, auf dem Merkzettel steht gerade die Zahl 5.

Überlege für jeden der folgenden Blöcke einzeln. Gehe dabei immer vom Hungerwert 5 aus.

- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert auf 1 setzt?
- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert um 1 veränderst?
- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert um -1 veränderst?

```blocks
let Hunger = 5
Hunger = 1
Hunger += 1
Hunger += -1
```

## Füttere dein Haustier
Dein Haustier möchte natürlich auch gefüttert werden.

Wenn du Knopf A drückst, soll dein Haustier etwas zu essen bekommen.

Der micro:bit soll dann die Zahl auf seinem Merkzettel um 5 verkleinern.

Nutze dafür den Block ``||input:wenn Knopf A geklickt||`` und den Block ``||variables:ändere Hunger um 1||``.

Überlege, welche Zahl du in den Block einsetzen musst, damit der Hungerwert kleiner und nicht größer wird.

Falls dein Haustier bereits eine besondere Fähigkeit für Knopf A besitzt, kannst du diese auf eine andere Eingabe verschieben.

```blocks
let Hunger = 0
input.onButtonPressed(Button.A, function () {
    Hunger += -2
})
```

## Probiere es aus!
Warte, bis dein Haustier einen Hungerwert von mindestens 4 hat.

Füttere es und überprüfe anschließend seinen Hungerwert.

- Was passiert mit der Zahl auf dem Merkzettel, wenn du dein Haustier einmal fütterst?
- Was passiert, wenn du es mehrmals hintereinander fütterst?
- Was passiert, wenn du es fütterst, obwohl es keinen Hunger mehr hat?

Entdeckst du ein Problem?

## Dein Haustier ist satt
Wenn dein Haustier keinen Hunger mehr hat, soll auf dem Merkzettel die Zahl 0 stehen.

Im Moment kann es aber passieren, dass der micro:bit eine Zahl notiert, die kleiner als 0 ist.

Das wollen wir verhindern.

  
Programmieren: ## Dein Haustier ist satt
Du hast bereits einen Block kennengelernt, mit dem dein Haustier eine Bedingung überprüfen kann: den Block ``||logic:wenn dann||``.

Nach dem Füttern soll der micro:bit auf seinem Merkzettel nachschauen und überprüfen, ob der Hungerwert kleiner als 0 ist.

Wenn das der Fall ist, soll er die Zahl ausradieren und stattdessen eine 0 aufschreiben.

Überlege: Benötigst du dafür den Block zum Setzen oder zum Verändern einer Variable?
Versuche zunächst, selbst eine Lösung zu programmieren.

### ~ tutorialhint
Du hast bereits eine Kiste kennengelernt, mit dem dein Haustier eine Bedingung überprüfen kann: die Kiste ``||logic:wenn dann||``.

Ziehe diese Kiste unter die Anweisung, mit der du den Hungerwert beim Füttern verkleinerst.

Nutze den Vergleichsblock ``||logic:0 = 0||`` und den Block ``||variables:Hunger||``, um zu überprüfen, ob der Hungerwert kleiner als 0 ist.

Wenn die Bedingung erfüllt ist, soll der micro:bit die Zahl auf seinem Merkzettel ausradieren und stattdessen eine 0 aufschreiben.

Überlege: Benötigst du dafür den Block zum Setzen oder zum Verändern einer Variable?

```blocks
let Hunger = 0
input.onButtonPressed(Button.B, function () {
    Hunger += -2
    if (Hunger < 0) {
        Hunger = 0
    }
})
```
```blocks
let Hunger = 0
input.onButtonPressed(Button.B, function () {
    Hunger += -2
    if (Hunger < 0) {
        Hunger = 0
    }
})
```
## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

Warte, bis dein Haustier etwas Hunger hat, und füttere es mehrmals hintereinander.

Überprüfe dabei immer wieder, welche Zahl auf dem Merkzettel steht.

- Was passiert, wenn dein Haustier einen Hungerwert von 1 hat und du es fütterst?
- Was passiert, wenn du dein Haustier fütterst, obwohl es bereits satt ist?
- Kann der Hungerwert noch kleiner als 0 werden?

Kannst du mithilfe deiner Wenn-dann-Kiste erklären, warum der Hungerwert jetzt nicht mehr kleiner als 0 werden kann?
  

## Dein Haustier meldet sich
Bisher musst du selbst nachschauen, ob dein Haustier Hunger hat.

Ein echtes Haustier macht sich aber auch bemerkbar, wenn es hungrig ist.
Der micro:bit soll deshalb selbst auf seinem Merkzettel nachschauen und abhängig von der dort notierten Zahl entscheiden, welches Gesicht er anzeigt.

## Programmieren: Hunger selbst erkennen

- Wenn der Hungerwert größer als 5 ist, soll dein Haustier ein trauriges Gesicht zeigen.
- Sonst soll dein Haustier ein glückliches Gesicht zeigen.

Überlege, welche Blöcke du benötigst und wie du sie anordnen musst, damit der micro:bit immer wieder überprüft, wie hungrig dein Haustier gerade ist.

Versuche zunächst, selbst eine Lösung zu programmieren.

### ~ tutorialhint

Nutze dafür eine ``||logic:wenn dann sonst||`` Kiste.

Unter ``||logic:Logik||`` findest du den Vergleichsblock ``||logic:0 = 0||``.

Setze den Block ``||variables:Hunger||`` auf die linke Seite und die Zahl 5 auf die rechte Seite. Wähle das Größer-als-Zeichen aus.

Überlege, in welchen Bereich der Wenn-dann-sonst-Kiste du das traurige und in welchen du das glückliche Gesicht einfügen musst.

Damit der micro:bit die Bedingung immer wieder überprüft, benötigst du eine neue Auftragskiste ``||basic:dauerhaft||``. Ziehe deine Wenn-dann-sonst-Kiste hinein.

```blocks
let Hunger = 0
basic.forever(function () {
    if (Hunger > 5) {
        basic.showIcon(IconNames.Sad)
    } else {
        basic.showIcon(IconNames.Happy)
    }
})
``` 


## Probiere es aus!
Dein Haustier hat jetzt eigene Bedürfnisse.

- Was passiert, wenn du dein Haustier längere Zeit nicht fütterst?
- Was passiert, wenn du ein hungriges Haustier fütterst?

Überprüfe, ob sich dein Haustier so verhält, wie du es programmiert hast.

## Dein Haustier hat weitere Bedürfnisse
Du hast gelernt, wie sich der micro:bit mithilfe von Variablen Informationen merken kann.

Für jede Information, die sich der micro:bit merken soll, kannst du einen eigenen Merkzettel anlegen. Jeder Merkzettel hat einen eigenen Namen und speichert einen eigenen Wert.

Du hast außerdem gelernt, wie der micro:bit auf diesen Merkzetteln nachschauen und abhängig von den gespeicherten Werten unterschiedliche Entscheidungen treffen kann.

## Jetzt bist du gefragt!

Welche weiteren Bedürfnisse soll dein Haustier haben?

Vielleicht ...

- bekommt es Durst und möchte etwas trinken.
- langweilt es sich und möchte mit dir spielen.
- wird es traurig, wenn du es lange nicht streichelst.
- hat es eine bestimmte Menge an Energie.
- tanzt es, wenn es laut genug ist.

Überlege dir:

- Welche Informationen muss sich dein Haustier merken?
- Welche neuen Merkzettel (Variablen) benötigst du dafür?
- Welche Namen sollen deine Merkzettel haben?
- Welche Werte sollen zu Beginn auf den Merkzetteln stehen?
- Wann und wie sollen sich die Werte verändern?
- Wann soll der micro:bit auf den Merkzetteln nachschauen?
- Welche Bedingungen soll er überprüfen?
- Wie soll dein Haustier darauf reagieren?

Programmiere deine eigenen Ideen und probiere sie aus!

```ghost
let Durst = 0
Durst += 1
Durst += -1
basic.showNumber(Durst)
input.temperature()
input.lightLevel()
input.onGesture(Gesture.Shake, function () {})
input.onButtonPressed(Button.A, function () {})
input.onButtonPressed(Button.B, function () {})
input.onButtonPressed(Button.AB, function () {})
input.onLogoEvent(TouchButtonEvent.Touched, function () {})
basic.showIcon(IconNames.Happy)
basic.showLeds(`
    . . . . .
    . . . . .
    . . . . .
    . . . . .
    . . . . .
    `)
basic.pause(1000)
basic.forever(function () {})
if (Durst > 5) {

} else {

}
soundExpression.sad.playUntilDone()
soundExpression.happy.playUntilDone()
soundExpression.yawn.playUntilDone()
```

