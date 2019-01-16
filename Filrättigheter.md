Det här med rättigheter för filer och mappar ställer ofta till oväntade problem. Saker kan plötsligt låta bli att fungera. Det man först bör kolla upp är hur rättighterna är satta. (Rättigheter = vem som får göra vad med en fil eller mapp)
Det finns tre kategorier användare som har en relation till en fil eller folder<br>
`owner` (Ägaren till filen eller foldern)<br>
`group` (Användargruppen eller grupperna med relation till filen eller foldern)<br>
`others` (Andra)<br>
Ägaren till filen eller superuser kan bestämma vem som äger<br>
`chown ingemar:users` ingemar äger filen och users får de rättigheter till filen vi anger i nästa steg
Ett smart system används enligt följande. <br>
`4 = read` (Läsa innehållet i filen, gå in i foldern)<br>
`2 = write` (Skriva i filen, lägga till och ta bort filer i foldern)<br>
`1 = execute` (Köra filen, fungerar bara om det är ett program eller om det är en folder se innehållet i foldern)<br>
EX: 6 sätter rättighterna till read och write
kommandot för att ändra filrättigheterna<br>
chmod<br>
Filrättighterna anges alltid i ordningen `owner`, `grou`p och `others`<br>
EX: `chmod 755 index.html` sätter rättighetern read, write och execute för owner och read och execute för alla andra.<br>
Vilket är lämpligt för en fil på en webbserver.