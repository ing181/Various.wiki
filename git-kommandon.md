`git add -A`   Alla ändrade filer läggs till för en "commit" (-A = alla nya och ändrade filer)<br>

`git commit -m`  "Kommentar" Kommentar som beskriver den senaste ändringen som man vill spara. Använd citattecken före och efter kommentaren.<br>

`git push`   Skickar upp ändringen på github<br>

`git push -f origin master` (Ditt repositorie blir en kopia av det du har på din hårddisk. OBS! Du förlorar allt som du endast har i ditt repositorie.)<br>

`git clone https//:github.com/username/repositorie`  Laddar ner alla filer och mappar (skapar en kopia av repositoriet på din lokala hårddisk)<br>

`git pull`  Laddar ner ändringar (synkroniserar din kopia på hårddisken med repositoriet)<br>

Om du vill ladda ner lokalt det som finns på github och köra över allt du har lokalt. (Ett alternativ till att radera allt och köra git clone) <br>
`git fetch --all`<br>
`git reset --hard origin/master`<br>

## Att tänka på<br>
Om du jobbat på "dator 1" och har laddat upp dina ändringar på github och vill fortsätta jobba på ditt projekt på "dator 2" börja då med git pull för att få ner de senaste ändringarna till din lokala kopia på "dator 2" innan du börjar jobba. 