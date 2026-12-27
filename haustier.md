## Mein digitales Haustier

```template
//
```
## Los geht's!
Heute wird dein micro:bit zu eindem digitalen Haustier. Du entscheidest: 
- Wie sieht dein Haustier aus?
- Was mag es?
- Wann ist es glücklich?
- Wann hat es Hunger?
- Wie kannst du mit ihm spielen?

## Dein Haustier bekommt ein Gesicht
Wie soll dein Haustier aussehen?  
Öffne ``||basic:Grundlagen||`` und suche den Block ``||basic:zeige LEDs||``.  
Tippe die Kästchen an und gestalte ein Gesicht.

## Dein Haustier zeigt sein Gesicht
Auf dem micro:bit siehst du das Gesicht noch nicht.  
Du musst erst einstellen, wann man das Gesicht sieht.  

## Dein Haustier zeigt sein Gesicht
Ziehe dein Gesicht vom Block ``||basic:zeige LEDs||`` in den Block ``||basic:beim Start||``.  
Du siehst, dass das Programm funktioniert, wenn die Blöcke farbig werden.  
Dein Haustier zeigt sein Gesicht, wenn du den micro:bit anschaltest.

```blocks
basic.showLeds(`
    . . . . .
    . . . . .
    . . . . .
    . . . . .
    . . . . .
`)
```
## Dein Haustier freut sich
Dein Haustier freut sich riesig, wenn es aufwacht und dich sieht!
Um dir seine Freude zu zeigen, soll es abwechselnd ein lächelndes Gesicht und ein Herz anzeigen.

## Dein Haustier freut sich
Öffne ``||basic:Grundlagen||`` und nutze zweimal den Block ``||basic:zeige Symbol||``.
Wähle ein lächelndes Gesicht und ein Herz aus.

## Dein Haustier freut sich
Auf dem micro:bit siehst du das Gesicht noch nicht.  
Du musst erst einstellen, wann man das Gesicht sieht. 
Ziehe die Gesichter in den Block ``||basic:beim Start||`` 

```blocks
basic.showIcon(IconNames.Happy)
basic.showIcon(IconNames.Heart)
```
## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter. 
Beobachte dein Haustier. Zeigt es seine Gesichter? In welcher Reihenfolge werden die Gesichter angezeigt?

## Dein Haustier freut sich riesig

Dein Haustier freut sich so sehr, dass es das lächelnde Gesicht und das Herz fünfmal hintereinander anzeigen möchte.
Du könntest die beiden Blöcke fünfmal hintereinander einfügen. Aber es geht auch einfacher!

## Schleifen für Wiederholungen
Öffne ``||loops:Schleifen||`` und suche den Block ``||loops:wiederhole 4-mal||``.
Ziehe die beiden Blöcke ``||basic:zeige Symbol||`` in die Schleife und ändere die Zahl auf 5.

