the namespace is used to group different php files together, combined with the controller/autoloader.php it makes using classes, functions and variables much easier.

for example say there is a form class in both the model and the controller folders. by adding them to different namespaces, they can be called seperately and in the same file by specifying the namespace like so:
$form = new \model\form();
$form2 = new \controller\form();

Additionally it also self documents where those classes are actually located thanks to the autoloader. The class used in $form would be located in model/form.php while $form2's class would be located in controller/form.php

additionally because all php requests are handled through controller/index.php this means autoloader.php only has to be required once and all the available classes should be usable from any other php file