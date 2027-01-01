# Mein digitales Haustier – Hunger
### @explicitHints true

## Dein Haustier bekommt Hunger
Schlafen allein reicht deinem Haustier nicht. Es braucht auch regelmäßig etwas zu essen.

Je länger dein Haustier nichts gegessen hat, desto hungriger wird es.

Aber wie kann sich der micro:bit merken, wie hungrig dein Haustier gerade ist?

## Der micro:bit kann sich etwas merken
Stell dir vor, der micro:bit hat einen kleinen Merkzettel.

Oben auf dem Merkzettel steht „Hunger“. Darunter notiert der micro:bit eine Zahl, die angibt, wie hungrig dein Haustier gerade ist.
Die Zahl 0 bedeutet: keinen Hunger. Je größer die Zahl ist, desto größer ist auch der Hunger.

## Der micro:bit kann sich etwas merken
Wird dein Haustier hungriger, radiert der micro:bit die alte Zahl aus und schreibt eine größere Zahl auf. 
Fütterst du dein Haustier, schreibt er eine kleinere Zahl auf.

## Der micro:bit kann sich etwas merken
Der micro:bit kann jederzeit auf dem Merkzettel nachschauen, wie hungrig dein Haustier gerade ist.

Beim Programmieren nennt man einen solchen Speicher für eine Zahl eine **Variable**.

## Der micro:bit kann sich etwas merken
Eine Variable hat einen Namen und speichert eine Zahl. Man sagt statt Zahl auch **einen Wert**. 
Der Name bleibt immer gleich, aber der gespeicherte Wert kann sich während des Programms verändern.

## Programmieren: Eine Variable erstellen
Damit sich der micro:bit den Hungerwert merken kann, benötigt er zunächst einen Merkzettel.

Öffne ``||variables:Variablen||`` und klicke auf ***Erstelle eine Variable***.
Gib deiner Variable den Namen ***Hunger***. Das ist so, als würdest du einen neuen Merkzettel mit der Überschrift „Hunger“ anlegen.

## Programmieren: Eine Variable erstellen
Jetzt findest du unter ``||variables:Variablen||`` neue Blöcke, mit denen du den Wert auf deinem Merkzettel speichern, verändern und abfragen kannst.

## Programmieren: Kein Hunger beim Start
Wenn du dein Haustier **anschaltest**, soll es zunächst **keinen Hunger** haben.
Der micro:bit soll deshalb zu Beginn die Zahl **0** auf seinem Merkzettel notieren.

Suche unter ``||variables:Variablen||`` den passenden Block. Überlege, in welche Kiste die den Block ziehen musst, damit dein Haustier beim **Anschalten** **keinen Hunger** hat.

#### ~ tutorialhint
Suche unter ``||variables:Variablen||`` den Block ``||variables:setze Hunger auf 0||``.

Ziehe diesen Block in die Kiste ``||basic:beim Start||``.

```blocks
let Hunger = 0
Hunger = 0
```
####

## Programmieren: Hunger zeigen
Dein Haustier soll dir mitteilen können, wie hungrig es gerade ist.

**Wenn du den Knopf B drückst**, soll der micro:bit auf seinem Merkzettel nachschauen und dir die dort **notierte Zahl anzeigen**.

Versuch es erst allein. Setze die richtigen Blöcke in die passende Kiste.

#### ~ tutorialhint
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
####

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

Drücke den Knopf B.
Welche Zahl zeigt dir dein Haustier an? Kannst du erklären, warum?
Warte ein paar Sekunden und drücke nochmal B. Hat sich die Zahl verändert?

## Hunger bleibt gleich
Bisher bleibt die Variable ***Hunger*** immer gleich. Fr ein richtiges Haustier passt das nicht. Du musst den micro:bit so programmieren, dass sich die Variable ***Hunger*** verändern kann.

## Dein Haustier wird immer hungriger
Wenn dein Haustier längere Zeit nichts isst, soll es immer mehr Hunger bekommen.

Der micro:bit soll deshalb alle 10 Sekunden die Zahl auf seinem Merkzettel um 1 vergrößern.

