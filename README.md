<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Demo Crash Game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background:#0b0f1a;
    color:#fff;
    text-align:center;
}
header{
    background:#11162a;
    padding:15px;
    font-size:22px;
    font-weight:bold;
}
.container{
    padding:20px;
}
.balance{
    font-size:18px;
    margin-bottom:10px;
}
.game-box{
    margin:20px auto;
    width:260px;
    height:120px;
    border-radius:10px;
    background:#151c3d;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:36px;
    font-weight:bold;
}
button{
    padding:12px 25px;
    font-size:16px;
    border:none;
    border-radius:6px;
    background:#3b82f6;
    color:white;
    cursor:pointer;
}
button:disabled{
    background:#555;
}
.note{
    margin-top:20px;
    font-size:13px;
    color:#aaa;
}
</style>
</head>
<body>

<header>🚀 Demo Crash Game</header>

<div class="container">
    <div class="balance">Demo Coins: <span id="balance">1000</span></div>

    <div class="game-box" id="multiplier">1.00x</div>

    <button id="startBtn" onclick="startGame()">Start Demo</button>

    <div class="note">
        This is a demo game for learning & UI testing only.<br>
        No real money. No deposit. No withdraw.
    </div>
</div>

<script>
let balance = 1000;
let multiplier = 1.00;
let interval;

function startGame(){
    document.getElementById("startBtn").disabled = true;
    multiplier = 1.00;
    document.getElementById("multiplier").innerText = multiplier.toFixed(2)+"x";

    interval = setInterval(()=>{
        multiplier += Math.random() * 0.15;
        document.getElementById("multiplier").innerText = multiplier.toFixed(2)+"x";

        if(Math.random() < 0.04){
            crash();
        }
    },300);
}

function crash(){
    clearInterval(interval);
    document.getElementById("multiplier").innerText = "CRASH 💥";
    document.getElementById("startBtn").disabled = false;
}
</script>

</body>
</html>
