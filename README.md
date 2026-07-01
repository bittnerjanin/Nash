<!DOCTYPE html>
<html>
<head>
    <title>For Nash ❤️</title>

    <style>
        body{
            margin:0;
            background:#ffd6e7;
            overflow:hidden;
            font-family:Arial, sans-serif;
            display:flex;
            justify-content:center;
            align-items:center;
            height:100vh;
        }

        .heart{
            position:absolute;
            color:#ff3b6b;
            font-size:25px;
            animation:float 8s linear infinite;
        }

        @keyframes float{
            from{
                transform:translateY(100vh);
                opacity:1;
            }
            to{
                transform:translateY(-120vh);
                opacity:0;
            }
        }

        .box{
            text-align:center;
            z-index:10;
        }

        h1{
            color:#ff2d55;
        }

        button{
            background:#ff4f81;
            color:white;
            border:none;
            padding:15px 30px;
            border-radius:30px;
            font-size:18px;
            cursor:pointer;
        }

        button:hover{
            background:#ff2d55;
        }

        #message{
            display:none;
            margin-top:30px;
            font-size:40px;
            color:#d4004d;
            font-weight:bold;
        }
    </style>
</head>

<body>

<div class="box">
    <h1>Click the Button ❤️</h1>

    <button onclick="showLove()">
        Open Me 💌
    </button>

    <div id="message">
        ❤️ I love you, Nash ❤️
    </div>
</div>

<script>

function showLove(){
    document.getElementById("message").style.display="block";
}

for(let i=0;i<80;i++){

    let heart=document.createElement("div");

    heart.className="heart";

    heart.innerHTML="❤️";

    heart.style.left=Math.random()*100+"vw";

    heart.style.animationDuration=(Math.random()*5+5)+"s";

    heart.style.fontSize=(Math.random()*25+15)+"px";

    heart.style.animationDelay=Math.random()*5+"s";

    document.body.appendChild(heart);
}

</script>

</body>
</html>
