### Det går bara att importera databaser som är högst 2 MB stora. Men detta går att ändra.<br>
Ändra `upload_max_filesize = 2M` till `upload_max_filesize = 4M` i filen<br>
`/etc/php/7.2/apache2/php.ini`<br>
Öppna pcmanfm (filhanterare) som root, så att du kan editera filen<br>
`sudo pcmanfm`<br>
Starta om apache2 webbserver<br>
`sudo systemctl stop apache2.service`<br>
`sudo systemctl start apache2.service`<br>
Nu kan du importera *.sql-filer upp till 4 MB (Lättast med phpMyAdmin)