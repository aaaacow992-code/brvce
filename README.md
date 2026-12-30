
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

body {
  background: #080808;
  color: #fff;
  font-family: Arial, sans-serif;
}

header {
  padding: 25px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #333;
}

.logo {
  font-size: 28px;
  font-weight: 900;
  letter-spacing: 6px;
}

nav a {
  color: #aaa;
  text-decoration: none;
  margin-left: 15px;
  font-size: 11px;
  letter-spacing: 2px;
}

.hero {
  min-height: 75vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(135deg, #252525, #050505);
  padding: 30px;
}

.hero h1 {
  font-size: clamp(65px, 15vw, 145px);
  letter-spacing: 12px;
}

.hero p {
  margin-top: 20px;
  letter-spacing: 6px;
  color: #aaa;
}

section {
  padding: 85px 8%;
  text-align: center;
}

h2 {
  letter-spacing: 5px;
  margin-bottom: 25px;
}

.description {
  color: #999;
  line-height: 1.8;
  max-width: 650px;
  margin: auto;
}

.gallery {
  background: #111;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 18px;
  margin-top: 40px;
}

.gallery-item img {
  width: 100%;
  height: 420px;
  object-fit: cover;
  display: block;
  background: #222;
}

.gallery-item h3 {
  padding: 18px;
  letter-spacing: 4px;
  font-size: 13px;
}

.coming {
  margin-top: 35px;
  color: #aaa;
  letter-spacing: 5px;
}

.socials {
  display: flex;
  justify-content: center;
  gap: 25px;
  flex-wrap: wrap;
  margin-top: 30px;
}

.socials a {
  color: white;
  text-decoration: none;
  font-size: 12px;
  letter-spacing: 2px;
}

footer {
  border-top: 1px solid #333;
  padding: 35px;
  text-align: center;
  color: #888;
  font-size: 11px;
  line-height: 2.5;
}

footer a {
  color: white;
  text-decoration: none;
}

@media(max-width: 600px) {
  header {
    flex-direction: column;
    gap: 20px;
  }

  .gallery-grid {
    grid-template-columns: 1fr;
  }

  .gallery-item img {
    height: 400px;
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

<div class="hero">
  <h1>BRVCE</h1>
  <p>LEAVE YOUR MARK.</p>
  <p>THE FIRST CHAPTER IS COMING.</p>
</div>

<section id="about">
  <h2>THE BRAND</h2>
  <p class="description">
    BRVCE is more than clothing.
    It is an identity, a mindset and a statement.
    Built around individuality, confidence and timeless style.
    This is only the beginning.
  </p>
</section>

<section class="gallery" id="collection">
  <h2>THE FIRST CHAPTER</h2>
  <p class="description">
    Four faces. One identity. One statement.
    Discover the BRVCE world.
  </p>

  <div class="gallery-grid">

    <div class="gallery-item">
      <img src="Brvce%20women%20.jpg" alt="BRVCE women">
      <h3>BRVCE WOMEN</h3>
    </div>

    <div class="gallery-item">
      <img src="Brvce%20man%20.jpg" alt="BRVCE men">
      <h3>BRVCE MEN</h3>
    </div>

    <div class="gallery-item">
      <img src="Brvce%20girl%20.jpg" alt="BRVCE girls">
      <h3>BRVCE GIRLS</h3>
    </div>

    <div class="gallery-item">
      <img src="Brvce%20boy%20.jpg" alt="BRVCE boys">
      <h3>BRVCE BOYS</h3>
    </div>

  </div>

  <p class="coming">FIRST COLLECTION — COMING SOON</p>
</section>

<section id="contact">
  <h2>STAY CONNECTED</h2>
  <p class="description">
    Follow the journey. Be part of the first chapter.
  </p>

  <div class="socials">
    <a href="https://instagram.com/brvce.official">INSTAGRAM</a>
    <a href="https://wa.me/264814736120">WHATSAPP</a>
  </div>
</section>

<footer>
  <div>BRVCE — LEAVE YOUR MARK.</div>
  <div>
    FOUNDER:
    <a href="https://instagram.com/ysl.kxngston">
      @ysl.kxngston
    </a>
  </div>
  <div>ALL RIGHTS RESERVED.</div>
</footer>

</body>
</html> 
