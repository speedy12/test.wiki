	<?php
	include("../conf/config.php");

	session_destroy();

	header("location:../index.php?msg=12&cmd=logout");
	?>