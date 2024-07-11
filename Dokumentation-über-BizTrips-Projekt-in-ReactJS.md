# **Welcome to the Trips_Project_ReactJS Wiki!** 🌐

### Einführung
📖 _In diesem Wiki von mir wird es hauptsächlich um die Umsetzung meines Projektes gehen, aber auch, welche Use-Cases (Funktionen/Features) es bietet und wie all diese grob funktionieren und über meine Webseite hinweg aufgebaut sind._

<hr/>

### Beschreibung meines Projektes / der Use-Cases
📝 Wenn es um die Use-Cases geht, so kann ich sagen, dass ich mir erst einmal überlegt habe, eine ganz normale Reisewebseite zu machen, sodass wenn man diese Webseite öffnet/startet, dass man direkt als "User/Kunde" und somit auch ohne irgendwelche Komplikationen anfangen kann, seine Trips zu buchen und diese dann eben so zu planen, dass der Flug, die Zahlungsmethode, die Anzahl der Personen usw. in dieser Buchung gesichert und so auch der Trip geplant werden kann. Das wäre die Idee gewesen, die praktische Umsetzung wäre es aber gewesen, dann verschiedene "Cards" auf der Homepage zu erstellen, die man dann anklicken kann (je nach Card anderer Trip) und diese so spezifisch auswählt und bearbeitet, also wie vorher schon gesagt solche Dinge, wie das Transportmittel, die Zahlungsmethode, die Anzahl Personen usw. Dies sollte dann entweder gespeichert werden können (oder eben abgesendet werden können) und anstatt, dass noch einmal ein komplexer Handle folgt, sollte es einfach ein Alert angezeigt werden von wegen der Trip sei gebucht worden. Dies wäre dann eben die Grundidee gewesen.

💡 Die ganze oben beschriebene Idee war meine allererste und ich fand diese auch tatsächlich sehr gut und wegen der Zeit für dieses Projekt auch angemessen, bin aber etwas skeptisch gewesen, ob dies wirklich gut genug für mein Projekt oder eben die Note, die ich darauf bekommen würde, wäre. Aus diesem Grund habe ich mich dazu entschieden, meine Idee zwar im Grossen und Ganzen so stehen zu lassen und dies auch wirklich so umzusetzen, habe da aber noch ein wenig Funktionen hinzugefügt. Eine Funktion, die ich besser fand, war es, anstatt direkt jeden der darauf zugreift direkt als "User/Kunde" zu bezeichnen, eher eine Loginform mache und man sich dann dort entweder als Admin oder User anmelden konnte. Diese Rollenverteilung fand ich auch deshalb besser, weil es auch realistischer wirkt und ein Unterschied zwischen Kunden und den Betreibern (Admins) der Webseite gemacht wird. Mit dieser Implementation war ich dann aber noch nicht fertig, denn was diese Rollenverteilung & Anmeldung auch bietet, ist einmal eine normale Homepage zu haben (Zugang als User/Kunde), bei der man dann normal buchen und planen kann, aber zudem auch als Admin die verschiedenen Trips verwalten und darauf genialerweise die CRUD-Methoden anwenden kann. Und natürlich sollte daraufhin irgendwo angezeigt werden, ob man als User/Kunde unterwegs ist, oder eben als Owner/Admin.

<hr/>

### Das Vorgehen & die Planung
🗂️ Nun, die Arbeitsaufteilung ist sehr schnell beschrieben, ich habe nämlich in keiner Gruppe, sondern ganz alleine an diesem Projekt gearbeitet. Der Grund dafür ist aber nicht, weil keiner mit mir machen wollte oder alle Personen schon vergeben waren, sondern, weil ich einfach lieber alleine an solchen "grösseren" Projekten arbeite, wenn man das überhaupt so sagen kann. Es liegt einfach an der Verteilung und damit auch der Verantwortung über gewisse Projektteile, was ich mir jetzt nicht wirklich antun wollte, da das Projekt an sich schon eine stressige Sache ist und ich dort einfach nicht noch mehr Last haben wollte, also von wegen ich muss diesen Teil machen, der andere macht das Andere, aber hat es dann vergessen oder einfach nicht gemacht usw. Sowas wollte ich halt einfach nicht haben. Und zudem kann ich alles selber bestimmen und beruhe nicht noch auf den Entscheidungen des anderen Mitglieds.

🛠️ Die Planung ist dann wiederum so abgelaufen, wie eigentlich schon in der Beschreibung meines Projektes ganz am Anfang beschrieben. Trotz dessen werde ich dies hier noch einmal näher erläutern; Es war eben so, dass ich mir erst einmal überlegt habe, wie ich das Ganze aufbauen soll, also mit dem "Landing" auf der Homepage als normaler User/Kunde und woraufhin man dann direkt Trips buchen kann. Dies habe ich so auch schon angefangen (das Design habe ich einfach spontan nach meiner Laune und/oder meinem Geschmack angewandt) und die Idee, dann eine Loginform zu erstellen und darüber dann auf einen von zwei Fällen mit dem DOM--React-Router zu routen. Heisst, entweder man meldet sich ganz am Anfang als User an, dann wird man auf eine Page geroutet, bei der man ausschließlich Trips buchen und anpassen kann, oder man meldet sich als Admin an und routet dann aber nicht auf die selbe Seite, sondern auf eine modifizierte Version, also eine, bei der man die verschiedenen CRUD-Methoden anwenden kann, sprich Trips zu erstellen, zu löschen, zu updaten (mit neuem Content) oder eben einfach andere Trips einzulesen. Der Benutzer könnte dann eben nur einlesen und diese planen und buchen.

