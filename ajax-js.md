  $("#contactForm").validator().on("submit", function (event) {
            if (event.isDefaultPrevented()) {
                // Fehler
                formError(); 
            } else {
                //alles ok
                event.preventDefault();
                formsubmit();
            }
        });


        function formsubmit(){
            var name = $("#name").val();
            var email = $("#email").val();
            var msg_subject = $("#msg_subject").val();
            var message = $("#message").val();


            $.ajax({
                type: "POST",
                url: "assets/php/form_mailer.php",
                data: "name=" + name + "&email=" + email + "&msg_subject=" + msg_subject + "&message=" + message,
                success : function(text){
                    if (text === "success"){
                        formSuccess();
                    } else {
                        formError();
                        submitMSG(false,text);
                    }
                }
            });
        }

        function formError(){
             submitMSG(false, "Hast du alles ausgefüllt?");
            
        }

        function formSuccess(){
            $("#contactForm")[0].reset();
            submitMSG(true, "Deine Nachricht wurde gesendet. Danke!")
        }



        function submitMSG(valid, msg){
            if(valid){
                var msgClasses = "h3 text-center text-success";
            } else {
                var msgClasses = "h3 text-center text-danger";
            }
            $("#msgSubmit").removeClass().addClass(msgClasses).html(msg);
        }            

         _____________________________________________________________________

https://github.com/1000hz/bootstrap-validator