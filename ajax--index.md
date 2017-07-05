           
             <!DOCTYPE html>

<html>
  <head>
    <title>Web-App Validation Class</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" />

<style>
  body{
    background-color: grey; margin: 15px; margin-top: 70px;}
  form{
    margin: 15px;}
</style>


  </head>
  <body>

<div class="container">
       
          <div class="panel panel-default">
            <div class="panel-heading">
              <h3 class="panel-title">Web-App Validation Class <small>Für Anfragen bitte Formular ausfüllen:</small></h3>
            </div>

      <section id="content">
        <div class="container"><br>
       
      </section>

            <form role="form" id="contactForm" class="contact-form" data-toggle="validator" class="shake" method="post" action="">
              <div class="form-group">
                <div class="controls">
                  <input name="name" type="text" id="name" class="form-control" placeholder="Name" required data-error="Bitte Name eintragen">
                  <div class="help-block with-errors"></div>
                </div>
              </div>
              <div class="form-group">
                <div class="controls">
                  <input name="email" type="email" class="email form-control" id="email" placeholder="E-Mail" required data-error="Bitte E-Mail eintragen">
                  <div class="help-block with-errors"></div>
                </div>
              </div>
              <div class="form-group">
                <div class="controls">
                  <input name="msg_subject" type="text" id="msg_subject" class="form-control" placeholder="Betreff" required data-error="Bitte Betreff eintragen">
                  <div class="help-block with-errors"></div>
                </div>
              </div>
              <div class="form-group">
                <div class="controls">
                  <textarea name="message" id="message" rows="7" placeholder="Nachricht" class="form-control" required data-error="Bitte Nachricht eintragen"></textarea>
                  <div class="help-block with-errors"></div>
                </div>  
              </div>

              <button type="submit" id="submit" class="btn btn-info btn-block"></i>Nachricht senden</button>
              <div id="msgSubmit"></div> 
              <div class="clearfix"></div>   <br/>

            </form>     
      
    </div>


    <!-- main JS -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.0/jquery.min.js"></script> 
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script> 
    <script type="text/javascript" src="assets/js/form-validator.min.js"></script>  
    <script type="text/javascript" src="assets/js/contact-form-script.js"></script>

  </body>
</html>
