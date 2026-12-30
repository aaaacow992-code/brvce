<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BRVCE | Leave Your Mark</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: #080808;
      color: #f5f5f5;
      font-family: Arial, Helvetica, sans-serif;
    }

    header {
      padding: 28px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #292929;
    }

    .logo {
      font-size: 27px;
      font-weight: 900;
      letter-spacing: 5px;
    }

    nav a {
      color: #aaa;
      text-decoration: none;
      margin-left: 20px;
      font-size: 12px;
      letter-spacing: 2px;
    }

    .hero {
      min-height: 85vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 40px 20px;
      background: linear-gradient(135deg, #171717, #050505 70%);
    }

    .hero h1 {
      font-size: clamp(65px, 15vw, 150px);
      font-weight: 900;
      letter-spacing: 12px;
    }

    .slogan {
      letter-spacing: 7px;
      font-size: 13px;
      margin-top: 15px;
      color: #aaa;
    }

    .hero p {
      margin-top: 45px;
      color: #888;
      letter-spacing: 4px;
      font-size: 12px;
    }

    section {
      padding: 100px 8%;
      text-align: center;
    }

    .section-title {
      font-size: 32px;
      letter-spacing: 5px;
      margin-bottom: 25px;
    }

    .description {
      color: #999;
      max-width: 650px;
      margin: auto;
      line-height: 1.9;
      font-size: 15px;
    }

    .collection {
      background: #111;
    }

    .collection-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 20px;
      margin-top: 45px;
    }

    .collection-card {
      min-height: 300px;
      background: linear-gradient(145deg, #292929, #101010);
      border: 1px solid #333;
      display: flex;
      align-items: end;
      justify-content: center;
      padding: 30px;
    }

    .collection-card h3 {
      letter-spacing: 4px;
      font-size: 17px;
    }

    .coming {
      font-size: 13px;
      letter-spacing: 5px;
      color: #aaa;
      margin-top: 25px;
    }

    .socials {
      margin-top: 35px;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 25px;
    }

    .socials a {
      color: white;
      text-decoration: none;
      font-size: 12px;
      letter-spacing: 2px;
      border-bottom: 1px solid #777;
      padding-bottom: 7px;
    }

    footer {
      border-top: 1px solid #292929;
      padding: 35px 20px;
      text-align: center;
      color: #777;
      font-size: 11px;
      letter-spacing: 2px;
      line-height: 2.5;
    }

    footer a {
      color: white;
      text-decoration: none;
    }

    @media (max-width: 600px) {
      header {
        flex-direction: column;
        gap: 20px;
      }

      nav a {
        margin: 0 8px;
      }

      section {
        padding: 75px 7%;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">BRVCE</div>
    <nav>
      <a href="#about">ABOUT</a>
      <a href="#collection">COLLECTION</a>
      <a href="#contact">CONTACT</a>
    </nav>
  </header>

  <main>
    <div class="hero">
      <h1>BRVCE</h1>
      <div class="slogan">LEAVE YOUR MARK.</div>
      <p>THE FIRST CHAPTER IS COMING.</p>
    </div>

    <section id="about">
      <h2 class="section-title">THE BRAND</h2>
      <p class="description">
        BRVCE is more than clothing. It is an identity,
        a mindset and a statement. Built around individuality,
        confidence and timeless style.
        <br><br>
        This is only the beginning.
      </p>
    </section>

    <section class="collection" id="collection">
      <h2 class="section-title">THE FIRST CHAPTER</h2>
      <p class="description">
        A new chapter in style is on its way.
        The first BRVCE collection is coming soon.
      </p>

      <div class="collection-grid">
        <div class="collection-card">
          <h3>THE EVERYDAY</h3>
        </div>
        <div class="collection-card">
          <h3>THE LAYER</h3>
        </div>
      </div>

      <p class="coming">FIRST COLLECTION — COMING SOON</p>
    </section>

    <section id="contact">
      <h2 class="section-title">STAY CONNECTED</h2>
      <p class="description">
        Follow the journey. Be part of the first chapter.
      </p>

      <div class="socials">
        <a href="https://instagram.com/brvce.official">INSTAGRAM</a>
        <a href="https://wa.me/264814736120">WHATSAPP</a>
      </div>
    </section>
  </main>

  <footer>
    <div>BRVCE — LEAVE YOUR MARK.</div>
    <div>FOUNDER:
      <a href="https://instagram.com/ysl.kxngston">
        @ysl.kxngston
      </a>
    </div>
    <div>© BRVCE. ALL RIGHTS RESERVED.</div>
  </footer>

</body>
</html>
