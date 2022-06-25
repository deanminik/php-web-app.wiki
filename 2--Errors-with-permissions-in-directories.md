Add this command if you get this message 

Conection successful
Warning
: move_uploaded_file(../../img/1649784663_MAGNI.png): failed to open stream: Permission denied in
/opt/lampp/htdocs/website/admin/session/products.php
on line
37

Warning
: move_uploaded_file(): Unable to move '/tmp/php8h9kx5' to '../../img/1649784663_MAGNI.png' in
/opt/lampp/htdocs/website/admin/session/products.php
on line
37

```
sudo chmod 777 -R pathOfYourDirectory
```

for example 
sudo chmod 777 -R /opt/lampp/htdocs/website/img