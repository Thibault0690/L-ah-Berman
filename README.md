# L-ah-Berman[Valentine.html](https://github.com/user-attachments/files/25084228/Valentine.html)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">[Omer adam.mp3.mp3](https://github.com/user-attachments/files/25084231/Omer.adam.mp3.mp3)

  <title>Pour Léah 💘</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: Arial, sans-serif;
      height: 100vh;
      margin: 0;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .container {
      background: white;
      padding: 40px 50px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      position: relative;
      z-index: 2;
    }

    h1 {
      color: #ff4d6d;
      margin-bottom: 30px;
    }

    button {
      font-size: 18px;
      padding: 12px 30px;
      border-radius: 30px;
      border: none;
      cursor: pointer;
    }

    #yes {
      background-color: #ff4d6d;
      color: white;
      margin-right: 20px;
    }

    #no {
      background-color: #ccc;
      color: #333;
      position: absolute;
    }

    /* ❤️ CŒURS FLOTTANTS */
    .heart {
      position: absolute;
      color: #ff4d6d;
      animation: float 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes float {
      0% { transform: translateY(100vh); opacity: 0; }
      20% { opacity: 1; }
      100% { transform: translateY(-10vh); opacity: 0; }
    }
  </style>
</head>
<body>

  <audio id="music" src="omer-adam.mp3"></audio>

  <div class="container" id="box">
    <h1>Léah, mon cœur,<br>veux-tu être ma Valentine ? 💘</h1>
    <button id="yes" onclick="accept()">Oui 💖</button>
    <button id="no">Non 🙃</button>
  </div>

  <script>
    const noButton = document.getElementById("no");
    const box = document.getElementById("box");
    const music = document.getElementById("music");

    function moveButton() {
      const boxRect = box.getBoundingClientRect();
      const btnRect = noButton.getBoundingClientRect();
      noButton.style.left = Math.random() * (boxRect.width - btnRect.width) + "px";
      noButton.style.top = Math.random() * (boxRect.height - btnRect.height) + "px";
    }

    noButton.addEventListener("mouseover", moveButton);
    noButton.addEventListener("touchstart", moveButton);

    // 💖 Quand elle dit OUI
    function accept() {
      music.play();
      explosion();

      document.body.innerHTML = `
        <div style="
          height:100vh;
          display:flex;
          justify-content:center;
          align-items:center;
          background:linear-gradient(135deg, #ff9a9e, #fad0c4);
          font-family: Arial;
          text-align:center;
        ">
          <h1 style="color:white; font-size:42px;">
            💖 Léah 😍<br>
            Je t’aime fort 💕
          </h1>
        </div>
      `;
    }

    // ❤️ Cœurs normaux
    function createHeart() {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.fontSize = Math.random() * 20 + 15 + "px";
      heart.style.animationDuration = Math.random() * 3 + 4 + "s";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 7000);
    }
    setInterval(createHeart, 300);

    // 💥 Explosion de cœurs
    function explosion() {
      for (let i = 0; i < 40; i++) {
        const heart = document.createElement("div");
        heart.innerHTML = "❤️";
        heart.style.position = "absolute";
        heart.style.left = "50%";
        heart.style.top = "50%";
        heart.style.fontSize = Math.random() * 20 + 20 + "px";
        heart.style.transform = `translate(-50%, -50%)`;
        heart.style.transition = "all 1.5s ease-out";
        document.body.appendChild(heart);

        setTimeout(() => {
          heart.style.left = Math.random() * 100 + "vw";
          heart.style.top = Math.random() * 100 + "vh";
          heart.style.opacity = 0;
        }, 50);

        setTimeout(() => heart.remove(), 1600);
      }
    }
  </script>

</body>
</html>
