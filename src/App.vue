
<template>
  <main class="nan">

    <!-- NAVBAR -->
    <nav class="nav">
      <a href="#" class="brand">NAN<span>.</span></a>
      <div class="nav-menu">
        <a href="#home">HOME</a>
        <a href="#about">ABOUT</a>
        <a href="#places">DESTINATIONS</a>
      </div>
      <a href="#places" class="nav-contact">EXPLORE ↗</a>
    </nav>

    <!-- FULL SCREEN HERO -->
    <section class="hero" id="home">
      <img class="hero-img"
        src="https://commons.wikimedia.org/wiki/Special:FilePath/Doi_Samer_Dao.jpg"
        alt="ดอยเสมอดาว จังหวัดน่าน">

      <div class="hero-shade"></div>

      <div class="hero-text">
        <div class="eyebrow">✦ THE BEAUTY OF NORTHERN THAILAND</div>
        <h1>DISCOVER<br><span>NAN</span></h1>
        <h2>สัมผัสเสน่ห์เมืองน่าน</h2>
        <p>ธรรมชาติ วัฒนธรรม และความงดงามที่รอให้คุณค้นพบ</p>

        <a href="#places" class="hero-btn">
          EXPLORE DESTINATIONS <span>↗</span>
        </a>
      </div>

      <div class="hero-bottom">
        <span>18°46' N / 100°46' E</span>
        <span>WELCOME TO NAN PROVINCE</span>
      </div>

      <div class="vertical-text">TRAVEL • EXPLORE • EXPERIENCE</div>
    </section>

    <!-- INTRO -->
    <section class="about" id="about">
      <div class="about-img">
        <img
          src="https://commons.wikimedia.org/wiki/Special:FilePath/WatPhumin10.jpg"
          alt="วัดภูมินทร์">
        <span class="img-caption">NAN / THAILAND</span>
      </div>

      <div class="about-text">
        <div class="label">01 — WELCOME TO NAN</div>
        <h2>เมืองน่าน<br><span>เมืองแห่งความสุข</span></h2>
        <p>
          จังหวัดน่าน เป็นจังหวัดเล็ก ๆ ทางภาคเหนือของประเทศไทย
          ที่เต็มไปด้วยเสน่ห์ของธรรมชาติ ภูเขาสูง วัดวาอารามเก่าแก่
          และวัฒนธรรมล้านนาที่สืบทอดมายาวนาน
          เป็นจุดหมายปลายทางที่เหมาะสำหรับการพักผ่อน
          และสัมผัสวิถีชีวิตอันเรียบง่าย
        </p>
        <a href="#places" class="text-link">DISCOVER MORE ↗</a>
      </div>
    </section>

    <!-- DESTINATIONS -->
    <section class="destinations" id="places">
      <div class="label">02 — MUST VISIT PLACES</div>

      <div class="heading">
        <div>
          <h2>EXPLORE <span>NAN</span></h2>
          <p>3 สถานที่ท่องเที่ยวที่ไม่ควรพลาด</p>
        </div>
        <span class="total">03 / PLACES</span>
      </div>

      <!-- CARD 1 -->
      <article class="place-card">
        <div class="place-photo">
          <img
            src="https://commons.wikimedia.org/wiki/Special:FilePath/WatPhumin10.jpg"
            alt="วัดภูมินทร์ จังหวัดน่าน">
          <span class="photo-number">01</span>
        </div>
        <div class="place-info">
          <span class="place-type">CULTURE & HERITAGE</span>
          <h3>วัดภูมินทร์</h3>
          <span class="location">📍 อำเภอเมือง จังหวัดน่าน</span>
          <p>
            วัดเก่าแก่คู่บ้านคู่เมืองน่าน มีเอกลักษณ์ด้วย
            สถาปัตยกรรมทรงจตุรมุข และภาพจิตรกรรมฝาผนัง
            ปู่ม่านย่าม่าน หรือภาพกระซิบรักบันลือโลก
          </p>
          <a target="_blank"
            href="https://www.google.com/maps/search/?api=1&query=วัดภูมินทร์+น่าน">
            VIEW LOCATION ↗
          </a>
        </div>
      </article>

      <!-- CARD 2 -->
      <article class="place-card reverse">
        <div class="place-photo">
          <img
            src="https://commons.wikimedia.org/wiki/Special:FilePath/Doi_Samer_Dao.jpg"
            alt="ดอยเสมอดาว จังหวัดน่าน">
          <span class="photo-number">02</span>
        </div>
        <div class="place-info">
          <span class="place-type">NATURE & ADVENTURE</span>
          <h3>ดอยเสมอดาว</h3>
          <span class="location">📍 อำเภอนาน้อย จังหวัดน่าน</span>
          <p>
            สถานที่ท่องเที่ยวทางธรรมชาติที่มีทิวทัศน์
            ภูเขาสลับซับซ้อน สามารถชมทะเลหมอก
            พระอาทิตย์ขึ้น และท้องฟ้าที่เต็มไปด้วยดวงดาว
          </p>
          <a target="_blank"
            href="https://www.google.com/maps/search/?api=1&query=ดอยเสมอดาว+น่าน">
            VIEW LOCATION ↗
          </a>
        </div>
      </article>

      <!-- CARD 3 -->
      <article class="place-card">
        <div class="place-photo">
          <img
            src="https://m-culture.in.th/media/big/536924"
            alt="บ่อเกลือสินเธาว์ จังหวัดน่าน">
          <span class="photo-number">03</span>
        </div>
        <div class="place-info">
          <span class="place-type">LOCAL LIFESTYLE</span>
          <h3>บ่อเกลือ</h3>
          <span class="location">📍 อำเภอบ่อเกลือ จังหวัดน่าน</span>
          <p>
            สัมผัสวิถีชีวิตชุมชนกลางหุบเขา
            ชมบ่อเกลือสินเธาว์ภูเขาและภูมิปัญญาการต้มเกลือ
            แบบโบราณที่สืบทอดกันมายาวนาน
          </p>
          <a target="_blank"
            href="https://www.google.com/maps/search/?api=1&query=บ่อเกลือ+น่าน">
            VIEW LOCATION ↗
          </a>
        </div>
      </article>
    </section>

    <!-- BIG BANNER -->
    <section class="banner">
      <div class="banner-overlay"></div>
      <div class="banner-content">
        <span>✦ YOUR JOURNEY STARTS HERE ✦</span>
        <h2>FIND YOUR<br>OWN <span>HAPPINESS.</span></h2>
        <p>น่าน... เมืองเล็ก ๆ ที่เต็มไปด้วยความประทับใจ</p>
        <a href="#home">BACK TO TOP ↑</a>
      </div>
    </section>

    <!-- FOOTER -->
    <footer>
      <div class="footer-logo">NAN<span>.</span></div>
      <p>เว็บไซต์แนะนำสถานที่ท่องเที่ยวจังหวัดน่าน</p>
      <div class="creator">
        DESIGNED & DEVELOPED BY
        <h3>นายธนภัทร์ พงศ์ศิริ</h3>
      </div>
      <div class="copyright">
        © 2026 NAN TRAVEL — ALL RIGHTS RESERVED.
      </div>
    </footer>

  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700;800&family=Playfair+Display:wght@400;500;600;700;800&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 80px;
}

