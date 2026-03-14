# for-mouze.github.io
<!DOCTYPE html>
<html>
<head>
<title>For Mouze</title>

<style>
body{
background:#ffd6e7;
font-family:Arial;
text-align:center;
padding-top:150px;
}

h1{
color:#ff4f87;
font-size:40px;
}

button{
margin-top:30px;
padding:15px 30px;
border:none;
border-radius:20px;
background:white;
color:#ff4f87;
font-size:18px;
cursor:pointer;
}
</style>

</head>

<body>

<h1>For Mouze 🌸</h1>

<button onclick="start()">enter</button>

<audio id="music">
<source src="lover.mp3" type="audio/mpeg">
</audio>

<script>
function start(){
document.getElementById("music").play();
window.location.href="about.html";
}
</script>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>About Mouze</title>
</head>

<body style="background:#ffd6e7;text-align:center;padding-top:100px;font-family:Arial;">

<h2>About her 🌷</h2>

<p>
Mouze lives in a soft little world.
</p>

<p>
A world full of pink things,
flowers,
pretty makeup,
and songs she loves.
</p>

<p>
It's a very gentle world.
</p>

<p>
And somehow…
I found myself liking that world too.
</p>

<br>
<a href="noticed.html">next →</a>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>Things I Noticed</title>
</head>

<body style="background:#ffd6e7;text-align:center;padding-top:100px;font-family:Arial;">

<h2>Things I noticed about you ✨</h2>

<p>
I noticed the way you like pink things.
</p>

<p>
The way you talk about the things you love.
</p>

<p>
The way you can turn random conversations
into something warm and fun.
</p>

<p>
Maybe you don't realize it,
but the way you are
makes people comfortable around you.
</p>

<br>
<a href="letter.html">next →</a>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>Something I Want To Say</title>
</head>

<body style="background:#ffd6e7;text-align:center;padding-top:100px;font-family:Arial;">

<h2>Something I want to say 💌</h2>

<p>
At first we were just talking.
</p>

<p>
Random conversations.
Random jokes.
Random nights.
</p>

<p>
But slowly those little moments
started to mean more to me.
</p>

<p>
And without realizing it…
you became someone special.
</p>

<br>
<a href="confess.html">one last thing ❤️</a>

</body>
</html>
<!DOCTYPE html>
<html>

<head>
<title>One Last Thing</title>

<style>
body{
background:#ffd6e7;
font-family:Arial;
text-align:center;
padding-top:120px;
color:#ff4f87;
font-size:22px;
}

#text{
width:300px;
margin:auto;
}
</style>

</head>

<body>

<audio autoplay controls>
<source src="lover.mp3" type="audio/mpeg">
</audio>

<div id="text"></div>

<script>

const message = [
"Hi Mouze.",
"",
"I made this little website just for you.",
"",
"Maybe it's simple.",
"But every word here is honest.",
"",
"Somewhere between our random talks...",
"You became someone special to me.",
"",
"I like you, Mouze."
];

let i = 0;

function showText(){
if(i < message.length){
document.getElementById("text").innerHTML += message[i] + "<br>";
i++;
setTimeout(showText,2000);
}
}

showText();

</script>

</body>
</html>
<img src="lily.png" class="lily">
<style>
.lily{
position:fixed;
bottom:20px;
right:20px;
width:120px;
opacity:0.8;
}
</style>
