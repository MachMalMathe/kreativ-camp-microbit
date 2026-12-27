# Mein digitales Haustier – Teil 2

## Dein Haustier braucht dich!
Dein Haustier kann bereits blinzeln, sich freuen, kichern und vielleicht sogar besondere Kunststücke machen.

Aber ein echtes Haustier hat auch Bedürfnisse. Es braucht Schlaf, bekommt Hunger und möchte gefüttert werden.

Heute bringst du deinem Haustier bei, selbst zu erkennen, wann es schlafen möchte und wann es Hunger hat.

## Dein Haustier wird müde
Wenn es abends dunkel wird, werden viele Haustiere müde und schlafen ein. Wenn es morgens wieder hell wird, wachen sie auf.

Auch dein digitales Haustier soll erkennen können, ob es hell oder dunkel ist.

Aber woher weiß der micro:bit, wie hell es in seiner Umgebung ist?

## Der Helligkeitssensor
Der micro:bit kann die Helligkeit seiner Umgebung messen. Dafür nutzt er seine LEDs als Helligkeitssensor.

Der micro:bit gibt die gemessene Helligkeit als Zahl zwischen 0 und 255 an.

- 0 bedeutet: Es ist sehr dunkel.
- 255 bedeutet: Es ist sehr hell.

Je heller es ist, desto größer ist die Zahl.

## Programmieren: Helligkeit messen
Öffne ``||input:Eingabe||`` und suche den Block ``||input:Lichtstärke||``.

Öffne anschließend ``||basic:Grundlagen||`` und suche den Block ``||basic:zeige Zahl||``.

Setze den Block für die Lichtstärke an die Stelle der Zahl.

Damit der micro:bit immer wieder die Helligkeit misst und anzeigt, benötigst du den Block ``||basic:dauerhaft||``.

