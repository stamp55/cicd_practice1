
<script setup>
import { ref } from 'vue'
import PlaceCard from './components/PlaceCard.vue'

const menuOpen = ref(false)

const places = [
  {
    id: '01',
    name: 'วัดภูมินทร์',
    subtitle: 'CULTURE & HERITAGE',
    location: 'อำเภอเมืองน่าน',
    description: 'ชมความงดงามของวัดเก่าแก่ สถาปัตยกรรมทรงจตุรมุข และภาพจิตรกรรมปู่ม่านย่าม่านอันเลื่องชื่อ',
    image: 'https://commons.wikimedia.org/wiki/Special:FilePath/%282020%29%20%E0%B8%A7%E0%B8%B1%E0%B8%94%E0%B8%A0%E0%B8%B9%E0%B8%A1%E0%B8%B4%E0%B8%99%E0%B8%97%E0%B8%A3%E0%B9%8C%20%E0%B8%AD.%E0%B9%80%E0%B8%A1%E0%B8%B7%E0%B8%AD%E0%B8%87%20%E0%B8%88.%E0%B8%99%E0%B9%88%E0%B8%B2%E0%B8%99%20%281%29.jpg',
    map: 'https://www.google.com/maps/search/?api=1&query=วัดภูมินทร์+น่าน'
  },
  {
    id: '02',
    name: 'ดอยเสมอดาว',
    subtitle: 'NATURE & ADVENTURE',
    location: 'อำเภอนาน้อย',
    description: 'สัมผัสทะเลหมอกยามเช้า ชมพระอาทิตย์ขึ้นและท้องฟ้าที่เต็มไปด้วยดวงดาวท่ามกลางขุนเขา',
    image: 'https://images.thaiholidayguide.com/images/attractions/si-nan-national-park-ge2018cd5.webp',
    map: 'https://www.google.com/maps/search/?api=1&query=ดอยเสมอดาว+น่าน'
  },
  {
    id: '03',
    name: 'บ่อเกลือ',
    subtitle: 'LOCAL LIFESTYLE',
    location: 'อำเภอบ่อเกลือ',
    description: 'เรียนรู้วิถีชีวิตชุมชนและภูมิปัญญาการทำเกลือสินเธาว์แบบโบราณ ท่ามกลางหุบเขาอันเงียบสงบ',
    image: 'https://assets.bucketlistly.blog/sites/5adf778b6eabcc00190b75b1/content_entry5b155bed5711a8176e9f9783/6014b7562d0baf000b1a288e/files/thailand-nan-travel-photo-20210129083259504-main-image.jpg',
    map: 'https://www.google.com/maps/search/?api=1&query=บ่อเกลือ+น่าน'
  }
]

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<template>
  <main class="nan">

    <!-- NAVIGATION -->
    <nav class="navbar">
      <a href="#home" class="logo" @click="closeMenu">
        NAN<span>.</span>
      </a>

      <button class="hamburger" @click="menuOpen = !menuOpen">
        {{ menuOpen ? '✕' : '☰' }}
      </button>

      <div class="nav-links" :class="{ active: menuOpen }">
        <a href="#home" @click="closeMenu">หน้าแรก</a>
        <a href="#about" @click="closeMenu">เกี่ยวกับน่าน</a>
        <a href="#places" @click="closeMenu">สถานที่ท่องเที่ยว</a>
        <a href="#footer" @click="closeMenu">ผู้จัดทำ</a>
      </div>

      <a href="#places" class="nav-cta">EXPLORE ↗</a>
    </nav>

    <!-- HERO FULL SCREEN -->
    <section class="hero" id="home">
      <img
        class="hero-background"
        src="https://www.blackstreetstore.com/wp-content/uploads/2024/09/%E0%B8%94%E0%B8%AD%E0%B8%A2%E0%B9%80%E0%B8%AA%E0%B8%A1%E0%B8%AD%E0%B8%94%E0%B8%B2%E0%B8%A75.jpg"
        alt="วิวภูเขาและทะเลหมอกดอยเสมอดาว"
      />

      <div class="hero-overlay"></div>

      <div class="hero-content">
        <div class="hero-tag">
          ✦ DISCOVER THE BEAUTY OF NORTHERN THAILAND
        </div>

        <h1>
          EXPLORE<br />
          <span>NAN</span>
        </h1>

        <h2>สัมผัสเสน่ห์เมืองน่าน</h2>

        <p>
          ดินแดนแห่งขุนเขา ธรรมชาติ และวัฒนธรรมล้านนา
        </p>

        <a href="#places" class="hero-button">
          ค้นพบสถานที่ท่องเที่ยว
          <span>↗</span>
        </a>
      </div>

      <div class="hero-info">
        <span>18°46' N / 100°46' E</span>
        <span>WELCOME TO NAN PROVINCE</span>
      </div>

      <div class="scroll-indicator">
        <span></span>
        SCROLL TO EXPLORE
      </div>

      <div class="hero-number">01 / 03</div>
    </section>

    <!-- INTRODUCTION -->
    <section class="intro" id="about">
      <div class="intro-left">
        <div class="section-label">01 — ABOUT NAN</div>

        <h2>
          เมืองน่าน<br />
          <span>เมืองแห่งความสุข</span>
        </h2>

        <p>
          จังหวัดน่าน ดินแดนทางภาคเหนือของประเทศไทย
          ที่เต็มไปด้วยเสน่ห์ของธรรมชาติและวัฒนธรรมล้านนา
          มีภูเขาสูงสลับซับซ้อน วัดเก่าแก่ และวิถีชีวิต
          ที่เรียบง่าย เป็นเมืองที่เหมาะสำหรับการพักผ่อน
          และออกเดินทางค้นหาประสบการณ์ใหม่ ๆ
        </p>

        <a href="#places" class="under-link">
          DISCOVER NAN <span>↗</span>
        </a>
      </div>

      <div class="intro-image">
        <img
          src="https://images.thaiholidayguide.com/images/attractions/si-nan-national-park-ge2018cd5.webp"
          alt="จุดชมวิวทะเลหมอกจังหวัดน่าน"
        />
        <div class="image-stamp">
          <strong>NAN</strong>
          <span>THAILAND</span>
        </div>
      </div>
    </section>

    <!-- DESTINATIONS -->
    <section class="destinations" id="places">
      <div class="section-label">02 — EXPLORE DESTINATIONS</div>

      <div class="destination-heading">
        <div>
          <h2>POPULAR <span>PLACES</span></h2>
          <p>สถานที่ท่องเที่ยวที่ไม่ควรพลาดในจังหวัดน่าน</p>
        </div>

        <div class="destination-count">
          03 <small>DESTINATIONS</small>
        </div>
      </div>

      <div class="places-grid">
        <article
          v-for="place in places"
          :key="place.id"
          class="place-card"
        >
          <div class="place-image">
            <img :src="place.image" :alt="place.name" loading="lazy" />

            <span class="place-number">{{ place.id }}</span>
            <span class="place-category">{{ place.subtitle }}</span>

            <a :href="place.map" target="_blank" class="image-arrow">
              ↗
            </a>
          </div>

          <div class="place-details">
            <span class="place-location">
              📍 {{ place.location }} จังหวัดน่าน
            </span>

            <h3>{{ place.name }}</h3>

            <p>{{ place.description }}</p>

            <a :href="place.map" target="_blank" class="place-link">
              VIEW LOCATION <span>↗</span>
            </a>
          </div>
        </article>
      </div>

      <!-- COMPONENT -->
      <div class="component-area">
        <div class="section-label">03 — MORE INFORMATION</div>
        <h2>DISCOVER MORE</h2>
        <PlaceCard />
      </div>
    </section>

    <!-- FULL WIDTH BANNER -->
    <section class="banner">
      <img
        src="https://www.blackstreetstore.com/wp-content/uploads/2024/09/%E0%B8%94%E0%B8%AD%E0%B8%A2%E0%B9%80%E0%B8%AA%E0%B8%A1%E0%B8%AD%E0%B8%94%E0%B8%B2%E0%B8%A75.jpg"
        alt="ธรรมชาติจังหวัดน่าน"
      />

      <div class="banner-overlay"></div>

      <div class="banner-content">
        <span>✦ THE BEAUTY OF NAN ✦</span>

        <h2>
          FIND YOUR<br />
          <span>HAPPINESS.</span>
        </h2>

        <p>น่าน... เมืองเล็ก ๆ ที่มีความสุขไม่เล็ก</p>

        <a href="#home">BACK TO TOP ↑</a>
      </div>
    </section>

    <!-- FOOTER -->
    <footer id="footer">
      <div class="footer-logo">NAN<span>.</span></div>

      <p>เว็บไซต์แนะนำสถานที่ท่องเที่ยวจังหวัดน่าน</p>

      <div class="footer-line"></div>

      <div class="author">
        DESIGNED & DEVELOPED BY
        <h3>นายธนภัทร์ พงศ์ศิริ</h3>
        <span>IT STUDENT • NAN TECHNICAL COLLEGE</span>
      </div>

      <div class="copyright">
        © 2026 NAN TRAVEL. ALL RIGHTS RESERVED.
      </div>
    </footer>

    <a href="#home" class="back-top">↑</a>

  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700;800&family=Playfair+Display:wght@400;500;600;700;800&display=swap');

