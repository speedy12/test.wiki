	<?php
	include("../conf/config.php");

	if(!isset($_SESSION["user"])) {
		header("location:../index.php");
	}
	else {
	$id = $_GET["id"];

	$loesch = mysqli_query($db, "DELETE FROM tbl_eintrag WHERE id = '$id'");


	header("location:../index.php?msg=15&cmd=delete");
	}
	?>