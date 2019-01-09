### Med packethanteringssystem<br>
Ubuntu (samt Lubuntu med flera som baseras på Ubuntu)<br>
`sudo apt-get install program`<br>
EX: `sudo apt-get install ddclient`<br>
Avinstallera<br>
`sudo apt-get remove program`<br>
Tar också bart alla eventuella configurationsfiler<br>
`sudo apt-get remove --purge program`<br>
EX: `sudo apt-get remove ddclient`<br>
Du kan också använda ett grafiskt gränssnitt. "System Tools", "Software" (Lubuntu)<br>
### Utan packethanteringssystem<br>
Gå till mappen med källkoden<br>
`./configure` Här kan det bli problem. Du får error om något fattas. Kan behövas bibliotek för att köra programmet.<br>
`make`<br>
`sudo make install`