:root {
  --gold: #d7b875;
  --dark: #07150d;
  --green: #10291b;
  --text: #f8f5ed;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 80px;
}

body {
  margin: 0;
  width: 100%;
  background: var(--dark);
  color: var(--text);
  font-family: 'Kanit', sans-serif;
}

#app {
  width: 100%;
  min-height: 100vh;
}

.nan {
  width: 100%;
  min-height: 100vh;
  overflow: hidden;
  background: var(--dark);
}

/* NAVIGATION */

.navbar {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 85px;
  padding: 0 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 50;
  background: linear-gradient(#0008, transparent);
  border-bottom: 1px solid #ffffff20;
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 34px;
  font-weight: 800;
  text-decoration: none;
  color: white;
}

.logo span,
.footer-logo span {
  color: var(--gold);
}

.nav-links {
  display: flex;
  gap: 40px;
}

.nav-links a {
  color: white;
  text-decoration: none;
  font-size: 14px;
  transition: .3s;
}

.nav-links a:hover {
  color: var(--gold);
}

.nav-cta {
  color: var(--gold);
  border: 1px solid var(--gold);
  padding: 11px 24px;
  font-size: 12px;
  text-decoration: none;
  letter-spacing: 2px;
  transition: .3s;
}

.nav-cta:hover {
  background: var(--gold);
  color: var(--dark);
}

.hamburger {
  display: none;
}

/* HERO */

.hero {
  height: 100vh;
  min-height: 650px;
  width: 100%;
  position: relative;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero-background {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  animation: heroZoom 18s ease-in-out infinite alternate;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(90deg, #06130de8, #06130d77 55%, #06130d15),
    linear-gradient(0deg, var(--dark), transparent 30%);
}

.hero-content {
  position: relative;
  z-index: 2;
  margin-left: 11%;
  margin-top: 30px;
  animation: fadeUp 1.2s ease;
}

.hero-tag {
  color: var(--gold);
  font-size: 12px;
  letter-spacing: 5px;
  margin-bottom: 30px;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(85px, 13vw, 175px);
  line-height: .86;
  letter-spacing: -7px;
}

.hero h1 span {
  color: var(--gold);
}

.hero h2 {
  font-size: 29px;
  font-weight: 400;
  margin-top: 35px;
}

.hero-content p {
  color: #ddd;
  font-weight: 300;
  margin-top: 12px;
}

.hero-button {
  margin-top: 35px;
  display: inline-flex;
  align-items: center;
  gap: 35px;
  padding: 17px 27px;
  background: var(--gold);
  color: var(--dark);
  text-decoration: none;
  transition: .4s;
}

.hero-button:hover {
  background: white;
  transform: translateY(-6px);
  box-shadow: 0 15px 40px #d7b87555;
}

.hero-button span {
  font-size: 22px;
}

.hero-info {
  position: absolute;
  bottom: 35px;
  left: 8%;
  right: 8%;
  z-index: 2;
  display: flex;
  justify-content: space-between;
  color: white;
  font-size: 10px;
  letter-spacing: 3px;
}

.scroll-indicator {
  position: absolute;
  bottom: 100px;
  right: 8%;
  z-index: 2;
  color: var(--gold);
  font-size: 10px;
  letter-spacing: 3px;
  writing-mode: vertical-rl;
}

.scroll-indicator span {
  display: inline-block;
  height: 60px;
  width: 1px;
  background: var(--gold);
  margin-bottom: 15px;
  animation: scrollLine 1.5s infinite;
}

.hero-number {
  position: absolute;
  right: 8%;
  top: 120px;
  font-family: 'Playfair Display', serif;
  color: var(--gold);
  font-size: 16px;
}

/* INTRO */

.intro {
  padding: 130px 10%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 90px;
  align-items: center;
}

.section-label {
  color: var(--gold);
  letter-spacing: 4px;
  font-size: 12px;
  margin-bottom: 28px;
}

.intro-left h2 {
  font-size: clamp(35px, 5vw, 55px);
  line-height: 1.5;
}

.intro-left h2 span {
  color: var(--gold);
}

.intro-left p {
  margin-top: 25px;
  color: #aab6ac;
  line-height: 2.2;
  font-weight: 300;
}

.under-link {
  display: inline-block;
  color: var(--gold);
  margin-top: 30px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--gold);
  text-decoration: none;
  letter-spacing: 2px;
}

.under-link span {
  margin-left: 20px;
}

.intro-image {
  height: 520px;
  position: relative;
  overflow: hidden;
}

.intro-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .8s;
}

.intro-image:hover img {
  transform: scale(1.1);
}

.image-stamp {
  position: absolute;
  bottom: 25px;
  left: 25px;
  background: var(--dark);
  padding: 15px 25px;
  display: flex;
  flex-direction: column;
}

.image-stamp strong {
  font-family: 'Playfair Display', serif;
  font-size: 25px;
  color: var(--gold);
}

.image-stamp span {
  font-size: 10px;
  letter-spacing: 3px;
}

/* DESTINATIONS */

.destinations {
  padding: 110px 8%;
  background: #0d2116;
}

.destination-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 55px;
}

