	<?php
	include("../conf/config.php");

	$name		= $_POST["name"];
	$vorname	= $_POST["vorname"];
	$pass1 		= $_POST["pass1"];
	$pass2 		= $_POST["pass2"];
	$user 		= $_POST["user"];
	$mail 		= $_POST["mail"];

	$salt = generateSalt();
	$pass_hash  = hash_hmac("sha256", $pass1, $salt);

	$ergebnis_mail = mysqli_query($db, "SELECT COUNT(*) AS count_mail FROM tbl_user WHERE email = '$mail'");
	while($row_mail = mysqli_fetch_object($ergebnis_mail))
	{
 	 $num_rows_mail = $row_mail->count_mail;
	}
	$ergebnis_user = mysqli_query($db, "SELECT COUNT(*) AS count_user FROM tbl_user WHERE user = '$user'");
	while($row_user = mysqli_fetch_object($ergebnis_user))
	{
  	$num_rows_user = $row_user->count_user;
	}
	// prüfung ob kleiner als 6 Zeichen
	 if(strlen ($pass1) < "6") {
		header("location:../index.php?msg=7&inc=register");
	}
	else {
	//email vali auf richtigkeit und ob es sie schon gibt
	if (filter_var($mail, FILTER_VALIDATE_EMAIL) && $num_rows_mail == 0) {
		if($pass1 == $pass2) {
			if(ctype_alpha ($name)){ //nur buchstaben
				if(ctype_alpha ($vorname)) {
					if(ctype_alnum ($user) && $num_rows_user == 0) { //nur aplha Num und ob 	schon vorhanden
						$eintragen = mysqli_query($db, "INSERT INTO tbl_user (nachname, vorname, pass, salt, user, email, level, aktiviert) VALUES ('$name', '$vorname', '$pass_hash', '$salt', '$user', '$mail', '0', '0')");
						header("location:../index.php?msg=6&inc=login");
					}
					else {
						$_SESSION["reg_name"] 		= $name;
						$_SESSION["reg_vorname"] 	= $vorname;
						$_SESSION["reg_user"] 		= $user;
						$_SESSION["reg_mail"] 		= $mail;
						header("location:../index.php?msg=5&inc=register");
					}
				}
				else {
					$_SESSION["reg_name"] 		= $name;
					$_SESSION["reg_vorname"] 	= $vorname;
					$_SESSION["reg_user"] 		= $user;
					$_SESSION["reg_mail"] 		= $mail;
					header("location:../index.php?msg=4&inc=register");
				}
			}
			else {
				$_SESSION["reg_name"] 		= $name;
				$_SESSION["reg_vorname"] 	= $vorname;
				$_SESSION["reg_user"] 		= $user;
				$_SESSION["reg_mail"] 		= $mail;
				header("location:../index.php?msg=3&inc=register");
			}
		}
		else {
			$_SESSION["reg_name"] 		= $name;
			$_SESSION["reg_vorname"] 	= $vorname;
			$_SESSION["reg_user"] 		= $user;
			$_SESSION["reg_mail"] 		= $mail;
			header("location:../index.php?msg=2&inc=register");
		}
	} 
	else {
		$_SESSION["reg_name"] 		= $name;
		$_SESSION["reg_vorname"] 	= $vorname;
		$_SESSION["reg_user"] 		= $user;
		$_SESSION["reg_mail"] 		= $mail;
		header("location:../index.php?msg=1&inc=register");
	}
	}

	function generateSalt(){
  		$characters = '0123456789abcdef';
  		$length = 64; 

 		 $string = '';
 		 for ($max = mb_strlen($characters) - 1, $i = 0; $i < $length; ++ $i)
 		 {
  		  $string .= mb_substr($characters, mt_rand(0, $max), 1);
  		}
 		 return $string;
	}
	?>