<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NM Consultancy</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}

body{
background:#f5f7fb;
color:#333;
line-height:1.6;
}

/* HEADER */
header{
background:linear-gradient(135deg,#1e3a8a,#4f46e5);
color:#fff;
text-align:center;
padding:100px 20px;
}

header h1{
font-size:48px;
letter-spacing:1px;
}

header p{
margin-top:10px;
font-size:18px;
}

/* SECTION */
section{
padding:70px 20px;
max-width:1100px;
margin:auto;
}

h2{
text-align:center;
margin-bottom:30px;
color:#1e3a8a;
font-size:32px;
}

/* CARD */
.card{
background:#fff;
padding:30px;
border-radius:15px;
box-shadow:0 8px 25px rgba(0,0,0,0.08);
margin-bottom:25px;
}

/* LIST */
ul{padding-left:20px}
li{margin-bottom:8px}

/* IMAGE */
.img{
width:100%;
max-width:350px;
display:block;
margin:15px auto;
border-radius:12px;
}

/* HIGHLIGHT */
.highlight{color:#1e3a8a;font-weight:600}

/* FOUNDER */
.founder{
color:#ff6b00;
font-weight:700;
font-size:20px;
}

/* FORM */
input{
width:100%;
padding:12px;
margin:10px 0;
border-radius:8px;
border:1px solid #ccc;
}

button{
padding:12px;
background:#1e3a8a;
color:#fff;
border:none;
border-radius:8px;
cursor:pointer;
}

/* FOOTER */
footer{
background:#1e3a8a;
color:#fff;
text-align:center;
padding:25px;
}

/* WHATSAPP */
.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:#fff;
padding:14px 18px;
border-radius:50px;
text-decoration:none;
}

</style>
</head>

<body>

<!-- HEADER -->
<header>
<h1>NM CONSULTANCY</h1>
<p><b>Nikhil Mishra</b> | Founder & Director</p>
<p>Talent + Marketing = Success</p>
</header>

<!-- ABOUT -->
<section>
<h2>About Us</h2>
<div class="card">

<p>
We are a <span class="highlight">dynamic and growth-focused agency</span> specializing in 
<b>placement (recruitment)</b> and <b>marketing solutions</b>.
</p>

<p>
Our goal is to help businesses find the right talent and grow their brand effectively in today’s competitive market.
</p>

<p>
Founded by <b class="founder">Nikhil Mishra</b>, NM Consultancy works closely with startups, SMEs, and growing companies to deliver reliable and result-driven solutions.
</p>

<img src="https://images.unsplash.com/photo-1521737604893-d14cc237f11d" class="img">

</div>
</section>

<!-- SERVICES -->
<section>
<h2>Our Services</h2>

<div class="card">
<h3>Placement Agency</h3>
<ul>
<li>Hiring for companies</li>
<li>Resume screening & interviews</li>
<li>Skilled, semi-skilled & unskilled workforce</li>
<li>Fresher & experienced hiring</li>
<li>Labour supply</li>
</ul>
</div>

<div class="card">
<h3>Marketing Agency</h3>
<ul>
<li>Local business promotion</li>
<li>SEO & Digital Marketing</li>
<li>Social Media Marketing</li>
<li>Branding (shops, gyms, hotels)</li>
<li>Lead Generation</li>
</ul>

<img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f" class="img">
</div>

<div class="card">
<h3>Travel Services</h3>
<ul>
<li>Taxi & Auto Arrangement</li>
<li>Pickup & Drop</li>
<li>Employee Transport</li>
<li>Airport / Railway Pickup</li>
</ul>
</div>

</section>

<!-- CLIENTS -->
<section>
<h2>Target Clients</h2>
<div class="card">
<ul>
<li>Startups</li>
<li>SMEs</li>
<li>Contractors</li>
<li>Factories & Offices</li>
<li>Shops, Hotels & Restaurants</li>
</ul>
</div>
</section>

<!-- WHY US -->
<section>
<h2>Why Choose Us</h2>
<div class="card">
<ul>
<li>Fast & reliable hiring</li>
<li>Cost-effective services</li>
<li>Personalized approach</li>
<li>Strong candidate database</li>
<li>Result-driven marketing</li>
</ul>
</div>
</section>

<!-- PROCESS -->
<section>
<h2>Our Process</h2>
<div class="card">
<p><b>Step 1:</b> Requirement Understanding</p>
<p><b>Step 2:</b> Strategy Planning</p>
<p><b>Step 3:</b> Execution</p>
<p><b>Step 4:</b> Results & Support</p>
</div>
</section>

<!-- PRICING -->
<section>
<h2>Pricing</h2>
<div class="card">
<p><b>Placement:</b> 8%–15% CTC or 1 Month Salary</p>
<p><b>Marketing:</b> Monthly / Project Based</p>
<p><b>Travel:</b> Per Trip / Rental</p>
</div>
</section>

<!-- CONTACT -->
<section>
<h2>Contact Us</h2>
<div class="card">

<form onsubmit="sendToWhatsApp(event)">
<input type="text" id="name" placeholder="Your Name" required>
<input type="tel" id="phone" placeholder="Your Phone Number" required>
<button type="submit">Submit</button>
</form>

<br>

<p class="founder">Nikhil Mishra</p>
<p>Founder & Director</p>

<p>📞 9131900848</p>
<p>📧 nm.consultancy.waidhan@gmail.com</p>

<p>📸 Instagram: 
<a href="https://instagram.com/nm_consultancy_waidhan" target="_blank">
nm_consultancy_waidhan
</a>
</p>

</div>
</section>

<!-- FOOTER -->
<footer>
<p>© 2026 NM Consultancy</p>
</footer>

<!-- WHATSAPP FLOAT -->
<a class="whatsapp" href="https://wa.me/919131900848">💬</a>

<script>
function sendToWhatsApp(e){
e.preventDefault();
let name=document.getElementById('name').value;
let phone=document.getElementById('phone').value;

let msg=`Hello NM Consultancy,%0AName: ${name}%0APhone: ${phone}`;
window.open(`https://wa.me/919131900848?text=${msg}`,'_blank');
}
</script>

</body>
</html>
