        <form method="POST" action="cmd/cmd.register.php">
	<table class="formStyle">
		<tr>
			<td>NAME</td>
			<td><input type="text" name="name" value="<?php echo $_SESSION["reg_name"]; ?>"/></td>
			<td>VORNAME</td>
			<td><input type="text" name="vorname" value="<?php echo $_SESSION["reg_vorname"]; ?>"/>
		 </td>
		</tr>
		<tr>
			<td>E-MAIL</td>
			<td><input type="text" name="mail" value="<?php echo $_SESSION["reg_mail"]; ?>"/></td>
			<td>BENUTZERNAME</td>
			<td><input type="text" name="user" value="<?php echo $_SESSION["reg_user"]; ?>"/></td>
		</tr>
		<tr>
			<td>PASSWORT</td>
			<td><input type="password" name="pass1" /></td>
			<td>PASSWORT WIEDERHOLEN</td>
			<td><input type="password" name="pass2" /></td>
		</tr>
		<tr>
			<td><input type="submit" /></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
			</table>
       		 </form>