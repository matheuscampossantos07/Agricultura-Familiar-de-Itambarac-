# Agricultura-Familiar-de-Itambarac-<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portal da Agricultura Familiar - Itambaracá</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:#f5f5f5;
}

header img{
    width:100%;
    display:block;
}

.container{
    max-width:1200px;
    margin:auto;
    padding:20px;
}

.card{
    background:white;
    border-radius:10px;
    padding:20px;
    margin-bottom:20px;
    box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

button{
    background:#1b5e20;
    color:white;
    border:none;
    padding:10px 20px;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#2e7d32;
}

footer{
    background:#1b5e20;
    color:white;
    text-align:center;
    padding:15px;
}
</style>
</head>
<body>

<header>
    <!-- Banner enviado -->
    <img src="banner.png" alt="Portal da Agricultura Familiar">
</header>

<div class="container">

    <div class="card">
        <h2>Bem-vindo ao Portal</h2>
        <p>
            Valorizando quem planta, colhe e alimenta nossa cidade.
        </p>
    </div>

    <div class="card">
        <h2>Produtores Cadastrados</h2>
        <p id="totalProdutores">0 produtores</p>
        <button onclick="carregarDados()">
            Carregar Informações
        </button>
    </div>

    <div class="card">
        <h2>Produtos da Semana</h2>
        <ul id="listaProdutos"></ul>
    </div>

</div>

<footer>
    Portal da Agricultura Familiar - Itambaracá/PR
</footer>

<script src="script.js"></script>

</body>
</html>
