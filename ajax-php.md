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