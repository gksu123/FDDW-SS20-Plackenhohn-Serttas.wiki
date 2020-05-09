# Stand 29.04.2020
Bisher hat jeder selbstständig versucht die Fragen von Kuhn zu beantworten. Heute haben wir uns Telefonisch ausgetauscht und sind einige Fragen durchgegangen. Danach haben wir die Anwendungslogik gemacht und offiziell mit dem Codieren angefangen. Wir haben die API für Wetter und für das Verkehr und versuchen es in unser Programm einzubinden.

# Stand 30.04.2020
Heute hatten wir eine Vorlesung in FDDW und konnten uns in den ca. 2 Stunden am Ende noch mal austauschen und weiter an dem Projekt arbeiten. Dabei war Mario eine große Hilfe, da wir mit ihm ebenfalls noch mal über unser Projekt sprechen konnten und dadurch wissen, woran wir noch arbeiten müssen bzw. wo wir Fehler hatte.
Im Nachhinein haben wir die Anwendungslogik ergänzt, sowie mit dem Codieren weitergemacht. 

# Stand 01.05.2020
Heute haben wir den ganzen Tag weiter an dem Projekt gearbeitet und codiert.
Da wir beim Meilenstein 1 Verständisprobleme hatten, haben wir für den Meilenstein1 die Aufgabe falsch gelöst, indem wir nur durch Abfrage eines Ortes, direkt das Wetter erhalten haben. Deshalb haben wir beim codieren damit begonnen, die Aufgabe zu lösen und haben dies jetzt mit dem Wetter geschafft.
Wir haben jetzt einen Enduser, der eine Stadt angeben kann und nach belieben die dazugehörigen Wetterdaten anzeigen lassen kann. Die gewählte Stadt wird an den Weather-monitor gesendet, der erhält diese und sendet die Wetterdaten dieser Stadt anhand der OpenWeather Api an den Enduser.

Ebenfalls haben wir es geschafft, dass unser System eine Nachricht an einen gewählten Discordchannel schicken kann. Hierbei haben wir uns dafür entschieden, eine Nachricht direkt an ein Channel und nicht an eine Person privat zu schicken, da wir davon ausgehen, dass die Familienmitglieder, die Discord besitzen zusammen einen Channel haben, um sich dort austauschen zu können.

Außerdem haben wir damit begonnen, das gleiche wie OpenWeather mit der OpenStreetMap zu machen.

# Stand 02.05.2020
Heute haben wir den ganzen Tag wieder weiter an dem Projekt gearbeitet und codiert.
Wir haben Discord bei unserem Enduser eingebaut, sodass wenn man die Wetterdaten für eine beliebige Stadt abfragt, dass diese an einen Channel weitergleitet werden. 

Das gleiche haben wir auch bei unserer Verkehrs API hinbekommen. Das einzige Problem hierbei ist, dass wir die eingegebe Stadt leider nicht in Koordinaten umwandeln können. Wir haben jetzt vorübergehend konstante Koordinaten eingegeben, werden aber als nächstes daran arbeiten die Koordinaten mithilfe einer anderen API zu konvertieren.

# Stand 03.05.2020
Heute haben wir wieder den ganzen Tag am Projekt gearbeitet.
Zuerst haben wir damit begonnen, noch mal zu versuchen, die Städte in Koordinaten zu bekommen, aber da haben wir leider immer noch Probleme.

Danach haben wir damit weitergemacht, dass immer nur, nach dem sich die Temperatur geändert hat, die Wetterdaten ausgegeben werden sollen. Dies haben wir in einer Test_Version gemacht, was auch geklappt hat. Morgen bauen wir das in unser System ein.

Ebenfalls haben wir heute noch an dem theoretischen Teil gearbeitet und Fragen beantwortet die wir noch nicht hatten und uns die Texte noch mal durchgelesen, um ein besseres Verständis zu erhalten.

# Stand 07.05.2020

Wir haben uns alternative Traffic Api's angeschaut und uns auf verschiedenen Platformen angemeldet. Dennoch konnten wir nicht das richtige finden und Anwenden.
Aktuell Nutzen wir immer noch die OpenStreetMap API und lassen uns nur die Zeit und Distanz anzeigen. Anhand der Zeit kann man wenigstens sehen wie lange man für die Stecke von A nach B aktuell braucht.
Das Problem ist hier wieder, dass wir die Städte nicht wie gewünscht in Koordinaten umwandeln und dem OpenStreetMap übergeben können. Leider geben wir dem API feste Koordinaten an. Nur Fahrzeug können wir Optional übergeben.

Weather-Monitor funktioniert jetzt einwandfrei. Wir geben im Enduser App die aktuelle Temperatur aus. Im Hintergrund steht beim Weather-Monitor nur so lange "wait.." bis sich das Wetter dann wieder ändert. Falls sich die Temperatur ändert übergeben wir den Wert wieder an den Enduser.

Wir können alle unsere Ausgaben in Discord ausgeben, haben dort aber Probleme bei der Eingabe. Wir haben nochmal eine Test Datei erstellt wo wir die Eingabe über Discord versucht haben. Aber auch da, muss der Nutzer die Eingabe zuerst auf dem Terminal machen und dann anschließend auf Discord erneut eingeben.

Wir werden aber die Gelegenheit dazu Nutzen, unser Programm bis zum 10.05. zu erweitern.

# Stand 08.05.2020

Wir haben uns noch mal mit dem Thema Discord beschäftigt und versucht dies zu löse. Da wir da noch ein paar Probleme hatten, haben wir uns an Mario gerichtet und mit ihm ausgemacht, dass wir uns am 09.05.2020 mit ihm im Zoom zu treffen.

Da unsere Architektur noch nicht ganz richtig war, haben wir uns noch mal an die Architektur gesetzt und diese verbessert. 


# Stand 09.05.2020

Heute haben wir uns mit Mario im Zoom getroffen, wobei er uns mit Discord geholfen hat.
Jetzt können wir über Discord Städte eingeben und Wetter, sowie Traffic-Daten erhalten, ohne das wir eine zusätzliche Eingabe über das System machen müssen.

Ebenfalls haben wir Mario unsere Architektur gezeigt und er hat uns Tipps gegeben, was wir noch besser machen können. 
Dies haben wir auch gemacht.
