## Branches
Ein Branch ist eine Kopie des Projekts, an der gearbeitet werden kann, ohne das Original (den Main/Master Branch) zu verändern. Auf diese Weise können mehrere Personen gleichzeitig an einem Projekt arbeiten. Dabei steht ihnen immer die neueste funktionierende Version zur Verfügung und Konflikte durch verändern der gleichen Datei können vermieden oder einfach gelöst werden. 

![github-flow](https://user-images.githubusercontent.com/99999855/174754992-58aaa66e-f9f5-43d3-8de7-fbc8e92c8592.png)

### Erstellen eines Branches

Wenn die Arbeit an einer Aufgabe vom Typ Art, Tech oder Bug begonnen wird, muss dafür ein neuer Branch erstellt werden. 

![image](https://user-images.githubusercontent.com/99999855/174764973-3064350b-5846-4660-ad5e-95e16c561bdf.png)

Für die Benennung: Branches werden immer nach dem Schema `JIRA-KEY-Name-des-Branches` benannt. Beispiel: `NUT-64-Weapon-Drops`. Der Jira-Key ist bei der geöffneten Aufgabe oben zu finden, bzw. in der Backlog-Ansicht links des Namens.

![image](https://user-images.githubusercontent.com/99999855/174758977-c3a4e00d-349e-48b7-bc69-79cce2aaeac1.png) ![image](https://user-images.githubusercontent.com/99999855/174759243-e11da6f9-87c7-4547-9b56-fad4157769da.png)

Diese Bennennung ist wichtig für die Integration von Github in Jira. So erscheinen die Branches und Commits in der zugehörigen Aufgabe und können auch später noch zugeordnet werden.

![image](https://user-images.githubusercontent.com/99999855/174760388-c7fe2bc4-77c0-482b-b841-a644f1480649.png)

Wichtig: Neu erstellte Branches sollten auch veröffentlicht werden, es sei denn, sie sind nicht für das Projekt relevant, sondern nur zum Testen. 

![image](https://user-images.githubusercontent.com/99999855/174765068-3882f7e7-db84-4bc7-8142-16431d253313.png)

## Commits

Wurde ein Branch erstellt, kann losgearbeitet werden. Alle Veränderungen werden nur lokal gespeichert, um die Arbeit mit dem Team zu teilen, muss **committed** werden.

Auf der linken Seite der Github App werden alle veränderten Dateien aufgelistet. Durch Klicken auf einen Eintrag können (bei Text) alle Veränderungen angezeigt werden.  
Unten befinden sich zwei Textfelder für den **Namen des Commits** und eine **Beschreibung**. Der Name sollte nach dem Schema `JIRA-KEY Was sich verändert hat` gewählt werden. Debei sollte bedacht werden, dass der Commit später einer in einer langen Liste ist, es sollte also möglichst schnell ersichtlich sein, was passiert ist. Also: Möglichst kurze, aussagekräftige Namen. Es können auch mehrere Commits pro Branch erstellt werden.  
In der Beschreibung kann ausführlich dargestellt werden, was gemacht wurde, eventuell auch, was noch gemacht werden muss oder welche Probleme es gibt.

![image](https://user-images.githubusercontent.com/99999855/174769266-7d871a7f-7c1d-4441-89ab-19dbf529c636.png)

Ist alles ausgefüllt, kann durch Klick auf `Commit to [Branch Name]` der Commit bestätigt werden. Achtung: Zu diesem Zeitpunkt ist der Commit noch nicht online für die anderen Teammitglieder verfügbar und kann auch noch rückgängig gemacht werden. Erst durch Klicken auf `Push origin` werden die Änderungen online gespeichert.

![image](https://user-images.githubusercontent.com/99999855/174772373-b42b440f-cb4b-4925-959c-4fe4e2bce1af.png)

## Pull Requests

Wenn eine Aufgabe abgeschlosssen ist, muss eine Pull Request gestellt werden. Eine Pull Request ist eine Anfrage, dass der Branch mit dem Main Branch gemerged wird. Dadurch werden die Commits aus diesem Branch in den Main Branch übernommen, sodass neue Branches auch auf dem neuesten Stand sind.  
Der Tech Lead überprüft dann, ob alles richtig funktioniert und löst eventuelle Konflikte.