# desulab
EDU MASTER PRO Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DESUlabs | EDU MASTER PRO</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #f3f6fc;
  color: #172554;
}

header {
  background: #101c3b;
  color: white;
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  font-size: 23px;
  font-weight: bold;
}

.logo span {
  color: #49b8ff;
}

nav {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 14px;
}

.hero {
  text-align: center;
  padding: 85px 20px;
  background: linear-gradient(135deg,#101c3b,#174b91);
  color: white;
}

.hero h1 {
  font-size: 42px;
  margin-bottom: 15px;
}

.hero p {
  color: #d7e7ff;
  line-height: 1.7;
}

.btn {
  display: inline-block;
  background: #168cff;
  color: white;
  text-decoration: none;
  padding: 12px 22px;
  border-radius: 8px;
  margin: 18px 5px 0;
}

section {
  padding: 55px 7%;
}

.section-title {
  text-align: center;
  margin-bottom: 30px;
  font-size: 29px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}

.card {
  background: white;
  padding: 25px;
  border-radius: 14px;
  box-shadow: 0 5px 20px #17255412;
}

.card h3 {
  margin-bottom: 12px;
  color: #174b91;
}

.card p {
  color: #64748b;
  line-height: 1.6;
  font-size: 14px;
}

.card a {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 15px;
  background: #e8f2ff;
  color: #1454a0;
  border-radius: 7px;
  text-decoration: none;
  font-weight: bold;
}

footer {
  text-align: center;
  background: #101c3b;
  color: white;
  padding: 25px;
  line-height: 1.8;
}

@media(max-width:600px) {
  .hero h1 { font-size: 32px; }
  header { justify-content: center; }
  nav { justify-content: center; }
}
</style>
</head>

<body>

<header>
  <div class="logo">DESU<span>labs</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#study">Study</a>
    <a href="#diksha">Diksha</a>
    <a href="#robotics">Robotics</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>EDU MASTER PRO</h1>
  <p>Learn Better. Build Smarter. Achieve More.</p>
  <p>Welcome to DESUlabs – Your Digital Learning Platform.</p>
  <a href="#study" class="btn">Explore Learning</a>
</div>

<section id="study">
  <h2 class="section-title">Study Materials</h2>
  <div class="cards">

    <div class="card">
      <h3>Free PDF Books</h3>
      <p>Access your educational books and study resources.</p>
      <a href="https://ncert.nic.in/textbook.php">Explore Books</a>
    </div>

    <div class="card">
      <h3>Class 6–10 Notes</h3>
      <p>Study notes and learning resources for students.</p>
      <a href="https://diksha.gov.in/">Start Learning</a>
    </div>

    <div class="card">
      <h3>Online Learning</h3>
      <p>Discover digital learning resources.</p>
      <a href="https://diksha.gov.in/">Open Learning</a>
    </div>

  </div>
</section>

<section id="diksha">
  <h2 class="section-title">DIKSHA Learning</h2>
  <div class="cards">
    <div class="card">
      <h3>DIKSHA Portal</h3>
      <p>Explore educational courses and digital resources.</p>
      <a href="https://diksha.gov.in/" target="_blank">Visit DIKSHA</a>
    </div>
  </div>
</section>

<section id="robotics">
  <h2 class="section-title">Robotics Lab</h2>
  <div class="cards">

    <div class="card">
      <h3>Robotics Projects</h3>
      <p>Explore robotics, electronics and creative engineering.</p>
      <a href="https://www.arduino.cc/" target="_blank">Arduino</a>
    </div>

    <div class="card">
      <h3>Tinkercad 3D Design</h3>
      <p>Design 3D models and explore digital circuits.</p>
      <a href="https://www.tinkercad.com/" target="_blank">Open Tinkercad</a>
    </div>

    <div class="card">
      <h3>Electronics Learning</h3>
      <p>Learn about circuits and electronic components.</p>
      <a href="https://www.arduino.cc/en/Guide" target="_blank">Explore Arduino</a>
    </div>

  </div>
</section>

<section id="contact">
  <h2 class="section-title">About DESUlabs</h2>
  <div class="card">
    <p>DESUlabs is an educational platform created to make learning, technology and innovation accessible to students.</p>
  </div>
</section>

<footer>
  <h3>DESUlabs | EDU MASTER PRO</h3>
  <p>Learn • Create • Innovate</p>
  <p>© 2026 DESUlabs. All rights reserved.</p>
</footer>

</body>
</html>

