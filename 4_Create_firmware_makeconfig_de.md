# Klipper firmware erstellen und flashen

Natürlich macht uns kiauh auch hier das Leben einfacher. Wir wechseln ins Advanced Menü

[[images/install/kiauh_advanced_menu.PNG|alt=kiauhadvanced]]

Dort wählen wir "Build & flash", stellen die Werte so ein wie hier
[[images/install/make_menuconfig.PNG|alt=kiauhmakemenuconfig]]
gezeigt und verlassen mit Q die Auswahl.
Nun dauert es einen kleinen Moment, da die Firmware neu kompiliert wird.

Dann wählen wir die Optionen wie auf dem nächsten Screenshot

```
Flash MCU -> 1) Regular flashing method
How is the controller board connected to the host? -> 1) USB
Make sure to select the correct MCU -> 1) /dev/serial/by-id/BLAAAAAAAAAAAAAAH
Continue -> Y
```

<!--- [[images/install/kiauh_select_controller.PNG|alt=kiauhstartselect]]  We might include this later on -->

Die Firmware wird nun geflashed und ein paar Sekunde später ist es Zeit kiau zu verlassen.
<!--- [[images/install/kiauh_flash_successful.PNG|alt=flashsuccessful]]  We might include this later on -->

Wenn du einen (oder mehrere) ADXL345 verwenden willst, haben wir noch etwas Arbeit auf der shell vor uns - wenn nicht,
überspring einfach die nächsten Zeilen :)

Wechsel in das klipper Verszeichnus und starte `make menuconfig`:

```bash
cd ~/klipper
make menuconfig
```

Hier beim Microcontroller Linux process auswählen:
[[images/install/make_menuconfig_rpi_mcu.PNG|alt=rpi_mcu]]
Mit `Q` verlassen und folgende Kommandos ausführen um die rpi mcu zu flashen:

Sicherstellen, dass dein `pi` user in der Gruppe `tty` ist:

```bash
pi@fluiddpi:~ $ id pi|grep tty
uid=1000(pi) gid=1000(pi) groups=1000(pi),4(adm),5(tty),20(dialout),24(cdrom),27(sudo),29(audio),44(video),46(plugdev),60(games),100(users),105(input),109(netdev),999(spi),998(i2c),997(gpio),114(mnrkrsudo)
```

Wird nach dem Behfehl keine Ausgabe wie oben angezeigt, muss der User zur Gruppe mittels  `sudo usermod -a -G tty pi`
hinzugefügt werden und du musst dich beim Raspberry neu einloggen.

Noch ein finaler Step und dann ist auch das Kapitel "rpi mcu" abgeschlossen:

```bash
cd ~/klipper/
sudo cp "./scripts/klipper-mcu-start.sh" /etc/init.d/klipper_mcu
sudo update-rc.d klipper_mcu defaults

sudo service klipper stop
make flash
sudo service klipper start
```

HOORAY!