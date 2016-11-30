	Array.prototype.slice.call(document.querySelectorAll('[validate]')).forEach(function(el){
	el.addEventListener('blur', function(evt){
		validateElement(this)
	})
	})

	function validateElement(el) {
		var reg = new RegExp(el.getAttribute('validate'), "g")
		validate(el, reg)	
	}

	function formValidate() {
		Array.prototype.slice.call(document.querySelectorAll('[validate]')).forEach(validateElement)
	}

	var bestellform = document.getElementById('bestellform')

	bestellform.addEventListener('submit', function(evt){

		formValidate()
		var valid = document.querySelectorAll('form .error').length == 0
		if(!valid) {
			evt.preventDefault()
		}
	
	})

	function validate(input, regexp) {
		var valide = regexp.test(input.value)
		if(!valide) {
			input.parentNode.className += " error"
		} else {
			input.parentNode.className = input.parentNode.className.replace("error", "")
		}
		return valide
	}