.destination-heading h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(40px, 6vw, 75px);
}

.destination-heading h2 span {
  color: var(--gold);
}

.destination-heading p {
  color: #9ca99f;
  margin-top: 12px;
}

.destination-count {
  font-family: 'Playfair Display', serif;
  color: var(--gold);
  font-size: 48px;
}

.destination-count small {
  display: block;
  text-align: right;
  font-family: 'Kanit', sans-serif;
  font-size: 10px;
  letter-spacing: 3px;
}

.places-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 25px;
}

.place-card {
  background: #14291d;
  border: 1px solid #ffffff13;
  overflow: hidden;
  transition: .5s;
}

.place-card:hover {
  transform: translateY(-13px);
  border-color: var(--gold);
  box-shadow: 0 25px 50px #0005;
}

.place-image {
  height: 310px;
  position: relative;
  overflow: hidden;
}

.place-image::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(0deg, #0009, transparent 60%);
  pointer-events: none;
}

.place-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .8s;
}

.place-card:hover .place-image img {
  transform: scale(1.12);
}

.place-number {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 2;
  font-family: 'Playfair Display', serif;
  font-size: 42px;
}

.place-category {
  position: absolute;
  bottom: 20px;
  left: 20px;
  z-index: 2;
  color: var(--gold);
  font-size: 10px;
  letter-spacing: 3px;
}