body, #app {
  width: 100%;
  min-height: 100%;
  margin: 0;
}

body {
  background: #08140e;
  color: white;
  font-family: 'Kanit', sans-serif;
}

.nan {
  width: 100%;
  min-height: 100vh;
  overflow: hidden;
  background: #08140e;
}

/* NAVBAR */

.nav {
  position: absolute;
  z-index: 20;
  top: 0;
  left: 0;
  width: 100%;
  height: 85px;
  padding: 0 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(#0007, transparent);
  border-bottom: 1px solid #ffffff20;
}

.brand {
  font-family: 'Playfair Display', serif;
  font-size: 32px;
  color: white;
  font-weight: 800;
  text-decoration: none;
}

.brand span, .footer-logo span {
  color: #d9bb75;
}

.nav-menu {
  display: flex;
  gap: 40px;
}

.nav-menu a {
  text-decoration: none;
  color: white;
  font-size: 12px;
  letter-spacing: 2px;
  transition: .3s;
}

.nav-menu a:hover {
  color: #d9bb75;
}

.nav-contact {
  color: #d9bb75;
  border: 1px solid #d9bb75;
  padding: 11px 23px;
  text-decoration: none;
  font-size: 12px;
  transition: .3s;
}

.nav-contact:hover {
  background: #d9bb75;
  color: #08140e;
}

/* HERO FULL SCREEN */

.hero {
  position: relative;
  width: 100%;
  height: 100vh;
  min-height: 650px;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  animation: zoom 15s ease-in-out infinite alternate;
}

.hero-shade {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(90deg, #07150cdb 0%, #07150c88 45%, transparent 100%),
    linear-gradient(0deg, #08140e 0%, transparent 30%);
}

.hero-text {
  position: relative;
  z-index: 2;
  margin-left: 11%;
  margin-top: 40px;
  animation: fadeUp 1.2s ease;
}

.eyebrow {
  color: #d9bb75;
  font-size: 12px;
  letter-spacing: 5px;
  margin-bottom: 30px;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(85px, 13vw, 175px);
  line-height: .85;
  letter-spacing: -7px;
}

.hero h1 span {
  color: #d9bb75;
}

.hero h2 {
  font-size: 30px;
  font-weight: 400;
  margin-top: 35px;
}

.hero-text p {
  color: #ddd;
  font-weight: 300;
  margin-top: 12px;
  font-size: 16px;
}

.hero-btn {
  margin-top: 35px;
  display: inline-flex;
  gap: 35px;
  align-items: center;
  padding: 17px 27px;
  color: #08140e;
  background: #d9bb75;
  text-decoration: none;
  font-size: 12px;
  letter-spacing: 2px;
  transition: .4s;
}

.hero-btn:hover {
  background: white;
  transform: translateY(-5px);
  box-shadow: 0 10px 40px #d9bb7555;
}

.hero-btn span {
  font-size: 20px;
}

.hero-bottom {
  position: absolute;
  z-index: 2;
  bottom: 35px;
  left: 8%;
  right: 8%;
  display: flex;
  justify-content: space-between;
  font-size: 10px;
  letter-spacing: 3px;
  color: #ddd;
}

.vertical-text {
  position: absolute;
  right: 35px;
  top: 45%;
  writing-mode: vertical-rl;
  letter-spacing: 4px;
  font-size: 10px;
  color: #d9bb75;
}

/* ABOUT */

.about {
  width: 100%;
  padding: 130px 10%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 90px;
  align-items: center;
}

.about-img {
  position: relative;
  height: 550px;
}

.about-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .5s;
}

.about-img:hover img {
  transform: scale(.97);
}

.img-caption {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: #08140e;
  color: #d9bb75;
  padding: 10px 20px;
  font-size: 11px;
  letter-spacing: 3px;
}

.label {
  font-size: 12px;
  color: #d9bb75;
  letter-spacing: 4px;
  margin-bottom: 30px;
}

.about-text h2 {
  font-size: 48px;
  line-height: 1.5;
}

.about-text h2 span {
  color: #d9bb75;
}

.about-text p {
  color: #aab5ac;
  line-height: 2.2;
  font-size: 15px;
  margin-top: 25px;
  font-weight: 300;
}

.text-link {
  display: inline-block;
  margin-top: 35px;
  padding-bottom: 10px;
  border-bottom: 1px solid #d9bb75;
  color: #d9bb75;
  text-decoration: none;
  letter-spacing: 3px;
  font-size: 12px;
}

/* DESTINATIONS */

.destinations {
  width: 100%;
  padding: 110px 10%;
  background: #0d2016;
}

.heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 65px;
}

.heading h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(40px, 6vw, 75px);
}

