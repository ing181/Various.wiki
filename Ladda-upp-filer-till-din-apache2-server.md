<img src="https://github.com/ing181/linuxtips/blob/master/uloaddir/create_folder.png"><br>
Skapa en mapp (upload) med dessa filrättigheter...<br><br>
<img src="https://github.com/ing181/linuxtips/blob/master/uloaddir/create_folder2.png"><br>
...och en mapp till (cgi-bin).<br><br>
### Skapa en html-fil med ett formulär för filuppladdning.<br><br>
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
