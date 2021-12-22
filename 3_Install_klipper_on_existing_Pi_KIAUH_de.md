## Installation von Klipper mittels Kiauh

Um die Installation so einfach wie möglich zu halten, installieren wir klipper über [kiauh](https://github.com/th33xitus/kiauh) (klipper istallation and update helper).

Um kiauh sowie die 3D Druckerplausch config zu installieren müssen wir noch git installieren. Dies geschieht mittels `sudo apt install git -y`

kiauh wird mit folgendm Befehl installiert:  
```bash
cd ~ 
git clone https://github.com/th33xitus/kiauh.git
```

Danach wird kiauh mittels `./kiauh/kiauh.sh` gestartet und es erscheint folgende Bildschirm:

[[images/install/kiauh_first_start.PNG|alt=kiauhfirststart]]

Beim ersten Start ist natürlich noch nichts installiert, worauf uns kiauh auch hinweist.
Im Menü Install können wir jetzt der Reihe nach klipper, moonraker und das GUI (in diesem
fall fluidd) installieren. Dazu einfach die einzelnen Punkte anwählen.

[[images/install/kiauh_install_menu.PNG|alt=kiauinstallmenu]]

Bei der installation von klipper werden wir nach dem config Verzeichnis gefragt, dies lassen
wir auf dem vorgeschlagenen Wert (/home/pi/klipper_config), drücken `Enter` und bestätigen die
Frage `Set config directory to...` mit `Y`. Die nächste Frage zielt auf die Anzahl der klipper
instanzen ab (anzahl der verwendeten Drucker) - wir wählen hier `1` und bestätigen mit `Y`.
Danach wird klipper heruntergeladen und diverse benötigte Pakete nachinstalliert (Zeit um
Kaffee zu machen :))

Wenn alles geklappt hat, finden wir uns im Installationsmenü wieder. Dann geht´s weiter mit
Moonraker unter Punkt 2

[[images/install/kiauh_install_moonraker.PNG|alt=kiauhinstallmoonraker]]

Es wird die installierte python version überprüft und die Frage zur moonraker instanz beantworten
wir mit Y. Wie vorhin bei klipper wird jetzt moonraker sowie dieverse andere Pakete heruntergeladen
und installiert. (Zeit einen oder mehrere Schlucke vom Kaffee zu genießen :))

Und schon befinden wir uns wieder im Installationsmenü.

Jetzt wählen wir das GUI (fluidd, Punkt 4) aus. Diverse Pakete werden heruntergeladen.

[[images/install/kiau_install_fluidd.PNG|alt=kiauhinstallfluidd]]

Die Frage können wir mit N beantworten, da wir sowieso eine eigene Konfiguration verwenden,
in der diese Macros schon vorhanden sind. Jetzt wird fluidd heruntergeladen und installiert.

Danach befinden wir uns wieder im Installationsmenü.

Sollten wir eine Webcam verwenden wollen, muss noch Punkt 10 (MJPG-Streamer) aufgerufen werden um 
die benötigte Pakete zu instalieren. (Kaffee trinken - dauert etwas länger, da kompiliert wird!)

Mit den Tasten `B` und `Q` verlassen wir kiauh und wenden uns der Erstellung und dem Flashen der Firmware zu.
