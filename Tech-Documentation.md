Das ist die Tech Documentation, eine kurze Erklärung und Beschreibung der verschiedenen Skripts im Projekt.
Es werden noch Beschreibungen wichtiger Funktionen hinzugefügt.

## GameManager

Dieses Skript ist angehängt an des GameObject GameManager. Es kontrolliert den Ablauf des Spiels und die Anzeige der Szenen.

## playerController

Für die Steuerung des Spielers über die verschiedenen Eingabemethoden. Dafür wird das Unity InputSystem benutzt.

## playerAnimationController

Kontrolliert, welche Animationen wann für den Spieler abgespielt werden. Hat ein Enum für alle player states (walking, sprinting,...).
Pro Waffe gibt es ein Dictionary, das diese States in die Namen der Animationsclips übersetzt. Auf diese Weise müssen nicht im Code selbst die Namen benutzt werden, die, weil sie Strings sind, debugging schwerer machen. 

![image](https://user-images.githubusercontent.com/99999855/176671441-afc19e08-1651-4583-82ea-f7920aac9336.png)

## Weapons

Beinhaltet eine Klasse pro Waffe, in der die Angriffsfunktion bearbeitet werden kann. playerController greift darauf zu, damit der Spieler angreifen kann.

## EnemyController & EnemyAttack

Wird mit Einführen neuer Gegner überarbeitet und Namen werden geändert

## ColliderScript

Hängt am GameObject WeaponCollider, kontrolliert dessen Collider. So können spontan Collider für Angriffe von Spieler, Gegner und Spielwelt erschaffen werden, die dem gewünschten Objekt Schaden zufügen. Dies geschieht mit switches in `OnTriggerEnter2D()`.

## DamageHandler

Kümmert sich um Schaden an Spieler oder Gegnern, der von anderen Scripts, wahrscheinlich ColliderScript, ausgelöst wird. Dies passiert mit `HandleDamage`.

## WeaponDropManager

Hängt am GameObject WeaponDrop. Kontrolliert das angezeigte Sprite und speichert den WeaponType. Dieser muss mit `SetType()` gesetzt werden.
Der Drop soll von Gegnern, nachdem sie besiegt wurden, fallengelassen werden. Der Spieler hebt ihn auf und bekommt die Waffe des Gegners.

## CameraManager

Verantwortlich für die Steuerung der Kamera, später wichtig für dynamische Kameraführung.

## UIManager & EnemyUIManager

Kontrollieren das aktuell provisorische Text UI. Werden vielleicht später für überarbeitetes UI weiterentwickelt.