Dazu muss er:
- nachschauen, welche Zahl gerade auf dem Merkzettel steht.
- die Zahl um 1 vergrößern.
- die alte Zahl durch die neue Zahl ersetzen.

Zum Glück gibt es dafür einen einzigen Block!

## Programmieren: Hungriger werden
Öffne ``||variables:Variablen||`` und suche den Block ``||variables:ändere Hunger um 1||``.

Du hast nun eine Anweisung dafür, **WAS** der micro:bit machen soll. Jetzt musst du noch festlegen, **WANN** und **WIE OFT** er diese Anweisung ausführen soll.

Überlege:
- Was würde passieren, wenn du den Block in die Auftragskiste ``||basic:beim Start||`` ziehst?
- Was würde passieren, wenn du ihn in die Auftragskiste ``||basic:dauerhaft||`` ziehst?

Wähle eine passende Auftragskiste aus.

#### ~ tutorialhint

Dein Haustier soll nicht nur einmal hungriger werden, sondern immer wieder.

Erstelle deshalb eine neue Auftragskiste ``||basic:dauerhaft||`` und ziehe den Block zum Verändern des Hungerwerts hinein.

```blocks
let Hunger = 0
basic.forever(function () {
    Hunger += 1
})
```

####

## Programmieren: Nicht zu schnell hungrig werden

Der micro:bit kann Anweisungen sehr schnell ausführen. Sobald er alle Anweisungen in der Dauerhaft-Kiste ausgeführt hat, beginnt er wieder von vorne.

**Ohne eine Pause** würde dein Haustier also innerhalb kürzester Zeit sehr hungrig werden.

## Programmieren: Nicht zu schnell hungrig werden
Dein Haustier soll aber erst **nach 10 Sekunden** ein bisschen hungriger werden. Danach soll es wieder 10 Sekunden dauern, bis der Hungerwert erneut erhöht wird.

Nutze dafür den Block ``||basic:pausiere (ms)||`` aus der Kategorie ``||basic:Grundlagen||``.

Überlege:
- An welcher Stelle musst du den Pause-Block einfügen?
- Wie viele Millisekunden entsprechen 10 Sekunden?
- Warum muss sich auch der Pause-Block innerhalb der Dauerhaft-Kiste befinden?

#### ~ tutorialhint

Der micro:bit soll immer wieder dieselben zwei Anweisungen ausführen:

1. Warte 10 Sekunden.
2. Erhöhe den Hungerwert um 1.