.image-arrow {
  position: absolute;
  top: 20px;
  right: 20px;
  z-index: 3;
  background: var(--gold);
  color: var(--dark);
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  text-decoration: none;
  border-radius: 50%;
  transition: .3s;
}

.image-arrow:hover {
  transform: rotate(45deg);
}

.place-details {
  padding: 27px;
}

.place-location {
  color: var(--gold);
  font-size: 12px;
}

.place-details h3 {
  font-size: 29px;
  margin: 12px 0;
}

.place-details p {
  color: #aab6ac;
  line-height: 2;
  font-size: 13px;
  min-height: 105px;
}

.place-link {
  display: inline-block;
  color: var(--gold);
  border-bottom: 1px solid var(--gold);
  padding-bottom: 10px;
  margin-top: 22px;
  text-decoration: none;
  font-size: 11px;
  letter-spacing: 2px;
  transition: .3s;
}

.place-link span {
  margin-left: 12px;
}

.place-link:hover {
  color: white;
  padding-left: 8px;
}

.component-area {
  margin-top: 100px;
}

.component-area h2 {
  font-family: 'Playfair Display', serif;
  color: var(--gold);
  font-size: 45px;
  margin-bottom: 35px;
}

/* BANNER */

.banner {
  height: 650px;
  width: 100%;
  position: relative;
  display: grid;
  place-items: center;
  text-align: center;
  overflow: hidden;
}

