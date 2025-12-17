# Chef-rat
<html>
<head>
    <title>Chef Rat</title>
 
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            text-align: center;
            margin: 0;
        }
 
        .menu {
            background-color: #333;
            padding: 15px;
        }
 
        .menu a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-size: 18px;
        }
 
        .menu a:hover {
            color: yellow;
        }
 
        .title {
            margin-top: 30px;
            color: #333;
            animation: move 2s infinite alternate;
        }
 
        @keyframes move {
            from { transform: translateX(0); }
            to { transform: translateX(20px); }
        }
 
        .description {
            font-size: 18px;
            color: #555;
        }
 
        img {
            width: 300px;
            margin: 20px;
        }
 
        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
 
        .back {
            display: inline-block;
            margin-top: 20px;
            text-decoration: none;
            color: blue;
        }
    </style>
        <script>
            function DateTime(){
                today = new Date();
                alert(today);
            }
        function showMessage() {
            alert("Welcome to Chef Rat!");
        }
    </script>
</head>
 
<body>
    <a name="top"></a>
    <nav class="menu">
        <a href="Menu Page.html">Menu</a>
        <a href="Cart Page.html">Cart</a>
        <a href="Checkout Page.html">Checkout</a>
        <a href="Admin.html">Admin</a>
    </nav>
 
    <h1 class="title">Welcome to Chef Rat</h1>
 
    <p class="description">
        This website is created to help people to eat in home.
    </p>
 
    <img src="images/download.jpg" alt="Website Image"><br>
     <button type="button" value="DateTime" onclick="DateTime()">DateTime</button>
     <button onclick="showMessage()">Click Me</button>
 
    <br><br>
    <a href="#top" class="back">Back to Top</a>
 
</body>
</html>
 <html>
<head>
    <title>Menu Page</title>
    <style>
        body {
            font-family: Arial;
            background-color: #5c5fc8;
        }
        h1 {
            text-align: center;
            color: white;
        }
        .menu {
            width: 80%;
            margin: auto;
        }
        .item {
            background-color: rgb(241, 243, 248);
            padding: 10px;
            margin: 10px 0;
            border: 1px solid #1f4970;
        }
        .item img {
            width: 150px;
            height: 100px;
            display: block;
            margin-bottom: 5px;
        }
        button {
            padding: 5px 10px;
            cursor: pointer;
        }
        select {
            margin: 15px;
            padding: 5px;
        }
    </style>
    <script>
function filterMenu(type) {
    var items = document.getElementsByClassName("item");

    for (var i = 0; i < items.length; i++) {
        if (type === "all" || items[i].classList.contains(type)) {
            items[i].style.display = "block";
        } else {
            items[i].style.display = "none";
        }
    }
}
function addToCart() {
    alert("Item added to cart");
}
</script>
</head>
<body>
<h1>Menu</h1>
<select onchange="filterMenu(this.value)">
    <option value="all">All</option>
    <option value="pizza">Pizza</option>
    <option value="pasta">Pasta</option>
    <option value="drink">Drinks</option>
    <option value="chicken">Chicken</option>
    <option value="fish">Fish</option>
</select>
<div class="menu">
    <div class="item pizza">
        <h3>Cheese Pizza</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>

    <div class="item pizza">
        <h3>Pepperoni Pizza</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
    <div class="item pasta">
        <h3>Pasta Alfredo</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
    <div class="item drink">
        <h3>Cola</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
    <div class="item chicken">
        <h3>Chicken Shawarma</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
    <div class="item chicken">
        <h3>Beef Shawarma</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
    <div class="item fish">
        <h3>Shrimp</h3>
        <img src="images/download.jpg">
        <p>Price: 100$</p>
        <a href="Cart Page.html"><button onclick="addToCart()">Add to cart</button></a>
    </div>
<a href="Home Page.html">
    <button style="margin-bottom:20px;">Back</button>
</a>
    <br>
</div>
</body>
</html>
<html>
<head>
    <title>Cart Page</title>
    <style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}
