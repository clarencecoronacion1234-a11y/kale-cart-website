<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KALE-CART</title>
  <style>
    body { font-family: 'Poppins', sans-serif; background: #A8E6CF; margin: 0; padding: 0; }
    .container { max-width: 900px; margin: auto; padding: 20px; }
    h1 { text-align: center; color: #FFFFFF; }
    .menu { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
    .card { background: #fff; padding: 15px; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); text-align: center; }
    img { width: 100%; height: 150px; object-fit: cover; border-radius: 10px; }
    button { background: #e63946; color: white; border: none; padding: 8px 12px; border-radius: 8px; cursor: pointer; }
    button:hover { background: #b71c1c; }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; background: white; }
    th, td { padding: 10px; border-bottom: 1px solid #ddd; text-align: center; }
    input[type='number'] { width: 60px; text-align: center; padding: 5px; }
    .remove-btn { background: #ff4d4d; border: none; color: white; padding: 5px 8px; border-radius: 6px; cursor: pointer; }
    .remove-btn:hover { background: #c62828; }
    .total { text-align: right; font-weight: bold; margin-top: 10px; }
    .success { display: none; background: #4caf50; color: white; padding: 10px; text-align: center; border-radius: 5px; margin-top: 15px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>🛒 🥬 KALE-CART</h1>

    <div class="menu" id="menu"></div>

    <h2>🛒 Your Cart</h2>
    <table id="cartTable">
      <thead>
        <tr><th>Item</th><th>Qty</th><th>Price</th><th>Remove</th></tr>
      </thead>
      <tbody></tbody>
    </table>
    <div class="total" id="totalDisplay">Total: ₱0</div>

    <h2>📦 Delivery Info</h2>
    <input type="text" id="name" placeholder="Full Name" style="width:100%;margin:5px 0;padding:8px;"><br>
    <input type="text" id="address" placeholder="Address" style="width:100%;margin:5px 0;padding:8px;"><br>
    <input type="text" id="contact" placeholder="Contact Number" style="width:100%;margin:5px 0;padding:8px;"><br>

    <button onclick="placeOrder()">Place Order</button>
    <div class="success" id="successMsg">✅ Your order was placed successfully!</div>
  </div>

  <script>
    // ✅ Google Apps Script Web App URL
    const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwciEc2Z9q07yFpyd2lVbdXFuXWTU5ipA8DGYk_xL4Bc0DwX_GwXnqpUvGPQY0TR-mO/exec";

    // Menu items
    const menu = [
      { id: 1, name: "PH  Meter sensor", price: 1000, img: "https://colourful-magenta-hqftkgphby.edgeone.app/ph.jpg" },
      { id: 2, name: "Water Temperature Sensor", price: 300, img: "https://disciplinary-sapphire-7qjkr4tzdo.edgeone.app/water%20sensor.jpg" },
      { id: 3, name: "Weather Temperature Sensor", price: 500, img: "https://poised-coral-ito4rpd7ji.edgeone.app/weather%20temp.jpg" },
      { id: 4, name: "Water Pump", price: 1200, img: "https://good-aquamarine-tguo2lyswx.edgeone.app/water%20pump%20motor.jpg" },
      { id: 5, name: "Coco Peat", price: 200, img: "https://damp-coffee-cfdtwcqmvj.edgeone.app/cocopeat.jpg" },
      { id: 6, name: "Duracon Pipe", price: 100, img: "https://medical-aquamarine-xsdqcdhasf.edgeone.app/duracon%20pipe.png "},
      { id: 7, name: "Pipe", price: 300, img: "https://following-bronze-s2gma7louy.edgeone.app/pipe.jpg" },
      { id: 8, name: "Elbow Pipe ", price: 50, img: "https://adorable-cyan-lrmbznaoil.edgeone.app/elbow%20pipe.jpg" },
      { id: 9, name: "T-Pipe ", price: 100, img: "https://extraordinary-copper-edptjotjq0.edgeone.app/t.jpg" },
      { id: 10, name: "Arduino", price: 1890, img: "https://variable-lime-h9qfp5kbni.edgeone.app/uno.jpg" },
      { id: 11, name: "Esp32", price: 350, img: "https://mechanical-magenta-k97i1flosv.edgeone.app/esp.jpg" },
      { id: 12, name: "Styro Cup(1 pack) ", price: 30, img: "https://blank-bronze-43x1n6jj9g.edgeone.app/styro.jpg" },
      { id: 13, name: "Sprinkler ", price: 500, img: "https://hilarious-aquamarine-budyr04slp.edgeone.app/sprink.jpg" },
      { id: 14, name: "Copper Valve", price: 238, img: "https://passing-rose-eliuuw0cgx.edgeone.app/copper.jpg" },
      { id: 15, name: "Standard Automatic Float valve ", price: 294, img: "https://national-moccasin-9ajhyx2kxx.edgeone.app/automatic%20valve.jpg" },
      { id: 16, name: "Romaine Seed ", price: 50, img: "https://commercial-indigo-wbn1ojh71f.edgeone.app/romaine.jpg" },
      { id: 17, name: "Green Rapid Seed", price: 50, img: "https://systematic-teal-vsub4llzaz.edgeone.app/green%20raPid.jpg" },
      { id: 18, name: "Iceberg Seed", price: 50, img: "https://productive-scarlet-lz32djkgiq.edgeone.app/iceberg.jpg" },
      { id: 19, name: "Black Rose Seed", price: 50, img: "https://stormy-coral-ombaidzw7e.edgeone.app/black%20rose.jpg" },
      { id: 20, name: "Mia Red Seed", price: 50, img: "https://flat-pink-ot6xq7lpal.edgeone.app/mia%20red.jpg" },
      { id: 21, name: "Kayla Red Seed", price: 50, img: "https://underground-plum-nmaavzgfws.edgeone.app/kayla%20red.jpg" },
      { id: 22, name: "Ava Red Seed", price: 50, img: "https://sunny-azure-y0j4xrjjmw.edgeone.app/ava%20red.jpg" }



    ];

    let cart = [];

    // Display menu
    const menuContainer = document.getElementById('menu');
    menu.forEach(item => {
      const card = document.createElement('div');
      card.className = 'card';
      card.innerHTML = `
        <img src="${item.img}" alt="${item.name}">
        <h3>${item.name}</h3>
        <p>₱${item.price}</p>
        <button onclick="addToCart(${item.id})">Add to Cart</button>
      `;
      menuContainer.appendChild(card);
    });

    // Add to cart
    function addToCart(id) {
      const item = menu.find(p => p.id === id);
      const existing = cart.find(p => p.id === id);
      if (existing) existing.qty++;
      else cart.push({ ...item, qty: 1 });
      updateCart();
    }

    // Update cart display
    function updateCart() {
      const tbody = document.querySelector('#cartTable tbody');
      tbody.innerHTML = '';

      cart.forEach(item => {
        tbody.innerHTML += `
          <tr>
            <td>${item.name}</td>
            <td>
              <input type="number" min="1" value="${item.qty}" onchange="updateQty(${item.id}, this.value)">
            </td>
            <td>₱${item.price * item.qty}</td>
            <td><button class="remove-btn" onclick="removeItem(${item.id})">✖</button></td>
          </tr>
        `;
      });

      const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      document.getElementById('totalDisplay').innerText = `Total: ₱${total}`;
    }

    // Update quantity
    function updateQty(id, qty) {
      const item = cart.find(i => i.id === id);
      if (item) {
        item.qty = parseInt(qty);
        if (item.qty <= 0) removeItem(id);
      }
      updateCart();
    }

    // Remove item
    function removeItem(id) {
      cart = cart.filter(i => i.id !== id);
      updateCart();
    }

    // Place order
    function placeOrder() {
      const name = document.getElementById('name').value.trim();
      const address = document.getElementById('address').value.trim();
      const contact = document.getElementById('contact').value.trim();

      if (!name || !address || !contact || cart.length === 0) {
        alert("Please complete all fields and add items to cart.");
        return;
      }

      const orderData = {
        name,
        address,
        contact,
        items: cart.map(i => `${i.name} x${i.qty}`).join(', '),
        total: cart.reduce((sum, i) => sum + i.price * i.qty, 0)
      };

      fetch(GOOGLE_SCRIPT_URL, {
        method: 'POST',
        mode: 'no-cors',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(orderData)
      })
      .then(() => {
        document.getElementById('successMsg').style.display = 'block';
        cart = [];
        updateCart();
        document.getElementById('name').value = '';
        document.getElementById('address').value = '';
        document.getElementById('contact').value = '';
        setTimeout(() => document.getElementById('successMsg').style.display = 'none', 4000);
      })
      .catch(err => alert('Error placing order: ' + err));
    }
  </script>
</body>
</html>
