/* MEDIA */
@media only screen and (max-width: 768px) {
    .navbar-toggler{
        display: block;
    }

    .hero h1 {
        font-size: 2.2rem;
    }

    .hero-image {
        width: 80px;
        height: 80px;
        margin-top: 2rem !important;
    }

    .header {
        width: 410px !important;
    }

    .nav-menu {
        flex-direction: column;
        background: var(--card-bg);
        padding: 1rem;
        border-radius: 12px;
        box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
    }

    .nav-menu a {
        padding: 0.5rem 0;
    }
}

/* ROOT COLORS */
:root {
    --bg-color: #f4f4f9;
    --text-color: #111827;
    --accent-color: #4f46e5;
    --card-bg: rgba(255, 255, 255, 0.9);
    --border-color: #d1d5db;
}

[data-theme="dark"] {
    --bg-color: #1e1e2f;
    --text-color: #e5e7eb;
    --accent-color: #818cf8;
    --card-bg: rgba(30, 30, 47, 0.85);
    --border-color: #374151;
}

/* GLOBAL */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: 'Inter', sans-serif;
}

body {
    background: var(--bg-color);
    color: var(--text-color);
    transition: all 0.3s ease;
}

#bg-animation {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    /* behind all content */
    background: var(--bg-color);
}

/* HEADER */
.header {
    width: 100%;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 999;
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(12px);
}

.navbar-toggler {
    display: block;
    border: none;
    background: transparent;
    z-index: 1100;
    cursor: pointer;
    width: 35px;
    height: 25px;
    position: relative;
}

.navbar-toggler .hamburger {
    display: block;
    width: 100%;
    height: 3px;
    background-color: var(--accent-color);
    margin: 5px 0;
    border-radius: 2px;
    transition: all 0.3s ease;
}

/* Animate hamburger to X when menu is open */
.navbar-collapse.show~.navbar-toggler .hamburger:nth-child(1) {
    transform: rotate(45deg) translate(5px, 5px);
}

.navbar-collapse.show~.navbar-toggler .hamburger:nth-child(2) {
    opacity: 0;
}

.navbar-collapse.show~.navbar-toggler .hamburger:nth-child(3) {
    transform: rotate(-45deg) translate(6px, -6px);
}



.logo {
    font-size: 28px;
    font-weight: 900;
    color: var(--accent-color);
    padding: 8px 16px;
    border: 2px solid var(--accent-color);
    border-radius: 12px;
}

/* NAV MENU */
.nav-menu a {
    text-decoration: none;
    color: var(--text-color);
    font-weight: 600;
    position: relative;
    padding: 4px 0;
}

.nav-menu a::after {
    content: '';
    position: absolute;
    width: 0%;
    height: 2px;
    background: var(--accent-color);
    left: 0;
    bottom: 0;
    transition: 0.3s ease;
}

.nav-menu a:hover::after,
.nav-menu a.active::after {
    width: 100%;
}

/* BUTTONS */
.btn-primary {
    background: var(--accent-color);
    border: none;
    padding: 10px 22px;
    border-radius: 8px;
    color: #fff;
    font-weight: 600;
    transition: all 0.3s ease;
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(79, 70, 229, 0.4);
}

.theme-btn {
    width: 45px;
    height: 45px;
    border-radius: 50%;
    background: var(--accent-color);
    border: none;
    color: white;
    display: grid;
    place-items: center;
    cursor: pointer;
    transition: all 0.3s ease;
}

.theme-btn:hover {
    transform: scale(1.1);
}

/* HERO */
.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 120px;
}

.hero h1 {
    font-size: 3rem;
    font-weight: 800;
}

.hero .accent-text {
    color: var(--accent-color);
}

.hero p.lead {
    font-size: 1.1rem;
    opacity: 0.9;
    line-height: 1.7;
}

.hero-image {
    width: 400px;
    height: 400px;
    margin: auto;
    border-radius: 20%;
    overflow: hidden;
    border: 4px solid var(--accent-color);
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
}

.hero-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lilian Mattew | Portfolio</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <link rel="stylesheet" href="assets/css/style.css">
</head>

<body data-theme="light">
    <canvas id="bg-animation"></canvas>

    <!-- HEADER -->
 <header class="header">
    <div class="container d-flex justify-content-between align-items-center py-3">
        <a href="index.html" class="logo">LM</a>

        <!-- Collapse menu -->
        <div class="collapse navbar-collapse" id="navbarNav">
            <nav class="nav-menu d-flex flex-column flex-lg-row gap-3">
                <a href="index.html" class="active">Home</a>
                <a href="about.html">About</a>
                <a href="services.html">Services</a>
                <a href="portfolio.html">Portfolio</a>
                <a href="laboratory.html">Laboratory</a>
            </nav>
        </div>

        <!-- Toggle button (hamburger) -->
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
            aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="hamburger"></span>
            <span class="hamburger"></span>
            <span class="hamburger"></span>
        </button>

        <div class="d-flex align-items-center gap-2">
            <a href="contact.html" class="btn btn-primary">Contact</a>
            <button id="theme-toggle" class="theme-btn"><i class="fa-solid fa-moon"></i></button>
        </div>
    </div>
