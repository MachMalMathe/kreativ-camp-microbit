# Mein digitales Haustier – Teil 2
### @explicitHints true

## Dein Haustier braucht dich!
Dein Haustier kann bereits blinzeln, sich freuen, kichern und vielleicht sogar besondere Kunststücke machen.

Aber ein echtes Haustier hat auch Bedürfnisse.
Jetzt bringst du deinem Haustier bei, selbst zu erkennen, wann es schlafen möchte.

## Dein Haustier wird müde
Wenn es abends dunkel wird, werden viele Haustiere müde und schlafen ein. Wenn es morgens wieder hell wird, wachen sie auf.

Auch dein digitales Haustier soll erkennen können, ob es hell oder dunkel ist.
Aber woher weiß der micro:bit, wie hell es in seiner Umgebung ist?

## Der Helligkeitssensor
Der micro:bit kann die Helligkeit seiner Umgebung messen. Dafür nutzt er seine LEDs, also die kleinen Lichter, als Helligkeitssensor.

## Der Helligkeitssensor
Der micro:bit gibt die gemessene Helligkeit als Zahl zwischen 0 und 255 an.
- 0 bedeutet: Es ist sehr dunkel.
- 255 bedeutet: Es ist sehr hell.
Je heller es ist, desto größer ist die Zahl.

## Programmieren: Helligkeit messen
Öffne ``||input:Eingabe||`` und suche den Block ``||input:Lichtstärke||``.

Öffne anschließend ``||basic:Grundlagen||`` und suche den Block ``||basic:zeige Zahl||``.

Setze den Block ``||input:Lichtstärke||`` an die Stelle der Zahl im Block ``||basic:zeige Zahl||``.

## Programmieren: Helligkeit messen
Damit der micro:bit **immer wieder** die Helligkeit misst und anzeigt, benötigst du die Kiste ``||basic:dauerhaft||``.
Setze den eben erstellten Block ``||basic:zeige Zahl||`` in die die Kiste ``||basic:dauerhaft||``.

#### ~ tutorialhint
```blocks
basic.forever(function () {
    basic.showNumber(input.lightLevel())
})
```
####

## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

- Welche Zahl wird angezeigt, wenn der micro:bit auf dem Tisch liegt?
- Was passiert, wenn du die LEDs mit deiner Hand abdeckst?
- Was passiert, wenn du den micro:bit ins Licht hältst?

Finde heraus, welche Werte der micro:bit in unterschiedlichen Situationen misst.

## Wann soll dein Haustier schlafen?
Dein Haustier soll einschlafen, wenn es dunkel wird.
Aber ab wann ist es für dein Haustier dunkel genug?

Wir legen zunächst fest: Wenn die gemessene **Lichtstärke kleiner als 50** ist, soll dein Haustier schlafen.

## Dein Haustier trifft eine Entscheidung
Bisher hast du programmiert, dass dein Haustier etwas macht, wenn du einen Knopf drückst oder das goldene Logo berührst.
Jetzt soll dein Haustier selbst überprüfen, ob es etwas machen soll.

Dafür gibt eine neue Kiste: die **Wenn-dann-Kiste**.
Mit dieser Kiste kannst du eine Bedingung festlegen. Nur wenn die Bedingung erfüllt ist, werden die Anweisungen in der Kiste ausgeführt.

## Programmieren: Wenn ... dann ...
Öffne ``||logic:Logik||`` und suche die Kiste ``||logic:wenn dann||``.

In diese Kiste kannst du eine Bedingung einsetzen.

## Programmieren: Wenn ... dann ...
Deine Bedingung lautet: **Die Lichtstärke ist kleiner als 50**.

Öffne erneut ``||logic:Logik||`` und suche den Block ``||logic:0 = 0||``. 
Mit diesem Block kannst du zwei Werte miteinander vergleichen.

Setze den Block ``||input:Lichtstärke||`` auf die linke Seite und die Zahl 50 auf die rechte Seite.

#### ~ tutorialhint
```blocks
basic.forever(function () {
if (input.lightLevel() = 50) {

}
})
```
####

