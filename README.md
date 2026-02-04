# OLD-IS-GOLD
OLD
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Shafna Is Getting Old 😼</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: "Poppins", "Comic Sans MS", cursive;
      background: radial-gradient(circle at top, #ffe6f0, #ffd6a5, #fff);
      height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: rgba(255,255,255,0.96);
      border-radius: 32px;
      padding: 35px 30px;
      max-width: 430px;
      text-align: center;
      box-shadow:
        0 25px 60px rgba(0,0,0,0.18),
        0 0 40px rgba(255,111,145,0.25);
      animation: float 5s ease-in-out infinite;
      z-index: 2;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-14px); }
    }

    h1 {
      color: #ff5f87;
      font-size: 2.3rem;
      text-shadow: 0 2px 6px rgba(255,95,135,0.4);
    }

    p {
      color: #444;
      font-size: 1.1rem;
      line-height: 1.6;
    }

    .main-cat {
      font-size: 5.8rem;
      cursor: pointer;
      animation: wiggle 2.2s infinite;
      filter: drop-shadow(0 5px 10px rgba(0,0,0,0.2));
    }

    @keyframes wiggle {
      0% { transform: rotate(0deg); }
      25% { transform: rotate(7deg); }
      50% { transform: rotate(0deg); }
      75% { transform: rotate(-7deg); }
      100% { transform: rotate(0deg); }
    }

    .buttons {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 18px;
    }

    button {
      padding: 12px 22px;
      border: none;
      border-radius: 30px;
      font-size: 0.95rem;
      cursor: pointer;
      transition: 0.3s;
      color: white;
      box-shadow: 0 8px 18px rgba(0,0,0,0.15);
    }

    button:hover {
      transform: scale(1.08);
    }

    .truth {
      background: linear-gradient(135deg, #ff6f91, #ff9671);
    }

    .lie {
      background: linear-gradient(135deg, #7ed6df, #70a1ff);
    }

    .scan {
      background: linear-gradient(135deg, #b983ff, #ff9ff3);
      margin-top: 14px;
    }

    .message {
      margin-top: 18px;
      font-size: 1.05rem;
      color: #ff5f87;
      min-height: 40px;
    }

    /* Walking cats */
    .bg-cat {
      position: absolute;
      font-size: 3rem;
      opacity: 0.9;
      animation: walk linear infinite;
      cursor: pointer;
      transition: transform 0.3s;
    }

    .bg-cat.react {
      animation: panic 0.6s infinite alternate;
    }

    @keyframes walk {
      from { transform: translateX(-120px); }
      to { transform: translateX(110vw); }
    }

    @keyframes panic {
      from { transform: translateY(0) rotate(-5deg); }
      to { transform: translateY(-20px) rotate(5deg); }
    }

    /* Screaming cat */
    #screamCat {
      position: fixed;
      bottom: 20%;
      left: -120px;
      font-size: 4rem;
      z-index: 5;
      pointer-events: none;
      display: none;
      transition: transform 1s linear;
    }
  </style>
</head>
<body>

  <!-- Background cats -->
  <div class="bg-cat" style="top:10%; animation-duration:16s;">🐈</div>
  <div class="bg-cat" style="top:32%; animation-duration:22s;">🐈‍⬛</div>
  <div class="bg-cat" style="top:60%; animation-duration:18s;">🐈</div>
  <div class="bg-cat" style="top:82%; animation-duration:25s;">🐈‍⬛</div>

  <!-- Screaming cat -->
  <div id="screamCat">🐱</div>

  <div class="card">
    <div class="main-cat" id="mainCat" onclick="meow()">🐱</div>

    <h1>Shafna is getting old</h1>

    <p>
      Don’t panic 😌<br>
      Aging is just life adding<br>
      ✨extra personality✨
    </p>

    <div class="buttons">
      <button class="lie" onclick="lie()">Lie to me</button>
      <button class="truth" onclick="truth()">Tell me the truth</button>
    </div>

    <button class="scan" onclick="warning()">Run age scanner 😈</button>

    <div class="message" id="message"></div>
  </div>

  <!-- Audio -->
  <audio id="meowSound">
    <source src="https://www.myinstants.com/media/sounds/cat-screaming.mp3" type="audio/mpeg">
  </audio>

  <script>
    function meow() {
      document.getElementById("meowSound").play();
    }

    function lie() {
      const arr = [
        "You haven’t aged a day 😇",
        "Scientists are confused by how young you look ✨",
        "Age? Never heard of her 🐱",
        "Still legally adorable 😌"
      ];
      show(arr);
    }

    function truth() {
      const arr = [
        "Okay… maybe just a tiny bit 😏",
        "Your joints know the truth 🦴",
        "Still cute. Slightly wiser 💤",
        "You now enjoy naps unironically 😼"
      ];
      show(arr);
    }

    function warning() {
      const proceed = confirm(
        "⚠️ AGE DETECTED ⚠️\n\nThis scan may reveal:\n• wisdom\n• naps\n• suspicious noises when standing up\n\nProceed anyway?"
      );

      if (proceed) scan();
      else document.getElementById("message").innerText =
        "Wise choice 😌 The cats approve.";
    }

    function scan() {
      const msg = document.getElementById("message");
      const cats = document.querySelectorAll(".bg-cat");
      const mainCat = document.getElementById("mainCat");
      const screamCat = document.getElementById("screamCat");

      cats.forEach(c => c.classList.add("react"));
      mainCat.style.transform = "rotate(15deg) scale(1.1)";

      msg.innerText = "Scanning age... 🧪🐱";

      screamCat.style.display = "block";
      screamCat.style.transform = "translateX(120vw)";
      document.getElementById("meowSound").play();

      setTimeout(() => {
        msg.innerText = "Cats are panicking... 😳";
      }, 1200);

      setTimeout(() => {
        msg.innerText = "Result: Too cute to measure 😈✨";
        cats.forEach(c => c.classList.remove("react"));
        mainCat.style.transform = "rotate(0) scale(1)";
        screamCat.style.display = "none";
        screamCat.style.transform = "translateX(0)";
      }, 3000);
    }

    function show(arr) {
      document.getElementById("message").innerText =
        arr[Math.floor(Math.random() * arr.length)];
    }
  </script>

</body>
</html>
