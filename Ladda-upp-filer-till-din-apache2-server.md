<img src="https://github.com/ing181/linuxtips/blob/master/uploaddir/create_folder.png"><br>
_Skapa en mapp (upload) med dessa filrättigheter..._<br><br>
<img src="https://github.com/ing181/linuxtips/blob/master/uploaddir/create_folder2.png"><br>
_...och en mapp till (cgi-bin). Måste finnas i din webbserver_<br><br>
### Skapa en html-fil med ett formulär för filuppladdning.<br>
`<!DOCTYPE html>`<br>
`<html lang="sv">`<br>
`<head>`<br>
`<meta charset="utf-8">`<br>
`<body>`<br>
`<h4> File uploads </h4>`<br>
`<!-- adress till ditt php-script i cgi-bin -->`<br>
`<form enctype="multipart/form-data" action="/Webbutveckling_1_18_19_TE2/cgi-bin/upload.php"`
    `method="post">`<br>
`<p>`<br>
`Select File:`<br>
`<input type="file" size="35" name="uploadedfile" />`<br>
`<input type="submit" name="Upload" value="Upload" />`<br>
`</p>`<br>
`</form>`<br>
`</body>`<br>
`</html>`<br><br>
### Skapa en php-fil med ett script för filuppladdning. Placera filen i mappen cgi-bin<br>

`<?php // Här startar php`<br>
`$target_path = "/var/www/upload/"; // Absolut sökväg i datorn till foldern dit det ska laddas upp`<br>
`// Sökvägen och filnamnet`<br>
`$target_path = $target_path . basename( $_FILES['uploadedfile']['name']);`<br>

`// "echo" skriver ut information på klientens webbsida`<br>
`echo "Source=" .        $_FILES['uploadedfile']['name'] . "<br />";`<br>
`echo "Destination=" .   $destination_path . "<br />";`<br>
`echo "Target path=" .   $target_path . "<br />";`<br>
`echo "Size=" .          $_FILES['uploadedfile']['size'] . "<br />";`<br>

`// Felhantering. I fall det inte funkar får klinten ett felmeddelande`<br>
`if(move_uploaded_file($_FILES['uploadedfile']['tmp_name'], $target_path)) {`<br>
`echo "The file ".  basename( $_FILES['uploadedfile']['name']).`<br>
`" has been uploaded";`<br>
`} else{`<br>
`echo "There was an error uploading the file, please try again!";`<br>
`}`<br>
`?>`
<br><br>
<a href="https://github.com/ing181/linuxtips/tree/master/uploaddir">Filerna</a><br>
<a href="https://www.w3schools.com/php/php_file_upload.asp" target="_blank">w3schools</a><br>
<a href="http://php.net/manual/en/reserved.variables.files.php" target="_blank">$_FILES (PHP-manualen)</a>