## Programmieren: Wenn ... dann ...
Klicke auf den kleinen Pfeil neben dem Gleichheitszeichen und wähle das **Kleiner-als-Zeichen (<)** aus.

Setze den Vergleichsblock anschließend als Bedingung in die Kiste ``||logic:wenn dann||`` ein.

#### ~ tutorialhint
```blocks
basic.forever(function () {
if (input.lightLevel() < 50) {

}
})
```
####

## Programmieren: Dein Haustier schläft ein
Wenn die Bedingung erfüllt ist, soll dein Haustier seine Augen schließen.
In die Wenn-dann-Kiste musst du die Anweisung einfügen, dass dein Haustier die Augen schließt.

Hast du eine Idee, wie das geht? 
Tippe auf die Glühbirne, wenn du Hilfe brauchst. 

#### ~ tutorialhint
Öffne ``||basic:Grundlagen||`` und nutze den Block ``||basic:zeige LEDs||``.

Gestalte das Gesicht deines schlafenden Haustiers und ziehe es in die Wenn-dann-Kiste.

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
#### 

## Programmieren: Schlafgeräusche
Dein Haustier schläft tief und fest. Das soll man nicht nur sehen, sondern auch hören können!

Öffne ``||music:Musik||`` und suche den Block zum Abspielen eines Geräuschs.
Wähle ein Geräusch aus, das zu deinem schlafenden Haustier passt.

## Programmieren: Schlafgeräusche
Ziehe den Block unter das schlafende Gesicht in die Wenn-dann-Kiste.

#### ~ tutorialhint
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
}
```
####
## Programmieren: Schlafgeräusche
Damit dein Haustier nicht ununterbrochen Geräusche macht, soll es zwischen den Geräuschen zwei Sekunden warten.

Hast du eine Idee, wie das geht? 
Tippe auf die Glühbirne, wenn du Hilfe brauchst. 

#### ~ tutorialhint
Öffne ``||basic:Grundlagen||`` und suche den Block ``||basic:pausiere (ms)||``.

Ziehe den Block unter das Schlafgeräusch in die Wenn-dann-Kiste.

Erinnerst du dich? 1000 Millisekunden entsprechen einer Sekunde.

**Welche Zahl musst du einstellen, damit dein Haustier zwei Sekunden wartet?**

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
####
## Programmieren: Helligkeit überprüfen
Dein Haustier weiß jetzt was es tun soll, wenn es dunkel ist. Es weiß aber noch nicht, wann es die Helligkeit überprüfen soll.
Dein Haustier soll nicht nur einmal überprüfen, ob es hell oder dunkel ist. Es soll die Helligkeit **immer wieder** überprüfen.

Hast du eine Idee, wie das geht? 
Tippe auf die Glühbirne, wenn du Hilfe brauchst. 

#### ~ tutorialhint
Ziehe deine Wenn-dann-sonst-Kiste in die Kiste ``||basic:dauerhaft||``. So wird die Helligkeit dauerhaft, **immer wieder**, überprüft.

Entferne den Block, mit dem du bisher die Lichtstärke als Zahl angezeigt hast.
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
    })
```
#### 

## Probiere es aus!
Teste die Simulation des micro:bits. Funktioniert dein Programm so wie du es möchtest?
  
## Aufwachen
Dir ist bestimmt aufgefallen, dass die Augen deines Haustiers immer geschlossen bleiben. 
Auch dann, wenn es wieder heller wird. 
Das ändern wir.

## Programmieren: Aufwachen
Wenn es wieder hell wird, soll dein Haustier seine Augen öffnen.
Dafür kannst du deine Wenn-dann-Kiste erweitern.

Klicke auf das kleine Plus am Wenn-dann-Block. Dadurch erscheint ein neuer Bereich: **sonst**
Hier kannst du festlegen, was passieren soll, wenn die Bedingung **nicht erfüllt** ist.

## Programmieren: Aufwachen
Gestalte ein Gesicht mit offenen Augen und füge es in den sonst-Bereich ein.

