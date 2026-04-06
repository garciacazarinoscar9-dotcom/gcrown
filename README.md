<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GCROWN Oficial</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600;800&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: black;
    color: white;
}

/* INTRO */
#intro {
    position: fixed;
    width: 100%;
    height: 100%;
    background: black;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    z-index:9999;
    animation:fadeOut 2.5s forwards 3s;
}

#intro img {width:130px;}
#intro h1 {color:gold;}

/* MENU */
.menu {
    position: fixed;
    top: 0;
    left: -100%;
    width: 70%;
    height: 100%;
    background: #111;
    padding: 30px;
    transition: 0.3s;
    z-index: 999;
}

.menu a {
    display:block;
    margin:20px 0;
    color:white;
    text-decoration:none;
    font-size:18px;
}

/* HEADER */
header {
    display:flex;
    justify-content:space-between;
    padding:15px;
}

.menu-btn {
    font-size:25px;
    cursor:pointer;
}

/* HERO */
.hero {
    height:40vh;
    background: url('banner.jpg') center/cover;
    display:flex;
    align-items:flex-end;
    padding:20px;
}

/* SECCIONES */
.section {
    opacity:0;
    transform:translateY(40px);
    transition:1s;
}

.section.visible {
    opacity:1;
    transform:translateY(0);
}

/* GRID */
.grid {
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:15px;
    padding:15px;
}

@media(min-width:768px){
.grid{grid-template-columns:repeat(4,1fr);}
}

.producto {
    background:#111;
    border-radius:15px;
    padding:10px;
    cursor:pointer;
}

.producto img {
    width:100%;
    border-radius:10px;
}

.precio {color:gold;}

/* MODAL */
#modal {
    display:none;
    position:fixed;
    width:100%;
    height:100%;
    background:black;
    justify-content:center;
    align-items:center;
}

.modal-content {
    background:#111;
    padding:20px;
    border-radius:15px;
    width:90%;
}

/* BOTONES */
button {
    width:100%;
    margin-top:10px;
    padding:12px;
    border:none;
    border-radius:10px;
}

.btn-whatsapp {background:#25D366;}

/* CARRITO */
#carrito {
    position:fixed;
    bottom:80px;
    right:15px;
    background:gold;
    padding:10px;
    border-radius:50px;
}

/* WHATS */
.whatsapp {
    position:fixed;
    bottom:15px;
    right:15px;
    background:#25D366;
    width:55px;
    height:55px;
    border-radius:50%;
    display:flex;
    justify-content:center;
    align-items:center;
}

/* FOOTER */
.footer {
    text-align:center;
    padding:40px;
}

/* ANIMACION */
@keyframes fadeOut {
    to {opacity:0; visibility:hidden;}
}
</style>
</head>

<body>

<!-- INTRO -->
<div id="intro">
<img src="logo.jpg">
<h1>GCROWN</h1>
</div>

<!-- MENU -->
<div class="menu" id="menu">
<a href="#productos" onclick="toggleMenu()">Productos</a>
<a href="#carrito" onclick="toggleMenu()">Carrito</a>
<a href="#contacto" onclick="toggleMenu()">Contacto</a>
</div>

<header class="section">
<div class="menu-btn" onclick="toggleMenu()">☰</div>
<img src="logo.jpg" width="40">
</header>

<div class="hero section">
<h1>GCROWN STREETWEAR</h1>
</div>

<div class="section" id="productos">
<h2 style="text-align:center;color:gold;">PRÓXIMAMENTE EN VENTAS</h2>

<div class="grid">

<div class="producto" onclick="abrir('gorra1.jpg','Barbas Hats x Alemán 5G',900)">
<img src="gorra1.jpg">
<p>Barbas Hats</p>
<p class="precio">$900 MXN</p>
</div>

<div class="producto" onclick="abrir('gorra4.jpg','Dandy Hats x Fuerza Regida G5',1100)">
<img src="gorra4.jpg">
<p>Dandy Hats</p>
<p class="precio">$1100 MXN</p>
</div>

</div>
</div>

<!-- MODAL -->
<div id="modal" onclick="cerrar()">
<div class="modal-content" onclick="event.stopPropagation()">
<img id="img">
<h3 id="nombre"></h3>
<p id="precio"></p>
<button class="btn-whatsapp" onclick="comprar()">Comprar</button>
</div>
</div>

<div id="carrito">🛒 $<span id="total">0</span></div>

<!-- WHATS -->
<a class="whatsapp" href="https://wa.me/5212942258932">💬</a>

<!-- FOOTER -->
<div class="footer section" id="contacto">
<h2>GCROWN</h2>
<p>📞 294 225 8932</p>
<a href="https://www.instagram.com/gcrown_affaire?igsh=MXRrempsZnZjbXhwcQ%3D%3D&utm_source=qr">
Instagram
</a>
</div>

<script>
let total=0,producto="",precio=0;

function abrir(img,nombre,prec){
modal.style.display="flex";
imgEl.src=img;
nombreEl.innerText=nombre;
precioEl.innerText="$"+prec+" MXN";
producto=nombre;
precio=prec;
}

function cerrar(){modal.style.display="none";}

function comprar(){
window.open("https://wa.me/5212942258932?text=Quiero comprar: "+producto);
}

/* MENU FUNCION */
function toggleMenu(){
let menu=document.getElementById("menu");
menu.style.left=(menu.style.left==="0px")?"-100%":"0";
}

/* SCROLL ANIMACION */
const sections=document.querySelectorAll('.section');

function mostrar(){
sections.forEach(sec=>{
let top=sec.getBoundingClientRect().top;
if(top<window.innerHeight-100){
sec.classList.add('visible');
}
});
}

window.addEventListener('scroll',mostrar);
window.addEventListener('load',mostrar);
</script>

</body>
</html>
