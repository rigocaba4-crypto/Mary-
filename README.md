<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para Mary 🌼💛</title>

<style>
body {
  margin: 0;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(#ffe082, #fff8e1);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial;
}

/* Carta */
.carta {
  background: #fffde7;
  padding: 30px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
  width: 80%;
  max-width: 400px;
  z-index: 2;
}

h1 {
  font-size: 2rem;
}

button {
  margin-top: 15px;
  padding: 10px 20px;
  border: none;
  background: #ffd54f;
  border-radius: 10px;
  cursor: pointer;
}

.mensaje {
  display: none;
  margin-top: 15px;
  font-size: 1.2rem;
}

/* Flores */
.flor {
  position: absolute;
  top: -50px;
  font-size: 24px;
  animation: caer linear infinite;
}

@keyframes caer {
  to {
    transform: translateY(110vh);
  }
}
</style>

</head>

<body>

<!-- Música -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">
</audio>

<div class="carta">
  <h1>🌼 Para Mary 💛</h1>
  <p>Las flores amarillas me recuerdan a ti… porque haces todo más bonito 🌼✨</p>

  <button onclick="mostrar()">Abrir mensaje 💌</button>

  <div class="mensaje" id="msg">
    Gracias por tu amistad 💛  
    Eres una persona muy especial 🌼✨  
    Nunca cambies 💖
  </div>
</div>

<script>
function mostrar() {
  document.getElementById("msg").style.display = "block";
}

/* Flores animadas */
for (let i = 0; i < 25; i++) {
  let flor = document.createElement("div");
  flor.className = "flor";
  flor.innerHTML = "🌼";
  flor.style.left = Math.random() * 100 + "vw";
  flor.style.animationDuration = (3 + Math.random() * 5) + "s";
  document.body.appendChild(flor);
}
</script>

</body>
</html>
