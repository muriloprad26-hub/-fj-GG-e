<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Loja Mundo</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #f2f2f2;
}

/* HEADER */
header {
    background: linear-gradient(90deg, #000, #444);
    color: white;
    padding: 20px;
    text-align: center;
}

/* NAV */
nav {
    display: flex;
    justify-content: center;
    background: #111;
}

nav a {
    color: white;
    padding: 15px;
    text-decoration: none;
}

nav a:hover {
    background: #333;
}

/* GRID PRODUTOS */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    padding: 20px;
    gap: 20px;
}

.card {
    background: white;
    border-radius: 10px;
    padding: 15px;
    transition: 0.3s;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.card:hover {
    transform: translateY(-5px);
}

.card h3 {
    margin: 0;
}

.preco {
    color: green;
    font-weight: bold;
}

button {
    width: 100%;
    padding: 10px;
    border: none;
    background: black;
    color: white;
    margin-top: 10px;
    cursor: pointer;
}

button:hover {
    background: #444;
}

/* FORM */
.form-container {
    max-width: 400px;
    margin: 40px auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
}

/* FOOTER */
footer {
    background: #000;
    color: white;
    text-align: center;
    padding: 20px;
}

footer a {
    color: #00ffcc;
}
</style>
</head>

<body>

<header>
<h1>🛍️ Loja Mundo</h1>
<p>Sapatos, Comidas e Cultura</p>
</header>

<nav>
<a href="#produtos">Produtos</a>
<a href="#contato">Contato</a>
</nav>

<!-- PRODUTOS -->
<section id="produtos" class="grid">

<div class="card">
<h3>Tênis Esportivo</h3>
<p>Conforto e estilo</p>
<p class="preco">R$ 199,90</p>
<button onclick="comprar('Tênis')">Comprar</button>
</div>

<div class="card">
<h3>Chinelo</h3>
<p>Leve e prático</p>
<p class="preco">R$ 39,90</p>
<button onclick="comprar('Chinelo')">Comprar</button>
</div>

<div class="card">
<h3>Pizza</h3>
<p>Deliciosa</p>
<p class="preco">R$ 49,90</p>
<button onclick="comprar('Pizza')">Comprar</button>
</div>

<div class="card">
<h3>Viagem Brasil</h3>
<p>Explore o país</p>
<p class="preco">R$ 999,90</p>
<button onclick="comprar('Viagem')">Comprar</button>
</div>

</section>

<!-- CONTATO -->
<section id="contato">
<div class="form-container">
<h2>Contato</h2>

<form onsubmit="enviar(event)">
<input type="text" placeholder="Nome" required>
<input type="email" placeholder="Email" required>
<textarea placeholder="Mensagem"></textarea>
<button type="submit">Enviar</button>
</form>

<p id="msg"></p>
</div>
</section>

<footer>
<p>© 2026 Loja Mundo</p>

<p>
📧 
<a href="mailto:m77007318@gmail.com">
m77007318@gmail.com
</a>
</p>

<p>
<a href="https://mail.google.com/mail/?view=cm&fs=1&to=m77007318@gmail.com" target="_blank">
Abrir Gmail
</a>
</p>

</footer>

<script>

function comprar(produto){
    alert("🛒 Você comprou: " + produto);
}

function enviar(e){
    e.preventDefault();
    document.getElementById("msg").innerHTML = "✅ Enviado!";
}

</script>

</body>
</html>
