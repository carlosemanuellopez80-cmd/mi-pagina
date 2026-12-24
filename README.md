@@ -0,0 +1,726 @@
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Feliz Navidad les desea MOAUTO</title>
    <style>
      :root {
        --gold: #ffd76a;
        --ice: #bfeaff;
      }

      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }

      html,
      body {
        width: 100%;
        height: 100%;
        overflow: hidden;
      }

      body {
        font-family: Georgia, "Times New Roman", serif;
        color: white;
        background:
          radial-gradient(
            circle at 50% 58%,
            rgba(39, 103, 133, 0.42),
            transparent 22%
          ),
          radial-gradient(
            ellipse at 50% 120%,
            #17465d 0,
            #091827 46%,
            #02040a 100%
          );
      }

      body::before {
        content: "";
        position: fixed;
        inset: 0;
        background:
          repeating-linear-gradient(
            118deg,
            transparent 0 70px,
            rgba(255, 255, 255, 0.012) 71px 72px
          ),
          linear-gradient(
            90deg,
            rgba(30, 196, 255, 0.05),
            transparent 20%,
            transparent 80%,
            rgba(255, 57, 122, 0.05)
          );
        pointer-events: none;
      }

      .stage {
        position: relative;
        width: 100vw;
        height: 100dvh;
        min-height: 520px;
        display: grid;
        place-items: center;
        perspective: 1100px;
        isolation: isolate;
      }

      .glow-line {
        position: absolute;
        left: 50%;
        top: 18%;
        width: 64%;
        height: 68%;
        transform: translateX(-50%);
        border-radius: 50%;
        background: radial-gradient(
          ellipse,
          rgba(255, 210, 90, 0.08),
          transparent 62%
        );
        filter: blur(12px);
        pointer-events: none;
      }

      .message {
        position: absolute;
        left: 50%;
        z-index: 30;
        width: min(92vw, 900px);
        transform: translateX(-50%);
        text-align: center;
        pointer-events: none;
        text-transform: uppercase;
      }

      .message.top {
        top: clamp(18px, 5vh, 54px);
      }

      .message.bottom {
        bottom: clamp(26px, 5.5vh, 58px);
        text-transform: lowercase;
      }

      .message h1,
      .message p {
        font-weight: 800;
        letter-spacing: clamp(0.04em, 0.55vw, 0.16em);
      }

      .message h1 {
        font-size: clamp(2rem, 5.4vw, 5.2rem);
        line-height: 0.96;
        background: linear-gradient(
          180deg,
          #fff 0%,
          #fff5bb 35%,
          #ffc85b 70%,
          #fff 100%
        );
        background-size: 100% 220%;
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
        filter: drop-shadow(0 0 8px rgba(255, 221, 109, 0.85));
        animation:
          titleShimmer 3.2s linear infinite,
          titleBlink 2.5s ease-in-out infinite;
      }

      .message p {
        margin-top: 8px;
        font-family: system-ui, sans-serif;
        font-size: clamp(1.05rem, 2.2vw, 2.1rem);
        color: #f8fbff;
        text-shadow:
          0 0 5px #fff,
          0 0 14px #8bdcff,
          0 0 30px #55baff;
        animation: bottomBlink 2s ease-in-out infinite alternate;
      }

      .scene {
        position: relative;
        width: min(72vh, 760px);
        height: min(68vh, 670px);
        margin-top: clamp(55px, 7vh, 100px);
        transform-style: preserve-3d;
        transform: rotateX(2deg);
      }

      .tree {
        position: absolute;
        left: 50%;
        bottom: 18%;
        width: 54%;
        height: 69%;
        transform: translateX(-50%);
        transform-style: preserve-3d;
        filter: drop-shadow(0 22px 22px rgba(0, 0, 0, 0.55));
      }

      .trunk {
        position: absolute;
        left: 50%;
        bottom: -5%;
        width: 14%;
        height: 19%;
        transform: translateX(-50%);
        border-radius: 20% 20% 8% 8%;
        background: linear-gradient(
          90deg,
          #352113 0,
          #85572c 38%,
          #4a2d18 72%,
          #25160e 100%
        );
        box-shadow: inset 8px 0 12px rgba(255, 208, 122, 0.12);
      }

      .tier {
        --w: 100%;
        position: absolute;
        left: 50%;
        transform: translateX(-50%);
        width: var(--w);
        clip-path: polygon(50% 0, 100% 100%, 0 100%);
        background: linear-gradient(
          105deg,
          rgba(7, 55, 31, 0.95) 0 28%,
          rgba(25, 133, 70, 0.98) 46%,
          #0d5735 68%,
          #06331f 100%
        );
        filter: drop-shadow(0 10px 8px rgba(0, 0, 0, 0.26));
        transform-style: preserve-3d;
      }

      .tier::after {
        content: "";
        position: absolute;
        inset: 5% 12% 0;
        clip-path: inherit;
        background: linear-gradient(
          90deg,
          transparent 0 30%,
          rgba(136, 255, 178, 0.16) 52%,
          transparent 80%
        );
      }

      .tier.top {
        --w: 47%;
        height: 31%;
        top: 1%;
        z-index: 4;
      }

      .tier.mid {
        --w: 68%;
        height: 39%;
        top: 23%;
        z-index: 3;
      }

      .tier.low {
        --w: 92%;
        height: 48%;
        top: 47%;
        z-index: 2;
      }

      .star {
        position: absolute;
        left: 50%;
        top: -10%;
        z-index: 10;
        transform: translateX(-50%) translateZ(40px);
        color: #fff5a3;
        font-size: clamp(48px, 7vw, 82px);
        line-height: 1;
        text-shadow:
          0 0 8px #fff,
          0 0 20px #ffd32b,
          0 0 44px #ff9d00;
        animation: starPulse 1.25s ease-in-out infinite alternate;
      }

      .ornaments,
      .orbit-lights,
      .gifts {
        position: absolute;
        inset: 0;
        transform-style: preserve-3d;
      }

      .ornament {
        position: absolute;
        z-index: 8;
        width: clamp(7px, 0.9vw, 12px);
        aspect-ratio: 1;
        border-radius: 50%;
        background: var(--c);
        box-shadow:
          inset -2px -2px 3px rgba(0, 0, 0, 0.25),
          0 0 7px 2px var(--c);
        animation: ornamentBlink var(--speed) ease-in-out infinite alternate;
        animation-delay: var(--delay);
      }

      .light {
        --size: clamp(5px, 0.65vw, 9px);
        position: absolute;
        z-index: 12;
        left: 50%;
        top: 50%;
        width: var(--size);
        aspect-ratio: 1;
        border-radius: 50%;
        background: var(--c);
        box-shadow:
          0 0 5px 1px #fff,
          0 0 12px 3px var(--c),
          0 0 25px 7px color-mix(in srgb, var(--c) 55%, transparent);
        transform-style: preserve-3d;
        animation: lightBlink var(--speed) ease-in-out infinite alternate;
        animation-delay: var(--delay);
      }

      .gift {
        --color: #e94155;
        --ribbon: #ffe98a;
        position: absolute;
        z-index: 14;
        width: var(--w);
        height: calc(var(--w) * 0.78);
        left: 50%;
        top: 72%;
        border-radius: 7px 7px 10px 10px;
        background:
          linear-gradient(135deg, rgba(255, 255, 255, 0.22), transparent 35%),
          var(--color);
        box-shadow:
          0 12px 18px rgba(0, 0, 0, 0.45),
          inset -8px -5px 12px rgba(0, 0, 0, 0.15);
        transform: translate(-50%, -50%) rotate(var(--rot)) translateZ(var(--z));
        transform-style: preserve-3d;
      }

      .gift::before {
        content: "";
        position: absolute;
        left: 42%;
        top: 0;
        width: 16%;
        height: 100%;
        background: var(--ribbon);
        box-shadow: inset 0 0 4px rgba(255, 255, 255, 0.7);
      }

      .gift::after {
        content: "";
        position: absolute;
        left: -2%;
        top: 38%;
        width: 104%;
        height: 18%;
        background: var(--ribbon);
      }

      .gift i,
      .gift i::before {
        position: absolute;
        z-index: 3;
        content: "";
        width: 42%;
        height: 38%;
        border: 5px solid var(--ribbon);
        border-radius: 70% 30% 60% 40%;
      }

      .gift i {
        left: 10%;
        top: -28%;
        transform: rotate(18deg);
      }

      .gift i::before {
        left: 72%;
        top: -5%;
        transform: rotate(90deg);
      }

      .floor-snow {
        position: absolute;
        z-index: 13;
        left: 50%;
        bottom: 10%;
        width: 78%;
        height: 12%;
        transform: translateX(-50%) rotateX(62deg);
        border-radius: 50%;
        background: radial-gradient(
          ellipse,
          rgba(235, 248, 255, 0.82),
          rgba(168, 213, 232, 0.34) 58%,
          transparent 70%
        );
        filter: blur(2px);
      }

      #snow {
        position: fixed;
        inset: 0;
        z-index: 20;
        width: 100%;
        height: 100%;
        pointer-events: none;
      }

      .music-button {
        position: fixed;
        right: clamp(12px, 2vw, 28px);
        bottom: clamp(12px, 2vw, 24px);
        z-index: 40;
        min-width: 48px;
        height: 48px;
        border: 1px solid rgba(255, 255, 255, 0.42);
        border-radius: 999px;
        background: rgba(8, 24, 42, 0.72);
        color: #fff;
        font:
          700 15px/1 system-ui,
          sans-serif;
        backdrop-filter: blur(10px);
        box-shadow: 0 8px 25px rgba(0, 0, 0, 0.28);
        cursor: pointer;
      }

      .music-button span {
        display: inline-block;
        padding: 0 12px 0 3px;
      }

      @keyframes titleShimmer {
        to {
          background-position: 0 100%;
        }
      }

      @keyframes titleBlink {
        0%,
        100% {
          opacity: 0.72;
          filter: drop-shadow(0 0 5px rgba(255, 221, 109, 0.5));
        }
        48%,
        58% {
          opacity: 1;
          filter: drop-shadow(0 0 16px rgba(255, 245, 170, 1));
        }
      }

      @keyframes bottomBlink {
        0%,
        30% {
          opacity: 0.48;
          text-shadow: 0 0 4px #fff;
        }
        70%,
        100% {
          opacity: 1;
          text-shadow:
            0 0 7px #fff,
            0 0 18px #8bdcff,
            0 0 38px #55baff;
        }
      }

      @keyframes starPulse {
        to {
          transform: translateX(-50%) translateZ(40px) scale(1.16) rotate(8deg);
        }
      }

      @keyframes ornamentBlink {
        0%,
        25% {
          opacity: 0.3;
          transform: scale(0.72);
        }
        100% {
          opacity: 1;
          transform: scale(1.25);
        }
      }

      @keyframes lightBlink {
        0%,
        35% {
          opacity: 0.25;
          filter: brightness(0.55);
        }
        100% {
          opacity: 1;
          filter: brightness(1.65);
        }
      }

      @media (max-width: 700px) {
        .stage {
          min-height: 480px;
        }
        .scene {
          width: 94vw;
          height: 62vh;
          margin-top: 70px;
        }
        .tree {
          width: 66%;
          height: 67%;
          bottom: 16%;
        }
        .message.top {
          top: 25px;
        }
        .message.bottom {
          bottom: 20px;
        }
      }

      @media (prefers-reduced-motion: reduce) {
        .message h1,
        .message p,
        .star,
        .ornament,
        .light {
          animation-duration: 7s;
        }
      }
    </style>
  </head>
  <body>
    <main class="stage">
      <div class="glow-line"></div>

      <header class="message top">
        <h1>Feliz Navidad les desea MOAUTO</h1>
      </header>

      <section class="scene" aria-label="Arbol de navidad tridimensional">
        <div class="floor-snow"></div>
        <div class="tree" id="tree">
          <div class="trunk"></div>
          <div class="tier top"></div>
          <div class="tier mid"></div>
          <div class="tier low"></div>
          <div class="star">★</div>
          <div class="ornaments" id="ornaments"></div>
        </div>
        <div class="orbit-lights" id="orbitLights"></div>
        <div class="gifts" id="gifts"></div>
      </section>

      <footer class="message bottom">
        <p>espero mi regalo 😁😁</p>
      </footer>
    </main>

    <canvas id="snow"></canvas>
    <button
      class="music-button"
      id="musicButton"
      type="button"
      aria-label="Activar musica"
    >
      🎵<span>Feliz Navidad</span>
    </button>

    <script>
      const colors = [
        "#ff3855",
        "#ffd447",
        "#54ec85",
        "#56c7ff",
        "#ef82ff",
        "#ffffff",
        "#ff9f43",
      ];

      const ornaments = document.getElementById("ornaments");
      for (let i = 0; i < 54; i++) {
        const row = i % 3;
        const angle = (i / 54) * Math.PI * 2;
        const centerY = [70, 145, 220][row];
        const radius = [42, 70, 98][row];
        const ornament = document.createElement("div");
        ornament.className = "ornament";
        ornament.style.setProperty("--c", colors[i % colors.length]);
        ornament.style.setProperty("--speed", 1.1 + (i % 7) * 0.12 + "s");
        ornament.style.setProperty("--delay", -i * 0.06 + "s");
        ornament.style.left = 50 + (Math.cos(angle) * radius) / 3.2 + "%";
        ornament.style.top = centerY + Math.sin(angle) * 12 + "px";
        ornaments.appendChild(ornament);
      }

      const orbitLights = document.getElementById("orbitLights");
      for (let i = 0; i < 100; i++) {
        const light = document.createElement("div");
        light.className = "light";
        light.style.setProperty("--c", colors[i % colors.length]);
        light.style.setProperty("--speed", 0.55 + (i % 8) * 0.11 + "s");
        light.style.setProperty("--delay", -i * 0.035 + "s");
        const progress = i / 100;
        const y = 20 + progress * 50;
        const angle = progress * Math.PI * 7.2 + (i % 2) * 0.8;
        const width = 23 + progress * 31;
        light.style.left = 50 + Math.cos(angle) * width + "%";
        light.style.top = y + Math.sin(angle * 1.25) * 3 + "%";
        orbitLights.appendChild(light);
      }

      const giftColors = [
        ["#e74b64", "#ffe69a"],
        ["#2aa79a", "#fff0a8"],
        ["#4d78d1", "#f7b84b"],
        ["#884ec5", "#9ee7ff"],
        ["#ef9c38", "#f3edbe"],
        ["#bd3e50", "#7ef4ca"],
        ["#d66c32", "#d9efff"],
      ];

      const gifts = document.getElementById("gifts");
      for (let i = 0; i < 30; i++) {
        const gift = document.createElement("div");
        gift.className = "gift";
        const pair = giftColors[i % giftColors.length];
        const angle = (i / 30) * Math.PI * 2;
        const radius = 25 + (i % 5) * 4;
        gift.style.setProperty("--color", pair[0]);
        gift.style.setProperty("--ribbon", pair[1]);
        gift.style.setProperty("--w", 42 + (i % 4) * 8 + "px");
        gift.style.setProperty("--rot", Math.random() * 38 - 19 + "deg");
        gift.style.setProperty("--z", -40 + (i % 7) * 12 + "px");
        gift.style.left = 50 + Math.cos(angle) * radius + "%";
        gift.style.top = 76 + Math.sin(angle) * 8 + "%";
        gift.innerHTML = "<i></i>";
        gifts.appendChild(gift);
      }

      const canvas = document.getElementById("snow");
      const ctx = canvas.getContext("2d");
      let flakes = [];

      function resizeSnow() {
        const ratio = window.devicePixelRatio || 1;
        canvas.width = innerWidth * ratio;
        canvas.height = innerHeight * ratio;
        canvas.style.width = innerWidth + "px";
        canvas.style.height = innerHeight + "px";
        ctx.setTransform(ratio, 0, 0, ratio, 0, 0);
        flakes = Array.from(
          { length: Math.min(190, Math.floor(innerWidth / 7)) },
          () => ({
            x: Math.random() * innerWidth,
            y: Math.random() * innerHeight,
            r: 1 + Math.random() * 3.4,
            speed: 0.45 + Math.random() * 1.6,
            drift: (Math.random() - 0.5) * 0.7,
            alpha: 0.35 + Math.random() * 0.65,
          }),
        );
      }

      function drawSnow() {
        ctx.clearRect(0, 0, innerWidth, innerHeight);
        for (const f of flakes) {
          f.y += f.speed;
          f.x += f.drift + Math.sin(f.y * 0.012) * 0.12;
          if (f.y > innerHeight + 8) {
            f.y = -8;
            f.x = Math.random() * innerWidth;
          }
          if (f.x < -8) f.x = innerWidth + 8;
          if (f.x > innerWidth + 8) f.x = -8;
          ctx.beginPath();
          ctx.fillStyle = `rgba(255,255,255,${f.alpha})`;
          ctx.shadowColor = "rgba(190,235,255,.9)";
          ctx.shadowBlur = f.r * 2;
          ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.shadowBlur = 0;
        requestAnimationFrame(drawSnow);
      }

      addEventListener("resize", resizeSnow);
      resizeSnow();
      drawSnow();

      let audioContext = null;
      let musicTimer = null;
      let playing = false;

      const melody = [
        659, 659, 659, 659, 659, 659, 659, 784, 523, 587, 659, 698, 698, 698,
        698, 659, 659, 659, 587, 587, 659, 587, 784,
      ];

      function tone(frequency, start, duration) {
        const oscillator = audioContext.createOscillator();
        const gain = audioContext.createGain();
        oscillator.type = "triangle";
        oscillator.frequency.setValueAtTime(frequency, start);
        gain.gain.setValueAtTime(0.0001, start);
        gain.gain.exponentialRampToValueAtTime(0.09, start + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.0001, start + duration);
        oscillator.connect(gain).connect(audioContext.destination);
        oscillator.start(start);
        oscillator.stop(start + duration + 0.03);
      }

      function playPhrase() {
        if (!playing || !audioContext) return;
        const now = audioContext.currentTime;
        melody.forEach((frequency, i) => {
          tone(frequency, now + i * 0.34, i % 11 === 0 ? 0.54 : 0.27);
        });
      }

      function stopMusic() {
        playing = false;
        if (musicTimer) clearInterval(musicTimer);
        musicTimer = null;
        if (audioContext) audioContext.close();
        audioContext = null;
        const span = document.querySelector("#musicButton span");
        span.textContent = "Feliz Navidad";
      }

      document
        .getElementById("musicButton")
        .addEventListener("click", async () => {
          if (playing) {
            stopMusic();
            return;
          }
          audioContext = new (
            window.AudioContext || window.webkitAudioContext
          )();
          await audioContext.resume();
          playing = true;
          playPhrase();
          musicTimer = setInterval(playPhrase, melody.length * 340);
          document.querySelector("#musicButton span").textContent =
            "Reproduciendo";
        });
    </script>
  </body>
</html>
