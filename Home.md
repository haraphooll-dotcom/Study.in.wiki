<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Study.in — Learn Smarter</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f5f7ff;
      color: #171a2b;
    }

    /* NAVBAR */
    nav {
      height: 70px;
      background: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 7%;
      box-shadow: 0 2px 15px rgba(0,0,0,0.06);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 25px;
      font-weight: 800;
      color: #5b4cff;
    }

    .nav-links {
      display: flex;
      gap: 25px;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: #555;
      font-weight: 600;
    }

    .login-btn {
      background: #5b4cff;
      color: white;
      border: none;
      padding: 11px 20px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: bold;
    }

    /* HERO */
    .hero {
      min-height: 500px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 70px 7%;
      gap: 40px;
    }

    .hero-text {
      max-width: 600px;
    }

    .badge {
      display: inline-block;
      background: #e8e5ff;
      color: #5545e8;
      padding: 8px 14px;
      border-radius: 30px;
      font-size: 14px;
      font-weight: bold;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: clamp(40px, 7vw, 70px);
      line-height: 1.05;
      margin-bottom: 20px;
    }

    .hero h1 span {
      color: #5b4cff;
    }

    .hero p {
      font-size: 18px;
      color: #666;
      line-height: 1.7;
      margin-bottom: 30px;
    }

    .start-btn {
      background: #5b4cff;
      color: white;
      border: none;
      padding: 15px 28px;
      border-radius: 12px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 8px 25px rgba(91,76,255,0.3);
    }

    .explore-btn {
      background: white;
      color: #5b4cff;
      border: 2px solid #ddd;
      padding: 13px 25px;
      border-radius: 12px;
      margin-left: 10px;
      cursor: pointer;
      font-weight: bold;
    }

    /* HERO CARD */
    .hero-card {
      width: 360px;
      background: white;
      border-radius: 25px;
      padding: 25px;
      box-shadow: 0 20px 50px rgba(50,40,120,0.15);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      margin-bottom: 25px;
    }

    .progress {
      height: 10px;
      background: #eee;
      border-radius: 20px;
      overflow: hidden;
      margin: 12px 0;
    }

    .progress div {
      width: 72%;
      height: 100%;
      background: #5b4cff;
    }

    .subject {
      padding: 15px;
      background: #f5f4ff;
      border-radius: 15px;
      margin-top: 12px;
    }

    /* FEATURES */
    .section {
      padding: 60px 7%;
      background: white;
    }

    .section-title {
      text-align: center;
      font-size: 35px;
      margin-bottom: 10px;
    }

    .section-subtitle {
      text-align: center;
      color: #777;
      margin-bottom: 40px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .feature {
      padding: 28px;
      border-radius: 20px;
      background: #f7f7ff;
      transition: 0.3s;
      border: 1px solid #eee;
    }

    .feature:hover {
      transform: translateY(-7px);
      box-shadow: 0 15px 35px rgba(0,0,0,0.08);
    }

    .icon {
      font-size: 35px;
      margin-bottom: 15px;
    }

    .feature h3 {
      margin-bottom: 10px;
    }

    .feature p {
      color: #777;
      line-height: 1.5;
    }

    /* FOOTER */
    footer {
      background: #15152b;
      color: white;
      text-align: center;
      padding: 30px;
    }

    footer p {
      color: #aaa;
      margin-top: 8px;
    }

    /* MOBILE */
    @media(max-width: 800px) {

      nav {
        padding: 0 5%;
      }

      .nav-links {
        display: none;
      }

      .hero {
        flex-direction: column;
        text-align: center;
        padding: 50px 5%;
      }

      .hero-card {
        width: 100%;
        max-width: 380px;
      }

      .features {
        grid-template-columns: 1fr;
      }

      .explore-btn {
        margin-top: 10px;
        margin-left: 0;
      }
    }
  </style>
</head>

<body>

  <!-- NAVIGATION -->
  <nav>
    <div class="logo">Study.in</div>

    <ul class="nav-links">
      <li><a href="#">Home</a></li>
      <li><a href="#features">Features</a></li>
      <li><a href="#about">About</a></li>
    </ul>

    <button class="login-btn" onclick="login()">Login</button>
  </nav>


  <!-- HOME / HERO -->
  <section class="hero">

    <div class="hero-text">

      <div class="badge">
        ✨ Your AI-powered study space
      </div>

      <h1>
        Study <span>smarter.</span><br>
        Not harder.
      </h1>

      <p>
        Learn faster with smart notes, AI study tools,
        flashcards, quizzes, podcasts and powerful
        productivity features — all in one place.
      </p>

      <button class="start-btn" onclick="startLearning()">
        🚀 Start Learning
      </button>

      <button class="expl