Ziehe deshalb den Block ``||basic:pausiere (ms)||`` vor den Block zum Verändern des Hungerwerts in die ``||basic:dauerhaft||`.

Erinnerst du dich? 1000 Millisekunden entsprechen einer Sekunde.

```blocks
let Hunger = 0
basic.forever(function () {
    basic.pause(10000)
    Hunger += 1
})
```

Da sich beide Anweisungen in der Dauerhaft-Kiste befinden, werden auch beide immer wieder ausgeführt.

####

## Probiere es aus!

Lade dein Programm auf den micro:bit herunter.

Drücke den Knopf B, um den Hungerwert abzufragen.

- Welchen Hungerwert erwartest du nach 10 Sekunden?
- Welchen Hungerwert erwartest du nach 30 Sekunden?
- Was musst du verändern, damit dein Haustier langsamer hungrig wird?

Überprüfe deine Vermutungen am micro:bit.

## Setzen oder verändern?
Sortiere deine Programme im Code-Bereich. So bekommst du einen guten Überblick, was du programmiert hast.
Vergleiche die roten Blöcke.
Du hast zwei unterschiedliche Blöcke kennengelernt, mit denen der micro:bit eine Zahl auf seinem Merkzettel verändern kann.

## Setzen = Radieren
Mit dem Block ``||variables:setze Hunger auf 1||`` **radiert** der micro:bit die alte Zahl aus und schreibt die Zahl 1 auf den Merkzettel. Dabei spielt es keine Rolle, welche Zahl vorher dort stand.

## Ändern = Rechnen
Mit dem Block ``||variables:ändere Hunger um 1||`` schaut der micro:bit zuerst nach, welche Zahl auf dem Merkzettel steht. Anschließend **verändert** er diese Zahl um +1 und notiert das Ergebnis.

## Ändern = Rechnen
Manchmal soll die Zahl auf dem Merkzettel aber auch kleiner werden, zum Beispiel wenn du dein Haustier fütterst.

Dafür muss der micro:bit nicht plus, sondern **minus** rechnen.
Wenn du eine Zahl verkleinern möchtest, musst du im Block ein **Minuszeichen vor die Zahl** schreiben.

Mit dem Block ``||variables:ändere Hunger um -1||`` verkleinert der micro:bit den bisherigen Hungerwert um 1 und notiert das Ergebnis auf seinem Merkzettel.

## Setzen oder verändern?
Stell dir vor, auf dem Merkzettel steht gerade die Zahl 5.

Überlege für jeden der folgenden Blöcke einzeln. Gehe dabei immer vom Hungerwert 5 aus.

- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert auf 1 setzt?
- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert um 3 veränderst?
- Welche Zahl steht auf dem Merkzettel, wenn du den Hungerwert um -2 veränderst?

#### ~ tutorialhint
Du startest mit dem Hungerwert **5**.
**Auf 1 setzen** bedeutet, du **radierst** die 5 weg und schreibst 1 auf den Merkzettel. Dein Hungerwert ist jetzt **1**.
Jetzt veränderst du den Hungerwert um 3. Du **rechnest** also 1**+3**=4. Dein Hungerwert ist jetzt **4**.
Jetzt veränderst du den Hungerwert um -2. Du **rechnest** also 4**-2**=2. Dein Hungerwert ist jetzt **2**.

So rechnet das auch der micro:bit.

```blocks
let Hunger = 5
Hunger = 1
Hunger += 3
Hunger += -2
```
####

## Füttere dein Haustier
Jetzt weißt du, wie du die Variable Hunger kleiner oder größer machen kannst. 
Das Wissen brauchst du, wenn du programmieren möchtest, dass dein Haustier gefüttert wird.

## Füttere dein Haustier
**Wenn du Knopf A drückst**, soll dein Haustier etwas zu essen bekommen.
Der micro:bit soll dann die Zahl auf seinem Merkzettel **um 2 verkleinern**.

Nutze dafür den Block ``||input:wenn Knopf A geklickt||`` und den Block ``||variables:ändere Hunger um 1||``.

Überlege, welche Zahl du in den Block einsetzen musst, damit der Hungerwert kleiner und nicht größer wird.

#### ~ tutorialhint
Beim Füttern wird der Hungerwert **kleiner**. Damit er kleiner wird musst du **minus** rechnen.

```blocks
let Hunger = 0
input.onButtonPressed(Button.A, function () {
    Hunger += -2
})
```
#### 

## Probiere es aus!
Warte, bis dein Haustier einen Hungerwert von mindestens 4 hat.

Füttere es und überprüfe anschließend seinen Hungerwert.

- Was passiert mit der Zahl auf dem Merkzettel, wenn du dein Haustier einmal fütterst?
- Was passiert, wenn du es mehrmals hintereinander fütterst?
- Was passiert, wenn du es fütterst, obwohl es keinen Hunger mehr hat?

Entdeckst du ein Problem?

## Dein Haustier ist satt
Wenn dein Haustier **keinen Hunger** mehr hat, soll auf dem Merkzettel die **Zahl 0** stehen.

Im Moment kann es aber passieren, dass der micro:bit eine Zahl notiert, die kleiner als 0 ist.
Das wollen wir verhindern.
  
## Programmieren: Dein Haustier ist satt
Du hast bereits einen Block kennengelernt, mit dem dein Haustier eine **Bedingung überprüfen** kann: die Kiste ``||logic:wenn dann||``.

**Nach dem Füttern** soll der micro:bit auf seinem Merkzettel nachschauen und überprüfen, ob der Hungerwert kleiner als 0 ist.

Ziehe als erstes die die Kiste ``||logic:wenn dann||`` unter die Anweisung zum Füttern in die Kiste ``||input:wenn Knopf A geklickt||``. 

#### ~ tutorialhint
Die Wenn-dann-Kiste muss sich innerhalb der Auftragskiste für Knopf A befinden.

So wird die Bedingung jedes Mal direkt nach dem Füttern überprüft.

```blocks
let Hunger = 0
input.onButtonPressed(Button.A, function () {
    Hunger += -2
    if (true) {

    }
})
```
## Programmieren: Welche Bedingung soll überprüft werden?
Jetzt musst du dem micro:bit noch mitteilen, **WAS** er überprüfen soll.

Deine Bedingung lautet: **Der Hungerwert ist kleiner als 0.**

Der micro:bit soll also auf seinem Merkzettel nachschauen und die dort notierte Zahl mit der Zahl 0 vergleichen.

Nutze dafür den Vergleichsblock ``||logic:0 = 0||`` und den Block ``||variables:Hunger||``.

Versuche zunächst, die Bedingung selbst zusammenzusetzen.

#### ~ tutorialhint
Setze den Block ``||variables:Hunger||`` auf die linke Seite des Vergleichsblocks. Auf der rechten Seite steht die Zahl 0.

Ändere das Gleichheitszeichen (=) zum Kleiner-als-Zeichen (<).

Ziehe anschließend den gesamten Vergleichsblock in die passende Öffnung deiner Wenn-dann-Kiste.

```blocks
let Hunger = 0
input.onButtonPressed(Button.A, function () {
    Hunger += -2
    if (Hunger < 0) {

    }
})
```

####

## Programmieren: Was soll passieren, wenn die Bedingung erfüllt ist?
Der micro:bit kann nun überprüfen, ob auf seinem Merkzettel eine Zahl steht, die kleiner als 0 ist.

Jetzt musst du ihm noch mitteilen, **WAS er tun soll, WENN die Bedingung erfüllt ist**.

In diesem Fall soll der micro:bit die Zahl auf seinem Merkzettel **ausradieren** und stattdessen eine 0 aufschreiben.

Überlege:
- Benötigst du dafür den Block zum **Setzen=ausradieren** oder zum **Verändern=rechnen** einer Variable?
- An welcher Stelle musst du diesen Block einfügen, damit die Anweisung nur dann ausgeführt wird, wenn die Bedingung erfüllt ist?

Versuche zunächst, selbst eine Lösung zu programmieren.

#### ~ tutorialhint
Es spielt keine Rolle, welche Zahl gerade auf dem Merkzettel steht. Der micro:bit soll die bisherige Zahl durch eine 0 er**setzen**.

Nutze deshalb den Block ``||variables:setze Hunger auf 0||``.

Ziehe diesen Block in die Wenn-dann-Kiste. So wird die Anweisung nur dann ausgeführt, wenn der Hungerwert tatsächlich kleiner als 0 ist.

```blocks
let Hunger = 0
input.onButtonPressed(Button.A, function () {
    Hunger += -2
    if (Hunger < 0) {
        Hunger = 0
    }
})
```

#### 

## Probiere es aus!
Lade dein Programm auf den micro:bit herunter.
Warte, bis dein Haustier etwas Hunger hat. **Füttere es mit Knopf A** und frage seinen **Hungerwert mit Knopf B** ab.

Überlege zunächst und überprüfe anschließend deine Vermutungen:

- Was passiert, wenn der Hungerwert 5 beträgt und du dein Haustier einmal fütterst?
- Was passiert, wenn der Hungerwert 1 beträgt und du dein Haustier einmal fütterst?
- Was passiert, wenn du dein Haustier fütterst, obwohl es bereits satt ist?

Kannst du mithilfe der Wenn-dann-Kiste erklären, warum nach dem Füttern keine Zahl kleiner als 0 auf dem Merkzettel stehen bleibt?

## Dein Haustier meldet sich
Bisher musst du selbst nachschauen, ob dein Haustier Hunger hat.

Ein echtes Haustier macht sich aber auch bemerkbar, wenn es hungrig ist.
Der micro:bit soll deshalb selbst auf seinem Merkzettel nachschauen und abhängig von der dort notierten Zahl entscheiden, welches Gesicht er anzeigt.

## Dein Haustier erkennt seinen Hunger
Bisher musst du Knopf B drücken, um herauszufinden, wie hungrig dein Haustier gerade ist.
Dein Haustier soll dir aber auch von selbst zeigen können, wenn es Hunger hat.

Wir legen dafür Folgendes fest:
- **Wenn der Hungerwert größer als 5** ist, soll dein Haustier ein **trauriges Gesicht** zeigen.
- **Sonst** soll dein Haustier ein **glückliches Gesicht** zeigen.

## Programmieren: Wann soll der Hungerwert überprüft werden?

Dein Haustier soll **selbstständig** erkennen, ob es hungrig ist. Du sollst dafür nicht erst einen Knopf drücken müssen.

Überlege:
- **Welche Kiste** benötigst du, damit der micro:bit **immer wieder** überprüft, wie hungrig dein Haustier gerade ist?
- **Welche Kiste** benötigst du, damit dein Haustier **abhängig von seinem Hungerwert zwei unterschiedliche Gesichter zeigen kann**?

Versuche zunächst, die beiden Kisten selbst anzuordnen.

#### ~ tutorialhint
Erstelle eine neue Auftragskiste ``||basic:dauerhaft||``, damit dein Haustier **selbstständig immer wieder** den Hungerwert überprüft.

Nutze anschließend die Kiste ``||logic:wenn dann sonst||``.
Ziehe die Wenn-dann-sonst-Kiste in die Dauerhaft-Kiste. So wird die Bedingung **immer wieder** überprüft.

```blocks
basic.forever(function () {
    if (true) {

    } else {

    }
})
```

####

## Programmieren: Welche Bedingung soll überprüft werden?
Jetzt musst du dem micro:bit mitteilen, **WAS** er überprüfen soll.

Deine Bedingung lautet: **Der Hungerwert ist größer als 5.**
Der micro:bit soll also auf seinem Merkzettel nachschauen und die dort notierte Zahl mit der Zahl 5 vergleichen.

Nutze dafür den Vergleichsblock ``||logic:0 = 0||`` und den Block ``||variables:Hunger||``.
Versuche zunächst, die Bedingung selbst zusammenzusetzen.

#### ~ tutorialhint
Setze den Block ``||variables:Hunger||`` auf die linke Seite des Vergleichsblocks und die Zahl 5 auf die rechte Seite.

Ändere das Gleichheitszeichen (=) zum Größer-als-Zeichen (>).

Ziehe anschließend den gesamten Vergleichsblock in die passende Öffnung deiner Wenn-dann-sonst-Kiste.

```blocks
let Hunger = 0
basic.forever(function () {
    if (Hunger > 5) {

    } else {

    }
})
```
#### 

## Programmieren: Was passiert, wenn die Bedingung erfüllt ist?
Der micro:bit kann nun überprüfen, ob der Hungerwert größer als 5 ist.

**Wenn die Bedingung erfüllt ist**, soll dein Haustier ein trauriges Gesicht zeigen.

Überlege:
- Welchen Block benötigst du, um ein trauriges Gesicht anzuzeigen?
- An welcher Stelle musst du diesen Block einfügen, damit das traurige Gesicht nur dann angezeigt wird, wenn die Bedingung erfüllt ist?

#### ~ tutorialhint
Unter ``||basic:Grundlagen||`` findest du den Block ``||basic:zeige Symbol||``. Du kannst mit dem Block ``||basic:zeige LEDs||`` auch ein eigenes Gesicht erstellen.

Wähle ein trauriges Gesicht aus und ziehe den Block in den Dann-Bereich deiner Wenn-dann-sonst-Kiste.

```blocks
let Hunger = 0
basic.forever(function () {
    if (Hunger > 5) {
        basic.showIcon(IconNames.Sad)
    } else {

    }
})
```
#### 

## Programmieren: Was passiert, wenn die Bedingung nicht erfüllt ist?
**Wenn der Hungerwert nicht größer als 5** ist, soll dein Haustier ein **glückliches Gesicht** zeigen.

Dafür gibt es in deiner Wenn-dann-sonst-Kiste den **Sonst-Bereich**.

Die Anweisungen in diesem Bereich werden nur dann ausgeführt, wenn die Bedingung nicht erfüllt ist.

Ergänze dein Programm so, dass dein Haustier ein glückliches Gesicht zeigt, wenn es nicht zu hungrig ist.

#### ~ tutorialhint
Nutze erneut den Block ``||basic:zeige Symbol||`` und wähle diesmal ein glückliches Gesicht aus. Du kannst mit dem Block ``||basic:zeige LEDs||`` auch ein eigenes Gesicht erstellen.

Ziehe den Block in den Sonst-Bereich deiner Wenn-dann-sonst-Kiste.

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

####

## Probiere es aus!
Überlege zunächst, welches Gesicht dein Haustier bei den folgenden Hungerwerten anzeigen müsste:
- Hungerwert 0
- Hungerwert 4
- Hungerwert 5
- Hungerwert 6
- Hungerwert 10

Lade anschließend dein Programm auf den micro:bit herunter und überprüfe deine Vermutungen.

Warte, bis dein Haustier traurig schaut, und füttere es anschließend.

Kannst du erklären, warum dein Haustier wieder glücklich schaut, sobald sein Hungerwert nicht mehr größer als 5 ist?

Was würde passieren, wenn sich deine Wenn-dann-sonst-Kiste nicht in einer Dauerhaft-Kiste, sondern in der Beim-Start-Kiste befinden würde?

## Dein Haustier hat weitere Bedürfnisse
Du hast gelernt, wie sich der micro:bit mithilfe von **Variablen** Informationen merken kann.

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
basic.showString("Hallo")
basic.showIcon(IconNames.Happy)
basic.showLeds(`
    . . . . .
    . . . . .
    . . . . .
    . . . . .
    . . . . .
    `)
basic.clearScreen()
basic.pause(1000)
basic.forever(function () {})

input.temperature()
input.lightLevel()
input.soundLevel()
input.setSoundThreshold(SoundThreshold.Loud, 128)
input.onSound(DetectedSound.Loud, function () {})
input.onGesture(Gesture.Shake, function () {})
input.onButtonPressed(Button.A, function () {})
input.onButtonPressed(Button.B, function () {})
input.onButtonPressed(Button.AB, function () {})
input.onLogoEvent(TouchButtonEvent.Touched, function () {})
input.onPinPressed(TouchPin.P0, function () {})
input.buttonIsPressed(Button.A)
input.logoIsPressed()

for (let index = 0; index < 4; index++) {}
for (let i = 0; i <= 4; i++) {}
while (true) {}
loops.everyInterval(1000, function () {})

if (Durst > 5) {

} else {

}
randint(0, 10)

soundExpression.giggle.playUntilDone()
soundExpression.happy.playUntilDone()
soundExpression.hello.playUntilDone()
soundExpression.mysterious.playUntilDone()
soundExpression.sad.playUntilDone()
soundExpression.slide.playUntilDone()
soundExpression.soaring.playUntilDone()
soundExpression.spring.playUntilDone()
soundExpression.twinkle.playUntilDone()
soundExpression.yawn.playUntilDone()
soundExpression.happy.play()

music.play(music.stringPlayable("C D E F G A B C5 ", 120), music.PlaybackMode.UntilDone)
music.play(music.builtInPlayableMelody(Melodies.BaDing), music.PlaybackMode.UntilDone)
music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
music.play(music.createSoundExpression(WaveShape.Sine, 5000, 0, 255, 0, 500, SoundExpressionEffect.None, InterpolationCurve.Linear), music.PlaybackMode.UntilDone)
music.playTone(262, music.beat(BeatFraction.Whole))
music.ringTone(262)
music.rest(music.beat(BeatFraction.Whole))
music.setVolume(127)
music.volume()
music.stopAllSounds()
music.changeTempoBy(20)
music.setTempo(120)
music.tempo()
music.beat(BeatFraction.Whole)
music.noteFrequency(Note.C)
music.beginMelody(music.builtInMelody(Melodies.Entertainer), MelodyOptions.Once)
music.stopMelody(MelodyStopOptions.All)
music.onEvent(MusicEvent.MelodyNotePlayed, function () {})
music.setBuiltInSpeakerEnabled(true)
music.isSoundPlaying()
```


