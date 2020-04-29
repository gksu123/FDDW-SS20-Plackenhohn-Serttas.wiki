## Koordination von Reisegruppen

Nina und Paul gehören einer weit verzweigten Familie an, die jedes Jahr über das Himmelfahrtswochenende einen gemeinsamen Kurzurlaub auf einer Berghütte in den Schweizer Alpen verbringen. Diue Koordination gestaltet sich äusserst schwierig und ist ineffektiv:

* Teile der Familie leben in unterschiedlichen Städten in Deutschland, der Schweiz und Frankreich
* Sie Reisen mit unterschiedlichen Verkehrsmitteln an: Fahrgemeinschaft, Zug, Flugzeug/Mietwagen
* Sie nutzen unterschiedliche Kommunikationskanäle: manche sind in Messaging Gruppen in WhatsApp, Signal, Threema verbunden, andere nutzen nur E-Mail oder gar nur Telefon
* Informationen über Wetter, Lawinenlage, Verkehrbehinderungen (Zug, Auto, Flug), Veranstaltungen im Talort werden von Einzelnen wahrgenommen aber nur sporadisch geteilt.

Da Nina und Paul Medieninformatik an verschiedenen Hochschulen studieren, haben Sie sich vorgenommen in einem gemeinsamen Projekt einen “Kommunikationskanal zu konzipieren, der es allen Familienmitgliedern erlaubt über enen Kanal zu kommunizieren und aktuelle Informationen (zu Wetter, Verkehr, ..) zu erhalten, sofern Sie dies wünschen. Nina und Paul möchten dieses Projekt in einer ersten Version in Github entwickeln und dabei auch eine Cousine, die noch Schülerin ist beteiligen. Später möchten Sie es zu einem Open Source GitHub Projekt machen und versuchen eine Communityy zu etablieren, die ein System entwickelt, das einen über das spezielle Familienszenarion hinaus generell die Koordination von “inhomogenen” Gruppen (Vereine, Klassentreffen, …) ermöglicht. Nina und Paul wollen neben dem Spaß an dieser Arbeit durch dieses Projekt auch ein “Vorzeigeprojekt” für spätere Bewerbungen erreichen.


### Genutzte API:
______
**1. Open Streetmap API**

https://www.openstreetmap.de/

**Vorteile:**
- OpenStreetMaps bietet "rohe" Geodaten an , damit jeder Nutzer die Karte so nutzen kann, wie er es möchte. 
- Die Anwendung bietet auch Funktionalitäten wie zum Beispiel: Route berechnen..
- OpenStreetMaps baut auf einer Community auf. Das heißt, jeder kann freiwillig auf OpenStreetMaps arbeiten und die Geodaten angeben.


**2. OpenWeatherMap API**

https://openweathermap.org/api

**Vorteile**
- aktuelle Wetterdaten für jeden Ort
- aktuelle Wetter wird häufig basierend auf globalen Modellen und Daten von mehr als 40.000 Wetterstationen aktualisiert
- kann von jedem genutzt werden


### Funktionen der API:
______

**OpenStreetMap:**
- Route anzeigen mit den dazugehörigen Verkehrsmitteln
- wie lange braucht man mit dem Auto, dem Bus, der Bahn zum Ziel
-> anderen Familienmitglieder können die Route ebenfalls verfolgen, sobald einmal benutzt -> Pop-up erscheint

Gib dein Start ein:
       |
       |
       V
Gib dein Zeil ein:
       |
       |
       V
Gib dein Verkehrsmittel ein:
       |
       |
       V
(Ausgabe): Du brauchst von … bis … mit … derzeit Stunden/Minuten.


**OpenWeatherMap:**
- Wetter des Zielortes verfolgen -> z.B. durch ein Pop-up
-> anderen Familienmitglieder können das Wetter ebenfalls verfolgen, sobald einmal benutzt 
- fragen, ob man die Wetterinfos haben möchte

Gib dein Start ein:
       |
       |
       V
Gib dein Ziel ein:
       |
       |
       V
(Ausgabe): Derzeit haben wir in … Grad und in … Grad.



