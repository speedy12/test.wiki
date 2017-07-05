form_class.php

          <?php

			class formController{


				public static function validate_name($name) {
					//name
					if (empty($name)) {
					    return false;
					} else {
					    return true;
					}

				}

				public static function validate_email($email) {
					//mail
					if (empty($email)) {
					    return false;
					} else {
					    return true;
					}
				}


				public static function validate_subject($subject) {
					//subject
					if (empty($subject)) {
					    return false;
					} else {
					    return true;
					}
				}


				public static function validate_message($message) {
					//message
					if (empty($message)) {
					    return false;
					} else {
					    return true;
					}
				}

			}

			?>

form_mailer.php

                      <?php

			require(__DIR__ . "/form_class.php");

			$name = filter_input(INPUT_POST, "name", FILTER_SANITIZE_STRING);
			$email = filter_input(INPUT_POST, "email", FILTER_SANITIZE_STRING);
			$msg_subject = filter_input(INPUT_POST, "msg_subject", FILTER_SANITIZE_STRING);
			$message = filter_input(INPUT_POST, "message", FILTER_SANITIZE_STRING);

			if(!formController::validate_name($name)) {
				echo "Bitte einen Namen angeben.";
			} elseif(!formController::validate_email($email)) {
				echo "Bitte einen E-Mail angeben.";
			} elseif (!formController::validate_subject($msg_subject)) {
				echo "Bitte einen Betreff angeben.";
			} elseif (!formController::validate_message($message)) {
				echo "Bitte eine Nachricht angeben.";
			}  else {

				$EmailTo = "bjoern.weitzsaecker@gmx.de";
				$Subject = "Neue Nachricht von Conctact-Form: " . $msg_subject;


				$Body = "";
				$Body .= "Name: ";
				$Body .= $name;
				$Body .= "\n";
				$Body .= "Email: ";
				$Body .= $email;
				$Body .= "\n";
				$Body .= "Subject: ";
				$Body .= $msg_subject;
				$Body .= "\n";
				$Body .= "Message: ";
				$Body .= $message;
				$Body .= "\n";

				//senden
				$success = mail($EmailTo, $Subject, $message, "From:".$email);

				//fehler
				if ($success){
				   echo "success";
				}else{
				    echo "Die E-mail konnte nicht versendet werden.";
				}
			}
			?>