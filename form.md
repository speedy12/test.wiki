  <?php

$ihre_emailadresse = 'bjoern.weitzsaecker@gmx.de';

$email_absender = 'From: Kontaktformular <system@domain.tld>';

$email_betreffzeile = 'Kontaktformular-Feedback';



// Hinweismeldungen
$errormessage[0] = 'Fehler, Sie haben nicht alle Felder ausgefüllt:';

$errormessage[1] = '<br/>- Ungültiger Name';

$errormessage[2] = '<br/>- Ungültiger E-Mailadresse';

$errormessage[3] = '<br/>- Ungültiger Betreff';

$errormessage[4] = '<br/>- Ungültige Nachricht';

$errormessage[5] = '<br/>- Ungültige Zeichen entdeckt';

$errormessage[6] = '<br/>- AGB müssen akzeptiert werden';


//Alles ok
$okay = 'Vielen Dank für Ihre Nachricht, wir werden Sie demnächst bearbeiten!<br/><br/>';


    session_start();
	error_reporting(0);
    

	  if(isset($_POST['submit'])) {
    

	  $name =       check($_POST['name']);
	  $email =      check($_POST['email']);
	  $betreff =    check($_POST['betreff']);
	  $nachricht =  check($_POST['nachricht']);
	  $homepage =   check($_POST['homepage']);
	  $AGB =   check($_POST['AGB']);

	$ip = $_SERVER['REMOTE_ADDR'];
	$host = gethostbyaddr($ip);

	$zeit = time();
	$datum = date ("d.m.Y", $zeit);
	$uhrzeit = date ("H:i:s", $zeit);


		$message = '<span style="color:red">' . $errormessage[0];
		
    if($name==''){$message .= $errormessage[1]; $fehler = 1;}
		
            if(!preg_match('#^([a-zA-Z0-9\.\_\-]+)@([a-zA-Z0-9\.\-]+\.[A-Za-z][A-Za-z]{1,4})$#', $email)){
                $message .= $errormessage[2]; $fehler = 1;
            }
		
    if($betreff==''){$message .= $errormessage[3]; $fehler = 1;}
		
    if($nachricht==''){$message .= $errormessage[4];	$fehler = 1;}
		
    
    if(ehi_check()!=0){$message .= $errormessage[5];  $fehler = 1;}

  //  if($AGB==''){$message .= $errormessage[6]; $fehler = 1;}
	


        
        if(!isset($fehler)){
			
        $email_nachricht  = "-- Kontakformularanfrage --\n\nBetreff: $betreff";
        $email_nachricht .= "\nName: $name\nE-Mailadresse: $email\nHomepage: $homepage\n\n";
        $email_nachricht .= "Nachricht:\n$nachricht\n\nIP: $ip\nHost: $host\n";
        $email_nachricht .= "gesendet am $datum um $uhrzeit.";
		

        // Mail
        @mail($ihre_emailadresse, $email_betreffzeile, $email_nachricht, $email_absender);
			
      
        $name       = '';
			  $betreff    = '';
			  $email      = '';
			  $nachricht  = '';
		    $homepage   = '';
		    $AGB   = '';
			
        $meldung=$okay;
  
		    } else {
		    $meldung=$message;
		    }

	} 
  else{$meldung='';}

?>


<!DOCTYPE html>
<html>
<head>

<title>Kontaktformular</title>
<meta name="description" content="" />
<style type="text/css">
body {
			margin: 150px;
			font:0.9em sans-serif;
			color:#666666;
			background-color: #fff;
		}
label {
			font:1em sans-serif;
			display:block;
			float:left;
			width: 150px;
			color:#333;
		}
		input[type] {
			font:1em sans-serif;
			padding:5px 10px;
			border-radius:3px;
			border:1px solid #ddd;
			margin-top: 5px;
		}
		button {
			border:1px solid #ddd;
			background:white;
			border-radius:5px;
			font:1em sans-serif;
			padding:10px;
			margin:5px;
		}	
	#kontaktform{
		border:1px solid #ddd;
		border-radius:5px;
		background-color: #efefef;
		padding: 50px;
		width: 505px;
		}
	

</style>

</head>
<body>

<p><strong>Kontaktformular:</strong></p>
<form name="kontaktformular" action="<?php echo $_SERVER['PHP_SELF']; ?>" method="post" id="kontaktform">

<table>
<tr><td colspan="2"><?php echo $meldung; ?></td></tr>

<tr>
	<td><strong>Herr:</strong></td>
	<td><input name="btn1" type="radio" value="<?php echo $name;	?>" size="40" /></td>
</tr>
<tr>
	<td><strong>Frau:</strong></td>
	<td><input name="btn2" type="radio" value="<?php echo $name;	?>" size="40" /></td>
</tr>
<tr>
	<td><strong>Name:</strong></td>
	<td><input name="name" type="text" value="<?php echo $name;	?>" size="40" maxlength="100" /></td>
</tr>
<tr>
	<td><strong>E-Mail Adresse:</strong><br /></td>
	<td><input name="email" type="text" id="email" value="<?php echo $email; ?>" size="40" maxlength="100" /></td>
</tr>
<tr>
	<td><strong>Betreff:</strong></td>
	<td><input name="betreff" type="text"  value="<?php echo $betreff; ?>" size="40" maxlength="50" /></td>
</tr>
<tr>
	<td><strong>Homepage:</strong></td>
	<td><input name="homepage" type="text"  value="<?php echo $homepage; ?>" size="40" maxlength="50" /></td>
</tr>
<tr>
	<td><strong>Nachricht:</strong></td>
	<td><textarea name="nachricht" cols="40" rows="10" style="white-space: nowrap;"><?php echo $nachricht;	?></textarea></td>
</tr>
<tr>
	<td><strong>ABG akzeptiert:</strong></td>
	<td><input name="AGB" type="checkbox" value="<?php echo $AGB; ?>"></td>
</tr>		

<tr>
<td style="width:150px">&nbsp;</td>
	<td>&nbsp;</td>
</tr>
<tr>

<tr>
	<td style="width:150px">&nbsp;</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td style="width:150px">&nbsp;</td>
	<td><input type="submit" value="Abschicken" name="submit" />

</tr>
</table>
</form>
</body>
</html>
<?php 


function check($var){
$varsafe=trim(strip_tags($var));
return $varsafe;
}


function ehi_check(){
$achtung=0;
foreach($_POST as $val){
$pos = strpos(strtolower($val), 'content-type:'); if($pos !== false){$achtung++;}
$pos = strpos(strtolower($val), 'content-type');  if($pos !== false){$achtung++;}
$pos = strpos(strtolower($val), 'bcc:');          if($pos !== false){$achtung++;}
$pos = strpos(strtolower($val), 'bcc');           if($pos !== false){$achtung++;}
} //endforeach
return $achtung;  // wenn Null dann Alles Okay
} 


?>
