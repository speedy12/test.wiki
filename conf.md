  	<?php
  	session_start();

  	error_reporting(0);

  	$db = mysqli_connect("localhost", "root", "", "db_dispobuch");
  	if(!$db)
  	{
    	exit("Verbindungsfehler: ".mysqli_connect_error());
  	}
  	?>