#### ~ tutorialhint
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
####
## Probiere es aus!
Verbinde den micro:bit und lade dein Programm herunter.

- Was passiert, wenn du dein Haustier abdeckst?
- Welche Geräusche macht dein Haustier beim Schlafen?
- Was passiert, wenn du deine Hand wieder wegnimmst?
- Was passiert, wenn du die Zahl 50 durch die Zahl 100 ersetzt?
- Bei welcher Lichtstärke soll dein Haustier einschlafen?

Probiere verschiedene Werte aus.

Beachte: Dein Haustier überprüft die Helligkeit erst wieder, wenn es sein Schlafgeräusch und die anschließende Pause beendet hat. Es kann deshalb einen Moment dauern, bis es aufwacht.

## Programmieren: Schlafmütze oder Nachteule?
Manche Haustiere werden schon früh müde. Andere bleiben noch lange wach.
Entscheide selbst, **wie dunkel es sein muss**, damit dein Haustier einschläft.

#### ~ tutorialhint

Schau dir die Bedingung in deiner Wenn-dann-sonst-Kiste an.

Bisher schläft dein Haustier ein, wenn die Lichtstärke kleiner als 50 ist.

```blocks
if (input.lightLevel() < 50) {

} else {

}
```

Verändere die Zahl 50.

- Welche Zahl musst du wählen, damit dein Haustier schon einschläft, wenn es noch etwas heller ist?
- Welche Zahl musst du wählen, damit dein Haustier erst einschläft, wenn es besonders dunkel ist?

Probiere verschiedene Werte aus.

####

## Programmieren: Lautstärke
Auch beim Schlafen ist jedes Haustier anders. Manche schnarchen laut, andere machen nur leise Geräusche.

**Wie kannst du einstellen, wie laut oder leise dein Haustier schnarcht?**

Gestalte das Verhalten deines Haustiers nach deinen eigenen Vorstellungen.

#### ~ tutorialhint
Öffne ``||music:Musik||`` und suche den Block ``||music:setze Lautstärke auf||``.

Ziehe diesen Block vor den Block, der das Schlafgeräusch abspielt.

Du kannst die Lautstärke mit einer Zahl zwischen **0 (stumm)** und **255 (am lautesten)** einstellen.

```blocks
music.setVolume(100)
soundExpression.yawn.playUntilDone()
```

Probiere verschiedene Werte aus und entscheide, welche Lautstärke zu deinem Haustier passt.

####

## Dein Haustier, deine Ideen!

Dein Haustier kann jetzt erkennen, wann es Zeit zum Schlafen ist. Aber vielleicht hat dein Haustier noch ganz besondere Schlafgewohnheiten?

Lass deiner Kreativität freien Lauf und erweitere dein Programm.

## Dein Haustier, deine Ideen!
Vielleicht ...

- gähnt dein Haustier, bevor es einschläft.
- zeigt dein Haustier eine kleine Animation, während es träumt.
- schnarcht dein Haustier mal laut und mal leise.
- freut sich dein Haustier, wenn es wieder aufwacht.
- erschrickt dein Haustier, wenn es im Schlaf geschüttelt wird.
- möchte dein Haustier mit einem besonderen Geräusch geweckt werden.

Entdecke dazu auch neue Blöcke in den verschiedenen Kategorien. Einige zusätzliche Blöcke stehen dir nun zur Verfügung.

Überlege dir:
- **WAS** soll dein Haustier machen?
- **WANN** soll es das machen?

Programmiere deine eigenen Ideen und probiere sie aus!

```ghost
basic.showIcon(IconNames.Happy)
basic.showString("Zzz")
basic.clearScreen()
basic.pause(1000)
music.setVolume(100)
soundExpression.yawn.playUntilDone()
soundExpression.happy.playUntilDone()
input.onGesture(Gesture.Shake, function () {})
input.onSound(DetectedSound.Loud, function () {})
input.soundLevel()
input.onButtonPressed(Button.A, function () {})
randint(0, 255)
for (let index = 0; index < 4; index++) {}
if (true) {}
```
