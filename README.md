<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Friendship Day Anju</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(to right, #ffecd2, #fcb69f);
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      overflow: hidden;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    /* Round photo */
    .photo {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      overflow: hidden;
      border: 8px solid #fff;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      margin-bottom: 20px;
      z-index: 2;
    }

    .photo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    /* Glowing Text */
    h1 {
      color: #fff;
      font-size: 2em;
      background: rgba(255,64,129,0.8);
      padding: 10px 20px;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      z-index: 2;
      animation: glow 2s infinite alternate;
    }

    @keyframes glow {
      0% {
        text-shadow: 0 0 10px #ff4da6, 0 0 20px #ff4da6, 0 0 30px #ff0080;
      }
      100% {
        text-shadow: 0 0 20px #fff, 0 0 30px #ff66b2, 0 0 40px #ff1a8c;
      }
    }

    /* Hearts */
    .heart {
      position: absolute;
      width: 20px;
      height: 20px;
      transform: rotate(45deg);
      animation: floatUp 6s linear infinite;
      opacity: 0.7;
    }

    .heart::before,
    .heart::after {
      content: "";
      position: absolute;
      width: 20px;
      height: 20px;
      border-radius: 50%;
    }

    .heart::before {
      top: -10px;
      left: 0;
    }

    .heart::after {
      left: -10px;
      top: 0;
    }

    @keyframes floatUp {
      0% {
        bottom: -20px;
        opacity: 0;
        transform: translateX(0) rotate(45deg);
      }
      50% {
        opacity: 1;
      }
      100% {
        bottom: 100vh;
        opacity: 0;
        transform: translateX(20px) rotate(45deg);
      }
    }
  </style>
</head>
<body>

  <!-- Music -->
  <audio autoplay loop>
    <source src="friend.mp3.mp3" type="audio/mpeg">
  </audio>

  <!-- Photo -->
  <div class="photo">
    <img src="Anju.jpg" alt="Anju">
  </div>

  <!-- Glowing Text -->
  <h1>Happy Friendship Day Anju ❤️</h1>

  <!-- Floating Hearts Script -->
  <script>
    const colors = ["red", "pink", "gold", "#ff4081"];
    for (let i = 0; i < 50; i++) {
      const heart = document.createElement("div");
      heart.className = "heart";
      let size = Math.random() * 20 + 10; // 10-30px
      heart.style.width = size + "px";
      heart.style.height = size + "px";
      let color = colors[Math.floor(Math.random() * colors.length)];
      heart.style.background = color;
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (Math.random() * 4 + 3) + "s";
      heart.style.opacity = Math.random();

      // Set pseudo elements color
      heart.style.setProperty("background", color);
      heart.style.setProperty("--before-color", color);
      heart.style.setProperty("--after-color", color);

      document.body.appendChild(heart);
    }
  </script>

</body>
</html>