body {
    background: silver;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
.cart-container {
    background: #5c5fc8;
    width: 50%;
    padding: 3%;
    border-radius: 16px;
    color: #ffffff;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.cart-container h2 {
    text-align: center;
    margin-bottom: 20px;
}
.cart-item {
    background: rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
}
.quantity {
    display: flex;
    align-items: center;
    gap: 8px;
}
.quantity button {
    width: 28px;
    height: 28px;
    border: none;
    border-radius: 50%;
    background: #ffffff;
    color: #5c5fc8;
    font-weight: bold;
    cursor: pointer;
}
.delete {
    background: transparent;
    border: none;
    color: #ffdddd;
    font-size: 18px;
    cursor: pointer;
}
.summary {
    margin-top: 20px;
    background: rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 12px;
}
.summary .row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 8px;
}
.summary .total {
    font-weight: bold;
    border-top: 1px solid rgba(255, 255, 255, 0.3);
    padding-top: 8px;
}
.checkout {
    width: 100%;
    margin-top: 15px;
    padding: 12px;
    border: none;
    border-radius: 12px;
    background: #ffffff;
    color: #5c5fc8;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}
    </style>
<script>
const pricePerItem = 100;
const shipping = 15;
function updateTotal() {
    let qty = parseInt(document.getElementById("g").value);
    let total = qty === 0 ? 0 : qty * 100 + 15;
    document.getElementById("a").value = total;
    localStorage.setItem("cartQty", qty);
    localStorage.setItem("cartTotal", total);
}
function updateTotal() {
    let qty = parseInt(document.getElementById("g").value);
    let total = document.getElementById("a");
    if (qty === 0) {
        total.value = 0;
    } else {
        total.value = qty * pricePerItem + shipping;
    }
}
function increment() {
    let input = document.getElementById("g");
    input.value = parseInt(input.value) + 1;
    updateTotal();
}
function decrement() {
    let input = document.getElementById("g");
    let value = parseInt(input.value);
    if (value > 0) {
        input.value = value - 1;
    }
    updateTotal();
}
function resetCart() {
    document.getElementById("g").value = 0;
    document.getElementById("a").value = 0;
}
</script>
</head>
<body>
<div class="cart-container">
    <h2>Cart Page</h2>
    <div class="cart-item">
        <h4>Number of items</h4>
        <div class="quantity">
            <button onclick="decrement()">-</button>
            <input type="text" id="g" value="0" readonly>
            <button onclick="increment()">+</button>
        </div>
        <button class="delete" onclick="resetCart()">✖</button>
    </div>
    <div class="cart-item">
        <h4>Price one item</h4>
        <span>100 $</span>
    </div>
    <div class="summary">
        <div class="row">
            <span>Transport</span>
            <span>$15</span>
        </div>
        <div class="row total">
            <span>Total</span>
            <input type="text" id="a" value="0" readonly>
        </div>
    </div>
    <a href="Checkout Page.html"><button class="checkout">Checkout</button></a>
    <a href="Menu Page.html"><button class="checkout">Back</button></a>
</div>
</body>
</html>
<html>
<head>
<title>Checkout Page</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}
body {
    background: silver;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
.checkout {
    background: #5c5fc8;
    width: 400px;
    padding: 20px;
    border-radius: 16px;
    color: #ffffff;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.checkout h2 {
    text-align: center;
    margin-bottom: 20px;
}
.checkout h3 {
    margin-top: 15px;
    margin-bottom: 10px;
    font-size: 18px;
}
.checkout input[type="text"],
.checkout input[type="tel"],
.checkout input[type="email"] {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
    border-radius: 8px;
    border: none;
    outline: none;
    font-size: 14px;
}
.checkout label {
    display: block;
    margin-bottom: 8px;
    font-size: 14px;
}
.checkout input[type="radio"] {
    margin-right: 8px;
}
.checkout button {
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 12px;
    background: #ffffff;
    color: #5c5fc8;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 15px;
}
.checkout button:hover {
    background: #e0e0e0;
}
.back-btn {
    background: transparent;
    border: 2px solid #ffffff;
    color: #ffffff;
}
</style>
<script>
    function updateTotal() {
    let qty = parseInt(document.getElementById("g").value);
    let total = qty === 0 ? 0 : qty * 100 + 15;
    document.getElementById("a").value = total;
    localStorage.setItem("cartQty", qty);
    localStorage.setItem("cartTotal", total);
}
function confirmOrder() {
    alert("Your request has been successfully submitted");
    window.location.href = "Admin.html";
}
function goBack() {
    window.location.href = "Cart Page.html";
}
</script>
</head>
<body>
<section class="checkout">
    <h2>Checkout Page</h2>
    <form id="checkoutForm">
        <h3>Customer Data</h3>
        <input type="text" placeholder="Full Name" required>
        <input type="tel" placeholder="Phone Number" required>
        <input type="email" placeholder="E-mail" required>
        <h3>Address</h3>
        <input type="text" placeholder="City" required>
        <input type="text" placeholder="Street Name" required>
        <input type="text" placeholder="Building Number / Street" required>
        <h3>Payment Method</h3>
        <label><input type="radio" name="pay" checked> Cash on Delivery</label>
        <label><input type="radio" name="pay"> Bank Card</label>
        <button type="button" onclick="confirmOrder()">Confirmed</button>
        <button type="button" class="back-btn" onclick="goBack()">Back</button>
    </form>
</section>
</body>
</html>
<html>
<head>
<title>Admin Dashboard</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}
body {
    background: silver;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    min-height: 100vh;
    padding-top: 30px;
}
.dashboard-container {
    background: #5c5fc8;
    width: 900px;
    padding: 25px;
    border-radius: 16px;
    color: #ffffff;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.dashboard-container h1 {
    text-align: center;
    margin-bottom: 25px;
}
.stats {
    display: flex;
    justify-content: space-between;
    margin-bottom: 25px;
}
.stat-box {
    background: rgba(255,255,255,0.15);
    padding: 20px;
    border-radius: 12px;
    width: 30%;
    text-align: center;
}
.stat-box p {
    font-size: 20px;
    font-weight: bold;
}
.actions {
    display: flex;
    justify-content: space-between;
    margin-bottom: 20px;
}
.actions button,
.footer-buttons button {
    padding: 12px 20px;
    border: none;
    border-radius: 12px;
    background: #ffffff;
    color: #5c5fc8;
    font-weight: bold;
    cursor: pointer;
}
.actions button:hover,
.footer-buttons button:hover {
    background: #e0e0e0;
}
.data-table {
    background: rgba(255,255,255,0.15);
    border-radius: 12px;
    padding: 15px;
    min-height: 150px;
}
.data-table table {
    width: 100%;
    border-collapse: collapse;
    color: #ffffff;
}
.data-table th,
.data-table td {
    padding: 10px;
    border-bottom: 1px solid rgba(255,255,255,0.3);
}
.footer-buttons {
    display: flex;
    justify-content: space-between;
    margin-top: 20px;
}
</style>
<script>
const orders = [
    {id: 1, customer: "Abdulrahman", item: "Cheese Pizza", total: 115},
    {id: 2, customer: "Sara", item: "Cola", total: 15}
];
const users = [
    {id: 1, name: "Abdulrahman", email: "abdul@example.com"},
    {id: 2, name: "Sara", email: "sara@example.com"}
];
window.onload = function () {
    let orders = JSON.parse(localStorage.getItem("orders")) || [];
    let users = JSON.parse(localStorage.getItem("users")) || [];

    document.getElementById("totalOrders").innerText = orders.length;
    document.getElementById("totalUsers").innerText = users.length;

    let revenue = orders.reduce((sum, o) => sum + Number(o.total), 0);
    document.getElementById("totalRevenue").innerText = "$" + revenue;
};
function viewOrders() {
    let orders = JSON.parse(localStorage.getItem("orders")) || [];
    if (orders.length === 0) {
        document.getElementById("dataTable").innerHTML = "<p>No orders yet</p>";
        return;
    }
    let html = `<table>
        <tr>
            <th>ID</th>
            <th>Customer</th>
            <th>Quantity</th>
            <th>Total</th>
        </tr>`;
    orders.forEach(o => {
        html += `<tr>
            <td>${o.id}</td>
            <td>${o.customer}</td>
            <td>${o.quantity}</td>
            <td>$${o.total}</td>
        </tr>`;
    });
    html += `</table>`;
    document.getElementById("dataTable").innerHTML = html;
}
function viewUsers() {
    let users = JSON.parse(localStorage.getItem("users")) || [];

    if (users.length === 0) {
        document.getElementById("dataTable").innerHTML = "<p>No users found</p>";
        return;
    }
    let html = `<table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
        </tr>`;
    users.forEach(u => {
        html += `<tr>
            <td>${u.id}</td>
            <td>${u.name}</td>
            <td>${u.email}</td>
        </tr>`;
    });
    html += `</table>`;
    document.getElementById("dataTable").innerHTML = html;
}
function manageMenu() {
    document.getElementById("dataTable").innerHTML =
        "<p>Menu management section coming soon...</p>";
}
function submitAdmin() {
    alert("Admin action submitted successfully");
}
</script>
</head>
<body>
<div class="dashboard-container">
    <h1>Admin Dashboard</h1>
    <div class="stats">
        <div class="stat-box">
            <h3>Total Orders</h3>
            <p id="totalOrders">0</p>
        </div>
        <div class="stat-box">
            <h3>Total Revenue</h3>
            <p id="totalRevenue">$0</p>
        </div>
        <div class="stat-box">
            <h3>Total Users</h3>
            <p id="totalUsers">0</p>
        </div>
    </div>
    <div class="actions">
        <button onclick="viewOrders()">View Orders</button>
        <button onclick="manageMenu()">Manage Menu</button>
        <button onclick="viewUsers()">View Users</button>
    </div>
    <div class="data-table" id="dataTable">
        <p>Select an action to view data</p>
    </div>
    <div class="footer-buttons">
        <a href="Checkout Page.html"><button>Back</button></a>
        <button onclick="submitAdmin()">Submit</button>
    </div>
</div>
</body>
</html>
