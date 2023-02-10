# SteA-Test-GitHub
<!DOCTYPE html>
<html>
<head>

  


<center><meta name="viewport" content="width=device-width, initial-scale=1">
<style>
* {box-sizing: border-box}
body {font-family: Verdana, sans-serif; margin:0}
.mySlides {display: none}
img {vertical-align: middle;}

/* Slideshow container */
.slideshow-container {
  max-width: 1000px;
  position: relative;
  margin: auto;
}

/* Next & previous buttons */
.prev, .next {
  cursor: pointer;
  position: absolute;
  top: 100%;
  width: auto;
  padding: 16px;
  margin-top: -10px;
  color: grey;
  font-weight: bold;
  font-size: 50px;
  transition: 0,4s ease;
  border-radius: 0 3px 3px 0;
  user-select: none;
}

/* Position the "next button" to the right */
.next {
  right: 0;
  border-radius: 3px 0 0 3px;
}

/* On hover, add a black background color with a little bit see-through */
.prev:hover, .next:hover {
  background-color: rgba(0,0,0,0.8);
}

/* Caption text */
.text {
  color: lightgrey;
  font-size: 70px;
  padding: 8px 12px;
  position: absolute;
  bottom: 8px;
  width: 100%;
  text-align: center;
}

/* Number text (1/3 etc) */
.numbertext {
  color: #f2f2f2;
  font-size: 12px;
  padding: 8px 12px;
  position: absolute;
  top: 0;
}

/* The dots/bullets/indicators */
.dot {
  cursor: pointer;
  height: 15px;
  width: 15px;
  margin: 0 2px;
  background-color: #bbb;
  border-radius: 50%;
  display: inline-block;
  transition: background-color 0.6s ease;
}

.active, .dot:hover {
  background-color: #717171;
}

/* Fading animation */
.fade {
  animation-name: fade;
  animation-duration: 1.5s;
}

@keyframes fade {
  from {opacity: .4} 
  to {opacity: 1}
}

/* On smaller screens, decrease text size */
@media only screen and (max-width: 300px) {
  .prev, .next,.text {font-size: 11px}
}
</style>
</head>
<body>

<div class="slideshow-container">

<div class="mySlides fade">
  <div class="numbertext">1 / 3</div>
  <img src="Bilder/Student_new.jpg" style="width:20%">
  <div class="text">Studium oder<br>Ausbildung?</div>
</div>

<div class="mySlides fade">
  <div class="numbertext">2 / 3</div>
  <img src="Bilder/Fragezeichen.jpg" style="width:20%">
  <div class="text">Was will ich?</div>
</div>

<div class="mySlides fade">
  <div class="numbertext">3 / 3</div>
  <img src="Bilder/Student_new_HIP.jpg" style="width:20%">
  <div class="text">Wer bin ich?</div>
</div>

<a class="prev" onclick="plusSlides(-1)">❮</a>
<a class="next" onclick="plusSlides(1)">❯</a>

</div>
<br>

<div style="text-align:center">
  <span class="dot" onclick="currentSlide(1)"></span> 
  <span class="dot" onclick="currentSlide(2)"></span> 
  <span class="dot" onclick="currentSlide(3)"></span> 
</div>

<script>
let slideIndex = 1;
showSlides(slideIndex);

function plusSlides(n) {
  showSlides(slideIndex += n);
}

function currentSlide(n) {
  showSlides(slideIndex = n);
}

function showSlides(n) {
  let i;
  let slides = document.getElementsByClassName("mySlides");
  let dots = document.getElementsByClassName("dot");
  if (n > slides.length) {slideIndex = 1}    
  if (n < 1) {slideIndex = slides.length}
  for (i = 0; i < slides.length; i++) {
    slides[i].style.display = "none";  
  }
  for (i = 0; i < dots.length; i++) {
    dots[i].className = dots[i].className.replace(" active", "");
  }
  slides[slideIndex-1].style.display = "block";  
  dots[slideIndex-1].className += " active";
}
</script></center>
<br>

<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
 
.button {
  background-color: #5F9EA0;
  border: none;
  color: white;
  padding: 30px 60px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 25px;
  margin: 4px 2px;
  cursor: grab;
}
</style>





</head>
<body style="background-color:white;">

</body>
<br></br>
<br></br>
<center><p style="background-color:#5F9EA0;color:white;">&#174</p></center>