.heading h2 span {
  color: #d9bb75;
}

.heading p {
  color: #9ca99f;
  margin-top: 10px;
}

.total {
  color: #d9bb75;
  font-size: 12px;
  letter-spacing: 3px;
}

.place-card {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 70px;
  align-items: center;
  margin-bottom: 100px;
}

.place-card:last-child {
  margin-bottom: 0;
}

.place-card.reverse .place-photo {
  order: 2;
}

.place-photo {
  height: 440px;
  position: relative;
  overflow: hidden;
}

.place-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .8s;
}

.place-photo:hover img {
  transform: scale(1.1);
}

.photo-number {
  position: absolute;
  top: 20px;
  left: 25px;
  font-family: 'Playfair Display', serif;
  font-size: 55px;
  color: white;
  text-shadow: 0 3px 15px #000;
}

.place-type {
  font-size: 11px;
  letter-spacing: 4px;
  color: #d9bb75;
}

.place-info h3 {
  font-size: 48px;
  margin: 18px 0;
}

.location {
  color: #d9bb75;
  font-size: 13px;
}

.place-info p {
  color: #aab5ac;
  line-height: 2.1;
  margin-top: 25px;
  font-size: 15px;
}

.place-info a {
  display: inline-block;
  margin-top: 35px;
  color: #d9bb75;
  text-decoration: none;
  letter-spacing: 3px;
  font-size: 12px;
  border-bottom: 1px solid #d9bb75;
  padding-bottom: 10px;
  transition: .3s;
}

