index.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Viagens - Landing Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navegação -->
    <nav>
        <h2 class="logo">TripMe</h2>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#minhaviagem">Minha Viagem</a></li>
            <li><a href="#nosencontre">Nos Encontre</a></li>
            <li><a href="#conselhos">Conselhos</a></li>
        </ul>
    </nav>

    <!-- Banner -->
    <main id="home">
        <section class="banner">
            <h1>Descubra novos destinos e viva o mundo!</h1>
        </section>
    </main>

    <!-- Seção Minha Viagem -->
    <section id="minhaviagem" class="secao">
        <h2>Minha Viagem</h2>
        <p>Planeje a viagem dos seus sonhos com as melhores dicas, rotas e experiências inesquecíveis ao redor do mundo.</p>
    </section>

    <!-- Seção Nos Encontre -->
    <section id="nosencontre" class="secao">
        <h2>Nos Encontre</h2>
        <p>Estamos presentes em várias cidades! Visite nosso escritório ou fale conosco pelas redes sociais.</p>
    </section>

    <!-- Seção Conselhos -->
    <section id="conselhos" class="secao">
        <h2>Conselhos</h2>
        <p>Saiba como viajar com segurança, economia e aproveitar cada segundo da sua aventura.</p>
    </section>

    <!-- Rodapé -->
    <footer>
        <p>© 2025 TripMe. Todos os direitos reservados.</p>
        <a href="#home" class="voltar">Voltar ao topo</a>
    </footer>
Z-index css
/* Configuração geral */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    background-color: #f5f5f5;
}

/* NAV */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 40px;
    background-color: #ffffff;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 24px;
    color: #2c2c54;
}

nav ul {
    list-style: none;
    display: flex;
    gap: 25px;
}

nav ul li a {
    text-decoration: none;
    color: #2c2c54;
    font-weight: bold;
    transition: 0.3s;
}

nav ul li a:hover {
    color: #4040e6;
    padding-bottom: 5px;
    border-bottom: 2px solid #4040e6;
}

/* Banner */
.banner {
    background-image: url('https://images.unsplash.com/photo-1502602898657-3e91760cbb34?q=80&w=1935&auto=format&fit=crop');
    background-size: cover;
    background-position: center;
    height: 90vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding-top: 80px;
}

.banner h1 {
    font-size: 3rem;
    color: white;
    background-color: rgba(0,0,0,0.5);
    padding: 15px 30px;
    border-radius: 10px;
}

/* Seções */
.secao {
    padding: 80px 40px;
    text-align: center;
}

.secao h2 {
    font-size: 2.2rem;
    margin-bottom: 20px;
    color: #333;
}

.secao p {
    font-size: 1.1rem;
    max-width: 800px;
    margin: auto;
    color: #555;
}

/* Botão Voltar */
footer {
    background-color: #fff;
    padding: 30px;
    text-align: center;
    margin-top: 40px;
}

.voltar {
    display: inline-block;
    margin-top: 10px;
    text-decoration: none;
    color: #4040e6;
    font-weight: bold;
    transition: 0.3s;
}

.voltar:hover {
    color: white;
    background-color: #4040e6;
    padding: 8px 15px;
    border-radius: 6px;
}

</body>
</html>