<center><h1 style="color:#5F9EA0;">Eine Testseite</h1></center>
<center><p style="font-family:courier;">von Anja Firll</p></center>
<center><p style="background-color:#5F9EA0;color:white;">Es sind noch mehrere Optionen m&ouml;glich</p></center>
<hr>

<center><p title='von Anja Firll'>Diese Internetseite ist noch im Prozess</p></center>

<center><sup><em>Ich freue mich über jeden <small>kleinen</small> Fortschritt</em></sup> 
<img src="Bilder/Testbild.jpg"alt="Bild" height="150" width="200">
Das <abbr title="Bundesinstitut für Berufsbildung">BIBB </abbr>ist ein sehr netter Arbeitgeber
<p><bdo dir="rtl">Wer R&uuml;ckw&auml;rts lesen kann ist fit</bdo></p></center>
<center><h1 style="border: 2px solid #5F9EA0;color:#5F9EA0;">Dieser Rahmen ist optional</h1></center>

<p id="demo">
<center><button type="button"
onclick="document.getElementById('demo').innerHTML = Date();">Datum/Uhrzeit <br></br>bitte hier klicken</button></center>
<center><span style='font-size:50px;'>&#9202;</span></center>

<hr>
<br></br>

<div style="background-color:#5F9EA0;color:white;padding:5px;">
<h2>Es gibt folgende M&ouml;glichkeiten
<br></br>


<ul>
<li>Ausbildung</li>
  <li>Studium</li>
<ul><li>Fachhochschule</li></ul>
<ul><li>Universit&auml;t</li></ul>
  <li>Weiterbildung</li>
</ul></h2>
</div>

<br></br>
<h2><p>F&uuml;r diese Internetseite ist das <span style="border: 4px solid #5F9EA0">Programmieren</span> wichtig.</p></h2>


<br></br>



<br></br>
<center><iframe src="file:///P:/HTML/index.htm" height="250" width="1000" title="index"></iframe></center>
<br></br>
<br></br>

<h4>Wir erwaten die ersten Erfolge in <span style="border: 5px solid #5F9EA0">2 Jahren</span><br> und hoffen, dass wir bis dahin gute Ergebnisse erziehlen werden</h4>


<h2><p id="demo2"style="display:none"><font color=red>Bitte denke immer daran, die id demos zu nummerieren.</font></p></h2>
<button type="button" onclick="document.getElementById('demo2').style.display='block'"><img src="Bilder/Ausbildung_NEU.jpg"alt="Bild" height="150" width="150"></button>



<hr>

<div style="background-color:#008080;color:white;padding:0px;">

<center><h2><p id="demo3"style="display:none"><font color=white>Was soll ich machen?</font></p>
<button type="button" onclick="document.getElementById('demo3').style.display='block'"><img src="Bilder/Fragezeichen.jpg" alt="Bild" height="200" width="200"></button>

<p id="demo4"style="display:none"><font color=white>Meine St&auml;rken</font></p>
<button type="button" onclick="document.getElementById('demo4').style.display='block'"><img src="Bilder/student_new_HIP.jpg" alt="Bild" height="200" width="200"></button>


<p id="demo5"style="display:none"><font color=white>Das kann ich machen!</font></p>
<button type="button" onclick="document.getElementById('demo5').style.display='block'"><img src="Bilder/Ausrufezeichen.jpg" alt="Bild" height="200" width="200"></button><h2></center>


<center><button onclick="document.getElementById('Bilder').src='Bilder/Student_new_Fragezeichen.jpg'"><h3>Erst wird gelernt</h3></button>
<img id="Bilder" src="Bilder/Student_new_Start.jpg" style="width:250px">
<button onclick="document.getElementById('Bilder').src='Bilder/Student_new.jpg'"><h3>Dann kommt der Abschluss</h3></button></center></div>

<hr>


<center><a href="file:///P:/HTML/index_Ausbildung.htm" target="_blank"" title="&#9898;&nbsp;&Ouml;ffnet das Thema in einem neuen Fenster!!"><button class="button">Ausbildung<br>Informationen</button></a>
<a href="mailto:anja.firll@bibb.de"><button class="button"><span style='font-size:50px;'>&#9993;</span><br> an mich</button></a>
<a href="file:///P:/HTML/index.htm"" title="&#9898;&nbsp;Die Startseite ist sehr Wichtig!!"><button class="button">zur&uuml;ck zur <br> Startseite</button></a></center>


<hr>
<center>&copy; &#9875;Anja Firll &hearts;</center>

</head>
</body>
</html>

<title>PEACE</title>

