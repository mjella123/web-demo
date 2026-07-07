# web-demo
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tasty Bites Restaurant</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #111;
  color: #fff;
}

/* NAVBAR */
header {
  background: #000;
  padding: 15px;
  text-align: center;
  font-size: 22px;
  font-weight: bold;
  color: #ff6600;
}

/* HERO */
.hero {
  text-align: center;
  padding: 40px 20px;
}

.hero img {
  width: 100%;
  max-height: 250px;
  object-fit: cover;
  border-radius: 10px;
}

.hero h1 {
  margin-top: 15px;
  font-size: 28px;
}

.hero p {
  margin-top: 10px;
  color: #ccc;
}

/* BUTTON */
.btn {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 20px;
  background: #ff6600;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}

/* SECTION */
.section {
  padding: 30px 20px;
}

.section h2 {
  margin-bottom: 15px;
  color: #ff6600;
}

/* MENU */
.menu {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.menu div {
  background: #222;
  padding: 10px;
  border-radius: 5px;
}

/* FOOTER */
footer {
  text-align: center;
  padding: 20px;
  font-size: 14px;
  color: #aaa;
}
</style>

</head>

<body>

<header>
🍔 Tasty Bites
</header>

<section class="hero">
<img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092" alt="food">
<h1>Delicious Meals, Delivered Fast</h1>
<p>Best fast food restaurant in town. Fresh, tasty, and affordable.</p>
<a class="btn" href="https://wa.me/2340000000000">Order on WhatsApp</a>
</section>

<section class="section">
<h2>Our Menu</h2>
<div class="menu">
  <div>🍔 Burger - $5</div>
  <div>🍕 Pizza - $8</div>
  <div>🍗 Chicken - $6</div>
  <div>🥤 Drinks - $2</div>
</div>
</section>

<section class="section">
<h2>Contact Us</h2>
<p>📍 Texas, USA</p>
<p>📞 +2340000000000</p>
</section>

<footer>
© 2026 Tasty Bites Restaurant
</footer>

</body>
</html>