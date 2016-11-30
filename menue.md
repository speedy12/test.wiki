	$(function(){
	//1
	$("#mainmenu li a").removeClass();
	$("#mainmenu li a").first("a").addClass("active");

	//1a und b
	$("a").hover(function(){
		$(this).hasClass("over");
		$(this).addClass("over");
	}, function(){
		$(this).hasClass("active");
		$(this).removeClass("over");
	})
	
	//2
	$("#submenu li a").hover(function(){
		$(this).next().css("display", "block").animate({"margin-left": "280px"});
	},function(){
		$(this).next().css("display", "none").animate({"margin-left": "300px"});
	})

	//2
	$("#con span").hover(function(){
		spanID = $(this).attr("id")
	},function(){

	})
	
})