.place-info a:hover {
  color: white;
  padding-left: 12px;
}

/* BANNER */

.banner {
  height: 650px;
  position: relative;
  display: grid;
  place-items: center;
  text-align: center;
  background: url('https://commons.wikimedia.org/wiki/Special:FilePath/Doi_Samer_Dao.jpg') center/cover fixed;
}

.banner-overlay {
  position: absolute;
  inset: 0;
  background: #06130caa;
}

.banner-content {
  position: relative;
  z-index: 2;
}

.banner-content > span {
  color: #d9bb75;
  letter-spacing: 5px;
  font-size: 12px;
}

.banner-content h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(55px, 9vw, 110px);
  line-height: 1;
  margin: 30px 0;
}

.banner-content h2 span {
  color: #d9bb75;
}

.banner-content p {
  color: #ddd;
  margin-bottom: 35px;
}

.banner-content a {
  display: inline-block;
  border: 1px solid #d9bb75;
  color: #d9bb75;
  text-decoration: none;
  padding: 15px 30px;
  font-size: 12px;
  letter-spacing: 3px;
  transition: .3s;
}

.banner-content a:hover {
  background: #d9bb75;
  color: #08140e;
}

/* FOOTER */

footer {
  text-align: center;
  padding: 80px 20px 30px;
  background: #06110b;
}

.footer-logo {
  font-family: 'Playfair Display', serif;
  font-size: 55px;
  font-weight: 800;
}

footer p {
  color: #9ca99f;
  margin: 15px 0 45px;
}

.creator {
  font-size: 11px;
  color: #d9bb75;
  letter-spacing: 3px;
}

.creator h3 {
  color: white;
  font-family: 'Kanit', sans-serif;
  font-size: 22px;
  letter-spacing: 0;
  margin-top: 15px;
}

.copyright {
  border-top: 1px solid #26372c;
  margin-top: 60px;
  padding-top: 25px;
  color: #69776e;
  font-size: 10px;
  letter-spacing: 2px;
}

/* ANIMATIONS */

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(60px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes zoom {
  from { transform: scale(1); }
  to { transform: scale(1.12); }
}

/* RESPONSIVE */

@media(max-width: 850px) {
  .about {
    grid-template-columns: 1fr;
    gap: 45px;
  }

  .about-img {
    height: 400px;
  }

  .place-card {
    grid-template-columns: 1fr;
    gap: 30px;
  }

  .place-card.reverse .place-photo {
    order: 0;
  }

  .place-photo {
    height: 400px;
  }
}

@media(max-width: 600px) {
  .nav {
    height: 75px;
    padding: 0 5%;
  }

  .brand {
    font-size: 25px;
  }

  .nav-menu {
    display: none;
  }

  .hero {
    min-height: 650px;
  }

  .hero-text {
    margin-left: 7%;
    margin-right: 5%;
  }

  .hero h1 {
    font-size: 85px;
    letter-spacing: -4px;
  }

  .hero h2 {
    font-size: 23px;
  }

  .hero-bottom {
    font-size: 8px;
    letter-spacing: 1px;
  }

  .vertical-text {
    display: none;
  }

  .about, .destinations {
    padding: 75px 7%;
  }

  .about-text h2 {
    font-size: 38px;
  }

  .heading {
    display: block;
  }

  .total {
    display: inline-block;
    margin-top: 20px;
  }

  .place-photo {
    height: 280px;
  }

  .place-info h3 {
    font-size: 36px;
  }

  .banner {
    height: 500px;
    background-attachment: scroll;
  }
}
</style>
