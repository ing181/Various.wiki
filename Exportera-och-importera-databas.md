

Ändra "upload_max_filesize = 2M" till "upload_max_filesize = 4M"

i filen

/etc/php/7.2/apache2/php.ini

Öppna pcmanfm (filhanterare) som root, så att du kan editera filen

sudo pcmanfm

Starta om apache2

sudo systemctl stop apache2.service
sudo systemctl start apache2.service

Nu kan du importera "words.sql" (Lättast med phpMyAdmin)