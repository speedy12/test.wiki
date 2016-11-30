	<div class="kontaktCenter">
	<form action="bestellung.php" method="post" id="bestellform">


	<div class="typeCenter">
		Herr: <input type="radio" id="mann" name="geschlecht">
		Frau: <input type="radio" id="frau" name="geschlecht">
	</div>
	<div class="typeCenter">
		<input type="text" placeholder="Vorname" validate="^\D+$">
		<div class="hint">Vorname darf keine Zahlen beinhalten</div>
	</div>
	<div class="typeCenter">
		<input type="text" id="nn" placeholder="Nachname" validate="^\D+$">
		<div class="hint">Nachname darf keine Zahlen beinhalten</div>
	</div>
	
	
	<div class="typeCenter">
			<input type="email" name="mail" placeholder="E-Mail" validate="^[a-zA-Z0-9][\w\.-]*@(?:[a-zA-Z0-9][a-zA-Z0-9_-]+\.)+[A-Z,a-z]{2,5}$">
		<div class="hint">Bitte nochmal &uuml;berpr&uuml;fen</div>
	</div>
	<div class="typeCenter">
		<input type="tele" name="tele" id="tele" placeholder="Telefonnummer" validate="([0-9]+?[ \/-]?)+?[0-9]">
		<div class="hint">Bitte g&auml;ngige Schreibweise, </br>wie z. B.: &bdquo;+49  &bdquo;06071 234567&ldquo;</div>
	</div>
	<div class="typeCenter">
		<textarea id="message" cols="30" rows="10" placeholder="Hinterlassen uns eine Nachricht!"></textarea>
	<div class="typeCenter">
	<input type="submit" value="Send">
</form>