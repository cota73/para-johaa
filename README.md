# para-johaa
johaa
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>❤️ Para Vos ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:linear-gradient(135deg,#ff4d6d,#ff85a2);
    height:100vh;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    font-family:Arial, Helvetica, sans-serif;
}

.contenedor{
    text-align:center;
    z-index:2;
}

.corazon{
    position:relative;
    width:180px;
    height:180px;
    margin:auto;
    transform:rotate(-45deg);
    background:#ff003c;
    animation:latido 1s infinite;
    box-shadow:0 0 40px rgba(255,0,80,.8);
}

.corazon:before,
.corazon:after{
    content:"";
    position:absolute;
    width:180px;
    height:180px;
    background:#ff003c;
    border-radius:50%;
}

.corazon:before{
    top:-90px;
    left:0;
}

.corazon:after{
    left:90px;
    top:0;
}

.mensaje{
    margin-top:70px;
    color:white;
    font-size:2rem;
    font-weight:bold;
    text-shadow:2px 2px 10px rgba(0,0,0,.4);
    animation:aparecer 2s;
    max-width:700px;
    padding:0 20px;
}

@keyframes latido{
    0%{transform:rotate(-45deg) scale(1);}
    50%{transform:rotate(-45deg) scale(1.12);}
    100%{transform:rotate(-45deg) scale(1);}
}

@keyframes aparecer{
    from{
        opacity:0;
        transform:translateY(40px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.flotando{
    position:absolute;
    color:white;
    font-size:25px;
    animation:subir linear infinite;
    opacity:.8;
}

@keyframes subir{
    from{
        transform:translateY(100vh) scale(.5);
        opacity:0;
    }

    20%{
        opacity:1;
    }

    to{
        transform:translateY(-120vh) scale(1.6);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="contenedor">

<div class="corazon"></div>

<div class="mensaje">
Sos la persona que me alegra cada día ❤️<br><br>
Te amo mucho 💖
</div>

</div>

<script>

function crearCorazon(){

    const c=document.createElement("div");

    c.classList.add("flotando");

    c.innerHTML="❤";

    c.style.left=Math.random()*100+"vw";

    c.style.animationDuration=(4+Math.random()*5)+"s";

    c.style.fontSize=(15+Math.random()*40)+"px";

    document.body.appendChild(c);

    setTimeout(()=>{
        c.remove();
    },9000);

}

setInterval(crearCorazon,250);

</script>

</body>
</html>
