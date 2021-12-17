Welcome to the php-hackbugz wiki!

### Secure "included php files"

index.php
`
<?php
     if((!defined('z'))){ define('z','0');  }
     include('file.php')
?>
`
file.php
`
<?php
     if((!defined("z"))){exit;}
?>
`

[Secure PHP on robopagex.com](https://robopagex.com/index.php?title=PHP)