</header>


    <!-- HERO -->
    <section class="hero d-flex align-items-center">
        <div class="container text-center text-lg-start">
            <div class="row align-items-center">
                <div class="col-lg-6" data-aos="fade-right">
                    <h1>Hello, I'm <span class="accent-text">Lilian Mattew</span></h1>
                    <p class="lead">
                        I am a Fullstack Developer building modern, responsive web experiences with clean, maintainable
                        code.
                        I specialize in creating fast, elegant, and user-friendly websites and web apps using Laravel,
                        PHP, JS, Bootstrap, and MySQL.
                    </p>
                    <a href="contact.html" class="btn btn-primary mt-3">Hire Me</a>
                </div>
                <div class="col-lg-6 text-center" data-aos="fade-left">
                    <div class="hero-image">
                        <img src="assets/img/IMG_5463.JPG" alt="Lilian Mattew">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SCRIPTS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

    <script src="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.js"></script>
    <script>
        AOS.init();

        // Dark/Light Toggle
        const toggleButton = document.getElementById('theme-toggle');
        const body = document.body;

        toggleButton.addEventListener('click', () => {
            if (body.getAttribute('data-theme') === 'light') {
                body.setAttribute('data-theme', 'dark');
                toggleButton.innerHTML = '<i class="fa-solid fa-sun"></i>';
            } else {
                body.setAttribute('data-theme', 'light');
                toggleButton.innerHTML = '<i class="fa-solid fa-moon"></i>';
            }
        });
    </script>
    <script>
        const canvas = document.getElementById('bg-animation');
        const ctx = canvas.getContext('2d');

        let particlesArray;

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        window.addEventListener('resize', function () {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            initParticles();
        });

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 3 + 1;
                this.speedX = Math.random() * 1 - 0.5;
                this.speedY = Math.random() * 1 - 0.5;
                this.color = `rgba(79,70,229,${Math.random() * 0.5 + 0.3})`; // accent color
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;

                if (this.x > canvas.width || this.x < 0) this.speedX *= -1;
                if (this.y > canvas.height || this.y < 0) this.speedY *= -1;
            }

            draw() {
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function initParticles() {
            particlesArray = [];
            let numberOfParticles = (canvas.width * canvas.height) / 15000; // density
            for (let i = 0; i < numberOfParticles; i++) {
                particlesArray.push(new Particle());
            }
        }
        initParticles();

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particlesArray.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animateParticles);
        }
        animateParticles();
    </script>

</body>

</html>    sought  this navbar sectuion for me stop giving me headche please   




<script>
document.getElementById("contact-form").addEventListener("submit", function(e) {
    e.preventDefault();  // stop page reload

    const successBox = document.getElementById("success-box");

    successBox.classList.remove("hidden");

    // trigger smooth animation
    setTimeout(() => {
        successBox.classList.add("show");
    }, 10);

    // Optional: clear the input
    document.getElementById("email").value = "";

    // Hide after 4 seconds (optional)
    setTimeout(() => {
        successBox.classList.remove("show");
        setTimeout(() => successBox.classList.add("hidden"), 400);
    }, 4000);
});
</script>




 <!-- Navbar -->
    <nav class="navbar navbar-expand-lg pt-4" data-aos="fade-down">
        <div class="container">
            <a class="navbar-brand text-white" href="#">Code<span style="color: #ce38ec;">Sphere</span></a>
            <button class="navbar-toggler collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
                aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="toggler-icon"></span>
            </button>


            <div class="collapse navbar-collapse justify-content-center" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item"><a class="nav-link active" href="#">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
                    <li class="nav-item"><a class="nav-link" href="#job">Jobs</a></li>
                    <li class="nav-item"><a class="nav-link" href="#developer">Developers</a></li>
                    <li class="nav-item"><a class="nav-link" href="#founder">Founder</a></li>

                </ul>
            </div>

            <div class="d-flex devs">
                <a href="#login" class="btn btn-outline-light me-2">Login</a>
                <a href="#register" class="btn btn-outline-light">Register</a>
            </div>
        </div>
    </nav>


.navbar {
  background: rgba(0, 0, 0, 0.8);
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
  padding: 15px 0;
  backdrop-filter: blur(6px);
}

.navbar-brand {
  font-size: 1.8rem;
  font-weight: bold;
}

.nav-link {
  color: #fff !important;
  margin: 0 10px;
  transition: 0.3s;
}

.nav-link:hover {
  color: #ce38ec !important;
}

.devs .btn:hover {
  background-color: #ce38ec;
  color: #fff;
}

.navbar-toggler {
  border: none;
  outline: none;
}

.toggler-icon {
  width: 28px;
  height: 2.5px;
  background-color: #ce38ec;
  display: block;
  position: relative;
  transition: all 0.3s ease-in-out;
}

.toggler-icon::before,
.toggler-icon::after {
  content: '';
  position: absolute;
  width: 28px;
  height: 2.5px;
  background-color: #ce38ec;
  transition: all 0.3s ease-in-out;
}

.toggler-icon:before {
  top: -8px;
}

.toggler-icon::after {
  top: 8px;
}

.navbar-toggler:not(.collapsed) .toggler-icon {
  background-color: transparent;
}

.navbar-toggler:not(.collapsed) .toggler-icon::before {
  transform: rotate(45deg);
  top: 0;
}

.navbar-toggler:not(.collapsed) .toggler-icon::after {
  transform: rotate(-45deg);
  top: 0;
}


/* MOBILE RESPONSIVE */
@media (max-width: 991px) {
    .navbar-toggler {
        display: flex;
    }

    .nav-menu {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        width: 100%;
        background: rgba(255, 255, 255, 0.1);
        backdrop-filter: blur(14px);
        flex-direction: column;
        align-items: center;
        padding: 30px 0;
        gap: 1.8rem;
        border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .nav-menu.show {
        display: flex;
    }

    .nav-actions {
        display: none !important;
    }

    /* Optional: bigger touch targets on mobile */
    .nav-menu a {
        font-size: 1.1rem;
        padding: 10px 20px;
    }
}

/* Desktop: ensure everything shows correctly */
@media (min-width: 992px) {
    .nav-menu {
        display: flex !important;
    }
}

















UHJY7CAMA9BW984AH5N4YQXC