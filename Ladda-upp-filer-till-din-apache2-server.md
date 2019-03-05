<img src="https://github.com/ing181/linuxtips/blob/master/uloaddir/create_folder.png"><br>
Skapa en mapp (upload) med dessa filrättigheter...<br><br>
<img src="https://github.com/ing181/linuxtips/blob/master/uloaddir/create_folder2.png"><br>
...och en mapp till (cgi-bin).<br><br>
Skapa en html-fil med ett formulär för filuppladdning.<br>
`<!DOCTYPE html>`
`<html lang="sv">`
`<head>`
`<meta charset="utf-8">`
`<body>`
`<h4> File uploads </h4>`
`<!-- adress till ditt php-script i cgi-bin -->`
`<form enctype="multipart/form-data" action="/Webbutveckling_1_18_19_TE2/cgi-bin/upload.php"`
    `method="post">`
`<p>`
`Select File:`
`<input type="file" size="35" name="uploadedfile" />`
`<input type="submit" name="Upload" value="Upload" />`
`</p>`
`</form>`
`</body>`
`</html>`
