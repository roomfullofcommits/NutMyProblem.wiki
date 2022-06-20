# Jira Guide
In Jira organisieren wir unsere Aufgaben. 

## Aufgabentypen
Für unterschiedliche Anforderungen existieren unterschiedliche Aufgabentypen.

## ![image](https://user-images.githubusercontent.com/99999855/174621502-b47b0d9d-2f0f-454d-b4c2-8459a1fb9cab.png) ![image](https://user-images.githubusercontent.com/99999855/174621670-e0a13031-5844-4ecc-96e4-59fe37f6aab8.png)

**Art** und **Tech** sind Aufgabentypen für Arbeiten in der Engine. Der Workflow ist gleich für beide. Wenn eine Aufgabe erstellt wird, hat sie den Status _Open_. Wird mit dem Bearbeiten der Aufgabe begonnen, muss zunächst ein Branch auf Github erstellt werden. Die Aufgabe wird dann auf den Status _Branch Created_ gestellt. Dieser Status dient hauptsächlich als Erinnerung, damit es nicht zu Problemen mit Github kommt. Sobald an der Aufgabe gearbeitet wird, wird der Status auf _In Progress_ gestellt. Ist die Aufgabe abgeschlossen, muss eine Pull Request erstellt werden, dann wird der Status auf _In Review_ gestellt. Dadurch wird die Aufgabe automatisch an den Tech Lead übertragen, der überprüft, ob der Branch sicher gemerged werden kann. Funktioniert alles, wie es soll, merged der Tech Lead den Branch in den Main Branch und markiert die Aufgabe als _Done_.
Die Aufgabe kann auch jederzeit abgebrochen und neu geöffnet werden.

![image](https://user-images.githubusercontent.com/99999855/174622171-2652439d-8072-4a3d-8e9d-75caccddac2e.png)


## ![image](https://user-images.githubusercontent.com/99999855/174624795-f1984c07-e8f1-414b-af04-f07a0324d1d1.png)

**Bug** ist ein Aufgabentyp zum Festhalten von Bugs. Er hat den gleichen Workflow wie **Tech** und **Art**, bekommt jedoch beim Erstellen eine Standardbeschreibung, die noch bearbeitet werden muss.

![image](https://user-images.githubusercontent.com/99999855/174625193-87a92a47-4524-4297-b14e-f1900789da9d.png)

## ![image](https://user-images.githubusercontent.com/99999855/174625456-f196a7b5-0183-4b07-a30d-79a933ccbbf8.png)

**Not Engine** ist ein Aufgabentyp für alles, was nicht in der Engine stattfindet. Weil für diese Aufgaben kein Branch erstellt werden muss, ist der Workflow deutlich simpler.

![image](https://user-images.githubusercontent.com/99999855/174625995-18cdd796-3e01-459c-8110-b9d4e674776d.png)