```blocks
basic.forever(function () {
    basic.showNumber(input.lightLevel())
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

- Welche Zahl wird angezeigt, wenn der micro:bit auf dem Tisch liegt?
- Was passiert, wenn du die LEDs mit deiner Hand abdeckst?
- Was passiert, wenn du den micro:bit ins Licht hältst?

Finde heraus, welche Werte der micro:bit in unterschiedlichen Situationen misst.

## Wann soll dein Haustier schlafen?
Dein Haustier soll einschlafen, wenn es dunkel wird.

Aber ab wann ist es für dein Haustier dunkel genug?

Wir legen zunächst fest: Wenn die gemessene Lichtstärke kleiner als 50 ist, soll dein Haustier schlafen.

## Dein Haustier trifft eine Entscheidung
Bisher hast du programmiert, dass dein Haustier etwas macht, wenn du einen Knopf drückst oder das goldene Logo berührst.

Jetzt soll dein Haustier selbst überprüfen, ob es etwas machen soll.

Dafür gibt es einen neuen Block: den Wenn-dann-Block.

Mit diesem Block kannst du eine Bedingung festlegen. Nur wenn die Bedingung erfüllt ist, werden die Anweisungen im Block ausgeführt.

## Programmieren: Wenn ... dann ...
Öffne ``||logic:Logik||`` und suche den Block ``||logic:wenn dann||``.

In diesem Block kannst du eine Bedingung einsetzen.

Deine Bedingung lautet:

Die Lichtstärke ist kleiner als 50.

Öffne erneut ``||logic:Logik||`` und suche einen Block, mit dem du zwei Werte vergleichen kannst.

Setze den Block ``||input:Lichtstärke||`` auf die linke Seite und die Zahl 50 auf die rechte Seite. Wähle das Kleiner-als-Zeichen aus.

```blocks
if (input.lightLevel() < 50) {

}
```

## Dein Haustier schläft ein
Wenn die Bedingung erfüllt ist, soll dein Haustier seine Augen schließen.

Öffne ``||basic:Grundlagen||`` und nutze den Block ``||basic:zeige LEDs||``.

Gestalte das Gesicht deines schlafenden Haustiers und ziehe es in den Wenn-dann-Block.

```blocks
if (input.lightLevel() < 50) {
    basic.showLeds(`
        . . . . .
        # # . # #
        . . . . .
        . . # . .
        . . . . .
        `)
}
```

## Dein Haustier macht Schlafgeräusche
Dein Haustier schläft tief und fest. Das soll man nicht nur sehen, sondern auch hören können!

Öffne ``||music:Musik||`` und suche den Block zum Abspielen eines Geräuschs.

Wähle ein Geräusch aus, das zu deinem schlafenden Haustier passt.

Ziehe den Block unter das schlafende Gesicht in den Wenn-dann-Block.

Füge anschließend eine Pause von zwei Sekunden ein, damit dein Haustier nicht ununterbrochen Geräusche macht.

```blocks
if (input.lightLevel() < 50) {
    basic.showLeds(`
        . . . . .
        # # . # #
        . . . . .
        . . # . .
        . . . . .
        `)
    soundExpression.yawn.playUntilDone()
    basic.pause(2000)
}
```

## Dein Haustier wacht wieder auf
Wenn es wieder hell wird, soll dein Haustier seine Augen öffnen.

Dafür kannst du deinen Wenn-dann-Block erweitern.

Klicke auf das kleine Plus am Wenn-dann-Block. Dadurch erscheint ein neuer Bereich: „sonst“.

Hier kannst du festlegen, was passieren soll, wenn die Bedingung nicht erfüllt ist.

Gestalte ein Gesicht mit offenen Augen und füge es in den neuen Bereich ein.

```blocks
if (input.lightLevel() < 50) {
    basic.showLeds(`
        . . . . .
        # # . # #
        . . . . .
        . . # . .
        . . . . .
        `)
    soundExpression.yawn.playUntilDone()
    basic.pause(2000)
} else {
    basic.showLeds(`
        . . . . .
        . # . # .
        . . . . .
        # . . . #
        . # # # .
        `)
}
```

## Dein Haustier überprüft die Helligkeit
Dein Haustier soll nicht nur einmal überprüfen, ob es hell oder dunkel ist. Es soll die Helligkeit immer wieder überprüfen.

Ziehe deinen Wenn-dann-sonst-Block in den Block ``||basic:dauerhaft||``.

Entferne den Block, mit dem du bisher die Lichtstärke als Zahl angezeigt hast.

Wenn du noch einen Block aus Teil 1 hast, der dein Haustier dauerhaft blinzeln lässt, entferne diesen ebenfalls. Sonst versuchen beide Blöcke gleichzeitig, unterschiedliche Gesichter anzuzeigen.

```blocks
basic.forever(function () {
    if (input.lightLevel() < 50) {
        basic.showLeds(`
            . . . . .
            # # . # #
            . . . . .
            . . # . .
            . . . . .
            `)
        soundExpression.yawn.playUntilDone()
        basic.pause(2000)
    } else {
        basic.showLeds(`
            . . . . .
            . # . # .
            . . . . .
            # . . . #
            . # # # .
            `)
    }
    basic.pause(200)
})
```

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

- Was passiert, wenn du dein Haustier abdeckst?
- Welche Geräusche macht dein Haustier beim Schlafen?
- Was passiert, wenn du deine Hand wieder wegnimmst?
- Was passiert, wenn du die Zahl 50 durch die Zahl 100 ersetzt?
- Bei welcher Lichtstärke soll dein Haustier einschlafen?

Probiere verschiedene Werte aus.

Beachte: Dein Haustier überprüft die Helligkeit erst wieder, wenn es sein Schlafgeräusch und die anschließende Pause beendet hat. Es kann deshalb einen Moment dauern, bis es aufwacht.

## Schlafmütze oder Nachteule?
Manche Haustiere werden schon früh müde. Andere bleiben noch lange wach.

Entscheide selbst, wie dunkel es sein muss, damit dein Haustier einschläft.

Auch beim Schlafen ist jedes Haustier anders. Manche schnarchen laut, andere machen nur leise Geräusche.

- Welches Geräusch passt zu deinem Haustier?
- Wie kannst du einstellen, dass es häufiger oder seltener schnarcht?

Gestalte das Verhalten deines Haustiers nach deinen eigenen Vorstellungen.

## Dein Haustier bekommt Hunger
Schlafen allein reicht deinem Haustier nicht. Es braucht auch regelmäßig etwas zu essen.

Je länger dein Haustier nichts gegessen hat, desto hungriger wird es.

Aber wie kann sich der micro:bit merken, wie hungrig dein Haustier gerade ist?

## Der micro:bit kann sich etwas merken
Stell dir eine kleine Kiste vor, in der du einen Zettel mit einer Zahl aufbewahrst.

Auf der Kiste steht „Hunger“. Die Zahl auf dem Zettel gibt an, wie hungrig dein Haustier gerade ist.

Du kannst die Zahl jederzeit ablesen oder durch eine andere Zahl ersetzen.

Beim Programmieren nennt man eine solche Kiste eine Variable.

Eine Variable hat einen Namen und speichert einen Wert. Dieser Wert kann sich während des Programms verändern.

## Programmieren: Eine Variable erstellen
Öffne ``||variables:Variablen||`` und klicke auf „Erstelle eine Variable“.

Gib deiner Variable den Namen „Hunger“.

Jetzt findest du unter ``||variables:Variablen||`` neue Blöcke, mit denen du den Hungerwert speichern, verändern und abfragen kannst.

## Wie hungrig ist dein Haustier?
Wenn du dein Haustier anschaltest, soll es zunächst keinen Hunger haben.

Suche unter ``||variables:Variablen||`` den Block, mit dem du den Wert deiner Variable auf 0 setzen kannst.

Ziehe diesen Block in den Block ``||basic:beim Start||``.

```blocks
let Hunger = 0
Hunger = 0
```

## Dein Haustier zeigt dir seinen Hunger
Dein Haustier soll dir mitteilen können, wie hungrig es gerade ist.

Wenn du die Knöpfe A und B gleichzeitig drückst, soll der aktuelle Hungerwert angezeigt werden.

Nutze dafür den Block ``||input:wenn Knopf A+B geklickt||`` und den Block ``||basic:zeige Zahl||``.

Setze deine Variable „Hunger“ an die Stelle der Zahl.

```blocks
let Hunger = 0
input.onButtonPressed(Button.AB, function () {
    basic.showNumber(Hunger)
})
```

## Dein Haustier wird immer hungriger
Wenn dein Haustier längere Zeit nichts isst, bekommt es immer mehr Hunger.

Der Hungerwert soll deshalb alle 10 Sekunden um 1 größer werden.

Öffne ``||variables:Variablen||`` und suche den Block, mit dem du den Wert deiner Variable verändern kannst.

Nutze außerdem die Blöcke ``||basic:dauerhaft||`` und ``||basic:pausiere (ms)||``.

Erstelle dafür einen neuen Block ``||basic:dauerhaft||``. So kann dein Haustier unabhängig davon, ob es gerade schläft oder wach ist, immer hungriger werden.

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

Drücke die Knöpfe A und B gleichzeitig, um den Hungerwert anzuzeigen.

- Welchen Hungerwert hat dein Haustier direkt nach dem Anschalten?
- Welchen Hungerwert hat es nach 10 Sekunden?
- Welchen Hungerwert hat es nach 30 Sekunden?
- Welchen Hungerwert hat es nach einer Minute?
- Was musst du verändern, damit dein Haustier langsamer hungrig wird?

Überlege zuerst und überprüfe anschließend deine Vermutungen.

## Setzen oder verändern?
Du hast zwei unterschiedliche Blöcke für deine Variable kennengelernt.

Mit dem einen Block kannst du den Hungerwert auf eine bestimmte Zahl setzen.

Mit dem anderen Block kannst du den bisherigen Hungerwert vergrößern oder verkleinern.

Stell dir vor, dein Haustier hat gerade einen Hungerwert von 5.

- Was passiert, wenn du den Hungerwert auf 1 setzt?
- Was passiert, wenn du den Hungerwert um 1 veränderst?
- Was passiert, wenn du den Hungerwert um -1 veränderst?

```blocks
let Hunger = 5
Hunger = 1
Hunger += 1
Hunger += -1
```

## Füttere dein Haustier
Dein Haustier möchte natürlich auch gefüttert werden.

Wenn du Knopf B drückst, soll dein Haustier etwas zu essen bekommen. Dadurch soll sein Hungerwert um 2 kleiner werden.

Nutze dafür den Block ``||input:wenn Knopf B geklickt||`` und den Block zum Verändern deiner Variable.

Falls dein Haustier aus Teil 1 bereits eine besondere Fähigkeit für Knopf B besitzt, kannst du diese auf eine andere Eingabe verschieben.

```blocks
let Hunger = 0
input.onButtonPressed(Button.B, function () {
    Hunger += -2
})
```

## Probiere es aus!
Warte, bis dein Haustier einen Hungerwert von mindestens 4 hat.

Füttere es und überprüfe anschließend seinen Hungerwert.

- Was passiert, wenn du dein Haustier einmal fütterst?
- Was passiert, wenn du es mehrmals hintereinander fütterst?
- Was passiert, wenn du es fütterst, obwohl es keinen Hunger mehr hat?

Entdeckst du ein Problem?

## Dein Haustier ist satt
Wenn dein Haustier keinen Hunger mehr hat, soll sein Hungerwert 0 sein.

Im Moment kann der Hungerwert aber auch kleiner als 0 werden.

Das wollen wir verhindern.

Du hast bereits einen Block kennengelernt, mit dem dein Haustier eine Bedingung überprüfen kann.

Nutze diesen Block, um nach dem Füttern zu überprüfen, ob der Hungerwert kleiner als 0 ist.

Wenn das der Fall ist, soll der Hungerwert wieder auf 0 gesetzt werden.

```blocks
let Hunger = 0
input.onButtonPressed(Button.B, function () {
    Hunger += -2
    if (Hunger < 0) {
        Hunger = 0
    }
})
```

## Dein Haustier meldet sich
Bisher musst du selbst nachschauen, ob dein Haustier Hunger hat.

Ein echtes Haustier macht sich aber auch bemerkbar, wenn es hungrig ist.

Dein Haustier soll ein trauriges Gesicht zeigen, wenn sein Hungerwert größer als 5 ist.

Ist der Hungerwert nicht größer als 5, soll es ein glückliches Gesicht zeigen.

Nutze dafür einen Wenn-dann-sonst-Block.

```blocks
let Hunger = 0
if (Hunger > 5) {
    basic.showIcon(IconNames.Sad)
} else {
    basic.showIcon(IconNames.Happy)
}
```

## Schlafen oder Hunger?
Dein Haustier kann jetzt erkennen, ob es dunkel ist und ob es Hunger hat.

Aber welches Gesicht soll dein Haustier zeigen, wenn es gleichzeitig müde und hungrig ist?

Wir legen fest:

- Wenn es dunkel ist, soll dein Haustier schlafen und Schlafgeräusche machen.
- Wenn es hell ist und dein Haustier Hunger hat, soll es traurig schauen.
- Wenn es hell ist und dein Haustier keinen großen Hunger hat, soll es glücklich schauen.

Dafür kannst du einen Wenn-dann-sonst-Block in einen anderen Wenn-dann-sonst-Block hineinziehen.

## Programmieren: Bedingungen verschachteln
Suche den Wenn-dann-sonst-Block, mit dem dein Haustier überprüft, ob es schlafen soll.

Ziehe den Wenn-dann-sonst-Block für den Hunger in den Sonst-Bereich. Ersetze damit das bisherige Gesicht mit offenen Augen.

Jetzt überprüft dein Haustier seinen Hunger, wenn es wach ist.

Das schlafende Gesicht und die Schlafgeräusche bleiben im Wenn-dann-Bereich.

```blocks
let Hunger = 0
basic.forever(function () {
    if (input.lightLevel() < 50) {
        basic.showLeds(`
            . . . . .
            # # . # #
            . . . . .
            . . # . .
            . . . . .
            `)
        soundExpression.yawn.playUntilDone()
        basic.pause(2000)
    } else {
        if (Hunger > 5) {
            basic.showIcon(IconNames.Sad)
        } else {
            basic.showIcon(IconNames.Happy)
        }
    }
    basic.pause(200)
})
```

## Probiere es aus!
Dein Haustier hat jetzt eigene Bedürfnisse.

- Was passiert, wenn du dein Haustier längere Zeit nicht fütterst?
- Was passiert, wenn du ein hungriges Haustier fütterst?
- Was passiert, wenn du ein hungriges Haustier schlafen legst?
- Wird dein Haustier auch beim Schlafen hungriger?
- Was passiert, wenn es wieder aufwacht?

Überprüfe, ob sich dein Haustier so verhält, wie du es programmiert hast.

## Dein Haustier hat weitere Bedürfnisse
Du hast gelernt, wie du mit Variablen Informationen speichern und verändern kannst. Außerdem hast du gelernt, wie dein Haustier mithilfe von Bedingungen unterschiedliche Entscheidungen treffen kann.

Jetzt bist du gefragt!

Welche weiteren Bedürfnisse soll dein Haustier haben?

Vielleicht ...

- bekommt es Durst und möchte etwas trinken.
- langweilt es sich und möchte mit dir spielen.
- wird es traurig, wenn du es lange nicht streichelst.
- hat es eine bestimmte Menge an Energie.
- friert es, wenn es zu kalt wird.

Überlege dir:

- Welche Informationen muss sich dein Haustier merken?
- Welche Variablen benötigst du dafür?
- Wann sollen sich die Werte der Variablen verändern?
- Welche Bedingungen soll dein Haustier überprüfen?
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

## Dein einzigartiges Haustier
Dein digitales Haustier ist jetzt viel mehr als ein Gesicht auf dem micro:bit.

Es kann seine Umgebung wahrnehmen, sich Informationen merken und abhängig von seinem Zustand unterschiedlich reagieren.

Stelle dein Haustier den anderen vor und entdecke, welche Bedürfnisse und besonderen Eigenschaften ihre Haustiere haben.