.banner > img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.banner-overlay {
  position: absolute;
  inset: 0;
  background: #06140dc9;
}

.banner-content {
  position: relative;
  z-index: 2;
}

.banner-content > span {
  color: var(--gold);
  letter-spacing: 5px;
  font-size: 12px;
}

.banner-content h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(50px, 8vw, 100px);
  line-height: 1;
  margin: 30px 0;
}

.banner-content h2 span {
  color: var(--gold);
}

.banner-content p {
  color: #ddd;
  margin-bottom: 35px;
}

.banner-content a {
  display: inline-block;
  color: var(--gold);
  border: 1px solid var(--gold);
  text-decoration: none;
  padding: 15px 30px;
  letter-spacing: 3px;
  font-size: 11px;
  transition: .3s;
}

.banner-content a:hover {
  background: var(--gold);
  color: var(--dark);
}

/* FOOTER */

footer {
  background: #050e09;
  text-align: center;
  padding: 80px 20px 30px;
}

.footer-logo {
  font-family: 'Playfair Display', serif;
  font-size: 60px;
  font-weight: 800;
}

footer p {
  color: #aab6ac;
  margin-top: 15px;
}

.footer-line {
  height: 1px;
  background: #ffffff20;
  max-width: 500px;
  margin: 40px auto;
}

.author {
  color: var(--gold);
  font-size: 11px;
  letter-spacing: 3px;
}

.author h3 {
  font-size: 23px;
  color: white;
  letter-spacing: 0;
  margin: 15px 0;
}

.author span {
  color: #819087;
}

.copyright {
  border-top: 1px solid #ffffff15;
  margin-top: 60px;
  padding-top: 25px;
  color: #68776d;
  font-size: 10px;
  letter-spacing: 2px;
}

/* BACK TO TOP */

.back-top {
  position: fixed;
  bottom: 25px;
  right: 25px;
  z-index: 40;
  width: 48px;
  height: 48px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  color: var(--dark);
  background: var(--gold);
  text-decoration: none;
  font-size: 24px;
  box-shadow: 0 5px 20px #0005;
  transition: .3s;
}

.back-top:hover {
  transform: translateY(-7px);
  background: white;
}

/* ANIMATION */

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes heroZoom {
  from { transform: scale(1); }
  to { transform: scale(1.12); }
}

@keyframes scrollLine {
  0%, 100% { opacity: .3; transform: scaleY(.7); }
  50% { opacity: 1; transform: scaleY(1); }
}

/* RESPONSIVE */

@media (max-width: 1000px) {
  .places-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .intro {
    gap: 40px;
  }
}

@media (max-width: 700px) {
  .navbar {
    height: 75px;
    padding: 0 6%;
  }

  .hamburger {
    display: block;
    background: transparent;
    color: white;
    border: 0;
    font-size: 27px;
    cursor: pointer;
  }

  .nav-links {
    display: none;
    position: absolute;
    top: 75px;
    left: 0;
    width: 100%;
    padding: 25px;
    background: #0a1a10;
    flex-direction: column;
    gap: 25px;
  }

  .nav-links.active {
    display: flex;
  }

  .nav-cta {
    display: none;
  }

  .hero {
    min-height: 700px;
  }

  .hero-content {
    margin-left: 7%;
    margin-right: 5%;
  }

  .hero h1 {
    font-size: clamp(75px, 17vw, 110px);
    letter-spacing: -4px;
  }

  .hero h2 {
    font-size: 23px;
  }

  .hero-tag {
    font-size: 9px;
    letter-spacing: 2px;
  }

  .hero-info {
    font-size: 8px;
    letter-spacing: 1px;
  }

  .scroll-indicator,
  .hero-number {
    display: none;
  }

  .intro {
    grid-template-columns: 1fr;
    padding: 80px 7%;
  }

  .intro-image {
    height: 350px;
  }

  .destinations {
    padding: 80px 6%;
  }

  .destination-heading {
    display: block;
  }

  .destination-count {
    margin-top: 20px;
  }

  .places-grid {
    grid-template-columns: 1fr;
  }

  .place-image {
    height: 280px;
  }

  .place-details p {
    min-height: auto;
  }

  .banner {
    height: 500px;
  }
}
</style>