```blocks
for (let index = 0; index < 5; index++) {
    basic.showIcon(IconNames.Happy)
    basic.showIcon(IconNames.Heart)
}
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.
Zeigt dein Haustier fünfmal abwechselnd ein lächelndes Gesicht und ein Herz?

## Riesige Freude
Dein Haustier freut sich heute ganz besonders. Es soll die beiden Symbole nun 10-mal hintereinander anzeigen.

**Was musst du an deinem Programm verändern?**
```blocks
for (let index = 0; index < 10; index++) {
    basic.showIcon(IconNames.Happy)
    basic.showIcon(IconNames.Heart)
}
```
## Dein Haustier wird lebendig
Bisher schaut dich dein Haustier immer mit demselben Gesicht an. Ein echtes Haustier schließt aber auch ab und zu seine Augen.
Bringe deinem Haustier bei, zu blinzeln!

## Gesicht gestalten
Nutze zweimal den Block ``||basic:zeige LEDs||``.
Gestalte ein Gesicht mit offenen Augen und ein Gesicht mit geschlossenen Augen.

```blocks
basic.showLeds(`
    . . . . .
    . # . # .
    . . . . .
    # . . . #
    . # # # .
`)
basic.showLeds(`
    . . . . .
    # # . # #
    . . . . .
    # . . . #
    . # # # .
`)
```

## Dein Haustier blinzelt
Dein Haustier soll seine Augen nicht sofort wieder schließen. Es soll sie eine Weile offen halten und nur kurz schließen.
Öffne ``||basic:Grundlagen||`` und suche den Block ``||basic:pausiere (ms)||``.

Mit diesem Block kannst du einstellen, wie lange dein Haustier wartet, bevor es die nächste Anweisung ausführt.

1000 Millisekunden entsprechen einer Sekunde.

```blocks
basic.showLeds(`
    . . . . .
    . # . # .
    . . . . .
    # . . . #
    . # # # .
`)
basic.pause(3000)
basic.showLeds(`
    . . . . .
    # # . # #
    . . . . .
    # . . . #
    . # # # .
`)
basic.pause(200)
```

## Dein Haustier blinzelt immer wieder
Dein Haustier soll nicht nur einmal blinzeln, sondern immer wieder.
Du hast bereits eine Schleife kennengelernt, mit der du Anweisungen mehrmals wiederholen kannst.
Es gibt auch eine Schleife, die Anweisungen immer wieder wiederholt, ohne damit aufzuhören.

## Block "dauerhaft"
Öffne ``||basic:Grundlagen||`` und suche den Block ``||basic:dauerhaft||``.

Ziehe die beiden Gesichter und die Pausen in diesen Block.

```blocks
basic.forever(function () {
    basic.showLeds(`
        . . . . .
        . # . # .
        . . . . .
        # . . . #
        . # # # .
    `)
    basic.pause(3000)
    basic.showLeds(`
        . . . . .
        # # . # #
        . . . . .
        # . . . #
        . # # # .
    `)
    basic.pause(200)
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.
Beobachte dein Haustier.

- Blinzelt es regelmäßig?
- Wie kannst du einstellen, dass es häufiger blinzelt?
- Wie kannst du einstellen, dass es seine Augen länger geschlossen hält?

Probiere verschiedene Zeiten aus.
Dein Haustier ist jetzt richtig lebendig!

## Dein Haustier möchte gestreichelt werden
Bisher freut sich dein Haustier immer dann, wenn du den micro:bit anschaltest.
Das liegt daran, dass sich deine Schleife im Block ``||basic:beim Start||`` befindet.
Dein Haustier möchte sich aber auch freuen, wenn du es streichelst!

## Dein Haustier spürt deine Berührung
Auf dem micro:bit befindet sich oben ein goldenes Logo. Der micro:bit kann erkennen, wenn du dieses Logo berührst.
Das wollen wir nutzen, um unser Haustier zu streicheln.

## Programmieren: Haustier streicheln
Öffne ``||input:Eingabe||`` und suche den Block ``||input:wenn Logo gedrückt||``.
Klicke auf den kleinen Pfeil neben „gedrückt“ und wähle „berührt“ aus.
Jetzt reagiert dein Haustier bereits, wenn du das goldene Logo berührst.

## Programmieren: Haustier streicheln
Ziehe die Schleife mit den beiden Symbolen aus dem Block ``||basic:beim Start||`` in den neuen Block.

```blocks
input.onLogoEvent(TouchButtonEvent.Touched, function () {
    for (let index = 0; index < 5; index++) {
        basic.showIcon(IconNames.Happy)
        basic.showIcon(IconNames.Heart)
    }
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

- Freut sich dein Haustier noch beim Anschalten?
- Was passiert, wenn du das goldene Logo berührst?
- Was passiert, wenn du es erneut berührst?

Du hast verändert, **wann** dein Haustier seine Freude zeigt.

Jetzt kannst du dein Haustier jederzeit glücklich machen, indem du es streichelst!

## Dein Haustier wird gekitzelt
Dein Haustier mag es nicht nur, gestreichelt zu werden. Es ist auch ganz schön kitzelig!
Wenn du Knopf A drückst, soll dein Haustier anfangen zu kichern.

## Programmieren: Haustier kitzeln
Öffne ``||input:Eingabe||`` und suche den Block ``||input:wenn Knopf A geklickt||``.
Öffne anschließend ``||music:Musik||`` und suche den Block zum Abspielen eines Geräuschs.
Wähle das Geräusch „Kichern“ aus.

```blocks
input.onButtonPressed(Button.A, function () {
    soundExpression.giggle.playUntilDone()
})
```

## Wenn ... dann ...
Dein Haustier macht genau das, was du programmierst. Du legst dabei nicht nur fest, **was** dein Haustier macht, sondern auch, **wann** es etwas macht.
Stell dir den Block ``||input:wenn Knopf A geklickt||`` wie eine Kiste mit Anweisungen vor.
Solange du Knopf A nicht drückst, wartet der micro:bit.
Sobald du Knopf A drückst, führt der micro:bit alle Anweisungen in der Kiste nacheinander aus – von oben nach unten.
Drückst du Knopf A erneut, werden die Anweisungen noch einmal ausgeführt.

## Mehr Anweisungen in der Kiste
In die Kiste  ``||input:wenn Knopf A gedrückt||`` kannst du mehrere Anweisungen hineinpacken.
Dein Haustier führt die Anweisungen nacheinander aus.

## Programmieren: Grimasse
Dein Haustier soll beim Kitzeln nicht nur kichern, sondern auch eine Grimasse schneiden.
Öffne ``||basic:Grundlagen||`` und suche den Block ``||basic:zeige LEDs||``. Packe ihn  ganz oben in die Kiste ``||input:wenn Knopf A gedrückt||``.
Tippe die Kästchen an und gestalte eine Grimasse.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showIcon(IconNames.Happy)
    soundExpression.giggle.playUntilDone()
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.
Dein Haustier kann nun unterschiedlich auf dich reagieren.
- Was passiert, wenn du dein Haustier streichelst und das goldene Logo berührst?
- Was passiert, wenn du dein Haustier kitzelst und Knopf A drückst?

Du kannst deinem Haustier beibringen, auf unterschiedliche Eingaben unterschiedlich zu reagieren.

## Sortiere deinen Codebereich
In deinem Codebereich liegen jetzt verschiedene Blöcke. Manche Blöcke hängen aneinander. Das ist ein Programm. 
Ordne die Programme im Codebereich, sodass du sie gut unterscheiden kannst. 
Lösch alle Blöcke, die du nicht mehr brauchst.

## Dein Haustier bekommt eine besondere Fähigkeit
Dein Haustier kann bereits blinzeln, sich freuen und kichern. Aber jedes Haustier ist einzigartig!
Jetzt bist du gefragt: Welche besondere Fähigkeit soll dein Haustier bekommen?

Vielleicht kann es ...
- tanzen, wenn du es schüttelst.
- sich erschrecken, wenn du laut klatschst.
- singen, wenn du Knopf B drückst.
- Kunststücke machen, wenn du es zur Seite neigst.

Natürlich kannst du dir auch eine ganz eigene Fähigkeit ausdenken!

## Programmieren: Du entscheidest
Entdecke dazu die neuen Blöcke unter ``||input:Eingabe||``, ``||basic:Grundlagen||`` und ``||music:Musik||``.

Überlege dir:

- **Wann** soll dein Haustier etwas machen?
- **Was** soll dein Haustier machen?
- **Wie oft** soll es etwas machen?

Programmiere deine Idee und probiere sie aus!

```ghost
input.onGesture(Gesture.Shake, function () {})
input.onGesture(Gesture.TiltLeft, function () {})
input.onGesture(Gesture.TiltRight, function () {})
input.onSound(DetectedSound.Loud, function () {})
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
basic.showString("Hallo")
basic.showNumber(5)
basic.clearScreen()
basic.pause(1000)
soundExpression.giggle.playUntilDone()
music.playTone(262, music.beat(BeatFraction.Whole))
for (let index = 0; index < 5; index++) {}
basic.forever(function () {})
```

## Dein Haustier
Dein digitales Haustier ist erstmal fertig!
Wenn es neue Fähigkeiten bekommen soll, kannst du sie hier programmieren.
Im Moment besteht dein Haustier nur aus dem micro:bit. 
Aus einem Pappbecher oder anderen Materialien kannst du ihm einen Körper bauen.

