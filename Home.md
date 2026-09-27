<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Conecta con Respeto | Prevención del Ciberbullying</title>

    <!-- Bootstrap 5.3 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">

    <style>
        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background-color: #f8f9fa;
            color: #212529;
        }

        .navbar {
            background-color: #352a63;
        }

        .navbar-brand,
        .nav-link {
            color: white !important;
        }

        .nav-link:hover {
            color: #d8cfff !important;
        }

        .hero {
            min-height: 90vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, #352a63, #6754a8);
            color: white;
            padding: 80px 0;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 6vw, 5rem);
            font-weight: 800;
        }

        .hero p {
            font-size: 1.25rem;
            max-width: 700px;
        }

        .btn-main {
            background-color: white;
            color: #352a63;
            border: none;
            font-weight: bold;
            padding: 12px 25px;
            border-radius: 30px;
        }

        .btn-main:hover {
            background-color: #e9e3ff;
            color: #352a63;
        }

        .section {
            padding: 80px 0;
        }

        .section-title {
            color: #352a63;
            font-weight: 800;
            margin-bottom: 15px;
        }

        .section-subtitle {
            max-width: 750px;
            margin: 0 auto 45px;
            color: #6c757d;
        }

        .info-card {
            height: 100%;
            border: none;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 8px 25px rgba(0,0,0,.08);
            transition: transform .3s ease;
        }

        .info-card:hover {
            transform: translateY(-6px);
        }

        .icon-box {
            width: 65px;
            height: 65px;
            border-radius: 50%;
            background-color: #eee9ff;
            color: #352a63;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .highlight {
            background-color: #eee9ff;
            border-left: 6px solid #6754a8;
            padding: 25px;
            border-radius: 12px;
        }

        .stat-card {
            background-color: white;
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            height: 100%;
            box-shadow: 0 8px 25px rgba(0,0,0,.07);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: 800;
            color: #6754a8;
        }

        .audience {
            background-color: #352a63;
            color: white;
        }

        .audience .section-title {
            color: white;
        }

        .check-list {
            list-style: none;
            padding: 0;
        }

        .check-list li {
            margin-bottom: 15px;
            font-size: 1.05rem;
        }

        .check-list i {
            color: #6754a8;
            margin-right: 10px;
        }

        .audience .check-list i {
            color: #d8cfff;
        }

        .cta {
            background: linear-gradient(135deg, #6754a8, #352a63);
            color: white;
            border-radius: 30px;
            padding: 60px 30px;
        }

        .references {
            background-color: white;
        }

        .references li {
            margin-bottom: 15px;
        }

        footer {
            background-color: #211a3d;
            color: white;
            padding: 30px 0;
        }

        .social-icon {
            font-size: 1.5rem;
            margin: 0 8px;
            color: white;
            text-decoration: none;
        }

        .social-icon:hover {
            color: #d8cfff;
        }
    </style>
<?php wp_head(); ?>
</head>

<body>

<!-- =========================
     NAVBAR
========================= -->

<nav class="navbar navbar-expand-lg sticky-top">
    <div class="container">

        <a class="navbar-brand fw-bold" href="#">
            <i class="bi bi-shield-check"></i>
            Conecta con Respeto
        </a>

        <button class="navbar-toggler bg-light"
                type="button"
                data-bs-toggle="collapse"
                data-bs-target="#menu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="menu">

            <ul class="navbar-nav ms-auto">

                <li class="nav-item">
                    <a class="nav-link" href="#inicio">Inicio</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#problema">El problema</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#tipos">Tipos</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#consecuencias">Consecuencias</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#acciones">¿Qué hacer?</a>
                </li>

            </ul>

        </div>
    </div>
</nav>


<!-- =========================
     HERO
========================= -->

<section id="inicio" class="hero">

    <div class="container">

        <div class="row align-items-center">

            <div class="col-lg-8">

                <p class="fw-bold mb-3">
                    CAMPAÑA DE CONCIENTIZACIÓN DIGITAL
                </p>

                <h1>
                    Conecta con respeto
                </h1>

                <p class="mt-4">
                    En redes también dejamos huella.
                    Antes de publicar, compartir o comentar,
                    piensa en el impacto que tus palabras pueden
                    tener en los demás.
                </p>

                <a href="#problema" class="btn btn-main mt-3">
                    Conoce más
                    <i class="bi bi-arrow-down"></i>
                </a>

            </div>

            <div class="col-lg-4 text-center mt-5 mt-lg-0">

                <i class="bi bi-phone display-1"></i>

                <h3 class="mt-3">
                    Respeta detrás y fuera de la pantalla.
                </h3>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     INTRODUCCIÓN
========================= -->

<section class="section bg-white">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                ¿Por qué hablar del ciberbullying?
            </h2>

            <p class="section-subtitle">
                Las redes sociales forman parte de nuestra vida cotidiana.
                Nos permiten comunicarnos, compartir experiencias y crear
                comunidades, pero también pueden utilizarse para agredir,
                humillar o excluir a otras personas.
            </p>

        </div>

        <div class="highlight">

            <h4>
                <i class="bi bi-lightbulb"></i>
                Nuestro propósito
            </h4>

            <p class="mb-0">
                Esta campaña busca promover una cultura digital basada en
                el respeto, la empatía y la responsabilidad, especialmente
                entre adolescentes y jóvenes que utilizan diariamente
                redes sociales.
            </p>

        </div>

    </div>

</section>


<!-- =========================
     PROBLEMA
========================= -->

<section id="problema" class="section">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                ¿Qué es el ciberbullying?
            </h2>

            <p class="section-subtitle">
                Es una forma de acoso que ocurre mediante tecnologías
                digitales y plataformas de comunicación.
            </p>

        </div>

        <div class="row g-4">

            <div class="col-md-4">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-chat-dots"></i>
                    </div>

                    <h4>Mensajes ofensivos</h4>

                    <p>
                        Comentarios, mensajes o publicaciones utilizados
                        para insultar, amenazar o humillar a otra persona.
                    </p>

                </div>

            </div>

            <div class="col-md-4">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-image"></i>
                    </div>

                    <h4>Difusión de contenido</h4>

                    <p>
                        Compartir fotografías, videos o información
                        personal con la intención de perjudicar o avergonzar
                        a alguien.
                    </p>

                </div>

            </div>

            <div class="col-md-4">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-person-x"></i>
                    </div>

                    <h4>Exclusión digital</h4>

                    <p>
                        Utilizar grupos, chats o plataformas digitales
                        para excluir deliberadamente a una persona.
                    </p>

                </div>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     DATOS
========================= -->

<section class="section bg-light">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                Un problema que merece atención
            </h2>

            <p class="section-subtitle">
                Comprender el entorno digital permite identificar riesgos
                y desarrollar estrategias para prevenir situaciones de acoso.
            </p>

        </div>

        <div class="row g-4">

            <div class="col-md-4">

                <div class="stat-card">

                    <i class="bi bi-globe2 display-5 text-secondary"></i>

                    <h3 class="mt-3">
                        Entorno digital
                    </h3>

                    <p>
                        Internet y las redes sociales permiten que la
                        comunicación sea rápida y llegue a muchas personas.
                    </p>

                </div>

            </div>

            <div class="col-md-4">

                <div class="stat-card">

                    <i class="bi bi-people display-5 text-secondary"></i>

                    <h3 class="mt-3">
                        Interacción constante
                    </h3>

                    <p>
                        Las plataformas digitales forman parte de las
                        actividades cotidianas de muchos adolescentes.
                    </p>

                </div>

            </div>

            <div class="col-md-4">

                <div class="stat-card">

                    <i class="bi bi-chat-heart display-5 text-secondary"></i>

                    <h3 class="mt-3">
                        Comunicación responsable
                    </h3>

                    <p>
                        Cada usuario puede contribuir a crear espacios
                        digitales más seguros mediante sus acciones.
                    </p>

                </div>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     TIPOS
========================= -->

<section id="tipos" class="section">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                ¿Cómo puede presentarse?
            </h2>

            <p class="section-subtitle">
                El acoso digital puede adoptar diferentes formas.
                Reconocerlas es un primer paso para prevenirlas.
            </p>

        </div>

        <div class="row g-4">

            <div class="col-sm-6 col-lg-3">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-chat-square-text"></i>
                    </div>

                    <h5>Insultos</h5>

                    <p>
                        Ataques verbales o comentarios ofensivos
                        dirigidos hacia una persona.
                    </p>

                </div>

            </div>

            <div class="col-sm-6 col-lg-3">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-emoji-frown"></i>
                    </div>

                    <h5>Humillaciones</h5>

                    <p>
                        Contenido creado o compartido para ridiculizar
                        o avergonzar a alguien.
                    </p>

                </div>

            </div>

            <div class="col-sm-6 col-lg-3">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-person-dash"></i>
                    </div>

                    <h5>Exclusión</h5>

                    <p>
                        Dejar deliberadamente fuera a una persona
                        de conversaciones o grupos.
                    </p>

                </div>

            </div>

            <div class="col-sm-6 col-lg-3">

                <div class="card info-card">

                    <div class="icon-box">
                        <i class="bi bi-share"></i>
                    </div>

                    <h5>Difusión</h5>

                    <p>
                        Compartir información o contenido personal
                        sin considerar sus consecuencias.
                    </p>

                </div>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     CONSECUENCIAS
========================= -->

<section id="consecuencias" class="section bg-light">

    <div class="container">

        <div class="row align-items-center">

            <div class="col-lg-6">

                <h2 class="section-title">
                    Las palabras también tienen consecuencias
                </h2>

                <p>
                    Una publicación, comentario o mensaje puede parecer
                    insignificante para quien lo realiza, pero puede tener
                    un impacto importante en la persona que lo recibe.
                </p>

                <p>
                    Por eso es importante pensar antes de publicar y
                    reconocer que detrás de cada pantalla existe una
                    persona con sentimientos, derechos y dignidad.
                </p>

            </div>

            <div class="col-lg-6 mt-4 mt-lg-0">

                <ul class="check-list">

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Confusión e inseguridad.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Aislamiento social.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Pérdida de confianza.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Miedo a participar en espacios digitales.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Afectaciones en las relaciones personales.
                    </li>

                </ul>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     ACCIONES
========================= -->

<section id="acciones" class="section">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                ¿Qué podemos hacer?
            </h2>

            <p class="section-subtitle">
                Todos podemos contribuir a construir espacios digitales
                más respetuosos.
            </p>

        </div>

        <div class="row g-4">

            <div class="col-md-6 col-lg-3">

                <div class="card info-card text-center">

                    <div class="icon-box mx-auto">
                        <i class="bi bi-pause-circle"></i>
                    </div>

                    <h5>Piensa</h5>

                    <p>
                        Antes de publicar, pregúntate si tus palabras
                        pueden afectar a otra persona.
                    </p>

                </div>

            </div>

            <div class="col-md-6 col-lg-3">

                <div class="card info-card text-center">

                    <div class="icon-box mx-auto">
                        <i class="bi bi-heart"></i>
                    </div>

                    <h5>Respeta</h5>

                    <p>
                        Recuerda que las diferencias no justifican
                        los insultos o la discriminación.
                    </p>

                </div>

            </div>

            <div class="col-md-6 col-lg-3">

                <div class="card info-card text-center">

                    <div class="icon-box mx-auto">
                        <i class="bi bi-flag"></i>
                    </div>

                    <h5>Reporta</h5>

                    <p>
                        Utiliza las herramientas de denuncia cuando
                        encuentres contenido de acoso.
                    </p>

                </div>

            </div>

            <div class="col-md-6 col-lg-3">

                <div class="card info-card text-center">

                    <div class="icon-box mx-auto">
                        <i class="bi bi-people"></i>
                    </div>

                    <h5>Apoya</h5>

                    <p>
                        No seas parte del problema. Apoya a quien
                        esté pasando por una situación de acoso.
                    </p>

                </div>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     AUDIENCIA
========================= -->

<section class="section audience">

    <div class="container">

        <div class="row align-items-center">

            <div class="col-lg-6">

                <h2 class="section-title">
                    ¿A quién está dirigida esta campaña?
                </h2>

                <p>
                    La campaña está dirigida principalmente a adolescentes
                    de 12 a 18 años que utilizan diariamente redes sociales
                    y dispositivos móviles.
                </p>

                <p>
                    Se busca utilizar un lenguaje cercano, visual y sencillo,
                    utilizando formatos digitales como publicaciones,
                    videos cortos e historias.
                </p>

            </div>

            <div class="col-lg-6 mt-4 mt-lg-0">

                <ul class="check-list">

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Adolescentes de 12 a 18 años.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Estudiantes de secundaria y educación media superior.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Usuarios frecuentes de redes sociales.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Interés en entretenimiento, música, videojuegos y tendencias.
                    </li>

                    <li>
                        <i class="bi bi-check-circle-fill"></i>
                        Necesidad de pertenencia, aceptación y reconocimiento.
                    </li>

                </ul>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     MENSAJE FINAL
========================= -->

<section class="section">

    <div class="container">

        <div class="cta text-center">

            <i class="bi bi-shield-heart display-3"></i>

            <h2 class="mt-4">
                Tu comportamiento digital también importa
            </h2>

            <p class="lead mt-3">
                Antes de publicar, compartir o comentar,
                piensa en la persona que está detrás de la pantalla.
            </p>

            <h3 class="mt-4">
                El respeto también se demuestra en Internet.
            </h3>

        </div>

    </div>

</section>


<!-- =========================
     REFERENCIAS
========================= -->

<section class="section references">

    <div class="container">

        <div class="text-center">

            <h2 class="section-title">
                Referencias
            </h2>

            <p class="section-subtitle">
                Fuentes utilizadas para la elaboración del contenido.
            </p>

        </div>

        <div class="row justify-content-center">

            <div class="col-lg-10">

                <ol>

                    <li>
                        American Psychological Association. (2011).
                        <em>Cómo los padres, maestros y niños pueden evitar
                        la intimidación o acoso escolar.</em>
                    </li>

                    <li>
                        HubSpot Redacción. (2021).
                        <em>Content Management System.</em> HubSpot.
                    </li>

                    <li>
                        Kaushik, A. (2010).
                        <em>Analítica Web 2.0: El arte de analizar resultados
                        y la ciencia de centrarse en el cliente.</em>
                        Grupo Planeta.
                    </li>

                    <li>
                        López, C., & Estrada, A. (2021).
                        <em>La página web.</em> UNAM.
                    </li>

                    <li>
                        Rosell, Y. (2011).
                        Sistemas gestores de contenidos: una mirada desde
                        las ciencias de la información.
                        <em>Revista Cubana de ACIMED, 22</em>(1), 3–17.
                    </li>

                    <li>
                        Sordo, A. I. (2021).
                        <em>Manual de estrategias de marketing: definición,
                        tipos y ejemplos.</em> HubSpot.
                    </li>

                    <li>
                        UNICEF. (s. f.).
                        <em>Ciberacoso: qué es y cómo detenerlo.</em>
                    </li>

                    <li>
                        UNICEF México. (2026).
                        <em>Ciberseguridad para niñas, niños y adolescentes.</em>
                    </li>

                </ol>

            </div>

        </div>

    </div>

</section>


<!-- =========================
     FOOTER
========================= -->

<footer>

    <div class="container text-center">

        <h5>
            Conecta con Respeto
        </h5>

        <p class="mb-3">
            Campaña de concientización sobre el ciberbullying.
        </p>

        <a href="#" class="social-icon">
            <i class="bi bi-instagram"></i>
        </a>

        <a href="#" class="social-icon">
            <i class="bi bi-tiktok"></i>
        </a>

        <a href="#" class="social-icon">
            <i class="bi bi-youtube"></i>
        </a>

        <p class="mt-4 mb-0 small">
            Proyecto académico de Mercadotecnia Digital.
        </p>

    </div>

</footer>


<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<?php wp_footer(); ?>
</body>
</html>