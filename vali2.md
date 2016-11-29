<!DOCTYPE html>
<html>
<head>
	<title>Formular</title>
	<script type="text/javascript" src="tools.js"></script>
	<style type="text/css">
		.hidden {
			display:none;
		}
		fieldset {
			border: none;
		}

		input[type=text] {
			border:1px solid gray;
			padding:5px 10px;
			border-radius: 8px;
			font: 1.5em sans-serif;
		}

		.correct {
			
		}
		.wrong {

		}

		.correct input[type=text] {
			background-color:lightgreen;
		}
		.wrong input[type=text] {
			background-color:lightcoral;
		}
	</style>
</head>
<body>

<form>
	
	<fieldset>
	<label for="vorname" class="hidden">Vorname:</label>
	<input type="text" id="vorname" placeholder="Vorname" onkeyup="checkInput(this.value)">
	</fieldset>

	<button>Abschicken</button>

</form>

<script>
	function checkInput(inputText) {
		if(inputText.length > 4) {
			$$('fieldset')[0].className = "correct"
		} else {
			$$('fieldset')[0].className = "wrong"			
		}
	}
</script>

</body>
</html>