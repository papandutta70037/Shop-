<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BoiGyaniPrinters | A1 Printing And Binding</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root{
--primary:#1e3a8a;
--accent:#2563eb;
--light:#f8fafc;
--dark:#0f172a;
--success:#16a34a;
}
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}
body{background:var(--light);color:var(--dark);}
header{
background:white;
padding:15px;
text-align:center;
box-shadow:0 2px 10px rgba(0,0,0,0.05);
position:sticky;
top:0;
z-index:1000;
}
header h1{color:var(--primary);font-size:22px;}
header p{font-size:14px;color:gray;}
.container{padding:15px;max-width:1200px;margin:auto;}
.filters{
display:flex;
gap:10px;
overflow:auto;
margin-bottom:15px;
}
.filters button{
padding:8px 14px;
border:none;
background:white;
border-radius:20px;
cursor:pointer;
font-size:12px;
box-shadow:0 2px 5px rgba(0,0,0,0.1);
}
.filters button.active{background:var(--accent);color:white;}
.grid{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(160px,1fr));
gap:15px;
}
.card{
background:white;
border-radius:10px;
padding:10px;
box-shadow:0 5px 15px rgba(0,0,0,0.05);
display:flex;
flex-direction:column;
transition:.3s;
}
.card:hover{transform:translateY(-3px);}
.card img{
width:100%;
height:160px;
object-fit:cover;
border-radius:8px;
}
.card h3{font-size:14px;margin:8px 0 4px;}
.card p{font-size:13px;color:gray;}
.price{font-weight:600;margin:5px 0;}
.card button{
background:var(--accent);
color:white;
border:none;
padding:8px;
border-radius:6px;
cursor:pointer;
font-size:13px;
}
.cart-btn{
position:fixed;
bottom:20px;
right:20px;
background:var(--accent);
color:white;
border-radius:50%;
width:55px;
height:55px;
display:flex;
align-items:center;
justify-content:center;
font-size:20px;
cursor:pointer;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
}
.cart-count{
position:absolute;
top:-5px;
right:-5px;
background:red;
color:white;
font-size:12px;
border-radius:50%;
padding:3px 7px;
}
.cart-modal{
position:fixed;
top:0;
right:-100%;
width:100%;
max-width:400px;
height:100%;
background:white;
box-shadow:-5px 0 20px rgba(0,0,0,0.2);
padding:15px;
transition:.3s;
overflow:auto;
z-index:2000;
}
.cart-modal.active{right:0;}
.cart-item{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:10px;
}
.qty-controls button{
padding:2px 6px;
margin:0 3px;
}
.total{
font-weight:700;
margin-top:10px;
}
.checkout-btn{
background:var(--success);
color:white;
border:none;
padding:10px;
width:100%;
margin-top:10px;
border-radius:6px;
cursor:pointer;
}
form{
margin-top:15px;
display:none;
}
form input,form textarea{
width:100%;
padding:8px;
margin-bottom:10px;
border:1px solid #ddd;
border-radius:5px;
}
.whatsapp{
position:fixed;
bottom:20px;
left:20px;
background:#25D366;
color:white;
padding:12px 15px;
border-radius:30px;
text-decoration:none;
font-size:14px;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
}
.confirmation{
display:none;
padding:15px;
background:#dcfce7;
margin-top:10px;
border-radius:6px;
font-size:14px;
}
</style>
</head>
<body>

<header>
<h1>BoiGyaniPrinters</h1>
<p>A1 Printing And Binding | Kolkata, Airport</p>
<p>📞 7980063518</p>
</header>

<div class="container">

<div class="filters">
<button class="active" onclick="filterProducts('all')">All</button>
<button onclick="filterProducts('Dimai')">Dimai</button>
<button onclick="filterProducts('A4')">A4</button>
<button onclick="filterProducts('Crown')">Crown</button>
<button onclick="filterProducts('Magazine')">Magazine</button>
<button onclick="filterProducts('Newspaper')">Newspaper</button>
</div>

<div class="grid" id="productGrid"></div>

</div>

<div class="cart-btn" onclick="toggleCart()">
🛒
<span class="cart-count" id="cartCount">0</span>
</div>

<div class="cart-modal" id="cartModal">
<h2>Your Cart</h2>
<div id="cartItems"></div>
<div class="total" id="cartTotal"></div>
<button class="checkout-btn" onclick="showCheckout()">Place Order</button>

<form id="orderForm" action="https://formspree.io/f/YOUR_FORMSPREE_ID" method="POST">
<input type="text" name="customer_name" placeholder="Your Name" required>
<input type="tel" name="phone" placeholder="Phone Number" required>
<textarea name="address" placeholder="Delivery Address" required></textarea>
<textarea name="instructions" placeholder="Special Instructions (optional)"></textarea>
<input type="hidden" name="order_summary" id="orderSummary">
<button class="checkout-btn" type="submit">Submit Order</button>
</form>

