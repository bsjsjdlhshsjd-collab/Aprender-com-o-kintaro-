<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Golden Boy Academy - Aprenda com Kintaro Oe</title>
    <meta name="description" content="Site educacional inspirado no anime Golden Boy. Aprenda lições de vida, matérias escolares e programação com Kintaro Oe!">
    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="css/responsive.css">
    <link rel="stylesheet" href="css/animations.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>
<body>
    <!-- Header -->
    <header class="header">
        <nav class="navbar">
            <div class="nav-container">
                <div class="nav-logo">
                    <h1>Golden Boy Academy</h1>
                    <span class="subtitle">Aprenda com Kintaro Oe</span>
                </div>
                <ul class="nav-menu">
                    <li><a href="#home" class="nav-link">Início</a></li>
                    <li><a href="#sections" class="nav-link">Seções</a></li>
                    <li><a href="#about" class="nav-link">Sobre</a></li>
                    <li><a href="#progress" class="nav-link">Progresso</a></li>
                </ul>
                <div class="hamburger">
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1 class="hero-title">
                        Olá! Eu sou <span class="highlight">Kintaro Oe</span>
                    </h1>
                    <p class="hero-subtitle">
                        Seu mentor virtual em uma jornada de aprendizado! 
                        Sou um estudante da vida e estou aqui para te ensinar 
                        lições valiosas, matérias escolares e programação.
                    </p>
                    <div class="hero-quote">
                        <blockquote>
                            "O estudo é algo sério! Cada experiência é uma oportunidade de crescer!"
                        </blockquote>
                    </div>
                    <div class="hero-buttons">
                        <a href="#sections" class="btn btn-primary">Começar a Aprender</a>
                        <a href="#about" class="btn btn-secondary">Conhecer Kintaro</a>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="images/kintaro/kintaro-hero.png" alt="Kintaro Oe" class="kintaro-hero">
                    <div class="hero-decoration"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Sections -->
    <section id="sections" class="sections">
        <div class="container">
            <div class="section-header">
                <h2>Áreas de Aprendizado</h2>
                <p>Explore as três principais áreas onde Kintaro pode te ajudar a crescer</p>
            </div>
            
            <div class="sections-grid">
                <!-- Life Lessons -->
                <div class="section-card" data-section="life-lessons">
                    <div class="card-icon">
                        <img src="images/icons/life-lessons-icon.png" alt="Lições de Vida">
                    </div>
                    <h3>Lições de Vida</h3>
                    <p>Aprenda valores importantes como perseverança, determinação e crescimento pessoal através das experiências de Kintaro.</p>
                    <div class="card-stats">
                        <span class="stat">12 Lições</span>
                        <span class="stat">Iniciante</span>
                    </div>
                    <a href="pages/life-lessons.html" class="card-button">Explorar</a>
                    <div class="progress-bar">
                        <div class="progress-fill" data-progress="0"></div>
                    </div>
                </div>

                <!-- School Subjects -->
                <div class="section-card" data-section="school-subjects">
                    <div class="card-icon">
                        <img src="images/icons/school-subjects-icon.png" alt="Matérias Escolares">
                    </div>
                    <h3>Matérias Escolares</h3>
                    <p>Domine matemática, ciências, história e outras matérias com métodos de estudo eficazes e explicações claras.</p>
                    <div class="card-stats">
                        <span class="stat">8 Matérias</span>
                        <span class="stat">Todos os níveis</span>
                    </div>
                    <a href="pages/school-subjects.html" class="card-button">Estudar</a>
                    <div class="progress-bar">
                        <div class="progress-fill" data-progress="0"></div>
                    </div>
                </div>

                <!-- Programming -->
                <div class="section-card" data-section="programming">
                    <div class="card-icon">
                        <img src="images/icons/programming-icon.png" alt="Programação">
                    </div>
                    <h3>Programação</h3>
                    <p>Entre no mundo da tecnologia! Aprenda lógica de programação, HTML, CSS, JavaScript e Python do zero.</p>
                    <div class="card-stats">
                        <span class="stat">15 Módulos</span>
                        <span class="stat">Do básico ao avançado</span>
                    </div>
                    <a href="pages/programming.html" class="card-button">Programar</a>
                    <div class="progress-bar">
                        <div class="progress-fill" data-progress="0"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features -->
    <section class="features">
        <div class="container">
            <h2>Por que aprender com Kintaro?</h2>
            <div class="features-grid">
                <div class="feature-item">
                    <div class="feature-icon">🎯</div>
                    <h3>Aprendizado Prático</h3>
                    <p>Exercícios e projetos reais para aplicar o conhecimento</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">🏆</div>
                    <h3>Sistema de Conquistas</h3>
                    <p>Ganhe pontos e badges conforme progride nos estudos</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">📚</div>
                    <h3>Conteúdo Diversificado</h3>
                    <p>Desde lições de vida até programação avançada</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">💡</div>
                    <h3>Metodologia Única</h3>
                    <p>Baseada na filosofia de "estudante da vida" do Kintaro</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Kintaro -->
    <section id="about" class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>Sobre Kintaro Oe</h2>
                    <p>
                        Kintaro Oe é um jovem de 25 anos que se considera um "estudante da vida". 
                        Apesar de ter completado todos os cursos universitários, ele escolheu não se formar, 
                        preferindo viajar pelo Japão em sua bicicleta, aprendendo lições práticas que não 
                        podem ser ensinadas em sala de aula.
                    </p>
                    <p>
                        Sua filosofia é simples: <strong>"O estudo é algo sério!"</strong> 
                        Ele acredita que cada experiência, cada trabalho e cada pessoa que encontramos 
                        tem algo valioso para nos ensinar.
                    </p>
                    <div class="kintaro-qualities">
                        <div class="quality">
                            <h4>Determinação</h4>
                            <p>Nunca desiste de aprender algo novo</p>
                        </div>
                        <div class="quality">
                            <h4>Humildade</h4>
                            <p>Sempre disposto a aprender com qualquer pessoa</p>
                        </div>
                        <div class="quality">
                            <h4>Paixão pelo Conhecimento</h4>
                            <p>Vê o aprendizado como uma aventura constante</p>
                        </div>
                    </div>
                </div>
                <div class="about-image">
                    <img src="images/kintaro/kintaro-studying.png" alt="Kintaro estudando">
                </div>
            </div>
        </div>
    </section>

    <!-- Progress Tracking -->
    <section id="progress" class="progress-section">
        <div class="container">
            <h2>Seu Progresso de Aprendizado</h2>
            <div class="progress-dashboard">
                <div class="progress-card">
                    <h3>Lições Completadas</h3>
                    <div class="progress-number">
                        <span id="completed-lessons">0</span>
                        <span class="total">/ 35</span>
                    </div>
                    <div class="progress-bar-large">
                        <div class="progress-fill-large" id="overall-progress"></div>
                    </div>
                </div>
                
                <div class="achievements">
                    <h3>Conquistas</h3>
                    <div class="badges-container">
                        <div class="badge locked" data-badge="first-lesson">
                            <span class="badge-icon">🌟</span>
                            <span class="badge-name">Primeira Lição</span>
                        </div>
                        <div class="badge locked" data-badge="dedicated-student">
                            <span class="badge-icon">📚</span>
                            <span class="badge-name">Estudante Dedicado</span>
                        </div>
                        <div class="badge locked" data-badge="code-master">
                            <span class="badge-icon">💻</span>
                            <span class="badge-name">Mestre do Código</span>
                        </div>
                        <div class="badge locked" data-badge="life-wisdom">
                            <span class="badge-icon">🧠</span>
                            <span class="badge-name">Sabedoria de Vida</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Golden Boy Academy</h3>
                    <p>Inspirado no anime Golden Boy, criado para compartilhar conhecimento e sabedoria.</p>
                </div>
                <div class="footer-section">
                    <h4>Seções</h4>
                    <ul>
                        <li><a href="pages/life-lessons.html">Lições de Vida</a></li>
                        <li><a href="pages/school-subjects.html">Matérias Escolares</a></li>
                        <li><a href="pages/programming.html">Programação</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>Filosofia Kintaro</h4>
                    <ul>
                        <li><a href="#about">Sobre Kintaro</a></li>
                        <li><a href="#progress">Progresso</a></li>
                        <li><a href="#sections">Começar</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2024 Golden Boy Academy. Inspirado no anime Golden Boy de Tatsuya Egawa.</p>
            </div>
        </div>
    </footer>

    <script src="js/main.js"></script>
    <script src="js/progress.js"></script>
</body>
</html>
