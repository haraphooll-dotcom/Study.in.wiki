<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Study.in — Footer</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f5f7ff;
    }

    footer {
      background: #15152b;
      color: white;
      padding: 55px 7% 25px;
    }

    .footer-container {
      max-width: 1200px;
      margin: auto;
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 40px;
    }

    .footer-logo {
      font-size: 28px;
      font-weight: 800;
      color: #8b7cff;
      margin-bottom: 15px;
    }

    .footer-description {
      color: #aaa;
      line-height: 1.7;
      max-width: 350px;
    }

    .footer-column h3 {
      margin-bottom: 18px;
      font-size: 16px;
    }

    .footer-column a {
      display: block;
      color: #aaa;
      text-decoration: none;
      margin-bottom: 12px;
      transition: .2s;
    }

    .footer-column a:hover {
      color: #8b7cff;
      transform: translateX(3px);
    }

    .socials {
      display: flex;
      gap: 10px;
      margin-top: 20px;
    }

    .socials a {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: #242440;
      display: grid;
      place-items: center;
      color: white;
      text-decoration: none;
      transition: .2s;
    }

    .socials a:hover {
      background: #5b4cff;
      transform: translateY(-3px);
    }

    .footer-bottom {
      max-width: 1200px;
      margin: 40px auto 0;
      padding-top: 20px;
      border-top: 1px solid #292941;
      display: flex;
      justify-content: space-between;
      gap: 20px;
      color: #888;
      font-size: 13px;
    }

    @media(max-width: 750px) {

      .footer-container {
        grid-template-columns: 1fr 1fr;
      }

      .footer-brand {
        grid-column: 1 / -1;
      }

      .footer-bottom {
        flex-direction: column;
        text-align: center;
      }
    }

    @media(max-width: 450px) {

      .footer-container {
        grid-template-columns: 1fr;
      }

      .footer-brand {
        grid-column: auto;
      }
    }
  </style>
</head>

<body>

<footer>

  <div class="footer-container">

    <!-- BRAND -->
    <div class="footer-brand">

      <div class="footer-logo">
        Study.in
      </div>

      <p class="footer-description">
        Your all-in-one study space designed to help
        students learn smarter, stay focused and
        achieve their goals.
      </p>

      <div class="socials">
        <a href="#">𝕏</a>
        <a href="#">▶</a>
        <a href="#">◎</a>
        <a href="#">✉</a>
      </div>

    </div>


    <!-- PRODUCT -->
    <div class="footer-column">

      <h3>Study Tools</h3>

      <a href="#">AI Assistant</a>
      <a href="#">Smart Notes</a>
      <a href="#">Flashcards</a>
      <a href="#">Quizzes</a>
      <a href="#">Focus Timer</a>

    </div>


    <!-- COMPANY -->
    <div class="footer-column">

      <h3>Study.in</h3>

      <a href="#">About Us</a>
      <a href="#">Features</a>
      <a href="#">Contact</a>
      <a href="#">Feedback</a>

    </div>


    <!-- SUPPORT -->
    <div class="footer-column">

      <h3>Support</h3>

      <a href="#">Help Center</a>
      <a href="#">Privacy</a>
      <a href="#">Terms</a>
      <a href="#">Report a Problem</a>

    </div>

  </div>


  <div class="footer-bottom">

    <span>
      © 2026 Study.in. All rights reserved.
    </span>

    <span>
      Made for smarter learning 🚀
    </span>

  </div>

</footer>

</body>
</html>