Mit der oben beschriebenen Planung wollte ich also dann ans Projekt vorgehen und habe erst einmal mit dem Designen vom Header oder der Navigationsbar begonnen. Dies war ja mit das Leichteste, einfach das Logo mit einem onClick-Handler machen, der dich dann zurück zum Login routet, einen Titel und dann noch den Status des Logins, also ob man als User oder Admin eingeloggt ist, einfach damit man Bescheid weiß.

📌 Den Footer habe ich direkt danach gemacht und ihn einfach ganz am Ende der jeweiligen Seiten gepackt. Dort habe ich einfach etwas mit Copyright reingeschrieben, was jetzt auch einfache und schnelle Arbeit gewesen ist.

Dann kam natürlich der Main Content und den habe ich besonders benutzerfreundlich und übersichtlich gestaltet. Hier habe ich einfach die bestehenden Cards genommen, die man in der Vorlage bekommen hat und habe diese so umdesignt, dass es wie eben schon gesagt benutzerfreundlicher und vor allem moderner und "clean" aussieht, wenn man versteht.

Die Idee mit dem Login kam, wie ich schon einmal erwähnt habe, etwas später, weshalb ich den DOM-React-Router noch einmal im index.js umändern musste, sodass er einen direkt auf die Login-Komponente führt, falls jemand die Webseite aufrufen sollte. Beim Login habe ich es, um es einfacher zu halten, einfach zwei Benutzer mit Email und Passwort in der jsonDB erstellt. Wenn man sich also einloggen will, muss man als User zum Beispiel die Email: example@user.ch und auch das Passwort: user eingeben, um dann als User weitergeleitet zu werden. Beim Admin werde ich das nicht verraten, ist aber jetzt wirklich überhaupt nicht sicher, wenn man für ein paar Sekunden darüber nachdenkt, dann kann man das auch ganz schnell und leicht knacken. Es wird hier also beim Login mit der jsonDB kommuniziert und so eben autorisiert und angemeldet. Eine große Herausforderung war es dann aber auch, zwischen den verschiedenen Rollen zu unterscheiden und so eben auch andere Homepages zu rendern, beide aber trotzdem abhängig voneinander.

<hr/>

### Schlusswort
🎉 Somit hat es aber alles geklappt; Ich habe beim Starten eine Loginform, die valide und vordefinierte Logindaten prüft und dich demnach entweder auf die Adminseite routet, bei der man die verschiedenen CRUD-Methoden anwenden kann, die dann auch eben für den User sichtbar werden, oder man sich direkt als User anmeldet und dann direkt die von dem Admin / den Admins verwalteten Trips buchen und nach seinen Vorstellungen und Bedürfnissen kaufen kann. Dabei habe ich vier verschiedene Komponenten gebraucht; Login.jsx, Main.jsx, Header.jsx & Footer.jsx. Für das Backend habe ich einfach die vorhandene jsonDB geklont und die Logindaten, wie auch die Daten der Cards in welcher die Trips gehandhabt werden, gespeichert.

<hr/>

### Sonstiges
🧠 Ich persönlich finde, dass solche Projekte zwar besser als Theorietests sind, aber gleichzeitig auch stressiger sind, da man hier richtigen Zeitdruck (aus irgendeinem Grund immer so bei mir) hat und demnach nicht so, naja ich sage mal "professionell" arbeiten kann.

🎓 Aber ja, ansonsten finde ich solche Projekte spannender und auch besser als herkömmliche Tests, da man hier auch pure Praxis anwenden muss und so wirklich etwas Gutes dazulernen kann. Ich sag nur; Learning by doing!

<hr/>

### Bilder & Skizzen 🖼️
#### Homepage as Admin
![image](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/a2b3b579-6ec1-42c3-a32d-4b6c55b9ffe0)
#### Login-Page
![image](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/2eb78cea-8076-491b-b9cb-3b5e054d7a19)
#### Lightmode Login
![Screenshot 2024-07-11 095839](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/850e52dd-ae31-478c-9d77-8da3910bf60c)
#### Darkmode Login
![Screenshot 2024-07-11 095858](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/8669f375-39c9-442d-9681-34dd598d9725)
#### Logged in as Admin
![Screenshot 2024-07-11 104334](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/355c1042-9e5e-4846-8574-80506d9d9960)
![Screenshot 2024-07-11 104406](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/d6d16977-15cb-45e4-8e3d-72a2f530a687)
#### Logged in as User
![image](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/9c393f40-919e-4e9d-b2b3-a05d11192675)
#### Rent a Trip as User
![Screenshot 2024-07-11 104719](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/4e25102e-a7af-441a-a83b-3f369165195c)
![Screenshot 2024-07-11 104735](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/8abf105c-3f9a-4475-b061-8556146eb5a1)
#### As Admin on a Card
![Screenshot 2024-07-11 104942](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/0c39ba28-ff7d-48bc-8d4b-edc138622958)
#### Editing Card as Admin
![Screenshot 2024-07-11 105004](https://github.com/AdminGodZ/Trips_Project_ReactJS/assets/159120313/12e5b1a2-1dda-4e00-b50e-b5b7e8b411ef)
