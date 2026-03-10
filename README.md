<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For You ❤️</title>

<style>
/*if you're reading this you're acc such a nerd i love it */
body{
margin:0;
height:100vh;
overflow:hidden;
background:url("image.png") center/cover no-repeat;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
font-family:Arial;
color:white;
text-align:center;
cursor:none;
}



.star{
position:absolute;
width:2px;
height:2px;
background:white;
opacity:0.8;
}



.heart{
position:absolute;
font-size:20px;
animation:float 6s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);}
100%{transform:translateY(-10vh);}
}



.cursor-heart{
position:absolute;
pointer-events:none;
animation:fade 1s forwards;
}

@keyframes fade{
to{
opacity:0;
transform:translateY(-20px);
}
}

h1{
font-size:40px;
margin-bottom:20px;
}

button{
padding:14px 30px;
font-size:20px;
border:none;
border-radius:40px;
margin:10px;
cursor:pointer;
}

#start{
background:white;
color:#ff4b6e;
}

#yes{
background:#ff4b6e;
color:white;
}

#no{
background:#444;
color:white;
position:absolute;
}

#message{
display:none;
font-size:34px;
margin-top:20px;
}

.confetti{
position:absolute;
font-size:25px;
animation:burst 2s forwards;
}

@keyframes burst{
0%{transform:scale(0);}
100%{transform:scale(1.6) translateY(-200px);opacity:0;}
}

</style>
</head>

<body>

<h1 id="question">hehe I made something for you Barinaa 💌</h1>

<button id="start">Start ❤️</button>

<div id="buttons" style="display:none;">
<button id="yes">Yes 💖</button>
<button id="no">No 😢</button>
</div>

<div id="message">hehehhee you're the best 💕</div>

<!-- YOUR MUSIC -->
<audio id="music" loop>
<source src="music.mp3" type="audio/mpeg">
</audio>

<script>



const startBtn=document.getElementById("start")

startBtn.onclick=()=>{

document.getElementById("music").play()

startBtn.style.display="none"

document.getElementById("question").innerText="I've been meaning to ask you this for a while, so here goes nothing. \n Barina do you want to be my girlfriend ?❤️" 

document.getElementById("buttons").style.display="block"

}




for(let i=0;i<120;i++){

const star=document.createElement("div")
star.className="star"

star.style.left=Math.random()*100+"vw"
star.style.top=Math.random()*100+"vh"

document.body.appendChild(star)

}




function createHeart(){

const heart=document.createElement("div")
heart.className="heart"
heart.innerHTML="💖"

heart.style.left=Math.random()*100+"vw"
heart.style.fontSize=(15+Math.random()*25)+"px"

document.body.appendChild(heart)

setTimeout(()=>heart.remove(),6000)

}

setInterval(createHeart,300)




document.addEventListener("mousemove",(e)=>{

const heart=document.createElement("div")

heart.className="cursor-heart"
heart.innerHTML="💘"

heart.style.left=e.pageX+"px"
heart.style.top=e.pageY+"px"

document.body.appendChild(heart)

setTimeout(()=>heart.remove(),1000)

})




const noBtn=document.getElementById("no")

noBtn.addEventListener("mouseover",()=>{

const x=Math.random()*(window.innerWidth-100)
const y=Math.random()*(window.innerHeight-100)

noBtn.style.left=x+"px"
noBtn.style.top=y+"px"

})




document.getElementById("yes").onclick=()=>{

document.getElementById("message").style.display="block"

for(let i=0;i<120;i++){

const conf=document.createElement("div")
conf.className="confetti"

const emojis=["💖","💕","💘","❤️","💞"]

conf.innerHTML=emojis[Math.floor(Math.random()*emojis.length)]

conf.style.left=Math.random()*100+"vw"
conf.style.top=Math.random()*100+"vh"

document.body.appendChild(conf)

setTimeout(()=>conf.remove(),2000)

}

}

</script>

</body>
</html>
