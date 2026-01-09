<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Zindagi Foundation</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{margin:0;font-family:Arial;background:#f4f9f8}
header{background:#0a7c6f;color:#fff;padding:20px;text-align:center}
nav a{color:#fff;margin:0 12px;text-decoration:none;font-weight:bold;cursor:pointer}
section{padding:40px 20px;max-width:1100px;margin:auto}
h2{color:#0a7c6f}
.card{background:#fff;padding:20px;border-radius:8px;box-shadow:0 0 10px rgba(0,0,0,.1);margin-top:20px}
input,select,button{width:100%;padding:10px;margin-top:10px}
button{background:#0a7c6f;color:#fff;border:none;border-radius:5px;font-size:16px}
.amounts button{width:auto;margin:5px}
.active{background:#4fd1c5;color:#000}
footer{background:#063f3a;color:#fff;text-align:center;padding:15px}
#adminLogin,#adminPanel,#idCard{display:none}
.error{color:red}
</style>
</head>

<body>

<header>
<h1>Zindagi Foundation</h1>
<p>Giving Life a Better Meaning</p>
<nav>
<a onclick="show('home')">Home</a>
<a onclick="show('donate')">Donate</a>
<a onclick="show('team')">Join Team</a>
<a onclick="show('search')">Search ID</a>
<a onclick="show('adminLogin')">Admin Panel</a>
</nav>
</header>

<!-- HOME -->
<section id="home">
<div class="card">
Zindagi Foundation ek non-profit organization hai jo education, food,
health aur social welfare ke liye kaam karti hai.
</div>
</section>

<!-- DONATE -->
<section id="donate">
<h2>Donate</h2>
<div class="card">

<select id="donationType" onchange="donationMode()">
<option value="one">One-Time Donation</option>
<option value="monthly">Monthly Donation</option>
</select>

<div class="amounts">
<button onclick="setAmount(50,this)">₹50</button>
<button onclick="setAmount(100,this)">₹100</button>
<button onclick="setAmount(500,this)">₹500</button>
</div>

<input type="number" id="amount" placeholder="Enter Amount">
<button onclick="payNow()">Pay via UPI</button>
<p id="payMsg"></p>
</div>
</section>

<!-- TEAM -->
<section id="team">
<h2>Join Our Team Zindagi</h2>
<div class="card">
<input id="name" placeholder="Full Name">
<input id="city" placeholder="City">
<input value="President" disabled>
<button onclick="generateID()">Generate ID Card</button>

<div id="idCard">
<h3>Zindagi Foundation</h3>
<p id="cid"></p>
<p id="cname"></p>
<p>Role: President</p>
<p id="ccity"></p>
</div>
</div>
</section>

<!-- SEARCH -->
<section id="search">
<h2>Search Team Member by ID</h2>
<div class="card">
<input id="searchId" placeholder="Enter ID">
<button onclick="searchID()">Search</button>
<p id="searchResult"></p>
</div>
</section>

<!-- ADMIN LOGIN -->
<section id="adminLogin">
<h2>Admin Login</h2>
<div class="card">
<input id="adminUser" placeholder="Username">
<input id="adminPass" type="password" placeholder="Password">
<button onclick="adminLogin()">Login</button>
<p class="error" id="loginError"></p>
</div>
</section>

<!-- ADMIN PANEL -->
<section id="adminPanel">
<h2>Admin Dashboard</h2>
<div class="card">
<p>Welcome Admin 👑</p>
<button onclick="toggleDonate()">Donate Section ON / OFF</button>
<button onclick="logout()">Logout</button>
</div>
</section>

<footer>
© 2026 Zindagi Foundation
</footer>

<script>
let teamData={};

function show(id){
 document.querySelectorAll("section").forEach(s=>s.style.display="none");
 document.getElementById(id).style.display="block";
}
show("home");

function setAmount(a,btn){
 amount.value=a;
 document.querySelectorAll('.amounts button').forEach(b=>b.classList.remove('active'));
 btn.classList.add('active');
}

function donationMode(){
 if(donationType.value==="monthly"){
   amount.value=50;
   document.querySelectorAll('.amounts button').forEach(b=>b.disabled=true);
 }else{
   amount.value="";
   document.querySelectorAll('.amounts button').forEach(b=>b.disabled=false);
 }
}

function payNow(){
 if(!amount.value){alert("Amount enter kare");return;}
 window.location.href="upi://pay?pa=7796361418@axl&pn=Zindagi Foundation&am="+amount.value;
 payMsg.innerHTML="Payment initiated successfully ✅";
}

function generateID(){
 let id="ZF"+Math.floor(1000+Math.random()*9000);
 teamData[id]={name:name.value,city:city.value};
 idCard.style.display="block";
 cid.innerHTML="ID: "+id;
 cname.innerHTML="Name: "+name.value;
 ccity.innerHTML="City: "+city.value;
}

function searchID(){
 let id=searchId.value;
 searchResult.innerHTML = teamData[id]
 ? "Name: "+teamData[id].name+" | City: "+teamData[id].city
 : "No record found ❌";
}

function adminLogin(){
 if(adminUser.value==="admin123" && adminPass.value==="Zind@gi123"){
   show("adminPanel");
   loginError.innerHTML="";
 }else loginError.innerHTML="Invalid Username or Password ❌";
}

function toggleDonate(){
 donate.style.display = donate.style.display==="none" ? "block" : "none";
}

function logout(){ show("home"); }
</script>

</body>
</html>
