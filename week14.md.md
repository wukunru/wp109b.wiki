## jQuery CDN(Google)
```
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
</head>
```
## jQuery fadeIn() 
```
$("button").click(function(){
  $("#div1").fadeIn();
  $("#div2").fadeIn("slow");
  $("#div3").fadeIn(3000);
});
```
## jQuery fadeOut() 
```
$("button").click(function(){
  $("#div1").fadeOut();
  $("#div2").fadeOut("slow");
  $("#div3").fadeOut(3000);
});
```
## jQuery slideDown() 
```
$("#flip").click(function(){
  $("#panel").slideDown();
});
```
## jQuery Animations
```
$("button").click(function(){
  $("div").animate({left: '250px'});
}); 
```