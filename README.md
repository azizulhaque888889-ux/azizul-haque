# azizul-haque
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Proposal For You ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      font-family: 'Poppins', sans-serif;
      color: white;
      text-align: center;
      overflow: hidden;
    }

    h1 {
      font-size: 3rem;
      margin-bottom: 20px;
      animation: fadeIn 2s ease-in-out;
    }

    h2 {
      font-size: 2rem;
      margin: 15px 0;
      animation: fadeIn 3s ease-in-out;
    }

    button {
      font-size: 1.2rem;
      padding: 12px 25px;
      margin: 10px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      transition: 0.3s;
    }

    #yes {
      background: #e30875;
      color: rgb(15, 239, 160);
    }

    #no {
      background: #dc3545;
      color: rgb(42, 20, 206);
      position: absolute;
    }

    button:hover {
      transform: scale(1.1);
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .hearts {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: -1;
    }

    .heart {
      position: absolute;
      width: 20px;
      height: 20px;
      background: rgb(239, 0, 0);
      transform: rotate(45deg);
      animation: float 5s linear infinite;
    }

    .heart:before,
    .heart:after {
      content: '';
      position: absolute;
      width: 20px;
      height: 20px;
      background: rgb(12, 5, 5);
      border-radius: 50%;
    }

    .heart:before { top: -10px; left: 0; }
    .heart:after { left: -10px; top: 0; }

    @keyframes float {
      0% { transform: translateY(0) rotate(45deg); opacity: 1; }
      100% { transform: translateY(-800px) rotate(45deg); opacity: 0; }
    }
  </style>
</head>
<body>

  <h1>Hey My Love ❤️</h1>
  <h2>Will You Be Mine Forever? 💍</h2>
  
  <div>
    <button id="yes">Yes 💖</button>
    <button id="no">No 💔</button>
  </div>

  <div class="hearts"></div>

  <script>
    const noBtn = document.getElementById("no");
    const yesBtn = document.getElementById("yes");

    // "No" button moves away
    noBtn.addEventListener("mouseover", () => {
      const x = Math.floor(Math.random() * window.innerWidth - 50);
      const y = Math.floor(Math.random() * window.innerHeight - 50);
      noBtn.style.left = `${x}px`;
      noBtn.style.top = `${y}px`;
    });

    // "Yes" button click
    yesBtn.addEventListener("click", () => {
      document.body.innerHTML = "<h1>Yay! ❤️ You said YES! 💍</h1><h2>I Love You Forever 😘</h2>";
    });

    // Floating hearts
    function createHeart() {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.style.left = Math.random() * window.innerWidth + "px";
      document.querySelector(".hearts").appendChild(heart);

      setTimeout(() => heart.remove(), 5000);
    }

    setInterval(createHeart, 300);
  </script>
</body>
</html>