<div class="confirmation" id="confirmation">
Order placed! BoiGyaniPrinters will contact you on WhatsApp to confirm.
<br><br>
<a href="https://wa.me/917980063518" target="_blank">Chat on WhatsApp</a>
</div>
</div>

<a href="https://wa.me/917980063518" class="whatsapp" target="_blank">Chat on WhatsApp</a>

<script>
const products = [
{id:1,name:"Kuyasha (Adult Story Book)",price:899,category:"Dimai",img:"https://i.ibb.co/My4sGMcc/kuyasha.jpg"},
{id:2,name:"Padma (Adult Story Book)",price:899,category:"Dimai",img:"https://i.ibb.co/rKj6xYCp/padma.jpg"},
{id:3,name:"Dimai Premium Notebook",price:250,category:"Dimai",img:"https://i.ibb.co/1.jpg"},
{id:4,name:"A4 Spiral Book",price:199,category:"A4",img:"https://i.ibb.co/2.jpg"},
{id:5,name:"A4 Hard Binding",price:349,category:"A4",img:"https://i.ibb.co/3.jpg"},
{id:6,name:"Crown Story Book",price:499,category:"Crown",img:"https://i.ibb.co/4.jpg"},
{id:7,name:"Crown Premium Print",price:699,category:"Crown",img:"https://i.ibb.co/5.jpg"},
{id:8,name:"Magazine Printing",price:999,category:"Magazine",img:"https://i.ibb.co/6.jpg"},
{id:9,name:"Newspaper Print Bundle",price:1500,category:"Newspaper",img:"https://i.ibb.co/7.jpg"},
{id:10,name:"Custom Magazine Design",price:1200,category:"Magazine",img:"https://i.ibb.co/8.jpg"},
];

let cart = JSON.parse(localStorage.getItem("cart")) || [];

function renderProducts(list){
const grid=document.getElementById("productGrid");
grid.innerHTML="";
list.forEach(p=>{
grid.innerHTML+=`
<div class="card">
<img src="${p.img}" loading="lazy" alt="${p.name}">
<h3>${p.name}</h3>
<p>Category: ${p.category}</p>
<div class="price">₹${p.price}</div>
<button onclick="addToCart(${p.id})">Add to Cart</button>
</div>`;
});
}

function filterProducts(cat){
document.querySelectorAll(".filters button").forEach(b=>b.classList.remove("active"));
event.target.classList.add("active");
if(cat==="all"){renderProducts(products);}
else{renderProducts(products.filter(p=>p.category===cat));}
}

function addToCart(id){
const item=cart.find(p=>p.id===id);
if(item){item.qty++;}
else{
const product=products.find(p=>p.id===id);
cart.push({...product,qty:1});
}
saveCart();
}

function saveCart(){
localStorage.setItem("cart",JSON.stringify(cart));
updateCart();
}

function updateCart(){
document.getElementById("cartCount").innerText=cart.reduce((a,b)=>a+b.qty,0);
const itemsDiv=document.getElementById("cartItems");
itemsDiv.innerHTML="";
let total=0;
cart.forEach(p=>{
total+=p.price*p.qty;
itemsDiv.innerHTML+=`
<div class="cart-item">
<div>
<strong>${p.name}</strong><br>
₹${p.price} x ${p.qty}
</div>
<div class="qty-controls">
<button onclick="changeQty(${p.id},-1)">-</button>
<button onclick="changeQty(${p.id},1)">+</button>
<button onclick="removeItem(${p.id})">🗑</button>
</div>
</div>`;
});
document.getElementById("cartTotal").innerText="Total: ₹"+total;
document.getElementById("orderSummary").value=generateSummary();
}

function changeQty(id,val){
const item=cart.find(p=>p.id===id);
if(!item)return;
item.qty+=val;
if(item.qty<=0)cart=cart.filter(p=>p.id!==id);
saveCart();
}

function removeItem(id){
cart=cart.filter(p=>p.id!==id);
saveCart();
}

function toggleCart(){
document.getElementById("cartModal").classList.toggle("active");
}

function showCheckout(){
document.getElementById("orderForm").style.display="block";
}

function generateSummary(){
let summary="Order Summary:\n";
let total=0;
cart.forEach(p=>{
summary+=`${p.name} - Qty:${p.qty} - ₹${p.price*p.qty}\n`;
total+=p.price*p.qty;
});
summary+="Total: ₹"+total;
return summary;
}

document.getElementById("orderForm").addEventListener("submit",function(){
localStorage.removeItem("cart");
cart=[];
updateCart();
document.getElementById("confirmation").style.display="block";
});

renderProducts(products);
updateCart();
</script>

</body>
</html>

