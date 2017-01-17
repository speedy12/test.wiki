    //opacity
    <script src="http://cdnjs.cloudflare.com/ajax/libs/gsap/latest/TweenMax.min.js"></script>
    <script>
      function onReady(){
          var AnimTime = 3;
          var Opacity = 1;

          //TweenMax.to(item,properties)    
          TweenMax.to(".slide h2",AnimTime,{opacity:Opacity});

          
          TweenMax.to(".book_w_slide",AnimTime,{opacity:Opacity});
          AnimTime = AnimTime * 2;
          TweenMax.to(".slide img",AnimTime,{opacity:Opacity});
      }  
       

      $(document).ready(onReady); 









    //bildertausch
      function onReady(){

        TweenMax.set("h2, .book_w_slide,#myImage",{opacity:0});
        TweenMax.delayedCall(2,animateIn);    
        TweenMax.delayedCall(4,fadeOutImage);

      }  

      function animateIn(){
        TweenMax.to("h2, .book_w_slide,#myImage",1,{opacity:1});
      }


      function fadeOutImage() {
      TweenMax.to("#myImage",2, {bottom:"-180px"});
      TweenMax.delayedCall(4,fadeInImage);  

      }

      function fadeInImage() {
      swapImage();
      TweenMax.to("#myImage",2, {bottom:"0px"});
      TweenMax.delayedCall(4,fadeOutImage);  


      }

      function swapImage(){
        //var rnd = Math.round(Math.random()*10)%4+1;

        $("#myImage").attr("src","art/slide" + rand + ".png");
    console.log(rand);

      }
        
function rand(min, max) {
  return Math.floor(Math.random() *10)%4+1;
}

      $(document).ready(onReady);







    // buttons einfaden von links

      function onReady(){
        TweenMax.set(".slide span, #btnAnalize",{position:"absolute", left: "0px", opacity:0});
        TweenMax.to("#nameBlock", 1, {opacity:1});
        TweenMax.to("#dateBlock",1, {opacity:1, left: "230px", delay:0.4});
        TweenMax.to("#btnAnalize",1, {opacity:1, left: "445px", delay:0.8}); //delay für zeiteinteilung
        
      }  

      $(document).ready(onReady);              