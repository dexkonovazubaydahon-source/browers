<!doctype html>
<html lang="uz">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Z Browser X</title>

    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap"
      rel="stylesheet"
    />

    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: "Poppins", sans-serif;
      }

      body {
        overflow: hidden;
        background: #050505;
        color: white;
      }

      /* BACKGROUND */

      .bg {
        position: fixed;
        width: 100%;
        height: 100%;
        top: 0;
        left: 0;
        background-size: cover;
        background-position: center;
        animation: bg 20s infinite;
        filter: brightness(0.35);
        z-index: -2;
      }

      .bg::after {
        content: "";
        position: absolute;
        width: 100%;
        height: 100%;
        background: linear-gradient(
          to bottom,
          rgba(0, 0, 0, 0.4),
          rgba(0, 0, 0, 0.8)
        );
      }

      @keyframes bg {
        0% {
          background-image: url("https://images.unsplash.com/photo-1506744038136-46273834b3fb?q=80&w=1920");
        }

        33% {
          background-image: url("https://images.unsplash.com/photo-1519608487953-e999c86e7455?q=80&w=1920");
        }

        66% {
          background-image: url("https://images.unsplash.com/photo-1493246507139-91e8fad9978e?q=80&w=1920");
        }

        100% {
          background-image: url("https://images.unsplash.com/photo-1506744038136-46273834b3fb?q=80&w=1920");
        }
      }

      /* TOP */

      .top {
        width: 100%;
        padding: 25px;
        display: flex;
        justify-content: center;
      }

      .searchBox {
        width: 75%;
        display: flex;
        gap: 15px;
      }

      .searchBox input {
        flex: 1;
        padding: 18px 25px;
        border: none;
        outline: none;
        border-radius: 60px;
        font-size: 17px;
        background: rgba(255, 255, 255, 0.12);
        backdrop-filter: blur(12px);
        color: white;
        box-shadow: 0 0 20px rgba(255, 255, 255, 0.08);
      }

      .searchBox input::placeholder {
        color: #ddd;
      }

      .searchBox button {
        padding: 18px 28px;
        border: none;
        border-radius: 60px;
        background: linear-gradient(45deg, #00ff99, #00ccff);
        color: black;
        font-weight: bold;
        cursor: pointer;
        transition: 0.3s;
      }

      .searchBox button:hover {
        transform: scale(1.05);
      }

      /* LOGO */

      .logo {
        text-align: center;
        font-size: 60px;
        font-weight: 700;
        margin-top: 20px;
        letter-spacing: 2px;
        text-shadow: 0 0 25px #00ffcc;
      }

      .subtitle {
        text-align: center;
        margin-top: 10px;
        color: #ccc;
        font-size: 18px;
      }

      /* BLOCKS */

      .blocks {
        padding: 40px;
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 30px;
        margin-top: 30px;
      }

      .block {
        height: 190px;
        border-radius: 30px;
        background: rgba(255, 255, 255, 0.1);
        backdrop-filter: blur(15px);
        border: 1px solid rgba(255, 255, 255, 0.1);
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        transition: 0.35s;
        box-shadow: 0 0 30px rgba(255, 255, 255, 0.05);
      }

      .block:hover {
        transform: translateY(-10px) scale(1.03);
        box-shadow: 0 0 35px rgba(0, 255, 200, 0.3);
      }

      .icon {
        font-size: 55px;
        margin-bottom: 15px;
      }

      .block h2 {
        font-size: 24px;
        margin-bottom: 15px;
      }

      .block button {
        padding: 12px 24px;
        border: none;
        border-radius: 20px;
        background: linear-gradient(45deg, #00ff99, #00ccff);
        cursor: pointer;
        font-weight: bold;
      }

      /* IFRAME */

      iframe {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        border: none;
        display: none;
        z-index: 10;
        background: white;
      }

      .back {
        position: fixed;
        top: 20px;
        left: 20px;
        padding: 14px 24px;
        border: none;
        border-radius: 20px;
        background: rgba(0, 0, 0, 0.6);
        backdrop-filter: blur(10px);
        color: white;
        display: none;
        z-index: 20;
        cursor: pointer;
        font-size: 16px;
      }

      /* MOBILE */

      @media (max-width: 900px) {
        .blocks {
          grid-template-columns: 1fr;
        }

        .searchBox {
          width: 95%;
        }

        .logo {
          font-size: 42px;
        }
      }
    </style>
  </head>

  <body>
    <div class="bg"></div>

    <button class="back" id="backBtn" onclick="goHome()">⬅ Back</button>

    <div id="home">
      <div class="logo">Z Browser X</div>

      <div class="subtitle">Future AI Browser</div>

      <!-- SEARCH -->

      <div class="top">
        <div class="searchBox">
          <input
            type="text"
            id="search"
            placeholder="Google yoki sayt qidir..."
          />

          <button onclick="searchNow()">Search</button>
        </div>
      </div>

      <!-- BLOCKS -->

      <div class="blocks">
        <div class="block">
          <div class="icon">🌐</div>
          <h2>Google</h2>
          <button onclick="openBlock(1)">Open</button>
        </div>

        <div class="block">
          <div class="icon">🎮</div>
          <h2>Yandex Games</h2>
          <button onclick="openBlock(2)">Open</button>
        </div>

        <div class="block">
          <div class="icon">🤖</div>
          <h2>ChatGPT</h2>
          <button onclick="openBlock(3)">Open</button>
        </div>

        <div class="block">
          <div class="icon">💻</div>
          <h2>GitHub</h2>
          <button onclick="openBlock(4)">Open</button>
        </div>

        <div class="block">
          <div class="icon">📸</div>
          <h2>Instagram</h2>
          <button onclick="openBlock(5)">Open</button>
        </div>

        <div class="block">
          <div class="icon">▶️</div>
          <h2>YouTube</h2>
          <button onclick="openBlock(6)">Open</button>
        </div>
      </div>
    </div>

    <!-- BROWSER -->

    <iframe id="frame"></iframe>

    <script>
      /* SEARCH */

      function searchNow() {
        let q = document.getElementById("search").value;

        let frame = document.getElementById("frame");

        document.getElementById("home").style.display = "none";

        frame.style.display = "block";

        document.getElementById("backBtn").style.display = "block";

        if (q.includes(".com") || q.includes(".uz") || q.includes(".org")) {
          if (!q.startsWith("http")) {
            q = "https://" + q;
          }

          frame.src = q;
        } else {
          frame.src =
            "https://www.google.com/search?q=" + encodeURIComponent(q);
        }
      }

      /* BLOCKS */

      function openBlock(num) {
        let frame = document.getElementById("frame");

        document.getElementById("home").style.display = "none";

        frame.style.display = "block";

        document.getElementById("backBtn").style.display = "block";

        if (num == 1) {
          frame.src = "https://google.com";
        }

        if (num == 2) {
          frame.src = "https://yandex.com/games";
        }

        if (num == 3) {
          frame.src = "https://chatgpt.com";
        }

        if (num == 4) {
          frame.src = "https://github.com";
        }

        if (num == 5) {
          frame.src = "https://instagram.com";
        }

        if (num == 6) {
          let age = confirm("Siz 24+ yoshdan kattamisiz?");

          if (age) {
            frame.src = "https://youtube.com";
          } else {
            alert("Kirish rad etildi");

            goHome();
          }
        }
      }

      /* BACK */

      function goHome() {
        document.getElementById("home").style.display = "block";

        document.getElementById("frame").style.display = "none";

        document.getElementById("backBtn").style.display = "none";
      }
      /* SEARCH */

      function searchNow() {
        let q = document.getElementById("search").value;

        if (q.includes(".com") || q.includes(".uz") || q.includes(".org")) {
          if (!q.startsWith("http")) {
            q = "https://" + q;
          }

          window.open(q, "_blank");
        } else {
          window.open(
            "https://www.google.com/search?q=" + encodeURIComponent(q),
            "_blank",
          );
        }
      }

      /* BLOCKS */

      function openBlock(num) {
        if (num == 1) {
          window.location.href = "https://google.com";
        }

        if (num == 2) {
          window.location.href = "https://yandex.com/games";
        }

        if (num == 3) {
          window.location.href = "https://chatgpt.com";
        }

        if (num == 4) {
          window.location.href = "https://www.youtube.com";
        }

        if (num == 5) {
          window.location.href = "https://www.instagram.com";
        }

        if (num == 6) {
          let age = confirm("Siz 24+ yoshdan kattamisiz?");

          if (age) {
            window.location.href =
              "https://www.google.com/search?q=anime+seks&oq=&gs_lcrp=EgZjaHJvbWUqCQgDEEUYOxjCAzIJCAAQIxgnGOoCMgkIARAjGCcY6gIyCQgCECMYJxjqAjIJCAMQRRg7GMIDMgkIBBBFGDsYwgMyCQgFEEUYOxjCAzIJCAYQRRg7GMIDMgkIBxBFGDsYwgPSAQkyNDkwajBqMTWoAgiwAgHxBW9gr2zkJDoD&sourceid=chrome&ie=UTF-8";
          } else {
            alert("Beparosat! Sizga kirish rad etildi.");
          }
        }
      }
    </script>
  </body>
</html>
