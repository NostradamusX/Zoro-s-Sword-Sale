<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zoro's Sword Sale ⚔️</title>
  <style>
    body {
      background-color: #dffdf0;
      font-family: "Poppins", sans-serif;
      margin: 0;
      padding: 0;
    }

    /* HEADER */
    header {
      background-color: #006b45;
      color: white;
      padding: 15px 10px;
      position: sticky;
      top: 0;
      z-index: 10;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.3);
    }

    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }

    .navbar h1 {
      font-size: 1.6em;
      margin: 0;
    }

    nav {
      display: flex;
      gap: 10px;
    }

    nav a {
      background-color: #004d2b;
      color: white;
      padding: 8px 14px;
      border-radius: 10px;
      text-decoration: none;
      font-weight: bold;
      transition: background 0.3s;
    }

    nav a:hover {
      background-color: #009e60;
    }

    /* PRODUCTS */
    .container {
      padding: 20px;
    }

    .product {
      background-color: #00ffb3;
      padding: 15px;
      border-radius: 16px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
      margin-bottom: 20px;
      text-align: center;
    }

    .product img {
      width: 100%;
      max-width: 350px;
      border-radius: 12px;
    }

    .product h2 {
      margin-top: 10px;
    }

    .price {
      font-weight: bold;
      color: #004d2b;
      margin-bottom: 10px;
    }

    button {
      background-color: #004d2b;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      font-size: 1em;
      transition: background 0.3s;
    }

    button:hover {
      background-color: #008f52;
    }

    /* FLOATING CART BUTTON */
    .cart-btn {
      position: fixed;
      bottom: 25px;
      right: 25px;
      background-color: #006b45;
      color: white;
      border: none;
      border-radius: 50%;
      width: 60px;
      height: 60px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 26px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.4);
      cursor: pointer;
      z-index: 10;
    }

    .cart-counter {
      position: absolute;
      top: -5px;
      right: -5px;
      background-color: red;
      color: white;
      border-radius: 50%;
      width: 20px;
      height: 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 12px;
    }

    /* ABOUT & CONTACT */
    section {
      padding: 30px 20px;
      text-align: center;
    }

    #about {
      background-color: #baffdf;
    }

    #contact {
      background-color: #94ffd9;
    }

    footer {
      background-color: #006b45;
      color: white;
      text-align: center;
      padding: 15px;
      font-size: 0.9em;
    }

    /* BUBBLE ANIMATION */
    .bubble {
      position: fixed;
      bottom: 80px;
      right: 60px;
      background: #00ff88;
      color: #004d2b;
      padding: 8px 12px;
      border-radius: 20px;
      font-weight: bold;
      animation: fly 1s ease-in-out forwards;
      opacity: 0.9;
    }

    @keyframes fly {
      0% {
        transform: translateY(0) scale(1);
        opacity: 1;
      }
      100% {
        transform: translateY(-100px) scale(0.5);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="navbar">
      <h1>Zoro's Sword Sale ⚔️</h1>
      <nav>
        <a href="#products">Products</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <div class="container" id="products">
    <div class="product">
      <img src="images (4).jpeg" alt="Shusui" />
      <h2>Shusui</h2>
      <p>One of the 21 Great Grade swords and a "Black Blade" once wielded by the samurai Ryuma.</p>
      <p class="price">฿30,000</p>
      <button onclick="addToCart()">Add to Cart</button>
    </div>

    <div class="product">
      <img src="images (3).jpeg" alt="Enma" />
      <h2>Enma</h2>
      <p>Forged by Shimotsuki Kozaburo and once wielded by Kozuki Oden.</p>
      <p class="price">฿200,000</p>
      <button onclick="addToCart()">Add to Cart</button>
    </div>

    <div class="product">
      <img src="images (5).jpeg" alt="Sandai Kitetsu" />
      <h2>Sandai Kitetsu</h2>
      <p>The lowest rank among the five grades of Meito (legendary swords).</p>
      <p class="price">฿10,000</p>
      <button onclick="addToCart()">Add to Cart</button>
    </div>
  </div>

  <section id="about">
    <h2>About Us</h2>
    <p>Welcome to Zoro's Sword Sale — a legendary shop offering the finest blades inspired by the world of One Piece.</p>
    <p>Each sword is crafted with care, made for warriors and collectors alike.</p>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>📍 Location: East Blue</p>
    <p>📞 Phone: +63 900 123 4567</p>
    <p>📧 Email: zoroswords@onepiece.com</p>
  </section>

  <footer>
    <p>Made with ⚔️ by Zoro's Sword Sale Crew</p>
  </footer>

  <button class="cart-btn" onclick="openCart()">
    🛒
    <div class="cart-counter" id="cartCount">0</div>
  </button>

  <script>
    let count = 0;

    function addToCart() {
      count++;
      document.getElementById("cartCount").innerText = count;

      // Create bubble animation
      const bubble = document.createElement("div");
      bubble.className = "bubble";
      bubble.innerText = "+1";
      document.body.appendChild(bubble);
      setTimeout(() => bubble.remove(), 1000);
    }


  </script>
</body>
</html>
