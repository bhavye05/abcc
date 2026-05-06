<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sorry Didi</title>

  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #09090f;
      overflow: hidden;
      font-family: 'Inter', sans-serif;
      position: relative;
      color: white;
      padding: 24px;
    }

    .gradient-1,
    .gradient-2 {
      position: absolute;
      border-radius: 50%;
      filter: blur(100px);
      z-index: 0;
    }

    .gradient-1 {
      width: 420px;
      height: 420px;
      background: rgba(99, 102, 241, 0.35);
      top: -120px;
      left: -100px;
    }

    .gradient-2 {
      width: 350px;
      height: 350px;
      background: rgba(236, 72, 153, 0.22);
      bottom: -120px;
      right: -80px;
    }

    .card {
      width: 100%;
      max-width: 920px;
      position: relative;
      z-index: 2;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 34px;
      padding: 65px;
      backdrop-filter: blur(20px);
      box-shadow:
      0 20px 60px rgba(0,0,0,0.45),
      inset 0 1px 0 rgba(255,255,255,0.05);
    }

    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 55px;
    }

    .tag {
      padding: 10px 18px;
      border-radius: 999px;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.08);
      color: #d1d5db;
      font-size: 0.88rem;
      letter-spacing: 1px;
    }

    .status {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: #818cf8;
      box-shadow: 0 0 18px #818cf8;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 5rem;
      line-height: 0.95;
      letter-spacing: -2px;
      margin-bottom: 28px;
    }

    .line {
      width: 90px;
      height: 2px;
      border-radius: 20px;
      background: linear-gradient(to right, #818cf8, #ec4899);
      margin-bottom: 42px;
    }

    .layout {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 36px;
      align-items: stretch;
    }

    .message {
      color: #dbe4f0;
      font-size: 1.08rem;
      line-height: 2;
      font-weight: 300;
    }

    .message strong {
      color: white;
      font-weight: 500;
    }

    .side-card {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 28px;
      padding: 35px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }

    .quote-mark {
      position: absolute;
      top: 18px;
      right: 22px;
      font-size: 4rem;
      opacity: 0.08;
      font-family: serif;
    }

    .quote {
      font-size: 1.25rem;
      line-height: 1.9;
      color: #f3f4f6;
      font-weight: 300;
    }

    .divider {
      width: 60px;
      height: 1px;
      background: rgba(255,255,255,0.15);
      margin: 26px 0 20px;
    }

    .sign {
      color: #9ca3af;
      letter-spacing: 1px;
      font-size: 0.95rem;
    }

    .footer {
      margin-top: 50px;
      padding-top: 24px;
      border-top: 1px solid rgba(255,255,255,0.08);
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: #9ca3af;
      font-size: 0.95rem;
    }

    .emoji {
      color: white;
    }

    @media(max-width: 820px) {

      .card {
        padding: 38px;
      }

      .layout {
        grid-template-columns: 1fr;
      }

      h1 {
        font-size: 3.5rem;
      }

      .footer {
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
      }
    }
  </style>
</head>
<body>

  <div class="gradient-1"></div>
  <div class="gradient-2"></div>

  <div class="card">

    <div class="topbar">
      <div class="tag">A sincere apology</div>
      <div class="status"></div>
    </div>

    <h1>Sorry<br>Didi.</h1>

    <div class="line"></div>

    <div class="layout">

      <div class="message">
        Thank you for the gift. I genuinely appreciate it more than I can explain.
        Sometimes I act immaturely and behak jata hu, but I never intend to hurt you.
        <br><br>

        Dil se sorry. I honestly don't know the perfect words right now,
        but I know I truly mean this apology.
        <br><br>

        Ab se nahi karunga. You are one of the best people in my life,
        and I understand your value.
        <br><br>

        <strong>
          Thank you once again for always being there.
          Best didi in the world.
        </strong>
      </div>

      <div class="side-card">

        <div class="quote-mark">“</div>

        <div class="quote">
          Some people deserve apologies that are honest,
          calm, and genuine — because they truly matter.
        </div>

        <div class="divider"></div>

        <div class="sign">
          — Bhavye
        </div>

      </div>

    </div>

    <div class="footer">
      <div>With respect & gratitude</div>
      <div class="emoji">❤️</div>
    </div>

  </div>

</body>
</html>
