		<?php
		include("../conf/config.php");

		if($_POST["user"] == "" or $_POST["pass"] == ""){
			header("location:../index.php?msg=11");
		}
		else {
		$user = $_POST["user"];
		$pass  = $_POST["pass"];



		$ergebnis = mysqli_query($db, "SELECT user, pass, level, salt, aktiviert FROM tbl_user WHERE user = '$user'");
		while($row = mysqli_fetch_object($ergebnis))
		{	
			$hash = $row->pass;
			$salt = $row->salt;
			if($row->aktiviert != 0) {
			if(testPassword("$pass", "$salt", "$hash")){
				$_SESSION["user"] = $user;
				$_SESSION["level"] = $row->level;
				header("location:../index.php?msg=10");
			}
			else{
				header("location:../index.php?msg=9");
			}
		}
		else {
			header("location:../index.php?msg=17");
		}
		}
		}
		function testPassword($fPassword, $fSaltFromDatabase, $fHashFromDatabase){
  		if (hash_hmac("sha256", $fPassword, $fSaltFromDatabase) === $fHashFromDatabase){
    		return(true);
  		}else{
    		return(false);
  		}
		}

		?>

